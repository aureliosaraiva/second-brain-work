# ð Observações  

 1 de abr. de 2026

## \[Trust\] Daily

Convidados [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://www.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA0MDFUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.38h3gtrlcvm8) 

  

### Resumo

O roteiro de migração para *widgets* foi planejado para o Q2, com foco na avaliação do OCR da CAF e na necessidade de parametrizar o ícone de documentoscopia.  
  
**Separação de tarefas de ícones**  
Foi decidido separar a implementação de ícones para telas diferentes em 2 tarefas, dada a distinção técnica entre os repositórios. O uso da tela de introdução de documentoscopia pela Autocot foi confirmado, com uma tarefa criada para parametrizar o ícone.  
  
**Roadmap e métricas de frontend**  
A migração de componentes para *widgets* foi programada para o Q2, com a intenção de desenvolver o *trust*. A equipe expressou a necessidade de incluir métricas de *front* no Mixpanel, lamentando a limitação de histórico de 1 semana nas métricas atuais.  
  
**Avaliação do novo produto CAF**  
Gustavo Akira Uekita está aguardando a resposta do fornecedor sobre os testes da CAF e confirmou que a experiência do novo produto é a mesma, sendo apenas uma mudança de *back-end*. O novo produto OCR da CAF é vantajoso, realizando a identificação do tipo de documento e a verificação em uma única chamada, com a decisão de adotá-lo pendente da análise do time de Risco.

### Detalhes

  - **Discussão sobre a tela de Documentoscopia e escopo de tarefas**: Erika Miwa Takahama questionou se o Autocot usaria a tela de introdução de documentoscopia da equipe, mas sugeriu que a questão fosse encaminhada ao Renan. Embora Thiago Lobo Da Silva tenha assumido uma tarefa relacionada ao ícone, foi decidido que a implementação de ícones para telas diferentes deveria ser separada em duas tarefas distintas devido a serem tecnicamente quase dois repositórios diferentes ([00:00:00](https://docs.google.com/document/d/1V1WRZm9lIzw5yrea76Ax8JV9x0c8vW0c_dPu8FGZPaU/edit?ouid=108913238464406425154#heading=h.kixtzsm1q7u5)).
  - **Roadmap de migração de componentes para Widgets**: Foi levantada a questão de incluir a migração de componentes para \*widgets\* no roteiro do Q2, com Guilherme Malinski mencionando que eles planejam desenvolver o \*trust\* e já criaram o \*épico\*. Aurélio sugeriu que não havia pressa para essa migração no Q1, tornando-a tranquila para o Q2, e Erika Miwa Takahama expressou o desejo de revisar as métricas de \*front\* e incluí-las no \*Mixpanel\* ([00:03:37](https://docs.google.com/document/d/1V1WRZm9lIzw5yrea76Ax8JV9x0c8vW0c_dPu8FGZPaU/edit?ouid=108913238464406425154#heading=h.y6ue88sxcux8)). A equipe lamentou que as métricas atuais do \*front\* só oferecem histórico de no máximo uma semana ([00:04:59](https://docs.google.com/document/d/1V1WRZm9lIzw5yrea76Ax8JV9x0c8vW0c_dPu8FGZPaU/edit?ouid=108913238464406425154#heading=h.xptrg6zfqk)).
  - **Atualização de status das tarefas de Thiago Lobo Da Silva**: Thiago Lobo Da Silva relatou que sua \*Pull Request\* foi aprovada e integrada na \*master\*, além de ter importado os testes do JSON. Ele agora está trabalhando no redesign do ícone do fluxo de geometria e não encontrou impedimentos, mas mencionou uma possível dificuldade nos \*trust apps\*. Gustavo Akira Uekita solicitou que Thiago Lobo Da Silva adicionasse o \*dashboard\* no Confluence, na página de monitoria, incluindo o \*Golden Signal\* que eles criaram anteriormente ([00:06:07](https://docs.google.com/document/d/1V1WRZm9lIzw5yrea76Ax8JV9x0c8vW0c_dPu8FGZPaU/edit?ouid=108913238464406425154#heading=h.x9z1aywjpdky)).
  - **Atualização de status das tarefas de Luiz Morais**: Luiz Morais informou que enviou a tarefa para adicionar o \*lapit\* em \*injection\* para \*done\* e que está em processo de \*merge\*, apesar de ter havido um travamento durante a repetição. Ele também concluiu as tarefas de atualização da chamada do Microsoft Kit em biometria e documentoscopia, as quais estão em \*code review\*. Gustavo Akira Uekita forneceu comentários para as duas \*Pull Requests\* de Luiz Morais, principalmente sobre documentação, e notou que ambas as \*Pull Requests\* foram abertas com a mesma \*branch\* ([00:07:09](https://docs.google.com/document/d/1V1WRZm9lIzw5yrea76Ax8JV9x0c8vW0c_dPu8FGZPaU/edit?ouid=108913238464406425154#heading=h.ua80a6l14fda)).
  - **Implementação da relação e anomalias de Trusth**: Gustavo Akira Uekita está trabalhando para adicionar a chamada de adição da relação (da LAP) para documentos criados por Trust, tanto em biometria quanto em documentoscopia. Ele identificou um comportamento problemático em \*trusth\* onde, se um erro ocorrer ao salvar a relação, o documento original não é excluído, resultando em "sujeira" ([00:08:42](https://docs.google.com/document/d/1V1WRZm9lIzw5yrea76Ax8JV9x0c8vW0c_dPu8FGZPaU/edit?ouid=108913238464406425154#heading=h.m32oxkgwniha)). Eles planejam criar uma tarefa para implementar a exclusão do documento em casos de erro ([00:10:04](https://docs.google.com/document/d/1V1WRZm9lIzw5yrea76Ax8JV9x0c8vW0c_dPu8FGZPaU/edit?ouid=108913238464406425154#heading=h.y3silxazoexu)).
  - **Testes com o novo produto CAF e preocupações com produção**: Gustavo Akira Uekita está aguardando uma resposta do fornecedor sobre os testes da CAF, pois eles habilitaram o novo produto na conta de testes, o que não era necessário. Ele está buscando confirmação de que os testes nessa conta não afetarão a produção, e a experiência \*front\* do novo produto é a mesma que a testada anteriormente, sendo o produto em si uma mudança de \*back-end\* para verificação de tipo de comprovante ([00:10:04](https://docs.google.com/document/d/1V1WRZm9lIzw5yrea76Ax8JV9x0c8vW0c_dPu8FGZPaU/edit?ouid=108913238464406425154#heading=h.y3silxazoexu)). O novo produto de \*back-end\* visa identificar se o documento enviado é um comprovante de renda ou residência ([00:11:19](https://docs.google.com/document/d/1V1WRZm9lIzw5yrea76Ax8JV9x0c8vW0c_dPu8FGZPaU/edit?ouid=108913238464406425154#heading=h.uiiw9xb8jvot)).
  - **Discussão sobre validação e adoção do novo produto CAF**: Guilherme Malinski esclareceu que o novo produto CAF é apenas \*back-end\* e serviria para validar tanto o SDK quanto um anexo, identificando se é comprovante de renda ou residência, embora ainda não tenha sido contratado ou validado contra fraudes ([00:11:19](https://docs.google.com/document/d/1V1WRZm9lIzw5yrea76Ax8JV9x0c8vW0c_dPu8FGZPaU/edit?ouid=108913238464406425154#heading=h.uiiw9xb8jvot)). Guilherme Malinski informou que pediu ao time de Risco para analisar a situação e que terão uma reunião para discutir a definição, pois a falta de validação para anexos seria problemática. Se a implementação exigir mais trabalho, eles concordaram em calcular o tempo extra e comunicar a equipe ([00:12:13](https://docs.google.com/document/d/1V1WRZm9lIzw5yrea76Ax8JV9x0c8vW0c_dPu8FGZPaU/edit?ouid=108913238464406425154#heading=h.dbwe6vh2hgw0)).
  - **Discussão sobre o OCR e detecção de tipo de documento**: Henrique Luiz Sousa sugeriu que, na pior das hipóteses, a equipe poderia considerar treinar um modelo para identificar o tipo de documento com base no OCR ([00:12:13](https://docs.google.com/document/d/1V1WRZm9lIzw5yrea76Ax8JV9x0c8vW0c_dPu8FGZPaU/edit?ouid=108913238464406425154#heading=h.dbwe6vh2hgw0)). Gustavo Akira Uekita esclareceu que o novo produto da CAF é o OCR para documentos não estruturados, que também identifica o tipo de documento, o que a equipe já desejava implementar ([00:13:16](https://docs.google.com/document/d/1V1WRZm9lIzw5yrea76Ax8JV9x0c8vW0c_dPu8FGZPaU/edit?ouid=108913238464406425154#heading=h.y0d89bx2ev5c)). O produto mais novo da CAF é o "OCR inteligente", que pode ser configurado nos \*templates\*, e Gustavo Akira Uekita planeja testar primeiro o \*verify AI\* e depois discutir o uso do OCR com o time de Fraude ([00:14:24](https://docs.google.com/document/d/1V1WRZm9lIzw5yrea76Ax8JV9x0c8vW0c_dPu8FGZPaU/edit?ouid=108913238464406425154#heading=h.d746phnjcoh0)).
  - **Vantagens de performance do novo OCR da CAF**: O novo produto OCR da CAF é considerado vantajoso por realizar a identificação do tipo de documento e a verificação (verify AI) em uma única chamada. Luiz Morais apontou que isso resulta em menor \*throughput\* e melhor desempenho, sendo superior ao Serasa, que requer duas chamadas separadas. Guilherme Malinski mencionou que notificou o time de Risco sobre o OCR e que está verificando se eles têm planos para utilizá-lo, como na confirmação de endereço para clientes ([00:16:15](https://docs.google.com/document/d/1V1WRZm9lIzw5yrea76Ax8JV9x0c8vW0c_dPu8FGZPaU/edit?ouid=108913238464406425154#heading=h.bscmikop1ali)).
  - **Atualização de telas e escopo do ícone de documentoscopia**: Guilherme Malinski bloqueou a documentação de biometria temporariamente, pois precisa aguardar a definição do time de Risco sobre o OCR. Gustavo Akira Uekita informou que atualizou as telas do time de Trust com as fotos dos membros atuais, mas ainda precisa atualizar os vídeos, que ainda mostram o Henrique Neves e as antigas experiências ([00:17:37](https://docs.google.com/document/d/1V1WRZm9lIzw5yrea76Ax8JV9x0c8vW0c_dPu8FGZPaU/edit?ouid=108913238464406425154#heading=h.v9j2ue5he6ij)). Erika Miwa Takahama confirmou que o Autocot usará a tela de documentoscopia da equipe e criará uma tarefa para tornar o ícone parametrizável ([00:17:37](https://docs.google.com/document/d/1V1WRZm9lIzw5yrea76Ax8JV9x0c8vW0c_dPu8FGZPaU/edit?ouid=108913238464406425154#heading=h.v9j2ue5he6ij)).

### Próximas etapas sugeridas

  - \[Erika Miwa Takahama\] Criar Tarefa: Criar tarefa para tornar o ícone da tela de documentoscopia parametrizável.
  - \[Thiago Lobo Da Silva\] Atualizar Confuência: Incluir dashboard e Golden Signal na página de monitoria do Confluence.
  - \[Luiz Morais\] Revisar Comentários: Revisar comentários nas duas solicitações de pull request (PRs).
  - \[Gustavo Akira Uekita\] Solicitar Revisão: Conversar com pessoal principal para solicitar revisão de Microsoft Kit.
  - \[Gustavo Akira Uekita\] Criar Tarefa: Criar tarefa para implementar limpeza de documentos Trust em caso de erro (enviar delete).
  - \[Gustavo Akira Uekita\] Testar Verify AI: Testar o produto Verify AI da CAF separadamente.
  - \[Gustavo Akira Uekita\] Consultar Fraude: Conversar com a equipe de Fraude para avaliar o uso do OCR.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=S1B2wM9BosIBLzQ398fSDxIYOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 1 de abr. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Gustavo Akira Uekita:** Yeah.  
**Thiago Lobo Da Silva:** Bom dia.  
**Gustavo Akira Uekita:** Bom dia, Thago.  
**Thiago Lobo Da Silva:** Beleza.  
**Guilherme Malinski:** E aí galera, bom dia.  
**Gustavo Akira Uekita:** Tá. Bom dia, Guilherme.  
**Thiago Lobo Da Silva:** Bom dia,  
**Erika Miwa Takahama:** Bom dia,  
**Gustavo Akira Uekita:** B,  
**Guilherme Malinski:** Bom dia.  
**Gustavo Akira Uekita:** Eric.  
**Erika Miwa Takahama:** Eh, Aquira,  
**Gustavo Akira Uekita:** Uma  
**Erika Miwa Takahama:** você chegou a ver se Autocot vai usar a nossa tela para documentoscopia, a de introdução?  
**Gustavo Akira Uekita:** boa pergunta. Vou mandar  
**Erika Miwa Takahama:** Eu posso mandar aqui pro Renan ou o Alcovo,  
**Gustavo Akira Uekita:** mensagem.  
**Erika Miwa Takahama:** não sei. Acho que vou mandar pro Renan. Eu pergunto aqui só porque eu acabei de receber a notificação que o Thiago puxou a tarefa do ícone e é só para garantir que a gente vai cluir ou não esse escopo.  
**Gustavo Akira Uekita:** Hum. É. É, mas seria outra tarefa também. que são é melhor separar para duas tarefas porque  
**Erika Miwa Takahama:** Melhor separar então. Tá,  
   
 

### 00:03:37

   
**Gustavo Akira Uekita:** são são dois eh tecnicamente são quase dois supositórios diferentes. Então  
**Erika Miwa Takahama:** tá. Então, tranquilo. Pode ir.  
**Gustavo Akira Uekita:** é  
**Erika Miwa Takahama:** F tranquilo, Thago.  
**Thiago Lobo Da Silva:** Beleza, gente.  
**Gustavo Akira Uekita:** pode ficar tranquilo, Thaago. São duas implementações bem diferentes. Depois a gente tem que ver para migrar isso, para migrar os dois componentes depois.  
**Erika Miwa Takahama:** Esse é uma um ponto que eu comecei a pensar ontem quando a gente estava no SNC. Eh, não sei se a gente colocou no nosso roadmap também de Q2 essa migração dos componentes pro widgets lá.  
**Guilherme Malinski:** Tá, eu vou fazer o de trust ainda,  
**Gustavo Akira Uekita:** M.  
**Guilherme Malinski:** mas eu eu tinha criado o épico já,  
**Erika Miwa Takahama:** Ah.  
**Guilherme Malinski:** mas aí de fazer.  
**Erika Miwa Takahama:** Eu  
**Guilherme Malinski:** É, o bom é que pelo que eu tinha visto com Aurélio, a gente não precisaria correr muito com isso, né? Para Q1 ali, é mais para Q2 depois. Então tá tranquilo também.  
**Erika Miwa Takahama:** adoraria a gente rever as métricas de fronte e colocar no mixen.  
   
 

### 00:04:59

   
**Erika Miwa Takahama:** Adoraria.  
**Gustavo Akira Uekita:** Nossa, é rever as métricas do front é sempre bom, porque atualmente as métricas do front tão  
**Erika Miwa Takahama:** Nossa, eu acho uma tristeza.  
**Gustavo Akira Uekita:** Eu  
**Erika Miwa Takahama:** Só consigo ver uma semana. Aí o resto sem sumiu tudo os dados.  
**Gustavo Akira Uekita:** já falei, se a gente quiser um histórico do front, a gente não tem. O máximo que temos é uma semana.  
**Erika Miwa Takahama:** Triste.  
**Gustavo Akira Uekita:** E fiquem felizes com uma semana. Antigamente a gente nem isso tinha.  
**Luiz Morais:** Bom dia, pessoal.  
**Gustavo Akira Uekita:** Bom dia, Luiz. Sua tela tá  
**Luiz Morais:** Ah,  
**Gustavo Akira Uekita:** escuras.  
**Luiz Morais:** sorry. Eu deixei desligado aqui a câmera. Liga rapidinho, rapidinho.  
**Gustavo Akira Uekita:** Vamos começando desde pessoal. Deus 5 minutinhos.  
**Thiago Lobo Da Silva:** Bora  
**Gustavo Akira Uekita:** Bora lá,  
**Thiago Lobo Da Silva:** lá.  
**Gustavo Akira Uekita:** Thaago.  
**Thiago Lobo Da Silva:** Boa. Eh, ontem eu PR foi aprovado, né? Mandei para master, acompanhei lá, tudo certo.  
   
 

### 00:06:07

   
**Thiago Lobo Da Silva:** Importei o os testes do Jason. Vou colocar aí na tesc, mas quanto a isso, tudo certo. Aí, ã, peguei esse daí da do design, do redesign, né, do ícone do fluxo de geometria. Aí vou tocar esse cara agora. Qualquer coisa manda lá no grupo porque vocês tem uma dificuldade ali na no trust apps, mas tudo certo, sem impedimentos nenhum por enquanto.  
**Gustavo Akira Uekita:** Eh, beleza. Eh, você colocou os o dash lá no Confuência, tem uma página de monitoria.  
**Thiago Lobo Da Silva:** H. Ah, não, não,  
**Gustavo Akira Uekita:** Depois coloca,  
**Thiago Lobo Da Silva:** eu vou,  
**Gustavo Akira Uekita:** por favor,  
**Thiago Lobo Da Silva:** tá bom,  
**Gustavo Akira Uekita:** que é,  
**Thiago Lobo Da Silva:** eu vou  
**Gustavo Akira Uekita:** eu acho que eu esqueci de colocar na tarefa,  
**Thiago Lobo Da Silva:** vou  
**Gustavo Akira Uekita:** mas é bom, é bom deixar aquela página atualizada com tudo  
**Thiago Lobo Da Silva:** não. Beleza.  
**Gustavo Akira Uekita:** certinho.  
**Thiago Lobo Da Silva:** Inclusive, eu não tinha colocado aquele Golden Signal que eu fiz da outra vez. Vou incluir também lá.  
   
 

### 00:07:09

   
**Gustavo Akira Uekita:** Beleza.  
**Thiago Lobo Da Silva:** Valeu,  
**Gustavo Akira Uekita:** Boa, Luiz. L, você tá mutado.  
**Luiz Morais:** Eu mandei pra Don aquela de adicionar o lapite em injection. Ah, tá até fazendo um médio. Tô até repetindo aqui o m que deu alguma travada aqui no diferente. Eh, aí ontem eu fiz essa do atualizar a chamada do Microsoft do kit de tanto em biometria, também fiz essa outra para atualizar chamada em documentoscopia. Ah, fiz as duas, elas estão em code review. E depois eu puxei essa outra também para adicionar as novas propriedades e as novas e rapidinha também.  
**Gustavo Akira Uekita:** anotações do catalogue.  
**Luiz Morais:** Eu já já subo ela.  
**Gustavo Akira Uekita:** Beleza? Ã, eu coloquei comentários nas duas nos dois PRs. Depois dá uma olhada, por favor.  
**Luiz Morais:** Aham.  
**Gustavo Akira Uekita:** Eh, mas no geral é aquilo mesmo, só algumas coisas de documentação e a eu acho que você confundiu o a brand lá de abriu o PR, que as duas estão com abrir dois PS para biometer.  
**Luiz Morais:** Pode ser, cara,  
**Gustavo Akira Uekita:** Aí eu eu  
**Luiz Morais:** que eu tô treinando um agente.  
   
 

### 00:08:42

   
**Luiz Morais:** Eu tô treinando aqui para fazer paralelo com work tree.  
**Gustavo Akira Uekita:** imaginei e eh eu eu  
**Luiz Morais:** Aí ele às vezes confunde, vai mexer com uma branch e entra no outra.  
**Gustavo Akira Uekita:** imaginei,  
**Luiz Morais:** Eu ten que refinar isso daí para fazer.  
**Gustavo Akira Uekita:** eu coloquei lá o comentário, mas fica tranquilo. Eh, só subiu as só subiu dois P para Mama Brent, não é nada demais,  
**Luiz Morais:** Aham.  
**Gustavo Akira Uekita:** não. É,  
**Luiz Morais:** Nice.  
**Gustavo Akira Uekita:** depois eu depois eu vou conversar, eu acho que eu vou pedir para depois dar uma uma revisada por causa que nossa não é o suficiente lá em Microsoft Kit. Quem tem que aprovar é o pessoal principal para cima. Beleza? Da minha parte, eu tô eu tô fazendo adicionar a chamada de de adição da reelation para quando a gente tiver a lapicionar relation da LAP para aquele documento criado por Trust, tanto em biometria quanto documentoscopia. Eh, eu percebi alguns comportamentos bem estranhos em trusth, que a gente salva o documento, se tiver um erro na quando a gente vai salvar relação, a gente não apaga o documento, ou seja, a gente falha aquele aquela tentativa pro cliente, o cliente vai tentar de novo, vai criar outro documento, mas aquele documento que já foi criado continua continua criado.  
   
 

### 00:10:04

   
**Gustavo Akira Uekita:** Isso gera sujeira e document. Depois eu vou criar uma tarefa pra gente fazer essa limpeza caso em casos de erro, pra gente mandar um delete. Ã, no geral dos testes da CAF, eu tô esperando só uma resposta do fornecedor. Eles habilitaram pra gente o o novo produto no nossa conta de testes. Eu falei para eles que não precisava, que a gente ia checar isso internamente, mas os caras não me ouvam. Eh, também tô esperando eh uma confirmação de que se eu se eu fazer testes nessa no nessa conta de testes não vai contar nada paraa produção. Isso é tudo stage, mas com essa confirmação eu continuo os testes no geral. É isso, pessoal. Vou falar Éca.  
**Erika Miwa Takahama:** É, você sabe se esse novo produto da CAF, certo? Aí eh, a experiência front é diferente da que a gente tinha testado?  
**Gustavo Akira Uekita:** Ah, o novo produto em si é em back end.  
**Erika Miwa Takahama:** É só back, né?  
**Gustavo Akira Uekita:** É só é só back para fazer a verificação de que tipo de comprovante,  
**Erika Miwa Takahama:** Tá  
**Gustavo Akira Uekita:** que tipo de documento foi enviado,  
   
 

### 00:11:19

   
**Erika Miwa Takahama:** perfeito.  
**Gustavo Akira Uekita:** se foi se foi comprovante renda ou residência. Fal  
**Guilherme Malinski:** E aí serve tanto pro SDK quanto para um anexo daí para validar é pros dois cenários.  
**Gustavo Akira Uekita:** isso é só back end.  
**Guilherme Malinski:** Entendi. Ah, não. Então tá  
**Gustavo Akira Uekita:** Então, tipo,  
**Guilherme Malinski:** bom.  
**Gustavo Akira Uekita:** se a gente manda um documento qualquer, vai fazer a checagem lá por parte deles.  
**Guilherme Malinski:** Tá.  
**Gustavo Akira Uekita:** Pode falar,  
**Luiz Morais:** Mas desculpa,  
**Gustavo Akira Uekita:** Luiz.  
**Luiz Morais:** não eh não consegui ouvir na hora que você tava falando, então foi confirmado que eles detectam ser rendendo ou se residência.  
**Gustavo Akira Uekita:** novo produto. Sim, mas só que a gente ainda não tem contratado isso e nem foi validado,  
**Luiz Morais:** É naquele que não tá contratado ainda.  
**Guilherme Malinski:** Eu  
**Gustavo Akira Uekita:** nem foi validado por fraude. Precisaria passar por uma validação de fraude, eh, verificação de contrato, entre outras entre outros pontos para aí sim a gente pensar em implementar isso aqui dentro de casa.  
**Guilherme Malinski:** já pedi pra Risco dar uma olhada lá, tá?  
   
 

### 00:12:13

   
**Gustavo Akira Uekita:** Uhum.  
**Guilherme Malinski:** Acho que eles já tiveram uma reunião ontem lá que eles estão presencial, se eu não me engano, e amanhã eles marcaram comigo 4:45 para provavelmente me falar alguma coisa lá do que eles definiram. Mas pra gente, se até o anexo não vai dar para validar se é uma renda ou uma residência, vai ser bem ruim, sabe? Então eu pedi para eles darem uma corrida lá, tentar ajustar o que já precisa, que daí a gente já tenta nascer com isso, sabe? Porque eu não sei se vai dar para fugir muito, sabe? Eu acho que não tem alternativa,  
**Gustavo Akira Uekita:** Concordo.  
**Guilherme Malinski:** né?  
**Gustavo Akira Uekita:** Eh,  
**Guilherme Malinski:** Mais que de trabalho, acho que tudo bem, a gente a gente só calcula certinho ali quanto tempo a mais vai demorar, passa pra galera e bora para cima.  
**Henrique Luiz Sousa:** Acho que na pior da das hipóteses, a gente pode pensar em treinar, de repente algum modelo para identificar baseado no ACR lá do documento. A gente consegue trazer inteligência do nosso lado para descobrir isso também, né?  
**Gustavo Akira Uekita:** Hum.  
**Henrique Luiz Sousa:** tem o tempo de desenvolvimento aí, né? Mas,  
   
 

### 00:13:16

   
**Luiz Morais:** Interessante.  
**Henrique Luiz Sousa:** né,  
**Gustavo Akira Uekita:** Sei.  
**Henrique Luiz Sousa:** não é o fim do mundo, não, a gente tem recursos, né?  
**Gustavo Akira Uekita:** Pedi pro time de data. Mas assim, pessoal, uma coisa que é legal de a gente implementar esse novo produto desse é que esse  
**Henrique Luiz Sousa:** Да.  
**Gustavo Akira Uekita:** novo produto a gente já tava pensando em implementar mesmo, que seria a parte de OCR, seria o pe documentos não estruturados. Eles falaram que nesse OCR eles identificam o tipo que nem o OCR que tá será  
**Henrique Luiz Sousa:** Pera aí, pera aí. Não sei se eu entendi direito. A CAF no OCR de documentos não estruturados, eles identificam o tipo.  
**Gustavo Akira Uekita:** isso?  
**Henrique Luiz Sousa:** É. E a gente não vai usar o OCR.  
**Gustavo Akira Uekita:** Eh, não tá planejado por enquanto,  
**Henrique Luiz Sousa:** É, tá. Eles é,  
**Gustavo Akira Uekita:** por causa que  
**Henrique Luiz Sousa:** eles falaram que tava que eram um recurso novo, tal, que eles estavam liberando,  
**Gustavo Akira Uekita:** isso  
**Henrique Luiz Sousa:** mas eu acho que vale a gente considerar se se tiver disponível. Aí, ô ô, Gui, também acho que é um outro ponto pra gente fechar lá com o time de fraude, né?  
   
 

### 00:14:24

   
**Henrique Luiz Sousa:** Mas eh do nosso do lado de engenharia, eu entendo que existe o interesse, né, de usar o OCR até para atender os produtos, né, do nosso lado aqui, né,  
**Gustavo Akira Uekita:** Sim. Eh, é tanto que eles já liberaram pra gente em na nossa conta de testes esse produto. Eh, só eh se chamou CR inteligente, eu acho, que aí vai tá tá lá pra gente configurar dentro dos templates. Aí vai, mas primeiro eu vou querer, vou testar o verify AI sozinho, depois fazer a parte do aí sim conversar com o fraude para ver se a gente vai poder utilizar OCR ou não.  
**Henrique Luiz Sousa:** Оa.  
**Gustavo Akira Uekita:** Mas o bom é que é uma parte que a gente já queria fazer,  
**Henrique Luiz Sousa:** Ja.  
**Gustavo Akira Uekita:** né, que é a parte do CR.  
**Guilherme Malinski:** Mais uma dúvida, Gu. Então, não tem sentido eu contratar o outro produto lá.  
**Gustavo Akira Uekita:** Ah, não, que é o outro produto lá é o OCF.  
**Guilherme Malinski:** Ah, tá. Ah, tá.  
**Gustavo Akira Uekita:** Eh,  
**Guilherme Malinski:** Louco, mas não tava no contrato OCR,  
**Gustavo Akira Uekita:** o é que não existia o CR na  
**Guilherme Malinski:** não. Então,  
   
 

### 00:15:33

   
**Gustavo Akira Uekita:** época.  
**Guilherme Malinski:** é para contratar o OCR. Agora entendi.  
**Gustavo Akira Uekita:** É um produto extremamente novo deles, tanto que não tá nem na documentação,  
**Henrique Luiz Sousa:** Tá.  
**Gustavo Akira Uekita:** não existe documentação,  
**Guilherme Malinski:** Entendi.  
**Henrique Luiz Sousa:** Tá.  
**Gustavo Akira Uekita:** exemplos, eu pedi tudo isso.  
**Henrique Luiz Sousa:** Esse outro produto então é o OCR mesmo,  
**Guilherme Malinski:** Ó lá.  
**Luiz Morais:** M.  
**Guilherme Malinski:** E eu aí que entendeu que era o mesmo.  
**Henrique Luiz Sousa:** o que identifica. Eh,  
**Guilherme Malinski:** Mas também tava como fosse  
**Henrique Luiz Sousa:** então eu tinha entendido que eram duas coisas diferentes,  
**Guilherme Malinski:** Sì.  
**Henrique Luiz Sousa:** uma que era um outro produto que fazia ali de repente o verify e identificava e o OCR também. Se o OCR já faz a identificação, já resolve nossa vida.  
**Guilherme Malinski:** M.  
**Henrique Luiz Sousa:** A gente a gente já quer utilizar.  
**Gustavo Akira Uekita:** Sim, é o OCR. OC,  
**Henrique Luiz Sousa:** Aham.  
**Gustavo Akira Uekita:** por isso que eu falei que é muito legal, que a gente já queria usar mesmo.  
**Henrique Luiz Sousa:** Tá.  
**Gustavo Akira Uekita:** O CR é um novo produto, ele tá querendo, na verdade, descobri que o OCR é um novo produto há uns 30 minutos atrás quando o cara me mostrou.  
   
 

### 00:16:15

   
**Henrique Luiz Sousa:** Угу.  
**Gustavo Akira Uekita:** Mas assim, você erre o novo produto, ele identifica o tipo de documento, seria a mesia na mesma chamada que a gente faz atualmente pro verify AI, só o retorno que seria diferente por causa que aí adicionaria tanto a parte do verify AI quanto a parte de identificação. Então a é que lá na CAF funciona a partir de templates, né? Você coloca o template de verificação e aí vai rolar a pipeline deles para fazer a verificação inteira naquela transação. Mas assim, é duas coisas numa cadeada só. A gente já implementoução e  
**Luiz Morais:** É menos, menor troput reduz o truput performa deve performar melhor até,  
**Gustavo Akira Uekita:** verifar. Sim,  
**Henrique Luiz Sousa:** Угуm.  
**Gustavo Akira Uekita:** é melhor até que o Cerasa porque a gente faz duas chamadas diferentes pro Seras. Aqui a gente faz um,  
**Guilherme Malinski:** Não  
**Gustavo Akira Uekita:** eles até falaram para que eles poderiam mostrar pra gente se a gente quisesse.  
**Guilherme Malinski:** demorou. Então, beleza. Go, eu falei lá com o time lá já de risco, então, e já vi lá com eles também se eles vão querer usar o OCR para alguma iniciativa também, tá?  
   
 

### 00:17:37

   
**Guilherme Malinski:** Porque, principalmente lá em alto, a gente tá tentando ver de alguma outra forma de confirmar o endereço desse cliente de outro lugar, sabe? Para já preencher na ficha. Eu tô tô vendo lá como que dá para fazer,  
**Gustavo Akira Uekita:** M.  
**Guilherme Malinski:** né? Porque a gente não sabe ainda a assertividade do CR, se vai dar problema em alguns casos, né? Então a gente tem que ter meio que uma contingência para isso também, para não travar o lead lá na esteira, né? Por mais que vai entrar a formalização lá para fazer algum ajuste gorzone, né? Mas só para mim já ir pensando também, mas só vou aguardar o time de risco, aí eu aviso vocês aqui.  
**Gustavo Akira Uekita:** Beleza.  
**Guilherme Malinski:** Aí eu bloquei, tá, a documentação porque a gente precisa aguardar essa definição ali. Eu vi lá como que fizeram de biometria, que até passou pelas telinhas explicando tudo lá de produto, então vou guardar um pouquinho para terminar, tá?  
**Gustavo Akira Uekita:** Beleza. Falando em telinhas de biometria, eu atualizei a tela de do time de Trust com as nossas carinhas agora. Agora o time tá atualizado. Então,  
**Henrique Luiz Sousa:** Boas.  
**Gustavo Akira Uekita:** se faltou alguém, eu acho que é só pra parte de cima do Henrique. Então eu deixei quieto aí. Eu acho que é de outros, é de outros. Eh,  
**Guilherme Malinski:** อ  
**Gustavo Akira Uekita:** também a gente tem que atualizar os vídeos de Eu tenho que atualizar os vídeos ainda. Tá com a cara do Henrique Neves, mas a gente atualizou alguma hora e também com as novas experiências, né? Tanto a nova experiência do STK de Serasa quanto a parte de biometria também. Eh, mais algum ped, pessoal?  
**Erika Miwa Takahama:** não me respondeu. Eles falaram que vão usar a tela de documentoscopia nossa mesmo.  
**Luiz Morais:** No.  
**Erika Miwa Takahama:** Então, vou criar uma tesquezinha pra gente deixar o ícone parametrizável também.  
**Gustavo Akira Uekita:** Beleza.  
**Erika Miwa Takahama:** M.  
**Gustavo Akira Uekita:** Aí seria aí seria na entrada do do componente, etc.  
   
 

### A transcrição foi encerrada após 00:20:07

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr