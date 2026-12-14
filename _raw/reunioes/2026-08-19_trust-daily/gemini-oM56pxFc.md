# **ð Observações**  

 ago. 19, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA4MTlUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/19IuEHAwaCKSbhiXKILivl5M9pJZZ1oNMStVoM56pxFc/edit?usp=drive_web&tab=t.219pez7o9ihd) 

  
  

### **Resumo**

A reunião cobriu atualizações de infraestrutura e SDKs, finalizando com a definição estratégica de comparação entre fornecedores.  
  
**Progresso de desenvolvimento técnico**  
Testes de Software Development Kit foram concluídos e validações de telas estão em ambiente de stage. A primeira etapa de observabilidade foi finalizada com sucesso.  
  
**Integrações e prioridades atuais**  
A integração de provedores foi submetida para revisão, enquanto a análise de soluções de validação facial foi postergada para após o 3 trimestre.  
  
**Definição de estratégia comparativa**  
O time decidiu utilizar scripts na base histórica para comparar fornecedores, evitando alterações complexas no código. Esta abordagem mantém a integridade da arquitetura atual.

  
  

### **Próximas etapas**

  - \[Guilherme Malinski, Henrique Luiz Sousa\] Alinhar Comparação Fornecedores: Validar com o time de fraude a viabilidade técnica e o escopo para a comparação dos fornecedores de documentoscopia Serasa e Certa.
  - \[Gustavo Akira Uekita\] Enviar Vídeo SDK: Enviar o vídeo de demonstração do SDK iOS para a Erika.
  - \[Gustavo Akira Uekita\] Finalizar Documentação Certa: Finalizar a documentação técnica para o time de pré-produção referente à integração da Certa.
  - \[Guilherme Malinski\] Apresentar Fluxos: Agendar um breve encontro com a Erika para apresentar a solução desenvolvida para os fluxos.
  - \[Guilherme Malinski\] Consultar Ronaldo: Analisar a possibilidade de consultar o Ronaldo sobre os ajustes manuais e observações enviadas pela Ox.

  
  

### **Detalhes**

  - **Fluxos e Assinatura de Contratos (Ectopata)**: Guilherme Malinski relatou que já estruturou os fluxos de trabalho e está desenvolvendo a solução atual. Erika Miwa Takahama ofereceu auxílio sobre a ferramenta Ectopata, utilizada para a assinatura de contratos. Foi discutido que os ajustes manuais e observações atualmente enviados por e-mail representam um processo ineficiente, e Guilherme Malinski planeja verificar com Ronaldo possíveis melhorias para este fluxo ([00:02:16](https://docs.google.com/document/d/19IuEHAwaCKSbhiXKILivl5M9pJZZ1oNMStVoM56pxFc/edit?ouid=108913238464406425154#heading=h.w0xciqn8bjqu)).
  - **Atualizações de Telas CF (Luiz Morais)**: Luiz Morais informou que todas as telas CF estão em fase de validação no ambiente de \*stage\*. Foram realizados quatro \*pull requests\* para tratar de ajustes e da padronização dos protótipos das telas de boas-vindas, processamento e sucesso. Luiz Morais esclareceu que a gravação do vídeo demonstrativo está aguardando a finalização dos últimos dois \*pull requests\*, visto que o tempo necessário para sobrescrever o ambiente de \*stage\* tem sido lento, impedindo a gravação imediata ([00:03:08](https://docs.google.com/document/d/19IuEHAwaCKSbhiXKILivl5M9pJZZ1oNMStVoM56pxFc/edit?ouid=108913238464406425154#heading=h.8jjnolpoyr2q)).
  - **Observabilidade e Infraestrutura como Código (Luiz Morais)**: Luiz Morais confirmou a conclusão da primeira etapa de observabilidade, que envolve o envio de \*tags\* e eventos para o Segment e rastreamento de dados, com o \*pull request\* já aberto. Paralelamente, está sendo conduzida a migração de \*dashboards\* para a infraestrutura como código. Luiz Morais planeja finalizar essa etapa após o lançamento em produção para garantir uma massa de dados mais robusta para a análise ([00:04:56](https://docs.google.com/document/d/19IuEHAwaCKSbhiXKILivl5M9pJZZ1oNMStVoM56pxFc/edit?ouid=108913238464406425154#heading=h.f3pyu08twvu8)).
  - **Orquestrador de Providers e Document Injection (Luiz Morais)**: Luiz Morais está integrando a captura de documentos do provedor Certa ao orquestrador de \*providers\* e já submeteu o \*pull request\* para revisão. A próxima etapa será a atualização do processo de \*document injection\* para unificar o formulário de benefícios, garantindo que o Certa também utilize esta funcionalidade. Luiz Morais confirmou que não existem impedimentos ou bloqueios para essas atividades ([00:06:22](https://docs.google.com/document/d/19IuEHAwaCKSbhiXKILivl5M9pJZZ1oNMStVoM56pxFc/edit?ouid=108913238464406425154#heading=h.xnrbk2e1w89g)).
  - **Testes de SDK e Credenciais (Gustavo Akira Uekita)**: Gustavo Akira Uekita finalizou os testes do SDK para Android e iOS, confirmando que os sistemas estão operacionais. Eles estão preparando um vídeo sobre o SDK do iOS para Erika Miwa Takahama e solicitaram as credenciais de pré-produção. Para facilitar a revisão, Gustavo Akira Uekita dividiu o \*pull request\* original, que continha 28 arquivos, em três partes distintas (JavaScript, Swift e Android) ([00:06:22](https://docs.google.com/document/d/19IuEHAwaCKSbhiXKILivl5M9pJZZ1oNMStVoM56pxFc/edit?ouid=108913238464406425154#heading=h.xnrbk2e1w89g)).
  - **Investigação da Solução de Face Match da Certa**: Guilherme Malinski abordou uma solicitação do time de fraude para avaliar a solução de \*Face Match\* da Certa como uma alternativa ao Serasa. Foi discutida a necessidade de um mapeamento técnico e \*discovery\* para validar a viabilidade da ferramenta. O time concluiu que a documentação técnica é suficiente para essa análise inicial. Ficou acordado que esta iniciativa será priorizada após o terceiro trimestre, pois o foco atual está no fechamento das entregas planejadas e em ajustes de política prioritários ([00:07:59](https://docs.google.com/document/d/19IuEHAwaCKSbhiXKILivl5M9pJZZ1oNMStVoM56pxFc/edit?ouid=108913238464406425154#heading=h.x32vlxlhbhsi)).
  - **Comparação de Documentoscopia entre Certa e Serasa**: Henrique Luiz Sousa trouxe uma demanda do time de fraude para comparar a assertividade das soluções de documentoscopia do Certa e do Serasa. O time debateu se a implementação exigiria alterações de código ou se poderia ser feita via \*scripts\* externos. Discutiu-se que, caso a implementação seja sistêmica, haveria necessidade de ajustes na política para tratar múltiplos resultados de análise para um único \*lead\*, embora o sistema atual já priorize o resultado mais recente com base no \*external ID\* ([00:12:15](https://docs.google.com/document/d/19IuEHAwaCKSbhiXKILivl5M9pJZZ1oNMStVoM56pxFc/edit?ouid=108913238464406425154#heading=h.kxf9v2gbi6a8)).
  - **Definição da Estratégia de Comparação (Certa vs. Serasa)**: Após avaliar as opções, o time definiu que a melhor estratégia é realizar uma reunião com o time de fraude para alinhar os requisitos, o tamanho da amostra e o objetivo do teste. Gustavo Akira Uekita recomendou a execução de \*scripts\* sobre a base histórica da \*manager\* em vez de realizar alterações complexas no código, o que evita inchar a arquitetura do sistema com código que não será mantido a longo prazo. O time entrou em consenso sobre esta abordagem ([00:16:20](https://docs.google.com/document/d/19IuEHAwaCKSbhiXKILivl5M9pJZZ1oNMStVoM56pxFc/edit?ouid=108913238464406425154#heading=h.q01w5cxrokcn)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=e_zIuYsNlbJk-MopFEa5DxIROAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 19, 2026

## **\[Trust\] Daily - Transcrição**

### **00:01:16**

  

**Guilherme Malinski:** E aí, bom dia.

**Erika Miwa Takahama:** Bom dia. Tudo bom?

**Guilherme Malinski:** Bom, em você,

**Erika Miwa Takahama:** E deixa que a galera não entrou.

**Guilherme Malinski:** então tá bom. Falei:

**Erika Miwa Takahama:** Oi.

**Guilherme Malinski:** "Então tá bom". Ele falou que tava bem. Eu falei: "Então tá bom".

**Erika Miwa Takahama:** Então tá ótimo.

**Guilherme Malinski:** Aí, ó.

**Luiz Morais:** Opa,

**Guilherme Malinski:** E aí?

**Erika Miwa Takahama:** E

**Luiz Morais:** você tudo bom?

**Erika Miwa Takahama:** aí?

**Guilherme Malinski:** Bom,

**Luiz Morais:** Pensava que a gente não vinha para

**Guilherme Malinski:** távamos falando

**Luiz Morais:** dele.

**Erika Miwa Takahama:** Ah, você estava em outra agenda.

**Guilherme Malinski:** disso.

**Erika Miwa Takahama:** Ah, não. Ah, tá. Agora entendi.

**Luiz Morais:** Não, não, não. Me atrasei um pouquinho. Aqui não atrasa. até preocupado com cara atrás.

**Guilherme Malinski:** Nossa, lá de Rô Érica, o top é a mesma coisa parando para pensar assim, sabe?

**Erika Miwa Takahama:** Vou, eu não consegui entrar ontem no papo,

  
  

### **00:02:16**

  

**Guilherme Malinski:** Não, de boa. Eu já montei aqui o os fluxo,

**Erika Miwa Takahama:** mas

**Guilherme Malinski:** só tô tentando montar a solução agora.

**Erika Miwa Takahama:** boa. Se quiser ajuda para pensar, a gente pode marcar algo rápido.

**Guilherme Malinski:** Tá, eu marco um tempinho só para te mostrar

**Erika Miwa Takahama:** O ectopata em si.

**Guilherme Malinski:** ali.

**Erika Miwa Takahama:** Ectop a gente usa também assatura de contrato com

**Guilherme Malinski:** Usa,

**Erika Miwa Takahama:** click.

**Guilherme Malinski:** usa. Ele precisa assinar de novo.

**Erika Miwa Takahama:** Verdade.

**Guilherme Malinski:** O problema é aqueles ajustes manuais lá, cara. E as observações que eles mandam para ox,

**Erika Miwa Takahama:** É.

**Guilherme Malinski:** eles têm que mandar. Isso daí é ruim demais. Eu não faço ideia, mas depois eu posso ver com o Ronaldo lá também. Ronaldo deve saber de alguma coisa.

**Erika Miwa Takahama:** vai mandar por e-mail aquele negócio. Achei muito estranho.

**Guilherme Malinski:** É pior que é mesmo.

**Gustavo Akira Uekita:** Ô, bom dia,

**Guilherme Malinski:** E aí,

**Gustavo Akira Uekita:** pessoal.

**Guilherme Malinski:** bom

  
  

### **00:03:08**

  

**Erika Miwa Takahama:** Bom dia,

**Luiz Morais:** Go.

**Gustavo Akira Uekita:** Desculpa,

**Guilherme Malinski:** dia,

**Gustavo Akira Uekita:** eu tava no eu tava na outra agenda lá que tava tava tendo agora as 10, que era o negócio de da o negócio da IA com que tava tendo híbrida de tecnologia que cuida. Aí eu não, aí eu não sabia se ia ter DD ou não.

**Henrique Luiz Sousa:** Tranquilo, não tem, não tem problema não, viu Akira? Eh,

**Luiz Morais:** Ja.

**Henrique Luiz Sousa:** eu acabei não reparando que que que tava com esse conflito e o ideal seria ou a gente fazer a dele assin ou a gente movimentar um pouquinho os horários aqui para poder participar das agendas. Foi falha minha aí.

**Gustavo Akira Uekita:** Não, tranquilo.

**Luiz Morais:** Opa, bora começar aqui.

**Henrique Luiz Sousa:** Bora.

**Luiz Morais:** Dessa ordem aqui hoje. contrário de open. Só tirar essa aqui. Ah, eu a as telas CF já estão todas em validação em stage. Tinha quatro PRs de ajustes ontem. Eh, quebrei em quatro porque tinha vindo em sequências, tinha uma que era de tela e alguns outros de ajustes. E os ajustes eu quebrei ajustes de telas CAF mesmo e também a padronização do protótipo que tinha das telas de boas-vindas, a tela de de pó, tela de sucesso.

  
  

### **00:04:56**

  

**Luiz Morais:** Eu quebrei também porque tava dando muitos arquiv arquivos com 50 PRs. Alguns ainda ficaram com 30 novos, outros 25. Já foram dois PRs, restam apenas dois. Eh, eu não gravei o vídeo ainda porque aqui é lá, o pessoal faz um PR subscreve que tem stage aí para mandar atualização de novo. É meia hora, tá muito lento, então deixar esperar os outros dois PRs, eu gravo direito. Tava testando mais um local roxo, mas loca roxo não roda uma tela. Então tá nesse status aí. Ahã. Eu já peguei outro de observabilidade, mandei um PR também para ajeitar os eventos dos do segment, questões do dat run, etc. já tá com TR aberto. É, em paralelo, isso daqui que eu já tava tocando é são uns e dashboard as code que na verdade migração para infraasa code que lá mandando um przinho para migrar dashboards. Yes. para o código. Eh, mas eu praticamente deixo isso aqui rodando em paralelo. Algo que só passo o olho no que o Cláudio não vê. Estou agora para ficar claro, terminei a questão de observabilidade. Na verdade é a primeira parte, né, de mandar tags, etc.

  
  

### **00:06:22**

  

**Luiz Morais:** Eh, a segunda parte dashboard eu vou deixar para depois de produção porque fica melhor com mais massa de dados. Estou agora incluindo a captura CAF no orquestrador de providers. também já abri o PR aqui, tô fazendo a revisão dele. Ao terminar, vou voltar para esse inource de do pelo do parcel swap do nosso mini app docum na verdade document injection trocar o documento documento injection em benefits lead form para único para benéfit utilizar a certa também em resumo é isso não tem impedimentos sem bloqueios

**Henrique Luiz Sousa:** Pera aí, o banheiro daqui de cima dos outros lados.

**Gustavo Akira Uekita:** Pessoal, ã,

**Henrique Luiz Sousa:** Yeah.

**Gustavo Akira Uekita:** da minha parte eu continuei os testes tanto do Android quanto do iOS. Já finalizei os testes do Android, já finalizei os testes do iOS, tá tudo funcionando da forma que deveria. Vou mandar um vídeo pra Érica sobre o SDK iOS. Eu tenho algumas modificações nas telas. E na parte de da Única em si, eu já pedi as credências a este pródigo. Estou fazendo um documento para eles, né, de pré-pródico e em relação a acompanhar política já tá na mão do time de fraude mesmo. Eu separei o PR em três, tá?

  
  

### **00:07:59**

  

**Gustavo Akira Uekita:** Então tá um PR bem grande, tinha 28 arquivos. Eu vou dividir em três partes. Uma parte pro JS, outra parte pro Swift e outra parte pro Android. Ô, a minha parte é isso.

**Luiz Morais:** Boa, Thagão. Se já entrou aí, entrou não, né?

**Guilherme Malinski:** Não,

**Luiz Morais:** Ele tava com PE.

**Guilherme Malinski:** ainda não.

**Luiz Morais:** Boa. Ele tava com PR, que tava um pouco eh no caminho bem crítico. Aí eu e aqueles fizemos algumas sugestões lá. O final, eu sugeri ele quebrar o PR usando um método lá para poder passar os códigos menos arriscads iniciais. Ele quebrou em três, já fez a revisão do primeiro e já até aprovei esperar de fazer o N para passar os outros dois. Eh, é isso. Pozes, pessoal.

**Guilherme Malinski:** Acho que eu só tô com uma dúvida. O time de fraude eles tinham eh trago para mim, pro Henrique que a certa eles têm uma solução que é de facem match lá dentro do da Certa. É um outro produto de facem match lá que daí daria pra gente também utilizar. Eh, a gente sugeriu para eles fazerem um back test primeiro lá para testar o facem match da certa, ver como que é tal, se faz sentido mesmo a gente tentar implementar alguma coisa do nosso lado.

  
  

### **00:09:33**

  

**Guilherme Malinski:** Mas eles levantaram a necessidade lá de um mapeamento técnico. Eu eu não sei muito bem como que funciona isso. Eu sei que a gente já fez em alguns outros cenários aqui. Primeiro um estudo antes da de toda a documentação técnica lá desse produto e aí a gente passava um parecer lá para eles. É. É. É só pegar mesmo lá o produto que a certa tem, trazer a documentação para dentro do time. A gente consegue fazer esse estudo aqui já. É isso? Ou tem alguma outra dependência que eu preciso

**Gustavo Akira Uekita:** Ah, normalmente quando a gente tá fazendo uma discover técnico,

**Guilherme Malinski:** mapear?

**Gustavo Akira Uekita:** né, a gente pega a documentação e o próprio fornecedor analisa as questões, mas só a documentação já serve. A não ser que tenha algum tipo de impedimento jurídico,

**Guilherme Malinski:** Tá.

**Gustavo Akira Uekita:** aí é outros é outros

**Guilherme Malinski:** Ah, beleza.

**Gustavo Akira Uekita:** quintos.

**Guilherme Malinski:** Então, tranquilo. Eu vou tentar organizar ela, mas não para essa para esse quarter, porque acho que eu quero que a gente feche tudo que a gente tem aqui primeiro para depois a gente olhar para outras coisas ali conforme a gente for liberando as entregas.

  
  

### **00:10:33**

  

**Guilherme Malinski:** Mas beleza, ô Akira, obrigado.

**Henrique Luiz Sousa:** Eh,

**Guilherme Malinski:** Vou deixar já aquela

**Henrique Luiz Sousa:** eu acabei olhando para outra trad aqui e perdi. Qual de qual iniciativa você tá falando,

**Guilherme Malinski:** do facem match da certa que o time de fraude tinha comentado com a gente que eles também têm essa solução para

**Henrique Luiz Sousa:** Gui?

**Guilherme Malinski:** lá pra gente usar ela no lugar do facem match da Serasa quando o Serasa tiver dando problema. Aí lembra que a gente comentou para eles fazerem primeiro um back test?

**Henrique Luiz Sousa:** Boa.

**Guilherme Malinski:** Só que eles tinham levantado uma necessidade lá no fim,

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** que eu até acabei anotando aqui, que eu passei por essa tarefa minha aqui hoje,

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** que é da gente levantar o o mapeamento técnico, né, dessa iniciativa, igual a gente fez com outras iniciativas também, né, para ver se a gente se é realmente viável, se é boa mesmo, enfim.

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** E aí eu só tava vendo com os meninos como que a gente fazia com as outras para eu tentar seguir o mesmo padrão de trazer esse descover técnico pro time, né?

**Henrique Luiz Sousa:** Boa,

**Guilherme Malinski:** Mas boa.

  
  

### **00:11:25**

  

**Guilherme Malinski:** Aí o Akira comentou que normalmente era passado ali,

**Henrique Luiz Sousa:** boa.

**Guilherme Malinski:** né, o a documentação ali certinho dentro de um card,

**Gustavo Akira Uekita:** Угуm.

**Guilherme Malinski:** um épico ali de discovery técnico mesmo. Aí o pessoal conseguia mapear certinho lá as necessidades do daquele

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** produto.

**Henrique Luiz Sousa:** Boa. É,

**Guilherme Malinski:** Mas eu aí eu comentei,

**Henrique Luiz Sousa:** é, é que é que nesse caso a gente já tem o produto rodando,

**Guilherme Malinski:** pode falar, já tem contratado.

**Henrique Luiz Sousa:** né? Então,

**Guilherme Malinski:** É.

**Henrique Luiz Sousa:** é é mais mapear tecnicamente como esse segundo fornecedor se encaixaria na solução, né? Pô, é isso aí.

**Guilherme Malinski:** Boa. E aí eu tava comentando com eles que talvez não entre agora em Q3, porque acho que é legal a gente fechar o que a gente tem ali já planejado, vai dar bastante conflito com política principalmente, né? Então todo o esforço que a gente puder para liberar ajuste em política do nosso lado que a gente precisar fazer,

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** a gente já foca nisso primeiro, depois a gente já tem planejado ali o que dá para ir fazer.

  
  

### **00:12:15**

  

**Henrique Luiz Sousa:** Uhum. Boa. O Vitinho me trouxe uma uma pergunta também que de algo que eles

**Guilherme Malinski:** Ses

**Henrique Luiz Sousa:** estão pensando ali para validar o o para comparar, né, os dois fornecedores de documentoscopia, Serasa e Certa. E ele perguntou se a gente consegue eh quando tiver uma documentoscopia submeter pros dois fornecedores para que eles possam comparar as respostas, os resultados. Aí eu até comentei, fal, a gente vai precisar estudar e tem algum desenvolvimento do nosso lado para garantir que isso aconteça, né? Porém, e eu fiquei preocupado com relação às políticas, né? Talvez tenha que alterar a política, alguma coisa assim, para ela saber lidar com isso também, né? Aí,

**Luiz Morais:** E e o K que não vai aumentando.

**Henrique Luiz Sousa:** oi.

**Luiz Morais:** O K não vai aumentando, não fazendo duas análises,

**Henrique Luiz Sousa:** É,

**Luiz Morais:** provavelmente vai pagar o

**Henrique Luiz Sousa:** é só então é que eles querem validar o quem

**Luiz Morais:** dobro.

**Henrique Luiz Sousa:** quem é mais assertivo, sabe?

**Luiz Morais:** Ah, seria só teste,

**Henrique Luiz Sousa:** Quem tem respostas melhores,

**Luiz Morais:** né? Só em fase de teste,

**Henrique Luiz Sousa:** seria durante uma fase.

  
  

### **00:13:17**

  

**Luiz Morais:** né?

**Henrique Luiz Sousa:** E mas eu não sei se vale a pena a gente mexer em código ou se vale a pena a gente fazer por fora uma passou pelo Sera, a gente manda a requisição paraa certa,

**Luiz Morais:** mandar de novo,

**Henrique Luiz Sousa:** sabe?

**Luiz Morais:** né? É porque faz sentido mandar o mesmo,

**Henrique Luiz Sousa:** É.

**Luiz Morais:** porque quando manda diferente ali, às vezes a qualidade é diferente também, né? pode ter fatores que falsos

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** pensando em pensando em fluxo de alto,

**Luiz Morais:** positivos.

**Gustavo Akira Uekita:** né? Eh, além dos benefícios, né? pensando mais no fluxo de alta, é mais fácil de fazer por causa que os a gente já teria o documento, já teria a parte do da parte da manager também.

**Henrique Luiz Sousa:** Че?

**Gustavo Akira Uekita:** Então a gente poderia mandar isso em questão de o evento foi de ser a gente manda para certo, etc. Não seria tão difícil. A questão mais é quando a gente tá falando de documentoscopia digital, mas eu acho que eles não vão querer nesse

**Henrique Luiz Sousa:** Acho que a digital não entraria,

**Gustavo Akira Uekita:** sentido.

**Henrique Luiz Sousa:** né? M.

  
  

### **00:14:21**

  

**Guilherme Malinski:** A gente só conseguiria fazer isso depois da política de documentoscopia da certa pronta, né?

**Gustavo Akira Uekita:** Sim.

**Guilherme Malinski:** Aí não teria nenhum outro ajuste em política, pelo que eu vejo, porque a gente mandaria paraa Serasa. Já tem o driver da Serasa que recebe o resultado. Quando eu enviasse o documento para certa validade, ele também me traria o resultado lá na política separada da de documentoscopia

**Henrique Luiz Sousa:** Eh,

**Guilherme Malinski:** também.

**Henrique Luiz Sousa:** tem um ponto de como a política eh lidaria, né, com dois resultados de documentoscopia para um lead, que uma a gente executou pelo Sera,

**Guilherme Malinski:** Thank

**Henrique Luiz Sousa:** emitiu Yeah. evento decision coletor. A gente executa pela certa, gera o evento, decision coleta de novo. Então, a aquela lap vai ter dois anaid lá, idis de análise. Aí com esses dois, como que a política sabe com qual ela tem que lidar? Então ele,

**Gustavo Akira Uekita:** Eh,

**Henrique Luiz Sousa:** eu entendo que precisaria algum ajuste do lado deles.

**Gustavo Akira Uekita:** não, eu entendo que é bom conversar, mas que eu lembre, eles pegam pelo external ID, eles fazem a pesquisa, né, e eles pegam o primeiro sempre.

  
  

### **00:15:28**

  

**Gustavo Akira Uekita:** Então eles esperavam, eles sempre esperam que o mais novo, né, entre aspas, esteja na frente.

**Henrique Luiz Sousa:** Ah, boa. Então, acabaria abstraindo aí.

**Gustavo Akira Uekita:** Isso.

**Guilherme Malinski:** É,

**Gustavo Akira Uekita:** Tanto que esse era um problema com

**Guilherme Malinski:** aí é aí para montar esse relatório lá para eles,

**Henrique Luiz Sousa:** Uhum. Yeah.

**Gustavo Akira Uekita:** biometria.

**Guilherme Malinski:** eles puxariam o resultado da daquela lapos dois que teve, porque independente, né, qual que vai usar na tomada de decisão ali também, né, pelo que eu entendo, né, se for único ou serás último, o resultado é o que ia seguir normalmente. num dia normal, né? Se fosse. É, então não, legal. Eu acho que Ô, ô, Henrique,

**Gustavo Akira Uekita:** Да.

**Guilherme Malinski:** eu vou sei se faz sentido chamar o o Vitinho e o pessoal de Decision pra gente conversar junto, só para garantir que seria isso mesmo. Mas acho que isso daí dá para fazer mais tranquilo, né? sem ter muito desenvolvimento do nosso lado, a gente faria só aquele que uma vez que a gente tem algum evento emitido ali de que fez a documentoscopia em algum

  
  

### **00:16:20**

  

**Henrique Luiz Sousa:** Угуm.

**Guilherme Malinski:** fornecedor, ele emitir para enviar pro outro também para pedir análise, né? E aí o ponto que a gente teria que validar era só se lá no driver ele seguiria com o último resultado que foi disponível, né, o mais novo, aí ter algum método para eles compararem lá dentro, né, alguma consulta,

**Henrique Luiz Sousa:** É,

**Guilherme Malinski:** sei lá.

**Gustavo Akira Uekita:** Угуm.

**Henrique Luiz Sousa:** é, tem alguma alteração do nosso lado, tá? Para para garantir isso, sim. Se a gente for fazer sistemicamente, tem alteração. Se a gente for fazer só a chamada por fora, eh, tem algum script, alguma coisa que a gente tem que execitar. Então tem algum eh tem ação, tá? No que a gente vai fazer aí acho que vale bater um papo,

**Guilherme Malinski:** Так.

**Gustavo Akira Uekita:** Sì.

**Henrique Luiz Sousa:** a gente bater um papo na próxima agenda com o time de fraude lá e alinhar esse esse essa solução com eles e ver o melhor caminho para seguir, quanto tempo que eles querem rodar, qual é a amostra que eles querem comparar, né? Aí dependendo de como for, a gente já pode inclusive pegar toda essa pegar numa base histórica do da da manager e já submeter paraa certa para eles terem a comparação, entendeu?

  
  

### **00:17:39**

  

**Henrique Luiz Sousa:** Não precisaria nem esperar entrar em produção e chamar os dois. É mais, é, é mais a gente alinhar com eles a necessidade primeiro, né, para pensar no melhor caminho.

**Guilherme Malinski:** Uhum.

**Henrique Luiz Sousa:** M.

**Guilherme Malinski:** Bom, eu vou anotar aqui na pauta lá da agenda e eu não esqueço de falar também.

**Luiz Morais:** Se não for algo recorrente, Acho que para.

**Guilherme Malinski:** Так.

**Luiz Morais:** até a gente criar uma depoionar isso aí, pegar uma quantidade de amostra que mandou para um e mandar para outro,

**Gustavo Akira Uekita:** Assim,

**Luiz Morais:** gerar o relatóiozinho para não ficar fazendo dentro código inchado dentro do do sistema para algo que se não for usado futuramente, né?

**Gustavo Akira Uekita:** é mais válido fazer um script por fora do que a gente mexer no código dentro, fazer deploy, deixar o código meio sujo,

**Luiz Morais:** Eh,

**Gustavo Akira Uekita:** entre aspas, né?

**Luiz Morais:** eh, se não rodar um script por fora, algo que alguma questão de infra bloqueio, a gente pode mandar algum end point interno da gente, acesso da gente para que puxe, porque ele já tem todos os os acessos, endes ou mesmo sessões, coisa do do firewall e tudo, né? É depender dos desafios que às vezes a gente rodar o script de outro lugar pode ter impedimentos, mas não seria recomendável a gente ficar inchando a nossa arquitetura para fazer algo que a gente não vai ficar usando e já tá bem complexo e é muita coisa que roda eternamente.

**Gustavo Akira Uekita:** Ah, ah, mas esse eh mas só respondendo em questão dos scripts, os scripts em si funcionam bem. Eh, normalmente não temos nenhum tipo de bloqueio, eh, principalmente com a CAF. A gente já testou bastante script COCAF, então se puder ser uma base histórica e fazer a comparação na base histórica, seria o melhor caminho possível pra gente.

**Henrique Luiz Sousa:** Beleza, gente,

**Guilherme Malinski:** Fechou.

**Gustavo Akira Uekita:** Fechou.

**Guilherme Malinski:** Valeu, galera.

**Henrique Luiz Sousa:** fechado.

**Guilherme Malinski:** Bom trampo aí.

**Henrique Luiz Sousa:** Valeu, gente.

**Erika Miwa Takahama:** Valeu,

**Gustavo Akira Uekita:** Só não trabalho.

**Erika Miwa Takahama:** pessoal.

**Luiz Morais:** pessoal,

**Guilherme Malinski:** Eu não.

**Luiz Morais:** bom dia.

  
  

### **A transcrição foi encerrada após 00:19:40**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr