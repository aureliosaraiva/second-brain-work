# **ð Observações**  

 out. 27, 2026

## **Aurelio / Rafael**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br)

Anexos [Aurelio / Rafael](https://calendar.google.com/calendar/event?eid=NDQ2MGZubDlwN3VkYzN0MDA0YmU0ODJyM2QgcmFmYWVsLmxlb25hcmRvQGNyZWRpdGFzLmNvbS5icg)

Registros da reunião [Transcrição](https://docs.google.com/document/d/19aNPLbUIkChXkV9W-r7XIUKTAMYEE3sU55J7X71YqUk/edit?usp=drive_web&tab=t.uh4f1lipmifb) 

  
  

### **Resumo**

Reunião abordou arquitetura AWS via Backstage e segurança com IA e governança.  
  
**Contratos AWS e ADRs**  
Protótipo no Backstage abordou contrato único da Amazon GDP. Publicação de Swagger e DDL foi discutida.  
  
**Segurança e Consultas**  
Armazenamento no Backstage viabilizou consultas via Protocolo de Contexto do Modelo. Vulnerabilidade IDOR foi identificada.  
  
**Permissões e Safe Settings**  
Script atualizará associador de Squad. Transição para gerenciar configurações via Safe Settings foi debatida.

  
  

### **Decisões**

## **Alinhada**

  - **Publicação obrigatória de esquemas e Swagger** A publicação de especificações Swagger e de esquemas de banco de dados relacionais foi estabelecida como obrigatória para aplicações de nível Tier 0 e Tier 1.
  - **Validação obrigatória de squad no PR Analyzer** O PR Analyzer foi atualizado para validar obrigatoriamente o vínculo por squad nas verificações de pull request em vez de Tribe.
  - **Gerenciamento de configurações de repositório como código** As configurações e regras de repositórios serão migradas para o Safe Settings e gerenciadas exclusivamente como código.

  
  

### **Próximas etapas**

  - \[Rafael Leonardo\] Enviar ADR: Enviar o link da ADR sobre a obrigatoriedade de Swagger e publicação de esquema de banco para análise do Aurelio.
  - \[Rafael Leonardo\] Retomar Permissões: Retomar a discussão sobre a role do plugin de permissão de deploy amanhã.
  - \[Aurelio Saraiva\] Rodar Script: Executar o script baseado na planilha para realizar a atualização de permissões e regras na segunda-feira.
  - \[Aurelio Saraiva\] Atualizar PR Analyzer: Realizar o merge das alterações no PR Analyzer para verificar obrigatoriedade de Squad.
  - \[Aurelio Saraiva\] Gerar Grupos: Gerar os grupos de GitHub (GitHub Teams) necessários para a nova estrutura de governança.
  - \[Aurelio Saraiva\] Atualizar Code Owners: Alterar os arquivos de code owners de todas as aplicações.
  - \[Rafael Leonardo\] Criar Histórias: Criar as histórias de backlog que são dependentes da atualização do Safe Settings.
  - \[Rafael Leonardo\] Migrar Configurações: Realizar o dump das configurações atuais para dentro do repositório do Safe Settings.

  
  

### **Detalhes**

**Contratos AWS e Organizações**: Rafael Leonardo apresenta um protótipo no Backstage abordando três ADRs, sendo a primeira sobre a junção de organizações na AWS atrelada ao contrato único da Amazon GDP fechado em nome da FTEC com a Zup. Rafael Leonardo relata que consultou o time de compras para verificar a viabilidade de separação e aguarda retorno, embora Rafael Leonardo estime que não haverá resistência devido à paridade de cobrança.

-----

**Obrigatoriedade de Publicação de Swagger e Esquemas de Banco de Dados**: Rafael Leonardo discute as outras duas ADRs focadas na obrigatoriedade de publicação de Swagger (OpenAPI) e de esquemas de banco de dados relacionais (DDL) para aplicações Tier 0 e Tier 1. Aurelio Saraiva observa que o OpenAPI já gera documentações no momento do \*merge\*, e Rafael Leonardo explica que a geração de DDL ocorrerá via workflow do developer experience com \*commit\* direto no repositório, garantindo que a galera não inclua dados sensíveis.

-----

**Vantagens da Publicação de Esquemas para DBRE, Infosec e Data Platform**: Rafael Leonardo aponta que a publicação de esquemas melhora a visibilidade para engenharia e DBRE, ajudando a evitar incidentes como o ocorrido recentemente no serviço de autenticação (Authentication). Além disso, Rafael Leonardo destaca que a prática auxilia a Infosec na governança e permite que o time de Data Platform altere o processo de ingestão de dados, passando a exigir que as áreas declarem as tabelas a serem ingeridas diretamente nas definições de banco de dados (DLC) em vez de realizar ingestões sem aviso prévio.

-----

**Consultas via Backstage e MCP**: Aurelio Saraiva destaca que armazenar os dados no Backstage viabiliza consultas eficientes via Protocolo de Contexto do Modelo (MCP) e ferramentas de IA como o Cloud. Aurelio Saraiva argumenta que consultar o catálogo do Backstage é mais econômico e seguro do que acessar diretamente a AWS e o parâmetro \*store\* para gerar \*dumps\* e buscar dados como CPFs, evitando riscos com credenciais de rotina.

-----

**Mapeamento de Segurança e Identificação de IDOR**: Rafael Leonardo relata a identificação de uma vulnerabilidade IDOR no México ao cruzar quatro fontes de dados: logs de acesso do Kong salvos no S3 e consultados via Athena, traços de APM, APM do Credita JWT (com novo esquema de \*span\*), e métricas de logs do Kong. Aurelio Saraiva concorda com a sugestão de Rafael Leonardo de integrar esses mapeamentos aos MCPs de Infosec, visto que o achado coincidiu com a triagem realizada por Will.

-----

**Atualizações de Permissões de Deploy e Squads**: Aurelio Saraiva informa que executará um script na segunda-feira baseado em uma planilha para atualizar o analisador de \*pull request\*, tornando obrigatória a associação de Squad em vez de Tribe para todas as aplicações. Aurelio Saraiva detalha as etapas seguintes, que incluem alterar os \*specifiers\*, gerar times no GitHub e atualizar os \*code owners\*, alertando que a mudança causará problemas temporários de acesso para quem não atualizar os vínculos.

-----

**Gerenciamento de Configurações via Código com Safe Settings**: Aurelio Saraiva e Rafael Leonardo discutem a transição para gerenciar configurações de repositórios exclusivamente como código por meio do Safe Settings. Rafael Leonardo menciona que criou uma história no Backlog de Foundation para atualizar para a nova versão (\*major\*) do Safe Settings, o que permitirá realizar um \*dump\* das configurações atuais para dentro do repositório, coordenando um comunicado aos times e testando em dois ou três repositórios antes da adoção definitiva.

-----

**Limpeza do Ambiente de Stage e Práticas do GitHub Manager**: Aurelio Saraiva relata que executou uma limpeza no ambiente de \*stage\*, removendo pods obsoletos e desativando 350 pods de um único modelo. Aurelio Saraiva explica que o arquivamento automático possui regras de seis meses sem \*commit\*, mas ainda requer validações manuais para evitar impactar produções, enquanto Rafael Leonardo conclui que o time trabalhará nas capacidades esperadas do GitHub Manager nas próximas semanas.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=vqH7_tOlw5uJX2wAPltoDxIUOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 27, 2026

## **Aurelio / Rafael - Transcrição**

### **00:00:00**

  

**Rafael Leonardo:** Так.

**Aurelio Saraiva:** E aí, Rafa?

**Rafael Leonardo:** Opa, e aí, moço? Tudo bom?

**Aurelio Saraiva:** E aí, que deu essa honra aí de tempo precioso aí também?

**Rafael Leonardo:** Eh, pô, então eu esperava que você me dissesse, na verdade, porque você comentou que queria conversar 15 minutos comigo ontem.

**Aurelio Saraiva:** Falei não,

**Rafael Leonardo:** Alô.

**Aurelio Saraiva:** você que mandou invitão.

**Rafael Leonardo:** Não, não, eu mandei o invite, mas porque ontem eh, você me mandou um, pô, conflito de agenda ainda. pode falar

**Aurelio Saraiva:** Mas aí foi, pera aí, tô confuso agora.

**Rafael Leonardo:** assim,

**Aurelio Saraiva:** Ah,

**Rafael Leonardo:** que tenha sido sobre o SNC eh filtros e versão reduzida da lista de agentes que o

**Aurelio Saraiva:** isso, isso era,

**Rafael Leonardo:** Manu Não,

**Aurelio Saraiva:** isso era. Você tinha mandado um invite sobre,

**Rafael Leonardo:** não fui eu não, Manu, foi o Manu.

**Aurelio Saraiva:** na verdade, fui eu que mandei.

**Rafael Leonardo:** Pois é, para mim tá parecendo como foi você também.

**Aurelio Saraiva:** Nossa, cara, olha que louco isso.

**Rafael Leonardo:** E aí,

**Aurelio Saraiva:** Na verdade não, olha só,

**Rafael Leonardo:** Manu?

  
  

### **00:01:50**

  

**Aurelio Saraiva:** não, não fui, não fui eu que mandei. Na verdade foi o Manô que mandou invite e só que ele não se incluiu no invite. Fantástico isso. Nossa, por isso que eu falei, deu deu, eu falei lá que assim, ah, beleza, deu conflito, não consegui entrar na naquela col ali, né? Aí, entendi. Caramba. Ah, mas a gente pode falar de mais coisas aí.

**Rafael Leonardo:** Pô, pô,

**Aurelio Saraiva:** Угу.

**Rafael Leonardo:** te mandei um te mandei um protótipo no backstage, eh, porque essencialmente tem três ADRs que eu queria emergir essa semana. Uma delas é sobre a junção de organizations na WS. já está aqui atr com compras e tal. Cara, a gente tem um contrato só com a Amazon GDP, que é o contrato com a Zup, que a gente fechou em nome da FTEC. Eh,

**Aurelio Saraiva:** Угу.

**Rafael Leonardo:** perguntei pro time de compras se para eles de boa,

**Aurelio Saraiva:** Угу.

**Rafael Leonardo:** eh, a gente ter alguma separação e tal. Eh, ainda não me responderam, mas enfim. Eh, dado que a gente consegue manter paridade de cobrança e tal, imaginam que a gente não tenha uma resistência.

  
  

### **00:03:02**

  

**Rafael Leonardo:** Eh, e aí as outras duas ADRs, uma é sobre eh a obrigatoriedade na publicação de Swagger para aplicações que t processo

**Aurelio Saraiva:** Угуm.

**Rafael Leonardo:** web. Eh, e a outra é sobre a obrigatoriedade na publicação do esquema do banco para aplicações que usam DLC de banco relacional. Eh, e aí você me perguntou se a gente gera aquilo automaticamente. Não. Eh, essencialmente eh como a gente tem stacks diferentes, tipo meio que eh eu espero um pon SQL, um arquivo de declaração de esquima eh que aí tipo, p\*\*\*\*, o Flyway gera, o Cotlin gera, tem alguns parâmetros e tal,

**Aurelio Saraiva:** Ага.

**Rafael Leonardo:** mas dá para fazer isso em tempo de DIF, de PR. É. E aí o que eu tinha imaginado era, assim como a gente tá fazendo com testes, etc, etc, etc, colocar uma etapa no workflow de desenvolvimento do do developer experience,

**Aurelio Saraiva:** Uhum.

**Rafael Leonardo:** que essencialmente gerava aquilo e comitava direto no rap.

**Aurelio Saraiva:** Sim.

**Rafael Leonardo:** A tava mand.

**Aurelio Saraiva:** Não, o próprio Open PI já faz isso, né? Tipo,

  
  

### **00:04:17**

  

**Rafael Leonardo:** Exato.

**Aurelio Saraiva:** eh, só que ele gera no momento do merge, no momento do merge, né? Ele pega o que tem de marcações no projeto, gera o piano automaticamente, né? Ou seja, ninguém vai esquecer de gerar esse negócio, né?

**Rafael Leonardo:** Exatamente. É, e aí, putz, essencialmente a ideia é só e ter um combinado, bom, tornar o o a geração do PNPI obrigatório para quem é tier zer e tier 1 e tornar o equivalente para bancos relacionais obrigatório

**Aurelio Saraiva:** Uhum.

**Rafael Leonardo:** para quem é tier zer e tier um. E aí aquele preview que eu te mandei é um draft no developer hub e de um plugin que sabe ler esses arquivos armazenados no no e aí eventualmente tornar aquilo consultável na UI do developer hubável

**Aurelio Saraiva:** Uhum.

**Rafael Leonardo:** também.

**Aurelio Saraiva:** Tá. Ele então ele gera a partir de um de um dump do esquema,

**Rafael Leonardo:** Isso aí é da DDL,

**Aurelio Saraiva:** tá?

**Rafael Leonardo:** né? Tipo,

**Aurelio Saraiva:** Esse dd assim,

**Rafael Leonardo:** essencialmente é,

**Aurelio Saraiva:** ó. o tempo da estrutura, né, da DDL.

  
  

### **00:05:18**

  

**Rafael Leonardo:** espero que a galera não coloque dado sensível lá, pelo amor de Deus.

**Aurelio Saraiva:** Não, não, não,

**Rafael Leonardo:** Aí começ

**Aurelio Saraiva:** mas isso aí a gente, a gente gera isso automaticamente, aí a galera não tem nem como se preocupar com isso, né? Tá? Eh, eu acho que o que o único detalhe é, mas eu acho que é uma etapa depois, né, que é o que que a gente faz com uma com documentação, né? Comentário, acho aqui na em cada coluna, né? comentário em cada coluna pra gente fazer, mas acho que, cara, tendo isso aí, cara, a gente é uma mão na roda pro time de dados, né, time deb tudo mais aí também, né,

**Rafael Leonardo:** É pro

**Aurelio Saraiva:** porque tá tudo lá, né, eh, a gente meio que consegue eh de certa forma, sei lá, escutar atualizações de processo, né, e notificar eh sei lá, processos que estão rolando aí, sabe?

**Rafael Leonardo:** É, putz, eu eu tinha pensado em três coisas, eh, em três vantagens essencialmente paralelas e tal e e meio que elas convergem para eh não catalogar necessariamente no backstage.

  
  

### **00:06:20**

  

**Rafael Leonardo:** Isso poderia estar lá no Open Metada, por exemplo, mas putz, eh acho que essencialmente, como a gente acabou desistindo do Open Metadata e a gente vai acabar investindo no Data Bricks. Eh, acho que e eu tô envolvendo o time de data platform, eh, né, tentando trazer eles para contribuir nessa DR. Eh, a gente essencialmente eh traz a traz a a a vantagem de putz,

**Aurelio Saraiva:** Угуm.

**Rafael Leonardo:** primeiro eh ter visibilidade dos esquimas que a gente tem entre a app, porque p\*\*\*\*, isso hoje para quem tá fora do projeto, eventualmente a gente gera esquima como p\*\*\*\* classe no cotlin e e aí o Spring sabe traduzir aquilo em uma em uma em uma DML, ó, em alguns casos atéem uma DDL. Eh, isso fica, isso se torna menos abstrato para quem tá fora do projeto e tal e eventualmente cria uma fonte de publicação que eh pra gente em DBRE, p\*\*\*\*, é super positivo. Não sei se você viu, a gente teve um incidente no Authentication essa semana, semana passada, na verdade,

**Aurelio Saraiva:** Vi M.

**Rafael Leonardo:** um incidente de sexta foi no Alf.

  
  

### **00:07:27**

  

**Rafael Leonardo:** Eh, a gente, p\*\*\*\*, foi no Ingress, foi no núcleo, não, não foi. Eh, e aí, cara, essencialmente,

**Aurelio Saraiva:** Угу.

**Rafael Leonardo:** se a se a se a se o esquema do authentication tivesse publicado, a gente teria visto, eh, sentido falta de alguns parâmetros eh que essencialmente teriam evitado aquele incidente. Eh, e aí começar a publicar isso gera insumo pro time de DBRE agir de forma mais proativamente no banco de geral, eh, e até entregar isso na mão do zelador, por exemplo, porque, mano, ao aprendizado que a gente teve aqui no no Authentication, vamos gerar uma memória, uma instrução específica no zelador para começar a olhar para esse tipo de otimização também. Se o esquema tá publicado, p\*\*\*\*, inclusive no repo,

**Aurelio Saraiva:** Mhm.

**Rafael Leonardo:** pô, muito mais fácil. Eh, então para DBRs é a vantagem eh paraa Infossec e tem eh inúmeras vantagens nas ferramentas de de governança e de eh fluxo de de identificação de vulnerabilidade agêntica e tal, com base, por exemplo, em, mano, quem hospeda PII ou quem não hospeda por enquanto é uma commenta coluna.

  
  

### **00:08:38**

  

**Rafael Leonardo:** Enfim,

**Aurelio Saraiva:** Mhm.

**Rafael Leonardo:** eventualmente a gente pode eh pode rever esse ponto em específico, mas a gente cria a gente cria um meio de comunicação entre engenharia e o time de Infosseco. É,

**Aurelio Saraiva:** Sì.

**Rafael Leonardo:** e aí pro time de data platform eh essencialmente o que eu tava, o que eu tô discutindo com a Leer é, mano, esse bagulho da gente simplesmente começar a plugar em gestão em banco e às vezes nem avisar engenharia, tipo, a gente tem que mudar essa dinâmica. Eh, essencialmente o que eh eu tinha proposto,

**Aurelio Saraiva:** Mhm.

**Rafael Leonardo:** ele ele curtiu foi, mano, e se o processo de criação da ingestão não partisse de data platform,

**Aurelio Saraiva:** Угуm.

**Rafael Leonardo:** onde p\*\*\*\* eu vou lá e ah, eh, sei lá, determinada área precisa de um produto que o a ferramenta que a a app que o Aurélio mantém, por exemplo, detém, precisa de um dado que tá lá, então eu vou ligar injeção no banco do Aurélio, não? Eh, ao invés disso, você vai alterar DLC de postages daquele banco, eh, com atributo específico sobre ingestões, eh, e vai declarar, eh, quais tabelas você pretende ingerir dentro daquele banco.

  
  

### **00:09:49**

  

**Rafael Leonardo:** você consegue consultar o esquema, tá lá no RP, para que o time tenha visibilidade de quais tabelas estão sendo ingeridas, porque tendo isso no rap, tendo isso na DLC, depois a gente tem margem e para pensar em uma automação no P request analyzer para, mano, se eu vou mudar, se eu tô fazendo uma mudança em uma tabela que tá sendo ingerida, eh, p\*\*\*\*, eu tenho que, sei lá, pedir uma aprovação diferente, como, por exemplo,

**Aurelio Saraiva:** Mhm.

**Rafael Leonardo:** pro de data platformou, algo nesse sentido, que acaba com os bops que a gente tem. Eh, na camada.

**Aurelio Saraiva:** com recorrentes.

**Rafael Leonardo:** Exatamente.

**Aurelio Saraiva:** Ah, eu acho, cara, faz faz sentido, né? Eh, a gente não tem esse controle já há algum tempo já. Eh, faz sentido a gente ter essa visibilidade, tá? Alguns pontuos aí. Eh, uma série de bancos de dados tem estrutura Jonel B. Essa estrutura JB ainda fica cega, tá? Então, só para saber. Eh, mas beleza, eu acho que pode ser uma evolução na sequência do que que a gente faz com isso, né?

  
  

### **00:10:47**

  

**Rafael Leonardo:** Угу.

**Aurelio Saraiva:** Eh, ter os dados também eh no no backstage também permite a gente fazer consulta via MCP. Olha que maravilha.

**Rafael Leonardo:** Pois

**Aurelio Saraiva:** Dá paraa gente instrumentar instrumentalizar isso de uma forma mais eficiente também, né?

**Rafael Leonardo:** total é primeira

**Aurelio Saraiva:** Eh, e fora que é muito mais fácil assim, cara, eu pesquisar, fazer uma uma análise aqui com o Cloud, ó, me lista todas as aplicações que tem salvo o CPF no banco de dados. Cara, é muito mais,

**Rafael Leonardo:** Так.

**Aurelio Saraiva:** é muito mais barato consultar isso no backstage, né, no catálogo, do que eh do que eu dar acesso a WS para pegar a o parâmetro store do banco de dados, conectar, gerar o dup. Olha o custo disso aí, fora o risco,

**Rafael Leonardo:** É,

**Aurelio Saraiva:** porque o a fora porque a credencial que tem lá é de rutin, não tá nem para fazer isso.

**Rafael Leonardo:** pois é, pois é.

**Aurelio Saraiva:** Então assim, é muito mais fácil para gerar scripts de automatização para analisar como é que tá o uso do dos esquemas, né, cara, para mim é sensacional, né?

  
  

### **00:11:51**

  

**Rafael Leonardo:** Вот.

**Aurelio Saraiva:** Eu acho que dá para botar isso no no processo, sim, tá? Eh,

**Rafael Leonardo:** Угуm.

**Aurelio Saraiva:** veio uma forma de gerar isso via via DAMP e fazer autocomit ali do processo. Acho que isso geraria eh mínimo de fricção hoje para operação. A gente coloca um processo lá, ele gera automaticamente persiste isso, né? E depois a gente vê os outros us cases que é de como é que a gente manter o pessoal atualizando a a os comentários, né, e das magra, né, da das colunas e e ver, sei lá, ver reculativo e sei lá, qualquer coisa de gêno, né,

**Rafael Leonardo:** Total.

**Aurelio Saraiva:** bastante coisa

**Rafael Leonardo:** É, não, mas cara, acho que isso, concordo contigo, assim, destrava eh muitas capacidades que, p\*\*\*\*, pro time de Infosco faria muita diferença. Eu tava trocando ideia com eu ontem, eu eh mandei aqueles perrs de Hardeny no no no Cong em parte por conta de alguns achados que a gente teve no contexto do México eh nas últimas semanas e tal. E aí foi curioso porque, p\*\*\*\*, eu achei um idor que o Will me mandou mensagem na hora, ele falou:

  
  

### **00:12:59**

  

**Aurelio Saraiva:** Угуm.

**Rafael Leonardo:** "Mano, eu tinha acabado de achar esse bagulho, eu ia começar a testar, eh, e você já me trouxe com base no tráfego que ele existe. É válido." Pô, mano, como é que você chegou nisso? porque eu tô dando uma volta do c\*\*\*\*\*\*. Eu falei, brother, log de acesso no Cong, salvo no S3, constado Viatina, eh, traces do APM, das apps, eh,

**Aurelio Saraiva:** Угу.

**Rafael Leonardo:** APM do Credita JWT, que agora ele no plugin 2.0, ele tem um esquema de spam eh como parte da da da tri não

**Aurelio Saraiva:** Sì,

**Rafael Leonardo:** do do é do do daquele map bonitinho de

**Aurelio Saraiva:** tr,

**Rafael Leonardo:** enfim eh do do trace e métricas que a gente gera a partir de logs do Cong. Aí eu falei, mano, eu cruzei essas quatro paradas e consegui chegar nisso aqui. Falei: "p\*\*\*\*, isso daqui é pelo amor de Deus, vamos plugar isso nos MCP de Infossec, cara".

**Aurelio Saraiva:** p\*\*\*\*. Tá, tá, tá, tá dando para fazer muita coisa legal aí ultimamente aí de desses mapeamento,

**Rafael Leonardo:** Tá,

**Aurelio Saraiva:** né?

  
  

### **00:14:00**

  

**Rafael Leonardo:** fechou. Mas eu vou seguir com aquela DR,

**Aurelio Saraiva:** Eh,

**Rafael Leonardo:** então vou te mandar o link de novo no just tenha passado. Eh, e aí, p\*\*\*\*, eu essencialmente ainda não tô falando de como a gente vai aferir, eh, essencialmente porque isso isso, ué, eh, porque isso, eh, acho, entendo que não não necessariamente deveria ter um escopo da DR, mas só formalizando que isso vai ser exigido para aplicações que são tier e tier um.

**Aurelio Saraiva:** Угу.

**Rafael Leonardo:** Eh, e aí a gente segue com discutindo a implementação disso no backstage, no developer experience, que diga-se de passagem, eu pretendo retomar o assunto da row do do Pruni de permissão de deploy lá com a Row que não é a Roll governada.

**Aurelio Saraiva:** Угу.

**Rafael Leonardo:** Eh, amanhã, porque hoje eu tava fechando as paradas da Monfle, que o Jeff tinha pedido para me dar um gás e tal, mas enfim. Perí,

**Aurelio Saraiva:** Ага.

**Rafael Leonardo:** amanhã eu volto com tudo,

**Aurelio Saraiva:** Да. Okay. É esse negócio de falando de rollers aí, né? Eh, segunda-feira eu devo devo rodar o script lá com base na planilha lá, né?

  
  

### **00:15:07**

  

**Rafael Leonardo:** tá?

**Aurelio Saraiva:** Aí, eh, eu devo fazer um merge aquele por request analyzer, tá? Que ele vai mudar lá o o speculers da verificação, né? Ou seja, ele passa a verificar pelo squad, ou seja, não mais pelo Tribe e Squad é obrigatório. Então, não importa se a se a Tribe tem um squad, cara, tem que ter um squad vinculado, né? E associado, né?

**Rafael Leonardo:** Boa. Ja.

**Aurelio Saraiva:** Eh, e aí, eh, esse, nesse momento eu só vou alterar o speculer, tá? Da das aplicações, né? Aí no segundo momento, aí eu eh eu vou gerar os GitHub eh Teams, né? E depois disso aí é que eu vou alterar o codeer de todas as as aplicações, tá?

**Rafael Leonardo:** Que dia glorioso,

**Aurelio Saraiva:** Eh,

**Rafael Leonardo:** bolsa de sangue.

**Aurelio Saraiva:** sim, esse não, esse esse dia esse dia vai dar bastante problema. porque as pessoas vão perder o acesso para fazer por request se elas não atualizaram lá, né? Eh, seja a aplicação ou seja o a os vínculos de de sequed, né?

  
  

### **00:16:09**

  

**Aurelio Saraiva:** Mas assim, eh, não tem muito o que fazer, não dá para ficar cutucando todo mundo o tempo inteiro aí, né?

**Rafael Leonardo:** É assim, vai ser uma mudança atômica, uma vez que vai causar algum incômodo, mas que depois a gente vai até esquecer.

**Aurelio Saraiva:** Sim. Depois vai esquecer. Depois a galera vai abrindo PR lá para editar o os codeer lá e ele vai replicando isso no GitHub, né? E a gente tira permissão disso aí, tá?

**Rafael Leonardo:** Boa.

**Aurelio Saraiva:** Eu acho que uma próxima etapa aí, ô Rafa, eh cara, eh, pensando rodar um script no GitHub, tá? Pegar todos os repositórios que estão rodando, eh, estão ativos, pegar todas as rol sets que estão definida, tá? Hol settings e environment e replicar isso pro safe setting lá, sabe?

**Rafael Leonardo:** para começar a gerenciar isso só como código.

**Aurelio Saraiva:** Mandar oi para

**Rafael Leonardo:** para começar a gerenciar isso só como código.

**Aurelio Saraiva:** começar a gerenciar isso só como código, né? Ou o que acontece, né? A gente a gente pode pegar tudo que existe hoje, tá?

  
  

### **00:17:07**

  

**Aurelio Saraiva:** Sem dar o site na nas pessoas e replicar isso pro para lá, sabe? E aí a partir do momento, olha, eh, qualquer mudança faz ali, tá? a gente faz os testes com os dois três repositórios, né, para replicando as regras que existem lá e depois a gente leva para lá esse esse processo aí, tá? Fechando isso aí,

**Rafael Leonardo:** Boa,

**Aurelio Saraiva:** cara, a gente não precisa mais de liberar acesso a diminórios.

**Rafael Leonardo:** boa,

**Aurelio Saraiva:** Então isso remove a capacidade de pessoa de renomear, mudar qualquer coisa do gênero aí, sabe?

**Rafael Leonardo:** boa.

**Aurelio Saraiva:** E tudo passa a ver se p lá, mas preciso ser melhor coordenado, tá? Mas só para acho que acho que é legal.

**Rafael Leonardo:** Não, total. ontem. A, cara, eu até acho que isso não precisa ser tão bem coordenado assim, porque isso já vai gerar um efeito colateral eh imediato que meio que eh É exato isso.

**Aurelio Saraiva:** As pessoas só vão perceber a hora que quem precisar Угуm.

**Rafael Leonardo:** Eh, es vai comentar assim, isso gera um efeito colateral imediato que a partir do momento que você tenta editar, vai ter alguém que vai lá e vai desfazer.

  
  

### **00:18:06**

  

**Rafael Leonardo:** Eh, se a gente, se a gente essencialmente comunicar que a gente vai fazer isso, que a partir de agora entrar o repositório, cara, para quem passou batido na comunicação, tá tudo bem, porque você vai perceber que o que você tá fazendo não dá certo e vai procurar ajuda. É, e aí o que eu ia comentar é na semana passada a galera do Safe Settings lançou uma nova major que incorpora algumas melhorias que eu tinha mandado. Então eles não incorporaram o PR, mas incorporaram a melhoria. É estelionato de código o nome disso, mas tudo bem. Eh, a funcionalidade entrou, é o que importa. O que eu ia comentar, mas essencialmente em torno disso, é, eu criei uma história no Backlog de Foundation pra gente fazer opin na nova Major,

**Aurelio Saraiva:** Угуm.

**Rafael Leonardo:** porque ela traz a capacidade de gerenciar de gerenciar eh novos atributos que foram introduzidos em rules sets eh que não existia na versão que a gente tá rodando atualmente. Eh, e em cima disso, eh, eu posso puxar, criar histórias dependente dessas. Eu vou criar histórias dependentes dessa.

  
  

### **00:19:10**

  

**Aurelio Saraiva:** Угуm.

**Rafael Leonardo:** Eu tô mencionando isso explicitamente pro meu bote que analisa as gravações do Granola depois eh pegar e se transformar em em cardist. Mas eh essencialmente depois de atualizar o Save Serings, a gente já consegue fazer isso agora. Eh, eu consigo ter uma história para que a gente eh faça um dump do que a gente tem

**Aurelio Saraiva:** Угу.

**Rafael Leonardo:** de settings atualmente para dentro do repo do safe settings, eh, respeitando que os times já estão usando nos repositórios. E aí o rollout disso de forma definitiva, ou seja, no modo não dry run, a gente coordena com um comunicado pros times de, ó, gente, por enquanto a gente não removeu o acesso de ninguém, mas vocês têm um acesso virtual, porque a partir de agora isso é gerenciado como código nesse repositório aqui. Isso vai precisar estar documentado, isso é um critério deite. Eh, e aí, enfim, acho que uma vez comunicado e tal e e testado, como você comentou, com uns dois ou três repos, a gente eh a gente muda para esse modelo de gerenciado como infrascode.

  
  

### **00:20:17**

  

**Aurelio Saraiva:** Sim.

**Rafael Leonardo:** 10 de 10.

**Aurelio Saraiva:** Ah, eu acho que é bom porque a gente tem rastabilidade via comit, né? E cara, e não é uma mudança que a galera faz com tanta frequência, sabe? O ponto é que hoje a gente também não tem visibilidade das regras, sabe? Tem um monte de regra conflitante, tem coisas duplicadas, né?

**Rafael Leonardo:** Total.

**Aurelio Saraiva:** Tem gente que verificando ali valida o culó que a própria ruletade global já valida cold,

**Rafael Leonardo:** Exatamente.

**Aurelio Saraiva:** sabe? Então tem várias coisas que são eh repetitivas.

**Rafael Leonardo:** É, não é isso? Vamos. E e às vezes o time não sabe fazer trble shooting porque a pessoa que criou saiu e quem ficou nem sabe o que que é ruet no bit. Tipo, é, é isso. Acho que dá para sear bastante.

**Aurelio Saraiva:** Aí tem aí tem branch protector classic.

**Rafael Leonardo:** É, na verdade todo mundo sabe o que que é branch protection rook. Agora virou branch protection classic e foi substituído em detrimento do Ret que antes era um atributo do organization, agora é um atributo do rap.

  
  

### **00:21:07**

  

**Aurelio Saraiva:** Sei lá, achei que ficou muito bom ali. Eh,

**Rafael Leonardo:** Muito bom.

**Aurelio Saraiva:** tinha muita alimentação lá.

**Rafael Leonardo:** Mas, pô, demorou, demorou. promissor.

**Aurelio Saraiva:** Fechou. Então, o só uma coisa,

**Rafael Leonardo:** Valeu,

**Aurelio Saraiva:** eu abri matéria de você e o Jefferson ali sobre o ambiente de stage, tá? um monte de coisa rodando lá que já não tem mais uso, tá? Eu matei algumas coisas lá, tá? Eu derrubei um spod. Isso. E só que eu derrubei ali que eu tinha certeza era 1000 com só uma única aplicação tinha 350 rodando, que era um modelo

**Rafael Leonardo:** car. Ah, ok, ok. Boa. Eh, vou vou dar uma olhada nisso. Eu vi que essencialmente o Jeff até comentou que a gente pretendia usar o contribuir com GitHub Manager, eh, porque a gente tinha presumido que ele tinha um web rook, que agora a gente aí você comentou que não tem. ele na verdade não é que doulado. Eh,

**Aurelio Saraiva:** Não é que é que ali eu tenho um monte de processo, tem coisas escadeladas, como por exemplo, cara, eh eh sincronalização dos GitHub, sincronalização no no Apple, né?

  
  

### **00:22:12**

  

**Aurelio Saraiva:** algumas coisas relacionado, por exemplo, o tier da aplicação que eu mando pro custom eh property, né, e outras de outras informações, mas essa de arquivar eh especificamente ela não eh existe um script ali que faz isso, mas eu rodo manualmente de vez em quando, né? Eh, mas assim, tem uma regra lá que é, se eu não me engano, acho que é seis meses sem comit, só que eh eu acabo colocando alguma algumas aplicações numa numa block list ali que é tipo, eu extraio namesace com pod do núcleo, né, eh, em produção e eu não arquivo, né,

**Rafael Leonardo:** Uhum.

**Aurelio Saraiva:** porque senão eu vou arquivar eh projetos que estão rodando em produção, né? Então, assim, é um negócio bem manual ali ainda, cara. Não é um negócio tão bem estruturado, não, tá?

**Rafael Leonardo:** Tá. É assim, essencialmente a gente precisa das capacidades que a gente presumiu que o GitHub Manager tinha. Eh, e aí, putz, já tem coisas que a gente sabia, precisaria ir pro pro Safe settings. Eh, enfim, acho que essencialmente eh agir parte do time vai se debruçar nisso nas próximas semanas, mas fechou.

**Aurelio Saraiva:** Fechou, então. Valeu, hein?

  
  

### **A transcrição foi encerrada após 00:23:37**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr