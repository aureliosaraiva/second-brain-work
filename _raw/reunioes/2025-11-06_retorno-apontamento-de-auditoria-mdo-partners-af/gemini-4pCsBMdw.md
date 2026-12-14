# ð Anotações  

 6 de nov. de 2025

## Retorno apontamento de auditoria - MDO partners / AF

Convidados [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Stephanie Focking](mailto:stephanie.focking@creditas.com.br) [Fabricia Doria](mailto:fabricia.doria@creditas.com) [Daniela Cristina Guidugli](mailto:daniela.guidugli@creditas.com) [Idamar Bochnia](mailto:idamar.bochnia@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Daniela Borges](mailto:daniela.borges@creditas.com) [Igor Oliveira](mailto:igor.oliveira@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Pedro Correia](mailto:pedro.correia@creditas.com) [Camila Rodrigues Fernandes](mailto:camila.rodrigues1@creditas.com) [~~Pedro Freitas~~](mailto:pedro.freitas@creditas.com.br)

Anexos [Retorno apontamento de auditoria - MDO partners / AF](https://www.google.com/calendar/event?eid=MmNoaGVuZ3Fqb2hkb2RkZDl2bHBlNmp1anYgc3RlcGhhbmllLmZvY2tpbmdAY3JlZGl0YXMuY29tLmJy) [1. Vulnerabilidades na segurança de acesso ao cadastro e dados de comissões](https://docs.google.com/document/d/17_CYDTcb2KLJt7JLldK0NFLuIOQlShMAeSZnLyDTuuA/edit?tab=t.0) 

Registros da reunião [Transcrição](?tab=t.mya0re8u167j) 

  

### Resumo

Stephanie Focking, Marcos Masuchi, Idamar Bochnia, Igor Oliveira, Daniela Borges, Eduardo Maçan, Pedro Correia, Aurelio Saraiva e Ana Lucia discutiram os apontamentos de Produto, focando na construção de permissionamento para as aplicações MDO Autofim, Comissions e Parceiros. Eles concordaram em migrar o MDO Autofim para o portal de operações e descontinuá-lo em longo prazo, com prazo para migração até 31 de março de 2026, sendo que Aurelio Saraiva confirmou que a migração já estava em testes no *backoffice*. Foi esclarecido que, embora a migração resolva a gestão de acessos via IAM para Comissions e Parceiros, a granularidade por *feature* precisa ser implementada individualmente, sendo o plano de ação a realização de um mapeamento para entender o nível de granularidade necessário.

### Detalhes

  - **Organização da Reunião e Participantes** Stephanie Focking informou que uma pessoa recusou o convite e não respondeu a mensagem de ontem. Marcos Masuchi sugeriu que eles começassem sem o ausente e passassem os pontos, enviando um plano prévio e atualizando posteriormente. Idamar Bochnia e Igor Oliveira se juntaram à reunião, e Idamar Bochnia avisou que a F não conseguiria entrar. Stephanie Focking confirmou que tinham representantes de cada área para dar início à discussão ([00:01:08](https://docs.google.com/document/d/1ureTsynFJpNh1x3i8QEsbDxjfOnKKc8q_N04pCsBMdw/edit?ouid=108913238464406425154#heading=h.eitmkjls2uiv)).
  - **Revisão dos Apontamentos de Produto e Permissionamento** Stephanie Focking iniciou a discussão sobre os apontamentos de Produto, que incluíam a necessidade de construir a funcionalidade de permissionamento nas aplicações MDO Autofim, Comissions e Parceiros. Daniela Borges sugeriu que, para o MDO Autofim, havia duas possibilidades: migração para o portal de operações ou a eliminação do sistema, visto que seu uso já é bem menor ([00:01:08](https://docs.google.com/document/d/1ureTsynFJpNh1x3i8QEsbDxjfOnKKc8q_N04pCsBMdw/edit?ouid=108913238464406425154#heading=h.eitmkjls2uiv)). Eduardo Maçan mencionou a possibilidade de um "plano C", notando que o uso primário para consultas já mitigava o risco de pessoas terem permissão de modificação ([00:02:40](https://docs.google.com/document/d/1ureTsynFJpNh1x3i8QEsbDxjfOnKKc8q_N04pCsBMdw/edit?ouid=108913238464406425154#heading=h.g4dem96x0zpf)).
  - **Status da Migração para o Portal de Operações** Igor Oliveira informou que a migração do MDO Autofim para o portal de operações já estava parcialmente estabelecida, com alguns usuários em teste. Daniela Borges corrigiu uma informação, esclarecendo que o MDO Autofim permite a alteração de dados cadastrais de renda ([00:02:40](https://docs.google.com/document/d/1ureTsynFJpNh1x3i8QEsbDxjfOnKKc8q_N04pCsBMdw/edit?ouid=108913238464406425154#heading=h.g4dem96x0zpf)). Igor Oliveira, Stephanie Focking e Daniela Borges confirmaram que Comissions e Parceiros já haviam migrado para o portal de operações, integrando-se e passando pelo controle do IAM. Pedro Correia levantou a questão sobre quando o levantamento/auditoria foi realizado, pois muitos apontamentos sobre permissionamento no MDO de Parcerias já haviam sido resolvidos, sendo este controlado pelo time de IAM ([00:03:59](https://docs.google.com/document/d/1ureTsynFJpNh1x3i8QEsbDxjfOnKKc8q_N04pCsBMdw/edit?ouid=108913238464406425154#heading=h.kw1j62n8d0nk)).
  - **Planos de Ação e Prazos para MDO Autofim** Marcos Masuchi e Daniela Borges definiram o plano para o MDO Autofim: migração para o portal de operações e eventual descontinuação em longo prazo. Após discussão com Stephanie Focking, eles estabeleceram que o prazo para essa migração, que inclui a segmentação de perfis a ser feita pelo time de autofim, seria o final de março, especificamente 31 de março de 2026, embora com a intenção de concluir o quanto antes ([00:06:30](https://docs.google.com/document/d/1ureTsynFJpNh1x3i8QEsbDxjfOnKKc8q_N04pCsBMdw/edit?ouid=108913238464406425154#heading=h.51f0h4gog74w)) ([00:15:18](https://docs.google.com/document/d/1ureTsynFJpNh1x3i8QEsbDxjfOnKKc8q_N04pCsBMdw/edit?ouid=108913238464406425154#heading=h.s2kiy89k5tk1)). Aurelio Saraiva confirmou que a migração do MDO Autofim já estava funcionando no *backoffice* do portal de operações com duas pessoas da operação fazendo testes, e a operação inteira poderia ser migrada em breve ([00:16:14](https://docs.google.com/document/d/1ureTsynFJpNh1x3i8QEsbDxjfOnKKc8q_N04pCsBMdw/edit?ouid=108913238464406425154#heading=h.kokloi76d2rn)).
  - **Detalhes Técnicos do Permissionamento no Portal de Operações** Eduardo Maçan questionou se o portal de operações garantiria granularidade por função, e Stephanie Focking e Aurelio Saraiva esclareceram que o portal de operações garante a autenticação e a estrutura de papéis (*roles*), mas a implementação do controle de acesso, a granularidade e a orquestração da permissão de cada *feature* precisam ser feitas dentro do MDO específico (o "ifzinho" tem que ser feito do outro lado) ([00:08:33](https://docs.google.com/document/d/1ureTsynFJpNh1x3i8QEsbDxjfOnKKc8q_N04pCsBMdw/edit?ouid=108913238464406425154#heading=h.i5jjaectnpyd)). Aurelio Saraiva destacou que o rastreamento (*tracking*) de atividades é ganho automaticamente com a migração. Stephanie Focking marcou Aurelio Saraiva para finalizar o texto sobre o portal de operações, dado o *expertise* delu ([00:09:47](https://docs.google.com/document/d/1ureTsynFJpNh1x3i8QEsbDxjfOnKKc8q_N04pCsBMdw/edit?ouid=108913238464406425154#heading=h.x430s3h5bwnd)).
  - **Abordagem da Auditoria e Granularidade em Comissions e Parceiros** Ana Lucia argumentou que a resposta deveria se concentrar nos apontamentos de auditoria, e não necessariamente nas recomendações, pois a equipe pode ter soluções melhores ou já implementadas ([00:17:25](https://docs.google.com/document/d/1ureTsynFJpNh1x3i8QEsbDxjfOnKKc8q_N04pCsBMdw/edit?ouid=108913238464406425154#heading=h.kk55d4r1hz5h)) ([00:20:00](https://docs.google.com/document/d/1ureTsynFJpNh1x3i8QEsbDxjfOnKKc8q_N04pCsBMdw/edit?ouid=108913238464406425154#heading=h.r3ya4wjqgqf8)). Idamar Bochnia contrapôs, dizendo que a auditoria espera respostas sobre as recomendações, incluindo o que será feito e quando ([00:18:49](https://docs.google.com/document/d/1ureTsynFJpNh1x3i8QEsbDxjfOnKKc8q_N04pCsBMdw/edit?ouid=108913238464406425154#heading=h.skwfvnss2mjo)). Aurelio Saraiva explicou que a migração para o portal de operações permitiu a criação de grupos de permissões mais específicos, resolvendo o apontamento de acessos diluídos ou indiretos por grupos de times ([00:21:06](https://docs.google.com/document/d/1ureTsynFJpNh1x3i8QEsbDxjfOnKKc8q_N04pCsBMdw/edit?ouid=108913238464406425154#heading=h.wgme29c2sf0t)) ([00:23:20](https://docs.google.com/document/d/1ureTsynFJpNh1x3i8QEsbDxjfOnKKc8q_N04pCsBMdw/edit?ouid=108913238464406425154#heading=h.qzdhtdzch6jz)). Em Comissions, já existem dois níveis de granularidade (visualização e edição) ([00:12:28](https://docs.google.com/document/d/1ureTsynFJpNh1x3i8QEsbDxjfOnKKc8q_N04pCsBMdw/edit?ouid=108913238464406425154#heading=h.2f0a50c1gz6q)) ([00:24:10](https://docs.google.com/document/d/1ureTsynFJpNh1x3i8QEsbDxjfOnKKc8q_N04pCsBMdw/edit?ouid=108913238464406425154#heading=h.ev22d8k6l1ut)).
  - **Necessidade de Mapeamento e Definição de Granularidade** Stephanie Focking, Daniela Borges e Aurelio Saraiva discutiram a granularidade em Comissions e Parceiros, concluindo que, embora a migração e a gestão de acessos resolvam o problema a curto prazo, a granularidade precisa ser melhorada ([00:24:10](https://docs.google.com/document/d/1ureTsynFJpNh1x3i8QEsbDxjfOnKKc8q_N04pCsBMdw/edit?ouid=108913238464406425154#heading=h.ev22d8k6l1ut)). Aurelio Saraiva afirmou que a auditoria não dita a granularidade, mas sim as necessidades da área de SEC e as regras internas ([00:25:24](https://docs.google.com/document/d/1ureTsynFJpNh1x3i8QEsbDxjfOnKKc8q_N04pCsBMdw/edit?ouid=108913238464406425154#heading=h.1gjzw02r048y)). A sugestão final foi colocar como plano de ação a realização de um mapeamento para entender o nível de granularidade necessário e definir possíveis ajustes ([00:26:30](https://docs.google.com/document/d/1ureTsynFJpNh1x3i8QEsbDxjfOnKKc8q_N04pCsBMdw/edit?ouid=108913238464406425154#heading=h.gzzgom5noymm)).
  - **Próximos Passos e Fechamento da Reunião** Marcos Masuchi, Stephanie Focking e outros participantes precisaram sair para o comitê de autofim. Stephanie Focking se comprometeu a enviar o plano prévio de forma consolidada no período da tarde ([00:26:30](https://docs.google.com/document/d/1ureTsynFJpNh1x3i8QEsbDxjfOnKKc8q_N04pCsBMdw/edit?ouid=108913238464406425154#heading=h.gzzgom5noymm)). Pedro Correia informou que a parte do texto referente ao MDO de Parceiros estava pronta e que não era necessária outra rodada de discussões sobre esse tema. Stephanie Focking, Pedro Correia e Ana Lucia concordaram em fechar rapidamente o texto de Produto ([00:27:28](https://docs.google.com/document/d/1ureTsynFJpNh1x3i8QEsbDxjfOnKKc8q_N04pCsBMdw/edit?ouid=108913238464406425154#heading=h.2wiedgy7m4y7)), e Idamar Bochnia confirmou que a parte de IAM já estava compilada .

### Próximas etapas sugeridas

  - Daniela Borges e Aurelio Saraiva combinarão o prazo para a migração do MDO de Autofim para o portal de operações.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=I0m_nQ8RmyrabYgTeIPdDxISOAIIigIgABgFCA&detailid=unspecified)

# ð Transcrição  

 6 de nov. de 2025

## Retorno apontamento de auditoria - MDO partners / AF - Transcrição

### 00:00:00

   
**Stephanie Focking:** recusou e ele não respondeu minha mensagem de ontem.  
**Marcos Masuchi:** Ele tá mal. Acho que ele tá doente.  
**Stephanie Focking:** É bom.  
**Marcos Masuchi:** É, é.  
**Stephanie Focking:** A gente vê se a gente, eu acho que a gente consegue tocar sem ele.  
**Marcos Masuchi:** Vamos passando, vamos passando. Quando, quando entrar a turma, a gente passa ponto a ponto e aí o que faltar, a gente a gente manda hoje um plano prévio e vai atualizando depois.  
**Stephanie Focking:** Boa. Isso. Fechado. Oi, maçã.  
**Marcos Masuchi:** Ма  
**Eduardo Maçan:** eu tô tava lendo o documento aqui que acho que eu entrei nessa nesse tópico em cima.  
**Stephanie Focking:** Eu falei com a Dani, aí ela falou que ela tocava ali do lado de de engenharia e alinhava com você.  
**Eduardo Maçan:** Tá, tá.  
**Stephanie Focking:** Então, por isso que eu nem te chamei aí, dáo.  
**Eduardo Maçan:** Não é que eu acabei tendo que ganhar contexto de de última hora aqui, né?  
**Idamar Bochnia:** Bom dia.  
**Eduardo Maçan:** Ela tá ela tá com esse papo também.  
**Idamar Bochnia:** Bem, então, eu acho que a já a Oi, bem, Igor.  
**Marcos Masuchi:** E aí, Gor?  
   
 

### 00:01:08

   
**Stephanie Focking:** Mais uns minutinhos, tá?  
**Idamar Bochnia:** A F acabou de avisar que ela não vai conseguir entrar nessa aqui. Se vocês quiserem ir em frente, Так.  
**Stephanie Focking:** É, acho que a gente Boa, vamos que a gente já tem representante de cada área.  
**Marcos Masuchi:** Vamos começando  
**Stephanie Focking:** Eh, gente, eu eu compartilhei aqui o documento. Minha ideia é passar aqui pelos pontos de cada área e o e os planos de ação, tá? Eh, aqui começando por produto, então tem dois apontamentos, né? Construir a funcionalidade de permissionamento nas aplicações do MDO Autofim, Comissions e parceiros ou solução de tecnologia equivalente que regularize todos os apontamentos, como por exemplo, controle de acesso em nível de recurso, granularidade e SOD, incluindo segmentação das bius. Eh, esse ponto aqui é, não sei, Igor.  
**Igor Oliveira:** Pode. Ah, Dani, vai lá. Tem mais profundidade.  
**Daniela Borges:** Tá? Eh, sobre o MDO Auto fim, eu acho que tem possíveis dois planos aqui. é migração para dentro do portal de operações que já vem de de brinde já com várias permissões de acesso gerenciadas ali por IAM, mas tem um plano de ação mais definitiva que a gente acabar com ele, porque hoje  
**Marcos Masuchi:** Ne.  
   
 

### 00:02:40

   
**Daniela Borges:** o uso já é bem menor do que em auto equity, assim, é basicamente para consultas. Então eu não sei o quanto a gente já poderia se comprometer com isso, mas acho que a visão um pouco mais médio prazo é acabar com ele.  
**Eduardo Maçan:** E me parece ter um plano C aí também, né? Se ele é usado basicamente para consultas, isso já mitiga um dos riscos que tava apontado ali, que é as pessoas terem permissão de modificação para para muita coisa.  
**Stephanie Focking:** É que acho que esse é de autofim, né, Dani, que você tá falando.  
**Daniela Borges:** Ah, tá. Deixa eu só.  
**Eduardo Maçan:** Ah, tá.  
**Stephanie Focking:** O ponto de permissão é commissions e partners, certo?  
**Daniela Borges:** É, e a o fim tem só uma coisa que eu eu falei errado, pessoal. Eh, tem alteração de renda lá, então tem ele é mais para consultas, mas ele também permite alteração de de dado cadastral de renda.  
**Igor Oliveira:** Dani, só um pontinho rápido. Eh, a migração até onde eu apurei ontem com com Aurélio, parcialmente já tá até estabelecida. tem acho que dois ou três usuários eh testando essa integração com o portal do do portal de operações. Aí a questão é acelerar o a entrada e entendo que o portal de operações encaminha a resolução do problema de permissionamento.  
   
 

### 00:03:59

   
**Igor Oliveira:** Se eu entendo bem aqui.  
**Stephanie Focking:** tá falando aqui só de autofim, né, gente?  
**Igor Oliveira:** Ah, não.  
**Daniela Borges:** Isso só me deu ao fim.  
**Igor Oliveira:** Com já migrou parcerista também, né?  
**Daniela Borges:** O Comission já migrou.  
**Stephanie Focking:** Ah, tá.  
**Eduardo Maçan:** É.  
**Igor Oliveira:** É, ô Dani, você não tem esse contexto? Acho que também.  
**Pedro Correia:** Sim, sim, já tem.  
**Daniela Borges:** Aí, que você sabe, Pedro, eu não sei dizer sobre o parceir  
**Pedro Correia:** E também já tá no com eh tem algumas coisas ali nesse documento aí. Até uma dúvida que quando que foi feito essa esse levantamento?  
**Stephanie Focking:** Que levantamento essa auditoria?  
**Pedro Correia:** É.  
**Stephanie Focking:** Eh, p\*\*\*, não sei exatamente a data que elas fizeram, mas a gente recebeu semana, começo da semana, é recente, a gente recebeu da semana passada, né, Mazuk?  
**Marcos Masuchi:** Não é recente isso. É coisa recente. Pode é você você tá com o documento aí, ô Pedro? Não posso te passar.  
**Pedro Correia:** Eh, tô tô não, só a minha dúvida era só quando foi feito, porque muitos dos apontamentos que houveram ali do o MDO de parcerias eh foram feitos, já foram já foram resolvidos há um tempo, principalmente essa parte de permissionamento, onde hoje O MDO de parcerias é controlado pelo time de IAM.  
   
 

### 00:05:15

   
**Marcos Masuchi:** É, não tem, eu não tô conseguindo achar a data aqui que foi feita a auditoria, mas ela ela é recente. Se for o caso, cara, a gente coloca uma observação com relação a isso e a gente manda  
**Igor Oliveira:** É, e só para só para para corroborar o que eu disse.  
**Stephanie Focking:** Ah, sim.  
**Igor Oliveira:** tinha apurado com Aurélio ontem Comissions e parceiros já integrou com o portal de operações. Então, ambos também passam pelo login, mano.  
**Daniela Borges:** Tá? Então, eu acho que são os planos de ação três e quatro aí que eu coloquei, ó.  
**Stephanie Focking:** Dani colocou.  
**Daniela Borges:** Comissionado, só que tem um perfil único hoje. Eh, é só a gente criar os perfis com a segmentação correta via IAM.  
**Stephanie Focking:** É, aí sobre essa questão de perfis, eh, ali informalização, eu incluí esse ponto, a gente vai excluir todo mundo que tem acesso indevido e sua formalização vai ficar com acesso eh para alterar, enfim, para entrar em comissions, tá? Então, a gente resolve essa questão de acesso temporariamente, mas aí a gente precisa, acho que de um plano para ter uma segmentação depois, né?  
**Marcos Masuchi:** O, deixa, desculpa só, só uma coisa. Como que a gente tá organizando esse documento?  
   
 

### 00:06:30

   
**Marcos Masuchi:** Por exemplo, tem lá em cima o as recomendações que eles trouxeram. Aí você vai colocar o plano de ação aqui embaixo, que é essa parte que você tá escrevendo aí.  
**Stephanie Focking:** Isso é, tem os apontamentos de cada área aí.  
**Marcos Masuchi:** Aí, tá, tá.  
**Stephanie Focking:** Aqui embaixo a engenharia já colocou, Infossec também e aqui formalização também. Aí eu tava passando esses pontos.  
**Marcos Masuchi:** Vamos, vamos então no um, que que a gente vai escrever aí?  
**Stephanie Focking:** É.  
**Marcos Masuchi:** Que que nós estamos com o MDO de Altofim? Esse ponto que a Dani comentou que a gente a gente vai migrar ele pro portal de operações e no longo prazo esse ele vai ser terminado, né?  
**Daniela Borges:** Isso aí isso.  
**Marcos Masuchi:** Aí qual qual que é o prazo disso aí, Dani? Tem como colocar uma um prazo para isso?  
**Daniela Borges:** Tô pensando porque eu preciso combinar isso com Aurélio também, mas Ah, tá.  
**Marcos Masuchi:** É um prazo, um prazo que a Cláudia tava me falando que é razoável para esses para esses pontos que são mais críticos. Eh, tem e quando tem uma uma questão mais estrutural assim, que não é tão rápido, se meses é OK, tá?  
**Daniela Borges:** Então eu acho que é bem confortável colocar Q1 de de 26, então.  
   
 

### 00:07:34

   
**Marcos Masuchi:** Não, não sei se é isso, vamos colocar um prazo mais largo aqui, mas aí você troca uma ideia com Aurélio para se encaixar antes, né?  
**Daniela Borges:** Tá.  
**Marcos Masuchi:** Se for uma coisa que faz sentido fazer antes, até porque a gente não quer ficar correndo esses riscos aqui, né?  
**Daniela Borges:** Não, beleza.  
**Stephanie Focking:** Uhum.  
**Daniela Borges:** É que eu não sei ainda o o tamanho, mas no limite Q1.  
**Marcos Masuchi:** É mais rápido a gente fizer ela.  
**Stephanie Focking:** Posso colocar abril?  
**Marcos Masuchi:** É boa.  
**Daniela Borges:** Coloca março, é 31 de março de Tá bom.  
**Stephanie Focking:** Tá abril, março. Tá, tá bom.  
**Daniela Borges:** Não tem. Beleza, já migrou.  
**Stephanie Focking:** Melhor final de março, né?  
**Marcos Masuchi:** Aí aí esse de commissions e parceiros a gente vai escrever que já migrou, certo?  
**Stephanie Focking:** É, sim.  
**Daniela Borges:** Agora, como é só ajustar acessos, acho que é algo que poderia estar apareciando.  
**Marcos Masuchi:** Ó.  
**Stephanie Focking:** O de acesso. Acho que a gente fala aqui na parte de infossec de formalização. Parceiro, já foi migrado.  
**Marcos Masuchi:** É, aí eu acho que vale a pena escrever assim, né, que em algum lugar, porque que que por que que a gente tá falando do portal de operações?  
   
 

### 00:08:33

   
**Marcos Masuchi:** Porque o portal de operações já vai ter, sei lá, os critérios de segurança, blá blá blá, só para dar contexto aí.  
**Igor Oliveira:** Aí acho que aqui, Marção Aurélio pode ajudar também com com quais são?  
**Stephanie Focking:** Eu marco ele aqui, então. Aí ele revisa aqui o texto e melhora.  
**Eduardo Maçan:** Ja é assim, eh, a minha dúvida quanto a isso é a granularidade, tipo, não é não é o portal de operações não garante uma granularidade por função, sei lá, ele  
**Stephanie Focking:** tá no portal de operações já tem segmentação, já tem permissionamento.  
**Eduardo Maçan:** Ele garante a estrutura para implementar isso. Depois, se a gente tiver falando de uma granularidade, ah, precisa essa função aqui do do MDO, precisa ter uma permissão específica.  
**Stephanie Focking:** F.  
**Eduardo Maçan:** Aí, provavelmente tem ajustes no próprio MDO para implementar isso. O o proxy lá do do do portal de operações, ele garante a autenticação e essa estrutura de roles ali, de papéis. Então, a gente já não precisa fazer uma mudança estrutural em cada MDO que vai entrar dentro do do portal.  
**Igor Oliveira:** a orquestração, vou chamar assim, do do da permissão de cada feature é da funcion do do sistema que tá calculado, tá?  
   
 

### 00:09:47

   
**Eduardo Maçan:** É, sim. a implementação do controle de acesso. A gente tem a infraestrutura dos papéis, né?  
**Igor Oliveira:** O ifzinho se vai mostrar ou não, tá lá do outro lado. Então tem, então tem tem impacto nos portais aqui.  
**Stephanie Focking:** É isso que eu tô. Tá certo que eu tô escrevendo portal de operações. Já posso ter controle de acesso com papéis específicos de acordo com a função, tá certo?  
**Eduardo Maçan:** Precisa tá lá dentro.  
**Igor Oliveira:** Acho que o controle do acesso é que não tá no portal de operações, tá ali no sistema acoplado.  
**Eduardo Maçan:** Precisa estar lá dentro. É. É, ele tem exato, ele tem a a exposição dos papéis para serem consultados e o tracking de atividades, por exemplo.  
**Stephanie Focking:** Tá, eu vou marcar o Aurélio que que domina isso, tá?  
**Eduardo Maçan:** Tracking de atividades é uma coisa que a gente ganha automaticamente, nem todo mundo implementa.  
**Stephanie Focking:** Eu vou marcar ele aqui, depois eu fecho o texto com ele antes.  
**Igor Oliveira:** Você vocêou ele.  
**Daniela Borges:** Ó, falou auria chegou.  
**Stephanie Focking:** Opa, eu vou vou marcar aqui Aurélio só pra gente depois fechar esse texto aqui, tá?  
**Eduardo Maçan:** Sim. O ponto que a gente tava mencionando aqui agora que assim o  
   
 

### 00:11:13

   
**Stephanie Focking:** do portal de operações.  
**Aurelio Saraiva:** Ah, tá beleza.  
**Eduardo Maçan:** a a o portal de operações dá infraestrutura de permissionamento, mas sei lá se você vai negar ou ou aceitar uma funcionalidade específica ou como o Igor colocou, o ifzinho tem que ser feito dentro do MD específico, né?  
**Aurelio Saraiva:** Eh, é isso mesmo, tá? Assim, o portal de operação não vai gerenciar ali, por exemplo, se a pessoa clicou no botão XPTO, né? E esse botão XPTO faz download do contrato da pessoa, tá?  
**Eduardo Maçan:** Так.  
**Aurelio Saraiva:** Eh, alguém vai ter que ir lá implementar e e ler as permissões que o usuário tem acesso, né, para liberar ou não esse recurso lá dentro, tá?  
**Stephanie Focking:** Então é, desculpa, então a questão do permissionamento em si dentro de comissions, parceiros de ser endereçado.  
**Aurelio Saraiva:** Sim. Uhum.  
**Eduardo Maçan:** Mas o tracking a, desculpa, o tracking a gente ganha. tracking loging de atividades, por exemplo, já é uma coisa  
**Aurelio Saraiva:** Isso é que Comission, eh, Comission ali, tá? Eh, hoje já tem dois eh já tem duas permissões, né, se eu não me engano.  
   
 

### 00:12:28

   
**Stephanie Focking:** É visualização e edição.  
**Daniela Cristina Guidugli:** Isso mesmo.  
**Aurelio Saraiva:** É, já tem isso, já tá separado. E aí dentro do código lá tá separado para respeitar essa essa estrutura, né? Agora, se a gente quiser detalhar um pouquinho mais, por exemplo, ah, eu quero separar só dados bancários, né, para ser uma permissão, né?  
**Stephanie Focking:** Isso, isso, atende.  
**Aurelio Saraiva:** Alguém vai ter que lá codar, né, e criar uma, né, eh, com as permissões que a pessoa pode, olha, editar dado bancário, né?  
**Daniela Borges:** O que já tem hoje, será que não atende? Se a gente restringir bem as a quantidade  
**Stephanie Focking:** Eh, a gente depois eu vou passar aqui os pontos de formalização. Atende, a gente que vai ficar responsável por editar qualquer informação. É, tem um campo específico que seria bom o comercial conseguir eh editar, mas assim, sendo muito sincera, não acho que é muito importante. a gente consegue fazer absorver isso aqui.  
**Daniela Cristina Guidugli:** Então para contar contar que permissão consulta né? Então assim atenção inclusive se precisar muito mais a gente vai ter que criar um específic fica com temos que combinar, né?  
   
 

### 00:13:49

   
**Stephanie Focking:** Угуm.  
**Ana Lucia:** M.  
**Eduardo Maçan:** É, acho que essa essa questão de que granularidade é necessária, que funcionalidade precisa ser protegida ou não.  
**Ana Lucia:** É, eu acho que, desculpa, gente, entrei super atrasada, mas eu acho que tem, não sei se vocês já falaram, mas tem o trabalho de SU do time ali da Dani, que precisa ser feito pra gente poder fazer a  
**Eduardo Maçan:** Acho que é vai ser muito específico de cada caso a caso aqui, né?  
**Ana Lucia:** segregação das funções, né? Pelo menos no MDO Partner, né, Pedro? A gente tava vendo que a gente não tem grupos de atribuição de permissão por área.  
**Stephanie Focking:** Угу.  
**Ana Lucia:** É isso. Ou você edita e visualiza ou você visualiza. Então, qual que é a diferença, por exemplo, do acesso de um dev pro acesso de alguém da operação? Quase não tem.  
**Pedro Correia:** uma sugestão assim, eu separaria de cada um dos serviços, tá? Porque eu acho que a gente tá falando tudo ao mesmo tempo e a gente não tá conseguindo direcionar. Eh, sugestão, fala, vamos falar primeiro de commissions e portal de operações, que é o da Dani ali, depois a gente fala do portal de parceiros, porque ali a gente já tem uma granalidade, a gente tem definições um pouco mais claras.  
   
 

### 00:15:18

   
**Pedro Correia:** M.  
**Stephanie Focking:** Mas comissions e parceiros já foram migrados pro portal de operação.  
**Aurelio Saraiva:** Tá. É, é que eu acho, ô Pedro, aqui não é o portal do parceiro, tá?  
**Stephanie Focking:** Sim. Vai.  
**Aurelio Saraiva:** Eh, existe uma ferramenta interna de MDO que é de pater, tá?  
**Pedro Correia:** Desculpa, eu falei portal MDO do parceiro.  
**Aurelio Saraiva:** É GC. Isso é o problema que a gente tá falando, é vou o problema é MDO, né? A gente tá chamando MDO, as coisas e confunde as coisas, tá?  
**Daniela Borges:** Então, então vamos fechar MDO fim de Comissions.  
**Stephanie Focking:** Tá.  
**Daniela Borges:** Eh, MDO teu fim. Não vamos separar isso daí porque senão tem estatus diferentes.  
**Stephanie Focking:** Tá.  
**Daniela Borges:** MDO teu fim vai ser migrados, vai ser migrado pelo pro portal de operações. O trabalho de SOD já foi feito. Aí o time de autofim precisa implementar a segmentação de perfis. Acho que é isso, né? E a gente tá se comprometendo até 31 de março, mas por conta da segmentação que tem que ser feita do lado de alto fim, Aurélio, porque a migração do MDO mesmo, a Dani tava explicando aqui que deve terminar  
   
 

### 00:16:14

   
**Aurelio Saraiva:** Isso deixa Isso, a migração pro MDO, tá?  
**Daniela Borges:** logo. Você  
**Aurelio Saraiva:** Eh, assim, eh, o MDO de alto fim, tá? Ele já está funcionando no backoffice, no portal de operações, tá? Já está lá, né? Aí tem uma opção, tem e funciona. Eh, eu tenho duas pessoas da operação, tá de alto fim, fazendo os testes e até o momento, eh, tá tudo funcionando, nenhum problema eh encontrado, tá? Então, assim, já está seguro o suficiente pra gente tombar a operação inteira e deixa continuar o acesso via o link do mdo poncreditas, tá?  
**Stephanie Focking:** Ja.  
**Aurelio Saraiva:** Ou seja, dá paraa gente fazer ali. Aí eu precisava combinar depois com você, Dani, eh, de como é que a gente organiza aí, eh, eh, como é que a gente vai eh notificar as pessoas, né? Quem são todas as pessoas que utilizam, né? Eh, pra gente só fazer essa virada aí e olha e tombar todo mundo para essa pro portal de operações, tá? Aí a gente tem as três, os três recursos ali dentro, já dentro do portal, tá?  
   
 

### 00:17:25

   
**Aurelio Saraiva:** Commission, Patner e o a ficha do cliente tá tudo dentro do portal.  
**Daniela Borges:** Yeah.  
**Stephanie Focking:** Tá. MDO de autofim. É isso. Então aí agora comissions.  
**Daniela Borges:** Acho que só quer trazer um ponto.  
**Ana Lucia:** Eh, perdão, gente, mas aqui assim, a gente tá numa parte do documento aqui que é a parte do eh das sugestões, né?  
**Stephanie Focking:** Sim.  
**Ana Lucia:** Não necessariamente a gente tem que fazer as sugestões. Sugestões são sugestões. Então, minha visão é que talvez o que a gente tenha que responder são os apontamentos. Apontamento X, que a gente vai fazer? tal coisa, tal coisa, tal, sabe assim?  
**Idamar Bochnia:** Угуm.  
**Ana Lucia:** Porque é isso que o que a gente tá falando ali de eh do de autofim. Então, autofim tem alguns pontos. As recomendações a gente pode fazer outras coisas, não necessariamente são as recomendações. O, para mim é o ponto é em cima dos apontamentos, entendeu? Então, assim, quais são os apontamentos? Os apontamentos estão no começo do do documento aí.  
**Idamar Bochnia:** О.  
**Ana Lucia:** Vamos lá. Principais eh em cima tem mais para cima de ST, tá ali.  
   
 

### 00:18:49

   
**Ana Lucia:** Eh, MD parceiros é uma plataforma plataforma de tá falta de funcionalidade de permissionamento nas aplicações, né?  
**Stephanie Focking:** Так.  
**Ana Lucia:** Então aí meio que para cada uma dessas coisas a gente, não sei, minha sugestão seria a gente escrevendo o que cada área vai fazer para cada um dos pontos que foram apontados. Yeah.  
**Idamar Bochnia:** Mas a Lua, o que o auditoria espera é sobre as recomendações. as respostas que a gente vai ter que dar sobre cada uma das recomendações. Ali é o contexto. Eu entendi o que você falou do apontamento, é o o que eles apontaram, aonde eles olharam e aí em seguida com as recomendações. O que a gente vai ter que responder para eles é recomendação um, o que vai ser feito e quando plano de ação.  
**Marcos Masuchi:** Oda. Posso? Vocês estão me ouvindo bem aqui?  
**Idamar Bochnia:** Sim.  
**Stephanie Focking:** Sim.  
**Marcos Masuchi:** Tá, desculpa que minha minha conexão tá muito ruim. Eh, mas eu acho que esse ponto anal é bom, porque assim, se a gente tem uma solução que já endereça o apontamento, esse é o principal ponto. Então, se tem lá o apontamento X, que eles estão dando uma recomendação Y, mas a gente tem uma outra recomendação que é melhor, que já foi implantada, tá tudo bem.  
   
 

### 00:20:00

   
**Marcos Masuchi:** a gente fazer isso, é só a gente analisar também as recomendações e ver se se de alguma forma a gente consegue ali articular também com as recomendações que eles já passaram, mas o ponto é resolver os pontos de auditoria.  
**Stephanie Focking:** Sì.  
**Ana Lucia:** É, é que eu tô fazendo paralelo até com outras experiências, tá gente? Eu sempre respondi os pontos e aí às vezes tem uma recomendação que não é viável tecnicamente de fazer ou que eu consigo resolver de outra forma. Eu falava: "A recomendação X não vai ser seguida, a gente vai fazer dessa forma." Tá tudo bem, auditoria?  
**Idamar Bochnia:** a gente só não pode eh de colocar as recomendações, levar em consideração também, tá?  
**Marcos Masuchi:** Isso não.  
**Ana Lucia:** Yeah.  
**Idamar Bochnia:** Porque senão a gente vai ser cobrado. Так.  
**Stephanie Focking:** É aqui assim, o ponto um é igual o ponto um que aparece aqui com o lado de cima, que é ter funcionalidade de permissionamento mais granular.  
**Aurelio Saraiva:** É esse esse ponto aí, tá? Como todas as explicações foram migradas pro portal de operações, né? Eh, junto com a Dani ali, eh, a Dani de FSEC, tá? Eh, a gente criou grupos de permissões no lá especificamente para dar o acesso, tá?  
   
 

### 00:21:06

   
**Aurelio Saraiva:** justamente para resolver inclusive o um dos apontamentos ali que fala eh a pessoa tem acesso indireto só por ela estar no grupo, né? Eu, por exemplo, eu queria um grupo lá formalização, sei lá, PJ, aí eu coloquei uma pessoa de formalização PJ só porque entrou no time. Ela precisa de acesso à aquela funcionalidade? Não, ela não precisa, mas ela ganhou o acesso indiretamente só por estar no grupo que ela não deveria às vezes, né?  
**Stephanie Focking:** Ô, ô, Aurélio, mas acho que esse ponto é gestão de acessos. E como que a gente faz isso? que tá ali no na parte de infosc. Aqui é granularidade de permissionamento.  
**Aurelio Saraiva:** Ah, sim. Não, mas tinha um ponto ali que era que tava citado ali que era eh acesso diluído por grupos, né? Grupos de times que não eh que davam acesso eh silenciosos, né, a funcionalidades, tá? Então assim, quando a gente fez a migração pro portal de operação, né, a gente tá dando acesso agora específico, existe um grupo de acesso com uma característica de dar acesso ao ao a esse recurso, né?  
**Stephanie Focking:** aqui, né?  
**Aurelio Saraiva:** Beleza?  
   
 

### 00:22:09

   
**Aurelio Saraiva:** Como a gente pode quebrar mais depois ali, a gente pode entrar em mais detalhes, né?  
**Stephanie Focking:** que é esse ponto aqui, vai criar aqui. Não, não, essa já é o sol.  
**Aurelio Saraiva:** Isso. Segmentar. Esse é um dos pontos também de de solução que já temos. É.  
**Daniela Borges:** É, MD Commissions. É isso. Esse três aí é o é o plano de ação.  
**Stephanie Focking:** aqui. Mas isso daqui não resolve a questão de permissionamento, né?  
**Aurelio Saraiva:** Não, mas ele resolve o problema do item dois lá do documento. Quer ver? Vai lá pro item dois do apontamento.  
**Stephanie Focking:** Mas o item um a gente ainda não tá respondendo.  
**Daniela Borges:** ز  
**Aurelio Saraiva:** É que acaba entrando no mesmo.  
**Stephanie Focking:** Falta de funcionalidade.  
**Aurelio Saraiva:** Isso. Acaba entrando no mesmo. Eh, assim, é que tá separado ali, tá? Mas os dois eles são complementares, tá? Porque assim, quando a gente começou a criar, por exemplo, ó, a gente começava a dar o acesso para as pessoas, tá?  
   
 

### 00:23:20

   
**Aurelio Saraiva:** Usando esses e-mails aí, tá? Eh, auto fin to end auto fin ops. Só que esse aí são e-mail de times, né?  
**Stephanie Focking:** Uhum.  
**Aurelio Saraiva:** E-mail que eu uso para fazer comunicação com o time, para fazer marcação de agenda, né? Eh, e assim, não são e-mailos que eu deveria estar usando para definir os acessos às ferramentas, né? E eu tô usando ele. Aí eu coloco uma pessoa nesse time aí e automaticamente ela ganha acesso aquireto à aquela ferramenta, sendo que ela nem precisava, ela nem precisou abrir ticket, tá?  
**Stephanie Focking:** Sì.  
**Aurelio Saraiva:** Então, o ponto é esse item junto com o de cima, tá? Eh, quando a gente migrou porta de operação, a gente criou lá grupos específicos, sec backoffice com o nome da funcionalidade, tá? Ou seja, ela vai precisar acessar, pedir para IAM o acesso aquele grupo, né? E com a permissão agora que tá com você, Stefan, para entrar nesse grupo, tá? Ou seja, o acesso ao recurso tá controlado, tá?  
**Stephanie Focking:** Então, já tem os grupos  
   
 

### 00:24:10

   
**Aurelio Saraiva:** Agora, quantos quantos grupos dessa aí a gente precisa ter? A gente precisa ainda resolver que é o o a granularidade, tá? por exemplo, o decomission, tá? A gente já tem dois níveis de granalidade, ou seja, eu tenho permissão para visualizar e permissão para editar, tá?  
**Daniela Borges:** Não.  
**Aurelio Saraiva:** A gente pode pensar em outros mais grupos ali se precisar, tipo a permissão para para eh editar conta bancária ou lá no peneal de parceiro eu posso criar mais um de edição também, né? Aí é eu acho que é outra etapa granalidade que aí eu acho que entra o trabalho do time de que de eh de SEC para ajudar a gente quebrar isso, né? E e aí delegar pros times depois, né, eh, executarem, né, granalidade isso.  
**Stephanie Focking:** Tá. Então a gente precisa melhorar na granularidade.  
**Daniela Borges:** Eu só não sei se pro plano de ação esses dois perfis já não atendem a gente restringindo, porque vai ser bem restrita a quantidade de pessoas que vai ter acesso e quem vai ter tem acesso a tudo.  
**Stephanie Focking:** Eu acho que resolve a curto prazo, tipo, mas a gente não tá criando, né? uma granularidade.  
   
 

### 00:25:24

   
**Daniela Borges:** Não tá segmentando ali, tá?  
**Stephanie Focking:** É, eh, então já tem acesso de edição e visualização. Aí aqui eu é que eu vou ficar repetindo o que a gente já colocou ali na parte formalização e de amo a gestão disso e vai retirar o acesso para as pessoas não editarem. Mas eu acho que aqui a a evolução na granularidade dos acessos de edição e, né, quais campos que podem ser editados, isso a gente precisaria ter um prazo.  
**Aurelio Saraiva:** Tá. É, e eu acho que um outro ponto neste aí, Stefan, até desculpa, maçã, eh, assim, na minha opinião, não é auditoria que vai dizer a granalidade das permissões, tá?  
**Stephanie Focking:** Não. Não.  
**Aurelio Saraiva:** Quem vai dizer é a gente, porque assim, eu eu posso primeiro chegar para não, infelizmente meu usuário, ele vai ter que ter permissão para editar isso, isso e isso e tá tudo bem, faz parte do meu da minha regra. Quem vai dizer isso para mim a nossa área aqui de de SEC, tá? Eh, que vai trabalhar com a grenalidade, né? O ponto é, eu acho que eu tenho que apresentar recurso que eu tenho possibilidade de eh de criar segregação, né, granular, eh, dado as necessidades, tá bom?  
   
 

### 00:26:30

   
**Eduardo Maçan:** Bom, você falou que eu ia falar, essa granularidade que visualização e edição de repente é suficiente para esse contexto e a gente tem a infraestrutura para dar mais granularidade pros contextos onde isso é necessário. Acho que  
**Stephanie Focking:** Então, eu acho que aqui a gente pode colocar eh fazer um mapeamento para entender qual que é o nível de granularidade necessário. É, aí a gente pode fazer, enfim, definir se se vai precisar de algum ajuste nesse ponto. Que que vocês acham?  
**Aurelio Saraiva:** M.  
**Daniela Borges:** Beleza, porque pode ser que já atenda, né?  
**Marcos Masuchi:** Ô, ô, deixa, deixa eu só fazer um comentário rápido.  
**Stephanie Focking:** Uhum.  
**Marcos Masuchi:** Eu vou ter que sair, imagino que algumas outras pessoas aqui também para, pro comitê de alto fim.  
**Stephanie Focking:** É, eu também.  
**Marcos Masuchi:** Você quer? Eu tô, eu tô num fuso bem ruim aqui. Eu não vou e tem um treinamento daqui a pouco já não vou conseguir não vou conseguir falar mais. Vocês querem agendar mais uma entre vocês hoje? Só para vocês fecharem aí, Esté, eu ia te pedir para você mandar já esse plano prévio.  
**Stephanie Focking:** Sim, isso tem até o final do agora no período da tarde eu mando o documento já fechado.  
   
 

### 00:27:28

   
**Marcos Masuchi:** A gente precisa mandar amanhã e a gente coloca que nós vamos evoluir o plano ainda, porque eu acho que já tem bastante coisa escrita aqui, né?  
**Pedro Correia:** Yeah.  
**Marcos Masuchi:** Yeah.  
**Stephanie Focking:** A gente fecha aqui os textos e aí você vê se tá OK e você que tem que responder, né, Mazuk? Eu acho você que recebeu o e-mail ou eu posso mandar? Acho que eu posso mandar. Tá bom, beleza.  
**Marcos Masuchi:** Mas eu acho que você eu vou avisar que você vai mandar falar que eu tô num treinamento que eu já que eu já olhei o material aqui.  
**Stephanie Focking:** Tá bom. Eu também vou. Uhum.  
**Marcos Masuchi:** E é isso. Fala se tá alinhada, é que nós estamos alinados e e aí mas se vocês quiserem fazer mais uma hoje, façam entre vocês e não mandar prégua hoje, beleza?  
**Stephanie Focking:** É, a gente se fala aqui. Tá bom, combinado. Eu também vou precisar sair. Acho que todo mundo aqui quase, né, que tem comitê. Ô, gente, vamos só fechar então esse esses textos aí.  
**Marcos Masuchi:** Ja.  
**Stephanie Focking:** A gente pode marcar mais uns minutos agora, eh, à tarde, depois do almoço. Eh, aí a gente fecha isso.  
**Pedro Correia:** Oi, Stephanie, tudo que é de MDO de MDO de parceiros, tá pronto o texto, tá? Já tudo tá tudo dereçado. Eu não acho que faz sentido da gente pegar e ter mais uma rodada, pelo menos falando sobre esse tema. Eu posso te mandar depois.  
**Stephanie Focking:** Então, vamos fazer a eu acho que o único, o que falta é a gente fechar aqui o texto de produto mesmo. Se a gente conseguir fazer a, tranquilo.  
**Pedro Correia:** Так.  
**Ana Lucia:** É que a gente não separou, eu e Pedro, o produto já é porque no final é uma coisa só.  
   
 

### A transcrição foi encerrada após 00:29:05

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr