# **ð Observações**  

 out. 16, 2026

## **\[URGENTE\] - redução no leadtime de proposta Consig**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Flávio Costa Schechter](mailto:flavio.costa@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Caio Quini](mailto:caio.quini@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [~~Felipe Dias~~](mailto:felipe.dias@creditas.com)

Anexos [\[URGENTE\] - redução no leadtime de proposta Consig](https://calendar.google.com/calendar/event?eid=N20zdDk1YjltdDhhdDA4NWVyYmh2YzI1YWEgYW5hLmx1Y2lhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1gezzPi757fb1-RPLZF1LOht2hVz__1rAl9sALgABM4Y/edit?usp=drive_web&tab=t.7d0r3fjdbrpe) 

  
  

### **Resumo**

Reunião abordou automação e gargalos e otimizações de desempenho.  
  
**Automação de Pull Requests**  
Discussão sobre pull requests automatizados revelou forte resistência cultural da equipe.  
  
**Otimização de Consignado**  
Otimizações reduziram o tempo de processamento de propostas para 5 segundos.  
  
**Revisão Arquitetural Futura**  
Definida revisão arquitetural para alcançar novas metas de desempenho.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Revisão arquitetural para redução de latência** A proposta de reescrever a arquitetura do fluxo de propostas de consignado para viabilizar metas de tempo menores foi debatida e deixada pendente para alinhamento posterior com stakeholders.

  
  

### **Próximas etapas**

  - \[Ana Lucia\] Resumir Reunião: Compilar as informações e os resultados discutidos na reunião utilizando a transcrição para formalizar o documento da pauta.
  - \[Aurelio Saraiva\] Analisar Tempos: Executar o processo de comparação de tempos para fornecer insumos sobre os impactos dos ajustes recentes realizados na plataforma de decisão.
  - \[Ana Lucia\] Comunicar Ricardo: Explicar ao Ricardo a necessidade de abrir uma nova frente de trabalho focada na revisão da arquitetura para obter reduções adicionais de tempo.
  - \[Aurelio Saraiva\] Implementar Métricas: Publicar no Data Dog o tempo exato do envio da proposta ao serviço Dataprev para permitir a geração de alertas de anomalias.

  
  

### **Detalhes**

**Automação de Pull Requests para Testes e Barreiras Culturais**: Eduardo Costa questionou se seria possível avançar no curto prazo para implementar pull requests que inserem apenas testes com merge automático. Aurélio Saraiva sugeriu aprimorar o analisador de pull requests para estabelecer uma estrutura de aprovação baseada em classificação, permitindo o merge automático mediante a aprovação de um agente e contornando bloqueios humanos e do CNER. Eduardo Costa relatou que há diversos pull requests pendentes do zelador focados em cobertura de teste e otimização que a equipe não revisa ([00:00:09](https://docs.google.com/document/d/1gezzPi757fb1-RPLZF1LOht2hVz__1rAl9sALgABM4Y/edit?ouid=108913238464406425154#heading=h.q68xqz8l3i19)). Ana Lucia apontou que os times demonstram receio e apego ao modelo tradicional de aprovação humana, preferindo manter o processo por falta de confiança. Aurélio Saraiva concordou que o fator humano e a manutenção de processos conhecidos pesam mais do que a viabilidade técnica ([00:02:18](https://docs.google.com/document/d/1gezzPi757fb1-RPLZF1LOht2hVz__1rAl9sALgABM4Y/edit?ouid=108913238464406425154#heading=h.b9sfjw7gbcvd)). Eduardo Costa sugeriu implementar automações para identificar falhas e realizar reversões automáticas para gerar segurança em entregas de baixo risco, ao que Aurélio Saraiva respondeu que tal medida removeria justificativas, evidenciando a resistência estritamente humana ([00:03:39](https://docs.google.com/document/d/1gezzPi757fb1-RPLZF1LOht2hVz__1rAl9sALgABM4Y/edit?ouid=108913238464406425154#heading=h.anwwcam1k6jr)).

-----

**Gargalos de Processamento e Otimização na Plataforma de Decisão**: Ana Lucia repassou os tópicos enviados por Flávio Costa Schechter e questionou sobre discussões de teste AB mencionadas por Caio Quini, com Caio Quini esclarecendo que o teste AB não impacta a pauta principal. Aurélio Saraiva pontuou que o maior gargalo de tempo reside na estrutura de decisões e políticas, tornando as otimizações na camada de modelo quase irrelevantes ([00:04:49](https://docs.google.com/document/d/1gezzPi757fb1-RPLZF1LOht2hVz__1rAl9sALgABM4Y/edit?ouid=108913238464406425154#heading=h.3uaz51c7mtm9)). Ana Lucia e Aurélio Saraiva concordaram com essa avaliação. Eduardo Costa informou que atualizações na plataforma de decisão foram publicadas às 16h do dia anterior e apresentou um dashboard listando as etapas das propostas de consignado para mensurar o impacto ([00:05:51](https://docs.google.com/document/d/1gezzPi757fb1-RPLZF1LOht2hVz__1rAl9sALgABM4Y/edit?ouid=108913238464406425154#heading=h.lc3d3v80yucw)).

-----

**Resultados da Otimização de Desempenho em Propostas de Consignado**: Eduardo Costa apresentou uma redução expressiva de aproximadamente 10 segundos no tempo de processamento das propostas de consignado ([00:05:51](https://docs.google.com/document/d/1gezzPi757fb1-RPLZF1LOht2hVz__1rAl9sALgABM4Y/edit?ouid=108913238464406425154#heading=h.lc3d3v80yucw)). O problema decorria do fato de que a política de alta volumetria concorria com outras configurações em uma fila interna de processamento antes de alcançar o Crivo, gerando tempos totais de até 15 segundos ([00:06:56](https://docs.google.com/document/d/1gezzPi757fb1-RPLZF1LOht2hVz__1rAl9sALgABM4Y/edit?ouid=108913238464406425154#heading=h.3pzei5nb4dwx)). Após a otimização, o tempo total estabilizou entre 5 e 6 segundos, enquanto a plataforma de decisão isolada (incluindo o Crivo) passou a registrar cerca de 3,5 segundos ([00:08:02](https://docs.google.com/document/d/1gezzPi757fb1-RPLZF1LOht2hVz__1rAl9sALgABM4Y/edit?ouid=108913238464406425154#heading=h.bubew05zodow)). Eduardo Costa destacou que reduções adicionais de 5 para 4 ou 3 segundos demandarão um esforço maior. Aurélio Saraiva se comprometeu a rodar o mesmo processo analítico para validar o impacto dessa janela de tempo ([00:09:07](https://docs.google.com/document/d/1gezzPi757fb1-RPLZF1LOht2hVz__1rAl9sALgABM4Y/edit?ouid=108913238464406425154#heading=h.qlfk0dsl9yhu)).

-----

**Métricas do Crivo e Antecipação de Validação de CPF via Driver ZIP Online**: Flávio Costa Schechter apresentou as médias de tempo do Crivo, registrando 5,6 segundos em setembro, 5,1 segundos em agosto e 2,9 segundos no período atual ([00:09:07](https://docs.google.com/document/d/1gezzPi757fb1-RPLZF1LOht2hVz__1rAl9sALgABM4Y/edit?ouid=108913238464406425154#heading=h.qlfk0dsl9yhu)). Flávio Costa Schechter detalhou uma entrega programada para o final de outubro centrada no driver ZIP Online para validação de CPF, que consistirá em antecipar consultas para a pré-qualificação ou alterar regras de política, assumindo riscos calculados para otimizar o fluxo ([00:10:26](https://docs.google.com/document/d/1gezzPi757fb1-RPLZF1LOht2hVz__1rAl9sALgABM4Y/edit?ouid=108913238464406425154#heading=h.v8me7eg3fac1)) ([00:12:26](https://docs.google.com/document/d/1gezzPi757fb1-RPLZF1LOht2hVz__1rAl9sALgABM4Y/edit?ouid=108913238464406425154#heading=h.785l2lz22g3e)). Ana Lucia questionou os ganhos de tempo obtidos ao transferir essas consultas para a pré-qualificação. Flávio Costa Schechter explicou que a consulta de regularidade de CPF junto à Receita Federal será antecipada e pré-carregada de forma similar aos dados de pessoa jurídica, mudando o local do problema e combinando a antecipação com a substituição de fornecedor e ajuste de regras para mitigar o excesso de conservadorismo de risco na esteira ([00:11:28](https://docs.google.com/document/d/1gezzPi757fb1-RPLZF1LOht2hVz__1rAl9sALgABM4Y/edit?ouid=108913238464406425154#heading=h.b3nf8x9v3lad)).

-----

**Metas de Desempenho, Revisão Arquitetural e Monitoramento de Anomalias no Dataprev**: Ana Lucia estabeleceu a meta de 5 segundos para todo o fluxo de filtros e processamento. Aurélio Saraiva ponderou que sua análise aponta um limite estrutural mínimo de 7 segundos na arquitetura atual, sendo necessárias modificações arquiteturais em camadas assíncronas para alcançar patamares inferiores ([00:14:37](https://docs.google.com/document/d/1gezzPi757fb1-RPLZF1LOht2hVz__1rAl9sALgABM4Y/edit?ouid=108913238464406425154#heading=h.hkwxlpbbp54v)). Eduardo Costa ressaltou a necessidade de cruzar os dados com as análises de Aurélio Saraiva e instituir alertas de negócio para prevenir regressões no tempo de processamento ([00:15:49](https://docs.google.com/document/d/1gezzPi757fb1-RPLZF1LOht2hVz__1rAl9sALgABM4Y/edit?ouid=108913238464406425154#heading=h.fqmx5n4jd1y0)). Caio Quini avaliou que a meta de tempo não deve parecer arbitrária, mas sim o resultado de uma redução estruturada (de 15 para 7 e em seguida para 5 segundos) ([00:17:15](https://docs.google.com/document/d/1gezzPi757fb1-RPLZF1LOht2hVz__1rAl9sALgABM4Y/edit?ouid=108913238464406425154#heading=h.wwh3qytirj8)). Ana Lucia concluiu que, para obter reduções mais expressivas, será necessário abrir uma frente de trabalho voltada à revisão arquitetural no próximo ano, alinhando o tema com Ricardo e Massuk ([00:19:20](https://docs.google.com/document/d/1gezzPi757fb1-RPLZF1LOht2hVz__1rAl9sALgABM4Y/edit?ouid=108913238464406425154#heading=h.v72otijvkya4)). Para aprimorar o monitoramento, Aurélio Saraiva encarregou-se de implementar no Datadog a medição exata do tempo de envio das propostas para o serviço Dataprev (com rastreio até o retorno HTTP 200 da API), esclarecendo que o tempo de exibição final na tela do cliente está fora do escopo de controle de rastabilidade da equipe ([00:20:24](https://docs.google.com/document/d/1gezzPi757fb1-RPLZF1LOht2hVz__1rAl9sALgABM4Y/edit?ouid=108913238464406425154#heading=h.abrglb5y0fgb)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=uBTmXY_yyVo1a5Lan0uwDxIYOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 16, 2026

## **\[URGENTE\] - redução no leadtime de proposta Consig - Transcrição**

### **00:00:09**

  

**Rodrigo Silva De Carvalho:** Bom dia,

**Aurelio Saraiva:** Bom dia, M.

**Eduardo Costa:** E aí, bom dia,

**Aurelio Saraiva:** Eh, bom dia.

**Rodrigo Silva De Carvalho:** Bom dia, Eduardo.

**Eduardo Costa:** Oré, você acha que no curto prazo a gente conseguiria avançar para ter aqueles PRs que só inserem teste com merge automático. Ah.

**Aurelio Saraiva:** Eh, sim. Eh, tava trabalhando uma forma aí de como que a gente melhora o por request analizer, né, pra gente ter alguma estrutura de aprovação ali assim baseada em algum tipo de classificação de PR, sabe? Os PR não precisar de aprovação humana, que o maior problema ali é o CNER, né, que impede o bloqueio do PR, né?

**Eduardo Costa:** Uhum.

**Aurelio Saraiva:** ter que entender essa dinâmica de como é que a gente faz para para liberar o merge automático, né?

**Eduardo Costa:** Eu

**Aurelio Saraiva:** Só com a aprovação do de um agente.

**Eduardo Costa:** tava falando pro Aurélio que ontem eu tava revisando os PS pendentes e tinha muitos PS do zelador que o time não viu, sabe? Eh, e eram coisas simples, era aumentando cobertura de teste, fazendo uma otimização, etc.

  
  

### **00:02:18**

  

**Eduardo Costa:** Aí eu acho que tem ideias, né? ou de como classificar um PR e saber que ele é legível a seguir automático, porque tá bem seguro, ou até de engajamento dos times,

**Aurelio Saraiva:** Eh,

**Eduardo Costa:** tal, de eh incentivar que o pessoal faça essa revisão. No.

**Aurelio Saraiva:** essa

**Ana Lucia:** Eu vejo que o time ainda tem muito medo do liberal automático, né? ali na plataforma de Catal Collections fez, o menino lá, o Mateus postou no LinkedIn, aí o Murilo soltou mensagem ontem falando que eles fizeram, mas eles sempre deixam bem explícito que sempre tem uma aprovação humana. Eu acho que tem um misto de um apego do trabalho, eh, como ele era e um receio. Eu acho que as pessoas, os times ainda não tão com, não se sentem confiantes, né?

**Aurelio Saraiva:** É, eu acho que esse ponto aí de a confiança da pessoa, tipo, manter o processo dela, porque ela que o que é o que ela conhece, né? Eh, pesa mais do que do que ponto será que realmente poderia emergir automático, né? Eu acho que pesa é o fator humano aí muito mais do que outro.

  
  

### **00:03:39**

  

**Eduardo Costa:** Será que o pessoal iria se sentir seguro se tivesse aquela automação que a gente já falou do tipo identificar falhas anomalias, fazer haback automático? Porque aí você poderia falar, eu tô entregando coisas automáticas que tem baixo risco, mas se der algum problema, eu também sei reverter. Não sei, pode ser uma opção.

**Aurelio Saraiva:** É, eu acho que isso vai facilitar, tá? Ele vai, eu acho que na verdade ele acho que não facilitar, ele vai, ele vai remover uma, o uma desculpa da, da, da da da falha da da conversa. Aí vai sobrar outra, né? Que é só falta humano. Mas falamos depois aí.

**Ana Lucia:** E aí, tudo bom? Acho que temos quórum mínimo. Bom dia. Tudo bom, gente? Desculpa, mas eu falei que eu ia ser chata. Se não tivesse interação, eu chamava a reunião. Eh, então, pra gente só repassar, o Fláviomandou várias coisas ali. Do que eu entendi, na verdade, nada foi executado. Eh, tem um PR que foi aberto, tem algumas coisas aqui.

  
  

### **00:04:49**

  

**Ana Lucia:** Eu troquei até uma mensagem aqui com o Thiago só para eu tentar me achar um pouco mais aqui nessa questão que o Fláviomandou e aí depois eu vou vendo aqui com o Fláviodo nosso lado aqui. Aí ele questionou o lance do tcha B, Caio. Aí eu me perdi ali no questionamento do Tcha B. M.

**Caio Quini:** Aí, isso, bom dia. Primeiro, mas aí isso aí descambou para um um outro lado que eu acho que não afeta nada do que a gente tá falando, mas assim sobre se a gente deveria usar o teste AB do jeito que a gente tá usando na com a ferramenta lá, mas acho que isso não impacta o que a gente tá discutindo aqui. É mais apareceu a conversa e seguiu para esse lado, tá?

**Aurelio Saraiva:** É,

**Ana Lucia:** Tá bom.

**Aurelio Saraiva:** mas um ponto que que eh é que assim o nosso maior gargalo em termos de de tempo, ele ele ainda tá na estrutura de de e na

**Ana Lucia:** Tá na decisão em Dine e política.

**Aurelio Saraiva:** e política, né?

**Ana Lucia:** Sim,

  
  

### **00:05:51**

  

**Aurelio Saraiva:** Então assim,

**Ana Lucia:** sim.

**Aurelio Saraiva:** qualquer qualquer otimização que a gente faz ali na na camada de modelo ali, né, para sei lá, retornar mais rápido, o ganho ali é quase irrelevante,

**Ana Lucia:** é pequena.

**Aurelio Saraiva:** né?

**Ana Lucia:** Uhum.

**Aurelio Saraiva:** É.

**Ana Lucia:** Não concordo. Só tô meio que repassando o que a gente discutiu ali mesmo, mas eu concordo com você. Aí da decisão engin o Eduardoaté respondeu ontem ali que o pessoal ontem às 4 da tarde subiu algumas mudanças, né? a gente consegue trazer o que que mudou e uma expectativa de de melhora, o quanto que a gente espera de melhora com essas mudanças.

**Eduardo Costa:** Então eu hoje de manhã eu coloquei lá no canal Template Time Proposta, eu aproveitei para criar um dashboard eh que ele listou as principais etapas do de proposta de consignado. E aí dá para ver e a mudança de otimização aqui na plataforma de decisão, o resultado assim foi muito expressivo, assim, foi dá para dizer que foi uns 10 segundos de redução de tempo. Eh, isso é bom e ruim, né?

  
  

### **00:06:56**

  

**Eduardo Costa:** É bom porque a gente conseguiu achar uma oportunidade, mas é ruim que realmente era um gargalo grande ali no processamento. Hoje de manhã a gente vai publicar a release dizendo sobre essa otimização que foi feita na plataforma, mas basicamente era um problema de otimização porque como essa política ela tem uma volumetria alta e tudo isso é antes de chegar no crio, tá? é plataforma de decisão mesmo. Então, como ela tem uma volumetria alta e a gente tem algumas filas ali de prioridade, esse processamento ele não tava com a devida prioridade, ele concorria com outras coisas e outras configurações. Então, ele meio que entrava numa fila interna de processamento. Quando o consignado pedia para executar essa política, a gente não começava a executar na hora. A gente ele entrava ali numa fila de processamento interno e às vezes demorava esses vários segundos. Então assim, pelos gráficos que a gente viu, o primeiro ali gráfico, ele é o todo que foi que tava sendo medido. E aí o todo da parte de proposta ali de time tava demorando mais de 10 segundos, tava chegando a uns 15 segundos.

  
  

### **00:08:02**

  

**Eduardo Costa:** E aí depois que a gente fez essa entrega, aí ficou bem estável assim a linha entre 5 e 6 segundos. E o segundo gráfico é só da parte da plataforma de decisão ali. Então, na plataforma de decisão agora como um todo, tá demorando ali uns 3 segundos e meio e dentro desses 3 segundos e meio está o crivol, né? Eh, que eu não cheguei a olhar para isso, mas deve ser um valor baixo ali, não sei se é 2 segundos, alguma coisa assim. Então eu concordo com o que o Aurélio falou que até antes, né, eu via como a maior oportunidade de fato era nesse pedaço. Eh, e a gente vai seguir acompanhando ao longo do dia. Eh, eu sei que o principal monitoramento que o time de negócios usa lá em consignado, ele é D-1, né, que fica lá no Quicksite. É, como essa entrega foi feita ontem às 4 da tarde, talvez a gente possa ver se já refletiu para eles também a partir desse horário. Mas a princípio é isso, a gente vai seguir monitorando ao longo do dia.

  
  

### **00:09:07**

  

**Aurelio Saraiva:** É, eu posso também rodar o o mesmo processo que eu fiz aqui, tá, para analisar o tempo ali, né, com essa janela e tentar ver se a gente tem alguma melhora também, tá? Para ver se eu não consegue ver ver esse impacto, né?

**Eduardo Costa:** É, e aí eu acho que assim, se de fato manter isso e os números realmente estão corretos, a gente ainda tem oportunidade de redução e nesses outros passos aí de modelo da política criou, às vezes as integrações com a data prév, mas eu acho que vai ser mais difícil ter um resultado tão expressivo. Então, digamos que a gente saiu de 15 para cinco. Talvez agora do cinco para ir pro quatro e pro três vai ser um trabalho maior, né?

**Aurelio Saraiva:** Угу.

**Eduardo Costa:** ainda possa ter sim oportunidade de mais otimização.

**Flávio Costa Schechter:** Eh, deixa eu tentar falar aqui, desculpa aí, mas tem um pequeno caus acontecendo aqui na meu background, tá? Eh, tá difícil aqui. Eh, a gente vinha, pelos números que a gente pega aqui do crio, a gente vinha numa média de cinco e alguma coisa nos últimos meses e outubro e até o agora a gente tá em do 2,9.

  
  

### **00:10:26**

  

**Flávio Costa Schechter:** Acho que entra.

**Ana Lucia:** Tava em quanto,

**Flávio Costa Schechter:** Até botei no chat aqui do cinco.

**Ana Lucia:** Flávio?Perdão.

**Flávio Costa Schechter:** É o cinco. Pera aí, deixa eu te dar o número exato, né? 5,6 em setembro. 5,1 em agosto.

**Ana Lucia:** E agora tá em 2.9.

**Flávio Costa Schechter:** Famoso até em 2.9 que eu acho que é o que entra no número do Edu. Faz sentido dos 3,5 que tá vendo, 29 seria do crio. Aí a gente tem previsto para outubro ainda uma entrega que a gente acha que é a que vai fazer mais diferença, que pode fazer mais diferença, que é é em relação lá ao um driver da ZIP online, que é o driver que a gente usa para validar CPF, seja eh antecipando para préq. Aí a gente já começou a conversa, não sei quem daí tá envolvido, mas a ideia já foi posta. Eh, seja fazendo mudança de política mesmo, assumindo o risco, mexendo em fluxo, porque no final das contas

  
  

### **00:11:28**

  

**Ana Lucia:** Mas o que que a gente ganha em termos de tempo levando para PPQ? Isso é uma dúvida que eu tenho, tá? Porque o fluxo da proposta é a préqor.

**Flávio Costa Schechter:** na Lud, homens não sabem fazer duas coisas ao mesmo tempo. Homens com filhos sabem. Então eu tô ouvindo você aqui e ouvindo, falando com ele ali, tá?

**Ana Lucia:** Ah, tá bom. Não, o que eu tô falando é quando a gente fala de ganho de tempo, o que tirar coisas do crio para préq nos ajudam. Por que, minha dúvida?

**Flávio Costa Schechter:** Por quê não?

**Ana Lucia:** porque O tempo da proposta é tudo,

**Flávio Costa Schechter:** Perfeito, já perfeito,

**Ana Lucia:** né?

**Flávio Costa Schechter:** perfeito, perfeito. E a gente vai antecipar a consulta, mas não ao mesmo, ao mesmo fornecedor, porque a informação que a gente pega com esse driver é de regularidade de CPF. São informações que a gente tem sem atualização muito real time, mas para topo de funil pode. É uma melhoria de política na real.

  
  

### **00:12:26**

  

**Flávio Costa Schechter:** a gente tem na Receita Federal, então a gente consegue ter esse em base, então fica pré-carregado lá no mesmo esquema que a gente tá fazendo com os dados de PJ, tá? Então é isso. Então é realmente se você pegar o o a mesma consulta antecipa aí mudar o problema de lugar, né? Pergunta super válida. A gente vai mudar o a mesma consulta, só que a gente vai mudar o fornecedor, digamos assim, tá? Tá? Então é um misto de antecipar barra eh trocar o fornecedor, mexer na regra, porque essa é a regra da validade do CPF. A gente acaba precisando fazer de novo lá na frente, porque os CPFs se tornam inválidos eh da noite pro dia, tá? em épocas do ano específico, isso acontece bastante, por exemplo, principalmente quando a gente, desculpa, gente, principalmente quando a gente tem troca eh datas ali no consignado ser menor por causa que o fluxo é mais curto, né? Mas quando a gente tem ali entrega de imposto de renda, quando a pessoa traz perde perde prazo de imposto de renda, se p fica irregulado, se você sabem.

  
  

### **00:13:34**

  

**Flávio Costa Schechter:** Então, a gente tem isso nas esteiras todas, tá? Eh, então, na verdade, é uma é uma é uma o que a gente tem hoje é uma é um conservadorismo de risco para você evitar. A gente poderia olhar só no final, por que que a gente não faz isso? Porque em nenhuma esteira, porque a gente evita muito problema entrando na esteira, né? E tem esteiras que a gente inclusive fala, avisa que o cara tá irregular,

**Ana Lucia:** M.

**Flávio Costa Schechter:** né? Para ele dar tempo dele regularizar, tá? Acho que eu consegui nada. Não poderia até ter uma experiência para isso, mas não tem. Então é uma é um ganho bem bem provável e eh meio que certo de acontecer, tá?

**Ana Lucia:** Então, a previsão de vocês fazerem essa mexida nesse mês de outubro.

**Flávio Costa Schechter:** Final do mês. Final do mês.

**Ana Lucia:** Aí, Edu, eu tava vendo aqui o que você mandou. Legal. Mas eu acho que a nossa meta é 5 segundos tudo filtro, que aí o negócio da Aurel diz que é impossível.

  
  

### **00:14:37**

  

**Ana Lucia:** O negócio,

**Aurelio Saraiva:** Qual?

**Ana Lucia:** negócio que você rodou diz que o mínimo é 7 segundos. 5 segundos.

**Aurelio Saraiva:** Ah,

**Ana Lucia:** Não.

**Aurelio Saraiva:** a minha é a minha análise falou que é 7 segundos ali dentro da estrutura, tá? Assim, dentro das outras missões que a gente tem disponível. Aí se a gente quiser chegar nesse nível aí, tá? provavelmente a gente vai ter que mudar é a arquitetura de como essa informação trafe,

**Ana Lucia:** ش

**Aurelio Saraiva:** porque hoje tem várias camadas assíncronas que É, existe um limite de otimização que a gente pode fazer, né?

**Ana Lucia:** Sim. É, mas assim, a nossa meta deveria ser em algum momento aí a gente 5 segundos tudo rodar o filtro, rodar decision, bater no crio, crio bater no que tiver que bater, voltar, voltar, voltar, né? Eh, então eu eu tô meio larga. Então, a gente já fez as melhorias que davam. Depois eu vou pegar aqui o resumo da transcrição para montar o texto. Aí, Aurélio, se você puder rodar aquele negócio para eu tirar os insumos comparativos, a gente faz uma comparação de tempos entre o que você tinha rodado e como é que tá agora depois dos nossos ajustes.

  
  

### **00:15:49**

  

**Ana Lucia:** E eu acho que a gente não vai fugir de ter uma demanda. Eu acho que ano que vem, vamos ver se eu vou conseguir segurar pro ano que vem, né? Eh, da gente reescrever essa estrutura de proposta do consignado que a gente fez ali na pressa para entregar o produto e tal, principalmente ali a questão do filtro. Eu acho que tem muita oportunidade aqui da gente melhorar esse fluxo, né? Yeah.

**Eduardo Costa:** Então, lá no canal, a primeira imagem que eu postei, que soma todas as etapas, eh, tem até uma linha vermelha que era a meta de cinco. Eh, assim, eu não, eu preciso, eu, eu fiz isso ontem, no final do dia, olhei hoje, né, tem que validar se os números estão corretos. Eh, mas ali está próximo de cinco, só que eu não sei se a gente tá considerando tudo, né? Então acho que a gente cruzar isso com outras análises vai ser bom,

**Aurelio Saraiva:** Так.

**Eduardo Costa:** como essa do Aurélio. E eu acho que um outro ponto, talvez até antes de chegar nesse momento que a gente quer reconstruir esse fluxo, é talvez a gente ter um acompanhamento mais próximo, porque eh isso que a gente tá fazendo agora, a gente fez a mesma coisa há uns meses atrás, né, que foi muito parecido, o pessoal disse que tava muito demorado.

  
  

### **00:17:15**

  

**Eduardo Costa:** Na época a gente achou oportunidades, a gente melhorou. E talvez passaram-se meses, as coisas mudaram e aí voltou a piorar. Então acho que de alguma forma a gente não deixar que volte a piorar novamente, né?

**Ana Lucia:** É, tem que ter alerta, né? Começou a subir esse tempo, a gente tem que par tudo e ver o que tá acontecendo. M.

**Eduardo Costa:** Um alerta de negócio, né? que mede o tempo todo ali. M.

**Caio Quini:** Eh, eu ia falar um pouco em cima do que você falou, Nalu, de meta de 5 segundos, né? Eu eu fico com a impressão de que essa meta ela vem de um lugar que pá a gente não tá olhando para isso, para otimização, tá meio solto. Vamos colocar 5 segundos agora. Se a gente chega com uma estratégia de redução de tempo, né, baseada assim, principalmente na na análise que o Aurélio fez, ele falou: "A gente tá saindo de 15, indo para sete e de sete para cinco é um esforço maior, mas que a gente vai fazer eh já passa uma mensagem muito diferente, né?

  
  

### **00:18:30**

  

**Caio Quini:** Então eu não acho que dá para para colocar isso como uma vitória importante assim, né, de de redução. E aí, sei lá, de sete para cinco, aí é o caminho é mais difícil e a gente coloca isso como planejamento, né? Aí fica mais tranquilo. Eu eu fiquei com a a eu peguei a a percepção que eu fiquei ali do do que o Eduardotava falando, era meio que tipo assim, ah, a gente tem que fazer isso aqui porque a gente não tá olhando e aí a gente agora a gente mostra, pô, a gente tá olhando para isso de forma estruturada,

**Ana Lucia:** Sim.

**Caio Quini:** as pessoas envolvidas aqui, né? Acho que aí isso é meio que a provocação dele. Eu não não ficou na minha cabeça tanto o lance dos 5 segundos, mas sim a preocupação.

**Ana Lucia:** Até porque ele não falou 5 segundos, ele falou milissegundos.

**Caio Quini:** Ai aí não vai dar.

**Aurelio Saraiva:** Pi

**Ana Lucia:** Os 5 segundos fui eu que ainda fui boazinha.

**Caio Quini:** Ah, é aí não vai dar em 5 mos.

  
  

### **00:19:20**

  

**Ana Lucia:** Ele falou:

**Flávio Costa Schechter:** 5.000 segundos.

**Ana Lucia:** "Não, isso tem que ser milissegundos, né?" Eh, não, eu concordo. Eu acho que a gente teve ganhos relevantes e acho que a gente tem que levar como, olha, conseguimos trabalhar, etc. Eu tenho um feeling, sentimento de que a gente não vai parar de ser pressionado para baixar esse tempo, né? Aí é um ponto que depois eu vou estar uma treve aqui com Massuk, Ricardo e etc, porque de fato eu acho que assim, pra gente começar a melhorar muito mais do que isso, a gente tem que abrir uma frente de trabalho. A gente tem que revisar arquitetura, essas coisas. Vou pegar um pouco do insumo do Aurélio e aí eu vou entender ali, tá? Então assim, para hoje eu vou levar como olha grandes ganhos, fizemos isso, isso isso, time de motores mexeu, ainda tem coisa, ainda tem oportunidade para cair esse mês e etc. engenharia mexeu, a gente tá vendo algumas outras pequenas oportunidades que a gente pode evoluir, mas que a partir daqui começa a não descer tanto mais esse tempo.

  
  

### **00:20:24**

  

**Ana Lucia:** Aí no paralelo eu vou trocar mensagem com o Ricardo explicando que para descer mais o tempo a gente vai precisar abrir uma frente de trabalho.

**Aurelio Saraiva:** Tá? Eh, ia comentar que eu posso puxar uma eh uma melhoria hoje ali, tá, no serviço data prév, tá? Que é eh publicar no Data Dog o tempo exato de que uma proposta foi enviada, tá? É que hoje a gente não consegue ter essa informação meio que ela é inferida, tá? Ela é inferida com base, eh, v um monte de requisições ao longo do caminho, tá? Mas tem uma forma da gente pegar essa informação exata de quanto tempo a proposta chega na data prévia, tá? Independente do quantos componentes aí no caminho, tá? Isso aí a gente vai ter que vai ficar sempre nessa dúvida de inferir, né, o tempo, né? Mas o tempo de saída a gente de chegada de saída a gente consegue medir, tá? Eu vou ajustar isso e já publicar lá. E aí a gente pode usar essa métrica aí inclusive no datadog para gerar os alertas de de anomalias que a gente possa ver no tempo, né?

  
  

### **00:21:34**

  

**Aurelio Saraiva:** Porque qualquer oscilação no meio do caminho, né, vai afetar essa métrica, né?

**Ana Lucia:** Tá bom,

**Eduardo Costa:** Mas assim, a gente não tem que considerar o como o momento final, a hora que de fato a gente apresenta pro cliente na tela.

**Aurelio Saraiva:** É,

**Ana Lucia:** mas acho que é isso,

**Aurelio Saraiva:** é que essa, essa aí a gente não controla,

**Ana Lucia:** é o retorno recebido do data prév,

**Aurelio Saraiva:** né?

**Ana Lucia:** né?

**Eduardo Costa:** Tá,

**Aurelio Saraiva:** É,

**Ana Lucia:** É uma

**Aurelio Saraiva:** é que esse eu não controlo,

**Eduardo Costa:** tá.

**Aurelio Saraiva:** tá? Ô Eduardo,esse a gente não tem controle, né? O o nosso controle vai até o momento que a gente dá um post na IPI da data prév, né? E reserva 200. Agora, o tempo que essa mensagem dentro da data prévia chegou para mostrar no aplicativo, o cliente recebeu um push, sei lá, alguma coisa assim, apareceu no layout dele, isso aí tá fora do do nosso controle de rastabilidade,

**Eduardo Costa:** Uhum.

**Aurelio Saraiva:** né? A gente não consegue ter nada com relação a isso.

**Eduardo Costa:** É porque o que eu fiz para medir o tempo, eu tive que ir somando um monte de coisa. Eu identifiquei oito etapas e eu fui somando os tempos. Mas tem muita chance de não de ter problemas dessa forma, né?

**Ana Lucia:** Beleza, obrigada pelo esforço de todos. A gente vai se falando, tá? Se tiver algum desdobramento, alguma coisa, eu vou avisando vocês no canal ali. Boa sexta.

**Aurelio Saraiva:** Valeu, gente.

**Ana Lucia:** Ciao. Ciao.

**Eduardo Costa:** C

  
  

### **A transcrição foi encerrada após 00:22:59**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr