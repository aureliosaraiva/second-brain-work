# **ð Observações**  

 set. 14, 2026

## **\<AF-SD\> Planning**

convidado [Evandro Chimatti de Camargo](mailto:evandro.camargo@creditas.com) [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Aleff Alves Porto](mailto:aleff.porto@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Karoline Benatti](mailto:karoline.benatti@creditas.com) [Willian Dos Reis](mailto:willian.reis@creditas.com)

Anexos [\<AF-SD\> Planning](https://calendar.google.com/calendar/event?eid=dGhjc3JyY3JwcjduZ3M1MDhrcHFibTk5Z25fMjAyNjA5MTRUMTMwMDAwWiBkYW5pZWwuZ29uY2FsdmVzQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1N9BRUhlObJ_9mnz4pszpXdN6Ceo8-HC7oDO7HebJH0c/edit?usp=drive_web&tab=t.r8todqwe5wzy) 

  
  

### **Resumo**

Adoção do Harness discutida via roadmap e governança de plugins.  
  
**Adoção do Harness**  
Desafios de adoção debatidos com testes restritos aprovados para repositórios.  
  
**Evolução do Harness**  
Versão 1 fechada e versão 2 planejada para upstream.  
  
**Governança e Plugins**  
Centralização de plugins proposta em monorrepositório único.

  
  

### **Decisões**

## **Alinhada**

  - **Documentação no repositório publicada via Developer Hub** A equipe alinhou que a documentação deve residir diretamente no repositório do Harness e ser publicada automaticamente no Developer Hub utilizando configurações do MK Docs e Backstage.
  - **Teste incremental de indicadores de uso do Harness** Ficou acordado testar a inserção de indicadores de uso do Harness em um grupo restrito de repositórios antes de aplicá-la em massa em todos os projetos.
  - **Conclusão da versão 1 e evolução do Harness** A equipe decidiu fechar a versão 1 do Harness com os resultados atuais e avançar para o escopo da versão 2.
  - **Centralização da governança e plugins em monorepo** A equipe alinhou criar um monorepo para centralizar a governança e o desenvolvimento de todos os plugins e integrações da nuvem sob um único projeto oficial.

  
  

### **Próximas etapas**

  - \[Aleff Alves Porto\] Publicar relatório: Publicar o relatório e os artefatos da apresentação realizada na quarta-feira passada. Disponibilizar o material para consulta da equipe.
  - \[Aleff Alves Porto\] Adaptar playbook: Adaptar o playbook de melhores práticas do Harness para um formato generalista. Viabilizar a utilização da documentação por outras tribos além de LS.
  - \[Aurelio Saraiva\] Enviar exemplo: Enviar um exemplo de repositório com as configurações de MKDocs e Backstage. Utilizar o guia para alinhar a documentação técnica.
  - \[Aleff Alves Porto\] Implementar documentação: Implementar as configurações de documentação conforme o exemplo recebido. Garantir a publicação automática no Developer Hub.
  - \[Aurelio Saraiva\] Testar sinalização: Experimentar o arquivo de marcação de uso do Harness em repositórios selecionados. Validar o funcionamento antes da expansão para todos os projetos.
  - \[Daniel Gonçalves\] Mapear Plugins: Mapear todos os plugins existentes nos repositórios do GitHub e da CD para identificar o cenário atual.
  - \[Daniel Gonçalves\] Implementar Monorepo: Implementar um monorepo para centralizar a governança e a gestão dos plugins da Cloud.
  - \[Daniel Gonçalves\] Migrar Plugins: Migrar os plugins existentes, como Harness e Srap, para dentro do novo monorepo estruturado.
  - \[Daniel Gonçalves\] Criar ADR: Criar uma ADR para formalizar a nova diretriz de que todos os novos plugins devem ser criados dentro do monorepo.
  - \[Daniel Gonçalves\] Comunicar Organização: Enviar um comunicado oficial para a organização informando sobre a centralização dos plugins e a nova regra de desenvolvimento.

  
  

### **Detalhes**

  - **Desafio de Adoção do Harness em Setembro**: Daniel Gonçalves apontou o desafio de aumentar a adoção do uso do Harness em setembro, registrando que o uso atual varia entre 23% e 30% em comparação ao uso de inteligência artificial. Daniel Gonçalves destacou que a factory tem o papel de fomentar essa adoção disponibilizando artefatos e materiais consultivos para quem ainda não conhece a ferramenta. Aleff Alves Porto foi encarregado por Daniel Gonçalves de publicar o relatório e os artefatos da apresentação realizada na quarta-feira anterior, além de adaptar um playbook de boas práticas criado por Manoel Jose De Freitas Neto para torná-lo generalista para outras tribes ([00:07:47](https://docs.google.com/document/d/1N9BRUhlObJ_9mnz4pszpXdN6Ceo8-HC7oDO7HebJH0c/edit?ouid=108913238464406425154#heading=h.ob6a0y6qbir8)).
  - **Documentação e Integração com o Developer Hub**: Aurelio Saraiva e Aleff Alves Porto debateram o uso de documentação diretamente no repositório do Harness ([00:11:28](https://docs.google.com/document/d/1N9BRUhlObJ_9mnz4pszpXdN6Ceo8-HC7oDO7HebJH0c/edit?ouid=108913238464406425154#heading=h.aa3hyp7eyo5i)). Aurelio Saraiva explicou que, ao configurar o MK Docs e o backstage, a documentação escrita em Markdown nos repositórios é publicada automaticamente no Developer Hub, servindo como fonte única de referência e sendo atualizada a cada pull request. Aleff Alves Porto comprometeu-se a utilizar o repositório de exemplo enviado por Aurelio Saraiva para implementar esse padrão ([00:12:49](https://docs.google.com/document/d/1N9BRUhlObJ_9mnz4pszpXdN6Ceo8-HC7oDO7HebJH0c/edit?ouid=108913238464406425154#heading=h.vqu2x3vytbhk)).
  - **Padronização e Testes de Indicação de Uso nos Repositórios**: Daniel Gonçalves mencionou que Manoel Jose De Freitas Neto trabalhou na inclusão de arquivos de indicação de uso do Harness nos repositórios para guiar a implementação de código ([00:13:58](https://docs.google.com/document/d/1N9BRUhlObJ_9mnz4pszpXdN6Ceo8-HC7oDO7HebJH0c/edit?ouid=108913238464406425154#heading=h.p38q5eu21tec)). Aurelio Saraiva argumentou contra realizar um commit direto na master de centenas de repositórios sem validação prévia, pois isso poderia gerar registros desnecessários caso ocorressem falhas. Como decisão, Aurelio Saraiva e Daniel Gonçalves alinharam que a abordagem correta é testar a alteração inicialmente em um grupo restrito de repositórios próprios ou de times próximos antes de aplicá-la em escala ([00:15:15](https://docs.google.com/document/d/1N9BRUhlObJ_9mnz4pszpXdN6Ceo8-HC7oDO7HebJH0c/edit?ouid=108913238464406425154#heading=h.zf5z5iw03cew)).
  - **Roadmap do Ciclo de Desenvolvimento de Produtos**: Daniel Gonçalves apresentou uma visão de alto nível do ciclo de desenvolvimento de produtos na Acreditas, abrangendo desde o fluxo upstream (discovery, definição de KPIs, prototipação) até o downstream (preview, hyper care, delivery e validação de resultados) ([00:16:23](https://docs.google.com/document/d/1N9BRUhlObJ_9mnz4pszpXdN6Ceo8-HC7oDO7HebJH0c/edit?ouid=108913238464406425154#heading=h.flacqjawvwc2)). Daniel Gonçalves explicou que, para o terceiro trimestre e setembro, o foco da factory permanece concentrado no loop de implementação, onde o Harness atua recebendo um card do Jira e entregando um pull request validado ([00:19:43](https://docs.google.com/document/d/1N9BRUhlObJ_9mnz4pszpXdN6Ceo8-HC7oDO7HebJH0c/edit?ouid=108913238464406425154#heading=h.2m5v3370mevh)) ([00:25:23](https://docs.google.com/document/d/1N9BRUhlObJ_9mnz4pszpXdN6Ceo8-HC7oDO7HebJH0c/edit?ouid=108913238464406425154#heading=h.h4q25mdk8bbh)).
  - **Definição de Escopo para a Versão 2 do Harness**: Daniel Gonçalves detalhou que a versão 1 do Harness transforma um card do Jira em um pull request, enquanto a versão 2 proposta visa expandir o Harness para o upstream, auxiliando no discovery e refinamento para estruturar melhor os cards, especialmente em times de plataforma ([00:25:23](https://docs.google.com/document/d/1N9BRUhlObJ_9mnz4pszpXdN6Ceo8-HC7oDO7HebJH0c/edit?ouid=108913238464406425154#heading=h.h4q25mdk8bbh)). Daniel Gonçalves também mencionou a possibilidade de uma versão 3 focada em esteiras mais curtas para implementações pequenas (tamanhos XS ou S), otimizando o consumo de tokens ([00:26:55](https://docs.google.com/document/d/1N9BRUhlObJ_9mnz4pszpXdN6Ceo8-HC7oDO7HebJH0c/edit?ouid=108913238464406425154#heading=h.nlf1d2142u6k)). Aleff Alves Porto sugeriu tratar a otimização de tokens como melhoria contínua em vez de uma versão 3 separada ([00:40:52](https://docs.google.com/document/d/1N9BRUhlObJ_9mnz4pszpXdN6Ceo8-HC7oDO7HebJH0c/edit?ouid=108913238464406425154#heading=h.hf2gzqh29tj2)).
  - **Alocação de Capacidade e Automação de Ponta a Ponta**: Aurelio Saraiva defendeu que o time não deve gastar a maior parte da capacidade fazendo melhorias contínuas incrementais no Harness, mas sim avançar para automações mais complexas e de alto nível, como rollbacks automáticos e agentes de IA que operam 100% de ponta a ponta sem intervenção humana ou comandos manuais ([00:29:44](https://docs.google.com/document/d/1N9BRUhlObJ_9mnz4pszpXdN6Ceo8-HC7oDO7HebJH0c/edit?ouid=108913238464406425154#heading=h.otpkept7lxc)) ([00:34:34](https://docs.google.com/document/d/1N9BRUhlObJ_9mnz4pszpXdN6Ceo8-HC7oDO7HebJH0c/edit?ouid=108913238464406425154#heading=h.fyeaapj55bjt)). Aurelio Saraiva pontuou que é necessário alinhar ações com outras frentes da empresa, como o trabalho de infraestrutura conduzido por Rafael e os plugins de Semgrep desenvolvidos por William ([00:32:23](https://docs.google.com/document/d/1N9BRUhlObJ_9mnz4pszpXdN6Ceo8-HC7oDO7HebJH0c/edit?ouid=108913238464406425154#heading=h.8gxa8lkem1uk)). Daniel Gonçalves ponderou sobre o público-alvo do Harness e os bloqueios de permissão e monitoramento que ainda exigem a atuação de engenheiros nas etapas finais ([00:36:42](https://docs.google.com/document/d/1N9BRUhlObJ_9mnz4pszpXdN6Ceo8-HC7oDO7HebJH0c/edit?ouid=108913238464406425154#heading=h.g1fyc8cy0sgl)).
  - **Fechamento da Versão 1 e Gerenciamento de Branching da Versão 2**: Aurelio Saraiva argumentou que a versão 1 do Harness deve ser considerada fechada e estável, comparando o processo ao Citas que levou cinco anos para maturar, evitando a criação infinita de versões para cada melhoria pontual ([00:39:16](https://docs.google.com/document/d/1N9BRUhlObJ_9mnz4pszpXdN6Ceo8-HC7oDO7HebJH0c/edit?ouid=108913238464406425154#heading=h.jh7cazkwdyhp)) ([00:51:18](https://docs.google.com/document/d/1N9BRUhlObJ_9mnz4pszpXdN6Ceo8-HC7oDO7HebJH0c/edit?ouid=108913238464406425154#heading=h.kxuzfbifbewl)). Aleff Alves Porto explicou que a branch criada para a versão 2 serve como uma pré-release para testes controlados com um grupo reduzido de pessoas durante uma semana antes do merge na master ([00:48:46](https://docs.google.com/document/d/1N9BRUhlObJ_9mnz4pszpXdN6Ceo8-HC7oDO7HebJH0c/edit?ouid=108913238464406425154#heading=h.6xwbvp80t4mk)). Aurelio Saraiva reforçou que mudanças de versão devem refletir quebras de contrato de funcionamento e não apenas novas funcionalidades ([00:51:18](https://docs.google.com/document/d/1N9BRUhlObJ_9mnz4pszpXdN6Ceo8-HC7oDO7HebJH0c/edit?ouid=108913238464406425154#heading=h.kxuzfbifbewl)).
  - **Governança de Contribuições e Inner-Sourcing**: Daniel Gonçalves levantou a possibilidade de adotar um modelo de inner-sourcing onde o Harness receba contribuições externas da comunidade da empresa por meio de pull requests ([00:52:18](https://docs.google.com/document/d/1N9BRUhlObJ_9mnz4pszpXdN6Ceo8-HC7oDO7HebJH0c/edit?ouid=108913238464406425154#heading=h.a7nceztycko0)). Aurelio Saraiva expressou forte preocupação com essa abertura irrestrita, argumentando que a governança atual baseada em ADRs e revisão rigorosa evita a inserção de código incorreto por pessoas recém-chegadas ([00:53:40](https://docs.google.com/document/d/1N9BRUhlObJ_9mnz4pszpXdN6Ceo8-HC7oDO7HebJH0c/edit?ouid=108913238464406425154#heading=h.1e3a7d9lc3rf)). Aurelio Saraiva exemplificou com o caso do Backstage e do Tokit, apontando que a adesão da comunidade só ocorre quando há obrigatoriedade de uso por padronização ([00:55:05](https://docs.google.com/document/d/1N9BRUhlObJ_9mnz4pszpXdN6Ceo8-HC7oDO7HebJH0c/edit?ouid=108913238464406425154#heading=h.e7l2q73gpqtt)).
  - **Criação de Monorepo e Governança de Plugins da Factory**: Daniel Gonçalves apontou a dispersão na criação de diversos plugins sem um padrão unificado na Acreditas. Aurelio Saraiva propôs mapear os plugins existentes no GitHub e centralizar a governança de todos eles em um único monorrepositório gerido pela factory ([00:56:15](https://docs.google.com/document/d/1N9BRUhlObJ_9mnz4pszpXdN6Ceo8-HC7oDO7HebJH0c/edit?ouid=108913238464406425154#heading=h.2crvgkl6xbhd)). Aurelio Saraiva detalhou que essa iniciativa paralela (side quest) incluirá ferramentas como o plugin de Design System, Semgrep e o agente de arquitetura, estabelecendo que qualquer novo plugin corporativo deverá obrigatoriamente residir nesse projeto unificado ([00:57:38](https://docs.google.com/document/d/1N9BRUhlObJ_9mnz4pszpXdN6Ceo8-HC7oDO7HebJH0c/edit?ouid=108913238464406425154#heading=h.5mvou8m172it)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=AeFGPdFCC17EgsEdJNotDxIPOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 14, 2026

## **\<AF-SD\> Planning - Transcrição**

### **00:04:18**

  

**Daniel Gonçalves:** Ale

**Aleff Alves Porto:** Opa, fala Dani, conseguindo me escutar aí?

**Daniel Gonçalves:** sim, eu acho que eu acho que ele tá chegando em São

**Aleff Alves Porto:** Так.

**Daniel Gonçalves:** Paulo, talvez. Tá bom. Dá uma olhada se você tá na service ou na corporativa. Acredita Scorp. Bom, pessoal, o o Evandro parece que ele tá na em trânsito. O Manu, ele tá terminando um uma um exame periódico que eu acho que é lá no 10º e deve tá subindo. Aí a gente pode começar. Eh, acaba que você tá vendo só eu aqui porque eu não tô com adaptador ali pro USB, mas tem as pessoas aqui. O o Aurélio, Mateus, você Mateus Willian,

**Aleff Alves Porto:** Opa\!

**Daniel Gonçalves:** tudo bem? Beleza.

**Aleff Alves Porto:** E aí?

**Daniel Gonçalves:** A gente tem companhias de Infosc e e AM hoje

**Aleff Alves Porto:** Show, show de bola.

**Daniel Gonçalves:** aqui para de acesso aí já resolve. É, já cheguei falando que não queria bloquear ninguém já para quebrar o jogo. Boa. Eu quero. Hã, eu quero bloquear. Ah, bom. Aí falando da, eu queria estruturar hoje a planning, na verdade, em dois momentos.

  
  

### **00:07:47**

  

**Daniel Gonçalves:** Um é para falar da Calma que quem tá aqui não tá vendo essa apresentação, né? Eh, então vai lá. A gente tem um desafio em setembro que é de aumentar o a do adoção do uso do Rannes ali, tipo, e tem algumas agendas essa semana de com os embaixadores, que é os especialistas e principals ali, eles também engineer managers para entender o que que os times estão fazendo ou deixando de usar ali. Só que aí tem um ponto, eu queria ver mais contigo, Alef, que eh talvez você consegue se dedicar mais, né, porque a gente tá em pur aqui, acaba que tem um monte de agenda. Eh, a gente tá em média o uso do Harness versus o uso de A em 23, às vezes 30% no uso ali. E eu acho que tem um papel nosso como factory, que é de para fomentar o uso, a gente disponibilizar artefatos ali para pra galera que não conhece ou não sabe usar ainda, eh, para ter um material consultivo mesmo, né? Tipo, igual a gente fez aquela apresentação quarta-feira passada, eh, e acho que a gente prometeu também sobre liberar os artefatos ali daqueles estudos e tal. E é um ponto que a gente ainda não fez assim. Eh, mas como acho que é um tema que ainda tá quente, vale a gente sempre fomentar ali no tei quando assiste para para boas práticas, questões de uso ali.

  
  

### **00:09:36**

  

**Daniel Gonçalves:** Aí nisso eu criei eh umas atividades, ainda pensando ali na nesses pontos que eu comentei, eu até atribuí alguns a você, Alef, que é eh o de quarta-feira passada, né, que foi a apresentação que a gente fez. a gente publicar o relatório daquela sessão, o o DEC e afins, eh os artefatos mesmo daquela apresentação ali pra galera poder consultar. E um outro que aí depende um pouco do Manu te passar, que ele tá fazendo um playbook para las, né, sobre boas práticas de a uso de do Harnes e afim, só que eu acho que tá bem no contexto de las ali. Eu acho que também é ponto pra gente adaptar para tornar isso generalista o suficiente para não só pessoas de LS, mas também de outras tribes ali poderem usar esse playbook e tal para pensando em melhoria, sabe? Então acho que o foco dessa semana é a gente melhorar o a documentação nossa do Harnes ali para facilitar o uso.

**Aleff Alves Porto:** Beleza.

**Daniel Gonçalves:** Mas o o eu acho que aação é OK, que a gente trabalha nela ali, né, básica, né, mas isso não deveria ser peritivos da pessoa tá utilizando de comando seja saado. Eh, se não deveria depender da documentação pra gente começar a questionar porque que as pessoas não estão rápido. Sim. É, é mais para evitar coisas tipo, ah, eu não, ainda tá errado, eu concordo, tipo, ah, não usei porque eu não sei usar.

  
  

### **00:11:28**

  

**Daniel Gonçalves:** É errado também porque a pessoa tem que experimentar para ver se ela usar, né? Mas em defesa, quando esse tipo de argumento chegar, né, a gente tem o material, tem a documentação aqui de leitura assíncrona para ajudar nesses pontos. Não, tranquilo. Então, é, é muito fácil. Ô, ó, Alê, eh,

**Aleff Alves Porto:** Eu

**Daniel Gonçalves:** você, a gente já tá usando documentação no próprio repositório?

**Aleff Alves Porto:** tô tô ouvindo o Auré tá falando comigo. Não. Acho que tá bem baixo. Boa.

**Aurelio Saraiva:** tá me escutando agora?

**Aleff Alves Porto:** Agora sim.

**Aurelio Saraiva:** Ah, deixa eu só desligar o meu áudio aqui, ficar só com o áudio. Eh, a gente já tá usando documentação no próprio repositório do Harn já.

**Aleff Alves Porto:** A gente tem uma doc bem bem boa ali, sabe? no repositório até mais visual e também o que cada command.

**Aurelio Saraiva:** Ah, tá. É porque para mim é o suficiente a documentação que tá ali dentro e divulgar divulgar o link do Develop Hub, né? Eh, com a documentação, tá? Não faria mais do que isso também

  
  

### **00:12:49**

  

**Aleff Alves Porto:** Bom, acho que a gente pode posso puxar essa questão do developer

**Daniel Gonçalves:** Porque as

**Aurelio Saraiva:** do próprio do próprio projeto ali, tá? elas vão automaticamente pro developer web se que configurado já mdooc.

**Aleff Alves Porto:** parte do develop.

**Aurelio Saraiva:** Isso, isso. Eu vou, eu vou te mandar um rep de exemplo e você segue de exemplo. Tem só umas configurações do do back, eu tô olhando para lá, mas tem umas configurações do do MK Docs ali, né, e do backstage para fazer a marcação. E aí você configura e ele ele pega a documentação que tá no próprio repositório, tá? E ela automaticamente já vai ser publicada no Developer Hub, já em Mark construtora, tem até elementos para você simplificar lá, tá?

**Aleff Alves Porto:** Ah, show de bola.

**Aurelio Saraiva:** E aí ali dá para ter um guia, tipo, por onde começar, passo a passo, coisas assim, sabe? Eh, até para ser como fonte única de de referência, porque aí toda vez que vocês atualizarem comando no no harness e tudo mais, cara, faz parte do processo para atualizar a documentação. E aí quando o per já sobe,

**Aleff Alves Porto:** Show.

**Aurelio Saraiva:** já atualiza a documentação sempre, né?

  
  

### **00:13:58**

  

**Aleff Alves Porto:** Uhum. Não, bacana. Pode me mandar aí que eu vou.

**Aurelio Saraiva:** Tá?

**Daniel Gonçalves:** Да,

**Aurelio Saraiva:** Exemplo de funcionamento. Aí você olha, tá?

**Aleff Alves Porto:** Beleza, fechou.

**Aurelio Saraiva:** E além disso,

**Aleff Alves Porto:** Ne.

**Aurelio Saraiva:** Tá.

**Daniel Gonçalves:** também eh, eu acho que essas documentações talvez vai ser acho que vai prender tanto tempo assim. Eh, tem aquele bug que a gente viu semana passada, né, que o o Harness ele tá adicionando algumas labels e a responsa disso é mais do question analyzer, né? Aí é mais a gente ajustar.

**Aurelio Saraiva:** Ja.

**Daniel Gonçalves:** Eh, tem uns que tão como responsabilidade do Manu, que é aquele da gente colocar no repositório, nos repositórios, né, tipo a a indicação de uso do harness para codar, né? tipo de quando for invocar algum comando ali de implementação, eh, priorizar o os comandos Mas tem uma trad disso lá no no nosso Slec para sobre isso. Eh, aí eu acho que é mais a gente decidir definir esse padrão. Acho que o Manu tinha trabalhado em cima disso. Acho que nem fui eu que criei essas tesques, na real, foi ele que criou.

  
  

### **00:15:15**

  

**Daniel Gonçalves:** Eh, que eu acho que a gente pode pegar um apoio quando estiver pronto, talvez do Aurélio que tenha esse poder ali de colocar esse arquivo de marcação ali em todos os repos para indicar o uso do Har. É isso. Isso aí a gente até Oh.

**Aurelio Saraiva:** Beleza. Eu vi lá pensar queria deixar isso aí, tá? Mas eu gostaria de gente discutir um pouquinho mais a questão do padrão aí, sabe? Eh, porque assim, a gente tem que dar um dar um passo atrás para ver se não existe uma maneira melhor assim do do ter que fazer um comit na master de todos os projetos abertos dando byp todos, sabe? Para colocar uma informação que é um teste e a gente não sabe se vai funcionar, você vai resolver, sabe? E aí depois eu tenho um monte de lixo no nos repositórios, né, que não tá se para nada. pode experimentar em um com alguns repositórios,

**Daniel Gonçalves:** pequeno. Isso. Acho que a gente tem que pegar um

**Aurelio Saraiva:** testar, ver se é isso mesmo que a gente quer, se realmente vai ter um efeito do que eu fazer um commit em 500 repositórios. Sentido, mas a gente pode

  
  

### **00:16:23**

  

**Daniel Gonçalves:** pode fazer os nossos repositórios e e algum outro time mais próximo.

**Aurelio Saraiva:** talvez que o pessoal não tá usando às vezes os harness, né?

**Daniel Gonçalves:** Isso aqui seria legal ter ele.

**Aurelio Saraiva:** eh

**Daniel Gonçalves:** Aí falando sobre o roadmap do Harness, né? Aí acho que aqui de você de am, acho que é legal vocês ter um panorama. Eh, isso aqui tá numa visão bem alto nível do que que a gente entende. Eh, isso aqui eu acho na agenda lá de leadership do touch point, eu já mostrei isso, acho que não sei se hora lembra dessa visão aí, mas como que a gente enxerga uma visão de praia, uso de para desenvolvimento de produtos na Credit, eh, é um ciclo de desenvolvimento de software, considerando o upstream, downstream, né? Upstream seria o fluxo ali de discovery, definição do KPI, prototipação, criação da interface. Eh, cada uma dessas caixinhas tem seu microuniverso ali. de de coisas que podem ser feitas, né? Eh, o que conecta é o upstream e downstream, é o definition ofy, que é o card do gira ali com os requisitos. O que que precisa hoje é o card do giro, né? Em algum momento pode ser um outro artefato, mas é a definição eh do que que a gente entende como pronto para ser implementado.

  
  

### **00:18:20**

  

**Daniel Gonçalves:** Depois disso, tem aí, sim, tem os loops de desenvolvimento com implementação, code review, autofix. e tudo mais. Lá na frente tem um estruturo de preview, que é, beleza, esse código foi implementado, passou pelo critério de aceite técnico ali com os reviews e tal. Eh, a gente joga isso no ambiente preview para ver se a implementação tá coerente, né? se a API tá respondendo certo, se não quebrou nada no ambiente, se o botão tá funcionando, sei lá, depende do que que for implementação. Eh, aí seguindo isso, tem um período de hyper care de implementação para entender se a colocamos aquele código novo em produção, né? Vamos ver se não quebrou nada, se tá gerando algum incidente, coisa do tipo. E aí sim tem um delivery, o último step, penúltimo step, na verdade, o último step de downstream, que é de fato quando a entrega ela passou do período de hyper care, é porque ela eh entrega com sucesso, digamos assim, né? E após o delivery, né, tem um uma bifurcação aqui que é validar o outcomez sentido com a definição do KPI que foi proposto inicialmente ali. Eh, e um fluxo que a gente ainda não tem na Acreditas, que é um fluxo de experimentação AB com agêntico, né?

  
  

### **00:19:43**

  

**Daniel Gonçalves:** tipo, de uma forma querendo validar um produto novo ou um fluxo novo dentro daquele produto e ter testes AB eh daquela implementação e isso tudo sendo retroalimentado, né? Tipo, seja o Autom Review, a gente validando se o KPI foi movimentado ou não, aí volta lá, né? Tipo, vai entender se vai ter mais interações. E quando é teste AB, né, tipo, normalmente ele sai de um discovery, é um uma experimentação mesmo, validou o teste AB, ah, aprendemos com ele, mas não queremos isso. Aí volta pro Discovery, prototipação, interface. Então esse é um fluxo que enquanto o produto existir, né, né, da unidade de negócio, enfim, esse negócio vai rodar continuamente. E se a gente olha paraa factory como um todo, eh, a factory de software, hoje a gente tá bem focado aqui nesse development loop. Eh, o Upstream eu não desenhei ele todo ainda, na verdade não desenhei nada dele. O downstream eu fiz um detalhamento, se a gente fosse pegar uma lupa, né, doel ali, aí a gente sai da definição of definition of, o cardinition of. Yeah. E aí a gente entra nesse nessa lupa do development loop. Eh, aí tem o loop de implementação, que é onde o Harness está atuando.

  
  

### **00:21:10**

  

**Daniel Gonçalves:** Beleza? Codô. A gente entrega um PR pronto para uma ferramenta de revisão, um code rabbit, um chi, um humano revisando ali. Fluxos de autofix. A tem o zelador ali, né? acreditas aí a agent que a gente tá colocando no como oficial ali pro Autofix e faço toda essa esse loop aqui, né? Pá, revisei, corrigi, revisou, revigi até chegar num ponto que a PR foi aprovada e aí ela vai para validação funcional impil ali. Só que esse cara aqui, eh, na verdade, esses três trechos aqui no momento, né, se a gente olha Q3, eh, eu sugiro da gente ficar um pouco on hold sobre isso, eh, pensando a nível de factor, que a gente precisa fomentar o uso do Harness, né, que é esse cara aqui. Se esse cara que não tá adequado, né, se ele não tá em uso ali severo por todos os times, isso aqui também não fica não tem tanta geração de valor, porque a gente precisa primeiro colocar a galera para usar esse cara de cá. Eh, se a gente vai detalhar o harness hoje, né? Aí colocando aqui, eu fiz um exercício aqui para entender o que que é o V1 que a gente tava tratando como do Harness, a gente tá falando de V2 agora, mas aí tipo se a gente pega o input do harness versus o output dele, né?

  
  

### **00:22:40**

  

**Daniel Gonçalves:** O que que é o input do harness hoje pra gente? dado um card do gira eh, pronto, né, tipo com critérios de aceite, cenários ali, a gente vai entregar um PR eh lá no GitHub, né, dado todo esse esteiro aqui que a gente tem hoje de comandos aí. é que a gente não precisa se ater tanto aos comandos, porque eu acho que beleza, aos comandos que a gente tem, mas não necessariamente é a gente se ater somente a esses comandos, né? Tipo, mas o V1 hoje entrega isso, né? Tipo, a gente tem um CAD do gira, a gente possibilita uma implementação pela esteira, tem n coisas ali, né? tipo implementação de teste unard, eh, guard rails e tal, que cada um desses comandos aí eles vão um pouco mais paraa frente, um pouco mais para trás, mas o cardio do gira hoje, eh, se a gente coloca o comando do Harness para rodar, ele vai entregar um PR ali. Tem cenários ali que eu acho que a gente pode falar, tem que melhorar isso, melhorar aquilo, mas em essência, eh, mano, tá chegando aí, chegou na hora boa, que é a hora que eu tava Ja.

**Aurelio Saraiva:** Yeah.

**Daniel Gonçalves:** explicando aqui. Eh, só retomando um pouquinho pro Manu pegar aí, Manu.

  
  

### **00:24:04**

  

**Daniel Gonçalves:** Eu já passei a planning, eh, falei pro umas coisas pro Ale pra gente priorizar de atividades lá que era mais de documentação, tem outros pontos ali. Aí, agora eu tô falando um pouco no ponto que eu tinha comentado contigo hoje cedo, eh, sobre a AV1 do Harnes, o Scopo, a V2.

**Manoel Jose De Freitas Neto:** Eh,

**Daniel Gonçalves:** Eh,

**Manoel Jose De Freitas Neto:** aí não sei se eu tá

**Daniel Gonçalves:** aí não sei se você tá vendo, vocês estão vendo pela tela ou por aqui? Eu tô vendo por aqui que eu não enxergo não. Ah, boa. Eh, aí eu passei aqui pros meninos uma visão de praia do ciclo de desenvolvimento de produtos, né, olhando upstream, downstream, passei por toda essa visão aqui. Aí falei que aqui na factory a gente tá muito focado atualmente eh no development loop aqui, né? Aí se a gente olha para, se a gente dá uma lupa, um zoom no development loop, a gente chega em três trechos ali principais, né, que é o implementation loop, que é onde de fato que a gente tá chamando de harness hoje, os comandos, o plugin ali do harness implementa, né, com critérios de aceite, eh, implementação de testes unitários, entre outras coisas ali para entregar um PR pro para ser revisado.

  
  

### **00:25:23**

  

**Daniel Gonçalves:** seja para um agente ou para um humano, né? Eh, a gente tava avançando aqui com AI Loops, com Code Rap, SH, Afs. Acho que também a gente pode paralelizar isso em algum momento, mas o foco nosso para setembro, início de K 4 ali, eu entendo que ele permanece nesse implementation loop aqui. E se a gente for dar um zoom maior ainda no implementation loop, a gente chega no que a gente tem de V1 do Harnes hoje, que é dado um um card do Gira e especificado. Quando a gente roda um comando do Harnis hoje, ele entrega um PR. Tipo, tem n coisas aqui que acontece na esteira. Eh, dá pra gente discutir, ah, ele entrega um PR bom, PR ruim, dependendo do cenário, mas o fato é que isso acontece, né? Tipo, o input é um card do giro, o output é um PR aberto ali para revisar por humano ou por um bote. Eh, e a gente tem discutido sobre uma V2, que é expandir o uso do harness para além do card do Gira, né? A gente ter momentos ali, né? tipo expandir eh o o harness para um momento de discovery do upstream, né? tipo, ah, principalmente por cenários que ou o card não tá bem especificado ou tem produtos de plataforma que às vezes não tem uma pessoa de produto ali para refinar e afins.

  
  

### **00:26:55**

  

**Daniel Gonçalves:** ou mesmo que tenha, a gente tem discutido sobre eh instrumental runes para melhorar esse ponto ali, né? Tipo, aí foi até um algo proposto pelo Manu, a gente ter esses comandos, discover, refinement, para preparar o card do Gira de uma melhor forma pra gente aí sim rodar essa esteira completa até chegar no momento de abrir o PR. Então assim, o que que eu entendo que a gente poderia focar de escopo pro V2, né? eh expandir o Harnes para esse cenário, que é o caminho que eu tô vendo para tanto aumentar a adoção. Eh, tem cenários ali que, principalmente times de plataforma que tem dificuldade de ter um card pronto, tudo gira apenas um fluxo upstream. Eu acho que o Harnes ele pode ser um uma ferramenta para instrumentar isso. Eh, e se a gente fosse olhar para uma V3, por exemplo, que é até um ponto que a alguns times aqui já trouxeram de feedback, né? Eh, talvez nem tudo que a gente coloca para se implementar deveria ser rodado a esteira completa ali, né? des especificação, tesque afins. Eh, um card pequeno, né, que seria uma implementação XS ou S do tamanho do PRL, dependendo do cenário, eh, eventualmente a gente poderia pensar numa esteira mais curta, né? Tipo, não sei exatamente qual o cenário que a gente poderia fazer isso.

  
  

### **00:28:22**

  

**Daniel Gonçalves:** Eh, valeria um discovery ainda para entender, mas o que a gente tem visto do Hares, né, tipo, se é uma implementação pequena ou grande, ele vai rodar tudo sempre a mesma coisa. E às vezes a gente pode ter melhorias, seja de optimização no uso de de token ou até mesmo no fluxo de implementação ser mais rápido ali para dependendo do cenário e tal. Mas isso aqui eu pensaria num V3, né? Tipo o V2, ao meu ver, a gente deveria focar nesse ponto de do upstream, né? Tipo, a gente instrumentar o pro dev, a pessoa técnica poder transformar aquele card do giro em algo melhor implementável. Só que aí nisso eu queria ouvir a opinião de vocês aí. Se se a gente escopasse V1 e V2 nesses pontos tá coerente ou não, que aí tem n coisas que daria pra gente fazer. Sabe o qual que é

**Aurelio Saraiva:** tal do capaz de eh locar para essa questão do do Harnes, né, versos também trabalhar em outras iniciativas que maiores, né? Porque assim, eu entendo que o Harnes, né, tá aqui e a gente tá o tempo todo eh fazendo melhoria, tá aluma etapa nova e isso aí é contínuo, nunca vai parar. É quando tiver vivo, cara,

  
  

### **00:29:44**

  

**Daniel Gonçalves:** Eh,

**Aurelio Saraiva:** é um produto, mas é contínuo, né? Eh, e ou seja, eh, não dá pra gente tal ficar 80 80% do do tempo do dessa frente, né? Eh, fazemos fazendo essas melhores tempo todo, né? É preciso preciso avançar, né, em coisas muito mais eh alto nível complexa, né, que é tipo, como é que eu faço ner automático. Claro, a gente não tá no ponto, mas você começar a discutir e pensar como fazer isso aí, como é que é o instrumento a parte de ropex automáticos, né? Claro, isso depende de de fate também, mas eu preciso também trabalhar. Talvez eu tenha que curtir aplicações necessárias para fazer análises para ajudar num processo de REC, né? Eh, o loop do próprio zelador, como é que a gente faz para ele acelerar e e tomar formas ali para tirar o capacet do tirar do do time a manutenção de problema de segurança, eh manutenção, cobertura de teste para focar só na nas fechas. Eu acho que a gente precisa gastar um pouco do dom do tempo do time, né, né? Olhando coisas um pouquinho mais fora do hardness, né?

  
  

### **00:30:53**

  

**Aurelio Saraiva:** R tá muito na na visão humana ainda, humano pessoa, né? A gente tem que sair da visão humano pessoa e ir pra versão automatizada online é 100% automatizado em concordo. só reagindo.

**Daniel Gonçalves:** Eh, eu acho que quatro, se a gente olha ali, a gente vai ter um foco ali V loops que é resolver essa questão do review automático até chegar no preview merge back. Eh, só que o agora, tipo, pensando em setembro, por exemplo, eu vejo que a gente ainda precisa fazer algumas melhorias no Harness para facilitar essa adoção, sabe? Acho que talvez a gente fez um ares mais específico para eh produtos de prateleira, produtos de bu ali que eh talvez o R,

**Aurelio Saraiva:** Eu

**Daniel Gonçalves:** na verdade isso eu não tenho certeza, se o Hares não atenderia de fato todo mundo hoje ou eh acredita ou é sua posição. É só uma posição. Tipo, eu peguei alguns estudos ali, mas eh eu não cheguei numa conclusão de pá, a galera não usa porque ele não atende esse cenário. Não me parece ser verdade. Eu eu assim, eu não

**Aurelio Saraiva:** me incomodei muito quando a gente estava falando da versão no mundo harness e justamente falando dessas melhorias, porque eu acho que o harness, eu concordo muito com o que você tá falando, a gente tá na versão um pon alguma coisa ponto sempre e alguma coisa do hardness,

  
  

### **00:32:23**

  

**Daniel Gonçalves:** sei

**Aurelio Saraiva:** então tipo a gente nunca fechou a versão um do hard, sabe? E aí eu acho que com eu acho e aí agora eu acho que com o que o Dan tá mostrando aqui é uma evolução realmente com produto. Aí agora a gente tem que a gente vai ter que saber se a gente fecha o harness, a V1 do harness dessa forma como a gente tá. ou vai ou vai e vai avançar ou a gente avança a versão do Harness para V1, fecha do jeito que tá e avança para V2. Agora, uma coisa que eu falei com com o Daniel, é que a gente aqui tem trabalhado muito sozinho e aí a a gente não e a gente é enabler dos enablers. Então, por exemplo, a questão do Robeck automático, a gente foundation tá fazendo, o Rafael tá fazendo, mas em nenhum momento a gente chegou lá com eles para entender o que que eles estão fazendo, sabe? Uhum. Então acho um passo da gente chegar lá e falar com eles também, pô, como é que o que é que vocês estão fazendo pra gente se antecipar e entender como é que tá sendo isso? E aí, bom que o Will tá aqui, que é a mesma coisa.

  
  

### **00:33:26**

  

**Aurelio Saraiva:** O tá, o Will fez o plugin lá do Semrap. É sem grap, né? É o SREP. Paralelos. Fechou. Mas a gente nunca chegou junto com o Will para falar que que vocês estão fazendo pra gente colocar implantar aqui. E aí eu acho que agora é o momento da gente, talvez fechar tudo isso, fechar todas essas mecânicas que a gente tá aqui com com o Harness e começar a falar com todo mundo, falar, começar a participar dos outros discoveries, dos das coisas que estão sendo feitas, sabe? que aí eu acho que vai ser factível fazer isso que você tá falando. Uhum. É, mas eu acho que o importante é é assim não não perder de vista, né? Eu que assim para mim a gente tem que ter algum algum um capace muito bem alocado ainda, sabe? Olhando para as outras coisas mais eh mais disruptiva, né? Sim. Eh eh eu entendo, a gente tem que adotar o Harnes ainda, ou seja, tem um desafio aí. Eh, mas assim, eu não ve não, para mim não faz sentido, por exemplo, se o time tiverocando mais de 50% do capacity dele em cima do Harnes ainda.

  
  

### **00:34:34**

  

**Aurelio Saraiva:** Mas é que bem fácil alocar 50%, que é só eu, é só eu e o Alon. Sim, sim, sim. Mas assim, dá para organizar o time, dá para organizar uma série de alguma série de coisa, mas assim, a gente precisa começar a olhar alguma coisa um pouco um pouco além disso aí, sabe? Porque o harness é ainda é eu tô apenas automatizando o trabalho do humano em em caixinha assim pinamento, spec, review, tudo mais, né? Eh, como é que eu dou um comando e aí a se vira e o e de ponta a ponta que eu não tenho nem que tá com a minha máquina aberta. Sim. Ouvi um cáo do gireto

**Daniel Gonçalves:** implementa ali. Não, eu eu já falei também, cara.

**Aurelio Saraiva:** objetivo de plugar no slack e o o próprio, como é que é o nome do nosso chefe que eu esqueci agora, o próprio Sérgio falar:"Zelador, faz alguma coisa aí e abre o PR". Então esse então é isso que eu não quero, é esse que é o ponto. Essa é mindset pedir para abrir o a falar falar para abrir o negócio. A gente precisa a gente precisa de um negócio que é o ponto que assim eu tô fazendo as coisas aí ela ela tá lendo todo o contexto e ela tá sugerindo melhorias, ela tá sugerindo a ficha automaticamente mudando produção e mandando resultado.

  
  

### **00:35:43**

  

**Aurelio Saraiva:** É, então é só dando exemplo, não chegar nesse ponto, mas é assim é o mindset. Não, mas é, eu tô nesse

**Daniel Gonçalves:** automático, sabe? A gente tem que começar.

**Aurelio Saraiva:** explorar mais. Claro, vai demorar um pouco mais nesse cenário, mas é esse cara aqui não. E é que é uma provocação que a gente teve muito no offsite ali é eh a gente tá olhando muito para Iá para fazer tarefinha, tarefas de humano, ou seja, a gente automatiza a tarefa de humano pro humano ir lá dando enter. Cara, como é que eu tiro esse enter em todo caminho? Como é que você parou de ser babá, né? É,

**Daniel Gonçalves:** Trigar tem que existir.

**Aurelio Saraiva:** mas alguma coisa pode ser um evento do

**Daniel Gonçalves:** Não pode ligar, mas assim pode ser uma croma,

**Aurelio Saraiva:** datalog, pode ser um evento de alguma outra coisa que intriga as coisas automaticamente, sabe? Pode ser, sabe, um erro na tela, uma conversão que dispara uma coisa. Então tem várias formas de trigar, né? Não precisa ser um dedo human, né? É uma iso criado, não sei.

  
  

### **00:36:42**

  

**Aurelio Saraiva:** E também uma pessoa no SL pedindo alguma coisa. Tá bem. É uma triar, né? É uma trigar, né? Só faz

**Daniel Gonçalves:** eh, o Harness, ele tem como público assim, o pessoal hightech também, tipo técnico deve ou tipo anyone na empresa assim, cara. Acho que isso para mim ajuda também, tipo, algumas coisas. É, atualmente é para engenheiro, para engenheiro, só que se a gente começa a expandir isso para pro stream, por exemplo, é qualquer pessoa que é responsável por aquela entrega. Então a gente tem um desafio, porque se o o fluxo de implementação ele vai pelo caminho feliz, até o Sérgio, por exemplo, ele poderia colocar um código novo em produção. O problema é quando ele sai do caminho infeliz, que aí precisa corrigir alguma coisa e aí alguém técnico tem que ir lá saber o que que tá fazendo para corrigir. né? E a gente tem um bloqueio

**Aurelio Saraiva:** Como por exemplo, o Sérgio não tem permissão para fazer um merge e colocar alguma coisa em produção, sabe? Ele também não vai saber acompanhar o datadog para saber se quebrou alguma coisa. Então tem mais etapas no final do fluxo que depende de um engenheiro ainda fazer alguma coisa, mas se a gente resolve essa parte do fluxo aqui, aquele comandinho ali chama vai lá e faz ali, né?

  
  

### **00:37:57**

  

**Aurelio Saraiva:** Qualquer um poderia executar e entendi. Beleza. Só quero saber o resultado depois. Entendi. Mas aí com com

**Daniel Gonçalves:** até no que o Manu comentou, né? Sei se tem alguns pontos também, Alf, mas vocês entendem que a gente que assim dá pra gente travar no V1 aqui e sempre tem coisa para fazer, né? evoluções. É, eh, agora é a gente entender, ah, a gente entende que o V1 tá maduro, tipo,

**Aurelio Saraiva:** О.

**Daniel Gonçalves:** tem muita coisa ainda que a gente acha que tá errado ou que tá não tá bom aqui no na esteira que ele implementa antes da gente pensar em expandir o o uso do RS para novos comandos, novas responsabilidades e afins, ou não? Tipo, ah, acho que já tá funcionando, já tem um monte de time implementando produto com a este do jeito que tá. Talvez é hora da gente pensar em expandir isso aqui até para marcar um público maior de pessoas utilizando. Acho que é mais uma decisão nossa mesmo de entender se qual caminho que a gente quer levar. Ô, minha visão é de sim, tá? Sim. Sobre o quê? Minha visão foi que eu pensei, eu pensei, não falei.

  
  

### **00:39:16**

  

**Daniel Gonçalves:** A minha visão é que a gente pode fechar a V1, porque

**Aurelio Saraiva:** Eh, a gente já tá, ó, pensa assim, a gente já tava com a com a esteira completa, aí a gente chegou e colocou mais dois comandos, que é o Wifi e o Baby Fit. Isso daí fechou um um grande look de várias coisas, mas se a gente

**Daniel Gonçalves:** não, eu não vejo, eu não vejo além de melhorias, pets e coisas assim, que a gente possa colocar no hardness agora, sabe? Se eu se a gente puxa para criar esses dois comandos novos e coloca na V1, a gente é a gente tá falando que

**Aurelio Saraiva:** vai ficar no V1 para nunca vai fechar V1. E hoje a gente só tá fazendo pet assim na venda, sabe? Eh, que isso é velho com fecha V1 desse resultado.

**Daniel Gonçalves:** vai fazer particularmente, tá?

**Aurelio Saraiva:** Não vejo ficar fazendo pet, tá? Por mim pode ficar na V1 aí eternamente assim em termos de de nomenclatura assim, sabe? Para mim é é no final do dia só pet. Poderia até ser um número incremental aí que daria na mesma casa. Sim. Mas também, tipo, você não entende que se a se eu se eu trazer barra se eu criar o barra discovery e o barra refinar um é podia fazer um pet, mas eu não não eu não já elijo ele a ter um outro um outro fluxo, tipo o refinant discover é o é a primeira parte é o upstream lá aí a gente já começa a ver se ela melhora o r sabe

  
  

### **00:40:52**

  

**Daniel Gonçalves:** Sì.

**Aleff Alves Porto:** É, tipo, eu vejo esse ponto aí do Discovery Refinement puxando um pouco mais de Dstream e talvez não seja meio que uma V2, mas eu acho que é um marco ali, sabe, de que a gente quer puxar novos novos users ali pro harness. E na visão eu também essa tipo meio que a V3, eu ainda acho que ela poderia entrar na V1, tipo que seria uma uma melhoria, eu acho que é meio que uma melhoria e casa como otimização, sabe? É, de custo de token. Eu acho que ela não precisa necessariamente ser uma V3, acho que ela cai em melhoria contínua do Harness, tipo, foi um feedback que a gente teve.

**Daniel Gonçalves:** tipo um fluxo mais reduzido.

**Aleff Alves Porto:** É, é pensando no na locação de de tarefas, pô, a gente teve feedback, a gente, por exemplo, vai se separar Yeah. Quanto paraa melhoria? Eu vejo isso como uma melhoria de fluxo ali, sempre tá analisando se alguma parte tá gastando muito token e muito tempo. Então acho que isso pode ir entrando, tipo, a gente separa ali, ah, a gente vai ter três tarefas por melhoria paraa semana ou ou menos que seja. E a V2 já é um escopo maior de pegar mais users, né, pelo menos dentro do de desse nosso fluxo.

  
  

### **00:42:28**

  

**Aleff Alves Porto:** E e eu eu acho que tem que ter isso sempre, tipo, sempre ter tarefa de melhoria. Estamos escutando feedback.

**Daniel Gonçalves:** É, melhoria contínua, com certeza a gente sempre pensar em melhoras, só que essa esteira curta, dependendo do que que a gente quer fazer, eu acho que também seria uma evolução bem diferente do que a gente tá propondo ali. ali na V2, por exemplo, sabe? Se for um uma um quickin, alguma coisa que a gente entende ali como eh sei lá, a gente enxergou uma oportunidade que é muito rápida ali, beleza? Agora, se a gente for pensar em customizar uma esteira curta, alguma coisa do tipo, depende muito do escopo que a gente quer ali para dar ela. Mas na verdade eu pus um V3, é mais pensando assim, ó. Se a gente for expandir o Harness para outras versões, um exemplo de expansão seria pensar nessa esteira curta, mas poderia ser n outras coisas, sabe? A preocupação maior seria o a gente escopar essa V2 bem, que acho que é um é um ponto que dentro da factory a gente ainda tava até então com um pouco de dificuldade, né? Tipo, até onde vai o Harness, o que que ele vai fazer, o que que ele não vai fazer. Eh, eu acho que a gente tem um escopo da V1 e eu acho que a gente começa a falar da V2.

  
  

### **00:43:48**

  

**Daniel Gonçalves:** Se a gente define que seria expandir para esse upstream, acho que a gente poderia, não essa agenda aqui, mas se a gente define que é isso o V2, aí a gente consegue trabalhar em cima de evoluções pensando nessa nesse escopo do Harness V2 ali, certo? Tem uma fibidade, né? Sim. Eu tenho uma eu tenho uma proposta aqui pra gente pra

**Aurelio Saraiva:** e trabalhar,

**Daniel Gonçalves:** gente e vale a pena a

**Aurelio Saraiva:** enfim, eu acho que

**Daniel Gonçalves:** gente continuar e fazer isso aí que você falou, só que eu deixaria.

**Aurelio Saraiva:** e honrar essas revoluções humanos na mundo.

**Daniel Gonçalves:** E aí a gente já tem o Evandro trabalhando em qu tá

**Aurelio Saraiva:** E eu posso começar nessas outras questões de loop,

**Daniel Gonçalves:** trabalhando No.

**Aurelio Saraiva:** sabe que aí já é um, querendo ou não, já começa a ser um discovery também. Aí eu vou, meu papel fica sendo ir lá no Rafa falar também tem a gente, eu também quero tocar no ponto da distribuição dos plugins. Tem o plugin, tem as integrações que tem que o falou da gente fazer com o plugin que fez também. M. Então tudo isso daí tem envolve o envolve muito discover e refinamento. Sim, com certeza.

  
  

### **00:45:06**

  

**Daniel Gonçalves:** E aí eu acho que o Harness a gente já tem.

**Aurelio Saraiva:** Coisas que são mais eh são mais previsíveis agora, né? A gente já meio que planejou alguma coisa e aí eu acho que a gente consegue se separar dessa forma, sabe? Sim. Ah, eu F

**Daniel Gonçalves:** Aí se a gente conseguir atacar duas frentes ao mesmo tempo, excelente. Uma preocupação que aí, tipo, um forcando da vida vai chegar é por que que vocês estão focados no no review, noi loop aqui, sendo que se a gente não tivesse dado con dando conta de expandir o harness para outras personas, né? Mas se a gente entender que conseguimos, né? Tipo, ah, o AF trabalhando em cima da dessa expansão do Harness, você trabalhando em cima da do EI Loop, o mínimo e também provavelmente vai chegar nas pessoas mesmo, só que aí tem um onboard, né, tipo até a pessoa começar a a entender ali o que que a gente tá fazendo. Leva um tempinho, né? É mais a gente

**Aurelio Saraiva:** Harley não é uma responsabilidade só de vocês. Esse que é o ponto, cara. Essa é uma responsabilidade da da liderança de engenheiro e ali cobrar o pessoal, né? que assim vai vai ter eh ponto de fricção a não atende XPTO, não atende Y, Z e assim por diante, tá?

  
  

### **00:46:26**

  

**Aurelio Saraiva:** Mas assim, 90% de casos deveria atender o que tem hoje. Não, assim, não existe, não existe hoje uma eh algo tão surreal que a galera tá fazendo que não deveria fazer, sabe? Talvez ali no projeto de service que é rub, talvez se perca um pouco. Talvez lá em seguros, talvez se perca um pouco por causa que é que é Dnet, né? As coisas que eu faço, com certeza ele vai se perder ali bastante, mas é um cenário completamente diferente. Mas assim, agora a maioria das coisas é uma um card não gira, geralmente é uma aplicação, um front end, é tudo meio padronizado. Sim. Não tem, não tem muito. Eu acho que aqui é muito mais e eh trabalhar com as lideranças para aumentar a adoção do que focar em encontrar os desgostos das pessoas de não tá usando. Sim, acho que tem que encontrar. Beleza, me fala o qual que é o problema de fato que não tá resolvendo problema, sabe? E aí sim, aí a gente prioriza o aspectzinho, né, para ir corrigindo e e fazendo esses pontos. Sim, tem esses pontos do

  
  

### **00:47:30**

  

**Daniel Gonçalves:** Tem também pensando em melhoria contínua de produto. Eh, que que a gente como factor, o que que a gente como creditas também acredita que o H deve ser evoluído, né? Tipo, que ponto ele deve abarcar? Às vezes novas tecnologias são lançadas no mercado. Ah, tipo, a gente poderia incorporar isso também. Então que a gente para estratégia de produto, né, que a gente não olha somente

**Aurelio Saraiva:** É, deveria estar no no no workflow. A gente não olha somente.

**Aleff Alves Porto:** M.

**Daniel Gonçalves:** feedback de usuário, mas a gente olha também o que que a gente quer como companhia para implementação agêntica língua, mas você se sente confortável,

**Aurelio Saraiva:** com isso aí. Ela tem que tocar o ar na sua vida.

**Aleff Alves Porto:** Não, tranquilo, pô. Beleza.

**Daniel Gonçalves:** pensando nesse ponto da desses comandos, né? Eh, eu vi que já tem até umas atividades ali, né? tipo que você fez na época do Discovery ali. Vocês acham que merece a gente ter um refiniment, uma agenda? Não precisa ser hoje, essa semana, se a gente conseguir, beleza, para debater sobre isso ou já tem um norte claro ali do que que a gente precisa fazer e tal?

  
  

### **00:48:46**

  

**Daniel Gonçalves:** É, falar a verdade, eu queria.

**Aurelio Saraiva:** E eu já criei uns 15 PR diss aí já tá tudo lá no noite que vai no O resto eu confesso que eu só não analisei eles e botei pra frente, mas é mais trabalho disso daí mesmo. M.

**Aleff Alves Porto:** É, acho que não, acho que tipo assim, é um comando novo, não influencia tipo a esteira que a galera tá usando.

**Daniel Gonçalves:** Ah, eh, bom que você falou que eu queria entender como que a gente tá pensando em expandir o V2, porque eu vi que você criou um branch novo.

**Aleff Alves Porto:** Mm.

**Daniel Gonçalves:** Eu mostro preocupação disso se a gente começar a tratar V1 e V2 como dois produtos diferentes. Eh, tipo, deveria ser um só aí,

**Aleff Alves Porto:** Mhm.

**Daniel Gonçalves:** porque senão a gente começa a bagunçar ali a a gestão do Hanes em si, sabe? Como é que você tá pensando da gente uma hora mergear o V2 com V1 ali e tal?

**Aleff Alves Porto:** Então, eu criei aquela brand a partir de um do estudo ali do superpers que eu vi que dava para otimizar algumas coisas e aí meio que eu juntei o spec com planta, tipo gerar menos artefato. Só que é uma coisa que eu quero testar, mas não quero que todo mundo teste porque vai mudar meio que a estrutura.

  
  

### **00:50:06**

  

**Aleff Alves Porto:** Então acho que a gente pode usar aquilo ali como uma pré-release, né? Tipo, a gente tá pensando em lançar isso aqui, vamos testar ali com cinco pessoas uma semana, acho que vale e a gente mergiar na master, sabe? E aí pode ter coisas de melhoria mesmo que já entra direto na master. Então acho que é mais isso mesmo, mudança de estrutura do fluxo com um pouco de mais teste, sabe?

**Daniel Gonçalves:** Boa. Beleza. Então quando o V2 tiver em Prod vai ser para todo mundo e a galera não vai ter que fazer um uma instalação nova nem nada do tipo.

**Aleff Alves Porto:** É, o V2 é meio que o nome da gente, tipo, aqui mudou muita coisa, tipo isso, né? Só pra gente ter uma release de impacto.

**Daniel Gonçalves:** Uhum. Boa. Ah, beleza. Então acho que temos um plano sobre poderia,

**Aurelio Saraiva:** Você só V1 ainda,

**Daniel Gonçalves:** tá?

**Aurelio Saraiva:** tá? Só V1 ainda. Só só para trazer com uma referência, tá? O o Citas levou levou levou levou 5 anos para ter uma V1, para se tornar maduro, gente considerar ele maduro. Ele tá na zero,

  
  

### **00:51:18**

  

**Daniel Gonçalves:** 12 015. É, ele tá na versão um agora já, né? Acho já não.

**Aurelio Saraiva:** não lembro, mas assim, levou 5 anos para poder tá. Então assim, é muito dizer que a gente liberou uma versão estável um e queramos usar V2, estão planejando na V3,

**Aleff Alves Porto:** É, entendi.

**Aurelio Saraiva:** um negócio que nem é um problema utilizado, só para trazer como referência, tá? É,

**Aleff Alves Porto:** Mhm.

**Daniel Gonçalves:** da gente fazer um controle nosso de É,

**Aurelio Saraiva:** eu penso mais vai chegar na

**Daniel Gonçalves:** é que a cada no subindo

**Aurelio Saraiva:** na V15 até o final do ano.

**Daniel Gonçalves:** é

**Aurelio Saraiva:** É isso que é o ponto, sabe? A cada nova macrofit que eu coloco lá dentro, eu coloco, eu subo uma versão e aí parece que eh porque assim, quando que a gente usa mudança de V1 para V2, quebra de contrato, por exemplo, se eu aquilo que eu vou fazer descoveramento quebrar o fluxo de cima,

**Daniel Gonçalves:** Hum.

**Aurelio Saraiva:** é é nesse momento que eu crio uma uma V2, quando eu tenho quebra de contrato ou quebra de funcionamento mesmo do do workflow, tá? Tipo, o C do gira vai ser

  
  

### **00:52:18**

  

**Daniel Gonçalves:** é uma parada totalmente diferente do que é hoje. Pois é, eh, vamos supor agora.

**Aurelio Saraiva:** eh não trabalha mais com gira, não trabalho com rampa, trabalha com só com Gitlab, a quebra de contrato completa de dois, né? Agora não trabalho mais com gira, trabalho com git talvez poderia talvez ser uma V2, mas questionável também. Então assim, eh é bom levar essas essas coisas em consideração, sabe? que o versionamento não é só feitature, né? Veronamento é quebra de contrato.

**Aleff Alves Porto:** Não faz sentido.

**Aurelio Saraiva:** Só pra gente evitar uns 15, 20 versões de daqui a daqui a pouco, tá? Sim. Aí eu acho que não.

**Daniel Gonçalves:** não é da agenda da plan agora, mas pensando nisso também de expansão do Harness, né? Igual tem esse plugin do Srap, tem outros aí que a gente tem olhando ali a galera, né? Como é que a gente fomenta o innercing de alguma forma, né? Esse aí é um ponto que eu tô estudando ali para ver se a gente trata isso, o Harness como um eh igual tem alguns produtos open source ali que tipo alguém traz uma sugestão e ele fica elegível para ser incorporado, né?

  
  

### **00:53:40**

  

**Daniel Gonçalves:** Tipo, tem n formas ali de tratar isso. Claro que pra gente aqui não é camaçante igual tem uns de terra, coisa da vida ali que é bem difícil de subir uma coisa, se você não for da comunidade bem restrita ali, mas também a gente não poderia abrir para qualquer Yeah. só abre um PR e modificar o Harness que a gente tá implementando. Então, eh, é um ponto que eu vou estudar bastante ali para ver como que a forma da gente propor isso. Mas eu eu particularmente gosto de

**Aurelio Saraiva:** como as são feitas hoje, cara. Porque assim, me preocupa muito a gente liberar para todo mundo mesmo, porque é aquele é aquilo, tipo, men, o cara que acabou de chegar tá com problema, ele pede pro Cloud resolver, o Cloud vai baixar o sugerir a mudança,

**Daniel Gonçalves:** CL

**Aurelio Saraiva:** vai sugerir, vai abrir o PR no nosso R, né? E, pô, não sei se o se o cloud dele que acabou de chegar vai tá certo, sabe? Eh, então, tipo, o a ADR, por exemplo, a ADR ela precisa de um de uma porrada de gente que envolvida ali, né? E eu gosto disso daí, cara. Isso daí seria até interessante. Ficou quase tempo para agora também.

  
  

### **00:55:05**

  

**Daniel Gonçalves:** É, é uma forma de de governância, né?

**Aurelio Saraiva:** Ah,

**Daniel Gonçalves:** ou pode esperar.

**Aurelio Saraiva:** mas surgir primeiro para depois começar no processo, tá? às vezes é antecipado demais a gente pensar na querer assim, achando que vai receber um monte de contribuição. Eh, eu também achei que eu recebi um monte de contribuição no Developer Hub começou botar o backstage. Eh, cara, é assim, pouca gente agora que tá tendo assim, quase 5 anos depois que eu coloquei o backstage que agora começaram a aparecer bastante genteando. É,

**Daniel Gonçalves:** Ah, né?

**Aurelio Saraiva:** conta de um monte de contribuição no final do

**Daniel Gonçalves:** sabe? Então, a gente acha que vai receir

**Aurelio Saraiva:** dia. Só se independe do cara.

**Daniel Gonçalves:** do fluxo que ele tá, falar:"Não, não deixa eu pensar nesse problema e contribuir ali." Nem todo mundo tem esse tempo, vontade também. Tem outro kit, o toquit até hoje.

**Aurelio Saraiva:** assim, eh, só tá recebendo um monte de de contribuição hoje, porque a gente colocou na ideia, olha só, que qualquer coisa, eh, que tá padronização de SQS e acesso a HTP client de usos internos tem que passar pelo Tokit.

  
  

### **00:56:15**

  

**Aurelio Saraiva:** Eh, mas tá lá, ele existe já há 7 anos, criaram até um outro tok. Aí a galera começou a criar os outros por fora e assim, mas assim, dificilmente a galera abre para abrir uma contribuição. Se não tiver, não for obrigado. Hum. Não tem sensa comunidade eh OPCS. Eu eu

**Daniel Gonçalves:** A gente já tá encerrando. queria falar sobre o

**Aurelio Saraiva:** nosso problema aí de distribuição, velho, E aí,

**Daniel Gonçalves:** E hoje a gente tem vários plugin sendo criados e a gente não tem um guarda-chuva dizendo, ó, tudo é isso daqui, tudo Yeah. dos plugins fazer.

**Aurelio Saraiva:** são criados devem serido

**Daniel Gonçalves:** E aí, e aí eu acho que a gente podia fazer algo no sentido

**Aurelio Saraiva:** de primeiro verificar quais plugins tem no repositório do git no no no gitub ali, tanto na acredita

**Daniel Gonçalves:** CD. E aí seria uma pesquisa disso. E aí depois eu queria trazer toda essa

**Aurelio Saraiva:** toda essa governância de todas esses plugins para um canto só pra a gente ter essa governabilidade, sabe?

**Daniel Gonçalves:** e aí eu acho que vale a pena a gente montar um monor para isso.

**Aurelio Saraiva:** Isso.

  
  

### **00:57:38**

  

**Aurelio Saraiva:** E aí, e aí isso daí vai ser bom até pro próprio Harnas, porque quando eu penso dessa integração e todas essas integrações de plugins com harnas, eu vejo a coisa que a gente fez, eu vejo o que a gente fez com o design system. Hoje o Harnas ele consegue usar o plugin do Design System porque ele tá integrado. E aí eu acho que a mesma coisa seria legal para fazer com Srap ou com a gente arquitete, por exemplo. E aí o Harness ele não detém tudo desse desses plugins. São plugins separados, mas o Harness consegue utilizá-lo, sabe? Aí a criação desse

**Daniel Gonçalves:** Rap seria iniciativa nossa aqui da factory. Você acha? Acho que sim, porque a gente na minha visão, pelo menos

**Aurelio Saraiva:** era gente que deveria pelo menos organizar e governar isso daí, sabe?

**Daniel Gonçalves:** acho que a gente pode eh só que aí seria tipo uma terceira frente paralela expansão do Harnes, Loop e governança do plugins. A só uma fecha

**Aurelio Saraiva:** Hum. É um side quest. É um side quest. Sim. Você vai lá implementa o mono e traz o agente arquitético, traz o harness, né? Não moderada para ninguém que tá lá fora, tá? Traz o plugin do Srab, por exemplo, traz tudo para dentro do único monorp, entendeu? Resolvido e manda comunicado para todo mundo, entendeu? Gente, ó, todo o novo plugin agora do do Cloud é dentro desse projeto aqui. Qualquer coisa fora não vai ser instalado na na organização. E aí cria uma DR. Beleza. E aí? É, eh, finalizou aí e cria

**Daniel Gonçalves:** Beleza, vamos puxar iso.

**Aurelio Saraiva:** tá querendo chutar,

**Daniel Gonçalves:** Acho que tem gente aqui.

**Aurelio Saraiva:** gente. Vai usar. Sim. É, então, permit.

**Manoel Jose De Freitas Neto:** Ô, Aleff, um cheiro para você.

**Aleff Alves Porto:** Valeu, tamos junto.

**Aurelio Saraiva:** Seráordo? Não sei. Tá.

  
  

### **A transcrição foi encerrada após 00:59:48**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr