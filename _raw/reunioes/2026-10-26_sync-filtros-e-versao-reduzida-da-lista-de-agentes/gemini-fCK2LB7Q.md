# **ð Observações**  

 out. 26, 2026

## **Sync: filtros e versão reduzida da lista de agentes**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br)

Anexos [Sync: filtros e versão reduzida da lista de agentes](https://calendar.google.com/calendar/event?eid=MmRmY2tqNjhpdmZqb3M1cW9lc2kxZjdwaWsgbWFub2VsLm5ldG9AY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1qNc1vt50FmIZjWRWqdLfO7a3fjMQrkVntgRfCK2LB7Q/edit?usp=drive_web&tab=t.tlncsgfqaqr1) 

  
  

### **Resumo**

Revisão de staging com propostas de interface e ciclo de vida e consolidação de atualizações.  
  
**Problemas de staging e mockups**  
Relato de falhas de recursos e apresentação de rascunhos visuais para novos agentes.  
  
**Filtro por ciclo de vida**  
Decisão de substituir o filtro de ambiente por uma classificação baseada em lifecycle.  
  
**Consolidação de Pull Requests**  
Definição de enviar todas as 71 alterações estruturais em um único Pull Request.

  
  

### **Decisões**

## **Alinhada**

  - **Adoção de filtro por ciclo de vida** O grupo concordou em remover o filtro de ambiente do catálogo e substituí-lo por um filtro baseado no ciclo de vida (lifecycle).
  - **Ajustes de interface nos cartões de plugins** A equipe alinhou a implementação de melhorias visuais e funcionais nos cartões de plugins, incluindo instruções de instalação e alertas de falha.

  
  

### **Próximas etapas**

  - \[Manoel Jose De Freitas Neto\] Ajustar filtros: Remover o campo ambiente da interface e incluir um filtro de ciclo de vida para agrupar agentes por categorias como depreciado, experimental e produção.
  - \[Manoel Jose De Freitas Neto\] Atualizar interface de plugins: Incluir um cartão informativo nos detalhes do plugin com as instruções de instalação e adicionar um componente de alerta para tratar falhas no carregamento de agentes.
  - \[Manoel Jose De Freitas Neto\] Consolidar pull requests: Consolidar todas as mudanças estruturais em um único pull request para facilitar a revisão e visualização em staging.
  - \[Manoel Jose De Freitas Neto\] Enviar revisões: Submeter o pull request consolidado para revisão de Rafael Leonardo e Aurélio.
  - \[Rafael Leonardo\] Revisar pull request: Realizar a revisão do código consolidado focando nos aspectos técnicos observados.

  
  

### **Detalhes**

**Problemas de Recursos em Staging e Proposta de Interface para Agentes**: Manoel Jose De Freitas Neto relatou a existência de um problema no ambiente de staging relacionado à falta de recursos ([00:00:24](https://docs.google.com/document/d/1qNc1vt50FmIZjWRWqdLfO7a3fjMQrkVntgRfCK2LB7Q/edit?ouid=108913238464406425154#heading=h.73cc4xpk5s4f)). Para solucionar a dificuldade de leitura na interface, Manoel Jose De Freitas Neto elaborou rascunhos visuais (mockups) propondo substituir a seção "agents" por agentes autônomos com explicações detalhadas de cada um, além de adicionar filtros por nome, times e framework ([00:02:30](https://docs.google.com/document/d/1qNc1vt50FmIZjWRWqdLfO7a3fjMQrkVntgRfCK2LB7Q/edit?ouid=108913238464406425154#heading=h.gjodsj8dny03)).

-----

**Substituição do Filtro de Ambiente por Lifecycle**: Durante a análise dos rascunhos, Manoel Jose De Freitas Neto e Rafael Leonardo discutiram a utilidade do filtro de ambiente e decidiram removê-lo, visto que alguns itens apareciam duplicados ou constavam apenas em staging ([00:02:30](https://docs.google.com/document/d/1qNc1vt50FmIZjWRWqdLfO7a3fjMQrkVntgRfCK2LB7Q/edit?ouid=108913238464406425154#heading=h.gjodsj8dny03)). Rafael Leonardo pontuou que itens em desenvolvimento devem manter paridade e que a aparição no catálogo depende de possuírem repositório e informações de catálogo, citando como exemplo o caso do GP Experimental. Para otimizar a organização, Rafael Leonardo sugeriu substituir o filtro de ambiente por uma classificação baseada no ciclo de vida (\`lifecycle\`), permitindo filtrar entre \`deprecated\`, \`experimental\` e \`production\`, o que foi aceito por Manoel Jose De Freitas Neto ([00:03:44](https://docs.google.com/document/d/1qNc1vt50FmIZjWRWqdLfO7a3fjMQrkVntgRfCK2LB7Q/edit?ouid=108913238464406425154#heading=h.ux1mxvuy4wbl)).

-----

**Interface de Instalação de Plugins e Limitações de Staging**: Manoel Jose De Freitas Neto apresentou novas propostas para a seção de plugins, sugerindo um cartão unificado que exiba diretamente o método de instalação dentro de ferramentas como o Harness, acompanhado de um alerta para falhas no carregamento de agentes ([00:04:40](https://docs.google.com/document/d/1qNc1vt50FmIZjWRWqdLfO7a3fjMQrkVntgRfCK2LB7Q/edit?ouid=108913238464406425154#heading=h.k20sg76q6xnj)). Rafael Leonardo esclareceu que a restrição na visualização de repositórios em staging é um problema histórico implementado para limitar o número de requisições direcionadas ao GitHub pelo Developer Hub, e avaliou com nota máxima de 10 as sugestões propostas ([00:05:56](https://docs.google.com/document/d/1qNc1vt50FmIZjWRWqdLfO7a3fjMQrkVntgRfCK2LB7Q/edit?ouid=108913238464406425154#heading=h.lf8g2iavnsp0)).

-----

**Estratégia de Pull Requests e Revisão de Código**: Manoel Jose De Freitas Neto informou que o Pull Request principal contém 71 alterações estruturais e que existem cerca de 20 Pull Requests adicionais acumulados, totalizando mais de 100 arquivos modificados, levantando a dúvida sobre a necessidade de dividir esse material ([00:05:56](https://docs.google.com/document/d/1qNc1vt50FmIZjWRWqdLfO7a3fjMQrkVntgRfCK2LB7Q/edit?ouid=108913238464406425154#heading=h.lf8g2iavnsp0)). Rafael Leonardo ponderou que, independentemente de o código ser dividido ou mantido em um único envio, a revisão funcionará como uma aprovação formal ("rubber stamp"), pois o grupo de Manoel Jose De Freitas Neto é o principal contribuinte dessa base de código (\`codebase\`), embora Rafael Leonardo pretenda realizar uma verificação superficial ([00:06:58](https://docs.google.com/document/d/1qNc1vt50FmIZjWRWqdLfO7a3fjMQrkVntgRfCK2LB7Q/edit?ouid=108913238464406425154#heading=h.gz4z4ro71pi8)). Ao final, Manoel Jose De Freitas Neto decidiu consolidar as alterações em um único Pull Request para submetê-lo à revisão de Rafael Leonardo e Aurélio ([00:09:18](https://docs.google.com/document/d/1qNc1vt50FmIZjWRWqdLfO7a3fjMQrkVntgRfCK2LB7Q/edit?ouid=108913238464406425154#heading=h.1wnalagw2rse)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=yva382yR0faOLWpnugDDDxIROBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 26, 2026

## **Sync: filtros e versão reduzida da lista de agentes - Transcrição**

### **00:00:24**

  

**Manoel Jose De Freitas Neto:** E aí,

**Rafael Leonardo:** E aí?

**Manoel Jose De Freitas Neto:** velho?

**Rafael Leonardo:** Bom demais.

**Manoel Jose De Freitas Neto:** B demais. Eu v Minha internet ficou ruim, mas eu voltei, né?

**Rafael Leonardo:** Вот

**Manoel Jose De Freitas Neto:** Ô, vê só se o Maurélio chega aí, mas já vou até mostrar para ti aqui. Ah, cadê o o link, velho? Acho que eu mandei para ti mais devia ter pegado, devia ter salvo esse link em algum lugar. Eu vou ligar VPN aqui rapidão. Se eu cair para isso. Hum. A gente tá com aquele problema lá emende, pô, de não de não ter os recursos lá.

**Rafael Leonardo:** Ah, putz. Então a gente eh eu eu tinha eu tinha recomendado alguém para você conversar sobre o load,

**Manoel Jose De Freitas Neto:** Não, pô, só apareceu assim do lado.

**Rafael Leonardo:** mas c\*\*\*\*\*\*.

**Manoel Jose De Freitas Neto:** Só às vezes volta e e fica de boa, sabe?

  
  

### **00:02:30**

  

**Manoel Jose De Freitas Neto:** Mas assim, é tanto que é só em stage,

**Rafael Leonardo:** Aham.

**Manoel Jose De Freitas Neto:** né? Acho que tanto você quanto o Aurélio eles já viram como é que tá.

**Rafael Leonardo:** Угуm.

**Manoel Jose De Freitas Neto:** Eu também preparei aqui um uns desenhos do de uns mocapzinho mais tranquilinho pra gente ver, porque realmente tava ficando muito ruim de ler ali, velho. Aí aqui, ó. A ideia, a ideia seria tirar esse agents para colocar agentes autônomos, explicando um pouquinho do que é cada, porque tem o agente autônomo, né, que é o que a gente usa e os agentes lá dos plugins. Eh, colocar ali os filtros que você falou, ordenado por nome, pelos times que tem, pelo framework que usa e também pelo ambiente. Acho que ambiente Acho que efe ambiente não precisa.

**Rafael Leonardo:** É, eu também acho que ambiente não precisa. Eh, o grande lance é que tinha alguns que tavam eh claramente deploiados duas vezes e tal, ou tinha alguns que estavam só no ambiente de stage, então imagino que eles ainda não sejam produtivos.

  
  

### **00:03:44**

  

**Rafael Leonardo:** Eh,

**Manoel Jose De Freitas Neto:** Uhum.

**Rafael Leonardo:** só representar isso que me pareceu, eu fiquei em dúvida, mas também acho que não precisa

**Manoel Jose De Freitas Neto:** É. Não, mas eu acho que tipo um uma um eu acho que assim eh se o se o se o a gente tivesse só em ambiente de staging, ele não devia aparecer ali no catálogo de produção, né? Ou você acha que devia?

**Rafael Leonardo:** ali deveria deveria tipo o GP Experimental,

**Manoel Jose De Freitas Neto:** Sério? Ah, tá.

**Rafael Leonardo:** por exemplo, que não tem eh PRR aprovado, eh já tem o repositório,

**Manoel Jose De Freitas Neto:** Hum.

**Rafael Leonardo:** já tem o catalogue info, então ela já aparece. Eh,

**Manoel Jose De Freitas Neto:** Entendi.

**Rafael Leonardo:** tipo, a gente que ainda tá em desenvolvimento seria manter paridade.

**Manoel Jose De Freitas Neto:** Tá. Não, beleza. Tá bom.

**Rafael Leonardo:** Mas daí talvez a gente pode, ao invés de ambiente a gente pode, a gente pode adicionar um tip por life cycle aí, eh, para filtrar o que é deprecated, experimental e e production.

  
  

### **00:04:40**

  

**Manoel Jose De Freitas Neto:** p\*\*\*\*. Verdade, verdade.

**Rafael Leonardo:** Eu

**Manoel Jose De Freitas Neto:** Acho que vai ser, vai ser mais, vai ser mais interessante mesmo. Eh, então a gente fecha, fecha de, fecha de tirar o ambiente e colocar o life cycle.

**Rafael Leonardo:** acho que sim.

**Manoel Jose De Freitas Neto:** Pronto, fechou. Esse daqui é falando ali do dos plugins. Ah, mas eu acho que esse daqui já é mais já é outras propostas aqui do já é já é outras propostas de como instalar e tudo mais. Se tu, se tu quiser ver, eh, que aqui, ó, a gente tem no hoje na de lead plugins, a gente tem só uma parte, só um um card, um card único que você não consegue ver como instala. Aí a ideia seria colocar um car já dizer como é que instala esse plugin aqui dentro do dentro do dentro, por exemplo, do harness aqui. E aqui colocar um componente único para instalar de vendo como como instalar cada coisa.

  
  

### **00:05:56**

  

**Manoel Jose De Freitas Neto:** E que seria como ficar no no coiso no no mobile, mas a gente não usa mobile, então tranquilo. E também colocar tipo um alertazinho de não conseguir carregar, não conseguir carregar uns agentes caso desse problema aqui.

**Rafael Leonardo:** Just

**Manoel Jose De Freitas Neto:** Mas tem fé que isso aqui só vai funcionar, só vai só vai dar certo, só vai aparecer em stage, né? Que ficar nada publicado é estranho,

**Rafael Leonardo:** em produção.

**Manoel Jose De Freitas Neto:** né?

**Rafael Leonardo:** Pois é. Pois é. Eh, pô, é, é, isso é essencialmente um problema histórico, porque a gente limita a quantidade de repos que Stagem pode ver para não bater a quantidade de de quests pro Git Hub que o Developer Hub pode fazer. Eh,

**Manoel Jose De Freitas Neto:** Entendi.

**Rafael Leonardo:** essa é a gambeta. Mas cara, eu acho que assim, 10 de 10 para para pros ajustes que você sugeriu.

**Manoel Jose De Freitas Neto:** É, eu eu só tô com com um certo problema aqui, velho, que assim tem 71 mudanças nesse nesse PR aqui.

  
  

### **00:06:58**

  

**Manoel Jose De Freitas Neto:** Você acha? Mas são é que são mudanças bem estruturais, sa tem o código do o código inteiro do do plugin aqui. Manja.

**Rafael Leonardo:** Aham.

**Manoel Jose De Freitas Neto:** Eh, que que você acha que que a gente faz aqui, bicho? a gente quebra esse esse PR, porque eu já criei outros PRs em cima desse que colocando essa esses catálogos, mas esse PR grandão aqui, ele tá meio que estando o o o plug o PR que quebra que que dá a base de tudo, saca?

**Rafael Leonardo:** Honestamente,

**Manoel Jose De Freitas Neto:** Hum.

**Rafael Leonardo:** eu acho que se você quebrar ou fazer um per único,

**Manoel Jose De Freitas Neto:** Угу.

**Rafael Leonardo:** a gente vai ter na prática o mesmo efeito que é um review rubber stampo foundation, porque eh boa parte doip desse plugin inclusive já tá com a com a e a factory de software development. Vocês são os principais contribuidores desse Code PF. Eh, cara, acho que é natural vocês escolherem eh como como eh eventualmente evoluir, a gente contribuindo de forma opinativa e tal, mas daí talvez muito mais no resultado do que na implementação em si.

  
  

### **00:08:16**

  

**Rafael Leonardo:** Eh, pô, eu até pretendo dar uma passada por cima no Code base para eventualmente fazer um review a gente eh com eh com coisas que eu consigo que eu costumo olhar e tal, mas eh p\*\*\*\*, eu não esperaria, sei lá, que mais pessoas do time tivessem a mesma abordagem. Então, eh se você se sente melhor quebrando esse PR, tudo bem, cara. Senão, só avisa que tá pronto e a gente segue aí.

**Manoel Jose De Freitas Neto:** Mas porque então vou fazer o seguinte, ó. Eu, ó, são um, eu acho que são uns 20 PRs a mais que eu coloquei aqui.

**Rafael Leonardo:** c\*\*\*\*\*\*. Ja.

**Manoel Jose De Freitas Neto:** É, não, porque eu coloquei um PR para cada mudança de sa porque já tava grande para caramba.

**Rafael Leonardo:** Ага.

**Manoel Jose De Freitas Neto:** Aí se eu botar tudo aqui vai ficar uns 300 arquivos aí. 300 acho que não, mas vai acho que uns 100 arquivos 100 e poucos. Eu vou já que a gente tá falando disso daqui é porque fica ruim até pra gente ficar visualizar, né?

  
  

### **00:09:18**

  

**Manoel Jose De Freitas Neto:** Porque até para visualizar em stage tá tá ruim de previ.

**Rafael Leonardo:** Total.

**Manoel Jose De Freitas Neto:** Eu vou pegar essas aqui, vou transformar num PR só. E aí eu mando, aí eu mando para você para você dar uma olhada e aí já mando pro pessoal aqui dar uma olhada. Vou mandar, mando para Aurélio também. E e é isso que eu já já foi já teve review para c\*\*\*\*\*\*. O também já já fez um review e tá toda essa toda essa labuta aqui de de terminar isso aqui para caramba.

**Rafael Leonardo:** É, não, cara, eu acho que é isso, assim, dificilmente alguém vai olhar o código no bit, porque, p\*\*\*\*, honestamente, assim, possivelmente você não olhou o código no bit. Eh, então, cara, eu acho que é isso e vida que segue.

**Manoel Jose De Freitas Neto:** É, não, e eu beleza, por mim tá tá tudo tranquilo. Eu passei, dei uma passada também olhando pro por tudo que nem você fez, que nem você falou e beleza, simbora. Que é muita, é realmente tipo muita coisa, bicho. É tipo muitos aques.

**Rafael Leonardo:** О, Já é,

**Manoel Jose De Freitas Neto:** Já é. Era isso falô.

**Rafael Leonardo:** demorou.

  
  

### **A transcrição foi encerrada após 00:10:44**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr