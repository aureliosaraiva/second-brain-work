# **ð Observações**  

 ago. 10, 2026

## **ProdTech AllHands**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br) [Renato Zannon](mailto:renato.zannon@creditas.com)

Anexos [ProdTech AllHands](https://calendar.google.com/calendar/event?eid=NWthdTgyOGFzZGtxaGdqMXFkYm9ucHMxdnMgcmFmYWVsLmxlb25hcmRvQGNyZWRpdGFzLmNvbS5icg)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1UZu1OH50WBLxilJsvnPznnzJtok60bASTNza-jBqhus/edit?usp=drive_web&tab=t.rdh55gkjdew5) 

  
  

### **Resumo**

Discussão de padronização de ambientes de deploy, governança de commits e realocação estratégica de orçamentos de inteligência artificial.  
  
**Padronização de Ambientes Deploy**  
A equipe decidiu manter 4 ambientes distintos para assegurar clareza no fluxo de trabalho. A automação das aprovações será mantida simplificada sem bloqueios excessivos na branch principal.  
  
**Governança de Commit e Orçamento**  
O uso de e-mails corporativos nos commits tornou-se obrigatório. Houve um direcionamento estratégico dos custos de ferramentas de inteligência artificial para otimizar revisões de código.  
  
**Eficiência Operacional e Dados**  
As aplicações devem gerenciar migrações de dados internamente para reduzir a dependência de suporte operacional. Foi destacada a necessidade de melhor replicação de dados para testes de performance precisos.

  
  

### **Próximas etapas**

  - \[Aurelio Saraiva\] Atualizar Documentação Workflow: Atualizar a documentação do workflow compartilhado abordando o procedimento de staging takeover.
  - \[Rafael Leonardo\] Editar ADR Assinaturas: Editar o registro de decisão arquitetural para definir a obrigatoriedade da assinatura de commits em modo de auditoria.
  - \[Aurelio Saraiva\] Gerenciar Ownership Aplicações: Criar um processo de automação para registrar entidades no Backstage e atribuir o ownership de aplicações aos times responsáveis.
  - \[Aurelio Saraiva\] Delegar Backstage Mateus: Conversar com Mateus Fonseca sobre a implementação da especificação de gestão de identidades e acesso no Backstage.
  - \[Rafael Leonardo\] Enviar Apresentação: Enviar o rascunho da apresentação final para os participantes da reunião.
  - \[Rafael Leonardo\] Reorganizar Pautas: Reordenar os tópicos da apresentação conforme a nova sequência definida coletivamente durante a reunião.
  - \[Rafael Leonardo\] Atualizar ADR GitHub: Expandir o documento de decisões de arquitetura para incluir regras de governança e enforcement de configurações de repositórios. Estabelecer padrões claros para nomes de branch e permissões de acesso.
  - \[Rafael Leonardo\] Incluir DDL DML: Adicionar as diretrizes sobre a execução de comandos de banco de dados e as responsabilidades dos times à pauta da apresentação. Estabelecer a migração como procedimento padrão para os times.

  
  

### **Detalhes**

  - **Fluxo de Deploy e Padronização de Ambientes**: Rafael Leonardo, Aurelio Saraiva e Renato Zannon discutem a necessidade de padronizar os ambientes de deploy em três categorias principais: Staging, Preview e Production. A equipe avalia o uso do objeto de ambiente (environment) do GitHub para controlar o gating de deploys e concorda em manter os quatro ambientes padronizados (Production, Staging, Staging Takeover e Deploy Preview) para evitar confusão e garantir clareza no workflow compartilhado ([00:02:59](https://docs.google.com/document/d/1UZu1OH50WBLxilJsvnPznnzJtok60bASTNza-jBqhus/edit?ouid=108913238464406425154#heading=h.j5tew7buamvw)) ([00:22:22](https://docs.google.com/document/d/1UZu1OH50WBLxilJsvnPznnzJtok60bASTNza-jBqhus/edit?ouid=108913238464406425154#heading=h.ivcpssalj3pp)).
  - **Estratégia de Aprovação (Gating)**: A equipe debate as regras de aprovação para os ambientes. Rafael Leonardo destaca que, ao usar objetos de ambiente no GitHub, as regras de gating tornam-se obrigatórias. Após considerar diversas abordagens, o grupo concorda em não implementar regras complexas de aprovação imediatamente, permitindo deploys a partir da branch default sem bloqueios desnecessários, enquanto planeja delegar verificações futuras para uma GitHub App quando necessário ([00:04:27](https://docs.google.com/document/d/1UZu1OH50WBLxilJsvnPznnzJtok60bASTNza-jBqhus/edit?ouid=108913238464406425154#heading=h.9jtcnrps12a8)) ([00:08:17](https://docs.google.com/document/d/1UZu1OH50WBLxilJsvnPznnzJtok60bASTNza-jBqhus/edit?ouid=108913238464406425154#heading=h.qoxba8sl77q)).
  - **Gerenciamento de Ambientes de Staging e Preview**: Renato Zannon e Rafael Leonardo discutem os efeitos colaterais de nomenclatura dos ambientes. O grupo identifica que o uso de dois nomes para algo que funciona como um único ambiente pode gerar registros de log imprecisos no GitHub. Decidem, por enquanto, seguir com o uso de um ambiente virtual "Staging Takeover" para gerenciar aprovações em fluxos de PR, apesar da falta de elegância da solução ([00:06:57](https://docs.google.com/document/d/1UZu1OH50WBLxilJsvnPznnzJtok60bASTNza-jBqhus/edit?ouid=108913238464406425154#heading=h.g46sotyaifgm)) ([00:15:47](https://docs.google.com/document/d/1UZu1OH50WBLxilJsvnPznnzJtok60bASTNza-jBqhus/edit?ouid=108913238464406425154#heading=h.am3bs3vkvy3v)).
  - **Assinatura de Commits**: Renato Zannon e Rafael Leonardo discutem a implementação de assinaturas de commit para garantir a proveniência do código e evitar a atribuição incorreta de autoria. Decidem manter a funcionalidade em modo de avaliação (audit) por enquanto, tratando-a como uma recomendação de segurança em vez de uma obrigatoriedade imediata, dado que o ganho marginal é baixo e há outras prioridades ([00:23:36](https://docs.google.com/document/d/1UZu1OH50WBLxilJsvnPznnzJtok60bASTNza-jBqhus/edit?ouid=108913238464406425154#heading=h.bwfc7pkx3aqz)) ([00:25:59](https://docs.google.com/document/d/1UZu1OH50WBLxilJsvnPznnzJtok60bASTNza-jBqhus/edit?ouid=108913238464406425154#heading=h.x98zrc6ezi3p)).
  - **Padronização de Metadata de Commits**: O grupo discute a obrigatoriedade de incluir o e-mail do commit (formatado com @creditas) e o uso de trailers (como "AI assisted: yes/no"). Rafael Leonardo menciona que a cobertura de e-mail está em cerca de 70%. A equipe concorda em tornar obrigatório o uso do e-mail corporativo, mas define que o trailer de auxílio de IA será apenas uma recomendação para reduzir o atrito no desenvolvimento .
  - **Gestão de Custos e Ferramentas de IA**: Rafael Leonardo informa sobre a descontinuação e o aumento de custos das licenças do GitHub Copilot. A equipe decide realocar o orçamento, focando em licenças premium para ferramentas de code review, como o Code Rabbit, em vez de manter licenças amplas de Copilot para todos os usuários, mantendo o uso deste limitado à interface de desenvolvimento para tarefas específicas .
  - **Modelo de Responsabilidade de Plataforma**: Rafael Leonardo propõe revisitar o modelo de responsabilidade, reforçando que os times de produto são responsáveis pela manutenção de suas próprias aplicações. O grupo observa que muitos problemas relatados ao time de plataforma (como aplicações em loop de falha) poderiam ser evitados se os times de produto monitorassem seus logs de inicialização e assumissem a propriedade da aplicação ([00:34:21](https://docs.google.com/document/d/1UZu1OH50WBLxilJsvnPznnzJtok60bASTNza-jBqhus/edit?ouid=108913238464406425154#heading=h.3ulti7575rcs)).
  - **Sincronização de Dados e Squads**: Aurelio Saraiva propõe utilizar uma fonte única de verdade (como uma planilha ou processo automatizado) para gerenciar a associação de pessoas, squads e aplicações no Backstage e GitHub. A equipe discute a possibilidade de envolver Mateus Fonseca na implementação e padronização dessa gestão de entidades ([00:36:52](https://docs.google.com/document/d/1UZu1OH50WBLxilJsvnPznnzJtok60bASTNza-jBqhus/edit?ouid=108913238464406425154#heading=h.f8jwpjnorsju)).
  - **Gestão da Fonte de Verdade para Métricas**: Renato Zannon e Aurelio Saraiva debatem sobre qual deve ser a fonte autoritativa de dados (Google Groups vs. planilhas) para alimentar o GitHub e o Backstage. O grupo reconhece a necessidade de manter essas informações atualizadas para garantir métricas precisas, evitando que dados obsoletos ou movimentações de pessoal não registradas corrompam as análises de performance das squads .
  - **Futura Padronização via GitHub Manager**: Aurelio Saraiva e Rafael Leonardo discutem a transição da gestão de repositórios para o uso de ferramentas de padronização, como o safe-settings. A equipe planeja, em conversas futuras, implementar um enforcement mais rígido de configurações de repositório (como acesso admin e permissões), visando centralizar essas definições através de Pull Requests em vez de permissões manuais diretas .
  - **Migrações de Banco de Dados (DML/DDL)**: Rafael Leonardo levanta a questão de times abrindo tickets para o time de DBRE executar scripts DML/DDL. Aurelio Saraiva e o grupo concordam que, como padrão, as aplicações devem possuir migrações versionadas no repositório. O time de DBRE deve ser envolvido apenas em casos de exceção ou incidentes críticos, e não para tarefas operacionais rotineiras que podem ser geridas pelos próprios times de desenvolvimento .
  - **Desafios com Alter Table e Performance de Banco de Dados**: Rafael Leonardo apontou a dificuldade técnica em executar \`ALTER TABLE\` em tabelas com 20.000 linhas, destacando que a falta de representatividade dos dados em staging impede a realização de testes de performance precisos ([00:58:47](https://docs.google.com/document/d/1UZu1OH50WBLxilJsvnPznnzJtok60bASTNza-jBqhus/edit?ouid=108913238464406425154#heading=h.kbzz3rwhybq0)). Renato Zannon reforçou essa visão, citando que o time de comunicação enfrentou problemas severos de performance ao adicionar colunas em bancos de dados que possuem dezenas de milhões de registros . Ambos concluíram que tais dificuldades são agravadas pela falta de expertise técnica e pela limitação em replicar o ambiente de produção para testes adequados .
  - **Processos de DML e Alternativas de Gerenciamento**: Rafael Leonardo criticou a normalização do comportamento atual, no qual as equipes dependem exclusivamente da abertura de tickets para a execução de operações DML . Em resposta, Renato Zannon sugeriu que o desenvolvimento de um painel administrativo, mencionando um possível trabalho com Claudinho, seria uma alternativa mais eficiente para gerenciar essas operações, em vez de aguardar o processamento dos tickets .
  - **Próximos Passos e Demonstração de Produto**: Rafael Leonardo informou que enviará um rascunho da apresentação para os demais participantes . Adicionalmente, foi agendada uma demonstração para quinta-feira sobre um produto, com o objetivo de analisar seu funcionamento e possíveis casos de uso, sem a intenção de contratação no momento . Renato Zannon confirmou que tentará comparecer à sessão ou, alternativamente, assistir à gravação posteriormente .

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=hs7S4s5qQqA_IUq7rlZrDxIOOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 10, 2026

## **ProdTech AllHands - Transcrição**

### **00:01:50**

  

**Aurelio Saraiva:** E aí, Rafa?

**Rafael Leonardo:** Oba\! E aí, Aurélio? Beleza, cara. Hoje,

**Aurelio Saraiva:** Beleza.

**Rafael Leonardo:** você acredita que eu quase desmarquei essa reunião porque eu falei, p\*\*\*\*, marquei o bagulho à noite para Aurélio, cara. Não, pera aí, não. Ele tem Floripa, pô.

**Aurelio Saraiva:** Ai, quase, hein? Quase que quase que me sobra um tempinho

**Rafael Leonardo:** Pois é, Pois é.

**Aurelio Saraiva:** aí.

**Rafael Leonardo:** Pois é, foi por pouco. Eh, cara, eu queria estar mais adiantado, mas eu não tenho o o eu não tenho uma proposta de conteúdo, essencialmente. Deixa eu dizer, teria feito isso hoje, mas eu não consegui fazer.

**Aurelio Saraiva:** Ah, de boa. Eh, mas o que que a gente apresentar mesmo? Eh, tem tanta coisa. Nossa, tem tem fl compartilhado, tem sei lá,

**Rafael Leonardo:** dos repositórios.

**Aurelio Saraiva:** criação. Isso. Ai, que mais? Nossa.

**Rafael Leonardo:** Seguinte, deixa eu compartilhar isso aqui com vocês dois.

  
  

### **00:02:59**

  

**Rafael Leonardo:** ou não de boinha.

**Renato Zannon:** Tipinha,

**Rafael Leonardo:** Tava comentando com a Orélio que vocês quase ganharam um tempo a mais hoje porque eu ia desmarcar essa reunião falando: "Não, Aurélio não pode, é muito tarde,

**Aurelio Saraiva:** muito

**Rafael Leonardo:** pô".

**Aurelio Saraiva:** tarde.

**Renato Zannon:** eu concordo. 4 da tarde, muito tarde. Tá, tá na hora da

**Rafael Leonardo:** Pois é.

**Renato Zannon:** sca.

**Aurelio Saraiva:** Não, se fosse na Espanha seria já da noite. Что?

**Rafael Leonardo:** Eh, tem o workflow para deploy comitess. Pô, isso cai no lance da padronização de environments, que a gente tá caindo para três, eh, update pro Aurélio, com base no input do Zanon, eh, cara, deploy to staging, deploy to preview e staging ia gerar mais confusão do que ajudar. Eu fiz alguns testes aqui usando o mesmo ambiente staging para fazer para fazer takeover a partir de uma branch e a partir da defult branch. Eh, putz, usando o workflow centralizado de Clíditas deploy, eu consigo eh colocar um gate, enfim, que que garanta que eh sei lá, a branch, se não for a default, vai est up to date em relação a default ou eh esse tipo de coisa.

  
  

### **00:04:27**

  

**Rafael Leonardo:** A única coisa que isso vai gerar de backlog eh,

**Aurelio Saraiva:** M.

**Rafael Leonardo:** a gente tinha falado de ter a alçada de aprovação para poder permitir takeover ou algo nesse sentido. Eh, com envarm, p\*\*\*\*, ou a gente vai colocar aprovação para deploy da default e em ploy de takeover ou a gente não vai colocar. Tô assumindo que a gente não vai colocar de largada. Aí aí num segundo momento, putz, dá para estender o request analyzer ou começar uma outra gitub que trata só de verificação de aprova o gate para environment, porque dá para delegar isso para gitap de

**Aurelio Saraiva:** Ah, mas eh eu na verdade eu tava pensando em delegar isso aí pro próprio envment,

**Rafael Leonardo:** boa.

**Aurelio Saraiva:** né? Tipo, a gente ter grupo do GitHub ali, né? Do do GitHub, né? Com as pessoas que pode aprovar ali.

**Rafael Leonardo:** É que o efeito colateral disso é que você vai tornar obrigatório um approve do environment para qualquer deploy em stage,

**Aurelio Saraiva:** Não, não, não,

**Rafael Leonardo:** mesmo para aqueles que já foram revisados na

**Aurelio Saraiva:** não. Hum. Não, não,

**Rafael Leonardo:** master.

**Aurelio Saraiva:** assim, eu acho que é aí que tá, é que talvez a gente tenha que ajustar talvez o o git do núcleon, tá?

  
  

### **00:05:41**

  

**Aurelio Saraiva:** O gate do núcleon tinha que fazer deploy de default diretamente sem passar pelo pelo pelo pelo envirment, né? Quem controla, se a pessoa manda do brint, né? Eh, da brint diretamente do PR, né? No. Só por falou

**Rafael Leonardo:** Não, mas o problema é, se você colocar um environment no workflow,

**Aurelio Saraiva:** compartilhado.

**Rafael Leonardo:** ele obrigatoriamente vai tentar, tipo, eu não tô usando do envirment como string arbitrariamente para ver se eu deveria requerer alguma coisa ou não. Tipo, quando você usa o objeto do tipo envement no GitHub, eh, putz,

**Aurelio Saraiva:** Mhm.

**Rafael Leonardo:** ele vai usar as regras de de, sei lá, de gating, por exemplo, que aquele objeto tem configurado. Então, se pro environment staging a gente colocar regra de aprovação, onde eu tiver usando ele, eu vou ter que declarar essas regras de aprovação.

**Renato Zannon:** É, acho que o ponto da Aurel é que ele tá imaginando não usar o environment como um hack para não precisar de aprovação, aliás, poder para ter uma aprovação condicional, né,

**Aurelio Saraiva:** Sim.

**Renato Zannon:** que é você pode mergear na master e isso deploia sem aprovação. Ou você você pode fazer deploy via branch, via PR, só que aí você precisa de aprovação.

  
  

### **00:06:57**

  

**Renato Zannon:** Ser

**Aurelio Saraiva:** É tipo isso. que talvez a gente possa configurar isso aí, Rafa, que assim,

**Renato Zannon:** is

**Aurelio Saraiva:** se a gente quer talvez só ter o o environment ali, né, para registrar, né, no processo, né, eh, talvez o default do do núcleo deveria ser de stage deploy, deploy stage, alguma coisa assim, né, ou e deploy, né? E aí, beleza, esses dois environment eles não têm nenhum tipo de de regra de de aprovação, tá? Eh, mas aí a gente usa aquele deploy branch to stage, deploy deploy branch to preview. Aqueles dois ali eu uso no workflow compartilhado e aqueles dois eu uso com a regra de de aprovação.

**Renato Zannon:** É, eu acho que o único ruim aí é que se a gente usa dois envarones diferentes para algo que na verdade é um ambiente só, você vai ter o envar mentindo,

**Aurelio Saraiva:** Uhum.

**Rafael Leonardo:** Exatamente.

**Renato Zannon:** porque, por exemplo, eu vou estar numa PR, aí eu vou ter deploiado da minha PR. Eh, aí ele vai tá dizendo, o GitHub vai est dizendo: "p\*\*\*, esse código aqui tá no ambiente, ambiente stage, top". Só que na real, nesse meio tempo, alguém fez um merge na master, então meu código não está mais.

  
  

### **00:08:17**

  

**Renato Zannon:** Só que o KitHub não sabe, porque a gente deu dois nomes para para algo que no fim é uma coisa só.

**Aurelio Saraiva:** Mas, mas independente da situação, né, o Git Hub ele vai se perder nessa informação. Tem uma pessoa, ele não, ele não vai marcar, por exemplo, olha, o meu PR não tá mais stage.

**Renato Zannon:** Se for um envar sócio.

**Rafael Leonardo:** Ele vai,

**Aurelio Saraiva:** Seguro que ele faz isso?

**Rafael Leonardo:** eu testei isso.

**Renato Zannon:** Sim.

**Aurelio Saraiva:** Ah, não sabia disso não. Para mim,

**Rafael Leonardo:** E aí o grande lance é, cara,

**Aurelio Saraiva:** para mim era era imutável assim. Ele registrou no log lá e essa informação,

**Rafael Leonardo:** dá

**Aurelio Saraiva:** ele não mandava uma nova linha de log dizendo: "Olha, esse per saiu da saiu de stage".

**Rafael Leonardo:** cara, ele registra e dá para C'est eh aprogate de forma dinâmica no environment para que a gente consiga manter consistência eh ao mesmo tempo que eu, p\*\*\*\*, não bloqueio deploy a partir da default branch. Eh, acho que daí o grande ponto é de largada a gente não vai ter isso e me parece que tudo bem.

**Aurelio Saraiva:** Uhum.

**Renato Zannon:** Sim. É, não, não me parece uma regressão.

  
  

### **00:09:19**

  

**Rafael Leonardo:** É, é o que já tem hoje.

**Aurelio Saraiva:** É, é que a gente só vai conseguir bloquear de fato a hora que tiver o preview funcionando,

**Renato Zannon:** Uhum.

**Rafael Leonardo:** Isso aí.

**Aurelio Saraiva:** tá? E e não só funcionando, né? Eu acho que primeiro pessoal, a gente tem que dar um tempo pro pessoal começar a se adaptar antes de sair bloqueando, né? OK. Tá, não dá para botar dois previw, um uma regrinha adicionais aí, tá? Depois a gente pensa, mas beleza, qualquer coisa pro Requestion resolve isso.

**Renato Zannon:** É, eu acho que dá para dá para colocar eh uma umas regras customizadas de no environment, né, de aprovação,

**Rafael Leonardo:** Cara, mais ou menos. Eh,

**Renato Zannon:** né?

**Rafael Leonardo:** ele até permite, mas put, se você quer que uma determinada branch tenha mais uma outra não, ou esse tipo de coisa, eh, putz, o GitHub te empurra para us uma GitHub app. E aí eu faço uma chamada.

**Renato Zannon:** É isso que eu quis dizer. É,

**Rafael Leonardo:** É,

**Renato Zannon:** é, é, é o, é a estratégia lâmbida,

**Rafael Leonardo:** exatamente, exatamente.

**Renato Zannon:** né?

  
  

### **00:10:20**

  

**Rafael Leonardo:** p\*\*\*\*, eu que dou um pelo e você me responde, velho. É isso. Mas dá para fazer. Eh,

**Aurelio Saraiva:** Tá.

**Rafael Leonardo:** não é rocket

**Aurelio Saraiva:** Não, mas beleza.

**Rafael Leonardo:** science.

**Aurelio Saraiva:** Mas eu acho que assim, vamosificar então ali os environment ali, né? E assim, por padrão agora não vai ter não vai ter aprovação. Minto, na verdade. Tá. Aí o problema é que por que que a gente colocou environment ali na no workfow compartilhado, tá? e pediu aprovação ali obrigatoriamente para ele. Foi por causa que a gente não quer que o dev vai lá e clica no botão. Eh, por exemplo, ele faz um push abre o PR e automaticamente automaticamente aquele PR vai para prestage. Eu preciso de um gate ainda pedindo aprovação. Eu preciso de um approve ali do work do GitHub,

**Renato Zannon:** É, é que isso aí é a gente usando,

**Aurelio Saraiva:** senão o P vai mandar.

**Renato Zannon:** é que a gente usando aprovação como engate para rodar o workflow. Eh,

**Aurelio Saraiva:** É isso

  
  

### **00:11:27**

  

**Renato Zannon:** eu acho que isso e e então inclusive fica acontecendo um negócio que eu acho extremamente irritante,

**Aurelio Saraiva:** aí.

**Renato Zannon:** que é um mês depois chega uma notificação de que o workflow falhou por falta de aprovação. Faz três meses que o negócio tá em produção já, mas ele fica chegando o erro.

**Aurelio Saraiva:** Uhum.

**Renato Zannon:** Cara, eu acho que aí é o a é usar outro trigger para esse

**Aurelio Saraiva:** Mas aí a gente usa o quê? Zão,

**Rafael Leonardo:** Não, mas uma uma coisa não mata outra assim,

**Aurelio Saraiva:** porque

**Renato Zannon:** M.

**Rafael Leonardo:** porque uma coisa é eu precisar de aprovação para fazer takeover, uma outra coisa Depois. do envirment. Uma outra coisa, eu precisar que alguém de uma determinada, sei lá, eh, de algum determinado nível de senioridade prove exigir

**Renato Zannon:** É, é que não, não é isso que não é esse o ponto, Rafa. O ponto é que o no workflow eh que vários times seguem,

**Rafael Leonardo:** M.

**Renato Zannon:** a gente inicia o deploy para preview. Preview na verdade que é stage, né? Enfim, inicia o deploy para stage em toda a PR.

**Aurelio Saraiva:** Toda vez que faz um push.

**Renato Zannon:** E aí,

  
  

### **00:12:26**

  

**Aurelio Saraiva:** Toda vez que faz um push.

**Renato Zannon:** e aí a E aí a única coisa que impede toda PR de fazer takeover staging é o gate de aprovação do Invent.

**Rafael Leonardo:** Não, tudo bem. E é, mas esse é o nosso

**Aurelio Saraiva:** para preview. Aí sim, mas aí se stage assim stage,

**Rafael Leonardo:** suficiente.

**Aurelio Saraiva:** se a gente tá usando a mesma nomenclatura de environment para stage do PR e para stage de produção, né, a gente tá falando que as duas vão ter aprovação ou a gente vai ter que ter duas diferentes.

**Rafael Leonardo:** Não, não, não, não. Beleza. É que o meu ponto é num primeiro momento, qualquer um pode aprovar o environment staging. não tem alçada num segundo, no momento, eh, não é qualquer um que pode aprovar staging para branch, mas é qualquer um que pode aprovar staging na master. Esse é o meu ponto. E é aí onde eh onde uma GitHub app de alçador de aprovação me

**Aurelio Saraiva:** No.

**Rafael Leonardo:** parece

**Renato Zannon:** É, é que eu acho que na verdade a discussão era como fazer com que a gente não precise dessa aprovação na master,

**Rafael Leonardo:** beleza. É, de fato não precisa,

**Renato Zannon:** né?

**Rafael Leonardo:** cara.

  
  

### **00:13:32**

  

**Rafael Leonardo:** Tipo,

**Aurelio Saraiva:** Tá, mas vamos lá. Talvez eu tenha uma uma outra alternativa,

**Rafael Leonardo:** OK.

**Aurelio Saraiva:** tá? Talvez seja uma gambeta, mas funciona, funcionaria, tá? Eu consigo usar dois eh dá pra gente usar dois environment, tá? Na no mesmo workflow, tá? Eh, o que acontece, né, o default da branch, eh, na branch master ali, né, a gente segue ali com stage, tá, que é o environment padrão, tá?

**Renato Zannon:** Чи

**Aurelio Saraiva:** Eh, só que aí no no workflow compartilhado, quando eu tô trabalhando com uma brinch, né, eu tenho dois env eu uso para fazer a aprovação do Gator, né, e em seguida ele vai migrar pro pro outro que não tem aprovação, ele vai manter o o registro ali que passou corretamente, tá? Eh, o primeiro ele vai pedir aprovação no gate normal, como todo mundo já tá fazendo no fluxo atual. Conselharia, não é um custo alto aí e é transparente para todo

**Renato Zannon:** É, é,

**Aurelio Saraiva:** mundo.

**Renato Zannon:** você tá usando um envirment que na verdade não é um

**Aurelio Saraiva:** É,

  
  

### **00:14:42**

  

**Renato Zannon:** envirment.

**Aurelio Saraiva:** eu tô usando é que na verdade os dois os dois casos ali, tanto de preview quanto de eu tô usando envar, tá? Para gerenciar o controle de fluxo de de deploy no nos ambientes, né?

**Renato Zannon:** É questi a

**Aurelio Saraiva:** Eu quero que eu quero que o depois seja eu. Eu quero que o deploy seje eh seja intencional, né, e não por causa de um push,

**Renato Zannon:** Não, isso eu concordo.

**Aurelio Saraiva:** né?

**Renato Zannon:** Isso eu concordo. Tanto que assim aqui pit hub dificulta muito a nossa vida aqui, mas para mim o fluxo ideal é um comentário marcando um bote, sabe? Do tipo @clitas faça esse deploy para mim em stage em preview ou station que seja. Eh, e aí roda uma workflow associado àquela PR que faz a parada. Só que isso é, cara, um parto para fazer noit

**Aurelio Saraiva:** Ah, dá para fazer, mas eu acho, é que eu acho feio e deselegante aí,

**Renato Zannon:** eh,

**Aurelio Saraiva:** sabe? É ali, eu ten que comentar no PR.

**Rafael Leonardo:** Só consigo lembrar do Seródio e seus 98 comentários pro Atlantis Rodra Forna Pai, cara.

  
  

### **00:15:47**

  

**Renato Zannon:** eu acho,

**Rafael Leonardo:** É justo.

**Renato Zannon:** enfim, eh, o Guit podia dar uma solução mais elegante para isso que eu queria acho que é,

**Rafael Leonardo:** Ah, eu

**Renato Zannon:** tudo bem, a gente pode discordar na solução final. Eh, mas assim, eu não acho totalmente ruim a sua ideia,

**Rafael Leonardo:** concordo.

**Renato Zannon:** Orélio. Eh, por mais que seja uma gabiara, eh, mas deixa eu colocar de outra forma para ver se eu entendi o que você tá dizendo. Eh, a gente mantém o environment staging, como a gente tava discutindo, envarment staging é usado como gate para deploy em todos os deploys, em todos os deploy para stagmente sem aprovação. Vou colocar dessa forma.

**Aurelio Saraiva:** Uhum.

**Renato Zannon:** Eh, e aí no caso de deploy preview, a gente coloca um segundo environment cover

**Aurelio Saraiva:** Depois

**Renato Zannon:** stage. Vou chamar de takeover staging.

**Aurelio Saraiva:** presto.

**Renato Zannon:** Decover stag tem é um environment virtual, certo? que nunca é usado sozinho, sempre é usado como um gate staging e somente no fluxo de pele. E aí a gente usa esse cara como um gate de aprovação, no caso da você quiser fazer takeover de staging, isso como uma gambiarra em cima da opção de a gente ter um gate via por request analyzer, por exemplo, ou uma solução maior melhor através do gate

  
  

### **00:17:09**

  

**Aurelio Saraiva:** Sim, eu poderia usar essa mesma solução, tanto para evitar o fluxo contínuo de deploy ambiente, né? Eh, e também como gator de aprovação da liderança, ou seja, porque eu vou lá e defino quem que pode aprovar esse gate, né?

**Renato Zannon:** Para mim funciona. Não é elegante, mas funciona.

**Rafael Leonardo:** É, beleza,

**Renato Zannon:** Que que você

**Rafael Leonardo:** cara. Eu acho,

**Renato Zannon:** acha?

**Rafael Leonardo:** eu para mim é confuso essa etapa intermediária de usar o deploy blá blá blá takeover. eh para adiar a extensão de uma GitHub, essencialmente.

**Aurelio Saraiva:** Mas para o que é que Yeah. de maget reback para fazer isso,

**Rafael Leonardo:** Porque daí eu usaria só o envirment staging e delegaria para GitHub App saber se eu preciso de aprovação ou não. E aí, p\*\*\*\*,

**Aurelio Saraiva:** mas alguém vai ter que

**Rafael Leonardo:** na pipeline defult, na pipeline default,

**Aurelio Saraiva:** aprovar.

**Rafael Leonardo:** eu simplesmente teria eh uma uma um desmembr eu tenho dois deploits que ficam pending que eu precisar escolher entre um deles, tipo deployw. Qualquer um pode aprovar, eu crio um preview environment vai filhão. Só que aí eu cancelo o takeover ou eu aprovo o takeover via ambiented staging com alçadas se eu tiver e tal, via GitHub App. E aí eu cancelo o deploy perv se eu fizer isso, eh, porque um deveria necessariamente anular o outro,

  
  

### **00:18:48**

  

**Aurelio Saraiva:** Ah, hoje a gente nãoou um outro assim, eu posso rodar os dois. Por que que eu anularia? Porque assim, eu vou ali,

**Rafael Leonardo:** Mais

**Aurelio Saraiva:** eu testei no meu ambiente de preview. Perfeito. Fiz o meu teste, avancei, tudo funciona, tudo perfeito. OK. Agora eu tenho um cenário aqui que eu preciso, uma segunda fase, preciso testar de forma integrada para ver se real negócio funciona. Aí eu faço um deploy e esteja, mas necessariamente eu preciso ir lá e anular o ambiente de preview.

**Rafael Leonardo:** tá? Então a gente volta para quatro environments, um deles é production, um deles é staging,

**Renato Zannon:** Era

**Rafael Leonardo:** um deles é deploy to preview e outro deles o o nome que você tinha sugerido é deploy toal takeovers ou não?

**Renato Zannon:** stage

**Aurelio Saraiva:** Não,

**Rafael Leonardo:** Tá beleza?

**Renato Zannon:** takeover.

**Aurelio Saraiva:** mas eu mas eu não entendi ainda, tá? Rafa,

**Rafael Leonardo:** Toma,

**Aurelio Saraiva:** eu uso do git para o gitpo, tá?

**Rafael Leonardo:** cara,

**Aurelio Saraiva:** Que como que a gente gerenciaria,

**Rafael Leonardo:** porque a regra

**Aurelio Saraiva:** como que o usuário ia interagir para liberar, né?

  
  

### **00:19:46**

  

**Rafael Leonardo:** de Bom, deixa eu, já que a gente tá empolgado nisso, eh deixa eu mostrar o que que é o lance do Envirment. Cara, essencialmente a gente pode ter o environment sem restriction de aprovação nenhuma, como é o caso desse aqui, eh, que consequentemente não precisaria de aprovação,

**Aurelio Saraiva:** Угу.

**Rafael Leonardo:** certo? Só que aí ao mesmo tempo eu posso adicionar uma uma GitHub. É, ele não tem record de review, na verdade. Eh, mas ao mesmo tempo eu posso adicionar uma app customizada aqui, eh, que vai avaliar,

**Aurelio Saraiva:** Угуm.

**Rafael Leonardo:** por exemplo, se eu deveria ter um record de review para esse envoir, porque a gente não quer que estejam preciso de review paraa aprovação quando a branch for master ou main, mas a gente quer que Stagem precisa de aprovação quando for um takeover. O que a gente tá fazendo é a gente vai ter um environment. que vai ser, sei lá, stage takeover e esse cara vai ter um requisito de aprovação. Eu não precisaria desse terceiro, desse quarto environment só para poder segurar o gating de se aprova ou não aprova para poder usar stagion. Esse é o ponto. Mas assim, cara, tá tá tranquilo. Para mim

**Aurelio Saraiva:** Mas, mas, mas assim, supondo que supondo que a Gate Rebec retorna aí,

  
  

### **00:21:17**

  

**Rafael Leonardo:** funciona.

**Aurelio Saraiva:** OK? Eh, a Brente precisa de de aprovação adicional. Eh, da onde que vem a lista das pessoas que pode

**Rafael Leonardo:** A ser modelado. Eh,

**Aurelio Saraiva:** aprovar?

**Rafael Leonardo:** pode ser um arquivo em rapple e sei lá, responsáveis. Pode ser um arquivo y coder e responsável pel aquele code o pode ser um arquivo

**Aurelio Saraiva:** Uhum.

**Rafael Leonardo:** y tribe responsável pela aquela tribe. Eh, putz, modelagem possivelmente dentro do publication analyzer.

**Renato Zannon:** É, eu acho que esse esse ponto do do Aurélio concorda assim que que talvez onde ele tava ligando que é eu acho que essa é uma solução melhor, ao mesmo tempo, acho que é uma solução que a gente ainda precisa experimentar um pouco a o X, né? E e então,

**Rafael Leonardo:** Bum.

**Aurelio Saraiva:** Так.

**Renato Zannon:** principalmente a aprovação, porque a aprovação não vai ser a mesma coisa de wire ativa do que hub, como é no caso do Incar, né? A gente tem que ver por onde se vai ser o comentário, se vai ser recebe alguma coisa no SWC, enfim, a gente vai ter que modelar como é que é UI.

**Aurelio Saraiva:** É, acho que tem que fazer uma,

  
  

### **00:22:22**

  

**Rafael Leonardo:** Tá tranquilo.

**Aurelio Saraiva:** tem que fazer uma porflow mesmo.

**Rafael Leonardo:** Bom, a gente segue com quatro envarments padronizados, tá tranquilo. Eh, outros,

**Renato Zannon:** A volta dos que não foram.

**Rafael Leonardo:** Oi, a volta dos que não foram.

**Renato Zannon:** A volta dos que não

**Rafael Leonardo:** A volta dos que não foram.

**Renato Zannon:** foram.

**Rafael Leonardo:** Eh, e aí tem só o lance de agora precisa ajustar o workflow compartilhado e o compartilhado

**Aurelio Saraiva:** Ai,

**Rafael Leonardo:** para cotlin as doc dele sobre o staging takeover.

**Aurelio Saraiva:** tá, eu puxo esse ponto aí, atualizar lá.

**Rafael Leonardo:** Belê? Eh, daí a gente tem o workflow centralizado para Cotlin, que a gente vai comentar de novo. Eh, o workflow centralizado para fazer clitas deploy. Eh,

**Renato Zannon:** Não fazer inverso.

**Rafael Leonardo:** inverso, sim, eu falei e falei: "Tem que inverter e pensei, na verdade. Eh, perfeito." E aí, cara, próximos temas. Eu queria aproveitar, ainda não foi, eu já queria falar sobre sobre padronização de comit trailer, eh, comitter email e assinatura de comit.

**Renato Zannon:** Assinatura de COVID não é cedo ainda, dado que a gente não tem a solução

  
  

### **00:23:36**

  

**Aurelio Saraiva:** Okay.

**Renato Zannon:** fechada.

**Rafael Leonardo:** Eh, o que que a gente usaria como solução para isso? Diferente de publica sua RSA ou GPG na sua conta do GitHub, que já é pessoal.

**Renato Zannon:** Eh, eu diria que eu não sei se eu quero Quero necessariamente falar pra galera fazer

**Rafael Leonardo:** Eu

**Renato Zannon:** isso antes de talvez discutir com mais calma com Infosc se não tem algo nível organizacional que a gente pode fazer.

**Aurelio Saraiva:** dúvida. O que que a gente ganha com isso? Eu confesso que eu não sei, tá? Eu uso aqui, tá? Mas eh tá configurado ali porque eu teveia on configurado,

**Renato Zannon:** Cara, o o ganho,

**Rafael Leonardo:** ganho marginal.

**Renato Zannon:** eu usar essa frase, o ganho marginal e essencialmente garantir,

**Aurelio Saraiva:** Угу.

**Renato Zannon:** por exemplo, hoje eu posso vir aqui e fazer um commit dizendo que eu sou Aurélio e dar um push e o GitHub acredita. A única coisa é que ele vai aparecer como under files. Eh, o que é possível fazer é você configurar no seu perfil falando que eh os seus seu a gente consegue fazer isso no repositório colocando que todos os comits têm que ser assinados e aí um ator não pode criar um comite com o nome de outro.

  
  

### **00:24:54**

  

**Renato Zannon:** Eh, porque assim, a permissão de plush é equivalente a você conseguir dar plus de de comits de qualquer

**Aurelio Saraiva:** Tá OK. Tá.

**Rafael Leonardo:** Isso aí.

**Aurelio Saraiva:** É, no mundo de criando um monte de coisa faz sentido ter uma

**Renato Zannon:** pessoa.

**Aurelio Saraiva:** assinatura.

**Rafael Leonardo:** É, mas assim, ao mesmo tempo, cara, eh, se a gente, eu tinha começado uma trade sobre isso com Infosac, mas putz, os meninos estão com muita coisa para ver e aí ainda não deu para chegar nessa.

**Renato Zannon:** What?

**Rafael Leonardo:** É, tá tudo bem, eu

**Renato Zannon:** Uhum.

**Rafael Leonardo:** dropo.

**Renato Zannon:** Sendo muito honesto, cara, eu acho que é gastar largura de banda com que o resultado é pequeno.

**Aurelio Saraiva:** Tá. O que dá para fazer, ô Rafa, é assim, pode lançar uma uma recomendação para todo mundo aí, né? e começar a ver a a adoção de quantas pessoas por conta própria estão configurando o as estruturas, tá? Dá para criar uma rolet lá que ela fica no modo eh avaliação e ela eh notifica sempre que que ocorreu alguma coisa fora do padrão, tá? Inclusive o o formato da mensagem do comite, tá?

  
  

### **00:25:59**

  

**Aurelio Saraiva:** Dá pra gente validar que tem que ter convenção de de formato de comite, tá?

**Rafael Leonardo:** É assim, o acho que sobre essa natura, beleza,

**Renato Zannon:** Угу.

**Rafael Leonardo:** o ativo no modo audit vai filhão. A gente deixa na DR como um fator que é recomendado, eh, mas tá passo. No futuro, é recomendado por, sei lá, questões de de segurança, ainda que dê para ver que foi o Zannon que puxou no nome do do Aurélio. Eh, sem sem problemas

**Renato Zannon:** Só, só três aí,

**Rafael Leonardo:** aqui.

**Renato Zannon:** eu acho que isso aqui pode ser mais importante a partir do momento que a gente e aí acho que a gente tem muita coisa infante disso, mas quando a gente vai falando de proveniência de de código,

**Rafael Leonardo:** É isso. É

**Renato Zannon:** que aí eu posso ter, por exemplo,

**Rafael Leonardo:** isso.

**Renato Zannon:** uma imagem docker que deriva da assinatura de todos os comites, de todas as dependências para poder garantir que não teve um ataque de supply chain, né?

**Rafael Leonardo:** Exatamente.

**Renato Zannon:** Aí sim, mas eu acho que a gente tá bem longe disso, tá?

**Rafael Leonardo:** falou:

**Renato Zannon:** Amen.

**Rafael Leonardo:** "Cara, fechou, só vou deixar recomendação, ativa o rolê em modo audit e aí eu vou precisar, tem um uma das paradas eh na ADR, que também fala sobre a assinatura de comit, vou vou editar esse trecho." Eh,

  
  

### **00:27:13**

  

**Rafael Leonardo:** eu tô falando sobre uma data de início para obrigatoriedade de um trailer de comit e do comit email. A gente deve estar com, sei lá,

**Aurelio Saraiva:** Ah.

**Rafael Leonardo:** 70% de cobertura de comitemil com @creditas. Eh,

**Renato Zannon:** Qual trailer?

**Rafael Leonardo:** oi.

**Renato Zannon:** Qual o trailer que é que

**Aurelio Saraiva:** Что?

**Rafael Leonardo:** O comit que tá entrando é o de,

**Renato Zannon:** eu

**Rafael Leonardo:** deixa eu ver aqui, o trailer, é o AI assister, eh, setado como yes ou no.

**Renato Zannon:** Mas aí se eu fizer um commit manual eu tenho que explicitamente vocêar com fals?

**Rafael Leonardo:** Sim, cara. Mas tá entrando assim, pode não ser a alternativa mais prática, mas em conjunto no Dev Experience tem um hookzinho de pré-commit, se você quiser olhar, que define isso. Então, pô, tem alguma fricção para você conseguir puxar um commit, mas configura um pré-commit hook e isso entra automaticamente.

**Renato Zannon:** Mas a gente não pode assumir que não ter o trailer pro implica falso.

**Rafael Leonardo:** Ah, como é que eu valido isso via rul se está sendo definido ou não?

**Aurelio Saraiva:** Tá, você cria duas rolets ali, tá? Eh, se eu não me engano, acho que você pode definir ali que eh se for assinatura de e-mail creditas, né?

  
  

### **00:28:35**

  

**Aurelio Saraiva:** Eh, você pode trabalhar com uma rolet, se não for trabalhar o e-mail crédito,

**Renato Zannon:** Так.

**Aurelio Saraiva:** trabalho com uma outra uma outra estrutura. Não vale, mas talvez seja possível a gente criar regras diferentes.

**Renato Zannon:** Não, mas espera, eu eu me confundi agora. Acho que a gente tava falando da questão de ter o AI assisted como obrigatório em todos os

**Aurelio Saraiva:** Isso porque assim,

**Rafael Leonardo:** Isso

**Aurelio Saraiva:** por padrão, porque assim, por padrão todo.

**Rafael Leonardo:** aí.

**Renato Zannon:** comites.

**Aurelio Saraiva:** Ah, tá. É que eu ia assistir no final vai ser comentado com os horas da Creditos, né? Tô olhando agente autônomo, né?

**Renato Zannon:** É, é. O ponto é, cara, eu fiz um cometi esse esse pecado que é fazer um comite manual. É. E

**Aurelio Saraiva:** É, é expressão regular, tá? Assim, é, é uma expressão regular.

**Renato Zannon:** aí,

**Aurelio Saraiva:** Dá para fazer expressão regular que vale tudo isso aí, tá? É,

**Rafael Leonardo:** Não,

**Aurelio Saraiva:** dá fazer um soft inteiro.

  
  

### **00:29:29**

  

**Rafael Leonardo:** boa. Isso, isso já tá pronto. O grande ponto é faz, tipo, eu quero ter aflição de que eu garanto que vai estar presente, definido como true ou false, ou eu quero assumir o risco de alguém sem querer não ter adicionado quando eu deveria ser true. Acho que p\*\*\*, se você não usou, cara, tá tudo bem ser falso. O grande problema é o falso positivo que isso tende a gerar. Eh, assim, a gente tá com uma noção até que razoável do Harness. Então, como isso é uma como isso era uma implementação préners, tipo, pareceu fazer sentido. Acho que agora dá para limitar a obrigatoriedade só o comitê email e vida que segue.

**Aurelio Saraiva:** É,

**Renato Zannon:** É,

**Aurelio Saraiva:** mas assim

**Renato Zannon:** eu acho que tem a chance de você ter um falso negativo também, Rafa, eh, nesse negócio que é dependendo da implementação.

**Aurelio Saraiva:** o

**Rafael Leonardo:** He.

**Renato Zannon:** Se, por exemplo, eu coloco lá no meu template defult, que é false, eh, e o meu agente não tá usando harness, ele só faz git commit, vai entrar como false. E aí foi com a

**Aurelio Saraiva:** mas é só mas é um detalhe, tá?

  
  

### **00:30:30**

  

**Aurelio Saraiva:** assim, eh, a do adoção do Harn, tá, é baixa na Creditas, tá? Não é alta,

**Renato Zannon:** gente.

**Aurelio Saraiva:** tá? A gente fez uma, tava conversando com o Evandro e com o Daniel esses dias, tá? E a torção não é não é tão massiva quanto imagina, tá? Só que eh como tá todo mundo usando o cloud code ali, existe diretrizes na ORG, na org da na configuração da ORG nossa, que estabelece como que o cloud code deveria fazer os commit. Então os commit, independente se a pessoa tá usando harness ou não, eles saem padronizado com padrão de acreditas, tá? Ou seja, eh cada vez que você abre a sessão, ela tá carregando o contexto de memória que é compartilhado da empresa. Então, eh,

**Rafael Leonardo:** Так.

**Aurelio Saraiva:** e ali já tá essa, essas configurações, essas informações no comit, tá?

**Renato Zannon:** Tudo bem? que direto eu tô aqui com o Cloud Code, ele faz sem o trailer e eu inclusive tenho que pedir para ele fazer um rebase depois.

**Aurelio Saraiva:** Sério? Nossa, eu não consigo fazer um comite aqui sem sem isso.

  
  

### **00:31:30**

  

**Renato Zannon:** Sério?

**Rafael Leonardo:** Eu consigo, cara.

**Aurelio Saraiva:** El Ele diz que eu violo as regras da organização.

**Renato Zannon:** Ele faz isso de vez em quando também, só que aí de vez em quando ele esquece. Então assim,

**Aurelio Saraiva:** Ah, tá.

**Renato Zannon:** eh,

**Aurelio Saraiva:** É, aí eu não eu não auditei tudo, né?

**Renato Zannon:** se então e se a gente não faz um hook para garantir e mesmo assim eu já peguei caso de hook que não é executado, mas aí acho que é outra coisa, acho que é bug. Eh, cara, assim, colocar no no cloud MD o nível organização como texto é uma sugestão, a gente tem que assumir isso. Eh,

**Aurelio Saraiva:** Так.

**Renato Zannon:** mas assim, sendo muito honesto, isso para mim parece um problema pequeno,

**Rafael Leonardo:** Ah,

**Renato Zannon:** tipo,

**Rafael Leonardo:** eu também, cara.

**Renato Zannon:** eh, tipo, sei lá, toda a questão de atribuição para mim é sempre vai ser uma medida falha para

**Rafael Leonardo:** Eu

**Renato Zannon:** c\*\*\*\*\*\*, assim, eh, sei lá, tem sessão que eu tô aqui que o CL simplesmente nem esquece de fazer o convite, aí eu vou lá e, p\*\*\*, ao invés de eu falar para ele, faz o comit assim assassado, eu falar e faz comit.

  
  

### **00:32:32**

  

**Renato Zannon:** Mas o código foi dele e vice-versa. Então, cara, sei lá. Eh, mas enfim, eh,

**Rafael Leonardo:** tá,

**Renato Zannon:** entendo que tem essa esse essa demanda da empresa da Argentina

**Rafael Leonardo:** a É assim, acho que essencialmente é a minha preocupação, cara. A gente tem uma vantagem de est usando só o cloud code por enquanto, inclusive tem uma trend aí, eh, só para você saber, Aurélio, sobre descontinuação de licença do Copilot para pessoas, Okay. Enfim, eh, ficou caro para c\*\*\*\*\*\* agora a partir desse mês, inclusive. Eh,

**Aurelio Saraiva:** Угуm.

**Rafael Leonardo:** e cara, acho que se a gente tá conseguindo medir com o trailer no modo de audit, ou seja, ele não tá sendo enforçado agora e a gente tá, cara, eu honestamente, vamos seguir só com e-mail e vida que segue. O resto vai de recomendado de

**Aurelio Saraiva:** Uhum. Tá.

**Rafael Leonardo:** boa.

**Aurelio Saraiva:** O qu dizer que vou sentir falta do tá?

**Rafael Leonardo:** Sério?

**Aurelio Saraiva:** Se eu, cara, eu não concordo com ele, tá? Mas assim, quando eu entro no PR ali, tá? Eh, eu uso @copilot resolver conflito da minha PR, eh, mudar o nome da método, do método,

  
  

### **00:33:40**

  

**Rafael Leonardo:** Ah,

**Aurelio Saraiva:** resolver essas coisas.

**Rafael Leonardo:** isso dá,

**Aurelio Saraiva:** E,

**Rafael Leonardo:** isso dá para deixar.

**Aurelio Saraiva:** cara,

**Renato Zannon:** fazer

**Rafael Leonardo:** Isso dá para

**Aurelio Saraiva:** é, e isso aí, cara,

**Rafael Leonardo:** deixar.

**Aurelio Saraiva:** pô, isso aí é vida, assim, porque eu vou ali,

**Renato Zannon:** com

**Aurelio Saraiva:** faço um comentário no PR, ele resolve e vou fazer outra coisa. Não tenho que abrir o PR resolver uma treta lá.

**Rafael Leonardo:** Isso tá de boa, dá para manter. É, o grande lance é você plugar na IDE e usar o copilot no VS Code ou

**Aurelio Saraiva:** Boa. Ah, não.

**Renato Zannon:** Ah, p\*\*\*.

**Rafael Leonardo:** intel.

**Renato Zannon:** É,

**Aurelio Saraiva:** Esse aí eu já tô,

**Renato Zannon:** é,

**Aurelio Saraiva:** cara. Já tá, já tô 8 meses

**Rafael Leonardo:** Ainda tem.

**Renato Zannon:** não imagina que tem, mas quer dizer,

**Aurelio Saraiva:** sem

**Renato Zannon:** eu acho que ainda tem o o auto compete que o auto compete também cai, f\*\*\*-se. Mas eh, mas eu acho que eu tenho ele habilitado aqui ainda.

**Aurelio Saraiva:** caro

  
  

### **00:34:21**

  

**Renato Zannon:** Mas o copilotá faz tempo que eu não

**Aurelio Saraiva:** desde que eu instalei o cloud code e desde que eu saí do V Code,

**Renato Zannon:** uso.

**Rafael Leonardo:** Boa.

**Aurelio Saraiva:** desde então eu só uso via interface ali só para pedir fix. Fixa no

**Renato Zannon:** É, eu eu gosto do cojil dele.

**Aurelio Saraiva:** PR.

**Rafael Leonardo:** Eu também. Também. Eh, mas aí dá para continuar usando lança, é só a gente vai ter que colocar um budget lá de tipo, sei lá, 1000 doleta por mês e para ser usado para usuários que estão sem atribuído. O grande problema é que, cara, a gente gastava 3.500 por mês para ter acesso a um número X de AI credits e agora a gente vai ter 1/3 disso. Então, eh, p\*\*\*\*, é muito mais barato upar umas 50 pessoas para premium no cloud Teams e pagar um budgetzinho para code review no GitHub do que qualquer outra coisa.

**Aurelio Saraiva:** Tá. Po usar esse bud aí pro Code Rabbit,

**Renato Zannon:** Mhm.

**Rafael Leonardo:** Exato. Exato.

**Aurelio Saraiva:** né?

**Rafael Leonardo:** Boa. Eh, próximos tópicos. Eh, uma parada que eu queria aproveitar o fórum e etc para revisitar, eh, uma DR que o Jean mergiou esses dias sobre revisitar o modelo de responsabilidade de plataforma compartilhada, tipo, olha, a que tá lá no Creditas que você faz deploy, ela ainda é sua, então se ela não tá mais no ar, você tem que atualizar.

  
  

### **00:35:49**

  

**Rafael Leonardo:** Eh, putz, quando você cria, tem o production ressar para produção, você não coloca em prod. É, é meio chovendo molhado,

**Aurelio Saraiva:** M.

**Rafael Leonardo:** mas enfim, ao mesmo tempo, eh, a gente teve um turnover muito alto dentro do time no geral. Eh, isso tem começado a doer tanto em DBRE quanto em Foundation. Ó, meu deploy quebrou, olha aí para mim. p\*\*\*\*, brother, eh, sua aplicação quebrou na inicialização, cara. Você não viu isso não?

**Renato Zannon:** Ai tá em crash loop,

**Aurelio Saraiva:** M.

**Renato Zannon:** cara. Você tá não compila o negócio, não? Compila não chegou. Enfim, não sobe o negócio, pô. Olha o log aí. Justo. Eh, eu tô pensando até, cara, gosto da sugestão e acho que até cheit de de developer hub assim rapidão, do tipo, quais são as minhas aplicações. Não sei se todo mundo tem noção,

**Aurelio Saraiva:** É,

**Renato Zannon:** enfim.

**Aurelio Saraiva:** então sobre esse negócio, eh, quais são as aplicações aí, tá? Eh, deixa eu só dar um passinho para eles aí.

  
  

### **00:36:52**

  

**Aurelio Saraiva:** trazer uma outra, ressuscitar um outro tema, tá? Eh, tem rolado que a gente tá fazendo uma planilha, tá, do grupada com todos os times, squad, pres, tá, eh, e-mail e gitubitub, o username do GitHub de todo mundo, tá? Eh, eu tô querendo puxar isso aí novamente e criar um processo para criar o as entidades no backstage corretamente lá, tá? Eh, essa mesma aí, eh, criar automaticamente, tá? E aí, eh, atribuir a a cada aplicação, mudar o spec para ser um específico e não mais uma drive, tá? E criar a o gitub team automaticamente com base no nome das pessoas, tá? Então, eh, de certa forma, né, a pessoa ela vai perder o acesso à aplicação se ela não for não for a, então a gente mantém o negócio meio que atualizado, tá? Ou seja, a liderança tem que manter a planilha atualizada para garantir que as pessoas têm os acessos corretos dos codeer validados, né? De certa forma aí a gente consegue talvez ter um pouco mais de controle, né, sobre quem que a aplicações, quem que quem não deveria ter, porque hoje tá meio que eu tenho um monte de aplicação ali que o code é uma X, eh, mas a no backstage é outro, não tem nada a ver com a de aplicação

  
  

### **00:38:25**

  

**Renato Zannon:** Justo. É. E aí você vai e tá apontando fim que nem existe mais.

**Aurelio Saraiva:** que nem existe mais.

**Renato Zannon:** Eh, mas que eu ia comentar, eh, gosto muito da ideia. Eh, não sei se a planilha é o maior lugar, mas que seja tendo um lugar certo que seja. Eh, eu só ia sugerir puxar uma pessoa, uma pessoa aí que tá muito empolgada, fedendo a leite ainda, acabou de chegar. Eh, Mateus Fonseca e novo spec de AM. Menino tá empolgado,

**Aurelio Saraiva:** Так.

**Renato Zannon:** tem sangue no olho, dos códigos. Eh, e talvez seja uma boa pessoa para no mínimo trocar ideia, senão delegar a parte da implementação. Deixa eu mandar o dele.

**Rafael Leonardo:** Boa. Eu ia falar justamente sobre isso,

**Aurelio Saraiva:** Ja.

**Rafael Leonardo:** cara. Para mim, essa sua mensagem tá un readed, não porque eu ignorei, mas porque eu falei: "p\*\*\*\*, eu não vou ler, porque quando eu sentar eu vou puxar isso daqui." Eh, eu só queria fechar essas outras coisas antes. E aí, p\*\*\*\*, veio o Mateus, eu falei: "Agora eu não vou ler porque eu preciso falar sobre isso com Mateus, porque e a M tem que estar no loop assim. Acho que essencialmente é um modelo que eu particularmente acredito.

  
  

### **00:39:34**

  

**Rafael Leonardo:** Eh, você tem um efeito colateral claro para as pessoas que aí você não vai conseguir contribuir no projeto se a sua estrutura de timity não tiver fechada, não tiver redonda, você não revisa, você não seu líder tem que ir lá e atualizar ou você ou enfim. Esse bagulho tem date. Eh, pra gente isso é mega relevante no contexto de observabilidade,

**Renato Zannon:** Sor

**Aurelio Saraiva:** Угу.

**Rafael Leonardo:** porque a gente tá usando o Google Group como, tá usando o GitHub Group como grupo no DataDog, como time no datadog. Então, agrupando a você de observabilidade por lá. Eh, cara, daí o projeto tem que tá atualizado, velho. Não tem não tem ideia.

**Renato Zannon:** Sim, é, eu ia comentar justamente desse ponto do Google Groups.

**Rafael Leonardo:** Então,

**Renato Zannon:** Idealmente a fonte da verdade é o Google Group. Eh, mas aí, enfim, tem que ver o detalhe da

**Rafael Leonardo:** é que a gente tá assumindo que não vai ser agora, né?

**Renato Zannon:** implementação.

**Rafael Leonardo:** A gente tá assumindo que vai ser um GitHub Group que vai ser criado arbitrariamente por uma automação usando como origem a planilha do

**Aurelio Saraiva:** Isso, isso é isso mesmo.

**Renato Zannon:** É que é que a gente pode fazer,

**Rafael Leonardo:** Aurélio.

  
  

### **00:40:36**

  

**Renato Zannon:** ao invés de ter a planilha da Aurélio, ser a fonte Google Groups. Aí tudo vai

**Aurelio Saraiva:** Não, beleza.

**Rafael Leonardo:** O fora da rádio

**Renato Zannon:** bater.

**Aurelio Saraiva:** Aí eu você tá falando o quê? usar a planilha para alimentar o Google Groups e alimentar o GitHub ao mesmo

**Renato Zannon:** É,

**Aurelio Saraiva:** tempo.

**Renato Zannon:** na verdade eu tô falando,

**Rafael Leonardo:** aqui.

**Renato Zannon:** esquece para Lilha e usa o como fonte da

**Aurelio Saraiva:** É, o problema é que isso não vai funcionar para gestão, tá Zanão, porque assim, eh,

**Renato Zannon:** verdade.

**Aurelio Saraiva:** as pessoas são movimentadas de de squad A para squad B, faz um monte de movimentação aqui e assim, toda vez que rola um processo aí de, imagina só mudar uma pessoa no num grupo ali,

**Rafael Leonardo:** Cara, é ticket para lá,

**Aurelio Saraiva:** ser é guit para lá,

**Rafael Leonardo:** ticket para

**Renato Zannon:** Ah,

**Aurelio Saraiva:** lá,

**Renato Zannon:** mas é é que é só é só colocar os eles ou os managers que seja,

**Aurelio Saraiva:** não sei.

**Rafael Leonardo:** cá.

**Renato Zannon:** que é mais estável. Eh, como o administrador do grupo, não precisa fazer falar para ele fazer toda a movimentação.

  
  

### **00:41:31**

  

**Aurelio Saraiva:** Hã, tá beleza. É, a gente pode passar no processo aí de como é que isso funcionaria, tá? Mas ainda assim a planilha vai ser precisar ser usada, tá?

**Rafael Leonardo:** É, ainda assim,

**Aurelio Saraiva:** Ela ela tá sendo usada pelo eh vai precisar ser usada pelo P request analizer,

**Rafael Leonardo:** pô.

**Aurelio Saraiva:** tá? para fazer agrupamento do dos PRs por squads, tá? E uma das coisas que a gente tava querendo usar aí era claro, consumindo direto pro backstage,

**Rafael Leonardo:** Вот.

**Aurelio Saraiva:** seria no momento que eu faço M daquele PR, qual é o squad que aquela PR tá eer naquele momento, tá? Por quê? Porque o que acontece hoje, né? Eu tenho 10 pessoas que faz parte de um squad, só que se eu tiro duas pessoas do do squad ali, a métrica muda no passado, tá?

**Rafael Leonardo:** A gente não

**Aurelio Saraiva:** Então eu preciso consumir isso de algum jeito para gerar as métricas aí para substituir o code clim completamente,

**Rafael Leonardo:** congela,

**Aurelio Saraiva:** né?

**Rafael Leonardo:** a gente não congela isso no

**Aurelio Saraiva:** É assim,

**Rafael Leonardo:** evento.

**Aurelio Saraiva:** dá para conseguir e pede do Google, tá?

  
  

### **00:42:31**

  

**Aurelio Saraiva:** Não sei,

**Renato Zannon:** Uhum. Não,

**Aurelio Saraiva:** dá para fazer outra

**Renato Zannon:** tudo bem. Eu acho que eu comentei, mas assim, o ponto é ter uma fonte da verdade só.

**Aurelio Saraiva:** coisa.

**Renato Zannon:** Então que,

**Rafael Leonardo:** O que me

**Renato Zannon:** tipo, se for planilha, perdão,

**Rafael Leonardo:** preocupa

**Renato Zannon:** só para completar, se for planilha, então que a gente replique da planilha preocupa o grupo

**Rafael Leonardo:** justo é assim,

**Renato Zannon:** também.

**Rafael Leonardo:** o que me preocupa na abordagem do Google Group também, não da planilha, mas enfim, é o lance de eh pessoas senior minos, fazendo parte de mais de um squad. Eh, porque no caso do Google Group, talvez seja mais fácil você não perceber que isso tá acontecendo, mas enfim, eh, modelagem específica pra gente falar

**Renato Zannon:** Uhum. Não, mas eu concordo. Tem que tem que tá claro isso.

**Rafael Leonardo:** sobre

**Renato Zannon:** Tem que primeiro tem que ser uma possibilidade,

**Aurelio Saraiva:** Uhum.

**Renato Zannon:** eh, porque tem muitos casos, né? Mas ao mesmo tempo também não pode ser algo que passa

**Rafael Leonardo:** exatamente.

**Renato Zannon:** desapercebido.

**Aurelio Saraiva:** Tá, mas de qualquer forma, eu acho que vale um tema pra gente ressuscitar isso aí, tá?

  
  

### **00:43:34**

  

**Aurelio Saraiva:** Eu acho que agora a gente pode reorganizar aí para eh também tava na minha lista aqui,

**Renato Zannon:** Perfil.

**Aurelio Saraiva:** Rafaelinho, eu avancei. Então, tentando terminar um monte de coisa aqui para pegar mais uma coisa para para organizar.

**Renato Zannon:** Rafa, você acha que caberia falar 5 minutos que seja sobre o grito de

**Rafael Leonardo:** p\*\*\*\*,

**Renato Zannon:** 3.0?

**Rafael Leonardo:** como eu deixei isso de fora, cara?

**Aurelio Saraiva:** E a previu não dá, não vai ficar, não dá, não vai ficar pronto aí até

**Renato Zannon:** Quarta-feira não. Até quarta-feira não. Mas o Claudinho tá trabalhando aqui. Vamos ver. Acho que ele não vai terminar não.

**Rafael Leonardo:** Não bateu no limite do Fable ainda.

**Renato Zannon:** Segunda-feira, pô. O meu meu limite reseta domingo ainda não.

**Rafael Leonardo:** Entendi. Tá. Então ficamos com eh acho que vale rever a ordem. Eu até começaria da seguinte forma, eh, criação dos hyples via developer hub. Eh, é isso aí. Criação do Credita JWT 2.0. Cara, se você não viu, veja, porque isso é importante. Eh, quatro environments padronizados que agora vão existir em todo o rappole são production staging, staging takeover e deploy preview.

  
  

### **00:44:53**

  

**Rafael Leonardo:** eh workflow centralizado de deploy do acredditas e relembrado até de corte, porque a partir de uma determinada data o clitas setup cliditas e aí rodar o CDAS deploy na pipeline não vai funcionar. Eh, workflow centralizado para cotlin, se você tá usando ele, esquece o lance do workflow do Citas Deploy. Eh, isso não se aplica para você.

**Aurelio Saraiva:** Угу.

**Rafael Leonardo:** Então, está usando Cotlin, migra pro workflow centralizado de Cotlin, vai, filhão. Eh, comitter e-mail agora é obrigatório, p\*\*\*\*, trailer e assinatura de commit segue sendo eh recomendado. e sobre modelo de responsabilidade, putz, plataforma versus eh responsabilidades do time de plataforma e responsabilidades do time de produto e engenharia.

**Renato Zannon:** Tô só refletindo sobre a ordem. Tô pensando se esse último não mereceria ver vir antes,

**Rafael Leonardo:** Boa.

**Renato Zannon:** porque o a a narrativa ali é do tipo agora a responsabilidade de vocês ajustarem suas aplicações de basicamente todos os itens

**Rafael Leonardo:** Justo, justo.

**Renato Zannon:** aí.

**Rafael Leonardo:** começaria com esse item como terceiro.

**Renato Zannon:** Acho que sim.

**Aurelio Saraiva:** Pode ser. Eu tô pensando aqui se tem mais alguma coisa pra gente.

**Renato Zannon:** Acabou.

  
  

### **00:46:33**

  

**Aurelio Saraiva:** Tem tanta coisa que foi mexida. Não, acho que é isso mesmo. Mas o o do Envirment a gente vai fazer via a aplicação lá de patronalização do GitHub, né?

**Rafael Leonardo:** Cara, podemos ou podemos fazer via safe settings. Agora ele já tá para negócio para esse aí

**Aurelio Saraiva:** Tá?

**Rafael Leonardo:** também.

**Aurelio Saraiva:** É porque o nas aplicações COTN ali, tá? Eu tenho um processo no GitHub Manager lá, um projeto que ele cria automaticamente em todos os repositórios, né? Ou seja, ele mantém sincronizado ali, mesmo que a pessoa modifique, ele mantém sincronizado, né? Mas aí eh isso foi eu fiz antes de você colocar aquele padrão lá do do da aplicação que você criou, né?

**Rafael Leonardo:** Creio não, pô. Eu só usei o pensar isso que era a indicação sua. Mas aí a pode manter no pode manter no seu GitHub Manager, porque como eu não tô olhando para isso no safe settings, um não vai conflitar com outro. Ah, a gente só combina depois quando migrar e aí vai

**Aurelio Saraiva:** tá? Porque é porque eu no meu caso ali eu só crio,

**Rafael Leonardo:** enxugando,

**Aurelio Saraiva:** né?

  
  

### **00:47:53**

  

**Aurelio Saraiva:** Eh, eu só crio e mantenho eles sincronizados. Se existir outros eu não removo, né? Eu acho que eu noô.

**Rafael Leonardo:** não pode? M.

**Aurelio Saraiva:** O, acho que no safe sellar removendo,

**Rafael Leonardo:** Vai seguir.

**Aurelio Saraiva:** ou seja, o se não tiver cadastrado,

**Rafael Leonardo:** Isso aí.

**Aurelio Saraiva:** né?

**Rafael Leonardo:** Isso

**Aurelio Saraiva:** E eu tenho eu tenho receio, tá, de gerar outros impactos aí,

**Rafael Leonardo:** aí.

**Aurelio Saraiva:** tá? Eh, de remover os environment em alguns projetos, tá?

**Rafael Leonardo:** Não.

**Aurelio Saraiva:** Tem nomenclatura diferente,

**Rafael Leonardo:** Perfeito.

**Aurelio Saraiva:** a gente tem gate, tem um monte de coisas aí.

**Rafael Leonardo:** Perfeito.

**Aurelio Saraiva:** Eu acho que a gente tem que um pouco mais de

**Rafael Leonardo:** Acho que por hora é preciosismo.

**Aurelio Saraiva:** cuidado,

**Rafael Leonardo:** Vamos seguir com GitHub Manager mesmo. E vai, filhão, cara.

**Aurelio Saraiva:** tá? Eh, mas talvez um próximo aí, tá? Eu acho que a gente tem que trazer pro para pro essa essa aplicação de parização do GitHub, né? Eu acho que a gente viria começar a fazer mais enforcement aí, né, de configurações na nos repositórios, né, com ela.

  
  

### **00:48:51**

  

**Rafael Leonardo:** É fair. Mas tipo, quais, mano?

**Aurelio Saraiva:** Paronização de qu o o git hubins que tá associado ao repositório com permissão escrita. Quem que tem permissão de admin? eh deletar eh branch automaticamente tem algumas algumas configurações, né? Qual é o tipo de mé padrão aceitável? Dá para fazer várias coisas aí,

**Rafael Leonardo:** Boa. Eu tenho uma perto,

**Aurelio Saraiva:** tá?

**Rafael Leonardo:** eu concordo. Dá para trazer no próximo. Tenho uma DR sobre configurações de GitHub. Eh, aqui tá para review, essencialmente falando sobre,

**Aurelio Saraiva:** Uhum.

**Rafael Leonardo:** p\*\*\*\*, tem que ter code o tem que ter eh catalogue info e etc. O nome não pode terminar com itens, não. Brincadeira. Eh,

**Aurelio Saraiva:** Угу.

**Rafael Leonardo:** dá briga isso aí. Dá briga isso aí. Eh, mas nome de Defanch da agora pra frente é main e master, a gente topa conviver, qualquer outra coisa não. Eh, esse tipo, enfim, esse tipo de coisa. a gente pode estender essa ADR com esses pontos que você tá trazendo e daí depois eu uso o safe para enforçar, porque aí é besteirinha fazer com ele.

  
  

### **00:50:02**

  

**Aurelio Saraiva:** Tá. É porque o que o que que eu acho que a gente deveria estar em algum momento, tá, Rafa? Eh, a gente deveria tirar o acesso admin de todo mundo dos repositórios, tá? Deixar só para para algumas pessoas em caso de emergência, tá? Eh, mas todas as configurações no repositório ser um PR no configurando o repositório, ou seja, eu quero configurar eh um algo novo no repositório, tá? Mesmo que seja específico, cara, abre um PR e fica recentralizado lá,

**Rafael Leonardo:** Так.

**Aurelio Saraiva:** sabe? Eh, a gente consegue ter um pouco mais de visibilidade, né? E eu não preciso liberar o acesso admin para todo mundo hoje, né? Porque o acesso à de mim hoje é eh admin acesso a outra de mim e o negócio perde o controle e todo mundo começa a modificar as regras.

**Renato Zannon:** Agora vai pés de de requisito também.

**Rafael Leonardo:** total. Eh, cara, fechou. Isso vai mexer um pouco naquele fluxo de criação de rappel, porque p\*\*\*\* daí a criação de um rappo talvez tenha que ser a criação, um commit no rapo do safe settings, criando o rap, mas besteira.

  
  

### **00:51:20**

  

**Rafael Leonardo:** Eh, tranquilo de mexer nisso depois.

**Aurelio Saraiva:** Não, mas ele tem até a configuração padrão,

**Rafael Leonardo:** Não,

**Aurelio Saraiva:** né?

**Rafael Leonardo:** ele arda padrão é que aí se eu quiser fazer algo mais específico, por exemplo, tipo putz, sei lá, desses casos que você, enfim, eh, não, a, não acho que seja uma, não é algo que eu consigo ter pronto até quarta-feira, eh,

**Aurelio Saraiva:** Não, não. Acho que é uma próxima conversa,

**Rafael Leonardo:** aquelas expectativas. Exato. Mas pros próximos dá para ir subindo o nível do padrão para todo mundo sem ter que mexer no

**Aurelio Saraiva:** acho.

**Rafael Leonardo:** no scaffolder que a gente acabou de colocar. Eh, e tá tranquilo. Acho que é só paraentar documentar o caminho para que você consiga, sei lá, eh, configurar bypass parada lá no no safe settings. E a gente leva isso pro próximo. Dá para levar sem vincular uma coisa com a outra. Boa. Eh, e aí, putz, a galera de Infosc talvez fique chateada porque a gente passou na frente de um assunto que é super interessante para Infosc, mas é mais interessante pra gente. Eh, e é isso, cara.

  
  

### **00:52:29**

  

**Rafael Leonardo:** Temos um plano. São sete pautas para serem passadas em 40 minutos.

**Aurelio Saraiva:** Tá suave.

**Renato Zannon:** É isso.

**Rafael Leonardo:** Cara,

**Aurelio Saraiva:** Uhum. Por

**Rafael Leonardo:** eu acho que é eh a última seria a polêmica.

**Aurelio Saraiva:** mim,

**Rafael Leonardo:** Eu p\*\*\*\*, vou deixar para uma próxima.

**Aurelio Saraiva:** mas lança aí, lança aí correndo.

**Rafael Leonardo:** A gente tinha uma DR sobre DDL, DML. Ah, e quando a gente executa hoje, a galera pede pra galera rodar DML, pede pro time de DBRE rodar algumas DMs, só que a gente tem time de Tesque, por exemplo, tá ligado? E a DM que fica versionada e tal. Eh, p\*\*\*\*, enfim, parte disso é porque a gente nunca falou para DBRE que existe um caminho, tá? eh, recomendando algo que já é classificado dentro da engenharia. E aí, nessa de time indo sendo renovado e trazendo pessoas com hábitos de casas diferentes, a gente tem as duas coisas acontecendo hoje.

**Aurelio Saraiva:** Mas por que que dá um exemplo, o que que estão pedindo para executar aí?

**Rafael Leonardo:** Cara, ped pediram,

**Aurelio Saraiva:** tão abrindo ticket.

**Rafael Leonardo:** abriram um ticket para Dbre rodar um script de manipulação de dado no banco,

  
  

### **00:53:55**

  

**Aurelio Saraiva:** Eh, por

**Rafael Leonardo:** porque putz, esses contrato foi Yeah.

**Aurelio Saraiva:** Ah,

**Rafael Leonardo:** assinado no dia tal e p\*\*\*\* deveria ir pro dia

**Aurelio Saraiva:** ah,

**Rafael Leonardo:** y

**Aurelio Saraiva:** por que que eles não fazem uma migration e versiona isso no próprio repositório?

**Rafael Leonardo:** cara porque a gente nunca escreveu que a gente não faria isso e Dbree nunca falou que não faria

**Aurelio Saraiva:** Nossa,

**Rafael Leonardo:** isso.

**Aurelio Saraiva:** eu nem sabia que isso caía para

**Rafael Leonardo:** Isso eu eu quando eu vi isso acontecendo,

**Aurelio Saraiva:** perder.

**Rafael Leonardo:** eu falei: "Não, você quer me f\*\*\*\*, cara".

**Aurelio Saraiva:** Não, eu sabia que assim,

**Rafael Leonardo:** Tipo 10 ticket por dia

**Aurelio Saraiva:** em caso disse, é, eu sabia que assim, pô, tem caso de incidente muito crítico,

**Rafael Leonardo:** disou

**Aurelio Saraiva:** aí a gente envolve DBR para executar, né? Ou uma migração de o banco A pro banco B, coisas assim. Mas

**Rafael Leonardo:** o time de DBA cara.

**Aurelio Saraiva:** caramba.

**Renato Zannon:** DDR também aparece assim, Rafa.

**Rafael Leonardo:** Oi,

**Renato Zannon:** DDL também também

**Rafael Leonardo:** cara. DDL não.

**Renato Zannon:** acontece,

  
  

### **00:54:42**

  

**Rafael Leonardo:** DDL pelo menos eu não vi. Mas cara, DML aparece para c\*\*\*\*\*\*.

**Renato Zannon:** tá?

**Rafael Leonardo:** Esse cara

**Renato Zannon:** Pode ser que a galera esteja não não queira deixar versionado no repositório,

**Rafael Leonardo:** vai acho que eu

**Renato Zannon:** dependendo do conteúdo. Eh,

**Rafael Leonardo:** vi não era isso, mas enfim.

**Renato Zannon:** tá.

**Rafael Leonardo:** Mas pode ser, pode ser.

**Aurelio Saraiva:** Mas aí deveria ser as exceções, né? Alguma. Beleza. OK, né? Eu tenho um CSV gigante ali, né? Com dados Pi, né?

**Renato Zannon:** Esatto.

**Rafael Leonardo:** Mas assim, essa era a única que eu incluiria porque já tem as aprovações e tá ali esperando para entrar e tal. p\*\*\*\*, já que a gente tá falando de responsabilidade ali no terceiro ponto, eu já falaria sobre DDL, DML também,

**Aurelio Saraiva:** Ah, eu já envolvi isso aí também.

**Rafael Leonardo:** mas então fechou.

**Aurelio Saraiva:** E por exemp assim, eu eu colocaria, sabe, se a gente tá delegando responsabilidade de disso pro pros times, né? E aí eu acho que deveria ser acionado em caso de exceção.

  
  

### **00:55:38**

  

**Aurelio Saraiva:** Só assim por padrão as aplicações Cotlink, tá?

**Rafael Leonardo:** B

**Aurelio Saraiva:** Todas elas têm migration ali que deveria ser fácil de qualquer um conseguir replicar,

**Renato Zannon:** Sim, cara,

**Aurelio Saraiva:** né?

**Renato Zannon:** eu não lembro de ter visto nenhuma aplicação que tem o banco de dados, não tem o migration.

**Rafael Leonardo:** também. E aí, enfim, eh, essencialmente esse era o Shabu. Eh, o único que eu colocaria, beleza, tá me incluindo. Vai, filhão. Eh, galera de DBRE vai pular de alegria quando isso acontecer. Eh, eu vou pro lado de alegria porque eu vou pedir, vou poder pedir outras coisas paraas meninas e para beleza. Temos temos um plano agora.

**Renato Zannon:** É, risco aí é performance, né? Se tiver algum alguma BM que tenha risco de performance, aí envolve DBRE e tal,

**Aurelio Saraiva:** Mas aí o time avalia,

**Renato Zannon:** mas é avalia por request, né?

**Aurelio Saraiva:** mas

**Renato Zannon:** Você não manda no gira o Slack, o o SK para eles executarem.

**Aurelio Saraiva:** é, mas eu acho que aí também o time tem que fazer o trabalho de casa, né, cara? Eh, eu vou derrubar a aplicação se e assim,

  
  

### **00:56:47**

  

**Renato Zannon:** Eu acho que você tá sendo otimista.

**Aurelio Saraiva:** se se derrubar assim, se derrubar a aplicação é responsabilidade do time também. ele deveria fazer, ele deveria fazer análise de performance daquel, né?

**Renato Zannon:** Ah.

**Aurelio Saraiva:** Eu acho que e e talvez talvez tenha que deixar rolar o incidente nesses casos aqui, tá? Pra gente gerar gerar os aprendizados. A gente pode falar agora sobre isso, né? Mas eu não acho que a gente tem que pegar tanto na mão assim de eh de gerar um problema de performance e derrubar a aplicação, tá?

**Renato Zannon:** Assim,

**Aurelio Saraiva:** Exceto aplicações críticas,

**Renato Zannon:** vamos lá.

**Aurelio Saraiva:** tá? talvez aí algumas aplicações

**Renato Zannon:** Ah, não. Meu ponto é assim, cara. Se é para isso que o time de DBR existe também.

**Aurelio Saraiva:** mais

**Renato Zannon:** Eh, então, cara, se você tá incerto sobre a performance, que é uma ajuda com uma análise, chama o time de DBRA, em vez de executar em produção e chamar quando tiver BOP.

**Aurelio Saraiva:** assim acho que a gente passa o caminho, cara. Se eu ten dúvida é aqui, tá?

  
  

### **00:57:41**

  

**Aurelio Saraiva:** Mas é é resposta do time,

**Renato Zannon:** Sim, isso sim.

**Aurelio Saraiva:** sabe?

**Renato Zannon:** Aí eu concordo. É responsabilidade do time, mas existe o time especializado para isso, para te ajudar na análise, não para assumir

**Rafael Leonardo:** Cara, inclusive, eh, parada interessante,

**Renato Zannon:** responsabilidade.

**Rafael Leonardo:** tá? Eu não sei, se você quiser eu te incluo Aurelões. Eh, eu não lembro daquela galera que eu comentei do último Platform Days da Bashift que não,

**Renato Zannon:** Não lembro.

**Rafael Leonardo:** p\*\*\*\*, é um bagulho muito louco, velho. Maior tesão. É, essencialmente você pode fazer CDC pra do seu banco trans pra plataforma dos caras e daí você é os caras que eu falei que p\*\*\*\* só não tinha PR ainda porque eles estavam forcando Tcate. Eh,

**Renato Zannon:** Ah, acho que eu lembrei que você falou. Acho que

**Rafael Leonardo:** pois é. Pois é. E aí, p\*\*\*\*, essencialmente,

**Renato Zannon:** tem.

**Rafael Leonardo:** cara, dataing, eh, a p\*\*\*\* toda eles fazem para que você consiga usar sample de banco produtivo, eh, com capacidades de etc, em ciclo de desenvolvimento ou como ambiente ele stagem.

  
  

### **00:58:47**

  

**Rafael Leonardo:** Eh, é bom. E aí, p\*\*\*\*, para esse tipo de caso, que é uma da reclamação das uma das reclamações da galera de tipo, ah, mas p\*\*\*\*, dá um alter table no tabela, enfim. Aí a gente já tá falando de denemes. Eh, rodar, eu tipo, eu eu não eu tenho 20.000 linhas para alterar. Essas linhas não existem em staging e eu não vou conseguir testar performance. Eh, p\*\*\*\*, agora você vai com com uma alternativa como essa,

**Renato Zannon:** É, seria seria interessante, cara, porque assim, sendo, talvez eu esteja pegando um caso que é muito excepcional, tá? Eh, de memória aqui, mas eh communication sofre para c\*\*\*\*\*\* com isso, tá? Do nível, cara, coloquei mais uma coluna, no me deu select e a aplicação tancou a performance absurdamente, porque os bancos são inensos. Eh, então eu acho que tem times que sofrem com isso por falta de expertise mesmo e por falta de poder experimentar, né? Porque você fazer a mesma coisa em stage ou no load test local não é a mesma coisa.

**Rafael Leonardo:** Total.

**Renato Zannon:** Mas posso estar pegando um caso muito excepcional também, né? Não, não são muitos casos que a gente tem banco de dados com dezenas de milhões

**Rafael Leonardo:** Acho que o grande ponto é o fato da gente ter normalizado isso, cara, de p\*\*\*\* precisa rodar uma uma DML e você pede para aí é

**Renato Zannon:** Sim, sim, sim. Ah, isso a gente pode entrar na discussão.

**Rafael Leonardo:** f\*\*\*.

**Renato Zannon:** Você sa tinha que ser um painel de admin, né? Eh, às vezes o tempo você tá esperando o ticket, você já tinha feito um painel de admin com o Claudinho,

**Rafael Leonardo:** Exatamente.

**Renato Zannon:** mas enfim.

**Rafael Leonardo:** Exatamente. Mas boa. Então temos temos temos um plano e aí agora é eu mandar um draft da apresentação para vocês. E aí o que eu ia comentar é quinta-feira a gente, p\*\*\*\*, não tá pensando em contratar nem nada do gênero, mas quinta tem uma demo sobre como é que funciona o produto dos caras e como é que a gente poderia usar e case, esse tipo de coisa. Vai ser mais um doutivo.

**Renato Zannon:** А Vou ver se consigo colar. Eu vejo a gravação depois.

**Rafael Leonardo:** Boa.

**Renato Zannon:** Valeu.

**Rafael Leonardo:** Olha,

**Aurelio Saraiva:** Fechou.

**Rafael Leonardo:** gente.

  
  

### **A transcrição foi encerrada após 01:01:15**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr