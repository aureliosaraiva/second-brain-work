# **ð Observações**  

 dez. 8, 2026

## **KTLO Agent Platform**

convidado [Gabriel Mocelin](mailto:gabriel.mocelin@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Igor Oliveira](mailto:igor.oliveira@creditas.com) [Murillo Sampaio Leite](mailto:murillo.leite@creditas.com) [Mateus Teixeira Castro](mailto:mateus.castro@creditas.com) [Evandro Chimatti de Camargo](mailto:evandro.camargo@creditas.com) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [~~Lucas Souza~~](mailto:lucas.souza2@creditas.com) [~~Eduardo Maçan~~](mailto:eduardo.macan@creditas.com)

Anexos [KTLO Agent Platform](https://calendar.google.com/calendar/event?eid=NW10MjJuMDFmN3I1ODIybGI0Nm0zaW9yb2tfMjAyNjEyMDhUMTQzMDAwWiBpZ29yLm9saXZlaXJhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?usp=drive_web&tab=t.c2rlnftw9r94) 

  
  

### **Resumo**

Correções de bugs e migrações de contratos e substituições urgentes de modelos de inteligencia artificial debatidas para a plataforma.  
  
**Correções de bugs centrais**  
Card em validação esta pronto restando apenas pequenas correções de bugs específicos. Componentes centrais precisam acessar Datadog mas camada intermediaria de segurança sera debatida.  
  
**Substituição de modelos artificiais**  
Modelo GPT 5 mini sera descontinuado exigindo busca por substituto equivalente. Provedores na plataforma AWS Bedrock confirmaram mudanças para 11 de dezembro.  
  
**Revisão da planilha de requisitos**  
Planilha de requisitos contem 87 itens com status pendente ou parcial. Reunião remarcada para amanha as 15 horas garantindo embasamento aprofundado.

  
  

### **Decisões**

## **Alinhada**

  - **Substituição de modelo descontinuado na plataforma** Adoção de um modelo substituto até sexta-feira para substituir o modelo descontinuado, com monitoramento próximo de impactos de performance.
  - **Conclusão da fase dois da plataforma** Encerramento formal da fase dois da plataforma, estabelecendo o ambiente como pronto para a convivência dos times com adaptações pontuais.
  - **Divulgação semanal de novas funcionalidades** Estabelecimento de postagens semanais consolidadas em canal dedicado do Slack para divulgar atualizações da plataforma.

  
  

### **Próximas etapas**

  - \[Igor Oliveira\] Substituir o modelo descontinuado: por Opus na plataforma até sexta-feira e monitorar o impacto com a equipe.
  - \[Gabriel Mocelin\] Revisar a planilha: item por item para verificar inconsistências entre colunas e alinhar os ajustes necessários com a inteligência artificial.
  - \[Unassigned\] Realizar um checkpoint: na manhã seguinte para alinhar o andamento das tarefas e o refinamento do material.

  
  

### **Detalhes**

**Correções de Bugs e Componentes Centrais**: Igor Oliveira relatou que o card em validação está pronto no lado da equipe, restando apenas pequenas correções de bugs, como o problema no botão da operação NOM em cenários específicos de aprovação ([00:03:56](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.953micwhiacf)). Além disso, os componentes centrais precisam acessar o Datadog para leitura de SCD e fintech, mas a camada intermediária de segurança ainda precisa ser debatida para evitar acessos diretos ([00:04:32](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.u9mcxn9dowck)).

-----

**Migração de Contratos e Contornando Acessos ao Datadog**: Como o projeto BSP Contracts está migrando para fintech, Igor Oliveira sugeriu segurar temporariamente o SCD e conviver manualmente com o acesso quando necessário ([00:05:24](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.dqok2iav24jr)). Essa necessidade atende também aos times de dados, viabilizando frentes futuras de observabilidade ([00:04:57](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.qtqolqecugrm)) ([00:06:05](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.mrn5egs86o7b)).

-----

**Descontinuação de Modelos de Inteligência Artificial e Desempenho na Plataforma**: Igor Oliveira apontou que o modelo GPT-5 mini será descontinuado pelo provedor LLM, exigindo a busca por um substituto equivalente ([00:06:21](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.pvn0d9hcow90)). Paralelamente, Igor Oliveira e Samuel discutiram a queda na assertividade automática das execuções ao migrar do Claude Code para a plataforma, que caiu de cerca de 70% para 40% devido a diferenças no contexto e uso de memória ([00:07:42](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.pr2ywc7ypf97)) ([00:08:59](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.dkj4u41wla5k)). Testes realizados com cinco atividades simuladas permitiram avaliar opções de modelos mais baratos na plataforma AWS Bedrock ([00:09:58](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.7qlhofmwoxmk)).

-----

**Prazos Críticos de Substituição de Modelos e Custos**: A descontinuidade de vários modelos por fornecedores na plataforma AWS Bedrock foi confirmada para sexta-feira, dia 11 de dezembro ([00:10:47](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.51x6gd9ezcgn)). Candidatos como o GPT 6.1 Terra e o Sol apresentam custos elevados (quatro e oito vezes mais caros, respectivamente) ([00:11:54](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.3oup6prp044t)) ([00:14:58](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.w5n81i8egbur)). Igor Oliveira determinou que um substituto deve ser implantado até sexta-feira para monitoramento rigoroso de impactos positivos ou negativos ([00:12:43](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.pqq86hf9qyvd)).

-----

**Personalização de Modelos, Roteamento e Tratamento de Dados Sensíveis**: Igor Oliveira levantou a discussão sobre a evolução para modelos personalizados por contexto específico, como a área de dados ([00:13:27](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.w6xbtatpuirg)). A triagem e o roteamento de tickets exigem cuidados quanto ao armazenamento de dados sensíveis e informações de clientes que chegam no catálogo, inviabilizando o uso de determinados modelos sem políticas de escopo adequadas ([00:14:35](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.reho0crq2xhl)).

-----

**Conclusão da Fase Dois e Divulgação de Funcionalidades**: Igor Oliveira declarou a fase dois de convivência entre os times como concluída, ressaltando que a plataforma está pronta para o uso geral, ressalvadas adaptações pontuais ([00:16:06](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.xwis3y555yzj)) ([00:18:38](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.urmx4nnne7gp)). Para manter os times informados sobre novas funcionalidades como a leitura de anexos puxada por Luan, Igor Oliveira solicitou a consolidação semanal de atualizações em canal do Slack ([00:17:08](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.gijo96bbgn9b)) ([00:17:48](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.tukpb12pi29a)).

-----

**Início da Fase Três de Observabilidade e Alocação de Recursos**: O início da fase três focada em observabilidade está previsto para a próxima semana, embora Gabriel saia de férias amanhã ([00:18:57](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.euqix4hrmj9k)). Com isso, Samuel dividirá o atendimento de suporte necessário com as análises de auto-recuperação (self-healing), reação a alarmes do Datadog e resolução proativa de logs ([00:19:17](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.go3mvnxwz5g8)).

-----

**Alinhamento Inicial com a Equipe de Dados e Análise da Matriz de Requisitos**: Igor Oliveira e Gabriel realizaram uma reunião na semana anterior com Paola e Tamires para aproximar as partes e apresentar a plataforma ([00:20:18](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.1pamt3uj85f)). Gabriel elaborou um estudo analítico contendo 87 itens em uma planilha, dos quais 56 itens possuem status pendente ou parcial, visando centralizar a manutenção e governança de custos em uma plataforma única ([00:21:04](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.316yxojayzy6)) ([00:21:47](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.ji93i2yxap9g)).

-----

**Preparação de Reunião com Felipe e Resgate do Backlog Crucial**: Thigo designou Felipe para acompanhar as demandas devido às férias de Núbia e Paula ([00:27:33](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.910iizn2da11)) ([00:34:28](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.lguq5h1tsbp3)). Igor Oliveira utilizou ferramentas de IA para sintetizar a matriz de dados e o backlog crucial em alto nível, facilitando a discussão com Felipe na tentativa de destravar as decisões e definir escopos ([00:27:02](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.8q1k3l4vz019)) ([00:33:48](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.64nk91q3pdpe)).

-----

**Revisão Detalhada da Planilha de Requisitos e Restrições de Dados**: Igor Oliveira e Gabriel revisaram itens da planilha de requisitos, abordando métodos de entrada, rotinas agendadas em substituição a coletores constantes, validação de contratos e registros de status diretamente nos posts do Jira em vez de labels ([00:37:15](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.3qdbxoejhnlq)) ([00:38:15](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.bmyfals9fs7h)). Questões complexas como o tratamento de dados pessoais (CPFs substituídos por números de contratos) e o mascaramento de segredos em tokens e CI também foram pontuadas ([00:41:08](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.xy2nwma2vie1)) ([00:47:05](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.rk2bt5vu19tv)).

-----

**Reagendamento Definitivo da Reunião e Próximos Passos de Revisão**: Devido a conflitos de agenda e a uma sessão de conteinerização do time às 16 horas, a reunião com Felipe foi remarcada para amanhã às 15 horas ([00:50:46](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.7j4naxrx1cf8)) ([00:52:35](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.h2w7no25s7hy)). Igor Oliveira solicitou que Aurélio revise item por item da planilha antes do checkpoint matinal, garantindo embasamento aprofundado para as negociações ([00:50:46](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.7j4naxrx1cf8)) ([00:51:52](https://docs.google.com/document/d/1hDb-0i7GHI0s6eYq8gM396tbuQ022_W1eIEyO6V8ATA/edit?ouid=108913238464406425154#heading=h.tb24uv5j93pw)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=zC1MGnz2Dxuo2cnOxY6zDxIYOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 dez. 8, 2026

## **KTLO Agent Platform - Transcrição**

### **00:03:56**

  

**Igor Oliveira:** no meio que que falta. Eh, beleza. Tem um card que tá em validation que de repente é foundation, nada demais. O nosso lado já tá pronto. Eh, o que que tá faltando? Tem pequenas correções de bug. Eh, operação NOM, por exemplo, o tem vezes que o botão em alguns cenários de aprovação a não descrita, ele buga e daí tu aperta, ele não funciona, mas talvez porque ele já foi eh talvez porque ele já foi remencionado e tudo mais.

  
  

### **00:04:32**

  

**Igor Oliveira:** Então, acho que é é mais um uma questão pequena ali para resolver. Tem um que eu acho que esse esse é um pouco mais cabuloso, que eu tava falando com com os meninos agora, que é o caso de core components, eles precisam acessar o datadog, leitura tanto de scd, tanto e de fintec. E por segurança, eh, não é bom fazer isso.

  
  

### **00:04:57**

  

**Igor Oliveira:** Tem que ter um, uma camada intermediária, a gente vai ter que debater. Eh, isso e bom, eh, a gente tá olhando para isso porque os times de data e de novo, acho também olham por doc paraitos, então isso já habilita, já habilita eh os demais para isso. Como o problema tá em sc é meu parâmetro store, porque a gente precisa de uma aqui do datador em BSPD.

  
  

### **00:05:24**

  

**Igor Oliveira:** Uhum. E injetar isso Creditas, só que o Creditas não conhece SCD, conhece fintec, né? Para esse cenário espeal, tá? Eu acho que a gente pode segurar o o SCD, porque lá em Contracts a gente tá migrando o projeto BSP Contracts para fintec. Então, boa. É, foi o que os meninos falaram ali.

  
  

### **00:05:42**

  

**Igor Oliveira:** Então, talvez por enquanto a gente consegue conviver manualmente ali quando quando eu precisar e daí lá na frente a gente habilita de de alguma outra forma. A gente vai tá eliminando nessa nesse cenário, né? Então, boa. Eh, tem uma que apareceu que eu peguei ontem que eu vouar. Mas só um detalhe, eu acho que essa não é nem da do do pacote de convênç entre times.

  
  

### **00:06:05**

  

**Igor Oliveira:** Hum. Essa já é uma necessidade que vem da tua de observabilidade. A fase uma necessidade, né? É uma necessidade mesmo do do dos times. Eu só quero declarar aquela frente acabada para entrar outro. Acho que sim. Acho que dá para dizer que sim, porque agora essa é um necessidades de de times, assim.

  
  

### **00:06:21**

  

**Igor Oliveira:** Eh, tem uma que eu vou ter que ver com o time de Machine ali. E daí era um uma pauta que eu queria trazer, porque eu vi que o modelo do GPT5 mini, agora tá tá tá ali. Eh, o GPT5 Mini vai ser descontinuado ali pelo LM, então a gente vai precisar mudar. Foi foi feito um anúncio, é pelo uso ali, ele não vai tá mais habilitado, pelo que pelo que eu vi um um uma trad eu vi que o modelo ia ser indisponabilizado, mas isso foi uma decisão nossa, não de me parece que sim,

  
  

### **00:06:58**

  

**Igor Oliveira:** eu vi numa trad ontem, quer dizer que o o Eu vi a trade de ontem, mas era no caminho, na verdade caminho seria restreito. Eu vou dar uma olhada novamente, tá? Eh, porque eu até fiz um levantamento ali para eliminar para ver qual seria o melhor modelo para usar equivalente e daí o equivalente a mais caro. Daí eu não sei se a gente vai para esse caminho.

  
  

### **00:07:18**

  

**Igor Oliveira:** Não sei. Eu não eliminaria o modelo barato e útil só por eu vou achar aqui atrás. O custo ainda não é um problema. Não, ainda não é. Mas eh, aliás, eu tenho uma questão para trazer aqui na mesa, eh, aproveitar o times estão tendo uma um um decréscimo de assertividade quando eles entram na plataforma, porque aí é uma hipótese, né, Murilo?

  
  

### **00:07:42**

  

**Igor Oliveira:** A gente não tem essa confirmação. Talvez o pode até dar mais cor pra gente, mas uma desconfiança é que o modelo do do da plataforma ele precisa de mais contexto, outro tipo de contexto que o Claude não necessita. Eh, então existe um penalty de entrada na plataforma. A provocação é, nós estamos com o melhor modelo para rodar na plataforma?

  
  

### **00:08:05**

  

**Igor Oliveira:** Não sei a resposta, pode ser que seja, mas eu queria colocar pelo menos a indagação pra gente, porque isso tem que ser uma coisa inclusive constante, de avaliação constante. Ó, acho que o o que muda da plataforma aí do usão de memória. Então, esse é um ponto que chegou também, vou também, tá? Assim, eh, por exemplo, o o óculos tá com uma frase no Twitter, eu vou eu faço, eu faço uma fatura complexa tá?

  
  

### **00:08:33**

  

**Igor Oliveira:** Se eu usar a mesma frase no no TPT5, cara, ele consegue sair do logo, sabe? feras, tudo mais, planejamento, então a a então assim, a gente pode às vezes tá eh mal eh mal planejado nossos prompt no modelo de de alta performance, sabe? É, porque aí quando a gente quer baixar para modelo de baixa de mais barato, né?

  
  

### **00:08:59**

  

**Igor Oliveira:** Eh, a gente não performa igual, só que a gente esquece de fazer ajuste com próprio também. É, eu acho que só um ponto que trazendo mais números assim, né? Eh, pelo menos experiência ali em collections, né? Quando a gente rodava, né, no cenário CL Code ali, a gente usava, não usava o Opus, usava o Sonet, né?

  
  

### **00:09:17**

  

**Igor Oliveira:** Eu não não me recordo a versão agora porque já teve vários updates, mas a gente conseguiu chegar no nível de assertividade de automática assim de da casa de uns 70%. Aí depois que a gente migrou os casos pra plataforma, isso caiu ali para quanto aí? Unos 40 uns 40%. Então assim, então que a gente tá apostando no quê?

  
  

### **00:09:38**

  

**Igor Oliveira:** Porque a gente tá levando os goldens que a gente tem no no cloud code pra plataforma para ver se a gente consegue melhorar um melhorar a curácia ali. Então depois disso a gente pode dar uma clareza melhor, né? Daí eu acho que poderia ser cabível ali a gente fazer uma validação em relação ao modelo. Não, tipo, não precisa bater o martelo, a gente pode pegar.

  
  

### **00:09:58**

  

**Igor Oliveira:** É o que, ó, um por exemplo, no caso o do o do Zelot, tá? Eu tive que eh tava fazer teste tempo, tá? Eu peguei cinco atividades diferentes nesse movimento, certo? E onde a entrada era a mesma, o pront era a mesma e mandei executar ela inteira, eh, duplicada em todos os mócos. Foi fazer isso aí inúmeras vezes para testar a saída e testar o próprio para entrar.

  
  

### **00:10:27**

  

**Igor Oliveira:** Deixar a saída preto. Uhum. Né? Clar. No caso do aqui, né? Eu não posso chamar uma para fazer, mas eu posso mocar uma uma chamada para simular o comportamento em si, né? Então assim, dá pegar algumas cinco atividades, né? Projetar alguma coisa dentro da plataforma que permita executar ela eh várias vezes, né?

  
  

### **00:10:47**

  

**Igor Oliveira:** Eh, com modelos diferentes para você testar qual é o livro sensibilidade que você vai ter. E aí eu fui fazendo as duas isso aí, tá? Nessa aí eu consegui baixar modelo que é mais barato. É o corrível. Agora eu tô usando o GPT Sol e e oita sol mais baratos hã dos baratos é é que tá com na na bed rock tá acho que é é boa só peri até te te encaminhei Aurélio e de fato que ele fala que o Ned falou que os provedores vão desligar os modelos que usamos no Lene Lebra e é tipo dia 11/12 é literalmente sexta-feira agora OPN não vai ter

  
  

### **00:11:30**

  

**Igor Oliveira:** mais não tem Cloud Son Gemini, são vários modelos de diversos fornecedores aparentemente. É, é que o Soniro já foi pode foi continuado inclusive da Brock, né? Então não dá mais para usar. É, então temos um problema e temos um mega problema que eu vi isso ontem. Eh, e qual seria o candidato? Óbvio GPT 6.1 Terra, se eu não me engano.

  
  

### **00:11:54**

  

**Igor Oliveira:** Eu vi isso ontem, só que ele é mais caro. Então, mas quanto mais caro? bastante bastante bastante porque a gente não tá nem perto. Eh, deixa eu achar aqui não, porque a gente não tá nem perto do teto, mano. O GPT Luna e o o sol tá com extremamente parado na B. Assim, por mais que eh eles estão existe existe algum tipo de acordo com a WS para baratear o preço lá?

  
  

### **00:12:15**

  

**Igor Oliveira:** Não é, não quero se manter durante muito tempo. Vamos usar, pô. Mas assim, eu tô usando lá no zelador assim, parar um modelo muito bom assim poderia a conta, a conta vai para o mesmo local, tá? Seja V ou seja Vet tudo baixo para mais e pode até diminuir market dele ver como é que ele roda com os goldems e entender faz sentido aí abrir uma derivada dessa discussão.

  
  

### **00:12:43**

  

**Igor Oliveira:** Então ó, vamos primeiro, acho que vamos até sexta-feira botar um substituto. Não agora tarde. E a gente monitora de perto, vocês que estão full na plataforma, se tem impacto positivo ou negativo. Se tiver levanta a mão na hora que a gente vai. Pois tá bom, parabéns. Eu boto o óculos depois a gente vê o que faz.

  
  

### **00:13:05**

  

**Igor Oliveira:** Agora uma derivada dessa discussão. Sendo não é uma opção, né? Que não tem aparentemente não. O 4.5 vai ser descontinuado. Não se mais conta que eh eh som eh por causa é tudo via. Ah tá. Tá. Então não passa via rock. Entendi. Tá. Então é aí o custo é bem alto, né?

  
  

### **00:13:27**

  

**Igor Oliveira:** Que aí tem que ter muito bem justificado. É que ficar comprando token mal. É, aí você paga por B também, mas é modelo mais barato. E aí uma discussão paralela a isso é hoje a gente tem um modelo para todo mundo. Faz sentido a gente pensar numa evolução onde eu posso personificar, personalizar o modelo para um contexto específico?

  
  

### **00:13:52**

  

**Igor Oliveira:** Sim. E data já necessita. Data é um caso que eu tô pensando para isso. É, de data já precisa. Eh, é uma coisa prevista naquele naquele estudo que eu que eu fiz. Eh, e que a gente atribua o nosso modelo principal como by default, mas se algum agente precisar usar algum outro modelo. Ah, então tá.

  
  

### **00:14:11**

  

**Igor Oliveira:** Sim, isso já tá. A gente consegue fazer isso usando a mesma chave do do elementos múltiplos modelos contexto? Sim. da da uma evolução disso decidir qual o modelo dependendo da complexidade do do negócio, um jeb alguma coisa assim. O sonho seria que o próprio triagem nossa, ela fosse isso aqui vai pro modelo tal, isso aqui não pode ser usado ainda no catedral, né?

  
  

### **00:14:35**

  

**Igor Oliveira:** Eh, a gente não tem autorização que para usar o tá tá tá, mas não pode assim no sentido de internamente a gente não pode, né? Que ele conceitualmente não possa isso não. Conceitualmente ele pode, né? O ponto é que faz sentido conceitualmente. A gente não pode mandar eh o ponto que os tickets que chegam no catali pode ter dados e pode ter outras informações.

  
  

### **00:14:58**

  

**Igor Oliveira:** E aí o armazenamento, não tem política de de escopo, né? É um outro modelo, tá? Outro modelo mais para classificação e o entendimento e direcionamento esse tipo de routing. Só para responder o a pergunta ali, quanto é mais caro o 6.1 terra é quatro vezes mais. É, mas aí vamos explorar o sol que o orelho já tá o sol, o sol é oito vezes mais.

  
  

### **00:15:23**

  

**Igor Oliveira:** Tá olhando? Tô pedi para ir a puxar aqui, tá? Mas é que tá. É, a já tá errando a missão, tá? Ela tá olhando a informação pública e não a informação que tá na WS na hora de usar o modelo que é, então eu vou pedir para ela olhar lá na bad rock dentro do WWS.

  
  

### **00:15:42**

  

**Igor Oliveira:** É, eu assim, eu só descobri o valor na hora que eu comecei a usar o modelo, tá? Não eu não importei essa informação, tá? Não tem nenhum lugar essa tabela. É, pois é, isso seria suma importância eles disponibilizarem esse tipo de informação lá. Beleza. O contrato acredita que mais barato quando eu fiz um teste em vários modelos e aí eh barato e tá bom.

  
  

### **00:16:06**

  

**Igor Oliveira:** Mas assim e a de regra ele parece ser mais caro que o técn ele ele é para ser mais caro. Então o ponto é esse é o ponto. Então para para fechar a discussão aqui da da fase dois que é convivência entre pergunta eh honesta. Hoje você declara declararia que a plataforma está pronta para receber qualquer um que chegar, exceto particularidades.

  
  

### **00:16:29**

  

**Igor Oliveira:** É, deita é outra história. Não, não, certo? Desde queita se adapte à nossa realidade atual. Mas eles no pelo menos passado, né? Já já era acordado que eles teriam uma plataforma segregada, né? Não, já desacordou. Já desacordou. Um desacordo desse acordo. Mas então, a eu diria que sim, a convivência auto vir hom.

  
  

### **00:16:51**

  

**Igor Oliveira:** Tá tudo bem, estamos preparado. Agora é a questão de bau. Ah, beleza. Eu preciso de uma conexão aqui, eu preciso de um negócio ali, tem um bug ali. Pode ser cenários que éí tudo bem, mas aí vai ter que adaptar. Então, então pergunta é dentro do workflow que a gente desenhou, né?

  
  

### **00:17:08**

  

**Igor Oliveira:** Pronto. Pergunta é tá pronto até a gente achar outra necessidade. É, vai, tem várias necessidades. Por exemplo, eh, Luan já puxou um card que já tava no meu backlog, eles foram puxando pra necessidade específica deles, que é leitura de anexo. Então, eles vão ter leitura de anexo. Aí, não cobre print screen, por exemplo, cobre tipo eh sheets, etc.

  
  

### **00:17:30**

  

**Igor Oliveira:** Então isso é uma coisa que a gente evoluir a plataforma e assim não é uma convivência dos times, é uma evolução da plataforma. Mas isso já tá entrando na plataforma para todo isso é é essas e features de uso comum, vamos colocar assim, eu acho que fica. Eu vi você fazendo um post, acho que eu queria pedir para você continuar com aquilo como uma prática.

  
  

### **00:17:48**

  

**Igor Oliveira:** Toda vez que você colocar uma feature nova, divulga lá no canal avisando todo mundo que vai ser um spam no canal. Não, mas o ten É, po não funcionar não, eu tenho uma já tem agendado no meu cloud para ele fazer uma panela semanal e postar lá já joga lá porque o time vai vocês aí vocês orientam os times para ficar ligado acompanhando para poder saber as possibilidades que a gente tá destravando.

  
  

### **00:18:16**

  

**Igor Oliveira:** Assim, mas porque quando sobe uma porrada de p não, lógico, não, não. Uma a uma, senão ninguém lê, mas consolida a cada 15 negócio, a cada 15 ou cada semana joga da semana, pá. É, cria um canal Siling Releas e quem quiser comprar lá, velho. Eu acho que já até tem, né? Tem um de Protecch assim pouco.

  
  

### **00:18:38**

  

**Igor Oliveira:** É, bota lá no cartel no catelhor protec, mas daí acho que spamar lá é meio ruim. Não, mas acho que pode mandar lá, viu? Po, é, tem que atelar release. Pode jogar lá. É, tá bom. Então, tô tô declarando as fase dois como terminada, a fase três que é observabilidade começada, certo?

  
  

### **00:18:57**

  

**Igor Oliveira:** Que o time tá começando a trabalhar ou não? Isso ainda não. Não. Tá bom. Só tirando. É, a gente tá tava fechando outras demandas lá. Aí a gente vai começar agora na próxima semana olhar, só que a gente já tem um agravante aí que o Gabriel sai de férias amanhã. Que mania que esse povo tem de descansar férias.

  
  

### **00:19:17**

  

**Igor Oliveira:** Nossa. Mas e aí a gente tá vai tá só com o Samuel e aí ele vai se dividir entre algum algum suporte ali que ainda possa ser necessário. E essa análise, né? Não, observabilidade eu desejo, mas assim, o meu minha meta o que a gente tá vai olhar pra plataforma é pro self healing em si, né?

  
  

### **00:19:36**

  

**Igor Oliveira:** Para permitir que você ou reaja a um a um alarme que aconteceu ali no Data Dog. E a gente tem uma uma skill também que fica proativamente ali olhando os logs e já trabalhando na na resolução disso. Então a gente vai partir para um desses dois caminhos para permitir essa habilidade pra plataforma e atender também o nosso case.

  
  

### **00:19:57**

  

**Igor Oliveira:** Tá perfeito. Não, tá tudo bem. Acho que o component tá muito mais do que do que bem estabelecido ali. Bateu 100% passado. Bizarro. É. Então acho que agora é o a cereja ali do bolo pra gente colocar tudo dentro dos conformes. Agora eu queria tratar de deita. É bom que meim todo mundo tá aqui.

  
  

### **00:20:18**

  

**Igor Oliveira:** O o Aurélio, eh, a gente fez um papo, todo mundo tá no mesmo mesma página. Eu e Gabriel fizemos um papo semana passada com a Paola e com a Tamires para elas apresentarem a plataforma. Ah, basicamente foi para quebrar um pouco de gelo, né? A conversa foi para tipo, ô gente, baixa a guarda aí, nós estamos tudo na mesma empresa.

  
  

### **00:20:43**

  

**Igor Oliveira:** E a gente fiz, a gente fez essa essa conversa, ela apresentou pra gente, o Gabriel ficou de trazer um um estudo em cima desse dessa apresentação pra gente voltar com eles e aí fazer um acordo, tipo o projeto é esse Yeah. Isso nós vamos fazer e isso na plataforma, isso a gente não vai fazer. Tudo bem? Assina aqui.

  
  

### **00:21:04**

  

**Igor Oliveira:** Vamos montar um cronograma de ação e a data vai participar como braço, assim como vocês fizeram. E a gente vai adaptar a plataforma pra realidade que precisa ser adaptada para data. Aí Gabriel tem esse estudo, aquela matrizinha, você conseguiu tirar do papel? Mostra pra gente aí, por favor. Mas eles vão ter que mandar stack, né?

  
  

### **00:21:25**

  

**Igor Oliveira:** Bom, eu não sei, mas não sem chance de mudar. Eh, não deita mudar teack para ele. Sim. Você quer botar ele? Tô falando. Achei que você ia colocar aí, né? Que você tá Mas cadê você manda para mim? Mas tá na mesa. Eu crii uma um um aba nova naquela Ah, naquela planeta é mais fácil.

  
  

### **00:21:47**

  

**Igor Oliveira:** Só tem coisa para c\*\*\*\*\*\*. Já não tem muita coisa para fazer. Então aí aqui é queria fechar com vocês, tá? Foi é isso. Oi. Não, ele falou para bastante coisa. Bastante coisa 87 itens. Tá. Mas dá pra gente aglutinar em coisas maiores? Sim. De tudo. Tudo ele.

  
  

### **00:22:06**

  

**Igor Oliveira:** Eu fi para ela para ser bem bem analítica ali e bem eh aprofundar. Tem muita coisa que já temos que eu acho que essa é a coluna que vai determinar. E se não me falha a memória, o que tem não ou parcialmente são 56. Então, acho que isso já diminui quase pela metade. Eh, não, mas a gente precisa de uma tabela mais de ser humano, é, precisa ter uma coisa menor.

  
  

### **00:22:28**

  

**Igor Oliveira:** Não dá pra gente jogar isso num num tipo menos linhas pra gente conseguir conversar entre a que dar alguma ideia aí, porque eu acho um pouco provável que a plataforma deles tem funcionando de uma maneira bem diferente, né? Por exemplo, a no estudo que eles trouxeram, eles fizeram uma comparação com com a nossa plataforma e pontuaram que ela atendia 30 e poucos por uma coisa assim.

  
  

### **00:22:51**

  

**Igor Oliveira:** Não, porque o que eu tava imaginando de viver, eu queria ver grandes blocos do que é do corpos features, se temos, se não temos e se vamos fazer ou não vamos fazer. Isso aqui dá para ver nessa lista mais ou menos, né? Gem aí pede para el eh porque é isso que eu quero discutir com eles. Eu quero mostrar para eles.

  
  

### **00:23:15**

  

**Igor Oliveira:** Cara, você tem tudo isso. Nós temos tudo isso aqui de na mesa. Isso eu vou fazer, isso eu vou fazer, isso vou fazer, isso eu não vou fazer. Você vai ter que se adaptar, porque é essa que é a discussão no final do dia. Eh, o que que eles vão ter que abrir mão para chegar na plataforma ou que não, que tá tudo bem.

  
  

### **00:23:31**

  

**Igor Oliveira:** É, aí tem eu trabalhei com uma out crucial de data, visando a adaptação da da plataforma. Então, tudo que tá viagem, taxonomia, tudo mais, para que isso seja eh alcançável para que eles se adaptem à nossa plataforma. Por exemplo, precisa ter um puller. Não, necessariamente. Ver se Cláudio consegue ajudar. Tudo, tudo que cair são fckers que tem na na plataforma deles lá.

  
  

### **00:24:01**

  

**Igor Oliveira:** Isso dessa dessa dessa planilha eh tábua especificamente é tudo que eles já têm e que a nossa já tem atende, né? Principalmente ele ali na coluna e então tem sim integralmente aqui a gente atende eles, né? Que trampolho. Nossa, é tipo eles para eles é mais complexo porque é redesenhar como eles trabalham. Mas é muito mais benéfico prática e terura do todo, né?

  
  

### **00:24:26**

  

**Igor Oliveira:** Tá. Mas o por que que foi decidido ô Igor, se ajustei deles virem para pra palavra do O Aurélio tem grande papel nisso, mas faz sentido para mim na minha cabeça, porque cara, é uma plataforma única, não dá pra gente ficar mantendo duas plataformas assim, custa muito mais caro, né? É, então a gente precisa descentralizar mesmo pr pra governança de custo de manutenção.

  
  

### **00:24:50**

  

**Igor Oliveira:** métrica, é não faz muito sentido agregar é dupla manutenção no final das contas tem dois times para mais né algo fácil de isso, é isso. Tá bom, gente. Precisa de qualquer coisa só aqui. Aqui eu boto com você. A gente fecha sua história. Valeu, gente. Gente, eu não ia dar tempo mesmo.

  
  

### **00:25:30**

  

**Igor Oliveira:** Qualquer fora, mas o pessoal validar de for bastante coisa. Aí você indicou o que você vai fazer, o que não vai fazer, certo? Na de backlog. Backlog crucial de data. Ali tem a sugestão. Tudo bem. E daí? E daí para mim isso começa a virar um problema, porque ou eu faço isso ou eu faço as métricas.

  
  

### **00:26:04**

  

**Igor Oliveira:** Então, mas aí ou eu jogo tudo para eles. É, então e daí é você que vai dar essa notícia. Não vai ser eu. Ah, cara. Mas eu não vou chegar e falar: "Pô, vocês façam então, já que vocês querem entrar na nossa. Vocês não querem entrar na nossa plataforma, façam. É, mas acho que é isso.

  
  

### **00:26:20**

  

**Igor Oliveira:** É criar um grupo de trabalho e a gente táando. Você pode só coordenar, eu acho. Ah, eu fui muito no detalhe. Você ia me ajudar muito, mas sim. Não, tudo bem. Aqui você guarda isso. Eh, quero fazer só um pra gente conseguir discutir com eles porque a gente não vai conseguir passar para uma lista.

  
  

### **00:26:35**

  

**Igor Oliveira:** Não, não é muito, muito, muito item. Vamos ver, Claudão, meter um f no R aqui. O meu sumiu os botões de esforço. Sei acertar manualmente agora. Mas o code, né, você usa no Eu uso dois. Depende para o que o code basicamente do R usado. Você entendeu para que que serve esse doer?

  
  

### **00:27:02**

  

**Igor Oliveira:** Não fui. Eu pergunto pro Clud, ele ele não sabe responder. Du breve. Deixa eu ver. Ele nem carrega. Ele falou que vai fazer, ó. Vou ler as abas. Matriz data e backlog crucial. Sintetizar em alto nível e montar a matriz numa aba nova. Porque aí o que que aconteceu?

  
  

### **00:27:33**

  

**Igor Oliveira:** O Felipe me chamou para porque assim a Núbia Núbia a Paulir são de férias. O Thigo botou o Felipe para tocar. Não sei quanto isso é positivo pra gente. Mas então o que que eu que eu é pegou sala toda, né? Eu combinei com ele de mostrar para ele alguma coisa para ele ajudar a gente a destravar e já tomar as decisões.

  
  

### **00:27:59**

  

**Igor Oliveira:** Então eu preciso chegar alguma coisa para mostrar, né? E eu tinha marcado hoje. Ah, mas eu posso mudar, tá? Isso não é muito problema. que aba d uma pulada aí na frente. Inclusive negou. Vai, Cadinho. Caramba, um minuto para fazer isso, cara. Fable demor fazer o comeu todos os meus tocos.

  
  

### **00:29:58**

  

**Igor Oliveira:** Foi 25 minutos. Yeah. É o F. Eu montei uns dashes aqui uma vez, ele demorou tipo é também montei esse aí com fundo. Ah, não sei se tá com você também. Tava barrado aqui na minha permissão. Ele tá pedindo permissão para Então isso é um saco mesmo. Tinha parado. Eu acho que alguém configurou alguma coisa na organização lá.

  
  

### **00:32:23**

  

**Igor Oliveira:** É, pode ser no plugin porque eu habilitei. Habilitei cara. Pode mexer ness nos cheits. Pode mexer em tudo. Me encho. É, não mexe, velho. Isso mexe tudo tudo tudo montar rascle. Ele tá pedindo permissão aí. É f\*\*\*, né? Acho tá indo, amor. Ele abriu a aba já.

  
  

### **00:32:50**

  

**Igor Oliveira:** Ele vai, eu preciso começar a usar ele com voz. Yeah. Não, não tem essa prática. Eu também não tenho. Minha esposa vejo trabalhando ela usa bastante para c\*\*\*\*\*\* com voz muito mais. Eu uso mais com voz se eu tôando no celular. Aí não quero ficar de Eu não pus acho que é faz bem não colocar.

  
  

### **00:33:17**

  

**Igor Oliveira:** É, eu tenho uma GPT lá que eu uso pessoal. Eu achei não vou ficar trabalhando tal. Não, não, eu uso o pessoal, né? Já meu brother já. Mais uma a galera configura, né? Chama o meu amor. Para mim. É, também acho da minha esposa lá, o Dimin que ela usa é ela chama de querida.

  
  

### **00:33:48**

  

**Igor Oliveira:** Olha, tá tomando forma ali a a paninha. Pronto. Deixa eu ver. Deixa ele trabalhar. Então, mas resumindo, bom, não tá no material mais detalhado, a gente pode mergulhar nele, mas a gente vai da alto nível, mostra pro Felipe, tenta entrar numa corca, se precisar uma profundidade aprofunda, bate o martelo e a partir daí a gente monta o plano.

  
  

### **00:34:28**

  

**Igor Oliveira:** É, tem que ser porque ele ficou, eu acredito que isso tem que ser com o Felipe e com a Paula, porque foi ela que construiu. Sim. Então ela vai vai entender melhor as necessidades. Eu acho até melhor do que eles. É, mas o Thigo botou ele, então tô é a pressa também é deles. Sincero, eu não tem, para mim nem é interessante que entre 500 ao mesmo tempo.

  
  

### **00:34:49**

  

**Igor Oliveira:** Tenho pressa. Eu tenho pressa porque eles têm volume. Eh, então eles podem, chega ao final do ano, você mostra os resultados. É, exatamente. É isso que eu é só isso que eu faço. É a PP vem gorda. É isso. Não, certo. É isso mesmo. Eh, beleza.

  
  

### **00:35:05**

  

**Igor Oliveira:** Mas vamos é esse o plano, tá? Então, tinha marcado hoje à tarde com ele, mas ele não aceitou. Vou para você também papo. Tudo bem? Você participar comigo e se ele aceitar a gente faz hoje, tá? Tá aí, tá? Eh, senão a gente vai, vou levar para amanhã. Aí quinta ele vai embora, então.

  
  

### **00:35:32**

  

**Igor Oliveira:** Ou é hoje, amanhã. Uhum. 12:30. É, ele automaticamente, mas é por causa do horário. É o fuso. Uhum. Deixa bloquear ele não responde, velho. Cinco dias para responder. Vamos ver. Vamos ver, Cláudinho, se vai fazer alguma coisa decente. Aí fez. Vamos ver.

  
  

### **00:36:19**

  

**Igor Oliveira:** 12 linhas aí, garoto. Ó, vamos ver se vamos ler junto, Gabriel, para ver se tá fazendo sentido. Área, o que já é entrega e entrada. Entrada pro evento, a automação do giro, aciona, mencion, beleza. Entrada manual por menção bot, beleza. Isso simples, fácil de resolver. Eh, a única coisa é que aqui eh eles precisam se adaptar à nossa o nosso modelo e não mais ocul.

  
  

### **00:36:56**

  

**Igor Oliveira:** E mas cumpre a necessidade deles? Compre, f\*\*\*-se. Então, que que eu quero? Não, verdade. Aqui, ó, até no final, a última coluna acho que é bem bem bem interessante, ó. que não faria uso ou muda de forma por horário comercial segue por evento. SS pelo dinheiro, rotina agendada B2 cobra%.

  
  

### **00:37:15**

  

**Igor Oliveira:** Daí já é outra. Deixa eu oler o que falar aqui. Garantia de entrega sem poler, rotina agendada buscando chamado sem marca de triagem e em fileira retomada quando chamada é atualizada. Então isso funciona sim. Tipo, então eu vou ter um não é um puller, mas é uma rotina. É. É isso que que o puller é uma rotina muito constante.

  
  

### **00:37:41**

  

**Igor Oliveira:** É, é mais ou menos. É mais ou menos isso. O a rotina que você imaginou o quê? Qual o intervalo? Sei lá, uma hora. Não sei qual que é o SLA do time dele. Sim. Perfeito. Perfeito. Não, ótimo. Se dá para chegar nesse nível de uma hora?

  
  

### **00:37:56**

  

**Igor Oliveira:** Não vejo, não vejo problema. Algo que não, não é, não é tão tão custoso assim, sabe? Tá. Segundo aí. Eh, o deploy atende de vários times com escrita, né? O que já temos a entrega, eh, ligado, desligado pra gente, a matic, blá blá blá blá. Beleza. Eh, entrada do me ajuda deita fronteira por giro.

  
  

### **00:38:15**

  

**Igor Oliveira:** Custre direita fica opcional, status por time, contrato com time validado na partida. Que que quer dizer isso? Contrato do time validado na partida. Eh, como como cada ai como cada área consegue puxar o seu chamado identificar, pode é que é que é daquele time isso. E aqui não vai ficar nada para trás, a gente vai fazer tudo.

  
  

### **00:38:42**

  

**Igor Oliveira:** Sim, não fica não, não, não fica não fica nada. Trava antes do modelo. Aí acho que são mais mais travas para o que a gente já tem. por exemplo, ticket já foi já foi resolvido e mas já tem isso, né? E tudo mais, isso já tem, né? Então o que não tem ele, entendeu?

  
  

### **00:38:58**

  

**Igor Oliveira:** Que que precisa ser feito, né? trava de estatus legível e de responsável humano no contrário da tri do time e comentar comentário novo de pessoa como gatilho de retomada. Eh, ah, isso é legal. É, mas eu acho que isso vai de encontro com o primeiro também, né? É que a gente não vai fazer guardar o estado no próprio gir por marcas e labels.

  
  

### **00:39:16**

  

**Igor Oliveira:** O estado fica no post. Que que é isso? Eh, o estatutus de atendimento, eh, ele fica hoje salvo proposto de que foi tá parado ou foi feito um transição local atender ou alguma coisa nesse sítio fica tudo e por que não gir dá para pensar não acho que seja dá para revisitar depois que um pouco mais ficar entender se dá para abordar tudo também.

  
  

### **00:39:40**

  

**Igor Oliveira:** Eh, coisas que de fato não faz sentido para mim é assim o de horário comercial. Agora esse que é discutível e talvez OK, tá? Dá para dá para adaptar a plataforma, talvez é mais coisa pra gente atuar, né? Mas que não faremos? Eh, é o que não faremos? Efectuar os comentários do próprio bote, mas o comentário eh, mas o comentário sobre a pessoa não é gatilho.

  
  

### **00:40:03**

  

**Igor Oliveira:** Falta lista de status seletivos pro time bloqueio quando chamado tem responsável. Onde você tá vendo? Eh, na tá bom. Só o que não faremos. É o que não temos. no caso, né? Mas não é algo que não faremos. Beleza? Treagem. Eh, hoje o roteador entrega o chamado a gente especialista.

  
  

### **00:40:22**

  

**Igor Oliveira:** Saída do modelo com esquema validado, trav có pód blá blá blá. Aqui esse é o ponto chamado sentido cabid do time ou termina fora do do scopo. Isso é uma parte ser ajustada. Eh, o que a gente vai fazer é trage por taxonomia do tipo, tipos fechados, prioridade, prioridade pela régua de squad, sobretudo por tipos entidades gravação da propriedade de nocard.

  
  

### **00:40:46**

  

**Igor Oliveira:** Eh, o que faremos depois? Daí acho que isso são coisas que não não são priorizadas, não são cruciais, né? De que tá duplicada sinalizar dado pessoal no chamado. Então, nada demais também. Sinalizar dado pessoal no chamado é você colocar no chamado que tem um dado pessoal. alguém. É, e esse é um um ponto de discussão, né?

  
  

### **00:41:08**

  

**Igor Oliveira:** Porque tem muito tipo de chamado, não acredito como um todo, que tem tipo um campo CP, entendeu? É, deita, inclusive deve ter muitos, deve ter para c\*\*\*\*\*\*. Então isso é uma coisa que que que é complexo, né? Porque eu acho que é uma uma mudança de mentalidade para para uso de chamada, o pessoal não colocar no CPF, bota o número do o número do contrato e a gente e a e a gente tem que buscar de quem que é qual que é o CPF desse

  
  

### **00:41:32**

  

**Igor Oliveira:** contrato assim. é imprecisa dessa granularidade. Não sei. Eh, eh, confesso que a área de LGPD não é uma coisa que eu 100%, mas maldade é nosso também, né? É, então tá dentro do B, enfim. Bom, eh, eu acho que o que vale a gente debater aqui mesmo, acho que é só os que o os que não têm eh o que não faremos.

  
  

### **00:41:55**

  

**Igor Oliveira:** Eh, por exemplo, conversa com os solicitantes, registrar o próprio gira o que falta. Registro, fica no post. Pera aí. É a mesma coisa do pera aí, deixa eu ver. OK. Eu fico com 10 já porque o que o que já tem Ah, perfeito. O que já tem ali não tem o que a gente discutir.

  
  

### **00:42:12**

  

**Igor Oliveira:** Pedido de informação, comentário público, nota interna com diagnóstico. Estados label própri registro que falta falta retomar quando o solicitante responde hoje só com menição. Manolo do pode. Eh, lembrete no segundo dia último e cancelamento no terceiro. Isso, isso eles fazem, né? Uhum. É, mas tem que ser opcional, né? É, então ele colocou, apontou ali na na D, na coluna D, né?

  
  

### **00:42:40**

  

**Igor Oliveira:** Ali entre parênteses, inclusive o cabeçalho crucial para para deita entrar. Isso não é crucial eh quando for entrar. Hoje já é como funciona pela forma, não tem nem ninguém que que funcione dessa forma. Acho que o que é crucial para data entrar é visibilidade de de shift, eh acesso ao anexos, esse tipo de coisa. Sim, porque é como eles trabalham.

  
  

### **00:43:06**

  

**Igor Oliveira:** Agora responder solicit isso, para mim é outra história. Isso poderia, por exemplo, ser movido para Ah, bom, faremos isso depois. Vamos agora. Então, isso é a discussão que a gente vai ter com o Felipe, né? É, escritas do CAD, comentários. Só ver o que que não iria registrar no próprio gira o que falta.

  
  

### **00:43:28**

  

**Igor Oliveira:** Deixa eu cadê? É aqui. Estado guardar no gira. Mas isso é importante, hein? Estado da auditoria tá no post. Você que tinha colocado em não fazer. Não, não, não mexi não. Ah, não. Na na tua lista aqui. Ah, não. Devia estar no backlog crucial, né?

  
  

### **00:43:52**

  

**Igor Oliveira:** Por isso que ele levou lá. Ele tá lá embaixo, eh, não vem ou não muda de forma. Abrir ali o backlog crucial de data na linha 41. Ele trouxe algumas coisas ali que ele julgou que não não faz sentido. Tipo, não é uma coisa crucial que então, mas respondendo no comentário parece crucial. Crucial não, mas no mínimo desejável, né?

  
  

### **00:44:19**

  

**Igor Oliveira:** É. Será que a gente já Deixa eu fazer uma coisa só para não perder o trabalho do Claudinho. Está, eu vou jogar para lá. Esse aqui é um jogar pró, não sei se você concorda, mas isso aqui eu posso colocar aqui. Sim. E eu acho que isso vale até aqui, né? Угуm.

  
  

### **00:45:01**

  

**Igor Oliveira:** Eh, especialista de fal. Que p\*\*\*\* é essa? Qual que é? Minha 12 falha. Eh, hoje tem nota interna com o diagnóstico e o passo o passo a passo para a pessoa do plantão. Beleza? Tem que não temos em parte, né? Mas o que faremos? Eh, leitura de crucial, né?

  
  

### **00:45:34**

  

**Igor Oliveira:** Essa não nem nem desculpe. Datadog liberado para o pacote de data. OK. E a tabela para é escala do plantão, especialista e de falha de capel restrito driver no início. Beleza, isso assim, mas é é uma premissa do que os agentes nação em driver não não escrevam nada até que essa percentualidade de diagnóstico.

  
  

### **00:45:58**

  

**Igor Oliveira:** Beleza, isso vai entrar com métricas também. Eh, medição com chamadas reais para mim também. Que que é isso? Ação no que que é airflow. Airflow com aprovação. Isso é uma coisa de direito, não faço ideia. E essa o que que é a fila? A primeira linha eu concordo 100%.

  
  

### **00:46:16**

  

**Igor Oliveira:** A segunda linha o que que é? Qual? Olha a fila worker e key no light element próprios por especialist. Ah, tá bom. A nossa é uma chave para todo mundo. Exato. É, f\*\*\*-se. É nosso e não tem mudança. Concordo. Especialista de não tem muito muita conversa ali.

  
  

### **00:46:38**

  

**Igor Oliveira:** Beleza. Especialista. Isso aqui. Bom, beleza, a gente vai fazer tudo. Que que é guarda de CI no conteúdo das skills. Eu acho que deve ser algum, ele entendeu como algum quality gate no CI e para conteúdo do SK, mas eu não tenho certeza. Deixa eu dar uma olhada aqui. Entendeu?

  
  

### **00:47:05**

  

**Igor Oliveira:** P5 agora. Bloquear o segredo em texto de skill e de base de conhecimento. Liguei agora por orelha nessa reunião, cara. Tá. A máscaras de segredo. Beleza. Eh, a máscaras de segredo e de dado pessoal em tempo de execução, mas não, né? Mas não eh, mas não essa checagem no É, então eu acho que são tokens que passam ali que no CI não tem não tão mascarado, mas tipo isso é detalhe, sabe?

  
  

### **00:47:53**

  

**Igor Oliveira:** Que que é isso? Fala de não. Então, talvez seja alguma K que escapa quando tá podando que que isso quer dizer? Que que é aqui? Ah, imagina uma key de alta indicação que tá quando toda vez que roda ou vai fazer um deploy, ele deixa registrar no log lá que a vista assim que eu tô imaginando que seja isso, tá?

  
  

### **00:48:12**

  

**Igor Oliveira:** Mas assim, é coisa pequena para resolver, tá? Eh, tá bom, tá bom. Não é crucial para eles entrarem o meu entendimento, isso não é uma coisa que que que mude tanto que ali tá, ele nem coloca, né? Ele coloca far um pouquinho depois, tá? Eh, especialista de data platform, nada específico dessa área, né?

  
  

### **00:48:40**

  

**Igor Oliveira:** A gente não tem nada. Falta em gestão do de evento. Pter terraform para tópico K ficar aprovação do Slack Lug e AT que eu não faço a menor ideia de que seja especialista de platform. Tá, isso aqui é coisa deles, tá? Então, mas isso aí é uma coisa do agente deles de hoje, não faz sentido.

  
  

### **00:48:59**

  

**Igor Oliveira:** Tô aqui, temos que refinar pro cloud ali, certo? Temos que refinar o pronto do Claude ali para ele eliminar, mas isso sim, são coisas do agente deles. Eh, 15, modelo de custo. Acho que não vale nem eh abordar muito aqui, é porque acho que isso é uma discussão. O modelo por agente já vai ter.

  
  

### **00:49:19**

  

**Igor Oliveira:** É, então modelo por agente eh vai funcionar só que com a mesma equipe. E daí é aquela questão das tags, mas não é não é do não é da competência deles, você não tem que se preocupar com isso, não. Não. a plataforma no no no na skill de de importação lá de de agente e tudo mais, ela já trata e vai setando os tags do operação dri blá blá blá rotina core base garantia de entrevida,

  
  

### **00:49:49**

  

**Igor Oliveira:** cobrança por inatividade isso já tem e medição virado corte com conhecimento de marcas antigas nada que ele quis dizer permissão da BR na service account também não faço ideia É, porque isso deve ser coisas específicas de data. Agora aqui que o bicho pega, ó, que não faremos Python com bibliotecas livres, scpt com listas fechadas e pontua inclusive deploy monitores próprios de data valem o deploy os monitores SLO da plataforma.

  
  

### **00:50:22**

  

**Igor Oliveira:** Assim, eu não acho que é uma coisa que nós, eu, Gabriel, não, não acho que que a gente deve fazer, mas agora se eles quiserem alguns monitores diferentes, eles podem criar. não veja um problema de a não ser que seja uma carete em custo exorbitante lá dentro da da do datadog, mas não acho que seja um problema, sabe? Mas eu vou dar uma olhada um pouco mais.

  
  

### **00:50:46**

  

**Igor Oliveira:** Ah, que você marcou 2:30, né? Não vai dar muito tempo para olhar e eu queria puxar aquela questão do se puder mudar para amanhã essa seria incrível. Vamos ver porque daí dá tempo de eu olhar a questão do modelo que vai vencer sexta-feira. Yeah. e também ter um tempinho para para focar nisso, que daí eu consigo me aprofundar e ter um pouco mais de embasamento para discutir ali com eles.

  
  

### **00:51:09**

  

**Igor Oliveira:** Vamos tentar amanhã às duas or não pode amanhã às 3. Amanhã 3 funciona. Amanhã tard vai ser 5:30. Vai rolar uma pizza. Vai rolar uma pizza. Uma pizzada aí para geral. Que isso? Tem borda de chocolate. Sem cerveja. Tem álcool. Brincadeira. Não sei, cara.

  
  

### **00:51:52**

  

**Igor Oliveira:** Preciso no teu favor. Revisa isso. Uhum. Eu vou bater um por um, não tem muito o que fazer. É, bate um por um. Dá uma olhada se tem coisa que tá na última coluna que vem para cá ou ao contrário. Me avisa, eu rodo o Claudinho de novo e peço para ele atualizar as outras abas daí.

  
  

### **00:52:12**

  

**Igor Oliveira:** Tá, faz sentido. Fácil. Eu vou pegar item por item e discutindo com a IA bem certinho. E também tem coisas que eu, por exemplo, coisas que eu não faço a menor ideia do que seja. Eh, então talvez eu preciso entender um pouquinho melhor, porque isso certamente depois vira uma discussão pro Felipe e daí eu preciso ter umasamento um pouquinho mais aprofundado.

  
  

### **00:52:35**

  

**Igor Oliveira:** É, eu tô pondo a oréo justamente para ajudar a gente com isso. Alrght. Aí vamos fazer um checkpoint. final do dia hoje ou amanhã de manhã. Sim. Que que você prefere? Tá bom. Que seja de manhã porque hoje tem uma conertinização time. Não sei. Acho que o pessoal marcou paraas 4 da tarde daí acabou a tarde.

  
  

### **00:52:57**

  

**Igor Oliveira:** Eu vou ser o horrio, tá? OK. E aí a gente vai beleza. Qualquer dificuldade me grita que a gente vou tentando te ajudar. Eu também vou dar uma uma refletida aquiar aí, ver que que o que que a gente faz. E a gente usa essa cópia aqui, depois a gente joga aqui dentro da Belê. Belê, valeu, hein?

  
  

### **A transcrição foi encerrada após 00:54:09**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr