# **ð Observações**  

 out. 22, 2026

## **\[IMPORTANTE\] - Falha PHP (Dexter e ecossistema)**

convidado [Amanda Rieth Torbes](mailto:amanda.torbes@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Guilherme Ryu Kobori](mailto:guilherme.kobori@creditas.com) [Willian Dos Reis](mailto:willian.reis@creditas.com)

Anexos [\[IMPORTANTE\] - Falha PHP (Dexter e ecossistema)](https://calendar.google.com/calendar/event?eid=NXJxOG1qaWdnZjJ1MmQxaW5xODQ3YXFkYjYgYW5hLmx1Y2lhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1CslbYNK1j0KWPr8qx6n9zKh5FWfe1XHAqwsx7jE1isI/edit?usp=drive_web&tab=t.v97das6ouoy2) 

  
  

### **Resumo**

Contextualização do monolito Dexter com vulnerabilidade crítica em PHP e estratégias de mitigação.  
  
**Arquitetura e Legado Dexter**  
Desligamento do sistema Dexter programado para 2027 via migração de contratos.  
  
**Vulnerabilidade Crítica PHP**  
Identificação de falha grave de execução remota de código afetando versões antigas do PHP.  
  
**Mitigação e WAF**  
Reativação de regras na Cloudflare e isolamento da infraestrutura para contenção de riscos.

  
  

### **Decisões**

## **Alinhada**

  - **Abandono da atualização do Dexter em PHP** A equipe determinou o abandono da atualização da versão do PHP no sistema Dexter devido à alta complexidade, focando em barreiras de mitigação e na migração definitiva do ecossistema legado.
  - **Manutenção de regras de bloqueio no WAF** O grupo estabeleceu a manutenção das regras de bloqueio de uploads no WAF da Cloudflare para mitigar vulnerabilidades, aceitando eventuais efeitos colaterais operacionais no fluxo.

  
  

### **Próximas etapas**

  - \[Amanda Rieth Torbes, Guilherme Ryu Kobori, Aurelio Saraiva\] Mapear sistemas PHP: Realizar uma busca exaustiva por instâncias adicionais de aplicações PHP no ecossistema da empresa. Verificar se existem rotas conectando o cartão de benefícios ou outros serviços ao sistema Dexter.
  - \[Renato Zannon\] Compartilhar mitigações: Verificar a existência de documentação sobre as barreiras de mitigação da vulnerabilidade e enviar o link para o grupo.

  
  

### **Detalhes**

**Histórico e Arquitetura do Sistema Dexter**: Ana Lucia explicou o contexto histórico do monolito Dexter, herdado da aquisição da empresa Creditu, comprada no passado para introduzir a Creditas no mercado de benefícios e consignados ([00:02:59](https://docs.google.com/document/d/1CslbYNK1j0KWPr8qx6n9zKh5FWfe1XHAqwsx7jE1isI/edit?ouid=108913238464406425154#heading=h.68uqyxb4prlu)). Ao longo do tempo, diversos microsserviços foram criados ao redor do Dexter com a intenção de substituí-lo, mas a migração completa não ocorreu. Atualmente, o Dexter ainda abriga contratos do produto de consignado legado — cuja migração está sendo realizada por Ana Lucia, Aurélio Saraiva e equipe nesta semana e na próxima — e o produto de antecipação salarial (antecipo), cuja migração para a nova arquitetura está sendo liderada por Amanda Rieth Torbes ([00:05:07](https://docs.google.com/document/d/1CslbYNK1j0KWPr8qx6n9zKh5FWfe1XHAqwsx7jE1isI/edit?ouid=108913238464406425154#heading=h.bdn20i7rh2ae)) ([00:17:32](https://docs.google.com/document/d/1CslbYNK1j0KWPr8qx6n9zKh5FWfe1XHAqwsx7jE1isI/edit?ouid=108913238464406425154#heading=h.5gxu008zbqt1)). A expectativa compartilhada por Ana Lucia é desligar completamente o ecossistema do Dexter até o ano de 2027 ([00:06:16](https://docs.google.com/document/d/1CslbYNK1j0KWPr8qx6n9zKh5FWfe1XHAqwsx7jE1isI/edit?ouid=108913238464406425154#heading=h.sxn3f3vnncdh)). Guilherme Ryu Kobori observou que as novas operações de consignado criadas no ano passado foram desenvolvidas totalmente do zero, sem utilizar o Dexter, o que evitou impactos maiores na crise atual ([00:05:07](https://docs.google.com/document/d/1CslbYNK1j0KWPr8qx6n9zKh5FWfe1XHAqwsx7jE1isI/edit?ouid=108913238464406425154#heading=h.bdn20i7rh2ae)) ([00:20:59](https://docs.google.com/document/d/1CslbYNK1j0KWPr8qx6n9zKh5FWfe1XHAqwsx7jE1isI/edit?ouid=108913238464406425154#heading=h.5un1qwiiw1oh)).

-----

**Detalhes Técnicos da Vulnerabilidade Crítica no PHP**: Renato Zannon apresentou detalhes sobre duas vulnerabilidades críticas de execução remota de código (RCE) que afetam essencialmente todas as versões do PHP existentes desde 2014, classificadas com pontuação CVSS de 9.4. A falha ocorre antes de qualquer código da aplicação rodar, sendo acionada quando o serviço recebe uma requisição POST formatada em \*multipart\* que força a aplicação a consumir memória excessivamente, resultando em um comportamento análogo a estouro de buffer (\*buffer overflow\*) e permitindo a execução arbitrária de código ([00:08:44](https://docs.google.com/document/d/1CslbYNK1j0KWPr8qx6n9zKh5FWfe1XHAqwsx7jE1isI/edit?ouid=108913238464406425154#heading=h.eno19i2c6ubj)) ([00:26:04](https://docs.google.com/document/d/1CslbYNK1j0KWPr8qx6n9zKh5FWfe1XHAqwsx7jE1isI/edit?ouid=108913238464406425154#heading=h.a2m261pus1u6)). Renato Zannon destacou que, embora detalhes completos de exploração ainda não tenham sido totalmente divulgados publicamente, a Amazon Web Services (AWS) relatou tentativas de exploração desde o dia 17 de abril ([00:19:56](https://docs.google.com/document/d/1CslbYNK1j0KWPr8qx6n9zKh5FWfe1XHAqwsx7jE1isI/edit?ouid=108913238464406425154#heading=h.j13qfleay2e9)). Willian Dos Reis comentou sobre a gravidade da situação, ressaltando que o PHP estava há vários meses sem registrar problemas dessa magnitude ([00:00:00](https://docs.google.com/document/d/1CslbYNK1j0KWPr8qx6n9zKh5FWfe1XHAqwsx7jE1isI/edit?ouid=108913238464406425154#heading=h.bgou3xjbk8cs)).

-----

**Inviabilidade de Atualização da Versão do PHP no Dexter**: Aurélio Saraiva e Guilherme Ryu Kobori discutiram a tentativa de realizar a atualização da versão do PHP no Dexter, concluindo que a tarefa é extremamente complexa e inviável a curto prazo ([00:16:09](https://docs.google.com/document/d/1CslbYNK1j0KWPr8qx6n9zKh5FWfe1XHAqwsx7jE1isI/edit?ouid=108913238464406425154#heading=h.9bbly7kho5xr)) ([00:23:40](https://docs.google.com/document/d/1CslbYNK1j0KWPr8qx6n9zKh5FWfe1XHAqwsx7jE1isI/edit?ouid=108913238464406425154#heading=h.tjzx9x8636fp)). Aurélio Saraiva relatou que passou alguns meses tentando atualizar a aplicação para a versão 7.4 do PHP sem sucesso, enfrentando falhas de compilação devido a dependências antigas do PHP e do framework Laravel, além de utilizar uma imagem base do Docker que nem sequer existe mais na comunidade. Diante da impossibilidade de atualizar o sistema rapidamente, a estratégia definida é isolar o Dexter o máximo possível na infraestrutura e acelerar a migração dos contratos remanescentes e dos produtos dependentes ([00:17:32](https://docs.google.com/document/d/1CslbYNK1j0KWPr8qx6n9zKh5FWfe1XHAqwsx7jE1isI/edit?ouid=108913238464406425154#heading=h.5gxu008zbqt1)) ([00:23:40](https://docs.google.com/document/d/1CslbYNK1j0KWPr8qx6n9zKh5FWfe1XHAqwsx7jE1isI/edit?ouid=108913238464406425154#heading=h.tjzx9x8636fp)).

-----

**Mapeamento de Sistemas Afetados e Camadas de Proxy**: Guilherme Ryu Kobori e Ana Lucia discutiram se existem outros sistemas legados rodando em PHP além do Dexter, levantando a hipótese de resquícios como ferramentas antigas do Jenkins ([00:14:03](https://docs.google.com/document/d/1CslbYNK1j0KWPr8qx6n9zKh5FWfe1XHAqwsx7jE1isI/edit?ouid=108913238464406425154#heading=h.e9dcmqqrx0c)). Para mitigar os riscos da vulnerabilidade, Aurélio Saraiva destacou que o Dexter é protegido por aplicações de \*proxy\* e \*gateways\* de API escritos em outras linguagens, como o Buzz (desenvolvido em Groovy) e o Open Benefice (desenvolvido em Kotlin), que fornecem as interfaces de programação de aplicativos (APIs) para empresas de recursos humanos ([00:12:46](https://docs.google.com/document/d/1CslbYNK1j0KWPr8qx6n9zKh5FWfe1XHAqwsx7jE1isI/edit?ouid=108913238464406425154#heading=h.qtkjil4fdz1t)) ([00:24:51](https://docs.google.com/document/d/1CslbYNK1j0KWPr8qx6n9zKh5FWfe1XHAqwsx7jE1isI/edit?ouid=108913238464406425154#heading=h.m6rypteoy764)). Guilherme Ryu Kobori avaliou que rotas internas acessadas pelo \*backoffice\* contam com barreiras estruturais, mas há preocupação com rotas que passam pelo Buzz e chegam diretamente ao Dexter ([00:14:56](https://docs.google.com/document/d/1CslbYNK1j0KWPr8qx6n9zKh5FWfe1XHAqwsx7jE1isI/edit?ouid=108913238464406425154#heading=h.hakrjdc8850s)). Ficou acordado que Amanda Rieth Torbes, Guilherme Ryu Kobori e Aurélio Saraiva farão um levantamento detalhado para garantir que nenhum componente em PHP passe despercebido ([00:18:43](https://docs.google.com/document/d/1CslbYNK1j0KWPr8qx6n9zKh5FWfe1XHAqwsx7jE1isI/edit?ouid=108913238464406425154#heading=h.n4e2r42g239p)) ([00:22:22](https://docs.google.com/document/d/1CslbYNK1j0KWPr8qx6n9zKh5FWfe1XHAqwsx7jE1isI/edit?ouid=108913238464406425154#heading=h.7qx4mmvh9mq1)).

-----

**Estratégias de Mitigação e Filtros no WAF e Gateways**: Renato Zannon e Aurélio Saraiva debateram medidas de mitigação baseadas no bloqueio de requisições maliciosas nas camadas de borda e no \*firewall\* de aplicação web (WAF) da Cloudflare ([00:11:25](https://docs.google.com/document/d/1CslbYNK1j0KWPr8qx6n9zKh5FWfe1XHAqwsx7jE1isI/edit?ouid=108913238464406425154#heading=h.hbyyn8qyf68p)) ([00:28:20](https://docs.google.com/document/d/1CslbYNK1j0KWPr8qx6n9zKh5FWfe1XHAqwsx7jE1isI/edit?ouid=108913238464406425154#heading=h.gi5ft09bk36w)). Como a vulnerabilidade está ligada a requisições do tipo \*multipart\* que forçam consumo de memória, Aurélio Saraiva sugeriu filtrar e normalizar tráfego, bloqueando qualquer tentativa de \*multipart\* fora do padrão esperado, dado que a maioria das APIs utiliza solicitações padrão baseadas em REST e processa apenas arquivos CSV em casos específicos de envio de dados de recursos humanos ([00:24:51](https://docs.google.com/document/d/1CslbYNK1j0KWPr8qx6n9zKh5FWfe1XHAqwsx7jE1isI/edit?ouid=108913238464406425154#heading=h.m6rypteoy764)) ([00:27:14](https://docs.google.com/document/d/1CslbYNK1j0KWPr8qx6n9zKh5FWfe1XHAqwsx7jE1isI/edit?ouid=108913238464406425154#heading=h.9tnn9xdg5q1r)). Renato Zannon informou que reativou regras no WAF da Cloudflare que haviam sido desativadas anteriormente para evitar falsos positivos em uploads de arquivos como XLS e DOCX ([00:28:20](https://docs.google.com/document/d/1CslbYNK1j0KWPr8qx6n9zKh5FWfe1XHAqwsx7jE1isI/edit?ouid=108913238464406425154#heading=h.gi5ft09bk36w)). Ana Lucia e Aurélio Saraiva concordaram que eventuais bloqueios temporários que afetem sistemas legados ou de antecipação trarão impacto financeiro mínimo ou gerenciável, justificando a medida preventiva em prol da segurança imediata ([00:29:25](https://docs.google.com/document/d/1CslbYNK1j0KWPr8qx6n9zKh5FWfe1XHAqwsx7jE1isI/edit?ouid=108913238464406425154#heading=h.v954fxqsl634)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=uAB7eFmIosyuAmVBQ0i6DxIVOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 22, 2026

## **\[IMPORTANTE\] - Falha PHP (Dexter e ecossistema) - Transcrição**

### **00:00:00**

  

**Guilherme Ryu Kobori:** Ne.

**Ana Lucia:** Bom dia, seu Ryu.Esse negócio do PHP, fui eu que implantei isso aí, só porque eu tava falar com você,

**Guilherme Ryu Kobori:** E aí,

**Ana Lucia:** entendeu?

**Guilherme Ryu Kobori:** meu Deus?

**Ana Lucia:** Vamos lá. Aí a da Amanda tá boa, chegou na conclusão rapidinho ali que aurio já tinha também, ó.

**Willian Dos Reis:** Bom dia. Bom dia.

**Ana Lucia:** Oi, William, tudo bom? Bom dia.

**Amanda Rieth Torbes:** É questão que parece que não é simples uma solução.

**Ana Lucia:** Boa. Deixa eu ver quem mais deu aceite, só porque aí a gente vai começar. Aurélio aceitou também. Esperar um pouquinho eles.

**Willian Dos Reis:** Que bomba, hein?

**Ana Lucia:** Não, assim,

**Willian Dos Reis:** Faz tanto tempo que PHP não dava nenhum problema.

**Ana Lucia:** e podia dar em tanta coisa. É logo no PHP que a gente tem o Dexter, mano. Céu,

**Willian Dos Reis:** É, PHP tá uns alguns meses sem aptar nada, nada em nenhum lugar, né? Daí de repente um drop bomb desse tamanho.

  
  

### **00:02:59**

  

**Ana Lucia:** menino, que que loucura, né?

**Willian Dos Reis:** Para mim foi bom porque eu não conhecia o Dexter, né? Então eu comecei a dar uma olhada para ele. Primeira vez que eu vou ter contato.

**Ana Lucia:** Não, assim, a nossa missão é matar esse negócio. A gente tá tentando, entendeu? Não só o Dexter, como todo um ecossistema de umas 40 aplicações.

**Willian Dos Reis:** Nossa.

**Ana Lucia:** Eh, a gente tá indo um dia de cada vez, só dando contexto, até porque a Amanda é nova de Creditas, William não tem essa história. Quantos os meninos vão entrando, vou contando essa história, né? Acreditas, no passado, eu também nem tava aqui.

**Amanda Rieth Torbes:** Что?

**Ana Lucia:** Não me pergunte em que ano foi, mas em ano X do Velho Testamento, eh, acreditas decidiu que queria entrar nesse mercado de benefícios, ou seja, né, de produtos para RHs e acreditas, ela costuma se organizar ao redor das garantias. Então, a gente tem os produtos ao redor do carro, né, auto equity,

**Willian Dos Reis:** Perfeito.

**Ana Lucia:** Autofim e etc.

  
  

### **00:03:53**

  

**Ana Lucia:** Home também, home equity, home rentals, home solution. E eles queriam abrir essa nova vertical de negócio ao redor de salário, relacionamento com RHs e tudo mais.

**Renato Zannon:** A gente simula aqui rapidinho.

**Ana Lucia:** E aí era uma época inclusive que a Creditas fazia muito em quando ela queria entrar num novo nicho, né, que é comprar uma empresa no final do dia, né, simplificando. E a acredita que comprou uma empresa chamada Creditu, que já trabalhava com esse produto, né, de consignado, o antigo consignado, óbvio, né, que era antes do consignado trabalhador e tudo mais. E aí quando acreditas comprou a Credit, vieram as pessoas, os sistemas, tudo, né? Você, você é dessa época aí, Ryu?Ou você entrou depoin?

**Guilherme Ryu Kobori:** Eu peguei, eu entrei um pouco depois da aquisição, acho que no foi no final de 19, eu entrei no começo 2020.

**Ana Lucia:** É. E aí veio com tudo, né? Então o Dexter é dessa empresa ainda da Creditu, tá? E era o repositório principal da solução que existia. E aí ela é tipo um monolitão ali principal, mas ela não vive sozinha.

  
  

### **00:05:07**

  

**Ana Lucia:** Então aí a gente, como todo mundo no mercado, saiu também fazendo o outro extremo dos dos repositórios gigantões, que são os nanoserviços. a gente foi criando vários outros servicinhos que começaram a conectar com o Dexter, porque a nossa ideia era que um dia a gente ia migrar tudo para esses outros serviços e matar o Dexter, mas a gente nunca chegou lá. Aí ano passado chegou um novo produto de consignado numa operação quase camicas e a gente definiu que a gente ia criar o novo produto usando nada do que existia, a gente ia criar tudo do zero. E foi uma ótima decisão porque senão nesse momento a nossa situação estaria muito pior. Então novo consignado não tem nenhum impacto sobre isso. O que que ainda reside no Dexter e nesses outros sisteminhas que orbitam ele? a gente ainda tem os contratos do consignado legado do outro produto, mas que a gente tá essa semana fazendo migração, tirando esses contratos de lá. Então tem uma luz no fim do túnel pra gente matar coisas ali relacionado ao produto do consignado legado.

  
  

### **00:06:16**

  

**Ana Lucia:** Contratação do produto não tem nada, né, rodando ali. É só uma questão mesmo de eh administração desses contratos, de pagamento e algumas coisas que acontecem. Eh, a gente tem um acuplamento do produto de antecipação salarial, que esse produto tá rodando, né, tanto a contratação dele quanto outras coisas. E eu tenho dúvidas, não sei se o cartão de benefícios tem alguma ligação com o Dexter, tá Zan? Enquanto você entrava aí, eu tava só explicando pro William e pra Amanda o que é o Dexter, como vive, do que se alimenta. Então, nesse momento, a gente tá numa,

**Renato Zannon:** como ainda vive, né?

**Ana Lucia:** como ainda vive a Amanda, inclusive tá liderando uma frente na frente de HARTEC que vai eh migrar o antecipo paraa nova arquitetura. A gente tá nesse momento tombando os contratos do legado para service. Eh, então assim, a gente, eu tenho expectativa que 2027, 2027 a gente apague as luzes, tá? Eh, desse negócio, mas a bomba estourou antes, né? Aí, por que que eu chamei essa cola aqui? Só pra gente se alinhar bem rapidinho, tá?

  
  

### **00:07:34**

  

**Ana Lucia:** Eh, entender um pouquinho mais aqui com o Zannone com William, os mecanismos aí que vocês criaram e etc. E Amanda e Ryu,mais pra gente entender na conversa aqui com o pessoal se tem mais algum mapeamento, algum detalhezinho, alguma coisa que a gente precisa fazer que possa estar passando, sabe? Porque eu acho que é assim, atualizar o Dexter é uma missão quase impossível. Nada é impossível nessa vida, mas essa é uma missão quase impossível. Eh, mas o Dexter é um sistema que é o monolitão, mas tem muita coisinha que orbita. o bus que a Amanda encontrou ontem e etc, que eu acho que a gente precisava dar uma passada de pente fino, sabe?

**Renato Zannon:** Posso começar assim comentando bem rápido, acho que sobre a vulnerabilidade em si. Aí o Will vai me complementar com mais detalhes aqui, que ele foi bem mais a fundo que eu. Só gente. Eh, e também um pouco o que que a gente tem de defesa, tá? Eh, a vulnerabilidade em em suma, não tem todos os detalhes assim de exploração ainda publicamente, né?

  
  

### **00:08:44**

  

**Renato Zannon:** Enfim, tem alguns posts, etc., mas ainda tem um pouco de mistério em volta. Mas o resumo da história é, são, na verdade, duas vulnerabilidades críticas, eh, que afetam essencialmente todas as versões do PHP. Eh, salve engano, tá desde ela existe desde 2014, eh, se eu não tô lembrando errado. Eh, e é essencialmente uma vulnerabilidade em que qualquer aplicação escrita em PHP, quando ela recebe um determinado, uma determinada request post formatada de um jeito que force o serviço a consumir memória, dependendo dos padrões, enfim, ali hit spray, etc., Isso consegue eh resultar em uma execução de código remoto, ou seja, ou nar a aplicação, tá? Resumo da história, eh ter acesso a contêiner, enfim, ter acesso total ali executando o código eh a nível da aplicação. Eh, não tem detalhes ainda desse exploit eh com fácil é explorar. Eu vi coisas até meio conflitantes, eh, algumas pessoas falando que é fácil, outras que é muito difícil, que tem outras, eh, proteções que acabam mitigando, mas enfim, o fato é eh é uma vulnerabilidade de CVSS, se engano, é 9.4, quatro, o máximo é 10, tá?

  
  

### **00:10:05**

  

**Renato Zannon:** De criticidade. Então, assim, não é o máximo do máximo, mas tá ali. Eh, são duas vulnerabilidades eh que teve fix essa semana, eh, solto, né, em versões mais recentes do PHP. Eles até chegaram a fazer uns backports para versões mais antigas, eh, mas totalmente sem suporte, eh, e que afeta qualquer aplicação que recebe requests, tá? Eh, essa vulnerabilidade tiga antes de qualquer código da aplicação rodar. Então, independente de framework, se é WordPress, se é lável, se é o que for, não importa, tá? Eh, pelo que a gente tem de report, até a aplicação Hello Word é vulnerável, sem framework nenhum. Então, por isso até que eu falei que meio que não importa quais são os end points da aplicação, porque basta ela receber a request e tentar fazer o parse dela. Então, antes de você perceber que aquele end point não existe, você já foi eh, então, e e a gente sabe que ela depende de um payload post eh, que é multipart, né, que é frequentemente usado para de arquivos, tá? não é necessariamente um arquivo grande, mas sim padrões que forçam a aplicação a alocar mais memória do que ela deveria e aí consegue, enfim, sair para regiões de memória que não deveriam, etc.

  
  

### **00:11:25**

  

**Renato Zannon:** Eh, o que que a gente tem de proteção, tá? Essencialmente o AF da Cloudf, que a gente sabe que não atende a 100% dos casos, tá? Eh, porque por tudo que foi divulgado até agora, essa vabilidade não é 100% mitigável com proxy reverso, com etc. A única solução final mesmo é o upgrade da da versão da PHP. Eh, mas tem mitigações a nível da Cloudfare e tem algumas alguns settings também que o próprio time do PHP eh divulgou que ajudam a diminuir a explorabilidade, tá? Coisas do tipo limite de tamanho de upload, enfim, vou pego lá depois a referência e compartilho com vocês. Eh, mas é isso aí. Acho que na nossa estrutura, eh, parte do desafio é que, como a tava comentando, muito dessa infraestrutura relacionada ao Dex era muito antiga. Então, gente, mas assim, eh, né, graças a um grande esforço, na verdade, do Aurélio de anos atrás, ela está na conta da Fintec hoje, tá tudo bonitinho, a infraestrutura é bastante compartilhada. Antes eu tava até numa conta separada da da TG2 e tal, tinha todo um pipeline separado, então hoje já é protegido pelo cloud, passar pelo Kong, etc.

  
  

### **00:12:46**

  

**Renato Zannon:** Mas usa alguns domínios antigos ainda, né? Tem aquele creditou. WIn que a gente tava falando que é interno e a princípio pelo conseguir validar não tem eh não dá para acessar o Dexa diretamente a partir dali. Eh, mas também tem esse buz.com.br. É, e aí o Rio vai saber me explicar melhor que eu, talvez, mas vou tentar fazer uma palinha. O buz é uma espécie de API gateway, eh, que serve para ecossistema da da Minuto, já tô mostrando os assuntos eh da da Creditud. Eh, e ele em si não é escrito em PHP, mas ele repassa todo o toda a request diretamente para os serviços que estão em PHP, no caso Dex. Eh, então assim, é possível que nessa do buz receber a request, parciar e mandar pra frente, Sim, né, gente, a vulnerabilidade não seja mais explorável? Não sabemos, tá? E na dúvida, eh, a gente tem que colocar todas as mitigações que a gente puder. Não sei se esqueci de algo.

**Ana Lucia:** E aí, eu não sei se o Ryuque tá aqui h muito mais tempo que a coitado, gente.

  
  

### **00:14:03**

  

**Ana Lucia:** A Manda tem um mês e meio de empresa e ela já viveu umas três creditas assim, um mês e meio, tá? Eh, mas R, se você tem informação de que a gente só tem o Dexter em PHP, eu fico com a impressão de que deve ter mais coisa.

**Guilherme Ryu Kobori:** Eu acho que sim, viu? Pelo que eu tenho me lembrar aqui,

**Ana Lucia:** Tem que ver se ainda é alguma coisa que tá no ar,

**Guilherme Ryu Kobori:** eu acho que

**Ana Lucia:** que tá rodando, que tá recebendo tráfego. Mas eu tenho a impressão de que o nosso ecossistema em PHP não é só o Dexter.

**Guilherme Ryu Kobori:** eu acho que talvez não, mas eu acho que talvez a gente tinha, talvez o Jenkins, alguma coisa, mas coisa que já morreu da época da Credit mesmo, porque realmente o Dexter, a ideia do Dexter era um monolito, então tudo era lá dentro. Aí quando veio para acreditos, o pessoal começou a pensar em quebrar em menterviço, só que os novos já nasciam em cot em JV.

**Ana Lucia:** Ah, tá, entendi.

**Guilherme Ryu Kobori:** Então,

  
  

### **00:14:56**

  

**Ana Lucia:** เ Menos pior,

**Guilherme Ryu Kobori:** acho que de fato os novos que começaram a ser criados na sistema de consignado não chegou a usar

**Ana Lucia:** pô.

**Guilherme Ryu Kobori:** PHP.

**Ana Lucia:** Foi a gente que criou o Dudo do Duedu e esses negócios.

**Guilherme Ryu Kobori:** Esse é da Credit.

**Ana Lucia:** Ah, acreditou porque a galera era criativa com os nomes, né? Nossa Senhora. M.

**Guilherme Ryu Kobori:** Eh, uma dúvida que eu fiquei, eh, tem muito end point meio que interno, né, que o pessoal acessa ali pelo backoffice. Isso é alguma barreira de proteção ou não necessariamente?

**Renato Zannon:** É, eh, desde que a gente consiga garantir que a request não chega na aplicação, se não for uma e não tô falando chega na aplicação e a aplicação rejeita, tá? É,

**Guilherme Ryu Kobori:** Uhum.

**Renato Zannon:** não chega estruturalmente na aplicação eh de por caminhos públicos

**Guilherme Ryu Kobori:** Ah, tá.

**Renato Zannon:** nenhum.

**Guilherme Ryu Kobori:** É, eu entendo que tirando um exploit de conseguir pegar uma credencial do Buz, o Buz meio que barraria e e não chegaria porque como o Buz não é em PHP, ele não seria afetado, registraria.

  
  

### **00:16:09**

  

**Renato Zannon:** Sim, mas é aquilo, do tipo, se tiver algum caminho não autenticado que passa pelo buz e bate no Dexter, eh, e aqui eu acho que a gente tem que considerar também eh end points que autenticado como RH você pode explorar, tá?

**Guilherme Ryu Kobori:** É, acho que esse é o principal medo mesmo.

**Renato Zannon:** ou mesmo que seja trivial criar uma conta, por exemplo. Não sei se tem casos, por exemplo, cria uma conta e aí através desse end point aqui, esse end point, sei lá, bate uma elegibilidade, qualquer coisa assim no Dexter.

**Guilherme Ryu Kobori:** M.

**Amanda Rieth Torbes:** A gente tá descartando eh o update do Dexter que vocês já sabem que ser complexo ou não. Só para entender,

**Ana Lucia:** Eu tô descartando,

**Amanda Rieth Torbes:** a ideia é a gente fazer todos os casos de mitigação,

**Ana Lucia:** tá, Amanda?

**Amanda Rieth Torbes:** tá? Tá.

**Ana Lucia:** Eh,

**Amanda Rieth Torbes:** Então a gente vai pra barreira de mitigação da dos que o Z não comentou.

**Ana Lucia:** porque assim, é que o Aurélio não conseguiu entrar, mas minha visão pra gente fazer uma atualização do PHP no Dexter, a gente tá falando de trabalho de semanas que s meses e com grande risco de falhar.

  
  

### **00:17:32**

  

**Ana Lucia:** Não sei, Rio, se eu tô sendo pessimista demais. De repente Rio fala assim: "Não, já comigo aqui, ó, meio-dia tá pronto". Aí eu tá bom, né?

**Guilherme Ryu Kobori:** É, eu tava ditando aqui, acho que o Aurélio já tentou fazer isso duas vezes em duas momentos diferentes e o negócio era era trabalho. M.

**Ana Lucia:** Eu acho que minha visão, eu acho que nesse momento a gente tem que criar Yeah. barreiras e acelerar os movimentos de tirar os sistemas, as coisas que a gente tem lá. Então, essa semana até semana que vem eu fico, entre aspas, tranquila com os contratos que a gente vai migrar até o final da semana que vem. Todos os contratos. Deveríamos migrar até segunda-feira, né? Mas no pior cenário, até final da semana que vem, os contratos do consignado foram migrados. Eh, sobraria meio que o antecipo pendurado nisso aí, Amanda, é o que a gente tem previsto esse quarter para fazer, fazer a migração do antecipo, que ontem vocês já tiveram agenda com Aurélio e tudo.

**Amanda Rieth Torbes:** Mhm.

  
  

### **00:18:43**

  

**Ana Lucia:** Você sabe, Rus, tem alguma coisa de cartão pendurada no Dexter?

**Guilherme Ryu Kobori:** Eu acho que não.

**Ana Lucia:** M.

**Guilherme Ryu Kobori:** Eu acho que muito pouco, porque o cartão já usa base de persons, tem VRVAP lá separado. Eu acho que ele, o front é o mesmo, mas ele já usa outras bases.

**Ana Lucia:** Beleza.

**Amanda Rieth Torbes:** Так.

**Ana Lucia:** Que que a gente consegue ficar de tio? Amanda. Talvez puxar o Jonatas ali no time para te ajudar,

**Amanda Rieth Torbes:** Угуm.

**Ana Lucia:** não sei. Mas talvez juntar ali com Rio hoje, só pra gente fazer uma geral, dar um double check se tem mais alguma coisa em PHP que tá passando. É, se de repente a gente acha que não, mas tem alguma rota ainda conectando o cartão de benefícios com Dexter, alguma coisa assim, só pra gente garantir que o que a gente tá endereçando até agora é tudo que realmente precisa ser endereçado, sabe? Só a gente precisa fazer mais alguma coisa.

**Amanda Rieth Torbes:** Tá. É basicamente fazer o mapeamento completo, né?

  
  

### **00:19:56**

  

**Amanda Rieth Torbes:** Tá. Esses itens não que tu comentou que são as possíveis barreiras, desculpa, mas eu não vi. Tá escrito naquele chat já.

**Renato Zannon:** Não tenho certeza. Vou confirmar aqui. Se não tiver,

**Amanda Rieth Torbes:** Tá.

**Renato Zannon:** eu mando o link.

**Amanda Rieth Torbes:** Tá. Porque imagina que hoje ao longo do dia também a gente vai possivelmente descobrir mais coisas. saiu ontem no final do dia.

**Renato Zannon:** Foi ontem de manhã, eu ou anteontem,

**Amanda Rieth Torbes:** Угу.

**Renato Zannon:** no final do dia,

**Willian Dos Reis:** ontem de manhã, de maneira mais pública assim, acessível a todo mundo.

**Renato Zannon:** né? É que foi ontem que foi lançado os fixes, né? Porque essa essa vulnerabilidade ela tava sobre embargo. Eh, supostamente ela não era para ter sido divulgada até os fixes saírem, mas teve empresas que quebraram o embargo, então ela tava meio no background antes de ter qualquer tipo de correção. Eh, e aí ontem saíram as correções e aí foi a publicização mesmo. É, a WS divulgou que desde o dia 17 eles estão vendo tentativas de exploração.

  
  

### **00:20:59**

  

**Renato Zannon:** Co?

**Amanda Rieth Torbes:** Ah, quem quem vai explorar vai descobrando todo mundo, né? Tá bom. Eu vou sim, vou ter que chamar o Tiana vai chamar alguém do time, daí a gente vai também alinhando ele durante o dia. É, é pesero, né, Nal? Tô entendendo.

**Ana Lucia:** Sim, é isso.

**Amanda Rieth Torbes:** Beleza.

**Ana Lucia:** Se eu precisar ajudar vocês em alguma coisa, puderem ajudar, vocês me avisam. Eh, mas é aquilo, eu notifiquei ali as duas áreas de negócio, tá? De consignado aí de HARTEC sobre possíveis efeitos colaterais da gente mexendo nesse negócio aí.

**Aurelio Saraiva:** Gente, desculpa, cheguei, tava com outro call externo.

**Ana Lucia:** o pai da decisão do por a gente não tá sofrendo mais com isso agora

**Amanda Rieth Torbes:** M. M.

**Ana Lucia:** assim que não tá pior. Foi horário que falou assim: "A gente não vai escrever o novo consignado em nada do que existe aqui". E aí por causa disso agora a gente não tá com problema em consignar.

**Aurelio Saraiva:** Então que maravilha,

**Renato Zannon:** F.

  
  

### **00:22:22**

  

**Aurelio Saraiva:** né?

**Ana Lucia:** Já pensou?

**Aurelio Saraiva:** O não, se tivesse escrito novo conseguado ali já era, né? Já teria sido alvo de eh de sabotagem do governo.

**Ana Lucia:** A gente sentava, chorava.

**Aurelio Saraiva:** Eh, a gente decidiu alguma coisa aqui nessa reunião?

**Ana Lucia:** Não, assim, só Riu e Amanda. Manda, acho que vai pedir ajuda ali do time para fazer só um levantamento, ver se realmente não tem mais nada em PHP rodando no nosso ecossistema. É, o zelador vai reescrever aí e a

**Aurelio Saraiva:** Não, nem é minérico.

**Ana Lucia:** gente só vê se não tem nenhuma perninha desse levantamento todo que tá faltando, Aurélio. Mas o que eu tava falando pro pessoal é, eh, acho praticamente inviável a gente fazer uma atualização no Dexter e a gente vai ter que rodear de contornos, né? No paralelo, a gente tá tentando matar esse negócio. Amanda tá liderando à frente que vai reescrever o antecipo, que você participou da conversa ontem. Pessoal, entre essa semana e semana que vem termina de migrar os contratos do legado e aí essas coisas todas no final vão habilitando a gente realmente matar esse ecossistema, né?

  
  

### **00:23:40**

  

**Ana Lucia:** Yeah.

**Aurelio Saraiva:** Uhum. É, o Dex é quase é bem difícil fazer a migração, tá? Eh, ele tá usando uma versão do do Docker, tá? que roda aquela versão do PHP, que ela nem existe mais na comunidade. E toda vez que a gente tenta subir, nem que seja eh uma versão pequeninha para cima, ele já não já não compila, já não funciona. Ou seja, ele eh tanto é que se se a gente perder a imagem base que foi utilizada, por isso que ele tem um lased ali, né, e usa como própria base de compilação, eh a aplicação já não funciona, porque assim, aí eu tenho umas dependências aleatórias lá do do PHP, que elas também não compilam. Eh, fora toda a estrutura de código do Lavarel que tá e Lavarel, né, tá que tá desatualizada também algum tempo, né? Então eu fiquei alguns meses tentando fazer update dessa daí tentando subir pro 7.4 e eu não consegui. Eu falhei miseravelmente aí nessa nesse processo, tá? Então é é bem complexo. E aí o que a gente fez foi tentar isolar o Dexter o máximo possível dentro da infraestrutura, trazendo pra infraestrutura do núcleo, né?

  
  

### **00:24:51**

  

**Aurelio Saraiva:** eh, em si, só que aí a gente tem aquela a a alguma algumas aplicações que elas servem de proxy aí, como a gente comentou, né? Tem o Buzz aí, eh, e não só o Buz, tá? Eu lembrei que tem uma outra aplicação chamado Open eh Open Benefice, que também serve de proxy pro, eh, pro pro Dexter, tá? Eh, essa parte open Ben são as IP que são fornecidas pro eh pras empresas de R. e Tótolos, né? Eles que usam essa essa camada aí de autenticação. Essa essas aplicações na ponta elas estão em cotlin já, né? Eh, exceto buz ali, que se não me engano acho que é eh Grove, eu acho que é isso, não lembro agora exatamente, né? E eu não sei assim, eh, recrever me parece complicado, né? Mas eu queria saber se o que que a gente poderia fazer, por exemplo, nessas camadas que são prox, né? se a gente consegue filtrar alguma coisa ali que empeça chegar até o PHP com a vulnerabilidade, né? Eh, tipo, eu não cheguei a entender na vulnerabilidade o que que tá sendo eh explorado, sabe?

  
  

### **00:26:04**

  

**Aurelio Saraiva:** Eh, ser algum PEF, algum R específico, né? Saber o que que a gente pode mitigar, né? chegar essa informação até a aplicação.

**Renato Zannon:** não foi divulgado em detalhes, tá? Acho que em parte é a dificuldade, mas o resumo é eh existem formatos de upload específico aí, por tudo que eu vi até agora aí, não sei se ver algo diferente, é relacionado a requests multipart. Eh, não vi nada fora de request multipartir mais memória do que ele deveria.

**Aurelio Saraiva:** Угу.

**Renato Zannon:** Isso gera vulnerabilidades ali análogas ao buffer overflow, tá? eh, e que fazem com que o processo escreva em regiões de memória que não deveria, o que pode fazer com que ele escreva instruções que vieram no upload, como se fosse código dele. Yeah. mesmo. E aí, por conta disso, ele começa a executar código arbitrário que veio na request.

**Aurelio Saraiva:** Tá,

**Renato Zannon:** Resumo da história,

**Aurelio Saraiva:** então você tá,

**Renato Zannon:** tentando simplificar isso. Eh, então são uploads,

**Aurelio Saraiva:** então seria mais ou menos de parte então

**Renato Zannon:** são multiparts, são multiparts, não necessariamente multiparts imensos, tá?

  
  

### **00:27:14**

  

**Renato Zannon:** Eh, pelo que eu vi, tem padrões que podem fazer multipartes pequenos, mas que forçam o PHP a consumir muita memória para processar eles. Eh, a gente não tendo tipo um formato específico, tá? porque pelo jeito tem várias formas de explorar. Eh, mas são são requests multip. Eh, é bem possível, tá, que ao passar pelo pelo parse de eh outras camadas,

**Aurelio Saraiva:** Угу.

**Renato Zannon:** esse upload já não se aplique mais, tá? Aliás, essa vabilidade já não se aplique mais. Não sabemos porque não tem os detalhes, tá? É. E não precisa ser um PEF em que a aplicação está esperando um upload, tá? Não precisa nem ser algo que a aplicação reconheça, porque a vulnerabilidade ela tga no processo de parciar request.

**Aurelio Saraiva:** Uhum. Tá. Eh, eu não eh teria que dar uma analisada aí se a gente se tiver multipar deve ser pouquíssimos casos, né? A gente tá falando de pis basicamente rest, né? Então as que são IPI, elas geralmente estão muito pontuais, é tipo do port RH, alguma coisa que vem do admin, né?

  
  

### **00:28:20**

  

**Aurelio Saraiva:** O upload de CSV, coisas assim, né? N nessas estruturas. Tirando isso, é tudo piest padrão, né? Então daria pra gente filtrar, né? e normalizar algumas coisas aí, né? E aí rebloquear qualquer outra coisa que qualquer outra tentativa de multiparte em alguma coisa fora do fora do esperado, né?

**Renato Zannon:** Pô, faz sentido. É o que o que a gente já fez é tinha uma regra, tem ainda na verdade eu desativei lá na Cloudfare que tem uma lista,

**Aurelio Saraiva:** Угуm.

**Renato Zannon:** se engana são quatro PFs, quatro ou cinco PEFs do BU em que o AF é desativado e são justamente PEFs de upload porque o AF tende muito a a dar fal positivo em upload, tá? Ele, por exemplo, você manda um XLS, ele reconhece como se fosse uma tentativa de injeção de código e bloqueio. Eh, então isso eu tava desativando o AF nessas PEFs, eh, eu reativei essa regra, tá? Então a gente, e na cloud tem algumas mitigações que falam que não são 100%, mas atendem a a ajudar a mitigar a vulnerabilidade.

  
  

### **00:29:25**

  

**Aurelio Saraiva:** Ah, tá.

**Renato Zannon:** Então o que pode acontecer de side effectivos que até ontem a gente conseguia fazer upload normal agora passem a ser rejeitados e retornem 403.

**Aurelio Saraiva:** Tá. Ah, me parece OK. Eh, o side effect, mesmo que ocorra um problema no antecipo aí, né? Acho que o impacto aí ainda é baixo, né? tipo dessa dessa informação.

**Ana Lucia:** Ah, tem ainda coisas relevantes. Eu tava falando pro pessoal, é um produto que tem a sua relevância e que a gente tá investindo agora nele, mas eu já avisei paraas áreas de negócio, tá? o que tá acontecendo. Eh, e quem for vai ter que ajudar a gente nesses contornos e esses contornos podem gerar efeitos colaterais no produto de antecipo e no legado, coisa de portal. Eh, vamos ficar de olho ali em CX, né? Se se vem alguma reclamação que a gente não tem expectativa, ficar de olho nos sistemas e se chegar alguma coisa que realmente tá trazendo um grande impacto, depois a gente senta e reavalia, tá? Угуm.

**Renato Zannon:** Na minha experiência, é mais comum que esse esses bloqueios sejam em XLS e Doc X, tá?

  
  

### **00:30:35**

  

**Renato Zannon:** Eh, que tem XML internamente, enfim.

**Ana Lucia:** Угуm.

**Renato Zannon:** Eh, CSV a imagem é muito pouco provável que dê problema.

**Ana Lucia:** Угуm.

**Aurelio Saraiva:** É, e a gente não recebe imagem. não deveria receber doc X também.

**Ana Lucia:** Угуm.

**Aurelio Saraiva:** Então assim, qualquer coisa diferente de um CSV deveria ser bloqueado praticamente.

**Renato Zannon:** É, é que assim estava desativado e isso, essa desativação foi provavelmente porque já teve problema no passado. Aí eu não sei se esses end points continua existindo, enfim, mas regra tava lá.

**Aurelio Saraiva:** É, mas é que tá, mas é que pode ser que esteja rolando do consignado, tá? Eh, assim, a minha opinião, acho que dá para manter o bloqueio agora e a gente acompanhar e resolver pontualmente onde que onde que foi, sabe? Porque assim, eh, diferente do modelo anterior que tinha consignado, né? Eh, consignava causava impacto financeiro pra gente ainda, né?

**Ana Lucia:** M.

**Aurelio Saraiva:** eh, eu bloquear o consignado eh temporariamente por duas horas, porque alguém tentou ali, isso não vai causar um impacto financeiro pra gente, porque assim, é um produto que nem gera tanto lucro assim, tem uma taxa ali que a gente ganha por um antecipio, mas assim, eh, a gente vai ali, identifica e resolve, né, e e a pessoa tenta novamente, né? Não me parece um problema tão grande. E isso não impacta cartão de benefícios, né?

**Ana Lucia:** Tá bom. Eh, Aurélio, você me ajuda então, eh, junto com o Ryu.Aí a Amanda vai ver se ela puxa, se ela puxa alguém ali do time, só pra gente dar essa passada de pente fino, ver se a gente não encontra mais nada. Pode ser?

**Aurelio Saraiva:** Sim.

**Ana Lucia:** E aí no final do dia a gente vai se falando ali. A gente tenta tá ir falando assim que mesmo, tá pessoal? Se se a gente achar que tem necessidade de qual a gente po. Obrigada, viu? Beijo. Ciao. Ciao.

**Renato Zannon:** Valeu,

**Aurelio Saraiva:** Ciao.

**Amanda Rieth Torbes:** Beleza, gente.

**Guilherme Ryu Kobori:** Vai,

**Renato Zannon:** Yeah.

**Guilherme Ryu Kobori:** F. M.

  
  

### **A transcrição foi encerrada após 00:32:42**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr