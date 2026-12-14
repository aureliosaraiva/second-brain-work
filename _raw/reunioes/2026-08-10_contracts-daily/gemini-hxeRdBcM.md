# **ð Observações**  

 ago. 10, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA4MTBUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1VI67bp3KmxNaTfsxQ1j_pqsL3Syq0-6QAQRhxeRdBcM/edit?usp=drive_web&tab=t.9e5x2zbdp83h) 

  
  

### **Resumo**

A reunião abordou migrações de sistemas, status de componentes e a análise de falhas em contratos emitidos.  
  
**Organização de backlog e migrações**  
A equipe revisou o backlog e discutiu a estratégia de migração das aplicações para a versão 3. Pesquisas técnicas sobre abstração de rotas definirão o caminho da implementação.  
  
**Análise de falha contratual**  
A emissão incorreta de 13000 contratos de benefícios revelou lacunas no monitoramento entre ambientes de produção. O grupo avaliou que a responsabilidade ponta a ponta precisa de maior clareza.  
  
**Melhorias na plataforma digital**  
Foi decidida a implementação de guardrails e validações automáticas no cadastro de modelos para mitigar erros humanos. Discussões sobre experiência do desenvolvedor entrarão no planejamento de longo prazo.

  
  

### **Próximas etapas**

  - \[Natan Rodrigues De Oliveira\] Ajustar backlog SGM: Mover a tarefa de spike para a coluna To Do. Assim, será possível realizar o refinamento necessário.
  - \[Natan Rodrigues De Oliveira\] Validar entrega consignado: Alinhar com Erika a remoção da barra de progresso e o texto específico da unidade de negócio na última tela. Isso garantirá a conformidade da experiência do usuário.
  - \[Natan Rodrigues De Oliveira\] Analisar integração mobile: Investigar com Mateus Alcova o comportamento do script ClickSign que não está sendo clicável na emulação mobile. Caso o problema persista, testar a integração via USB com o Chrome.
  - \[Maicon Barbosa Fiuza\] Revisar funcionalidade endereço: Liberar a implementação da inclusão de endereços de ativos residenciais no front-end do BSP. Realizar a revisão técnica do mapeamento efetuado.
  - \[Ronaldo Dias\] Coletar contatos emergenciais: Obter os números de telefone dos membros da equipe no perfil do Slack para acionamentos em situações de emergência. Organizar uma planilha caso necessário.
  - \[Ronaldo Dias\] Agendar folga equipe: Coordenar o período de descanso para Henrique e Renato devido ao trabalho realizado no fim de semana. Garantir que as horas extras sejam compensadas.

  
  

### **Detalhes**

  - **Limpeza e Organização de Tarefas**: O grupo iniciou a reunião organizando o backlog, com Renato Filippelli confirmando a remoção de tarefas do SGM e a necessidade de validar o fechamento do Click V3, além da automação de tarefas em nuvem ao realizar merge ([00:05:03](https://docs.google.com/document/d/1VI67bp3KmxNaTfsxQ1j_pqsL3Syq0-6QAQRhxeRdBcM/edit?ouid=108913238464406425154#heading=h.rz9cjqnid0yv)).
  - **Estratégia de Restruturação para V3**: Foi discutido o objetivo de migrar todas as aplicações para a versão V3, uma vez que algumas, como o SGM, ainda acessam a V1. A equipe determinou que, embora o desejo seja a migração direta, pode ser necessária uma pesquisa (spike) para definir se haverá abstração nas rotas atuais ou uma migração direta das aplicações ([00:05:53](https://docs.google.com/document/d/1VI67bp3KmxNaTfsxQ1j_pqsL3Syq0-6QAQRhxeRdBcM/edit?ouid=108913238464406425154#heading=h.59oneo45dsx1)).
  - **Status do Inner Source Auto Equity**: Renata Dias Batista reportou estar à frente do backend do projeto, realizando testes no ambiente de staging ([00:07:44](https://docs.google.com/document/d/1VI67bp3KmxNaTfsxQ1j_pqsL3Syq0-6QAQRhxeRdBcM/edit?ouid=108913238464406425154#heading=h.2q6g2bniy2r5)).
  - **Orquestração e Edição de Propostas**: O grupo debateu a possibilidade de remover a edição e o resumo de propostas do componente BSP Contract, visto que a tela atual é utilizada pelo consignado e pode sofrer impacto. A equipe decidiu que, antes de remover o componente, é necessário avaliar se existe uma inteligência específica por produto que exija a manutenção do recurso ([00:08:51](https://docs.google.com/document/d/1VI67bp3KmxNaTfsxQ1j_pqsL3Syq0-6QAQRhxeRdBcM/edit?ouid=108913238464406425154#heading=h.xmg5cq59j13)).
  - **Atualizações do Inner Source Consignado**: Natan Rodrigues De Oliveira informou que a maioria das entregas foi concluída, faltando ajustes na barra de progresso e no texto, os quais serão alinhados com Erika Miwa Takahama ([00:09:56](https://docs.google.com/document/d/1VI67bp3KmxNaTfsxQ1j_pqsL3Syq0-6QAQRhxeRdBcM/edit?ouid=108913238464406425154#heading=h.5i6670wvbb8j)). Há um problema técnico na integração do script da ClickSign com o mobile, que está sendo investigado com Mateus Alcova, com a previsão de entrega dos três cenários principais de consignado até quarta-feira ([00:10:59](https://docs.google.com/document/d/1VI67bp3KmxNaTfsxQ1j_pqsL3Syq0-6QAQRhxeRdBcM/edit?ouid=108913238464406425154#heading=h.gg7umyu7lj3p)).
  - **Migração da SCD para Fintec**: Maicon Barbosa Fiuza está conduzindo a pesquisa (spike) sobre esta migração, e Rafael está analisando as liberações de endereços IP relacionadas ao banco de dados Mongo ([00:12:03](https://docs.google.com/document/d/1VI67bp3KmxNaTfsxQ1j_pqsL3Syq0-6QAQRhxeRdBcM/edit?ouid=108913238464406425154#heading=h.vpt7mt3zlz0p)).
  - **Inclusão de Endereços de Ativos no Front-end do BSP**: Maicon Barbosa Fiuza está finalizando a inclusão de endereços de ativos residenciais no front-end do BSP ([00:12:03](https://docs.google.com/document/d/1VI67bp3KmxNaTfsxQ1j_pqsL3Syq0-6QAQRhxeRdBcM/edit?ouid=108913238464406425154#heading=h.vpt7mt3zlz0p)). O processo mantém um método de busca alternativo caso não haja endereço disponível, garantindo a continuidade do funcionamento atual, e será liberado para revisão ([00:12:58](https://docs.google.com/document/d/1VI67bp3KmxNaTfsxQ1j_pqsL3Syq0-6QAQRhxeRdBcM/edit?ouid=108913238464406425154#heading=h.zeoz46g1ppa5)).
  - **Relato de Incidente com Contratos de Benefícios**: Ronaldo Dias relatou um problema ocorrido na sexta-feira, onde 13.000 contratos foram emitidos sem variáveis de garantia, pois, embora o modelo HTML tenha sido atualizado, a configuração das variáveis no ambiente de produção foi omitida ([00:14:11](https://docs.google.com/document/d/1VI67bp3KmxNaTfsxQ1j_pqsL3Syq0-6QAQRhxeRdBcM/edit?ouid=108913238464406425154#heading=h.f0wxjl4814ik)). Isso gerou a necessidade de discutir uma inclusão de aditivo textual para corrigir a situação sem exigir uma nova assinatura dos clientes ([00:16:10](https://docs.google.com/document/d/1VI67bp3KmxNaTfsxQ1j_pqsL3Syq0-6QAQRhxeRdBcM/edit?ouid=108913238464406425154#heading=h.ijid8a5cg2qz)).
  - **Discussão sobre Processos e Falhas Técnicas**: Guilherme Malinski e Ronaldo Dias avaliaram que o incidente decorreu de um erro de processo, pois não houve acompanhamento da entrega em produção. O debate focou na responsabilidade do modelo Inner Source, com Renato Filippelli ressaltando que, embora a plataforma ofereça o serviço, falta clareza para as BUs sobre a necessidade de realizar esse monitoramento ponta a ponta ([00:17:26](https://docs.google.com/document/d/1VI67bp3KmxNaTfsxQ1j_pqsL3Syq0-6QAQRhxeRdBcM/edit?ouid=108913238464406425154#heading=h.ra3kn43jqocr)).
  - **Melhorias de Segurança e Validação na Plataforma**: O grupo discutiu a necessidade de implementar guardrails e validações automáticas no cadastro de templates para garantir que todos os parâmetros estejam presentes e configurados corretamente, diminuindo o risco de erro humano ([00:19:28](https://docs.google.com/document/d/1VI67bp3KmxNaTfsxQ1j_pqsL3Syq0-6QAQRhxeRdBcM/edit?ouid=108913238464406425154#heading=h.7lg1a3omc7er)).
  - **Responsabilidades e Documentação**: Natan Rodrigues De Oliveira mencionou a existência de documentação sobre a atualização de templates, a qual foi seguida pela equipe de benefícios até o ambiente de staging, indicando que o erro foi especificamente na etapa de publicação em produção ([00:22:19](https://docs.google.com/document/d/1VI67bp3KmxNaTfsxQ1j_pqsL3Syq0-6QAQRhxeRdBcM/edit?ouid=108913238464406425154#heading=h.g3bczduetqza)). Quanto às melhorias de plataforma, a equipe avaliou que o time de Cateló, atualmente focado em self-healing e triagem de chamados, pode não ter espaço imediato para priorizar essas evoluções ([00:21:19](https://docs.google.com/document/d/1VI67bp3KmxNaTfsxQ1j_pqsL3Syq0-6QAQRhxeRdBcM/edit?ouid=108913238464406425154#heading=h.wxanmtrlyhu1)).
  - **Planejamento de Melhorias na Experiência do Desenvolvedor**: A equipe concordou em manter a discussão sobre guardrails e a melhoria da experiência do desenvolvedor (DevEx) no radar, buscando encaixar essas melhorias no roadmap futuro para tornar a plataforma mais segura e simples, sem a urgência de uma solução imediata ([00:24:36](https://docs.google.com/document/d/1VI67bp3KmxNaTfsxQ1j_pqsL3Syq0-6QAQRhxeRdBcM/edit?ouid=108913238464406425154#heading=h.8mh5ewqqtlu1)).
  - **Disponibilidade para Emergências**: Ronaldo Dias solicitou que os integrantes da equipe verifiquem a disponibilidade no perfil do Slack para casos de emergência, reforçando que não existe obrigatoriedade de sobreaviso, mas que o apoio voluntário em situações críticas é bem-vindo ([00:26:56](https://docs.google.com/document/d/1VI67bp3KmxNaTfsxQ1j_pqsL3Syq0-6QAQRhxeRdBcM/edit?ouid=108913238464406425154#heading=h.56a8c0flbwnj)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=N0iUXBEL1QQ8sn-vh1UWDxISOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 10, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:00:52**

  

**Renato Filippelli:** Так.

**Natan Rodrigues De Oliveira:** Alô. E aí, Ren?

**Renato Filippelli:** Beleza.

**Maicon Barbosa Fiuza:** E aí, gente? Bom

**Natan Rodrigues De Oliveira:** Bom dia,

**Renato Filippelli:** Bom dia,

**Natan Rodrigues De Oliveira:** Ja.

**Maicon Barbosa Fiuza:** dia,

**Natan Rodrigues De Oliveira:** E aí, gente, como é que foi o final de semana? Conseguiram curtir?

**Renato Filippelli:** Graças a Deus, tô com saudade já.

**Natan Rodrigues De Oliveira:** Até até tu que tava doente.

**Renato Filippelli:** Ah,

**Natan Rodrigues De Oliveira:** Que

**Renato Filippelli:** eu tô não tô mais doente não,

**Natan Rodrigues De Oliveira:** massa.

**Renato Filippelli:** mas tô com resquício, né? Nem lembro mais. Mas o nariz fica meio entupido, mas faz parte.

**Natan Rodrigues De Oliveira:** Não,

**Renato Filippelli:** Tô acostumado com isso.

**Natan Rodrigues De Oliveira:** que bo dá para curtir,

**Renato Filippelli:** Ó,

**Natan Rodrigues De Oliveira:** né?

**Renato Filippelli:** que engraçado. O Silor tá tentando fazer face, né? Tá vendo essa luzinha piscando?

**Natan Rodrigues De Oliveira:** Não,

**Maicon Barbosa Fiuza:** É aqui não

  
  

### **00:03:01**

  

**Renato Filippelli:** Agora,

**Natan Rodrigues De Oliveira:** não,

**Renato Filippelli:** agora não.

**Maicon Barbosa Fiuza:** faz.

**Renato Filippelli:** Oxe.

**Natan Rodrigues De Oliveira:** não.

**Maicon Barbosa Fiuza:** Acho que é o quadradinho que fica aqui no mid que às vezes eu não agora

**Renato Filippelli:** Ah, ele corta, será?

**Natan Rodrigues De Oliveira:** Ah, agora sim. Tô vendo, tô

**Renato Filippelli:** Ah,

**Maicon Barbosa Fiuza:** tá

**Natan Rodrigues De Oliveira:** vendo.

**Renato Filippelli:** só que não pisca na vida real. É tipo a frequência da câmera que consegue pegar,

**Natan Rodrigues De Oliveira:** Nossa, sério?

**Renato Filippelli:** sabe?

**Natan Rodrigues De Oliveira:** Caraca. Caraca.

**Maicon Barbosa Fiuza:** que bizarro.

**Renato Filippelli:** Ele não pisca aqui. É tipo aquele negócio do celular que a gente não vê que acontece,

**Natan Rodrigues De Oliveira:** Caraca,

**Renato Filippelli:** sabe? Bizarro,

**Natan Rodrigues De Oliveira:** bizarro.

**Renato Filippelli:** né?

**Natan Rodrigues De Oliveira:** Caraca,

**Renato Filippelli:** É um bug, Maicon. Depende do ponto de vista.

**Natan Rodrigues De Oliveira:** depende de ponto de vista. Para mim é uma fitura, é muito

  
  

### **00:03:52**

  

**Maicon Barbosa Fiuza:** Se lápis cança é doido. Demais.

**Natan Rodrigues De Oliveira:** massa.

**Henrique Luiz Sousa:** E aí, gente, bom dia.

**Natan Rodrigues De Oliveira:** Aí,

**Renato Filippelli:** Bom dia,

**Natan Rodrigues De Oliveira:** hein?

**Erika Miwa Takahama:** Bom dia, Erika.

**Renato Filippelli:** Ja.

**Natan Rodrigues De Oliveira:** Bom

**Henrique Luiz Sousa:** Ja.

**Natan Rodrigues De Oliveira:** dia. Dá para começar, né? Acho que dá para compartilhar

**Henrique Luiz Sousa:** Bora.

**Natan Rodrigues De Oliveira:** aqui.

**Guilherme Malinski:** E aí, galera?

**Maicon Barbosa Fiuza:** G

**Henrique Luiz Sousa:** Gue

**Guilherme Malinski:** Belê,

**Natan Rodrigues De Oliveira:** E aí,

**Guilherme Malinski:** bom

**Natan Rodrigues De Oliveira:** bom dia.

**Guilherme Malinski:** dia.

**Natan Rodrigues De Oliveira:** Beleza, gente? Bora lá. Aqui tem que mudar, né?

**Renato Filippelli:** Você

**Natan Rodrigues De Oliveira:** Talvez colocar só pequenas evoluções ou fechar esse cara e abrir pro Q3, Q4,

**Guilherme Malinski:** Ah, eu vou trocar ele aí,

**Natan Rodrigues De Oliveira:** mas tá beleza.

**Guilherme Malinski:** ó. Так.

**Natan Rodrigues De Oliveira:** Beleza. Não, esse aqui é secundário.

  
  

### **00:05:03**

  

**Natan Rodrigues De Oliveira:** Beleza. Eh, SGM tá com com Renato. Não tá mais descomissionado processo.

**Renato Filippelli:** mudou agora? Não sei não.

**Natan Rodrigues De Oliveira:** Não mudei não.

**Renato Filippelli:** Esse aí já foi.

**Natan Rodrigues De Oliveira:** Já foi.

**Renato Filippelli:** Já foi.

**Natan Rodrigues De Oliveira:** Pode fechar colocar tu aqui.

**Renato Filippelli:** Por favor.

**Natan Rodrigues De Oliveira:** Não sei se eu tirei.

**Renato Filippelli:** Já tá em PR

**Natan Rodrigues De Oliveira:** Beleza. É isso aqui, gente.

**Renato Filippelli:** já.

**Natan Rodrigues De Oliveira:** Esse aqui tá cancelado. Click V3. Tem um handoff, tem um refaturar remover com Renato da V1, né? Também já foi,

**Renato Filippelli:** Eu acho que sim.

**Natan Rodrigues De Oliveira:** né?

**Renato Filippelli:** Precisa automatizar meu cloud aqui para ele fechar as tesques também quando faz o merge. Mas eu vou confirmar.

**Natan Rodrigues De Oliveira:** Boa.

**Renato Filippelli:** Mas acho que já foi.

**Natan Rodrigues De Oliveira:** Eh, posso fechar ou deixo invalidation aqui?

**Renato Filippelli:** Deixa invalidation ainda. Aí eu fecho esse.

  
  

### **00:05:53**

  

**Renato Filippelli:** Mas acho que já foi.

**Natan Rodrigues De Oliveira:** Beleza. Eu lembro de ter visto alguma coisa assim.

**Guilherme Malinski:** Se esse aí fechou. No. É, não,

**Natan Rodrigues De Oliveira:** Eh,

**Guilherme Malinski:** não tem mais nada de V3D daí para mexer. É isso,

**Natan Rodrigues De Oliveira:** eu acho

**Renato Filippelli:** É mais ou menos, né?

**Guilherme Malinski:** né?

**Renato Filippelli:** a gente não vai ter que mexer no nas plataformas, na verdade a gente precisa entender eh long restructuring chamam SGM direto. Eles estão chamando a V1 ainda. A gente precisa normalizar isso ou fazendo iners ou passar para eles mudarem as rotas lá para chamar nova versão.

**Guilherme Malinski:** L

**Renato Filippelli:** É assim, a gente tem uma versão,

**Guilherme Malinski:** restructuring.

**Renato Filippelli:** a nossa ideia de de produto, negócio é de fato migrar todo mundo para V3? Eu entendo que sim.

**Guilherme Malinski:** Sim.

**Renato Filippelli:** Então, talvez tenha alguns trabalhos aí para fazer para mover alguns processos que estão fora do BSP Contracts para aderir a V3, entendeu?

**Guilherme Malinski:** Entendi.

**Renato Filippelli:** Aí eu tô falando mais do épico,

  
  

### **00:06:52**

  

**Henrique Luiz Sousa:** Mas restrict chama chama direto

**Renato Filippelli:** né?

**Henrique Luiz Sousa:** SGM,

**Natan Rodrigues De Oliveira:** SGM.

**Henrique Luiz Sousa:** né? Tá aí. Tem que mexer do lado deles então para para que eles possam ir para V3.

**Renato Filippelli:** Não, não necessariamente,

**Henrique Luiz Sousa:** Não.

**Renato Filippelli:** né? Se a gente abstrair isso na na rota que eles usam hoje,

**Henrique Luiz Sousa:** Hum.

**Renato Filippelli:** vai precisar fazer uma spike pelo menos para entender que que é melhor,

**Henrique Luiz Sousa:** Tá. Tá.

**Renato Filippelli:** sabe?

**Guilherme Malinski:** É a única aplicação que falta olhar essa L, né?

**Renato Filippelli:** Cara, não sei se é só ela,

**Guilherme Malinski:** Tá.

**Renato Filippelli:** mas eu posso. Eu, eu tinha feito alguma coisa. Não tem nada em backloger desse épico. Desculpa. Você consegue abrir aí? Nat? Eu acho que o Claudinho já fez alguma coisa aí para nós.

**Natan Rodrigues De Oliveira:** Nossa, tem bastante

**Renato Filippelli:** É,

**Natan Rodrigues De Oliveira:** coisa,

**Renato Filippelli:** mas acho que ele fez erro que mais a mais que precisava.

**Natan Rodrigues De Oliveira:** ó.

  
  

### **00:07:44**

  

**Natan Rodrigues De Oliveira:** Mas aqui tem spike,

**Renato Filippelli:** É.

**Natan Rodrigues De Oliveira:** né?

**Renato Filippelli:** Deixa, coloca para duem, por favor, Natan, que aí eu eu pelo menos a gente faz um refinamento disso,

**Natan Rodrigues De Oliveira:** Uhum.

**Guilherme Malinski:** Boa. Beleza.

**Renato Filippelli:** pessoal.

**Guilherme Malinski:** Eu deixei anotado aqui no eu eu tô considerando que a gente finalizou ali o primeiro rollout ali da das principais aplicações. Eu tô separando aqui no roadmap essa segunda parte, tá? Que seria olhar pr pras outras aplicações ali que hoje elas chamam do lado delas e como que a gente arruma isso, se a gente vai abster a necessidade deles deles precisarem ajustar do lado deles e a gente ajusta aqui ou se eles migram direto para apontar pro lado certo aqui, né? Eu já deixei aqui no ro pra gente falar.

**Natan Rodrigues De Oliveira:** Tá, fechou. Eh, indo aqui pro próximo inner source em auto equity, né? Manda

**Renata Dias Batista:** Essa aí eu tô tô front,

**Natan Rodrigues De Oliveira:** aí.

**Renata Dias Batista:** eu conversei com Renato, né? Então a gente repassou ali o backend e aí eu tô testando agora stage essa parte aí.

  
  

### **00:08:51**

  

**Natan Rodrigues De Oliveira:** Beleza.

**Renato Filippelli:** desse tema,

**Natan Rodrigues De Oliveira:** Sem blocos.

**Renato Filippelli:** pessoal. Eh, tem um uma necessidade ali que a gente tá trazendo do lado de orquestração, que é a edição de proposta e resumo de proposta. Então, a gente tem o papo três, mas para entender em que momento a gente encadeia essa essa entrega, pode ter alguma algum impacto na nossa migração aí do fluxo do orquestrador para para nova versão de contracts, tá? Qual que seria? talvez e a gente remover do widget o resumo de propostas ali de contracts, não ficaria mais a cargo de contracts e sim é uma jornada fora do componente de de BSP contract, entenderam? Não sei se eu me fiz

**Natan Rodrigues De Oliveira:** Não. Sim, sim. Mas o que eu tinha entendido é que eh cada BU poderia pular,

**Renato Filippelli:** entender.

**Natan Rodrigues De Oliveira:** porque, por exemplo, essa tela tá sendo usada pelo consignado agora, né? Eh, nessa entrega que a gente vai fazer aí, se a gente só remover eh o consignado poderia usar essa tela que cabe edição.

**Renato Filippelli:** Não,

**Natan Rodrigues De Oliveira:** Entendi. É.

  
  

### **00:09:56**

  

**Natan Rodrigues De Oliveira:** Beleza, a gente pode conversar nessa próxima reunião aí pra gente entender os

**Renato Filippelli:** é, é só se a gente bater o martelo, então não seria só remover.

**Natan Rodrigues De Oliveira:** pontos.

**Renato Filippelli:** Talvez ten uma inteligência por produto ainda, né? É que você tá dizendo.

**Natan Rodrigues De Oliveira:** Sim, isso,

**Renato Filippelli:** Tá

**Natan Rodrigues De Oliveira:** isso. Beleza.

**Renato Filippelli:** bom.

**Natan Rodrigues De Oliveira:** Eh, fechou. Indo aqui para inner source de consignado, eu tô fazendo uns últimos ajustes. Eh, todas a entrega foi feita, tá? Eu tô fazendo uns últimos ajustes que tá tão sendo representados por esse card aqui. Os a maioria dos ajustes eu mandei ali para vocês na tradtec, tá? Eh, Contracts. Eh, alguns ajustes eu já fiz, tô só testando por enquanto. E aí tem outros ali para bater com a Érica para ver tanto a questão da última tela que tá com com progress bar ali, sendo que na nas outras telas não aparece, pelo menos para experiência tão consignado, se vale a gente tirar. Na minha opinião, sim. E o texto também pra gente alinhar com consignado, para colocar um texto um pouco mais específico da BU, porque a gente a gente deu essa oportunidade para aquela última tela, né?

  
  

### **00:10:59**

  

**Natan Rodrigues De Oliveira:** Aí só falta bater essas duas coisas aí. Beleza? Eh, beleza. Isso é paraa entrega web, tá? Paraa entrega do mobile. Eu tô tendo um probleminha que eu tô vendo com Mateus Alcova para ele me ajudar, porque o script da ClickSign não tá sendo clicável. quando eu testo pelo mobile, pelo menos aqui fazendo a emulação que o inspector dá pra gente. Então, eu quero ver com ele se algum problema que pode estar acontecendo no script, na integração do widget com lead formícios e no limite eu posso tentar rodar pelo meu celular, né, fazendo a integração ali com USB e o Chrome. Beleza? Eh, mas ah, e falando de expectativa também, a primeira expectativa era pra semana passada, né? Mas eu falei que iria transbordar para essa semana. Eu acho que na quarta-feira ali a gente já consegue rodar os três principais cenários de consignado, tá? Para fazer entrega final. Beleza? Algum questionamento, algum algum ponto? Aki Sentar aqui.

  
  

### **00:12:03**

  

**Natan Rodrigues De Oliveira:** Indo pro próximo. Então, migrar. Isso aqui é spike, né, Maicon? Que você tá fazendo da SCD para

**Maicon Barbosa Fiuza:** Isso, isso.

**Natan Rodrigues De Oliveira:** Fintec.

**Maicon Barbosa Fiuza:** Esse daí o Rafael vai tá dando uma olhada ali pra gente sobre a questão do os IPs, né? Tem que liberar. Ah, e tirando isso, eu tinha atualizado também o spike com as últimas descobertas ali que a gente teve na última cal.

**Natan Rodrigues De Oliveira:** Boa. Fechou. E e esses IPs é é a questão do mongo,

**Maicon Barbosa Fiuza:** Isso,

**Natan Rodrigues De Oliveira:** né?

**Maicon Barbosa Fiuza:** exatamente.

**Natan Rodrigues De Oliveira:** Indo pro próximo, então. Eh, incluir endereços de asset residencial no fronte do BSP. Maon tá contigo.

**Maicon Barbosa Fiuza:** Bo, boa. Esse eu vou liberar já para review. Terminei de testar ele agora de manhã. Testei tanto o caso que tem endereço ali no asset, né, que não tem. Então o funcionamento continua normal aqui no nosso lado.

  
  

### **00:12:58**

  

**Maicon Barbosa Fiuza:** Fez o mapeamento. Aí eu vou liberar para review e eu tô fazendo do in do banquinho. Pode falar, Renato.

**Renato Filippelli:** A gente tem cenários de top que não vão ter endereço no assets. Isso é um problema.

**Maicon Barbosa Fiuza:** Acho que não, porque a ideia é manter o funcionamento atual ali, porque tem um fallback de quando não tiver da forma nova, né, que é que a buscar do asset, a gente buscar do jeito que a gente buscava antes.

**Renato Filippelli:** Tá. Não, beleza. Acho que tá

**Natan Rodrigues De Oliveira:** Bom,

**Renato Filippelli:** tranquilo.

**Natan Rodrigues De Oliveira:** fechou, gente. De bord. É isso. Algum comentário, algum coisa?

**Ronaldo Dias:** Galerinha, opa,

**Guilherme Malinski:** Opa,

**Natan Rodrigues De Oliveira:** M.

**Guilherme Malinski:** fala aí,

**Ronaldo Dias:** não sei se eu falei a fr do boa.

**Guilherme Malinski:** ô Ronaldo, pode falar aí.

**Ronaldo Dias:** Só para deixar no radar de vocês aqui, ver se faz sentido, talvez como ideia, ou se já existe algo equivalente, né? Na sexta-feira rolou uma treta ali com benefícios de que o pessoal identificou que eu os contratos estavam saindo sem algumas informações o contrato de eh consignado com garantia ali, né?

  
  

### **00:14:11**

  

**Ronaldo Dias:** Eh, a gente juntou um Warro ali na sexta à noite, conseguiu descobrir o problema. Era basicamente o pessoal não tinha tinha subido o HTML novo do contrato, mas não tinha colocado em produção as variáveis mapeadas, esses campos novos que eles adicionaram no template. Tipo, eles colocaram stage, testaram, na hora de rolar o time prod. Tipo, é um erro, putz, faz parte, acontece, todo mundo pode comer bola ali, esquecer, né? E aí fiquei pensando, M me provocou ali também, se não tinha alguma forma da gente alertar eles de que tava errado. E aí eu fiquei pensando, putz, será que a gente não teria um alerta de erro do tipo, eu tenho um campo mapeado no HTML,

**Henrique Luiz Sousa:** Ok.

**Ronaldo Dias:** no template e ele não tá especificado ali na lista de variáveis que a gente poderia No. talvez dá mais visibilidade para quem tá configurando, porque beleza, foi erro de quem implementou ali a configuração template na nossa plataforma, mas acho que a gente também podia talvez ter um guardio para ajudar a galera a fazer isso com mais segurança, né? Não sei o trampo que daria,

**Guilherme Malinski:** E fo e foi quantos mil contrato,

**Ronaldo Dias:** se é possível, mas só para deixar no radar,

**Guilherme Malinski:** Ronaldo? Foi 13.000?

  
  

### **00:15:17**

  

**Ronaldo Dias:** tá?

**Guilherme Malinski:** Foi alguma coisa assim? Quantos contratos que foi?

**Ronaldo Dias:** Putz, eles falaram, pera aí, eles falaram no BPM, foi, mas acho que é perto disso. Eh, foi bastante coisa, tá?

**Guilherme Malinski:** É,

**Ronaldo Dias:** E não sei se vai ter jeito de corrigir, tá?

**Guilherme Malinski:** tá aí, tipo, só para aumentar ali o contexto, era isso que eu comentado também, Ronaldo.

**Ronaldo Dias:** Ah,

**Guilherme Malinski:** Então, o pessoal subiu faz um tempinho já,

**Ronaldo Dias:** tá.

**Guilherme Malinski:** né? E aí depois que subiu em produção, a gente não chegou a fazer, a gente não, né, o pessoal que subiu lá não não chegou a fazer o acompanhamento em produção da entrega e aí acabou passando os contratos, né? E só depois que a gente foi acabar pegando ali o problema que tava dando. Aí o pessoal resolveu rapidamente ali, né? Mas por isso que passou esse volume alto ali de contratos,

**Ronaldo Dias:** Eh,

**Guilherme Malinski:** tá?

**Ronaldo Dias:** foram 13.000 contratos, R milhões deais originados.

**Guilherme Malinski:** e todo sem essa essa E aí qual que é o problema, né, disso ter acontecido hoje?

**Ronaldo Dias:** Então,

  
  

### **00:16:10**

  

**Guilherme Malinski:** Eh, e esse contrato aí que acabou passando sem essa variável é justamente a variável que faz a alienação daquele cliente que ele tem uma garantia para tá pedindo um crédito que é o FGTS dele ou débitos e multas, alguma coisa assim lá que ele, alguma outra variável lá que consignada agora pode utilizar. E isso permite que a gente libere um valor a mais pro cliente, porque a gente consegue confiar ali que a gente tem alguma coisa para pegar caso ele não pague a nosso o crédito que ele tá pedindo ali em conseguir nada, né? E só que isso não tá no contrato, né? Então o que que assegura que eu posso pedir tomar, né, o FGTS do cliente ele caso ele não pague esse contrato, se não tá no contrato, né, esse essa linha de de texto ali, né? Então, outra solução mais de negócio que a galera tá tentando fazer eh de alguma forma incluir, fazer uma inclusão aditivo textual ali no contrato, detalhando que esse cliente ele colocou sim que ele teria a garantia de FGTS ali naquele contrato, né, sem o cliente precisar assinar novamente, senão isso daí vai expor o problema que aconteceu e aí o cliente só pode falar: "Pô, não vou assinar não, aí não vou pagar e aí vocês não vão poder tomar o meu FGTS de mim, né?" Então tá essa discussão rolando também,

  
  

### **00:17:26**

  

**Guilherme Malinski:** tá só para dar o contexto de tudo ali que rolou,

**Renato Filippelli:** Eh Problema de processo ou problema técnico? Entendo que os dois tivemos aqui,

**Guilherme Malinski:** certo?

**Renato Filippelli:** certo?

**Guilherme Malinski:** O um que eu falei com a Gabi agora a pouco,

**Ronaldo Dias:** Sì.

**Guilherme Malinski:** eh, é a questão do inersce, né? Esse ner foi total feito pelo time de benefícios e teve uma um não é bem uma perda,

**Henrique Luiz Sousa:** de

**Guilherme Malinski:** mas a gente teve esse erro de processo mesmo ali, porque depois que a gente a gente, eu digo У. produto que tava desenvolvendo finalizou esse desenvolvimento. Não teve nenhum acompanhamento em produção, não teve aquela definição de quem seria o responsável por acompanhar aquela entrega em produção, né? E aí, pô, como que Contrax vai cuidar se algo que nem foi Contrax que desenvolveu? Como que Banking, que não tava sabendo de nada também assumiu o ajuste ali no na sexta e sábado, né? A Miriam que ficou sabendo ali, puxou o time para olhar, sendo que não foi a implementação do time de banking também. Então teve essa discussão hoje cedo, né? Então eu entendo também que o Inner Cerserce ele tem que ser ponta a ponta ali do time que tá desenvolvendo, sabe?

  
  

### **00:18:34**

  

**Guilherme Malinski:** Porque ele que tem o maior contexto da aplicação, obviamente com apoio ali do do time da plataforma, né? Mas foi isso que acabou escapando ali

**Ronaldo Dias:** Mas guia, nesse caso,

**Guilherme Malinski:** também.

**Ronaldo Dias:** acho que o problema em si foi num ponto que eu acho que nem teve nem foi nem pelo inersce em

**Renato Filippelli:** Yeah.

**Ronaldo Dias:** si. Eu acho que seria um ponto que seria mesmo responsabilidade de das BU, sabe? Não deveria ser a gente ficar adicionando template e variável ali de de contrato.

**Guilherme Malinski:** is

**Ronaldo Dias:** Acho que isso eles é algo que a plataforma oferece de forma aberta e que quem consome deveria fazer,

**Henrique Luiz Sousa:** Угу.

**Renato Filippelli:** É assim,

**Ronaldo Dias:** sabe?

**Renato Filippelli:** aí eu vou falar um pouco como cliente do outro lado de benefícios, tá? Eh, quando a gente começou a rodar tudo isso, não é claro paraas BUUS que elas precisam fazer isso. Isso é um ponto. Não é claro. É uma, talvez a gente precisa melhorar o nosso processo e entender como plataforma como expor os nossos serviços para que as BUUS utilizem.

**Ronaldo Dias:** Consigo

**Renato Filippelli:** Então, a gente tem que evoluir nesse ponto. Mas isso não é de hoje, tá gente?

  
  

### **00:19:28**

  

**Renato Filippelli:** É,

**Ronaldo Dias:** consumir.

**Renato Filippelli:** é mais eu há muito tempo que que a gente tem esse gap. Eu acho que o log é uma possibilidade, mas não ataca a causa raiz. Aldo, ele vai alertar, mas se o time não tá olhando log, vai passar

**Ronaldo Dias:** É ou alerta, né?

**Henrique Luiz Sousa:** Mas,

**Ronaldo Dias:** Não sei se pelo menos pra gente de que tem algo errado.

**Henrique Luiz Sousa:** a gente precisa ter uma validação, né?

**Renato Filippelli:** também.

**Henrique Luiz Sousa:** Né? A gente precisa ter uma validação a hora que tá cadastrando o template,

**Ronaldo Dias:** É.

**Henrique Luiz Sousa:** se todos os parâmetros que aquele template tem, se eles estão presentes ali, né? Se eles estão na configuração já.

**Renato Filippelli:** É, aí acho que é o mais, a gente tem alguns guardios,

**Henrique Luiz Sousa:** Угуm.

**Renato Filippelli:** talvez de travar isso, né? Então, é como o Henrique trouxe, eh, o cadastro ali ter que ter uma prévia que teve HTML antes e de fato a versão de um com outro tá batendo, tá fazendo sentido, né? Não ficou nenhum campo de fora. Mas assim, eh, eu acho que não vai ser tão fácil a gente resolver, mas vale a gente,

  
  

### **00:20:23**

  

**Ronaldo Dias:** ter no radar aqui, ver o que a gente discute por pensar prazo,

**Renato Filippelli:** é, acho que é mais produto e tecnologia,

**Ronaldo Dias:** tá? Mas acho que a tendência é que é a tendência é que fique mais frequente até porque,

**Renato Filippelli:** né? a gente pensar

**Ronaldo Dias:** pô, antes era só benefícios, agora a auto tá usando. Daqui a pouco a gente vai avançar para home.

**Renato Filippelli:** junto.

**Ronaldo Dias:** Tendência é que os produtos façam mais implementações ali por conta, né? Aí acho que a gente tem que tornar para para essa galera a nossa plataforma mais simples e segura, né? do ponto de vista de tô fazendo uma cagada possível. Mas o Natan tá com a mão dormente já.

**Renato Filippelli:** Eh,

**Ronaldo Dias:** Natan tá que nem aquele indiano que eu esqueci o nome que ficou 45 anos com

**Renato Filippelli:** Eu vou deixar ele mais um pouquinho. É, talvez Catelió,

**Ronaldo Dias:** Morgida.

**Renato Filippelli:** aí começa todas as nossas conversas, né, para o que que faz sentido ou não. Eh, cara, que cató nesse ponto não seria deles? Não sei. Tô chutando alto aqui, tá?

**Ronaldo Dias:** Então,

  
  

### **00:21:19**

  

**Renato Filippelli:** É um processo que já existe, já tá rodando, foi feito o a passagem do conhecimento ou não, mas enfim.

**Henrique Luiz Sousa:** Eh,

**Renato Filippelli:** ANERS, quem que é o Aner?

**Henrique Luiz Sousa:** É,

**Renato Filippelli:** ter que ter aer responsável porque senão se ficar dependente de vários a gente sabe que alguma coisa vai

**Henrique Luiz Sousa:** é,

**Renato Filippelli:** passar.

**Henrique Luiz Sousa:** o ponto é que Cató não tá com esse foco agora, tá? Não tem, não tem espaço para priorizar isso.

**Renato Filippelli:** Vai priorizar o

**Henrique Luiz Sousa:** Klo tá olhando pro, KTLO tá olhando pros atendimentos que chegam e pro self healing,

**Renato Filippelli:** quê?

**Henrique Luiz Sousa:** que é pra gente automatizar todo, todos os atendimentos ali, todo a parte de triagem e resolução. Cateló só vai conseguir olhar para isso depois que que conseguir dar vazão no volume de coisas que chega para eles.

**Ronaldo Dias:** E eu acho que aqui, minha opinião, tá? Acho que a gente talvez tá falando de algo, eu trouxe obviamente uma sugestão, uma validação pequena, mas até pela fala que vocês trouxeram ali, eu acho que a gente tá falando de algo mais estratégico de como a gente disponibiliza a plataforma. E aí eu acho que tem nesses scopos faz muito mais sentido com a gente aqui.

  
  

### **00:22:19**

  

**Ronaldo Dias:** Obviamente tem que entender momento ideal para fazer isso do que com atelió, talvez que vai tá tratando mais problema, causa raiz de alguma coisa mais pontual, sabe? E o Natan até desistiu, coitado. Fala aí, Natan,

**Natan Rodrigues De Oliveira:** Não, não, eh, eh, e não,

**Ronaldo Dias:** pelo amor de Deus.

**Natan Rodrigues De Oliveira:** de boa. É que eu já fui, eu já fui meio que contemplado, né? Eu ia comentar sobre a questão da documentação. Eh, eu fiz uma documentação justamente porque o pessoal de benefícios me perguntou há um tempo atrás sobre como eles poderiam

**Ronaldo Dias:** Ja.

**Natan Rodrigues De Oliveira:** atualizar o template, né? Eu ensinei eles ali e tal e aí eu gerei uma documentação para que outras pessoas pudessem consumir, mas aparentemente não foi efetiva do ponto de vista de deixar claro para todo mundo, né? Tá aí uma pergunta, onde que a gente poderia colocar essa documentação para realmente o os os clientes poderem eh poderem ir ir atrás. Aí um outro ponto que eu ia comentar é que vocês também já falaram sobre a questão do Cateló, que como é algo que a gente já fez repasse e tudo mais, se eles não poderiam pegar.

  
  

### **00:23:19**

  

**Natan Rodrigues De Oliveira:** Eu acho que vale sim a gente receber o arquivo, ver o que que tem, o que que a gente recebeu e simplesmente recusar essa esse pat, essa atualização do template, né?

**Ronaldo Dias:** Ó, mas só complementando aqui, cara, eu acho que a sua documentação foi efetiva, sim, tá? Porque eles fizeram tudo certo até stagem, eles esqueceram de levar a mudança para produção,

**Natan Rodrigues De Oliveira:** B

**Ronaldo Dias:** o que talvez tenha um caráter mais de cara correria para colocar no ar, eh, detalhes ali de implementação, não rolou um um checklist detalhado do que precisava ser feito na hora de ligar em produção e acabou passando batido, sabe? tem muito mais ar dis que faltou conhecimento necessariamente para de como fazer. Eu acho que a doc, aparentemente atendeu porque em stage tava certo. Foi até o que a gente usou de comparativo, né? Eh, a gente olhou como tava o get em staging e viu que em produção não tinha. Aí a gente copiou esse parte, fez um put. Eu não lembro qual que é o é um put, né? Um put que a gente fez em Prod. O Renato já esqueceu já sexta-feira à noite foi ele que fez no nesse nesse template, na configuração de ser template. Mas então assim, eles a galera seguiu o Doc, só esqueceu de publicar que pode ser com pode acontecer com eles, pode acontecer com a gente também se a gente fosse fazer, tipo, qualquer um poderia estar sujeito, né?

  
  

### **00:24:36**

  

**Henrique Luiz Sousa:** Mas aí o que não ficou claro para mim, eles publicaram na verdade o template, mas não colocaram a os parâmetros, a configuração,

**Ronaldo Dias:** É,

**Henrique Luiz Sousa:** né?

**Ronaldo Dias:** o HTML tava certo.

**Henrique Luiz Sousa:** Uhum.

**Ronaldo Dias:** Em staging o HTML e a configuração lá de variáveis estava certo.

**Henrique Luiz Sousa:** О.

**Ronaldo Dias:** Eles só esqueceram de adicionar, sei lá, eram três variáveis, se não me engano, em produção. Eles só esqueceram de fazer um put em produção com esses dados. Então acho que aqui dá pra gente pensar assim, acho que não precisa ser algo para tudo pra gente ver, mas vamos deixar no radar, tipo, a gente tá discutindo um pouco de evolução da plataforma, de migração de algumas coisas, se a gente não tem alguns guardreios que a gente poderia adicionar pensando tipo em em como o dev experience de quem quem vai usar a plataforma, eh, para facilitar vida, diminuir risco, eh, de quem vai consumir seja a gente poder encaixar algum tema do tipo aí.

**Henrique Luiz Sousa:** Угуm.

**Ronaldo Dias:** E aí acho que aqui vai um pouco brainstorm, tá? Não não tenho resposta da bala de prata para onde os onde as pessoas poderiam ter dificuldade, mas o que a gente puder cercar é sempre bom, tá? Esse foi um que a gente aprendeu agora, que seria legal.

  
  

### **00:25:44**

  

**Ronaldo Dias:** Acho que ter alguma coisa ali para avisar ou como avisar, eu não sei também, porque a galera não olhou o contrato em produção. Pode ser que se tivessem logo, eles também não ia ver, não iam ver. Mas talvez, sei lá, se tocasse o alerta pra gente, será que a gente não poderia acionar eles? Será que é bom a gente jogar essa responsa para cá? Aí eu não sei também. Acho que é pontos pra gente discutir com calma, tá?

**Henrique Luiz Sousa:** Boa. E acho que uma vez que a gente defina, a gente pode até depois conversar, né, se vai, se a gente faz aqui, se a gente manda lá pr catelor, realmente, eh, não tendo a urgência daquele negócio da gente ter que resolver semana que vem, a gente consegue pensar em encaixar lá no no roadmap, para que eles ataquem no momento que que for começar a focar em implementar melhorias na na plataforma, né?

**Ronaldo Dias:** Boa. E era isso, galera. Então, e aí, pô, gente, um pedido também, vou reforçar para todo mundo. Vocês não precisam estar disponíveis, tá? Mas vocês tiverem o telefonezinho lá no perfil do Slack, quem puder deixar, ou se vocês acharem que é ruim, a gente pode montar uma planilha ali.

  
  

### **00:26:56**

  

**Ronaldo Dias:** Pode ser que vocês já estejam, tá? Só para eu. numa emergência, é o meu telefone que toca, aí eu acabo vocês, tá? Eh, se eventualmente precisar, vocês não precisam estar disponíveis, tá? Tanto que já aconteceu a situação de eu não estar e faz parte, a gente não recebe sobre aviso. E se vocês esverem disponíveis e puderem ajudar numa emergência como a gente teve ali, é sempre uma ajuda bem-vinda, tá bom? Aí, putz, a gente sempre faz o esquema de quem trabalhou descansa num outro período, alguma coisa assim, tá? Então, Henrique e Renato aí me cobrem de uma folguinha de vocês em algum momento, tá?

**Henrique Luiz Sousa:** Boa.

**Ronaldo Dias:** Belê. E é isso, turma. E uns recadinhos eram esses.

**Guilherme Malinski:** aqui acabou também. Fechou.

**Henrique Luiz Sousa:** Boa.

**Guilherme Malinski:** Valeu,

**Henrique Luiz Sousa:** Fechamos então,

**Guilherme Malinski:** galera. Boa semana aí.

**Henrique Luiz Sousa:** galera.

**Renato Filippelli:** Ol.

**Ronaldo Dias:** Valeu, pessoal.

**Henrique Luiz Sousa:** Valeu.

**Natan Rodrigues De Oliveira:** Vamos.

**Ronaldo Dias:** Ciao.

**Henrique Luiz Sousa:** Boa semana.

**Ronaldo Dias:** Ciao.

**Erika Miwa Takahama:** Valeu, pessoal.

  
  

### **A transcrição foi encerrada após 00:27:54**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr