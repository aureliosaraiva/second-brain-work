# **ð Observações**  

 set. 4, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA5MDRUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1htVhyxm5byptV65UrvwGWeudl7vxwstFW1MWwncNNdE/edit?usp=drive_web&tab=t.x6uqgbg3kidb) 

  
  

### **Resumo**

Discussão de temas operacionais combinada com atualizações técnicas e consolidação estratégica de feedback para provedores.  
  
**Atualizações técnicas e ambientais**  
A reunião revisou correções de OCR no ambiente de staging e avanços na implementação de políticas de biometria.  
  
**Otimização de performance e monitoramento**  
A equipe otimizou processamentos para reduzir custos e analisou o desempenho da CAF, superando a taxa da Serasa.  
  
**Consolidação estratégica de feedbacks**  
Decidiu-se consolidar todos os ajustes e feedbacks técnicos em um único documento antes do envio aos provedores. Foi esclarecido que a implementação de Pix no Consignado não é responsabilidade da equipe.

  
  

### **Decisões**

## **Alinhada**

  - **Priorização do problema de tela preta** O problema de tela preta na câmera é mantido no backlog sem priorização imediata, para focar em demandas de maior impacto operacional.
  - **Responsabilidade pela criação de dashboards** A criação de dashboards para acompanhamento é definida como fora do escopo prioritário do time de desenvolvimento, ficando a cargo de Erika a tentativa de realizar o mapeamento via Cloud e Mixpanel.
  - **Priorização da padronização de logs** A padronização de logs de erro e a criação de dashboards de alto nível não serão priorizadas neste momento, aguardando necessidades específicas do negócio para eventual revisão.
  - **Tratamento de melhorias na CAF** Melhorias cosméticas ou de pequeno impacto na ferramenta CAF não serão executadas pela equipe, visando não despender esforço em itens de baixo retorno sobre investimento.
  - **Responsabilidade pela implementação do Pix consignado** A responsabilidade pela implementação e suporte técnico da tela de Pix consignado é definida como sendo da BU e do time de motores, cabendo ao time atual apenas a seleção do provedor.

  
  

### **Próximas etapas**

  - \[Thiago Lobo da Silva\] Mapear campos DS: Realizar o mapeamento dos campos do lado do metadado após verificar o sucesso do update em stage.
  - \[Luiz Morais\] Corrigir ajustes CAF: Aplicar os 4 ajustes identificados para evitar que o fluxo seja interrompido por erros de interface.
  - \[Luiz Morais\] Verificar flag de rollout: Investigar a existência de flags nos serviços da CAF para permitir testes AB.
  - \[O grupo\] Criar documento de melhorias: Compilar todos os pontos de melhoria, problemas de interface e erros identificados para enviar à equipe da CAF.
  - \[Erika Miwa Takahama\] Criar dashboards: Utilizar o Cloud para configurar dashboards no Mixpanel que permitam visualizar a conversão entre componentes.
  - \[O grupo\] Direcionar responsabilidade Pix: Orientar solicitantes a buscar a Unidade de Negócios responsável pela tela caso identifiquem erros. Esclarecer que a responsabilidade pela manutenção do componente de Pix não pertence ao time atual.
  - \[O grupo\] Direcionar questões políticas: Encaminhar dúvidas sobre regras de política para a equipe de 10 e motores. Explicar que, embora tenha ocorrido a escolha do provedor, a implementação política é de competência desse setor.

  
  

### **Detalhes**

  - **Condições Climáticas e Trabalho Remoto**: Os participantes discutiram como o clima, especificamente a chuva, frequentemente coincide com eventos como o "Inperson", levando a uma reflexão sobre os desafios de deslocamento em São Paulo e as experiências compartilhadas de trabalho remoto durante condições climáticas adversas ([00:00:00](https://docs.google.com/document/d/1htVhyxm5byptV65UrvwGWeudl7vxwstFW1MWwncNNdE/edit?ouid=108913238464406425154#heading=h.y9mm5o7eg6x4)).
  - **Rotina e Vida em São Paulo**: Houve um intercâmbio de experiências pessoais sobre morar em Mogi das Cruzes versus São Paulo, destacando as diferenças de ritmo de vida, os problemas de poluição, alergias respiratórias recorrentes entre os habitantes da capital e a natureza acelerada do cotidiano paulistano ([00:02:15](https://docs.google.com/document/d/1htVhyxm5byptV65UrvwGWeudl7vxwstFW1MWwncNNdE/edit?ouid=108913238464406425154#heading=h.rcuvh66swb82)).
  - **Trânsito e Infração**: O grupo comentou sobre o trânsito intenso da cidade, a pressa dos pedestres nas escadas rolantes e compartilhou histórias sobre multas de trânsito, incluindo uma discussão sobre o comportamento de condução perigosa, conhecido como "cavalinho de pau" ([00:06:14](https://docs.google.com/document/d/1htVhyxm5byptV65UrvwGWeudl7vxwstFW1MWwncNNdE/edit?ouid=108913238464406425154#heading=h.defy9rp4p5dp)).
  - **Gestão de Navegadores**: Foi mencionado o uso do navegador Arc para gerenciar abas de forma eficiente, utilizando recursos de arquivamento automático para organizar fluxos de trabalho durante as tarefas de desenvolvimento ([00:12:24](https://docs.google.com/document/d/1htVhyxm5byptV65UrvwGWeudl7vxwstFW1MWwncNNdE/edit?ouid=108913238464406425154#heading=h.gxk15c18qlmw)).
  - **Correção de OCR em Ambiente de Staging**: Identificou-se que os dados do OCR não estavam sendo salvos no ambiente de staging devido a um campo ausente no Arimock que impedia a verificação de metadados; uma correção foi enviada para o ambiente de staging para resolução ([00:13:40](https://docs.google.com/document/d/1htVhyxm5byptV65UrvwGWeudl7vxwstFW1MWwncNNdE/edit?ouid=108913238464406425154#heading=h.604taqs0utk7)).
  - **Atualizações de Biometria**: Discussão sobre o progresso na implementação das políticas de biometria, incluindo a adição de novos campos, o mapeamento entre produto e centros de custo, e a realização de revisões de código, sem impedimentos atuais ([00:16:09](https://docs.google.com/document/d/1htVhyxm5byptV65UrvwGWeudl7vxwstFW1MWwncNNdE/edit?ouid=108913238464406425154#heading=h.vb7l2uplkgym)).
  - **Otimização de Processamento e Quick Wins**: Foi implementada a atualização de análises recentes para priorizar resultados e evitar requisições redundantes aos provedores, reduzindo custos e tempo de processamento, além da inclusão de lógica de retry para diminuir a ocorrência de condições de corrida (race conditions) ([00:17:41](https://docs.google.com/document/d/1htVhyxm5byptV65UrvwGWeudl7vxwstFW1MWwncNNdE/edit?ouid=108913238464406425154#heading=h.kp8m9zrhjd3a)).
  - **Ajustes de Interface e Verify AI**: Planejamento de melhorias para o "Verify AI" (documentos não estruturados), incluindo a manutenção de arquivos em memória após time-outs e ajustes de interface na aplicação CAF, como a correção de problemas de rolagem e de substituição acidental de imagens ([00:19:14](https://docs.google.com/document/d/1htVhyxm5byptV65UrvwGWeudl7vxwstFW1MWwncNNdE/edit?ouid=108913238464406425154#heading=h.fnpmusvs78gc)).
  - **Desempenho e Observabilidade da CAF**: Analisou-se que a CAF mantém uma taxa de conversão 20% superior à da Serasa; questões técnicas como telas pretas durante a renderização foram registradas no backlog, com a observação de que a observabilidade melhorada permite identificar novas oportunidades de melhoria ([00:22:16](https://docs.google.com/document/d/1htVhyxm5byptV65UrvwGWeudl7vxwstFW1MWwncNNdE/edit?ouid=108913238464406425154#heading=h.jcij60q2nljp)).
  - **Estratégia de Feedback para Provedores**: O grupo decidiu consolidar pontos de melhoria, ajustes de CSS e feedbacks da CAF em um documento único para envio ao provedor, evitando o envio fragmentado de solicitações menores que possuem baixo impacto individual ([00:24:34](https://docs.google.com/document/d/1htVhyxm5byptV65UrvwGWeudl7vxwstFW1MWwncNNdE/edit?ouid=108913238464406425154#heading=h.3fj67kgghhdo)) ([00:33:36](https://docs.google.com/document/d/1htVhyxm5byptV65UrvwGWeudl7vxwstFW1MWwncNNdE/edit?ouid=108913238464406425154#heading=h.wsky92dztz6z)).
  - **Monitoramento de Eventos e Dashboards**: Discussão sobre o registro de eventos no Segment e planos para a criação de dashboards de conversão no Mixpanel; notou-se a necessidade de melhor documentação dos tipos de eventos e a existência de um atraso de um dia nos dados ([00:25:53](https://docs.google.com/document/d/1htVhyxm5byptV65UrvwGWeudl7vxwstFW1MWwncNNdE/edit?ouid=108913238464406425154#heading=h.ub2fmwlo6jfv)).
  - **Padronização de Erros**: Debateu-se a necessidade de padronizar a emissão de erros entre diferentes SDKs para facilitar a criação de dashboards de monitoramento, embora tenha sido acordado que esta não é uma prioridade imediata frente às entregas principais ([00:30:06](https://docs.google.com/document/d/1htVhyxm5byptV65UrvwGWeudl7vxwstFW1MWwncNNdE/edit?ouid=108913238464406425154#heading=h.it0cch131888)).
  - **Priorização de Tarefas**: Foi estabelecido que melhorias cosméticas ou de casos extremos não devem ser priorizadas em detrimento das demandas core, e que o foco deve ser mantido em entregas que tragam maior valor, tratando pequenas correções como "quick wins" ([00:31:18](https://docs.google.com/document/d/1htVhyxm5byptV65UrvwGWeudl7vxwstFW1MWwncNNdE/edit?ouid=108913238464406425154#heading=h.ej8u8rtzegh9)).
  - **Responsabilidades sobre Pix em Consignado**: Clarificou-se que a equipe não é responsável pela implementação das telas de Pix no Consignado; embora tenham participado da escolha do provedor (Netrin), a responsabilidade pela implementação e políticas pertence à BU e ao time de motores (10) ([00:35:32](https://docs.google.com/document/d/1htVhyxm5byptV65UrvwGWeudl7vxwstFW1MWwncNNdE/edit?ouid=108913238464406425154#heading=h.ij3tizk4m7p5)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=teeR2CU5gwDdjqzEYg2_DxIROBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 4, 2026

## **\[Trust\] Daily - Transcrição**

### **00:00:00**

  

**Erika Miwa Takahama:** M.

**Gustavo Akira Uekita:** Angica pão.

**Erika Miwa Takahama:** Bom dia. Tudo bom?

**Gustavo Akira Uekita:** E você?

**Erika Miwa Takahama:** Tudo bom? É isso. Sexta-feira. Glória a Deus.

**Gustavo Akira Uekita:** Glória a Deus. Testou.

**Erika Miwa Takahama:** Seestou, se estou incrivelmente sol. Tava uma previsão de chuva a semana inteira. Você chegou a ver?

**Gustavo Akira Uekita:** Eu vi.

**Erika Miwa Takahama:** Nossa,

**Gustavo Akira Uekita:** Nossa.

**Erika Miwa Takahama:** triste.

**Gustavo Akira Uekita:** Senhor

**Erika Miwa Takahama:** Ó, ainda tá semana inteira chovendo. Ah, eu não consigo ver o do do Imperson. Falou:"Nossa, não acredito. Será que o impon vai chover de novo?" Porque toda vez que eu tenho impur chove, né? Mas não tem previsão, hein?

**Gustavo Akira Uekita:** fala isso não.

**Erika Miwa Takahama:** Nossa, que tristeza, viu?

**Gustavo Akira Uekita:** Nossa,

**Erika Miwa Takahama:** Acho que vai chover porque negócio chove muito.

  
  

### **00:01:08**

  

**Gustavo Akira Uekita:** de praste.

**Erika Miwa Takahama:** É sempre no impersal. Eu acho incrível isso. Sempre tá tipo, tá um solzão assim por semanas, semanas, aí vem em person. Sei.

**Gustavo Akira Uekita:** Eh,

**Erika Miwa Takahama:** É o Sérgio que veio pro Brasil,

**Gustavo Akira Uekita:** eh,

**Erika Miwa Takahama:** aí o o clima chove.

**Gustavo Akira Uekita:** o Clima fala assim:"Hum, deixa eu dar uma, deixa eu dar uma, um cinza,

**Erika Miwa Takahama:** Eh,

**Gustavo Akira Uekita:** lembrar São Paulo que aqui tem chuva todo dia."

**Erika Miwa Takahama:** é dá da água para as plantas.

**Gustavo Akira Uekita:** Exato. Nossa Senhora. Só espero que não chova tão forte a ponto de não dá para ir.

**Erika Miwa Takahama:** Nossa, ô, já aconteceu uma vez quando eu trabalhava presencialmente, eu trabalhava na Vila Olímpia e aí choveu tão forte que acho que alagou uma parte da marginal e aí o trem tava funcionando parcialmente ou parou, alguma coisa assim. Aí eu mandei uma mensagem pro pessoal:"Gente, hoje vou fazer home office.

**Gustavo Akira Uekita:** Hoje não vai dar.

**Erika Miwa Takahama:** Eu morava na zona leste ainda, no carrão.

  
  

### **00:02:15**

  

**Erika Miwa Takahama:** Nossa,

**Gustavo Akira Uekita:** Nossa,

**Erika Miwa Takahama:** eu demorava quase 1 hora e meia para chegar lá. Se tivesse nesse estado, eu ia chegar 3 horas, sei lá.

**Gustavo Akira Uekita:** eu eu lembro das vez das primeiras vezes que eu fui para Acreditas, ainda era na Berrini, né?

**Erika Miwa Takahama:** Nossa,

**Gustavo Akira Uekita:** Eu morava em Mogi das Cruz.

**Erika Miwa Takahama:** meu Deus. Você morava em? Nossa, não.

**Gustavo Akira Uekita:** Era 2 horas30 para chegar lá.

**Erika Miwa Takahama:** Isso aí é longe. Isso aí é longe. É longe.

**Gustavo Akira Uekita:** Quando eu chovia, eu nem sabia se eu voltava para casa, se se eu ficava lá, falava assim:"Mano,

**Erika Miwa Takahama:** Já dorme no escritório.

**Gustavo Akira Uekita:** será que é tão ruim dormir no escritório? Será?

**Erika Miwa Takahama:** Ai.

**Gustavo Akira Uekita:** Será que meu Stef vai falar, vai me xingar que ele vai ver eu aqui 6 horas da manhã,

**Erika Miwa Takahama:** Ah,

**Gustavo Akira Uekita:** mano dia seguinte?

**Erika Miwa Takahama:** imagina.

  
  

### **00:02:54**

  

**Erika Miwa Takahama:** Nossa, eu fui para Mogi, eu já fui algumas vezes no passado, mas eu fui recentemente para fazer aquela trilha do pico do urubu.

**Gustavo Akira Uekita:** Ah, sei, sei, sei. Já fiz.

**Erika Miwa Takahama:** Eh, e aí eu tinha esquecido como era longe de Morgir das Cruzes, né? Eu falei:"Caramba, aí tem que fazer aquela baldeação em Goianá". Nossa, que raiva. Eu perdi o trem ali também. Nossa, odeio. Mas o pico do urubu é legal,

**Gustavo Akira Uekita:** Ah,

**Erika Miwa Takahama:** é bem bem bonito. Eu vi várias vacas quando eu tava lá.

**Gustavo Akira Uekita:** tá normal. Capivara, vaca.

**Erika Miwa Takahama:** Ai, capivara,

**Gustavo Akira Uekita:** Cavalo.

**Erika Miwa Takahama:** eu não vi, eu só vi as vacas, mas foi bonitinha.

**Gustavo Akira Uekita:** Cap capivara era o negócio mais comum do mundo no mato. E eu eu vivi a minha vida inteira em Mogi.

**Erika Miwa Takahama:** É.

**Gustavo Akira Uekita:** Então, tipo, eu me mudei faz um ano, eu acho, um ano e pouco que eu me mudei.

  
  

### **00:03:41**

  

**Erika Miwa Takahama:** Ah, recente.

**Gustavo Akira Uekita:** Aí eu vivia lá a vida inteira. Eu era bicho do mato, literalmente. Se vocês forem, se você for ver a minha infância, era subir em árvore.

**Erika Miwa Takahama:** Muito bom.

**Gustavo Akira Uekita:** Subir em árvore.

**Erika Miwa Takahama:** É, eu acho,

**Gustavo Akira Uekita:** Catar fruta.

**Erika Miwa Takahama:** é, eu acho bizarro que Mogi não é tão longe assim de São Paulo, mas é outra cidade assim, vibe completamente diferente.

**Gustavo Akira Uekita:** E eu venho para primeiras vezes que eu vim para São Paulo, eu tive dor de cabeça por causa da poluição.

**Erika Miwa Takahama:** Meu Deus. Ah, tá. É, é verdade.

**Gustavo Akira Uekita:** Eu eu meus pais trazia a gente para cá para fazer algumas coisas. Eu só tava com a dor de cabeça. Falou assim:"Eu tô com dor de cabeça".

**Erika Miwa Takahama:** Uma coisa que eu falei pro Gui, eu perguntei para ele se ele tinha renite, sinusite, né? Algum tipo de itses aí respiratórios.

**Gustavo Akira Uekita:** Uhum.

**Erika Miwa Takahama:** Aí ele falou que não.

  
  

### **00:04:29**

  

**Erika Miwa Takahama:** Aí eu falei:"É isso, tá provado,

**Gustavo Akira Uekita:** É isso.

**Erika Miwa Takahama:** você não mora em São Paulo mesmo, porque senão você teria algum tipo de alergia".

**Gustavo Akira Uekita:** É algum é bronquit, rinite,

**Erika Miwa Takahama:** É exato.

**Gustavo Akira Uekita:** alguma coisa você tem.

**Erika Miwa Takahama:** Alguma coisa tem.

**Gustavo Akira Uekita:** É obrigatório. Você mora em São Paulo, algum tipo de alergia você tem que ter.

**Erika Miwa Takahama:** É exato. Exato. Ai.

**Gustavo Akira Uekita:** Senão, sua vida tá errada.

**Erika Miwa Takahama:** Tá. Mami,

**Gustavo Akira Uekita:** Nossa.

**Erika Miwa Takahama:** quem que tem respiração perfeita hoje em dia aqui em São Paulo? Isso não.

**Gustavo Akira Uekita:** E é pá,

**Erika Miwa Takahama:** Até quando eu saio de São Paulo, às vezes, já tô tão acostumada aqui que quando eu saio e eu até estranho o ar puro, limpo e assim que dá para respirar.

**Gustavo Akira Uekita:** a janela não fica suja de poluição,

**Erika Miwa Takahama:** Exato.

**Gustavo Akira Uekita:** você fica não um ano que eu moro aqui,

  
  

### **00:05:16**

  

**Erika Miwa Takahama:** Nossa, muito estranho.

**Gustavo Akira Uekita:** eu fico assustado. A janela fica suja uma semana, em uma semana na gente deixa a janela lá tranquilo.

**Erika Miwa Takahama:** É f\*\*\*. Falando isso. Eu tenho que limpar a minha porque tá cheia de marquinha da água que choveu, aí ficou poluição com a chuva. Nossa,

**Gustavo Akira Uekita:** Ah,

**Erika Miwa Takahama:** terrível,

**Gustavo Akira Uekita:** é horrível.

**Erika Miwa Takahama:** terrível, terí.

**Gustavo Akira Uekita:** Eu eu sempre falei para meus, eu moro aqui mais aqui por causa da minha da minha namorada, né? Minha namorada tava mais acostumada aqui com São Paulo da gente decidi morar para cá. Talvez tinha perto da acreditas, né? Aí, aí nos primeiros tempos que eu morei, fui morar para cá, eu assim, nossa, que cidade corrida, poluída. Nossa,

**Erika Miwa Takahama:** Todo mundo querendo andar em algum lugar rápido,

**Gustavo Akira Uekita:** isso é e

**Erika Miwa Takahama:** como se tivesse atrasado, né? Af, gente, já.

**Gustavo Akira Uekita:** não, a escada rolante, o cara, o pessoal correndo na escada rolante, você fica tipo, nossa, gente, que pressa, né?

  
  

### **00:06:14**

  

**Erika Miwa Takahama:** Esquerda livre. Esquerda livre.

**Henrique Luiz Sousa:** Так.

**Gustavo Akira Uekita:** Não. E o trânsito,

**Erika Miwa Takahama:** Bom dia,

**Gustavo Akira Uekita:** né, Mogi? Não tinha quase trânsito aqui. Nossa senhora. que 6 às 10 é das 6 da manhã. Às 10 da manhã é impossível andar de carro aqui.

**Erika Miwa Takahama:** Ainda que você mora perto da marginal, né? Nossa, lá o trânsito é terrível.

**Gustavo Akira Uekita:** Eu eu moro aqui do lado das Nações Unidas e perpendicular com a João

**Erika Miwa Takahama:** É. Nossa. M.

**Gustavo Akira Uekita:** Dias. É,

**Luiz Morais:** Parece que teve um prefeito que colocou a lei pro pessoal para reduzir a velocidade para melhorar o trânsito.

**Henrique Luiz Sousa:** Vocês

**Gustavo Akira Uekita:** cara. Nem o rodí dá certo. Imagina o resto que

**Erika Miwa Takahama:** Tem cada invenção que esse povo faz que eu fico, gente, não dá, viu?

**Gustavo Akira Uekita:** dá

**Erika Miwa Takahama:** E eles querem pandir as vias ainda.

**Henrique Luiz Sousa:** estão vão falar

  
  

### **00:07:03**

  

**Erika Miwa Takahama:** Esse essa galera é muito louca assim. Asshasa gente.

**Gustavo Akira Uekita:** eh, vida em São Paulo.

**Henrique Luiz Sousa:** vocês t falando da pressa do pessoal e o pior que vai contaminando a gente,

**Gustavo Akira Uekita:** Aham.

**Henrique Luiz Sousa:** né? A primeira vez que eu fui em São Paulo, eu fiquei na direita ali, fiquei tranquilo, né? Aí agora já quando tá na esquerda que alguém fica parado lá, já dá aquela vontade de reclamar, falar:"Ah, libera a esquerda para

**Luiz Morais:** Não quis fazer como eu não.

**Gustavo Akira Uekita:** Tô com pressu.

**Luiz Morais:** Eu tava em São Paulo, tomei uma multa para andar no acostamento. R$ 800 e cinco pontos.

**Gustavo Akira Uekita:** Ah,

**Erika Miwa Takahama:** Nossa,

**Gustavo Akira Uekita:** aqui é outro.

**Erika Miwa Takahama:** falando de multa,

**Luiz Morais:** Eu nunca mais andei também.

**Henrique Luiz Sousa:** อ

**Luiz Morais:** Pare aí.

**Erika Miwa Takahama:** eh, vão de multa. A gente tava vendo um caso no Data Dog Run de um cliente, a gente tava vendo para Contracts, o Henrique tava ontem na na dele, nem lembro. Eh, e a gente viu um eh um cliente ab na aba de débitos, né, na redisão de contrato.

  
  

### **00:08:01**

  

**Erika Miwa Takahama:** Aí eu fui procurar mais gravações de de quem abriu naquela aba, porque tava com informação estranha e tal, cara. O cara tinha,

**Henrique Luiz Sousa:** M.

**Erika Miwa Takahama:** a pessoa tinha 7.000 de de débitos veiculares, 7.000 e pouco. Eh, aí ele tinha uma multa de 3.519, uma coisa assim. E o resto assim, um monte, um monte de multa. Gente, eu fiquei em choque.

**Luiz Morais:** Multa é de quê? Aí, aí matou três aí multa.

**Erika Miwa Takahama:** Nossa, é uma muita multa. É muita multa.

**Gustavo Akira Uekita:** Multa ultrapassou.

**Luiz Morais:** Deus me lembro.

**Henrique Luiz Sousa:** É de dirigir embriagado,

**Erika Miwa Takahama:** É,

**Henrique Luiz Sousa:** será?

**Erika Miwa Takahama:** o Mateus Alcova falou a mesma coisa,

**Henrique Luiz Sousa:** Угу.

**Erika Miwa Takahama:** mas não era. Ele puxou porque a gente queria verificar eh os códigos que tava aparecendo, né? E aí? Calma, deixa eu ver se eu acho aqui.

**Gustavo Akira Uekita:** O cara ultrapassou a velocidade do som no radar,

  
  

### **00:08:49**

  

**Luiz Morais:** seca aí, né?

**Erika Miwa Takahama:** Não, eu nem eu nem sei o que que é esse tipo de multa,

**Gustavo Akira Uekita:** tá ligado?

**Erika Miwa Takahama:** sendo bem sincero assim. Mas, ó, vou mandar aqui porque é uns a descrição ela é muito cortadinha, né? Com cheio de eh abreviado.

**Henrique Luiz Sousa:** Uhum.

**Erika Miwa Takahama:** Aí eu f assim, man. Que que é isso? Não sei.

**Gustavo Akira Uekita:** Utilizar veículo em via pública exibindo uma deve ser cavalinho de

**Erika Miwa Takahama:** Per a Então,

**Henrique Luiz Sousa:** Cavalinho de pau. Será?

**Erika Miwa Takahama:** eu pensei nisso.

**Gustavo Akira Uekita:** pau arrastar pneu,

**Erika Miwa Takahama:** Eu pensei nisso.

**Henrique Luiz Sousa:** É,

**Luiz Morais:** M.

**Erika Miwa Takahama:** É que o cara tá fazendo racha assim na rua que tá acontecendo?

**Gustavo Akira Uekita:** né?

**Henrique Luiz Sousa:** é.

**Erika Miwa Takahama:** Так.

**Gustavo Akira Uekita:** Ah, eu já vi racha, hein? Eh, tem uma rodovia em Mogi que é reta literalmente a Mid Dutra. O que eu vi de racha lá passando de madrugada naquela naquela vendida não tá escrito porque

  
  

### **00:09:34**

  

**Erika Miwa Takahama:** É muito bom.

**Gustavo Akira Uekita:** lá também não tem radar.

**Erika Miwa Takahama:** Talvez seja esse cara aí,

**Henrique Luiz Sousa:** Ah\!

**Erika Miwa Takahama:** ó.

**Henrique Luiz Sousa:** Ah\! Eu peguei aqui no Google a a o texto sem des sem abreviação. Utilizar veículo para em via pública demonstrar ou exibir manobra perigosa mediante arrancada brusca, derrapagem ou frenagem com deslizamento ou arrastamento de pneus.

**Erika Miwa Takahama:** Aí,

**Henrique Luiz Sousa:** Certeza que é cavalinho de pau.

**Erika Miwa Takahama:** ó,

**Gustavo Akira Uekita:** Cavalinho de pau.

**Erika Miwa Takahama:** vocês já sabem, vó, vai dar 3192,95 de multa.

**Luiz Morais:** Merece.

**Gustavo Akira Uekita:** É, não. O cara deve tá, devia tá fazendo zerinho em duas avenidas. ao mesmo tempo. Não é possível.

**Luiz Morais:** Vocês

**Gustavo Akira Uekita:** Que isso? 3.000 de multa.

**Henrique Luiz Sousa:** É, eu já gostei de fazer isso um dia na vida,

**Gustavo Akira Uekita:** Eu

**Henrique Luiz Sousa:** até ter que trocar o pneu do carro com 4, c meses. Aí foi dolorido,

  
  

### **00:10:33**

  

**Gustavo Akira Uekita:** eu também gostava de fazer isso.

**Henrique Luiz Sousa:** meu bolso reclamou e aí eu nunca mais fiz.

**Luiz Morais:** eram radical vida louca,

**Gustavo Akira Uekita:** E não,

**Luiz Morais:** hein?

**Erika Miwa Takahama:** É, vivendo perigosamente.

**Gustavo Akira Uekita:** quando eu quando eu vi quanto tava um conjunto de pneu,

**Erika Miwa Takahama:** Gente,

**Gustavo Akira Uekita:** aí eu falei:"Hum,

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** não vou fazer mais não".

**Henrique Luiz Sousa:** É, foi o meu primeiro carro, né? Acho que eu tinha aqui 19, 18, sei lá. E aí eu só saía de qualquer lugar, só saia cantando pneu, né? acelerando, cantando pneu aí,

**Luiz Morais:** Quem diria tiver tão tranquilo aí? Não dá nem para imaginar.

**Gustavo Akira Uekita:** Ah, vai primeiro carro,

**Henrique Luiz Sousa:** né?

**Gustavo Akira Uekita:** pô. Primeira carro,

**Henrique Luiz Sousa:** Aí ficava ficava que essas idiotes,

**Gustavo Akira Uekita:** a gente

**Luiz Morais:** Você

**Henrique Luiz Sousa:** né? E puxava o freio de mão e fazia não sei o quê. Aí, sei lá, como menos de seis meses que eu comprei o carro, meus pneus já tinham ido pro saco.

  
  

### **00:11:19**

  

**Henrique Luiz Sousa:** Aí depois de ter que trocá-los ali, comprar pneu novo, fazer alinhamento, balanceamento e tudo mais,

**Luiz Morais:** tinha quantos anos mesmo?

**Henrique Luiz Sousa:** aí eu, hã, acho que eu tinha uns 18,

**Luiz Morais:** Então,

**Henrique Luiz Sousa:** 19 e uma uma criança

**Luiz Morais:** um carro na mão de quase adolescente. É.

**Henrique Luiz Sousa:** andando com carro.

**Luiz Morais:** Eu

**Henrique Luiz Sousa:** Ai, ai. Mas aí eu aprendi, aprendi da da pior maneira. Aprende na dor.

**Luiz Morais:** também eu vinha muito essa que eu tô aí, eu vinha, eu trabalhava em Tupé, que é na fábrica lá perto da cap da Coca, da Pepsi, aí era muito tráfego. Yeah. E o arostamento era muito longo, muito largo e também não andava pessoas, só tinha fábricas. Aí quando tinha uns atrasos que tinha umas coisas outros projetos lá fazia de noite, às vezes eu vinha pelo acostamento. Uma vez a Polícia Federal passou e pegou e pagou essa multa. Aí eu me lasquei. Aí depois eu refleti, rapaz, isso é uma coisa errada, né? Fazer mais não, porque minha esposa também foi lá de uma aquela famosa bronca.

  
  

### **00:12:24**

  

**Luiz Morais:** Aí eu disse, rapaz, toda nós, né? Vou andar mais não. Mais

**Henrique Luiz Sousa:** É, a gente vai aprendendo,

**Gustavo Akira Uekita:** Eh É.

**Henrique Luiz Sousa:** né?

**Gustavo Akira Uekita:** Ah,

**Luiz Morais:** bora para dele.

**Gustavo Akira Uekita:** mas bora.

**Luiz Morais:** Deixa acumular um pouquinho de aba de novo. Fechar.

**Gustavo Akira Uekita:** Graças a Deus. pouquinho.

**Luiz Morais:** Meu Deus do céu.

**Henrique Luiz Sousa:** Tem um navegador, Luiz, que chama Arc. ele eh você tem a opção com ele de colocar as abas na as abas abertas em vez de ficar em cima, ficar na lateral e ele gerencia para você,

**Luiz Morais:** Ah,

**Henrique Luiz Sousa:** ele organiza por pastas e tudo mais, né? Então eu eu comecei a utilizá-lo e aí você tem ele tem um autoarquivar, então o que ficar aberto por mais aí você consegue determinar, né, uma semana, 30 dias, o que ficar aberto e você não acessar naquele período, ele arquiva para você. Aí você não precisa ficar fechando.

**Luiz Morais:** legal. Eu tenho o hábito assim, ó. Abro o grupinho aqui, quando não uso, eu fecho.

  
  

### **00:13:40**

  

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** Normalmente as mais importantes eu coloco aqui dentro. Aí fecho. Aí as que estão fora quando colocar o fecho. Só vem lá e fecha. Ele organiza melhor. Depois eu vou ver se esse aí até organizadinho mais ou menos. Grupo de águas. Eh, bora lá. Última vez essa ordem. Agora lá

**Thiago Lobo da Silva:** Boa. Ontem a gente fez uns testes em stage para verificar. Estão me ouvindo, né?

**Gustavo Akira Uekita:** Ja.

**Luiz Morais:** sim.

**Thiago Lobo da Silva:** Boa. Ã, para verificar se os dados do OCR estavam sendo salvos em documentado,

**Luiz Morais:** Era

**Thiago Lobo da Silva:** mas a gente identificou que não. E e final da depois do expediente um pouquinho a gente eu vi que era no ali, né? Não era nem as flags, nem o nem aquele return do painting keys ali que ele faz uma

**Henrique Luiz Sousa:** M. Yeah.

**Thiago Lobo da Silva:** varredura no metadata.

**Luiz Morais:** o que mesmo ali?

**Thiago Lobo da Silva:** Oi.

**Luiz Morais:** Era o que mesmo? Tava difícil de achar.

  
  

### **00:14:46**

  

**Thiago Lobo da Silva:** Era o é o Arimo que não tinha um um campo lá que a gente verifica se tá nulo ou não.

**Luiz Morais:** Boa.

**Thiago Lobo da Silva:** Daí ele parava até antes da verificação da flag, se eu não me engano. Aí eu abri o abri um per noque lá. Yeah. Esse que você fez o review no Intrush, acho que nem vai pra pr pra Prod, é só o é só o para stage mesmo. Aí eu fiz um update com a Brand Master aqui para fazer o update em stage. Aí vocês vem o Arimock lá, eu mandei no nosso grupo de dev lá. Eh, aí subindo isso eu verifico se chegou. se chegou já passo para DS para mapear esses campos do lado de lá do metadata, né? Mas identificamos porque de ontem tava chegando e esse é o status atual. Depois disso, só ver alinhar a política ali, né? Passar paraa frente sem impedimentos, pessoal.

**Gustavo Akira Uekita:** Boa, pessoal. Eh, de ontem para hoje foi o refresh details da parte de biometria. Eu acho que é bom filtrar por recentemente atualizados, que tem bastante coisa.

  
  

### **00:16:09**

  

**Gustavo Akira Uekita:** Obrigado. Aí da parte de da parte de separação das políticas foi a parte a primeira parte do Enum de Centro, né, que a gente tinha que adicionar o centro de custo de Econsignado. Ã, agora eu já tô fazendo o mapeamento entre produto, ou seja, da biometria de produto até a parte de cost. Eh, já tá em code review. Outro que já tá em code review também dessa parte seria a questão de adicionar os novos campos de biometria, ou seja, o cost eh esse segundo listo aqui, ó, expandir biometric análisis. Aí já vai ter a parte do mongol, dos novos índies, etc, sem impedimentos. Também já conversei com o time de motores para saber quais metadatadas a gente tem que enviar. A gente só tem que enviar o External ID e o CPF. Então, cada política vai ser rodada para uma perspecífica, tirando aquela problema do is multiple multiple participantes. A gente não tem que se preocupar com isso nesse momento. E já tô fazendo a parte de criar o biometric policy resolution, que é a parte de fazer o mapeamento entre costele cost. Beleza? Essa é a parte de políticas por enquanto que eu estou realizando na parte de baixo em quicks tá em cima, embaixo?

  
  

### **00:17:41**

  

**Gustavo Akira Uekita:** Sim, em cima. Eh, na parte de quick foi a parte de refresh resente a última análise, não a última análise com o resultado específico, né? Então, basicamente, a gente tava considerando o error com uma prioridade em cima de um, por exemplo, exemplo, um approvet, fazendo com que a gente tivesse requisições adicionais para provedores, isso causando mais custos pra gente. Isso vem a eliminar essa parte e também elimina também uma questão do cliente ficar esperando um resultado que já é veio antes, beleza? E também já tá em code review uma parte de eh outra tarefa, Luiz, uma outra parte em relação à parte de retry em no analy. Por quê? Porque eu já fiz a questão de ir até o provedor. Eu não quero perder essa chamada. Então eu já vou fazer o retry imediatamente depois do da chamada pro provedor. Isso diminui chamadas para provedor, diminui o tempo de processamento e também diminui a possibilidade de um race condition eliminar uma resposta aprovada ou reprovada de um provedor específico. Beleza? Da minha parte é isso.

**Luiz Morais:** Oh.

**Gustavo Akira Uekita:** Além disso, eu vi uma eu vi a parte que o Lucas mandou pra gente de documento de unstructure document, né, que é a parte do verify AI.

  
  

### **00:19:14**

  

**Gustavo Akira Uekita:** E vou adicionar essa tarefa para trust como click. Ela tecnicamente é outra demanda que é a parte de que um o usuário envia um documento e ele to ele leva um time out, mas o eles colocaram pra gente manter o arquivo salvo em memória para que o cliente não tenha que adicionar o documento de novo. Beleza?

**Luiz Morais:** Beleza. Eu já tinha resolvido algumas aplicado alguns ajustes, né, como a questão do p\*\*\* duplicado, cabeçalho duplicado, mas ontem ainda ficou mais, fez mais testes, eh, rodei mais cenários para achar mais coisas e ainda achei. E quatro, por exemplo, tem aberto e quatro que coisas que não dá para passar. Por exemplo, ele tá, se ele apertar para substituir imagem sem querer, que é muito próximo de avançar, fechar a câmera de novo, ele quebra toda a tentativa, faz a pessoa voltar lá do início. Então isso atrapalha leads, eh, porque o CAF emite um CAF close error e aí é enviado pro shell, que trata isso como erro e quebra toda a aplicação. Isso aí deve ser transformado em uma action para não ser tratado como um impeditivo, entre outras coisas, eh, como bastante espaço na área de cima, eh, mesmo com scroll não dá para ver eh aquelas Okay.

  
  

### **00:20:59**

  

**Luiz Morais:** assinaturas eh da parte de baixo. Em outras áreas que não tem o botão fixo, é preciso dar muito scroll para ver tudo. Ou seja, alguns ajustes que quando ele tá renderizado aí no modo widit, porque ele tem o modo widit, tem um outro modo lá. Quando ele tá renderizado nesse modo, ele tá tá precisando desses ajustes. Eh, vou aplicar aí esses quatro ajustes, ver se não tem mais coisas. E tô encerrando o último ponto aqui é a questão da flag. Tô verificando como a gente faz essa flag de rollout, porque não tem flag n front, mas verifiquei que tem flags npf deles. Verificar essa possibilidade aí, pra gente fazer esse teste AB. Da minha parte é isso. Tô demorando um pouco mais porque tem esses ajustes. Vai ser diferença aí no modo

**Erika Miwa Takahama:** Luiz, eh, você chegou a ver aquela questão da tela preta que eu tinha te mandado no no privado, que era da da certa. Eu lembro que você tinha comentado que acho que era alguma coisa do comportamento deles, né?

**Luiz Morais:** isso. Eu deixei, eu fiz uma verificação, constatei que tá em todos assim, principalmente com a internet um pouco mais lento.

  
  

### **00:22:16**

  

**Luiz Morais:** Ele demora, uma demora que tem para renderizar. Ele vai abrindo a câmera, todo mundo entender, fica preto um pouquinho, depois começa os aparece os controles da câmera. Eh, agora eu deixei no backlog isso daí porque tá tendo outras coisas, né, de prioridades, inclusive na própria capa que já foi aplicada. questão do benéfes também é importante pra gente mandar um volume maior e aí perceber também mais coisas,

**Erika Miwa Takahama:** Boa.

**Luiz Morais:** viu?

**Erika Miwa Takahama:** É boa.

**Luiz Morais:** Então tá bem lá.

**Erika Miwa Takahama:** Eu tô ao aos poucos porque tem bastante gravações acompanhando também a as session replays. E aí eu vou tentar anotar se eu tô reparando se tá demorando muito ou não esse essa tela preta, porque é estranho, né? Porque eles deveriam ter colocado load, alguma coisa no lado deles, mas fica só preto assim. M.

**Luiz Morais:** É, eu ainda vou verificar se é uma questão dele ou não. Tem algo que, por exemplo, a tela sobe e fica o a câmera como no meio para cima, o topo some. Eh, mas eu vi também que acontece em uma tela nossa. É isso de quando alguém fica insistindo assim em puxar para cima ver se tem algo abaixo, a tela ela fica meio que perde a parte de cima.

  
  

### **00:23:27**

  

**Luiz Morais:** É, mas é teve dois runs com isso daí mesmo sem a pessoa conseguir apertar no botão tá perdendo

**Erika Miwa Takahama:** Entendi.

**Luiz Morais:** limpo.

**Erika Miwa Takahama:** Entendi.

**Luiz Morais:** Então essas coisas eu coloquei no backlog como documentos mal enquadrado também,

**Erika Miwa Takahama:** Tá beleza.

**Luiz Morais:** mas coisas que não atrapalham, tá?

**Erika Miwa Takahama:** M.

**Luiz Morais:** No geral o CF da o da CAF, ele é bom. Eu puxei até hoje aqui a gente tá sempre se mantendo assim 20% acima da conversão da Serasa. Normalmente ali entre 87, 90 e poucos por. Exceto quando entra novas capturas muito aí cai pressionando para baixo depois vai lá e equilibra de novo. Por isso que é bom antigo mandar logo para benessar um logo maior sobre o no já de assunto. Teve um caso que o Akira até comentou que ele ajudou aí a olhar. Trouxeram três tickets da CAF, dois já foram tratados. Eu vi que já foram tratados parcialmente. Eh, teve esse tecido do upload aí, o upload demorando mais de 30 segundos não foi tratado ainda porque não é normal. Não peguei nenhum caso no LAN, por isso que eu não mandei nenhum tratamento, mas vou ver o que faço com isso aí também.

  
  

### **00:24:34**

  

**Luiz Morais:** Mas já repetindo, a CAF no geral ela está bem melhor do que o Será 20% acima na conversão. Essas esses reportes dele devem ser porque a observabilidade já tá bem melhor. Permite muito permite ver muito mais oportunidade de melhoria.

**Erika Miwa Takahama:** Boa. No.

**Gustavo Akira Uekita:** Só é só um ponto, pessoal. eh vai anotando essas questões, principalmente da CAF, que a gente pode mandar para eles em um documento específico, anotando todos os pontos, pedindo melhorias, etc. A gente tem uma comunicação bem próxima deles e também que tem alguns pontos CSS, etc, que a gente faz manualmente, que seria interessante eles colocarem como opções. Então, é bom a gente já pedir tudo de uma vez que já a gente já consegue fazer um acompanhamento mais fácil.

**Luiz Morais:** Isso, exatamente por isso que eu tô acumulando aqui. Por um lado, são coisas que eu não, por ser tão pequeno assim, o impacto não mexe com ninguém, tudo o pessoal consegue terminar a captura. Eh, não priorizei. E também pra gente para ver se se é o caso do que o nosso MF que pode que tá acontecendo com isso junto e também para acumular e mandar tudo de vez para eles daqui alguns dias.

  
  

### **00:25:53**

  

**Luiz Morais:** Por agora não tá muito urgência, né?

**Erika Miwa Takahama:** Eh, outra dúvida, a gente acabou colocando os eventos desse da Único no segment do CAF,

**Luiz Morais:** do CAF. Sim. E bem mais do que o Serasa,

**Erika Miwa Takahama:** tá?

**Luiz Morais:** viu? Tudo que faz, abre a tela, fecha a tela, escolhe o documento, eh, vai para upload, vai pra foto, tudo isso tá registrando tanto no segment, mandando pro segment, quanto no run.

**Erika Miwa Takahama:** Tá.

**Luiz Morais:** a gente consegue ver lá também quase todas as actions que ele faz vai

**Erika Miwa Takahama:** Eh,

**Luiz Morais:** pular.

**Erika Miwa Takahama:** boa. Você chegou a fazer algum dashboard?

**Luiz Morais:** Dashboard ainda não.

**Erika Miwa Takahama:** Tá, eu vou eu não me espero,

**Luiz Morais:** Ah,

**Erika Miwa Takahama:** né?

**Luiz Morais:** porque a gente tá com bastante,

**Erika Miwa Takahama:** Tô falando. Uhum.

**Luiz Morais:** tá demorando até um pouco já essa demanda da caporizando fazer o inour pra gente mandar pros outros consumidores. E aí depois eu faço esse dashboard aí. Se você vê que não dá para ir acompanhando pelo run, você vê alguma coisa que você necessita, qual coisa você dá um toque.

  
  

### **00:26:52**

  

**Luiz Morais:** Mas, por exemplo, a conversão. Se você quiser ver naquele dashboard de ingestão, você já consegue ver a conversão, tá? Normalmente 87, 90%.

**Erika Miwa Takahama:** É, é porque eu vou tentar puxar, vou usar o cloud aqui para ver se eu consigo eh fazer os dash no mixpion, porque a Eu tô mantendo uma visão lá de componente e também o Raul fez uma de conversão por esteira. Então, se a gente conseguir já juntar tudo e a gente consegue ver certinho a conversão de um componente para outro,

**Luiz Morais:** Boa,

**Erika Miwa Takahama:** sabe?

**Luiz Morais:** boa.

**Erika Miwa Takahama:** Vai ficar melhor.

**Gustavo Akira Uekita:** M.

**Luiz Morais:** Se você conseguir já ir fazendo,

**Erika Miwa Takahama:** Да.

**Luiz Morais:** seria bom, porque depois desse daí, esse esse daí a gente que tem um orquestrador, que é importante que a gente mande rápido porque vai ajudar a entender melhor, entender não, a complementar essa melhoria do do CAF aí, porque quando um falhar vai jogar outro, joga o CAF, se o CAF falhar joga o Serasa. Então a gente pra gente tentar uma estabilidade muito boa e aí não tá no radar priorizar dashboard por agora, viu?

  
  

### **00:27:54**

  

**Luiz Morais:** Se puder puxar isso daí seria bom.

**Erika Miwa Takahama:** Fechou. Vou ver. Vou tentar aqui. Mas eu acho que o padrão dos eventos desse do nosso desse componente tá igual o resto, né? o mesmo padrão.

**Luiz Morais:** tá o mesmo padrão, só que ele manda mais eventos ainda. Se você quiser mais algum, por exemplo, eu quero que ele quando ele clicar lá no para selecionar o tipo de documento, mande. Acho que só tá indo se ele se ele abre a tela. Qualquer coisa mais você pode pedir que a gente pode mandar,

**Erika Miwa Takahama:** A gente tá eh a gente tem alguma documentação de tudo que a

**Luiz Morais:** viu?

**Erika Miwa Takahama:** gente tem de evento do segment?

**Luiz Morais:** documentação, não.

**Erika Miwa Takahama:** Угу.

**Luiz Morais:** A gente inclusive precisa eh depois melhorar um ACLzinho, porque o segment ele trabalha de um jeito, a gente meio que converte nos mesmos tipos de eventos para mandar. O Cerasa trabalha de outro, converte o mesmo tipo para mandar para lá. E como, por exemplo, o CAP tem mais eventos do que o Serasa, corre risco daqui a pouco a gente ficar criando evento, tipo de evento para cada um.

  
  

### **00:28:54**

  

**Luiz Morais:** Mas seria bom se já começasse a consumir lá do lado do segment, até mesmo pra gente entender qual seria a melhor forma da gente fazer isso, viu?

**Erika Miwa Takahama:** Uhum. Eh, eu vou vou vou ver o que eu consigo fazer com Cloud aqui. Vou perguntando para ele para ver se ele consegue entender e mapear alguns desses eventos e aí qualquer coisa eu chamo vocês.

**Luiz Morais:** Só lembra que tem um dia de delay, viu?

**Gustavo Akira Uekita:** É, mas eu acho que todos os eventos já estão lá.

**Erika Miwa Takahama:** Boa. É.

**Gustavo Akira Uekita:** Já faz um tempo que a genteou os eventos da CAF também.

**Luiz Morais:** Para quem for consultar, só para não assustar, o primeiro dia da car tem assim um monte de criadas e não finalizadas porque foi aberto a flagu em auto também, então criou 141 e aí eu fechei, mas depois quando ele vai finalizar ele muda de proasa. Então isso o primeiro dia que foi computar conversão tá lá embaixo, mas por isso daí o que aconteceu.

**Gustavo Akira Uekita:** Depois a gente tem que rever essa parte de tags, né, que a gente fala, né, os seus eventos já não,

**Luiz Morais:** começando a ficar meio precisando de uma organização aí.

  
  

### **00:30:06**

  

**Gustavo Akira Uekita:** a gente já precisa fazer uma série para customizar em documentos mesmo, porque fica muito confuso quando você vai ver que cada SDK vai emitir um tipo de erro e a gente considera um tipo de erro específico do SDK. Aí, por exemplo, para criar um dashboard único para ver isso, por exemplo, fica bem ruim de comparar, né? Quando a gente vai comparar, por exemplo, erros de câmera, erros de qualquer tipo de erro, na verdade fica bem difícil de comparar um para um, a ser que a pessoa tenha muito contexto. E um dashboard não é muito legal. A pessoa tem que ter muito contexto para entender ele.

**Luiz Morais:** Então tem que ser mais alto nível mesmo.

**Gustavo Akira Uekita:** A gente pode criar uma padronização e a gente enviar metadatados de metadatados específicos.

**Luiz Morais:** Agora, se a gente encontar as melhorias que a gente poderia fazer, a gente tem as 300 aí.

**Gustavo Akira Uekita:** Ah,

**Luiz Morais:** Então,

**Gustavo Akira Uekita:** se for por isso, amigo, a gente tem trabalho até pelo resto da vida. Não se preocupem. melhorias sempre existirão

**Luiz Morais:** talvez coisas assim não se priorize tão cedo, a menos que se for fazer um dashboard lá, esteja muito ruim depois da conversão.

  
  

### **00:31:18**

  

**Gustavo Akira Uekita:** assim. Na verdade, eu acho que quando a gente tiver revendo alguma parte de melhoria, já dá pra gente meio que fazer um criar um um artigo de spike já.

**Luiz Morais:** É, ou então se tiver alguma necessidade aí do negócio que torne, possa priorizar isso daí, entendeu?

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** Aí você dá um, você avisa, Érica, porque não tá priorizado pro nosso backlog aqui por enquanto, viu? Mas até pequenas melhorias, se você puder, são coisas muito rápidas de fazer. Essa padronização a gente falou aqui com aquira que é mais um pouco mais gostoso,

**Gustavo Akira Uekita:** Sim,

**Luiz Morais:** mas qualquer coisa você vai falando aí a gente vai pequenas melhorias, é bem rápido, né?

**Gustavo Akira Uekita:** é quick, a gente podia separar um tempo também pra gente fazer quick wins durante o arter, né? que a gente tem bastante coisinha em cuinpas.

**Luiz Morais:** É, mas você vê, ó, essas coisas que o pessoal notou aí, que Lucas mandou, isso aí para enxergar isso no casa, é muito difícil.

**Gustavo Akira Uekita:** É quase impossível.

**Luiz Morais:** E são coisas pequeninhas, pequenininhas, cara, que não tá afetando quase ninguém.

  
  

### **00:32:28**

  

**Luiz Morais:** normalmente afeta a pessoa, depois ela vai lá e resolve de novo.

**Gustavo Akira Uekita:** Sim. É um retrabalho, por exemplo, o uma coisa que o terceiro lá de unstructur document, que é a parte de documentos não estruturados, de comprovante de renda, por exemplo, cara, é um retrabalho de 1 minuto e meio do cliente indo lá abrindo de novo o documento, por causa que teve o erro. A gente economizaria 1 minuto e meio do cliente, mas a gente de qualquer forma não perdeu o leit.

**Luiz Morais:** He. né?

**Gustavo Akira Uekita:** É uma coisa muito difícil de pegar se a gente não tivesse essa visibilidade.

**Luiz Morais:** E e nos testes de validação, testes endiciais, não tem como porque ali você teria que rodar sem cenários para poder pegar essas coisas. Para você questão do erro, você fecha a câmera na segunda tentativa, você volta pro início no benéf de for. Aí a gente teria que ficar testando todas as respostas do CA para poder pegar um negócio desse aí, entendeu?

**Gustavo Akira Uekita:** É, não vale, não vale a pena. Primeiro que o teste change ia demorar 15 anos para terminar. Segundo que a pipeline ia a gente ia ter um tempo de entrega muito devagar por causa disso.

  
  

### **00:33:36**

  

**Gustavo Akira Uekita:** Se a gente esperasse um teste a gente ia acabar com mais de 200 casos, por exemplo, ia ficar inviável.

**Luiz Morais:** É, a gente acompanha um pouquinho no início aí o a implantação e depois Cató vendo

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** as casas de de de perda aí na conversão tratando, né?

**Gustavo Akira Uekita:** A gente faz, a gente tem que fazer um repasse mais firme da CAF,

**Luiz Morais:** É,

**Gustavo Akira Uekita:** por causa que eu acho que não deu para repassar da última vez. É.

**Luiz Morais:** eu já vou até já tava aqui pensando na mensagem da resposta pro Lucas aí e já propor um uma caí de passagem, porque não compensa a gente ficar olhando esses casos aí também não, porque são casos meio quase cosméticos já, de melhorias que fazem sentido, mas um impacto muito pequeno não é o caso da gente pegar.

**Gustavo Akira Uekita:** Não é devido pra gente.

**Luiz Morais:** Catelió já.

**Gustavo Akira Uekita:** Eu e e é o famoso já entrou na nuance se é nosso ou se é de catóis.

**Luiz Morais:** Isso aí já é catelor, praticamente.

**Gustavo Akira Uekita:** Eh, basicamente sim. É,

**Luiz Morais:** Coisas muito refinadas já.

**Gustavo Akira Uekita:** é que é que eh já tá no ownership já meio deles já.

  
  

### **00:34:44**

  

**Luiz Morais:** Já é melhor nem

**Gustavo Akira Uekita:** É que o near é um negócio muito estranho para mim com cator, mas beleza. Falou Érica.

**Luiz Morais:** discutir, só vai passando.

**Gustavo Akira Uekita:** Exato. Mas assim, é uma parte bem legal. Você viu a parte de chamado que eles abre o o ticket em si, cara?

**Luiz Morais:** Nossa,

**Gustavo Akira Uekita:** É muito detalhado,

**Luiz Morais:** ficou bem completo. Só não colocou a lap,

**Gustavo Akira Uekita:** é muito,

**Luiz Morais:** né? Deixa pegar lapar sessão,

**Gustavo Akira Uekita:** é, eu só senti saudade da LP.

**Luiz Morais:** mano.

**Gustavo Akira Uekita:** Eu falei:"Nossa, cara, que legal".

**Luiz Morais:** Mandar só a lápis.

**Gustavo Akira Uekita:** Mas assim,

**Luiz Morais:** Não precisa falar tanto.

**Gustavo Akira Uekita:** pô, eu, eu eu tava lá procurando a lap, não tem. Eu fal, bicho,

**Luiz Morais:** Mas ele mandaram a sessão pelo menos.

**Gustavo Akira Uekita:** tanto texto,

**Luiz Morais:** Pelo menos mandaram a sessão

**Gustavo Akira Uekita:** eh,

**Luiz Morais:** e aquela sessão peguei a L. Eu não peguei o Claudinho aqui.

  
  

### **00:35:32**

  

**Luiz Morais:** Mandei Claudinho faça uma tabela relacionando cada tip com a lápis, com o problema e com os PRs que a gente mandou para ver se todos resolveram. A gente fez uma tabelinha aqui.

**Gustavo Akira Uekita:** cara. Nossa. Ah, se perguntarem para vocês se somos responsáveis pela tela de Pix do consignado, não somos, tá? Se som respons.

**Luiz Morais:** Tela de PX. É aquela, é aquela da do do lead form de auto ou outra pix.

**Gustavo Akira Uekita:** As duas iguais, tá?

**Luiz Morais:** Hum.

**Gustavo Akira Uekita:** As duas são a mesma. Não somos responsáveis. Ã, fale com a BU. Recomende pra pessoa falar com a BU que é responsável pela esteira.

**Luiz Morais:** Ab de Abd E

**Gustavo Akira Uekita:** Ou é BU de auto equity ou BU de benefícios. E se for uma parte de política, fala para falar com 10 e motores. O direcionamento, então é, se tem erro na tela, fala com a BU. Se tem erro na política, chama 10 de motores. Beleza? É que já chegou umas três perguntas diferentes para mim e hoje eu já tô assim, daqui a pouquinho vão chamar o time inteiro, então melhor já dar o direcionamento.

  
  

### **00:36:44**

  

**Gustavo Akira Uekita:** Ah, resposta rápida. Se perguntarem se somos responsáveis pela parte de PIC. Fre, nós somos responsáveis pela parte de PIC somente porque escolhemos o provedor. Não somos responsáveis pela parte de implementação, pois foi implementado pelo time de 10 na parte de política.

**Luiz Morais:** Pera aí. Escolhemos provedor.

**Gustavo Akira Uekita:** E tá bom,

**Luiz Morais:** É, contextualiza aí, por favor, aqui

**Gustavo Akira Uekita:** vamos lá. Eh, 2020, que ano foi? Ano passado 25. Estávamos entregando e consegnado, certo? Na época tudo ia para políticas, eh, tudo que era para ser rápido ia para políticas em relação a tanto biometria, documentoscopia, etc. Tanto que a gente tem um monte de política por aí. O que que acontece? Para ter o menor impacto possível para a implantação de operações aqui em Trust, nós fizemos o quê? Escolhemos o provedor de dados bancários, que é a parte da Netrin, que faz a parte do Pix, certo? Só que nós não implementamos.

  
  

### **00:37:48**

  

**Gustavo Akira Uekita:** Quem implementou foi 10.

**Luiz Morais:** M.

**Gustavo Akira Uekita:** 10 fez isso com as políticas, ou seja, fez a integração da política que faz a questão de chamar a netrin e a tela em si foi desenvolvida, se se eu não me engano, pela BU. Se eu não me engano, foi a BU mesmo. É, foi a BU. foi a BU de benefícios na época, tanto que hoje vai ser reutilizável, né? Tanto que Auto Equit tá usando.

**Luiz Morais:** Boa,

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** boa. Vou saber. Foi 2025 chegar. Legal.

**Gustavo Akira Uekita:** é é uma parte bem é uma nuance bem específica de Trusth, que nós fizemos escolhas, mas não nosso, sinceramente, mas nós não somos responsáveis.

**Luiz Morais:** Quase pai da criança, mas não foi nem pai já namorou.

**Gustavo Akira Uekita:** E e a gente é tipo, a gente é tipo, sabe quando você escolhe o nome da criança,

**Luiz Morais:** Você é ex do

**Gustavo Akira Uekita:** mas você não é pai necessariamente?

**Luiz Morais:** da mãe da criança. Vai

**Gustavo Akira Uekita:** Exato. Você nós é o pai que abandonou. É, gente A gente é pai. A gente é o pai que olha de longe. Quem cuida é outro. Beleza.

**Luiz Morais:** É que tem um pai que faz, o pai que cuida. No caso a gente nem nem fez, só pensou em fazer.

**Gustavo Akira Uekita:** Nem fez, só planejou.

**Luiz Morais:** É.

**Gustavo Akira Uekita:** A gente nem fez, nem cuida. A gente só planejou mesmo. Mas é isso, cara. E a parte principal dessa questão da netrinha é saber que a gente não é responsável. Quem é responsável é 10 e a BU específico. Pô, valeu,

**Luiz Morais:** Boa.

**Gustavo Akira Uekita:** Luiz,

**Luiz Morais:** Valeu, Akira.

**Gustavo Akira Uekita:** até mais. Ciao. Ciao.

  
  

### **A transcrição foi encerrada após 00:39:39**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr