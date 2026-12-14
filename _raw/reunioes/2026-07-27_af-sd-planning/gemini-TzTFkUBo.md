# **ð Observações**  

 jul. 27, 2026

## **\<AF-SD\> Planning**

convidado [Evandro Chimatti de Camargo](mailto:evandro.camargo@creditas.com) [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Aleff Alves Porto](mailto:aleff.porto@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br)

Anexos [\<AF-SD\> Planning](https://calendar.google.com/calendar/event?eid=YzloNjZkcGk2c3FtNGI5bmM1Z2owYjlrNzFpNmFiOXA2MHBtYWI5ZzZoaTNpb3I2Y2dzNjZwMzY3MF8yMDI2MDcyN1QxMzMwMDBaIGRhbmllbC5nb25jYWx2ZXNAY3JlZGl0YXMuY29t) [Anotações do Gemini](https://docs.google.com/document/d/1Xn1P_wN1RbGhSTJPEl5SaWTbhQoQxHM2JeikozwyZAo/edit?usp=meet_tnfm_calendar)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1ZyScBVDXleTKMmnqcavgPtNP8vzUSxyoPqjTzTFkUBo/edit?usp=drive_web&tab=t.6238hy4glas6) 

  
  

### **Resumo**

Discussão focou na estratégia de ferramentas internas e automação, priorizando o desenvolvimento do projeto de revisão Qi.  
  
**Desenvolvimento de ferramentas internas**  
A adoção de soluções proprietárias, como o projeto Qi, visa substituir ferramentas externas pagas e aumentar a eficiência operacional. A estratégia de manutenção de código próprio permitirá maior controle tecnológico e autonomia.  
  
**Arquitetura e adoção estratégica**  
A implementação de uma arquitetura de 4 camadas busca reduzir a dependência de plataformas específicas. O consenso aponta que a adoção deve ocorrer via sugestão de valor, evitando imposições rígidas aos desenvolvedores.  
  
**Métricas e qualidade técnica**  
A análise identificou falhas na classificação automatizada de Pull Requests, gerando métricas distorcidas sobre bugs. Foi decidido investigar a lógica do plugin para corrigir a categorização e garantir precisão nos indicadores.

  
  

### **Próximas etapas**

  - \[Evandro Chimatti de Camargo\] Implementar Qi: Implementar e realizar deploy do serviço de code review interno chamado Qi no núcleo do cluster para viabilizar testes.
  - \[Evandro Chimatti de Camargo\] Configurar Grapile: Configurar a ferramenta Grapile em um repositório para testar sua funcionalidade e fluxo autônomo de revisão.
  - \[Aleff Alves Porto\] Integrar ferramentas: Integrar o uso do GCA e GitHub Copilot dentro do plugin para facilitar a comparação da assertividade dos apontamentos pelos times.
  - \[Daniel\] Acessar Supplier: Verificar o acesso ao sistema Supplier e iniciar o processo de configuração conforme solicitado.
  - \[Aleff Alves Porto\] Analisar Categorizacao PR: Investigar a regra de categorização de Pull Requests no Pull Request Analyzer para corrigir a identificação incorreta de bugs.
  - \[Evandro Chimatti de Camargo\] Criar Card Review: Adicionar uma tarefa no quadro de gestão para acompanhar a iniciativa de revisão autônoma de código.
  - \[Aleff Alves Porto\] Estudar Memoria Harness: Pesquisar soluções e trazer propostas concretas para a implementação da gestão de memória dentro do Harness.
  - \[Daniel\] Propor Backlog Harness: Desenvolver e apresentar sugestões de novas atividades e melhorias para a evolução do backlog do Harness.

  
  

### **Detalhes**

  - **Discussão inicial sobre o projeto Conecta**: Daniel Gonçalves e Evandro Chimatti de Camargo iniciaram a conversa tratando da conclusão bem-sucedida do projeto Conecta, destacando que a equipe de Leandro obteve um resultado positivo com a gamificação implementada ([00:00:07](https://docs.google.com/document/d/1ZyScBVDXleTKMmnqcavgPtNP8vzUSxyoPqjTzTFkUBo/edit?ouid=108913238464406425154#heading=h.83lzv3pmvk4q)).
  - **Avaliação da ferramenta Orca como alternativa ao Warden**: Daniel Gonçalves, Evandro Chimatti de Camargo e Aleff Alves Porto discutiram a possibilidade de substituir a ferramenta Warden pela Orca, focando em como construir funcionalidades sobre a Orca. A discussão girou em torno de manter a metodologia original ou adotar a opinião da própria Orca, com Aleff Alves Porto levantando dúvidas sobre o valor agregado e a complexidade de manter essa escolha ([00:01:41](https://docs.google.com/document/d/1ZyScBVDXleTKMmnqcavgPtNP8vzUSxyoPqjTzTFkUBo/edit?ouid=108913238464406425154#heading=h.li44xbe0gkwy)).
  - **Vantagens de IDEs multitarefa e integração com Git**: Aleff Alves Porto pontuou benefícios de ferramentas integradas ao ambiente de desenvolvimento (IDE), como a capacidade de visualizar alterações no Git, automação de Pull Requests (PRs) e configuração de prompts. Foi destacado que a ferramenta em análise permitiria que o desenvolvedor centralizasse diversas tarefas em um único ambiente, aproveitando recursos de multiagente e melhor visibilidade de consumo, embora houvesse preocupação sobre a manutenção de um "fork" (versão personalizada) da ferramenta ([00:04:30](https://docs.google.com/document/d/1ZyScBVDXleTKMmnqcavgPtNP8vzUSxyoPqjTzTFkUBo/edit?ouid=108913238464406425154#heading=h.dv1345xeck4a)).
  - **Estratégia de forking e manutenção de código**: Evandro Chimatti de Camargo defendeu que, com as atuais ferramentas de inteligência artificial, manter um "fork" de uma solução é um caminho viável e estratégico, visto que seria possível analisar e integrar atualizações do repositório original conforme necessário, tornando-se um ativo proprietário da empresa em vez de apenas depender de soluções externas ([00:07:12](https://docs.google.com/document/d/1ZyScBVDXleTKMmnqcavgPtNP8vzUSxyoPqjTzTFkUBo/edit?ouid=108913238464406425154#heading=h.qhdj6hvsf1vx)).
  - **Proposta de valor para desenvolvedores e integração com Cloud Code**: A discussão focou em como vender a adoção da ferramenta interna para os desenvolvedores da Creditas. Daniel Gonçalves e Aleff Alves Porto ponderaram que, embora o plugin atual seja vinculado ao Cloud Code, seria possível criar uma experiência que facilitasse o fluxo de trabalho, como atalhos para pipelines e automações, mantendo a ferramenta agnóstica a longo prazo ([00:09:45](https://docs.google.com/document/d/1ZyScBVDXleTKMmnqcavgPtNP8vzUSxyoPqjTzTFkUBo/edit?ouid=108913238464406425154#heading=h.ydq4sl9sg9bl)).
  - **Estratégia de adoção: sugestão versus obrigatoriedade**: Evandro Chimatti de Camargo levantou o dilema de atender tanto desenvolvedores que preferem o terminal quanto os que preferem interface gráfica (GUI). O grupo discutiu se a ferramenta deveria ser um padrão obrigatório ou uma sugestão. Daniel Gonçalves enfatizou que, para especialistas (principle/distinguished engineers), a imposição dificilmente funciona, sendo mais eficaz focar em oferecer uma solução superior que atraia esses usuários organicamente ([00:12:28](https://docs.google.com/document/d/1ZyScBVDXleTKMmnqcavgPtNP8vzUSxyoPqjTzTFkUBo/edit?ouid=108913238464406425154#heading=h.5y9mrt8w94ji)).
  - **Perspectiva da liderança sobre padronização de ferramentas**: O grupo analisou a visão da liderança executiva da Creditas. Daniel Gonçalves observou que não há uma política de imposição rígida, mas que entregar valor é o principal. O consenso foi de que, ao focar na sugestão de ferramentas eficientes, a empresa pode alcançar a padronização sem gerar fricção desnecessária com perfis de desenvolvedores mais sêniores ([00:15:29](https://docs.google.com/document/d/1ZyScBVDXleTKMmnqcavgPtNP8vzUSxyoPqjTzTFkUBo/edit?ouid=108913238464406425154#heading=h.tnejxrcn9329)).
  - **Desenvolvimento do projeto "Qi" para revisão de código**: Evandro Chimatti de Camargo apresentou o "Qi", um novo projeto de ferramenta de revisão de código, nomeado com base no conceito de força vital. O objetivo é construir uma solução interna inspirada no Code Rabbit, permitindo maior controle e potencial substituição de ferramentas pagas externas, com o esqueleto do projeto já em fase inicial de implantação ([00:18:17](https://docs.google.com/document/d/1ZyScBVDXleTKMmnqcavgPtNP8vzUSxyoPqjTzTFkUBo/edit?ouid=108913238464406425154#heading=h.ylr0hqtrgkyq)).
  - **Custos operacionais das licenças Code Rabbit e alternativas internas**: Foi discutida a viabilidade financeira, comparando o custo estimado de R$ 60.000 mensais do Code Rabbit com o modelo de precificação por token de uma ferramenta interna. Evandro Chimatti de Camargo estimou que, com modelos de linguagem otimizados, o custo por revisão seria significativamente menor, tornando o investimento em uma solução proprietária mais vantajoso em termos de eficiência de custos ([00:20:37](https://docs.google.com/document/d/1ZyScBVDXleTKMmnqcavgPtNP8vzUSxyoPqjTzTFkUBo/edit?ouid=108913238464406425154#heading=h.h0aqt6fzzjyx)).
  - **Arquitetura do Harness e abstração de provedores**: Daniel Gonçalves propôs uma estrutura de quatro camadas: modelo de linguagem, harness interno (provedor), harness externo (ferramentas como o "Qi") e a interface/cockpit (IDE). O grupo concordou que, embora a abstração total de provedores não seja o foco imediato para o terceiro e quarto trimestres, é um caminho importante para reduzir a dependência de plataformas específicas (vendor lock-in) ([00:25:16](https://docs.google.com/document/d/1ZyScBVDXleTKMmnqcavgPtNP8vzUSxyoPqjTzTFkUBo/edit?ouid=108913238464406425154#heading=h.xyoztnaipaj1)).
  - **Automação de testes e expansão para QA**: Aleff Alves Porto levantou a possibilidade de utilizar agentes inteligentes para a automação de testes e validação pós-esteira, um campo que ainda carece de automação eficiente. A ideia é explorar como facilitar o teste de endpoints e a criação de coleções de testes automaticamente após a abertura de um Pull Request ([00:29:59](https://docs.google.com/document/d/1ZyScBVDXleTKMmnqcavgPtNP8vzUSxyoPqjTzTFkUBo/edit?ouid=108913238464406425154#heading=h.h03zhpc71y4s)).
  - **Planejamento de implantação da ferramenta "Qi"**: Evandro Chimatti de Camargo detalhou que o objetivo é publicar o "Qi" como serviço em cluster, permitindo que repositórios utilizem a ferramenta via GitHub App. A meta é validar a integração nesta semana, dependendo apenas de trâmites de aprovação interna ([00:31:44](https://docs.google.com/document/d/1ZyScBVDXleTKMmnqcavgPtNP8vzUSxyoPqjTzTFkUBo/edit?ouid=108913238464406425154#heading=h.fmbxrkke8srj)).
  - **Estratégia de benchmark entre GCA e GitHub Copilot**: O grupo definiu que a prioridade desta semana é focar em revisão de código. A estratégia envolve utilizar o GCA e o Copilot para comparar a assertividade de cada um, ajudando a decidir quais ferramentas manter ou descontinuar enquanto a solução "Qi" é finalizada ([00:34:39](https://docs.google.com/document/d/1ZyScBVDXleTKMmnqcavgPtNP8vzUSxyoPqjTzTFkUBo/edit?ouid=108913238464406425154#heading=h.c8j3ag7bbdp7)) ([00:40:33](https://docs.google.com/document/d/1ZyScBVDXleTKMmnqcavgPtNP8vzUSxyoPqjTzTFkUBo/edit?ouid=108913238464406425154#heading=h.m0iug2hdqxz)).
  - **Automação de fluxos de revisão e comentários**: Aleff Alves Porto e Evandro Chimatti de Camargo discutiram a implementação de comandos de revisão automática ("autofixer") no plugin, visando reduzir o esforço manual de incorporar comentários do bot nas PRs. A meta é que a ferramenta não apenas comente, mas auxilie na correção do código ([00:36:57](https://docs.google.com/document/d/1ZyScBVDXleTKMmnqcavgPtNP8vzUSxyoPqjTzTFkUBo/edit?ouid=108913238464406425154#heading=h.peb2loi1pk8j)).
  - **Organização do repositório principal e práticas de commit**: Evandro Chimatti de Camargo mencionou a limpeza dos repositórios e a adesão aos fluxos recomendados pelo Developer Hub, reforçando que o projeto "Qi" está sendo estruturado de forma a seguir as boas práticas de Pull Requests e merge para a branch principal ([00:39:22](https://docs.google.com/document/d/1ZyScBVDXleTKMmnqcavgPtNP8vzUSxyoPqjTzTFkUBo/edit?ouid=108913238464406425154#heading=h.2j70gqbwavgn)).
  - **Avaliação de novas ferramentas de automação como Grapile**: Aleff Alves Porto sugeriu o uso do Grapile como alternativa para testes e possível automação de fluxos. No entanto, Evandro Chimatti de Camargo pontuou que o processo de homologação dessa ferramenta pode ser lento (uma a duas semanas), tornando o foco no projeto interno "Qi" uma prioridade mais imediata ([00:43:47](https://docs.google.com/document/d/1ZyScBVDXleTKMmnqcavgPtNP8vzUSxyoPqjTzTFkUBo/edit?ouid=108913238464406425154#heading=h.1m3utwd846cz)).
  - **Gestão de memória para agentes de desenvolvimento**: O grupo discutiu a importância da gestão de memória para melhorar a precisão dos agentes. Evandro Chimatti de Camargo explicou que o objetivo é criar uma forma de persistir memórias de projetos entre sessões, evitando que o agente precise escanear toda a base de código repetidamente, o que economizaria tokens e reduziria taxas de erro ([00:50:26](https://docs.google.com/document/d/1ZyScBVDXleTKMmnqcavgPtNP8vzUSxyoPqjTzTFkUBo/edit?ouid=108913238464406425154#heading=h.xw6pf94gorck)).
  - **Análise da taxa de falhas em mudanças (Change Failure Rate)**: Daniel Gonçalves levantou uma preocupação sobre o aumento da taxa de falhas (Change Failure Rate) após a implementação de ferramentas de IA, notando que o volume de bugs etiquetados cresceu. Evandro Chimatti de Camargo concluiu que esse aumento é um efeito esperado da automação, que permite identificar e registrar mais bugs, mas que a implementação de quality gates e revisão automática (como o "Qi") é essencial para controlar esse indicador ([00:54:44](https://docs.google.com/document/d/1ZyScBVDXleTKMmnqcavgPtNP8vzUSxyoPqjTzTFkUBo/edit?ouid=108913238464406425154#heading=h.4qeliit578o0)).
  - **Classificação Incorreta de Pull Requests pelo Harness**: Aleff Alves Porto aponta que a ferramenta de análise de IA tem alterado rótulos de Pull Requests (PRs), como substituir "AI assisted" por "AI generated", além de realizar classificações incorretas de categorias ([00:59:17](https://docs.google.com/document/d/1ZyScBVDXleTKMmnqcavgPtNP8vzUSxyoPqjTzTFkUBo/edit?ouid=108913238464406425154#heading=h.n40mm0ns2p3z)). Daniel Gonçalves observa que essa imprecisão gera uma falsa impressão de que a Acreditas está realizando mais correções de bugs do que implementação de funcionalidades, com uma taxa de 28% de PRs marcados erroneamente como bug. Foi esclarecido que o painel exibe a taxa de adoção da IA próxima a 90%, enquanto a métrica da direita reflete o percentual de PRs classificados como bug ([01:00:25](https://docs.google.com/document/d/1ZyScBVDXleTKMmnqcavgPtNP8vzUSxyoPqjTzTFkUBo/edit?ouid=108913238464406425154#heading=h.8bk3rzhr7zzd)). Daniel Gonçalves sugere que o problema reside na análise limitada ao link do Jira sem a verificação do conteúdo, enquanto Aleff Alves Porto destaca que o plugin do Harness pode estar sobrescrevendo manualmente as etiquetas definidas pelos desenvolvedores. Como encaminhamento, Aleff Alves Porto investigará a lógica do plugin para entender os critérios de categorização e buscar uma solução para o funcionamento do sistema ([00:59:17](https://docs.google.com/document/d/1ZyScBVDXleTKMmnqcavgPtNP8vzUSxyoPqjTzTFkUBo/edit?ouid=108913238464406425154#heading=h.n40mm0ns2p3z)) ([01:02:00](https://docs.google.com/document/d/1ZyScBVDXleTKMmnqcavgPtNP8vzUSxyoPqjTzTFkUBo/edit?ouid=108913238464406425154#heading=h.vh7ipz9ji4hr)).
  - **Criação de Tarefas para a Iniciativa de Revisão Autônoma**: O grupo discute a organização do trabalho para o aprimoramento da revisão autônoma. Evandro Chimatti de Camargo propõe a criação de uma tarefa específica no quadro de gestão para acompanhar a iniciativa, abrangendo a integração e o desenvolvimento necessário na PR. Daniel Gonçalves e Aleff Alves Porto concordam com a necessidade dessa tarefa, e Aleff Alves Porto assume o compromisso de estudar o problema e apresentar propostas concretas para o grupo no dia seguinte ([01:03:21](https://docs.google.com/document/d/1ZyScBVDXleTKMmnqcavgPtNP8vzUSxyoPqjTzTFkUBo/edit?ouid=108913238464406425154#heading=h.lasc9o2j9jms)).
  - **Evolução e Expansão do Backlog do Harness**: Daniel Gonçalves questiona a possibilidade de expandir o escopo da ferramenta Harness para incluir outras personas, como profissionais de ciência de dados e engenharia de confiabilidade de banco de dados (DBRE). A equipe discute formas de inferir mais métricas a partir das etiquetas de "AI assisted" e "AI generated", bem como a utilização de backtesting para validar melhorias ao comparar a criação de tarefas antes e depois das intervenções. Os participantes concluem que, embora o backlog de possíveis melhorias seja extenso, o desafio principal consiste em priorizar as ações que agregarão maior valor ao projeto ([01:05:09](https://docs.google.com/document/d/1ZyScBVDXleTKMmnqcavgPtNP8vzUSxyoPqjTzTFkUBo/edit?ouid=108913238464406425154#heading=h.qic15hgs4t4q)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=56h-rxf1sTVi3S6-z9BQDxIXOAIIigIgABgFCA&detailid=standard&screenshot=false&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 27, 2026

## **\<AF-SD\> Planning - Transcrição**

### **00:00:07**

  

**Daniel Gonçalves:** Aí,

**Evandro Chimatti de Camargo:** E aí, meu jovem, mudou de cenário

**Daniel Gonçalves:** certo.

**Evandro Chimatti de Camargo:** hoje?

**Daniel Gonçalves:** É, hoje eu tô na casa dos meus pais aqui. H, inclusive acabei mudando um pouco para meia hora paraa frente,

**Evandro Chimatti de Camargo:** Justo.

**Daniel Gonçalves:** porque hoje é aniversário da minha mãe. Aí o almoço ali estendeu um pouco.

**Evandro Chimatti de Camargo:** Pode crer.

**Daniel Gonçalves:** E por aí, como é que estão as coisas?

**Evandro Chimatti de Camargo:** Ah, tudo bem. Correria, mas estamos bem.

**Daniel Gonçalves:** Deu, deu tudo certo lá no

**Evandro Chimatti de Camargo:** Deu,

**Daniel Gonçalves:** conecta.

**Evandro Chimatti de Camargo:** deu. O Leandro detonou lá. Pessoal adorou a a o a gamificação que fez lá.

**Daniel Gonçalves:** Hum. E aí?

**Aleff Alves Porto:** Opa.

**Daniel Gonçalves:** Tudo

**Aleff Alves Porto:** Sim.

**Daniel Gonçalves:** certo,

**Aleff Alves Porto:** Bom, vocês estão aí?

**Evandro Chimatti de Camargo:** E aí, meu caro jovem?

**Daniel Gonçalves:** tranquilo.

**Evandro Chimatti de Camargo:** Segundástico.

**Aleff Alves Porto:** Segundou.

**Daniel Gonçalves:** E aí, como é que estamos?

  
  

### **00:01:41**

  

**Daniel Gonçalves:** Eh, eu peguei lá um pouco da prédio que vocês conversaram sobre, né, eh, do par que vocês fizeram na cesta. Eh,

**Evandro Chimatti de Camargo:** Ja.

**Daniel Gonçalves:** o o Ale comentou de daquela outra ferramenta ali também hoje cedo, né? Eh, acho que vale a gente trocar uma ideia para entender, tipo, onde queremos chegar aí, né? seja com a orca ou com o Arden ou com alguma outra coisa, né? Tipo, eh, queria mais pegar a percepção de vocês aí, que que vocês trocaram de

**Evandro Chimatti de Camargo:** Cara,

**Daniel Gonçalves:** ideia.

**Evandro Chimatti de Camargo:** eh, a gente não chegou a falar muito depois de sexta-feira sobre isso ainda, mas assim, olhando num primeiro momento, Pelo que o AF falou, eu não vejo problema de trocar o que é o Warden hoje pelo Orca e a gente construir em cima do Orc.

**Aleff Alves Porto:** Eh,

**Evandro Chimatti de Camargo:** A ideia continua sendo a mesma.

**Daniel Gonçalves:** M.

**Aleff Alves Porto:** um, eh, a minha dúvida principal eh o que nós agregaríamos no orca, né, que, tipo assim, eu vou compartilhar aqui, compartilhar tela Yeah.

**Evandro Chimatti de Camargo:** Bom,

**Aleff Alves Porto:** aqui.

**Evandro Chimatti de Camargo:** o primeiro que ele tem a a forma maneira opinionada dele de orquestrar processo, né?

  
  

### **00:03:06**

  

**Aleff Alves Porto:** Sim.

**Evandro Chimatti de Camargo:** A gente tinha escolhido por você ali, o spec kit,

**Aleff Alves Porto:** Certo.

**Evandro Chimatti de Camargo:** eu não tenho certeza se o usa specit, então então ou a gente pode sobrescrever isso e e aí tem duas coisas, né?

**Aleff Alves Porto:** Não.

**Evandro Chimatti de Camargo:** Pode, talvez,

**Daniel Gonçalves:** Что?

**Evandro Chimatti de Camargo:** se não tiver ainda, escrever aquela interface de plugin que a gente tava comentando lá pro pro Hermes, mas fazer isso em cima do Orca e poder substituir de acordo com a necessidade, demanda, à vontade nossa, essa eh a metodologia do ORCA com a nossa via plugin, ou a gente simplesmente substituir isso dentro do próprio ARCA, ou se a gente entender que o ARCA fez melhor do que a gente, Hum. meio que a gente joga tudo fora e e adota o orca, mas não sei se vale a pena a terceira opção.

**Daniel Gonçalves:** É um ponto que eu eh não consegui estressar muito sobre o né, ler sobre ele hoje quando compartilhou lá. Eh, a impressão que dá é que ele é interessante para, tipo, se o dev for se tiver multitarefa, né, implementando mais de uma coisa, não necessariamente ao mesmo tempo, mas lidando com várias tarefas ali em paralelo e tal.

  
  

### **00:04:30**

  

**Daniel Gonçalves:** Eh, tipo, eu entendi certo ou ele tem outras eh outros valores aí que a gente poderia incorporar?

**Aleff Alves Porto:** é um ponto na minha visão, seria esse eh o outro ponto também de, tipo assim, eh de não ficar só no terminal, que eu acho que o que agrega para mim às vezes tá na IDE, abrir o terminal da IDE e usar IDE, é que, por exemplo, aqui eu faço, eu fiz alguma coisa aqui e eu quero, sei lá, ver o que foi gerado no Git e isso não tem no terminal, sabe? Tipo,

**Daniel Gonçalves:** M.

**Aleff Alves Porto:** por exemplo, aqui eu gero uma spec, beleza? Eu já tô aqui dentro, eu venho, olho a spec. Então, esse era um ganho que eu que eu acredito que a IDE tenha, beleza, eu posso abrir o terminal dentro da IDE, mas a gente conseguiria ganhar isso e extrair meio que o fluxo do spec kit mesmo aqui dentro. Só que essa IDE ela é multiprovider. Aí é um ponto que ela já existe aqui. Então se um dia a gente quiser trocar, não acho que seja o foco. Agora ela ela já recebe. Ela tem um um ponto bom de tesca aqui que, pô, achei muito f\*\*\*.

  
  

### **00:06:00**

  

**Aleff Alves Porto:** que, por exemplo, os os fluxos que eu já tô, os projetos que eu já já trabalho aqui, ela já me dá, por exemplo, perrs que estão abertos. Eh, eu consigo automatizar algumas coisas aqui, tipo, pô, para tal repositório, eh, você pode toda, toda manhã você avalia o PR desses repositórios. Eu consigo configurar um prompt aqui. Acho que o cloud, o cloud, o cowork faz isso também, mas eu falo mais pro dev que ele vai ficar talvez dentro só dessa ferramenta. Então, tem algumas funções funçõezinhas aqui que eu achei achei legal e e a parte também do multiagente, né, que aqui eu posso abrir vários vários terminais em vários projetos aqui e eu tô visualizando tudo aqui dentro. Tem também o consumo aqui que já fica bem bem legal aqui, mas isso já é puxado do cloud, não é do nosso token token me. E aí o o ponto tipo que a gente poderia adicionar, mas aí eu aí que vem tipo a gente fazer um forque, a galera tá jogando funcionalidade aqui. Aí eu não sei o quanto que é complexo a gente mexer nessa ferramenta e aí a comunidade

**Evandro Chimatti de Camargo:** Olha

**Aleff Alves Porto:** mexer também, sabe?

  
  

### **00:07:12**

  

**Aleff Alves Porto:** Aí, tipo, o que a gente vai ganhar aqui? Será que vai compensar esse esses merges de de comunidade e tal? Então, esse é o meu contra, sabe, de querer puxar algo para cá.

**Evandro Chimatti de Camargo:** aí, quero mesmo Uma coisa que caiu com a Efredo ali, eu acho que assim, com as ferramentas de A, é muito mais trivial a gente manter um fork, analisar o que a gente quer importar do offstream,

**Aleff Alves Porto:** Угуm.

**Evandro Chimatti de Camargo:** se tiver algo relevante, e integrar isso na nossa própria versão do negócio. Se a gente não tivesse tarefis, fosse uma conversa que a gente tivesse tendo em 2019, eu jamais sugeriria da gente manter um fork.

**Aleff Alves Porto:** Tipo vocês, só nós, né? Tipo, a gente a gente tem um auxílio muito bom, né? para para fazer isso.

**Evandro Chimatti de Camargo:** É, ainda que fosse um time de 10 pessoas, eu não sugeriria, porque assim, 10 pessoas podiam trabalhar em outra coisa que não vai agregar tanto valor e é mais fácil a gente

**Aleff Alves Porto:** อ

**Evandro Chimatti de Camargo:** fazer um puxadinho do que manter um forque inteiro. Já aqui eu acho que n cenário que estamos, pelo menos ainda no token inverso, acho que a gente pode aproveitar bastante surfar e ter um um produto interno nosso baseado nesse orc, até porque em dado momento pode ser que a gente nem precise e nem faça sentido mais acompanhar o

  
  

### **00:08:33**

  

**Evandro Chimatti de Camargo:** upstream, vai ser nosso personalizado pra gente e tchau e bção. E é o tipo de coisa que a gente pode levar no num sumit, alguma coisa também. E e é um case de

**Aleff Alves Porto:** Entendi.

**Evandro Chimatti de Camargo:** sucesso.

**Aleff Alves Porto:** Sì.

**Evandro Chimatti de Camargo:** tá mutado.

**Daniel Gonçalves:** Vai que inclusive, né?

**Aleff Alves Porto:** que tem a função mobile também funciona bem. Ah, aí a o

**Evandro Chimatti de Camargo:** um relate de terceiro ou ele faz to? Como é que ele faz?

**Aleff Alves Porto:** mobile eu não cheguei pro fundo. Tem, a gente tem que baixar um APK aqui e meio que é um meio que é uma sobreposição aqui de dessa ferramenta. Tipo, eu não consigo usar as duas ao mesmo tempo.

**Evandro Chimatti de Camargo:** Hum.

**Aleff Alves Porto:** Acho que é ele ele meio que usa Electron aqui,

**Evandro Chimatti de Camargo:** Tá.

**Aleff Alves Porto:** sabe?

**Evandro Chimatti de Camargo:** Electron. Isso aqui não era R. Nossa,

**Aleff Alves Porto:** M.

**Evandro Chimatti de Camargo:** Tcript. Hum. Entende?

  
  

### **00:09:45**

  

**Evandro Chimatti de Camargo:** Entendi.

**Daniel Gonçalves:** É que eu fico pensando, tipo,

**Evandro Chimatti de Camargo:** M.

**Daniel Gonçalves:** se a gente investe nesse ponto, é que vocês comentaram alguns benefícios que eu acho que com certeza são válidos. Eu fico pensando é como que a gente vende a ideia, né? Tipá, por que que a gente quer insistir do dev usar o work aqui, tipo, usar esse, tipo, ele vai ser a carcaça, a interface ali do nosso armes, tipo, a gente vai construir coisas em cima dele, eh, porque aí a gente aí vira um produto, né, pra gente pensar em o que que a gente precisa ali em cima dele para melhorar a rotina do dev aqui da Creditos, por exemplo, né?

**Aleff Alves Porto:** Sim. É, aí o ponto, eu tenho um ponto também que, por exemplo,

**Daniel Gonçalves:** Угу.

**Aleff Alves Porto:** o plugin hoje é pro cloud code, eh, não que a gente vai mudar de provider agora, mas ele ele é uma hoje a ferramenta tá dentro do tá é feita pro cloud code, né, não para uma ideia, tipo, então a gente vai a gente consegue colocar alguns atalhos aqui. Acho que seria válido. Acho válido,

**Daniel Gonçalves:** Vou ficar gnóstico,

**Aleff Alves Porto:** mas a gente ainda tá é é meio é meio que

  
  

### **00:11:04**

  

**Daniel Gonçalves:** né?

**Aleff Alves Porto:** tipo aqui você vai entrar dentro do cloud code, tipo, a gente consegue fazer uma experiência aqui na IDE, mas que já leva pro cloud code terminal e tal. E e até bem bem bem isso mesmo,

**Evandro Chimatti de Camargo:** M.

**Aleff Alves Porto:** que ele já dá meio que tipo, por exemplo, vamos criar um workflow novo aí, por exemplo, você já pode escolher o agente aqui, eu tava testando com outros. Aí você pode escolher o cloud, pode ir pelo open aí a gente pode colocar, sei lá, tipo aí talvez mexer no na experiência aqui, pô, tem uma tesque para, sei lá, vou tem o link do gira. Talvez aqui nesse enter aqui já tem essa opção de do fluxo que já já puxa o cloud code de uma vez com executando a pipeline. Pode ser uma ideia. Aí eu falo do que o que a gente pode agregar mais, né, da ferramenta. Ou a gente pode falar, galera, a gente tá usando o Orca e tá dando uma experiência legal,

**Evandro Chimatti de Camargo:** É,

**Aleff Alves Porto:** né? Não

**Evandro Chimatti de Camargo:** porque assim Se a gente tem dois caminhos, um a gente verticaliza, que nem a gente comentou, ou a gente adota ferramentas que a gente suporta e cada um usa o

  
  

### **00:12:28**

  

**Aleff Alves Porto:** sei.

**Evandro Chimatti de Camargo:** seu. O primeiro caminho é mais difícil, mas é onde a gente vai ter mais benefícios, entre aspas. E aí tem duas questões, cara. Eh, e também se a gente vai querer chegar aí para isso ou não. A gente tem dois perfis de usuário. Aquele cara que eh nasceu no terminal e não sai dele por nada, Zanon, Aurélio, Rafa, Ing e outras pessoas. E aquela pessoa que tanto faz ou prefere a interface gráfica. O OrCA é interface gráfica, certo? Não tem um Tifi. Eu tava testando o fim de semana e eu gostei. Eu acho que vale a pena levar paraa frente também o o Herder, que é uma interface de de Cali,

**Aleff Alves Porto:** Mhm.

**Evandro Chimatti de Camargo:** que é basicamente isso aqui, só que um pouco mais cru, mas dá para fazer bastante coisa escrito em Rust. Aí meu questionamento, se a gente quiser atender os dois públicos e ter um padrão, acreditas que a gente pode eventualmente, não no momento, mas eventualmente, eh, recomendar barra exigir que as pessoas usem como ferramenta oficial da creditas, eh, a gente teria que atender os dois públicos, senão, cara, a gente só vai conseguir arranjar problema ou atender a galera mais júnior ali que tá começando ou que não faz questão de ter acesso ao terminal, porque aquele público mais senior nunca vai usar a ferramenta porque sempre

  
  

### **00:13:53**

  

**Aleff Alves Porto:** O

**Evandro Chimatti de Camargo:** vai fazer do seu próprio jeito no terminal e não necessariamente ser um problema. Mas a pergunta que a gente tem que fazer aqui se e responder em quórum é a gente quer transformar isso num padrão da acreditas de fato ou numa sugestão para quem não sabe o que fazer?

**Daniel Gonçalves:** É, eu vejo mais como uma sugestão para quem não sabe o que fazer. Eh, porque honestamente a galera que é especialista, principal, eh, distinguish, a gente não vai conseguir domar essa galera. Tipo, por mais que a gente tenta ser em positivo, o eles vão tem o método de trabalho, tipo deles, né? Então, eh, e para eles funciona bem. Então, tipo, ah, por que que você tá me fazendo ir para um caminho que eu vou dar mais volta? Per Não é nem que vai dar mais volta, tipo, a galera não é a ver essa mudança, né? Então, eh, eu acho que não é tão impositivo assim, mas é claro que se a gente fizer algo bom e seja bom o suficiente, que essa galera passe a migrar, né? Tipo, ol, pô, isso aqui tá muito mais mais legal do que é o método que eu conheço ali de trabalho. Então, eh, tipo, acho que não é a dor que a gente precisa resolver.

  
  

### **00:15:29**

  

**Daniel Gonçalves:** A dor é o deve que não é de vanguarda, que a gente precisa atacar, sabe?

**Evandro Chimatti de Camargo:** Entendi. Eh, de um ponto de vista técnico na onde estamos, concordo plenamente com você, mas a questão é, e a liderança, qual a visão dele sobre isso? que até agora, eh, das reuniões que a gente teve e tal, por exemplo, vou citar um nome, o Massuk, que é muito mais na pegada do Impositivo, e o Aurélio é quem hoje tá defendendo ainda e segurando a bola de, cara, é uma sugestão, desde que você entregue, a gente não vai exigir que você use. Eu já vi as dois os dois tipos de situação acontecerem numa empresa. Aí minha dúvida é a galera executiva/diretoria/

**Daniel Gonçalves:** Eu

**Evandro Chimatti de Camargo:** essa galera aí vai querer seguir nessa linha de sugestão versus imposição ou a ideia deles no longo prazo é diferente?

**Daniel Gonçalves:** tenho visto no em agendas, tipo, o forcano é desse sugestivo, não quer trazer em positivo.

**Evandro Chimatti de Camargo:** Tá?

**Daniel Gonçalves:** É, eu vejo que o Mazuk tem essa visão mesmo, mas eu não vejo a acreditando, tipo, ah, tem que usar essa ferramenta, tem que escrever dessa forma, mas é claro que tem esse ponto, né?

  
  

### **00:16:52**

  

**Daniel Gonçalves:** Tipo, se você tá fazendo diferente, entregando, beleza. Agora, se você tá fazendo diferente e atrasando e não não fazendo, aí eles vão chegar com essa outra visão. Então, usa isso aqui, tá? Eh, eu acho que pra gente é um discurso bom, sabe? Porque tira um pouco a pressão de eh pressão assim, né? Tipo, a gente não ter que fazer implementar algo para principles e distinctions usarem,

**Evandro Chimatti de Camargo:** Так.

**Daniel Gonçalves:** mas a gente faz de uma forma que eh eventualmente eles podem ver valor também, sabe? Então, eh, eu acho que a gente pode vir mais nessa proposição mesmo de, eh, de sugestão. E eu acho que no fim das contas eles vão achar bom também, sabe?

**Evandro Chimatti de Camargo:** Entendi. Bom, então assim, embora eu veja como uma boa ideia a verticalização, eu deixar ele em segundo plano no momento. Yeah. que a gente começou a discutir na sexta-feira, eu e o e o Alof ali, até uma cobrança que tava vindo de Tid as ferramentas de review. A gente começou a butstrapar a ideia de um projeto que a gente eu dei o nome e o AL aceitou chamado Xi, tá?

  
  

### **00:18:17**

  

**Aleff Alves Porto:** s\*\*\*.

**Evandro Chimatti de Camargo:** Aqui é é o nome chinês, n as duas letras.

**Daniel Gonçalves:** O quê?

**Evandro Chimatti de Camargo:** Por quê?

**Daniel Gonçalves:** do Dragon

**Evandro Chimatti de Camargo:** Então é que em japonês é força vital,

**Daniel Gonçalves:** Ball.

**Evandro Chimatti de Camargo:** que é o mesmo qui que todo mundo ouvi falar quando assistiu o Dragon Ball. Eh, e é uma é uma palavra de duas letras, Qi. Não é difícil de lembrar, não é difícil de digitar, não é nada. Eh, isso e pelo significado, eu falei: "Ah, pode ser que seja um nome de ferramenta legal", tal e tem uma historinha por trás e tá, tá, tá. E aí, beleza? Foi esse nome. E aí de sexta-feira às 6 horas da tarde até agora a pouco, inclui no sábado e domingo, eu tava montando o o esqueleto da coisa e eu estou a alguns metros de fazer o deploy no no núcleo da do serviço pra gente rodar a aplicação no git. Aí a ideia do uso do fluxo de uso ia ser parecido com o que é o code rapt ou ou o que chama copilot, tanto de eh review por ativa quanto você poder invocar o bote ali, pedir uma reeview, consertar os os pontos acompanimentos, etc.

  
  

### **00:19:24**

  

**Evandro Chimatti de Camargo:** E no fim do dia, se você olhar bem a ideia de como foi, como que a gente idealizou e começou a construir isso, a gente tá essencialmente fazendo code rapt da Creditos, tá? E aí vale a pena ver se prestou ou não, se vai sair um resultado que presta. E se sai um resultado que presta, talvez a gente nem feche no longo prazo com Code Web. Só faç uma uma comparação benchmark ali entre essa solução nossa e o Code Rapt. Também houve inspiração forte daquele eh Creditas e agent do do Aurélio. E talvez a gente use os três meses de Code Rabbit para calibrar a nossa ferramenta e dizer tchau pro Code Rabbit.

**Daniel Gonçalves:** É, tipo, pra gente chipar o que a gente aprender deles ali, né? E eu acho que é o caminho, tá? Porque eh o Forcano ali,

**Evandro Chimatti de Camargo:** Basicamente,

**Daniel Gonçalves:** por exemplo, ele, por mais que você tenha dado as explicações, não parece que ele comprou ideia de que não é uma ferramenta cara. O, se a gente for dar licença do Code Rabbit para geral.

**Evandro Chimatti de Camargo:** eu não disse que não é uma ferramenta cara, eu disse que no fim das contas ela não vai sair tão cara.

  
  

### **00:20:37**

  

**Daniel Gonçalves:** Sim.

**Evandro Chimatti de Camargo:** Mais me justo.

**Daniel Gonçalves:** É, é, mas é o que eu quis dizer assim que eh por mais que

**Evandro Chimatti de Camargo:** Eu entendi. Eu entendi que ele ainda acha que táado.

**Daniel Gonçalves:** é é aí, tipo, se a gente vier com essa alternativa,

**Evandro Chimatti de Camargo:** É.

**Daniel Gonçalves:** tipo, ó, fizemos uma parada aqui, eh, pode ser que ele compre mais a ideia do que pagar licenças ali.

**Evandro Chimatti de Camargo:** É, até porque se a gente fosse se fazer o entre aspas o jeito certo que apagar para todo mundo, todo mundo poder conseguir usar sem restrição.

**Daniel Gonçalves:** Угуm.

**Evandro Chimatti de Camargo:** Ah, e nessa ferramenta vai ter um eh um binário de CLI que o pessoal consegue usar igual o Code Rapt, acabou sendo um um efeito colateral do projeto. Eh, estaria custando pra gente na faixa de R$ 60.000 por mês ou Code Rapit. Então, assim, nada, nada é R$ 60.000 que a gente pode gastar em token. A média por review aqui na nos testes que a tava fazendo com bad rock usando os modelos antigos do clód que o eh não

  
  

### **00:21:35**

  

**Aleff Alves Porto:** Oed rock tá

**Evandro Chimatti de Camargo:** tava isso tava dando mais ou menos 70 centavos de dólar dó por

**Aleff Alves Porto:** disponível.

**Evandro Chimatti de Camargo:** review.

**Aleff Alves Porto:** Não, bom

**Evandro Chimatti de Camargo:** É,

**Aleff Alves Porto:** ruim.

**Evandro Chimatti de Camargo:** então e ainda dá para melhorar porque dá para usar modelo mais barato, entendeu? Então assim, 50 centavos, dó 2 dó por review, eu acho que tá tá razoável, bem melhor do

**Daniel Gonçalves:** É, a gente faz

**Aleff Alves Porto:** É, aí eu acho que tipo assim, aí é um produto nosso, tipo, aí a empresa toda deveria usar, tipo, passando ali do da prototipação ali,

**Daniel Gonçalves:** Ah, com certeza.

**Aleff Alves Porto:** né?

**Daniel Gonçalves:** Até porque, tipo, a gente tiraria essas outras licenças, inclusive do do Gemini, do Bitcup Pilot. Eh,

**Aleff Alves Porto:** อ

**Daniel Gonçalves:** porque se a gente for ver, claro que a gente não tem que fazer esse cálculo agora, mas por mês, acreditas, ela tem, tá, cerca de 2.000 deploys por mês. Eh, não sei quantos revisões de código cada deploy desse em média custa, né? Mas, eh, não me parece um valor alto, né?

  
  

### **00:22:56**

  

**Evandro Chimatti de Camargo:** Tá, ainda que você jogue aí 10 revisões por cada uma dessas entregas no mês vai

**Daniel Gonçalves:** S.

**Evandro Chimatti de Camargo:** dar vai dar 20.000, vai dar o dobro preço do Capit, considerando que cada um custe dó para uma média aceitar.

**Daniel Gonçalves:** Hum. É,

**Evandro Chimatti de Camargo:** Hum.

**Daniel Gonçalves:** mas na verdade é a licença do Code Rabbit full, né?

**Evandro Chimatti de Camargo:** Então, mas aí que tá 2900 800 a gente paga a licença do Code Rit para todo mundo e eles cobram, na verdade o que eles, a maneira que eles precificam é minutos. Então, cada minutos não é execuções,

**Daniel Gonçalves:** M.

**Evandro Chimatti de Camargo:** cada licença, cada devem 10 execuções por hora nesse valor vezes o número de licenças. Ou seja, o Alef pode fazer 10 reviews de código, eu posso fazer 10, você pode fazer 10 por hora.

**Daniel Gonçalves:** M.

**Evandro Chimatti de Camargo:** Enquanto que a gente tá comparando isso com essa precificação no produto que a gente tá criando, que vai depender de provedor de terceiro, que não tem como a gente baratear muito mais que isso, porque é API pricing.

  
  

### **00:23:58**

  

**Evandro Chimatti de Camargo:** No. que nessa volometria vai dar paraa gente o dobro do pr code rapt por mês. Aí depende se a gente realmente tá usando nessa volumetria,

**Aleff Alves Porto:** M.

**Evandro Chimatti de Camargo:** se a gente tem essa volumetria no mês ou se esses deploys não exatamente correspondem a revisões de código que a gente tá fazendo.

**Daniel Gonçalves:** Mm.

**Evandro Chimatti de Camargo:** E esses 2000 são 2000 com sucesso ou são 2000 tentativas?

**Daniel Gonçalves:** É sim. Não, esse aqui são deploys, deploys, né?

**Evandro Chimatti de Camargo:** Depois, depó. Tá.

**Daniel Gonçalves:** Eh, mas assim,

**Evandro Chimatti de Camargo:** Caramba.

**Daniel Gonçalves:** essas validações, se vai para code rapt ou na solução interna, eu acho que depois que a gente validar que os dois são ótimos, aí a gente decide, sabe? É mais a gente ter isso no radar mesmo. Eh, eu queria só posso pegar a tela rapidinha,

**Aleff Alves Porto:** Pode

**Daniel Gonçalves:** mostrar um eh ignorem esses HTMLs da do Fable, mas é de um estudo que eu tô fazendo. Acho que só para mostrar uma visão, pra gente pensar eh estrategicamente da factory aqui, né?

  
  

### **00:25:16**

  

**Daniel Gonçalves:** Eh, acho que a gente pode até discutir se tá certo esses conceitos aqui que que eu tava trazendo,

**Evandro Chimatti de Camargo:** Оп.

**Daniel Gonçalves:** mas eh dentro do Harn, né? Aí tem quatro camadas aqui, uma que é o modelo LN mesmo, se é Cloud, GPT, enfim, eh, modelos ali, Llo. Eh, aí tem o harness interno, que aí, tipo, atualmente acreditas assina pros dev antropic, né? Então, é, eh, a forma de escrever código ali é em cima desse vendor, né, e tal. Eh, existe o harness externo, que eu acho que é o que a gente tem feito atualmente, que é colocar grill, colocar os trailers. Eh, a gente tá colocando esse ferramental de code review em cima, seja code rapt ou alguma outra ferramenta, eh, o padrão de escrita de histórias e tal. Eu acho que a gente até então a gente tem trabalhado em cima desse harness externo que de novo não vamos nos ater os títulos. especificamente, mas é me parece ser um pouco coerente assim, só para separar os conceitos. E tem uma outra externa que aí eu acho que entra o Orca, entra o o Arden e Afins,

**Evandro Chimatti de Camargo:** Угу.

**Daniel Gonçalves:** que é um esse cockpit, né, que é essa eh a interface ali pra gente implementar código e afins.

  
  

### **00:26:48**

  

**Daniel Gonçalves:** Eh, aí me parece, né, tipo, se a gente for para esse caminho, a gente vai expandir um pouco a nossa atuação, tipo, a gente vai trabalhar além do Harn Yes. externo aqui e a gente também trabalhar nessa nesse cockpit aí. Eventualmente esse cara aqui a gente conseguiria deixar agnóstico a ponto de poder selecionar um modelo. Seria isso que você falou ali no início, tipo modelo provider.

**Evandro Chimatti de Camargo:** Providero.

**Daniel Gonçalves:** Então esse essas duas camadas internas elas podem ser eventualmente trocadas conforme demanda.

**Evandro Chimatti de Camargo:** Iso.

**Daniel Gonçalves:** Entendi. Ah, então eu acho ótima a ideia da gente trabalhar em

**Aleff Alves Porto:** É,

**Daniel Gonçalves:** cima.

**Aleff Alves Porto:** aí eu tava tentando fazer um teste aqui, tipo do, por exemplo, o plugin hoje ele ele roda só em um cloud code. Eu vou tentar deixar ele pelo menos rodando no open code, só como teste aqui, porque aí já fica meio que o nosso harness externo, a gente começar não deixar ele vinculado demais ao cloud code, sabe? Aí, aí entra o outro ponto, tá? Tipo, da do fork.

**Evandro Chimatti de Camargo:** Sì.

**Aleff Alves Porto:** Eu acho que a ferramenta é muito boa, tem os os pró e os contras, mas é nesse sentido, talvez não é o objetivo agora, tá, de desvinculado ao cloud, mas a gente faz muita gambiarrinha ali para esse plugin funcionar.

  
  

### **00:28:25**

  

**Aleff Alves Porto:** Então, tipo assim, ah, tem que rodar um o plugin roda um script na máquina, eh, ele fica tipo uns script lá para ele para ele pro fluxo ir até o final. E isso não vai funcionar tipo no Open Code, tipo o o Cloud Code tem sistema de Hook, por exemplo, no Herm, se for outro outro agente que for usado é diferente. Então, e isso é um, isso é um ponto assim que não sei se a gente deve preocupar agora, mas o, o, o harness externo ali, aquela camada, ela tá muito preso ainda, tá?

**Evandro Chimatti de Camargo:** Ja.

**Daniel Gonçalves:** É, eu assim não acho que o foco nosso no momento é trazer, deixar isso tudo agnóstico, sabe? Eh, claro que a gente já pode prestar atenção nisso,

**Aleff Alves Porto:** M.

**Daniel Gonçalves:** mas não é o o objetivo assim Q3, Q4, saber. A gente pode começar a abstrair alguns pontos e eventualmente a gente eh lá na frente isso pode virar uma uma meta, mas não é tanto no momento assim, sabe? Mas é legal que a gente já começa a ter abertura para isso. Vai diminuindo um pouco o lockzinho.

**Aleff Alves Porto:** É uma ideia que eu tive, ideia assim, um pensamento que eu tive que eu pesquisei, mas vi que não tem nada muito difundido ainda.

  
  

### **00:29:59**

  

**Aleff Alves Porto:** Yeah. que é agentes de que há mesmo, que ainda é um ponto que eu acho que o review e o teste aí para mim são os dois pontos que travam,

**Evandro Chimatti de Camargo:** M.

**Aleff Alves Porto:** que ainda não estão tão automatizados por agentes. E aí, bom, pô, a gente já tá tocando essa parte do review. Eu acho que pós o review ainda tem a parte de teste

**Daniel Gonçalves:** Угуm.

**Aleff Alves Porto:** que vamos pô, a gente vai fazer isso, vai em mergear para stage, pô. E aí o dev vai ter que que ir lá testar ou que seja, vai confiar em teste de integração e tal, mas talvez futuramente começa a olhar para essa camada também.

**Daniel Gonçalves:** Não. Beleza. Eh, tá aí.

**Aleff Alves Porto:** Так.

**Daniel Gonçalves:** O que que a gente pode focar essa semana? Eh, esse ponto, ô Evandro, que você comentou que a gente poderia até eventualmente substituir o Code Rabit, a gente já, tipo, para aquele backlog de alto fim, eu até mandei lá no canal um dia, tipo, claro que eles têm que detalhar melhor ali, mas para esse fluxo se a gente poderia já experimentar uma implementação

**Evandro Chimatti de Camargo:** Eh, é que assim, eu tô, vamos vamos separar isso.

  
  

### **00:31:44**

  

**Evandro Chimatti de Camargo:** Coloquei quatro etapas de implementação desde SLI para um workflow para daí

**Daniel Gonçalves:** São

**Evandro Chimatti de Camargo:** a gente falar de MAEP. Essa última etapa é eu consegui publicar esse carinha como serviço ou no workers ou no cluster, tanto faz. Ah, mas provavelmente vai ser no cluster, no núcleo. Para isso poder ser instalado, vi uma GitHub App, para daí os repositórios conseguirem utilizar sem ter que necessariamente implementar ou incluir o workflow do SH dentro das suas, né, dos repositórios. Uma vez isso configurado, já tenho umas duas PR de projeto nosso aqui para testar, para fazer o a integração. Validei a integração, tá pelo mim minimamente respondendo, tá pronto pra gente começar a testar no nascoba, entendeu? Eu acho que entre hoje e quarta-feira, assim, estourando, dependendo se acontecer alguma coisa muito catastrófica ou se eu encontrar algum blocker ali para fazer o deploy. E agora tem questão de aprovação com Aurélio ali e tudo mais. Vou ver como que vai ser isso.

**Daniel Gonçalves:** Agora ele tá de férias.

**Evandro Chimatti de Camargo:** Aprovação com anon.

  
  

### **00:32:50**

  

**Evandro Chimatti de Camargo:** Então, lembrado. Aí em teoria a gente já consegue testar essa semana. M.

**Daniel Gonçalves:** Uhum. Pessoal lá de Infosc agora a bola tá com eles, né, da questão do Code Rabbit ali. Eh, ainda não não tem não responderam ali.

**Evandro Chimatti de Camargo:** Sì.

**Daniel Gonçalves:** Eh, tá. Eh, abrir aqui o nosso board, que esse é o ponto ainda, né? A gente ainda não tem como testar um um fluxo autônomo, né?

**Evandro Chimatti de Camargo:** Ainda não, mas tá quase.

**Daniel Gonçalves:** Será que valeria então a gente insistir essa semana com essa questão do Orca ou vocês acham que seria mais válido da gente focar?

**Evandro Chimatti de Camargo:** Foca na code review. Enquanto eu tô terminando isso aqui, dá pra gente estressar e começar a ensinar os times a usar o o

**Daniel Gonçalves:** Eh,

**Evandro Chimatti de Camargo:** GCA e o Git Copilot para já pegar a temperatura do quanto eles conseguem ajudar e ser útil. Aí assim que liberar o code rap a gente coloca isso no BMK também e depois já joga o X junto.

  
  

### **00:34:39**

  

**Daniel Gonçalves:** code review do fala

**Evandro Chimatti de Camargo:** É o GCA, por mais que ele só faça review, ele não corrija nada. eh, pelo menos ver como é que tá a assertividade das os apontamentos dele,

**Daniel Gonçalves:** Uhum.

**Evandro Chimatti de Camargo:** porque se tiver bom, talvez a gente considere usar modelos da Google para review, que hoje eu não tô considerando isso,

**Daniel Gonçalves:** Uhum.

**Evandro Chimatti de Camargo:** né?

**Daniel Gonçalves:** Aí como é que a gente validaria? Tipo pergunta ou a gente consegue ter alguma certividade?

**Evandro Chimatti de Camargo:** É tipo assim, a gente pegar os caras de teste lá, o que tá pendente agora e mandar o pessoal usar o copilot e o GCA. e comparar o output dos dois. Se nos próximos, nessa semana a gente chega no fim da semana e falar: "Olha, no geral GCA é melhor, olha, no geral Bitub é melhor". a gente já mata um dos dois para isso nem ir pra próxima etapa enquanto a gente espera o Code Rapt. Se o Code Rapt liberar essa semana, a gente já joga os três na salada e o pessoal faz review com os três. Eu sei que vai ser um um barulho do c\*\*\*\*\*\* nas PR lá com uma luz de comentário, mas a ideia é pegar o output de cada um e ver qual que vai dar o melhor menor taxa de retrabalho, menor taxa de erro, menor taxa de falto positivo para e não deixa passar nada importante para daí a gente, né?

  
  

### **00:35:54**

  

**Evandro Chimatti de Camargo:** falar, "Pô, não vou mais gastar com isso aqui." Já pode desligar o huber, pode desligar o GCA ou vai manter o code rabbit pra gente fazer só a comparação com X literalmente destilar o processo

**Aleff Alves Porto:** Você

**Evandro Chimatti de Camargo:** deles. É isso. Então acho que para essa semana focar no code review mesmo, dá pra gente fazer as duas coisas e deixa o Orca e o e o e o Harness pra gente fala semana que vem.

**Aleff Alves Porto:** acha que eu consigo te ajudar em algo,

**Daniel Gonçalves:** Não.

**Evandro Chimatti de Camargo:** Eu acho que hoje,

**Aleff Alves Porto:** Evandro?

**Evandro Chimatti de Camargo:** segunda-feira, você consegue ajudar mais com aquela parada do GCA e Pilot, por integrar isso dentro do plugin para fazer o pessoal usar.

**Aleff Alves Porto:** do plugin. Ah,

**Daniel Gonçalves:** Mas é porque,

**Aleff Alves Porto:** tá.

**Daniel Gonçalves:** tipo, para essa galera que tá com a licença do GCA, por exemplo, sempre quando sai um PR, o GCA tá revisando automático, né? Já tá funcionando.

**Evandro Chimatti de Camargo:** Ah, é verdade, tem só 20 anos. esquecido disso.

  
  

### **00:36:57**

  

**Evandro Chimatti de Camargo:** Eh, quando eles abrem já já tá já tá fazendo o comentário, mas faz o comentário, ele faz os apontamentos e daí em teoria tem que corrigir. Então, como lidar com isso é um é um ponto em aberto. se a gente vai ter um comando dentro do do plugin para pegar os comentários do GCA, implementar ou se o pessoal vai fazer isso na mão, se o pessoal vai usar o GID repilot para fazer a implementação do da correção do GCA, como que a gente vai fazer a comparação das saídas do G Repilot pro GCA? A gente vai coletar tudo e fazer uma análise depois? Não sei. Isso aí acho que um segundo cérebro pensando em como fazer isso seria bom.

**Aleff Alves Porto:** Tipo, o nosso review, ele vai ser reviewer autofix, tipo

**Evandro Chimatti de Camargo:** Idealmente, porque senão quebra o fluxo do autônomo, né? Tipo, ah, beleza, o bote joga review lá na na PR e fica lá até alguém ir lá falar:

**Aleff Alves Porto:** Угуm.

**Evandro Chimatti de Camargo:** "Olha, tem um acompontamento". E aí pega aquilo lá, pede pro Cláudio fazer o pull da PR, aí você vai lá, corrige, manda o push.

  
  

### **00:38:03**

  

**Evandro Chimatti de Camargo:** Ainda é manual, né?

**Aleff Alves Porto:** É, no no no plugin eu já coloquei um comando lá para fazer tipo um auto reviewer, sabe? Que aí ele varre os comentários e tal. Eu tentei colocar isso como autônomo, só que não funcionou bem não. Tipo assim, eu consegui fazer um teste,

**Evandro Chimatti de Camargo:** M.

**Aleff Alves Porto:** mas eu fiz duas tarefinhas aqui e meio que ele só ele só fala tipo per aberto, rode o o comando tal para revisar os comentários. Mas assim, já que a gente vai ter o reviewer autofixer, né, então acho que eu não vou preocupar com isso não. Mas já tem um um comando lá que já faz esse merge dos comentários, fecha os comentários. Yeah.

**Evandro Chimatti de Camargo:** Yeah.

**Aleff Alves Porto:** Eu tô vendo o o projeto aqui você subiu mais foi as documentações, né,

**Evandro Chimatti de Camargo:** Eh,

**Aleff Alves Porto:** por enquanto pro GitHub.

**Evandro Chimatti de Camargo:** deixa eu ver que não me lembro. Ah, tem aqui tem uma por request que eu não teoria não posso mais dar push na master.

**Aleff Alves Porto:** Ah, tá boa. Você não pode mais

  
  

### **00:39:22**

  

**Evandro Chimatti de Camargo:** Até posso.

**Aleff Alves Porto:** não.

**Evandro Chimatti de Camargo:** É, não, assim, até posso, no entanto, porém, todavia,

**Aleff Alves Porto:** Não é o

**Evandro Chimatti de Camargo:** eu não quero desrespeitar os grandes deuses do developer hub,

**Aleff Alves Porto:** recomendado.

**Evandro Chimatti de Camargo:** então eu mandei na na por request, porque isso aí é o boiler plate, né? Eu criei o repositório agora lá pelo fluxo novo do developer hubi coisas na na PR merge para para main, que agora é main também,

**Aleff Alves Porto:** Certo.

**Evandro Chimatti de Camargo:** não é master. E é isso.

**Aleff Alves Porto:** É, eu não sei se eu vou ser útil dentro desse repole ainda, sabe?

**Evandro Chimatti de Camargo:** É, eu tenho que minimamente subir o que tá funcionando aqui. Só tem que resolver as m\*\*\*\*\*

**Aleff Alves Porto:** Угуm.

**Evandro Chimatti de Camargo:** que deu na na Pine. E aí a gente pode começar a forcar e fazer o trampalo. E aí faz uma cinco. Finish it off like the last track an album.

  
  

### **00:40:33**

  

**Daniel Gonçalves:** É, eu tô na dúvida sobre esse do code review aí. Eh, eu entendi onde que a gente tá travado, mas eh a essa galera, tipo, são 20 licenças do GCA, né? O GitHub Copilot é é para todo

**Evandro Chimatti de Camargo:** Por enquanto todo mundo tem

**Daniel Gonçalves:** mundo.

**Evandro Chimatti de Camargo:** acesso.

**Daniel Gonçalves:** É porque

**Evandro Chimatti de Camargo:** Ao final desse mês, é a partir do mês que vem.

**Daniel Gonçalves:** eu

**Evandro Chimatti de Camargo:** Não tenho certeza como vai ficar as licenças ou pro rata disso, mas no momento todo mundo tem acesso.

**Daniel Gonçalves:** é porque eu não sei se a galera do GCA, por exemplo, tá fazendo review com os dois, sabe, para ter essa base de comparação igual você sugeriu de tipo, ah, eh, a mesma pessoa tá usando os dois para review e vai comparar, vai comparar assertividade. ou se a gente deveria usar pessoas diferentes. O essas 20 pessoas estão revisando com GCA e a gente vai ver a assertividade. Outras 20 tô usando copilot e a gente vai ver a assertividade dessas outras 20, sabe? De forma separada a invés de ser a mesma pessoa usando as duas ferramentas.

**Evandro Chimatti de Camargo:** Aqui tá. Ne.

  
  

### **00:41:59**

  

**Evandro Chimatti de Camargo:** É, fica difícil, né? Porque não tem não tem grupo controle, porque você tem a mesma pessoa usando as duas ferramentas, pelo menos você tem uma percepção do mesmo ponto de vista do uso das duas ferramentas. São duas pessoas diferentes, você não sabe qual é essa a opinião delas, que a gente pode focar nas 20 que já tem o GCA e aí tem o GCI e o Gitop. Eu

**Daniel Gonçalves:** Uhum. Porque parte estava automático para elas também, não, né? Igual tal

**Evandro Chimatti de Camargo:** não sei. Automático para tudo.

**Daniel Gonçalves:** GCA.

**Evandro Chimatti de Camargo:** Quem tem acesso para ver isso é o Rafael. Eu não

**Aleff Alves Porto:** É, o problema é também é isso,

**Evandro Chimatti de Camargo:** tenho.

**Aleff Alves Porto:** esses acessos do Git ali, né? Tipo, não dá nem

**Evandro Chimatti de Camargo:** É,

**Daniel Gonçalves:** J não tá

**Evandro Chimatti de Camargo:** eu tô com o Hor do GitHub na ORG, mas não na Enterprise.

**Aleff Alves Porto:** para

**Evandro Chimatti de Camargo:** Hubar tá configurado na Enterprise.

**Aleff Alves Porto:** Eu

**Evandro Chimatti de Camargo:** Eu travei.

  
  

### **00:43:47**

  

**Evandro Chimatti de Camargo:** Tá tudo certo.

**Aleff Alves Porto:** tenho eh quando Você colocou o code rabbit,

**Evandro Chimatti de Camargo:** Hum.

**Aleff Alves Porto:** Evandro,

**Evandro Chimatti de Camargo:** Hum.

**Aleff Alves Porto:** eh, no trial, eh, foi muito custoso,

**Evandro Chimatti de Camargo:** Não, não TV.

**Aleff Alves Porto:** não tem custo.

**Evandro Chimatti de Camargo:** Eh

**Aleff Alves Porto:** Tipo, tem esse cara aqui, ó, que eu já tinha visto, que é o grapile, que ele meio que compete lá com o Code Ravit. Se a gente colocasse ele e eu acho que ele dá para tipo configurar ele para para tipo se autocorrigir ali pra gente talvez testar o fluxo autônomo ali.

**Evandro Chimatti de Camargo:** Hum. É a mesma pegada, então, né? Só tem que configurar tudo ali, fazer a mesma coisa que eu fiz no Code Rapt.

**Aleff Alves Porto:** É que eu tentei configurar para um repositório, só que eu não configo. M.

**Evandro Chimatti de Camargo:** É, tem que fazer a a instalação da app lá. Provavelmente chegou eh chegou a solicitação lá pro do GitHub. Hã, OK. Tá, eu consigo dar uma olhada para você para instalar.

  
  

### **00:45:19**

  

**Evandro Chimatti de Camargo:** Daí se você quiser, mas você quer fazer um try igual a gente fez com Cavit nso

**Aleff Alves Porto:** É, no caso, tipo assim, Ã,

**Evandro Chimatti de Camargo:** aqui.

**Aleff Alves Porto:** sei lá, qual, tipo, pensar aqui em pegar uma tarefa e aí ver como que funcionaria só desse autoaprove aí vai ser.

**Evandro Chimatti de Camargo:** Tá bom. Eu vou vou ver de configurar isso aqui depois, mas na verdade tem um detalhe. É, a gente tem que homologar essa grapti

**Aleff Alves Porto:** Ah,

**Evandro Chimatti de Camargo:** primeiro.

**Aleff Alves Porto:** então acho que vai vai ser mais custoso do que liberar o o que?

**Evandro Chimatti de Camargo:** É, vai demorar mais com certeza porque vai pelo menos uma semana ou duas.

**Aleff Alves Porto:** Ah, então esquece.

**Evandro Chimatti de Camargo:** Ah, é uma é assim é uma possibilidade até porque, né, se que for mais barato que o Code Ravit e for mais barato do que a gente ter a solução caseira,

**Daniel Gonçalves:** 30 por city,

**Aleff Alves Porto:** Ja.

**Daniel Gonçalves:** né? 50

**Evandro Chimatti de Camargo:** é que é o que o Code Rabit cobra também no

**Daniel Gonçalves:** créditos.

**Evandro Chimatti de Camargo:** no entry level ali, só que aparentemente Ente, aparentemente a gente consegue usar mais eh por menos

  
  

### **00:46:34**

  

**Daniel Gonçalves:** Eu

**Evandro Chimatti de Camargo:** o preço para metade do custo. Aí tem que dar uma olhadinha. Você tem acesso no supplier, Dan?

**Daniel Gonçalves:** acho que eu tenho, mas tenho corado. Tem

**Evandro Chimatti de Camargo:** Tá,

**Daniel Gonçalves:** certeza?

**Evandro Chimatti de Camargo:** porque você tivesse, você vai falar para você, se você puder começar o processo lá, eu agradeço. Tô cansado de preencher aqui dos formulários. Hum. Bom, é isso, pessoal.

**Daniel Gonçalves:** Então, tô na dúvida se é isso, porque eu não sei se a gente tá com um plano pra semana toda.

**Aleff Alves Porto:** É, eu tô meio aqui.

**Daniel Gonçalves:** Ehs

**Evandro Chimatti de Camargo:** อ

**Daniel Gonçalves:** t notícia alguma da galera ali de upstream, galera de produto? Вот. de design lá, aquelas frentes que estão

**Evandro Chimatti de Camargo:** Hum. Não sei.

**Daniel Gonçalves:** começando

**Evandro Chimatti de Camargo:** Acho que eu eu não tenho

**Aleff Alves Porto:** também não. É, eu posso, não sei se é nosso objetivo,

**Daniel Gonçalves:** F.

**Aleff Alves Porto:** eu posso tentar prototipar alguma coisa aqui de para ajuda ajudar testes após a esteira rodar.

  
  

### **00:48:38**

  

**Aleff Alves Porto:** Deixa eu começar a tentar olhar o que que o mercado tá fazendo. Test atend.

**Daniel Gonçalves:** lá no staging que você tá

**Aleff Alves Porto:** Isso, tipo, sei lá, tipo, com um PR, ã, tem uma inteligência que ele já, tipo, facilite o caminho de quem tá abrindo aquele PR ali para testar, sei lá, ou tipo, ah, é um end point, vai gerar uma collection, sei lá, se olha o data do Dog, vê o trace, se quais evidências ele teria, tipo, eu não acho que não acho que tenha um ganho muito autônomo, não sabe, mas eu acho que é mais uma skill ali que pode ajudar.

**Daniel Gonçalves:** Ah, é uma é interessante, mas eu acho que pra gente ir nesse cara, a gente precisava destravar o pelo menos a revisão do PR autônomo, sabe? Eh, eu tô na dúvida se a gente não tem muito o que fazer enquanto esse essa ferramenta que o Evandro comentou eh ter disponível. Se a gente olha eh pensando aqui, o que que a gente pode explorar, tá? Eh, se a gente olha para essa camada, né, do Harnes externo, tipo, a gente, será que a gente não tem uma ideia do que de mais coisas que a gente poderia fazer para aprimorar eh o nosso harness que já existe, tipo, a gente colocou o grill, será que a gente tá

  
  

### **00:50:26**

  

**Aleff Alves Porto:** É, o que o pessoal tá falando aí é sobre o graphfi, né? Não cheguei dar uma olhada,

**Evandro Chimatti de Camargo:** Uhum. É, mas aí isso já entra em problema de gestão de memória, que daí é uma das coisas que a gente tá que a gente pode resolver usando uma ferramenta que a gente tava falando de fazer depois, tá? Só se a gente fizer o seguinte, ô, ô, Dani. Um foca no na questão da automação de review e o outro foca no desenvolvimento da ferramenta do de experiência do do dev.

**Daniel Gonçalves:** que seria o que a gente quer trabalhar.

**Evandro Chimatti de Camargo:** É tanto de continuar aprofundando e estudando o Orca, quanto experimentar, por exemplo, integrar essas coisas como gestão de memória dentro do Harnis. eh portar as nossas configurações de plugin para dentro de um do Orca, por exemplo, e assim por

**Daniel Gonçalves:** Gestão de memória.

**Evandro Chimatti de Camargo:** diante.

**Daniel Gonçalves:** aquela memória transversal lá que entra a gente

**Evandro Chimatti de Camargo:** Não necessariamente,

**Daniel Gonçalves:** fizer

**Evandro Chimatti de Camargo:** mas sim, porque diferente da daquela proposta de memória transversal para agentes de conversação que o Felipe trouxe, que a aplicação que ele trouxe ele era mais voltada para isso, era questão de você poder guardar e persistir memórias de projetos para retrieval entre sessões.

  
  

### **00:52:00**

  

**Evandro Chimatti de Camargo:** Então, por exemplo, sei lá, implementei aqui o o botãozinho da jararaco na no serviço de personature nova do serviço e o agente vai conseguir, por exemplo, resgatar o fato de que foi implementado um botãozinho da jaraca duas semanas atrás, sem ter que escanear a código, a base de código inteira ou como que a gente gosta que o botãozinho seja feito, entendeu? que qual que é o design system que ser utilizado sem isso ter que ser carregado toda vez um arquivo, mas no fim do dia a memória acaba sendo como um tipo de arquivo, um banco de dados que eu acho que nos postos mais recentes o pessoal trouxe ali até de usar o Colite com extensão de vedor que é o FS5. H, então assim, em questão de gestão de memória e expansão desse tipo de de tópico nas ferramentas que a gente usa, tem muita coisa para fazer, porque a gente não tem praticamente nada pronto. Tudo que eu tenho, que eu uso aqui, é feito na mão e foi feito para mim, de mim e para mim mesma. Eu não tenho nem como exportar isso aqui para falar para alguém, ó, usa desse jeito que que vai ficar bom.

  
  

### **00:53:03**

  

**Evandro Chimatti de Camargo:** Então, a gente não tem padrão para isso ainda, nem sugestão.

**Daniel Gonçalves:** E é algo que a gente teria bastante ganho se a gente implementasse no harness, acredito.

**Evandro Chimatti de Camargo:** Sim, especialmente se em algum nível, em alguma capacidade a gente conseguisse centralizar a a gestão dessas memórias. por exemplo, criar meio que um um datalake, mas não um datalake, né? Uma uma base de vetorial com memórias aí que pudesse ser consultada e fosse vinculada a repositórios, por exemplo, que é similar ao tipo de aprendizado que o Code Rapt faz para review, mas falando na no desenvolvimento, mas construir isso já é um assim um p\*\*\* de um projeto por si só. Então eu eu me reteria a gestão de memória das sessões dentro do ambiente do devo.

**Aleff Alves Porto:** Ah.

**Daniel Gonçalves:** Entendi. E fala, se a gente olha para aquelas aqueles indicadores que a gente tinha discutido anteriormente, né, de work, rate, eh, time e afins, para a implementação dessa memória,

**Evandro Chimatti de Camargo:** Eu

**Daniel Gonçalves:** a gente tem ganhos nisso. A gente é memória seria ganhos de consumo de token.

**Aleff Alves Porto:** M.

  
  

### **00:54:44**

  

**Evandro Chimatti de Camargo:** acho que diminui a taxa de alucinação e de a gente ter retrabalho para eh especialmente na parte de revisão. Eventualmente a tendência isso é a melhorar um pouco a qualidade sem a gente ter que implementar um processo.

**Daniel Gonçalves:** tem um ponto Eh, eu acho que esse é um ponto que a gente pode olhar. Tem um outro que aí eu não sei se a gente tem tanta capacidade aqui, porque acho que no fim das contas é lá no P request analyzer que isso tá acontecendo. Mas depois que a gente que acreditas passou a utilizar

**Evandro Chimatti de Camargo:** M.

**Daniel Gonçalves:** mais o harness para codar, e essa métrica, o change failure rate, ela aumentou, né? Tipo, historicamente aqui tava em eh 20%, 22 e tal, e agora depois do Harlins foi para 27, é o vermelhinho, 26. Esse mês tá em 28. Eh, aquele ponto que a gente até tinha falado disso numa trad o cloud code, ele escreve uma PR, né, um commit ali. Eh, aí com base no prompt nosso, né, como que a gente pede ali para ele implementar, aí ele vai e põe um título na PR. E a partir do que que tá escrito na PR, eu acho que por repetia, né?

  
  

### **00:56:30**

  

**Daniel Gonçalves:** Se é um kind bug, se é um kind feature. Eh, então assim, tá acontecendo, na minha visão, um falso positivo de que a gente tá implementando mais com Harness e a gente tá implementando mais bug. Eh, não me parece que é verdade, mas tá tendo esse cenário, sabe? É, eu acho que é mais a forma com que às vezes o a gente escreve o prompt ali para escrever código que lá na frente a categoria vai do tipo bug. Eh, vocês veem algum alguma forma a gente aqui na factory de corrigir isso ou tipo, é isso mesmo e não tem muito o que fazer?

**Evandro Chimatti de Camargo:** O aumento do CFR é um problema que eu que foi previsto lá em fevereiro. Então assim,

**Daniel Gonçalves:** M.

**Evandro Chimatti de Camargo:** o único jeito de diminuir isso, talvez é aumentando o custo do processo, que é mais processo de revisão, eh, é o sentido contrário de gestão e eficiência de tokens, tá? que é uma pegada mais do que o Aurélio fez, por exemplo, e a gente gastar mais tempo e mais token e mais força com review e review adversarial de todos os pontos feitos e tudo mais e colocar, por exemplo, quality gate, revisão automática, ter o shi, ter o code rap rodando, porque eu imagino que esse CFR tá medindo essas falhas no deploy, que é entre o PR e o Merd, né?

  
  

### **00:58:11**

  

**Daniel Gonçalves:** Na verdade, o CFR ele tá aqui até tá um pouco errado, na verdade. Tipo,

**Evandro Chimatti de Camargo:** Hum.

**Daniel Gonçalves:** é R do tipo bugs,

**Evandro Chimatti de Camargo:** Ah,

**Daniel Gonçalves:** tipo,

**Evandro Chimatti de Camargo:** tá. Tá.

**Daniel Gonçalves:** é com a tag

**Aleff Alves Porto:** uma tag bug, né?

**Evandro Chimatti de Camargo:** Então, na verdade,

**Daniel Gonçalves:** bug.

**Evandro Chimatti de Camargo:** esquece tudo que eu falei. Eh, eu acho que isso aqui tá positivamente relacionado com com a iniciativa da I.

**Daniel Gonçalves:** Uhum.

**Evandro Chimatti de Camargo:** A gente tem mais bug que a gente tá resolvendo mais bug.

**Daniel Gonçalves:** É, eu acho que pode falar

**Aleff Alves Porto:** para pode falar.

**Evandro Chimatti de Camargo:** M.

**Aleff Alves Porto:** Eh, teve uma Maria chamou aqui, eu acho que o Dani, o Dani já tinha me mostrado um PR também que rolou isso, tipo, do PR lá, a gente manda tag planet. Única única instrução que o plugin tem é tipo se tem link do Gira, ele vai mandar a tag plan Planet. Só que aí foi lá o robozinho,

**Evandro Chimatti de Camargo:** Mhm.

**Aleff Alves Porto:** ele avaliou alguma coisa e aí manda a EA assisted também.

  
  

### **00:59:17**

  

**Aleff Alves Porto:** Aí ele avaliou alguma coisa, ele removeu a AI assisted e colocou uma AI generated, tipo uma uma assim, sabe? E essa essa não foi de bug, mas eu lembro que o que o Dani me mandou uma que foi de bug. E aí, tipo, tem que entender o qual é a regra lá do do porquest analy? Tipo, eu eu não sei, para mim ele olhava tipo o o nome da do do PR, tipo, se vem feit, beleza, se vem bug, se vem fix. Para mim el melhorava isso, mas não é Ele olha o link do

**Evandro Chimatti de Camargo:** De hora o link da Yeah. tira,

**Aleff Alves Porto:** gira.

**Evandro Chimatti de Camargo:** se eu não me engano. Quem eu acho que sim,

**Aleff Alves Porto:** Ah,

**Daniel Gonçalves:** Ele era a categoria do

**Aleff Alves Porto:** então

**Evandro Chimatti de Camargo:** mas só duas pessoas podem confirmar,

**Daniel Gonçalves:** giro.

**Evandro Chimatti de Camargo:** galera. Três. O Aurélio e o Rafa ou lê o código, porque eu não fiz isso. Tem que dar uma olhada lá.

**Aleff Alves Porto:** posso dar uma olhada.

  
  

### **01:00:25**

  

**Daniel Gonçalves:** Porque esse é um ponto, sabe? se a raiz do tipo bug tiver aqui no Hness ou se, enfim, a gente conseguir corrigir isso de alguma forma, porque tá dando uma falsa impressão de que eh a gente tá a gente não, né, a Acreditas tá mais implementando correção de bug do que fit e não não mais, né, tipo a taxa aqui de 28%. Parece que depois que a gente experimentou IA tá tendo mais pers do tipo bug,

**Aleff Alves Porto:** Eu

**Daniel Gonçalves:** mas não não acho que é a verdade, sabe? Acho que é alguma coisa tá categorizando alguns PRs incorretamente como bug deveria ser feito.

**Aleff Alves Porto:** eu não entendi a diferença dessa escala aí, que tipo na esquerda tá 100%, na outra tá 30,

**Daniel Gonçalves:** É, essa esse dash ficou ruim,

**Aleff Alves Porto:** tipo,

**Daniel Gonçalves:** mas eh o da esquerda é a adoção de a percentual de

**Aleff Alves Porto:** tá.

**Daniel Gonçalves:** PRs com adoção de A tá perto de 90%.

**Aleff Alves Porto:** Ah, tá,

**Daniel Gonçalves:** Mas aí da direita é o desse percentual quantos por centos são do tipo

**Evandro Chimatti de Camargo:** M.

**Aleff Alves Porto:** entendi.

**Daniel Gonçalves:** bug?

**Aleff Alves Porto:** Entendi.

**Daniel Gonçalves:** Eu

**Aleff Alves Porto:** É, se for co vou vou dar uma analisada, mas se for coisa na tarefa aí,

  
  

### **01:02:00**

  

**Daniel Gonçalves:** acho que não tá pegando a tarefa porque os exemplos que eu vi ali, que de pessoal que me mandou também, eh, o a ISU e do Gira não era bug, era outra coisa. E eu acho que só vê o link, acho que não vê o conteúdo do link, sabe?

**Aleff Alves Porto:** Toma.

**Daniel Gonçalves:** Talvez o nosso harness a gente poderia olhar para pro tipo da IS para garantir, ó, isso aqui é uma feature, isso aqui é um bug, isso aqui é M.

**Aleff Alves Porto:** Eh, eu não sei. Eu acho que como é o PR que muda todas as tags, né, a regra fica lá, né? Ele ele sobrepõe o que a gente pô, né? A gente põe no harness que é bug, PR olhar que não é, ele vai remover e vai pôr o que ele achar lá que tem que pôr. Então, tipo, a gente tem que entender a regra e talvez a correção seja no PRA mesmo.

**Daniel Gonçalves:** Ja. Yeah. Se for lá, a gente pode propor também, né? Abrir uma PR lá, pedir aprovação.

**Aleff Alves Porto:** Uhum.

**Daniel Gonçalves:** É um ponto pra gente olhar aí.

**Aleff Alves Porto:** Beleza. Então fica tipo da gente tentar melhorar a memória aí do do

**Daniel Gonçalves:** Eu

**Aleff Alves Porto:** harness do do plugin.

  
  

### **01:03:21**

  

**Aleff Alves Porto:** M.

**Daniel Gonçalves:** acho que sim, mas aí eu vocês preferem a gente fazer algum refine específico dessa desse tema? Porque eu honestamente eu não sei o que que eu proporia. Acho que eu vocês tiverem alguma sugestão de atividade de cards

**Evandro Chimatti de Camargo:** Hum. Pronto. A gente tem um card para acompanhar a iniciativa do da review autônoma.

**Daniel Gonçalves:** acompanhar. fala da pegar as respostas surveys e

**Evandro Chimatti de Camargo:** Não, não, eu digo tarefa mesmo no board para eh para fazer

**Daniel Gonçalves:** afins.

**Evandro Chimatti de Camargo:** eh ah referente à tarefa de fazer o X e tal, aquela integração toda ali na PR ou a gente não

**Daniel Gonçalves:** Ah, eu acho,

**Evandro Chimatti de Camargo:** criou,

**Daniel Gonçalves:** eu acho que não.

**Aleff Alves Porto:** Não.

**Daniel Gonçalves:** Acho que não

**Evandro Chimatti de Camargo:** tá? Então é mais uma coisa que eu posso criar aqui.

**Daniel Gonçalves:** tem.

**Evandro Chimatti de Camargo:** Os notinhas do Granola vai me ajudar depois.

**Daniel Gonçalves:** Mas eu da memória que o Alex poderia trabalhar em cima, a gente teria que pensar também, né, por onde começar aí.

**Aleff Alves Porto:** Como é que faz? É, eu posso dar uma estudada e talvez tentar trazer algo amanhã pra gente, tipo alguma ideia concreta.

  
  

### **01:05:09**

  

**Daniel Gonçalves:** Beleza. E só pensando em mais possíveis backlogers aqui, né? Tipo, a gente tem um, o nosso Harness, ele é muito pro dev, né? Eh, será que valeria a gente olhar outras personas,

**Evandro Chimatti de Camargo:** M.

**Daniel Gonçalves:** tipo galera de dados, eh, data science, eh, não sei se a gente poderia incorporar dentro do nosso harness essas personas ou seria um harness separado,

**Evandro Chimatti de Camargo:** Угу.

**Daniel Gonçalves:** mas eh eu penso se a gente poderia expandir de alguma forma ainda no downstream, mas para outros perfis técnicos, sabe? Ah, tipo, a galera de data science de DBRE, Yeah. o a gente conseguir metrificar de outra forma, né? Tipo, a gente consegue ver a galera usando harness pela label, né? Ai assisted, ai generated e tal. Será que a gente conseguiria inferir mais coisas, né? Tipo, ah, beleza, galera tá usando tá usando bem ou mal, né? Já tá indo com token meter ali, eu acho. Uma ideia. Eh, a gente pensar em como que a gente consegue otimizar. Acho que a memória é uma delas também, né? Então é mais a gente pensando em em evolução do backlog do Harness

**Aleff Alves Porto:** É, dá para se for olhar assim,

**Daniel Gonçalves:** mesmo.

**Aleff Alves Porto:** dá para tentar fazer até back test, né? Tipo, gerar uma melhoria, ver uma tarefa como foi criada antes, como foi criada depois.

**Daniel Gonçalves:** Sì. Ah, beleza.

**Evandro Chimatti de Camargo:** M.

**Daniel Gonçalves:** Então, tô vou dar uma estudada aqui, trazer umas propostas de backlog. Acho que coisa para fazer tem para caramba. Então assim, é mais a gente conseguir direcionar o que que de fato a gente quer focar, sabe?

**Evandro Chimatti de Camargo:** É,

**Daniel Gonçalves:** Porque

**Evandro Chimatti de Camargo:** é mais difícil escolher o que a gente deveria fazer com que vai agregar mais valor do que fazer em si.

**Daniel Gonçalves:** Sim.

**Evandro Chimatti de Camargo:** Fechou,

**Daniel Gonçalves:** Beleza,

**Evandro Chimatti de Camargo:** então.

**Aleff Alves Porto:** Beleza.

**Daniel Gonçalves:** show aí.

**Aleff Alves Porto:** Valeu,

**Daniel Gonçalves:** Yeah.

  
  

### **A transcrição foi encerrada após 01:08:01**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr