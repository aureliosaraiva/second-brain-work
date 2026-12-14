# ð Observações  

 6 de mar. de 2026

## GT Estratégico Novo AE

Convidados [Guilherme Dekker](mailto:guilherme.dekker@creditas.com.br) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Carolina Gancev](mailto:carolina.gancev@creditas.com) [Luccas Speranzini](mailto:luccas.speranzini@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Rafaela Grochewski](mailto:rafaela.grochewski@creditas.com) [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Karina Lima Guimarães Firmino](mailto:karina.firmino@creditas.com) [Marcela Haehling](mailto:marcela.haehling@creditas.com.br) [Andre Sanches Baliulevicius](mailto:andre.sanches@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Lucas Souza](mailto:lucas.souza2@creditas.com) [Vinicius Goromar](mailto:vinicius.goromar@creditas.com.br) [~~Igor Oliveira~~](mailto:igor.oliveira@creditas.com) [~~Fabio Zveibil~~](mailto:fabio.zveibil@creditas.com) [~~Tulio Coelho Lemos Freitas~~](mailto:tulio.freitas@creditas.com)

Anexos [GT Estratégico Novo AE](https://www.google.com/calendar/event?eid=Yms4MWs4ZG9sb3JldTlsN3EyanZ2bGUzNDdfMjAyNjAzMDZUMTMwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - GT Estratégico Novo AE](https://docs.google.com/document/d/1ieSmxd6hkSrBozvV4BOzRP_IwdoA9JU0Xrq7nxtwNl4/edit) 

Registros da reunião [Transcrição](?tab=t.mhep2m11tnhs) 

  

### Resumo

Renan Santos apresentou o roteiro da primeira entrega do sistema de autosserviço (Q1) em maio, focado em componentes modulares e uma nova arquitetura preparada para multicanalidade e IA, destacando a criação de um sistema paralelo chamado \`Loans\` e o componente \`Loan Application Offer\` para a tela de oferta e análise de crédito. Luccas Speranzini, Aurelio Saraiva e Marcos Masuchi discutiram a flexibilidade do \`Loan Application Offer\` para o futuro Top-Up e reestruturação, concordando em priorizar *first loan* na primeira entrega para evitar conflitos, enquanto Aurelio Saraiva sugeriu levar a discussão sobre a inversão de priorização entre Top-Up e renegociação para os times de reestruturação, Nalu e Gabi. Marcos Masuchi, Eduardo Maçan e Renan Santos concordaram com a necessidade de um fórum interligado para coordenar os roadmaps de Produto, Negócio e Engenharia, e Andre Sanches Baliulevicius e Ronaldo Dias confirmaram que o alinhamento com a equipe de Motores de Decisão (Price e Crédito) está em curso para evitar gargalos.

### Detalhes

  - **Visão Geral do Roteiro e da Primeira Entrega (Q1)**: Renan Santos revisou o roteiro, lembrando que a data de entrega da primeira versão é em maio e será focada em autosserviço. Essa primeira versão incluirá componentes modulares como tela de oferta, OTP, geometria, documentoscopia, dados adicionais, Pix e a etapa de contrato, com uma nova arquitetura preparada para multicanalidade e IA, embora a integração direta não seja possível nesta primeira entrega ([00:00:00](https://docs.google.com/document/d/1YGE_yjuibTiaLLgoeY_KD5i5QmsWYMo4uk3wF_DC7ws/edit?ouid=108913238464406425154#heading=h.3fcy8fya2j38)). A equipe está atualmente na fase de criação do orquestrador e integração com a ferramenta Temporal, com previsão de conclusão até meados do mês ([00:01:26](https://docs.google.com/document/d/1YGE_yjuibTiaLLgoeY_KD5i5QmsWYMo4uk3wF_DC7ws/edit?ouid=108913238464406425154#heading=h.babwy2slt6ou)).
  - **\*\*Criação de \`Loans\` e Componentes Existentes\*\***: Renan Santos informou que está em construção um sistema paralelo, chamado \`Loans\`, para integrar o orquestrador com as regras de negócio da BU ([00:01:26](https://docs.google.com/document/d/1YGE_yjuibTiaLLgoeY_KD5i5QmsWYMo4uk3wF_DC7ws/edit?ouid=108913238464406425154#heading=h.babwy2slt6ou)). Componentes como tela de oferta, OTP e geometria estão em andamento e usarão as mesmas interfaces de usuário já existentes no sistema atual de auto, mas com nova integração e componente à parte. Estes componentes estão sendo copiados de sistemas de benefícios e componentizados para uso em auto, sem afetar o funcionamento atual dos benefícios ou da esteira de alta ([00:02:35](https://docs.google.com/document/d/1YGE_yjuibTiaLLgoeY_KD5i5QmsWYMo4uk3wF_DC7ws/edit?ouid=108913238464406425154#heading=h.mdxtk0bogifs)).
  - **Componentes de Plataforma e Atuação das Equipes (Squads)**: Para permitir que a arquitetura seja plataformizada, a equipe está trabalhando na adequação de componentes de plataforma essenciais como \`Low application\` e \`Assets\`, para que todos os dados residam na plataforma. Diversas equipes estão atuando, incluindo o time de orquestrador, que está focado na orquestração e integração com o Temporal, enquanto o time de arquitetura está desenvolvendo o componente de oferta ([00:03:39](https://docs.google.com/document/d/1YGE_yjuibTiaLLgoeY_KD5i5QmsWYMo4uk3wF_DC7ws/edit?ouid=108913238464406425154#heading=h.hg3eanyea6yl)). Outros times como o de Lucas (User & Assets) estão com \`Assets\` e OTP, e o de \`Trust\` está com biometria; a equipe de contrato ainda não começou melhorias, pois está finalizando uma integração ([00:04:47](https://docs.google.com/document/d/1YGE_yjuibTiaLLgoeY_KD5i5QmsWYMo4uk3wF_DC7ws/edit?ouid=108913238464406425154#heading=h.hsev4d7f051v)).
  - **\*\*Discussão sobre o Componente de Oferta (\`Loan Application Offer\`)\*\***: Luccas Speranzini solicitou um detalhamento sobre o componente de oferta, que possui dependências com preços dinâmicos e o recálculo de parcelas no que chamaram de \`Loan Application Offer\` ([00:04:47](https://docs.google.com/document/d/1YGE_yjuibTiaLLgoeY_KD5i5QmsWYMo4uk3wF_DC7ws/edit?ouid=108913238464406425154#heading=h.hsev4d7f051v)). Marcos Masuchi confirmou a importância da conexão entre a modernização de auto/equity e a reestruturação/estruturação, destacando que o caso de uso de Top-Up é um pré-requisito inicial para a estruturação ([00:06:07](https://docs.google.com/document/d/1YGE_yjuibTiaLLgoeY_KD5i5QmsWYMo4uk3wF_DC7ws/edit?ouid=108913238464406425154#heading=h.8kuji06axgjt)). Renan Santos confirmou que o projeto \`Loan Application Offer\` foi criado e será o responsável pela tela de oferta e a etapa de análise de crédito ([00:08:04](https://docs.google.com/document/d/1YGE_yjuibTiaLLgoeY_KD5i5QmsWYMo4uk3wF_DC7ws/edit?ouid=108913238464406425154#heading=h.riw3u8umlh16)).
  - **\*\*Escopo e Flexibilidade do Componente \`Loan Application Offer\`\*\***: O componente \`Loan Application Offer\` será inicialmente focado na tela de oferta de Auto e em \*first loan\*, mas a meta é que o time de reestruturação o adapte posteriormente para incluir a etapa de Top-Up ([00:08:04](https://docs.google.com/document/d/1YGE_yjuibTiaLLgoeY_KD5i5QmsWYMo4uk3wF_DC7ws/edit?ouid=108913238464406425154#heading=h.riw3u8umlh16)). Luccas Speranzini buscou entender se a visão futura inclui um componente capaz de calcular/recalcular parcelas e aplicar regras de elegibilidade, funcionando de forma dinâmica ao longo da esteira de contratação, como, por exemplo, reagindo a alterações nos dados do cliente, um cenário hoje chamado de refluxo ([00:11:08](https://docs.google.com/document/d/1YGE_yjuibTiaLLgoeY_KD5i5QmsWYMo4uk3wF_DC7ws/edit?ouid=108913238464406425154#heading=h.mw08opb2di93)). Renan Santos concordou com a flexibilidade gradual, mas indicou que a automação de refazer o cálculo imediatamente após uma mudança de dado (o refluxo de \*pricing\*) não está prevista para esta primeira entrega ([00:14:46](https://docs.google.com/document/d/1YGE_yjuibTiaLLgoeY_KD5i5QmsWYMo4uk3wF_DC7ws/edit?ouid=108913238464406425154#heading=h.unsfsm4wpw05)).
  - **Centralização de Serviços e Priorização de Features**: Aurelio Saraiva afirmou que o objetivo é centralizar \*first loan\*, Top-Up, reestruturação e qualquer alteração de contrato em um único componente, de forma que melhorias impactem todos os produtos conectados ([00:16:41](https://docs.google.com/document/d/1YGE_yjuibTiaLLgoeY_KD5i5QmsWYMo4uk3wF_DC7ws/edit?ouid=108913238464406425154#heading=h.qd3vsdeqdovw)). Renan Santos confirmou que, embora o roadmap de auto se concentre na jornada (focada na tela de oferta), o componente subjacente abrange tanto \*first loan\* quanto reestruturação ([00:20:00](https://docs.google.com/document/d/1YGE_yjuibTiaLLgoeY_KD5i5QmsWYMo4uk3wF_DC7ws/edit?ouid=108913238464406425154#heading=h.jlb03ww4rp2p)). Aurelio Saraiva explicou que, para evitar atrasos, o time de auto iniciará o desenvolvimento do componente \`Loan Application Offers\` focado em \*first loan\*, e o time de reestruturação assumirá a parte de Top-Up em seguida, trabalhando em paralelo no mesmo componente ([00:20:53](https://docs.google.com/document/d/1YGE_yjuibTiaLLgoeY_KD5i5QmsWYMo4uk3wF_DC7ws/edit?ouid=108913238464406425154#heading=h.dhgq0smva7ba)).
  - **Priorização do Trabalho de Reestruturação vs. Top-Up**: Luccas Speranzini levantou a preocupação de que a dor de negócio mais urgente em Auto/Equity são os produtos de renegociação (\*reestruturação\*), e não o Top-Up ([00:25:39](https://docs.google.com/document/d/1YGE_yjuibTiaLLgoeY_KD5i5QmsWYMo4uk3wF_DC7ws/edit?ouid=108913238464406425154#heading=h.eg9gd0ld3ofd)). Aurelio Saraiva observou que não é viável que três frentes trabalhem simultaneamente, pois Top-Up e renegociação lidam com contratos existentes, o que poderia gerar conflitos no código, e por isso a divisão atual é entre \*first loan\* (Auto) e contratos existentes (Reestruturação) ([00:22:05](https://docs.google.com/document/d/1YGE_yjuibTiaLLgoeY_KD5i5QmsWYMo4uk3wF_DC7ws/edit?ouid=108913238464406425154#heading=h.k6kyzrpkv52f)). Aurelio Saraiva sugeriu levar a discussão sobre a inversão da priorização de Top-Up e produtos de renegociação para os times de reestruturação, Nalu e Gabi ([00:26:23](https://docs.google.com/document/d/1YGE_yjuibTiaLLgoeY_KD5i5QmsWYMo4uk3wF_DC7ws/edit?ouid=108913238464406425154#heading=h.n6zfuw4lulls)).
  - **Necessidade de um Fórum Interligado entre as Frentes**: Marcos Masuchi sugeriu a criação de um fórum organizado para que as frentes de Produto, Negócio e Engenharia (incluindo Estruturação e Reestruturação) possam se coordenar, já que os roadmaps estão interligados ([00:27:20](https://docs.google.com/document/d/1YGE_yjuibTiaLLgoeY_KD5i5QmsWYMo4uk3wF_DC7ws/edit?ouid=108913238464406425154#heading=h.yipkfz41khvn)). Renan Santos concordou que esta agenda de \*roadmap\* de auto poderia ser aproveitada para incluir o tema de Estruturação/Reestruturação, tornando-se um ponto de contato entre as duas frentes. Eduardo Maçan concordou com a necessidade de coordenação e que o momento atual é propício para esse alinhamento ([00:29:31](https://docs.google.com/document/d/1YGE_yjuibTiaLLgoeY_KD5i5QmsWYMo4uk3wF_DC7ws/edit?ouid=108913238464406425154#heading=h.dt4o7rsnhfz4)).
  - **Inclusão do Time de Motores de Decisão**: Andre Sanches Baliulevicius expressou a preocupação de que o Motor de Decisão (onde se encaixa o cálculo de ofertas/preços) não se torne um gargalo, pois os componentes de oferta têm forte ligação com ele ([00:33:44](https://docs.google.com/document/d/1YGE_yjuibTiaLLgoeY_KD5i5QmsWYMo4uk3wF_DC7ws/edit?ouid=108913238464406425154#heading=h.rn94gjthtnfd)). Renan Santos confirmou que existe um alinhamento semanal com a equipe de Motores (incluindo Price e Crédito), e eles já apresentaram um plano para a estrutura de políticas, mesmo que adaptado para a primeira entrega ([00:35:16](https://docs.google.com/document/d/1YGE_yjuibTiaLLgoeY_KD5i5QmsWYMo4uk3wF_DC7ws/edit?ouid=108913238464406425154#heading=h.wpslh7yjo46a)). Ronaldo Dias confirmou que a elegibilidade já está rodando no Crivo e que a intenção é levar mais funcionalidades, como isenção de renda ou vistoria (hoje realizadas por um "segmentador"), para o Crivo ([00:36:12](https://docs.google.com/document/d/1YGE_yjuibTiaLLgoeY_KD5i5QmsWYMo4uk3wF_DC7ws/edit?ouid=108913238464406425154#heading=h.1pqpzqkxb9dh)).

### Próximas etapas sugeridas

  - Marcos Masuchi pensará em como criar um fórum de negócios com a participação técnica para conectar as discussões entre as frentes de modernização e abrirá um thread para discutir a inclusão da frente de estruturação e reestruturação nesta reunião.
  - Marcos Masuchi chamará Cadu para a reunião antecipada sobre o Pemmol.
  - Eduardo Maçan linkará a planilha das dependências na documentação do Confluência.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=tMaRPEgd3O6_LDGT2y2QDxIPOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 6 de mar. de 2026

## GT Estratégico Novo AE - Transcrição

### 00:00:00

   
**Renan Santos:** Vou só relembrando aqui então o que que a gente tinha de world map, tá? Isso pro a gente  
**Eduardo Maçan:** M.  
**Renan Santos:** combinou no dia 6 de abril, né? nossa data de entrega da do primeiro ano maio, nunca a gente tava chamando, primeira versão. Aí eh nessa primeira versão a gente vai ter uma jornada focada em autoserviço. Componentes já vão ser modulares a vão ser alguns desses componentes,  
**Andre Sanches Baliulevicius:** M.  
**Renan Santos:** né, que a gente colocou ali. Tela de oferta, vai ter OTP, geometria, documentoscopia, a gente vai precisar de uma telinha de dados adicionais mesmo, Pix e a etapa de contrato. Então, jornada do usuário vai funcionar dessa forma, já com arquitetura eh nova, aqueles moldes que a gente trouxe lá, tá? de modularidade, plataformização, etc. Eh, é que inclusive é o que tá acertado aqui embaixo. Então, aí a gente até colocou aqui que foi é preparada para multicanalidade IA, né? Tipo, ainda não é possível plugar diretamente ali nessa primeira entrega por questões de integração, mas ela já tá preparada para ter isso funcional nas próximas entregas, tá? Eh, e aqui acho que eu vou focar só no Q1 por enquanto, depois a gente pode falar melhor do do do Q2, tá?  
   
 

### 00:01:26

   
**Renan Santos:** Mas no geral Q2 a gente vai começar a incluir novas features que vão possibilitar ter novos eh novos usuários, vamos dizer assim, né? Novos perfis de usuário para para dar sequência. O que a gente tem até agora de Q1, ro Q1, tá? Eh, é baseado naquilo ali que eu mostrei, tá? Naquele recorte daquela aqueles componentes que a gente vai ter. E aqui não tá, tem uma divisão aqui por squads, tá? Então aqui algumas das squads aqui do core components vão estar atuando. Aqui não tem essa visão das squads, mas é uma visão mais do que tá sendo feito agora. Então a gente tá fazendo a criação desse orquestrador, ainda tá em andamento, né? a nossa previsão aqui até o meio do mês, próxima semana aí a gente tem tenha isso concluído ou próximo ser concluído. E ao mesmo tempo a gente tá fazendo integração com a ferramenta temporal y que vai fazer parte aqui desse escopo de orquestração. Eh, esse criação de lowance para ir aqui, ele é o ele é o paralelo ao que a gente tem hoje de na BU ali, tá? não é o paralel par, mas é um outro sistema que a gente tem na BU, que é o sistema que vai conhecer eh regra de negócio da BU.  
   
 

### 00:02:35

   
**Renan Santos:** Então é um sistema que a gente vai precisar ali para fazer essa integração do orquestrador com a BU de aula. No futuro vai ser necessário também para home, pros outros, né, algo parecido. Então é algo que a gente tá construindo também. Ah, e daqui para baixo acho que a gente começa a falar um pouquinho dos componentes, tá? Que é componente de oferta. A tela de oferta que a gente tem hoje em alto vai ser a tela que a gente vai usar na primeira entrega da esteira. Então vai ser a mesma carinha ali, só que já com uma integração nova, componentizada, enfim, dentro de componente à parte. Eh, OTP é mesmo cenário, geometria, o mesmo cenário aqui, tá? E aqui a gente tá citando que tá em andamento, mas o os próximos componentes é a mesma pegada, tá? São componentes que já existem eh em algum sistema, alguns em eh do lado de de eh benefícios, alguns deles o benefício já usam. Então, a gente só tem que eh meio que copiar, né? A gente vai vai copiar o que benefício já tem, trazer para um modelo componentizado para poder usar em alto. Eh, até lembrando aqui, não, a gente não afeta benefícios com essa alteração.  
   
 

### 00:03:39

   
**Renan Santos:** Eh, benefícios continuam funcionando da mesma forma lá e e a esteira atual de alta também. A gente vai fazer uma cópia e no futuro poderia ser reintegrado, né? O benefício poderia ser reintegrado na esteira, mas não é o escopo, tá? E o um dos itens aqui é a questão de componente de plataforma, tá? adequar assets. A gente tem alguns componentes que é o componente de plataforma, low application, assets, persones são os principais aqui pra gente citar agora, tá? Então a gente tem eventualmente algumas alterações para fazer esses componentes de plataforma para permitir que a arquitetura seja plataformizada de fato, todos os dados fiquem na plataforma, tá? Então a gente tá nesse recorte aqui nesse momento, tá? Pode falar.  
**Eduardo Maçan:** A gente tá, isso tá eh, o próprio time tá atuando e fazendo e fazendo innercing com os demais ou a gente tá alinhando com os outros times da tribo? Eles estão atuando também.  
**Renan Santos:** Os outros times estão atuando também, tá? Então esse escopo aqui, orquestração, integração contemporal, é o time de orquest orquestrator lap, criação de loans e componente de oferta. Hoje o componente de oferta vai ficar com o time de offer no futuro, tá?  
   
 

### 00:04:47

   
**Renan Santos:** Que é o time de pricing atualmente lá, mas eles não estão atuando ainda. Então a gente aqui de do time de arquitetura tá fazendo essa parte aqui do componente de oferta, eh, que vai ser vai ser a parte de crédito oferta que no futuro vai entrar top aqui também, tá? vai ficar no mesmo no mesmo bolo aqui. Eh, o time de arquitetura implantação tá aqui. Assets e OTP tá com o time do Lucas ali, que é o user in assets, né? Eh, componente de bimetria tá com trust e não tá aqui, mas tem uma parte de contract também, tá? Que é o time de sped de cont que a gente tem, que eles ainda não começaram a fazer melhoria porque eles estão com uma finalizando uma atuação ali ainda eh da integração com SP lá. Acho que entraria na sequência aqui.  
**Luccas Speranzini:** Ô, ô, Renan, eu ia pedir para você talvez dar um double clique no componente de oferta, né? Você passou meio rápido ali, mas ali é onde a gente tem bastante eh dependência barra sobreposição de escopo, né? Porque aqui tem uma parte que é relacionada a pricing, pricing dinâmico. E aí eu queria entender um pouco como é que tá isso. E a outra parte é toda aquela nossa discussão de recálculo de parcela no que a gente chamou de Long Application Offer, que eu não sei se é a mesma coisa que vocês vão criar aqui, que tá lá no squad também lá da Amanda.  
   
 

### 00:06:07

   
**Luccas Speranzini:** Então eu queria meio que entender o que que é o escopo desse componente aqui que vocês vão  
**Renan Santos:** Ja.  
**Luccas Speranzini:** criar aqui dentro dessa squad e o como que isso tá relacionado com essas outras duas que eu comentei, né? pricing e reestruturação e estruturação.  
**Renan Santos:** Boa.  
**Marcos Masuchi:** Posso?  
**Renan Santos:** Esse  
**Marcos Masuchi:** Ô, desculpa, desculpa, cara.  
**Renan Santos:** desculpa.  
**Marcos Masuchi:** Deixa eu só interromper porque eu ia fazer uma um comentário bem parecido com esse que o que o Lucas falou e aí você já responde tudo de uma vez, tá? O, só para dar um contexto, eu não não quero não quero bagunçar a reunião aqui, mas antes dessa reunião eu conversei com o Isbo justamente sobre isso, sobre como como tá a conexão de estruturação e reestruturação com a com a modernização aqui de auto equit, né? E aí acho que a preocupação era como que o roadmap de lá conversa com o daqui, né? Então então existiu a discussão de p\*\*\*, estruturação, estruturação quer começar com top, mas será que deveria começar com top? E aí o o Sve tá aqui, ele tá aqui na na discussão ou não? Acho que não.  
**Luccas Speranzini:** Não, não,  
   
 

### 00:07:08

   
**Marcos Masuchi:** Eh,  
**Eduardo Maçan:** Não.  
**Luccas Speranzini:** não entrou.  
**Marcos Masuchi:** aí depois da conversa que eu tive com o SV, eu conversei com a Nalu e ela me explicou o o a estratégia e que e que sim, ambos os roadmaps e ambas as visões, eles estão super conectados e que o componente o componente não, o o caso de uso de top, ele precisa ser o primeiro paraa reestruturação e estruturação, inclusive como um pré-requisito para que o time aqui consiga fazer o top na sequência, tá? Então tem teve esse ponto que a gente conversou ali. Eh, então assim, na conversa com SB eu não tinha o contexto completo, na Lume passou o contexto, eu fiquei eu fiquei mais tranquilo ali depois que ela, que ela comentou isso comigo, tá, Lucas? Eu acho que é importante a gente passar pro Sveba depois. A, o outro ponto que eu que eu queria fazer a pergunta aqui, Renan, eh, vinculada a isso também, é, a Nalu comentou que tem um componente novo que acabou de ser definido, que a gente vai fazer, que chama Lowan Proposal, sei lá, eu esqueci o nome lá, é o outro lon offer, isso,  
**Renan Santos:** offers.  
**Marcos Masuchi:** ela loa comentou que ah,  
**Luccas Speranzini:** Isso.  
   
 

### 00:08:04

   
**Luccas Speranzini:** Application offer,  
**Marcos Masuchi:** l application offer, é isso?  
**Luccas Speranzini:** não é?  
**Marcos Masuchi:** Não sei,  
**Renan Santos:** É isso.  
**Marcos Masuchi:** tá? É um componente novo que acabou de ser definido.  
**Renan Santos:** Uhum.  
**Marcos Masuchi:** E aí minha dúvida é se e ela comentou que esse é um componente que vai ser construído inclusive pelo time daqui para outro outro tema que demonstra que  
**Luccas Speranzini:** Uhum.  
**Marcos Masuchi:** os que os dois roadmaps eles estão conectados. Mas enfim, eu só quis fazer esse esse adendo aqui porque tem conexão com essa pergunta aí que o Lucas fez, tá? Aí para você explicar o Aurélio também, enfim. M.  
**Renan Santos:** Boa.  
**Marcos Masuchi:** Mas ele tá nesse  
**Renan Santos:** Perfeito. É, mas é isso mesmo, tá? a gente conversou com eles lá, a gente já vai, a gente já criou, na verdade, esse o projeto, vamos dizer assim, né, do application offer. Eh, a tela de oferta e a etapa de análise de crédito vão ficar já a cargo desse componente.  
**Marcos Masuchi:** slide  
**Renan Santos:** Eh, no, a princípio, na primeira entrega, ele não vai ser necessariamente um componente ali que vai ter top e tudo integrado. A gente vai criar ele aqui focado na tela de oferta de AutoC, focado em em first law, mas já nesse sistema.  
   
 

### 00:08:56

   
**Renan Santos:** E aí na sequência o time lá de reestruturação entra e consegue adaptar. sendo um componente eh plataformizado aqui, eles conseguem adaptar com apoio nosso ali, né, para começar a integrar também a etapa de top.  
**Marcos Masuchi:** aqui,  
**Renan Santos:** Porque que ele é esse componente oferta aqui,  
**Marcos Masuchi:** esse de oferta. Tá bom.  
**Renan Santos:** tá?  
**Marcos Masuchi:** É confunde com offer,  
**Renan Santos:** Isso é que o aqui a gente tá é que aqui tá  
**Marcos Masuchi:** né?  
**Renan Santos:** mais eh focado no que o usuário vê, tá? Então, em teoria aqui, componente de oferta é o componente de tela de oferta que usuário vê, que vai ser um componente plataforma, eh, assim como os outros aqui, tá? Pix,  
**Marcos Masuchi:** Tá bom.  
**Renan Santos:** dados adicionais. Pix, por exemplo,  
**Marcos Masuchi:** Amin.  
**Renan Santos:** não é um componente de plataforma, é uma tela que o usuário vê, sabe? E tem alguma integração. É mais por isso, tá? Aqui a gente tá mais focado na esteira em si do do ponto de vista do usuário, mas dentro do componente de oferta, então a gente tem a análise de crédito e a a questão do cálculo de oferta ali. Por que que a gente agrupou também, né, que eram eram coisas diferentes.  
   
 

### 00:09:58

   
**Renan Santos:** Eh, ambos vão ser necessários por causa por de top. Quando a gente tiver top rodando também, a análise de crédito e top é diferente, não é a mesma análise de crédito que a gente faz para first low. Então isso já fica integrado quando eh o time de reestruturação lá trouxer a visão deles ali de top, eles já conseguem adaptar tanto a parte de análise de crédito para ser variável, né? Então se for first low vai ser uma, se for top é outra, quanto a exibição da oferta pro cliente, porque a top muda bastante pelo proposta que a gente tem lá de layout, né? Não é só uma oferta diferenciada, a pessoa tem uma várias opções de reestruturar o contrato, então é muda bastante. E não necessariamente a pessoa que vem como top vai ter uma tela de oferta naquele formato de escolher o valor que quer e ofertas de lá. Vai ser um pouquinho diferente, mas ficaria tudo nisso, tá? Tudo nesse mesmo componente. A gente vai fazer de forma integrada com eles, né?  
**Eduardo Maçan:** aqui só tipo eh um lembrete ali, uma coisa estava porque você mencionou, né? Não é uma é um componente, é uma tela, tal. É só a gente eh lembrar que, por exemplo, sei lá, o componente Pix, eu imagino que seja uma tela, imagino que esteja dentro do contexto de de persons, né?  
   
 

### 00:11:08

   
**Eduardo Maçan:** Eh, para solicitar essa informação extra, etc. Então, eh, só pra gente ter sempre em mente que isso é uma coisa que muito provavelmente vai ter uso em outras jornadas também, né? Então assim, pra gente ter certeza que eh pode ser uma uma tela dentro de um componente, mas que ela seja acessível individualmente. Tipo, se uma outra jornada precisa de solicitar dados de Pix, que a gente possa integrar em outras jornadas também, que não seja só um passo numa jornada fixa que atende, sei lá, esse. Então é mais um lembrete. Eu tenho certeza que vocês estão levando esse tipo de coisa em conta. M.  
**Luccas Speranzini:** Ô, Renan, para ver se eu entendi, então assim, o que que a gente quer fazer? Eh, voltando aqui pro ponto da da do componente de oferta, né? O que que a gente tem como objetivo? Talvez visão um futuro? Eh, a gente quer garantir que a gente tem um componente que seja capaz de fazer cálculo e recálculo de parcelas e também eh aplicar as regras de elegibilidade barra de políticas para poder gerar uma oferta para um cliente. Isso pode estar em diferentes use cases aqui. Pode ser no uso,  
   
 

### 00:12:15

   
**Renan Santos:** M.  
**Luccas Speranzini:** onde ele chega, ele coloca informações, eu rodo esse componente de oferta, vejo se a política tá adequada, vejo qual que é o preço dele e entrego uma oferta para ele. E aí no first low, o primeiro milestone aqui, que talvez seja um pouco diferente do que a gente tinha antes, é que a gente quer garantir que isso seja dinâmico. Isso provavelmente tem alguma relação forte com o primeiro componente ali de criação do orquestrador, que é aquilo que a gente comentava bastante de que ele vai eh ser capaz de eh se atualizar a depender do estado da proposta, né? Então, por exemplo, put, descobri que o que o usuário me deu uma informação a mais diferente ao longo da esteira, esse componente de da oferta pode ser aplicado e eu vou gerar uma nova oferta para aquele usuário. Então, tem um tem um mileston de flexibilidade aqui ao longo da da esteira que também combina com outro componente de pricing dinâmico que a gente tá discutindo. Isso é dentro do uso. Se eu tiver falando alguma coisa que não tá dentro das discussões de vocês, me avisa aqui, porque eu eu adeco minha expectativa aí. Além disso, tem também relacionado a isso, a esse componente de oferta, tem uma vontade de usar essa mesma lógica de cálculo e recálculo de condições e parcelas para popup, porque na prática você tá fazendo um novo crédito, um crédito eh adicional, então você precisa recalcular parcelas, você precisa fazer a mesma lógica de de first low, só que para um crédito adicional.  
   
 

### 00:13:38

   
**Luccas Speranzini:** Isso pode servir um aditivo, uma reestruturação, mas enfim, é um novo crédito que precisa ter um fluxo de pagamentos calculado e também poderia ser aplicado para qualquer renegociação de contrato, extensão de prazo, mudança de vencimento, mudança de carência. Mesma lógica, eu mudo uma variável dentro de um cálculo de parcela e eu vou aplicar isso num componente que consegue fazer isso. Essa flexibilidade eu entendo que a gente vai ganhando ao longo do tempo. A gente não vai nascer com toda a flexibilidade possível. Então, a gente tá escolhendo começar para first lon, eh, com essa flexibilidade inicial de ser dinâmico ao longo da esteira de contratação do crédito. E aí o segundo passo é fazer isso e acho que pelo menos ter ter a capacidade também de fazer isso para top para depois olhar para pra pras flexibilidades de renegociação. Eu entendi que é isso ao longo do tempo.  
**Marcos Masuchi:** M.  
**Luccas Speranzini:** e tem muita interferência, dependência barra e barra não dependência com esses dois squads que que eu comentei, squad de estruturação e renegociação e reestruturação e o squad de que que tá ali para para desenvolver o componente de pring dinâmico.  
   
 

### 00:14:46

   
**Luccas Speranzini:** Tá certo tudo isso que eu falei ou tem alguma coisa que que eu tô tô perdendo?  
**Renan Santos:** Так. Certo? Em relação à expectativa, como você comentou, né? A gente vai gradualmente incluindo algumas dessas coisas, eh, como primeira entrega, oferta, first lowan, eh, em paralelo, o time de reestruturação tá trabalhando lá com evolução da parte do top, enfim, de negociação de contrato e tudo mais. Eh, em algum momento a gente casa essas duas coisas aí sobre a só tô na dúvida sobre a questão de flexibilização, tipo, ah, mudou um dado, eu tenho que refazer o cálculo, tá? Eu não sei se a gente tá prevendo algo automático nesse sentido, mas eh e acho que isso seria bom para rediscutir depois, tá? Sobre preço a questão do preço dinâmico, você comentou ali de a sei lá, a pessoa alterou um dado e automaticamente eu falo: "Putz, ó, você tirou esse dado e a tua oferta mudou por conta disso." Isso não tá nas conversas atuais, pelo menos não aqui dessa entrega, tá? Pode ser que o time de reestruturação esteja falando algo desse tipo com pricing ali. E acho que é o escopo mesmo que ficaria no futuro, tá?  
   
 

### 00:15:44

   
**Renan Santos:** do time de ressuração com o time de de pricing.  
**Ronaldo Dias:** Ou talvez a gente tem que ver isso em refluxo, porque no fim é um refluxo, né? você receibir a oferta de novo pro cliente.  
**Luccas Speranzini:** Isso aí, isso aí. Esse e e acho que isso daqui é prioridade, só desculpa, pulei aqui, mas eu acho que isso é prioridade do que a gente conversava lá no início sobre eh modernização de arquitetura para first la isso era meio que um um dos critérios, né? Ele consegue reagir ao estado da proposta que pode mudar, que hoje a gente chama de refluxo, mas que pode mudar a qualquer momento na esteira. A gente precisa ter um componente que seja flexível.  
**Eduardo Maçan:** Sim, mas acho que ah aí o nosso componente vai ser mais reativo mesmo, né? Tipo, eh, a gente vai ter essas informações que vão precisar ser exibidas da nova oferta vindo de algum outro lugar. A gente só precisa ter certeza que a gente pode ser chamado, que a gente altera o fluxo para chamar de novo o nosso componente, passando os novos parâmetros para ele exibir a nova oferta. Não tem tanta inteligência dentro do componente para habilitar essa essa feature, né, Renan?  
   
 

### 00:16:41

   
**Eduardo Maçan:** pessoal.  
**Renan Santos:** Acho que é isso, tipo, a gente reage ali, o orquestrador ele vai ser vai trabalhar com regras ali, né? Então a gente tem alguma regra que identifica que, sei lá, alguma alteração de dado, alguma análise que eu faço ali, dependendo do retorno que eu tiver, eu preciso refazer alguma etapa, que é o é o que a gente chama de refluxo, né? Então eu posso ter um refluxo hoje de biometria, um refluxo de documento, coisa do tipo. E nesse sentido eu tô entendendo que a gente teria um refluxo de pricing, de preço mesmo. Tenho que alterar a oferta desse cliente porque ele alterou. Funcionaria dos mesmos moldes dos refluxos atuais, né? E o orquestrador só reage em relação a a trazer ali que existe um refluxo de price, né? Mas enfim, se quiser complementar  
**Aurelio Saraiva:** É, ô, você tentar fechar esse tema aqui, mas eh no final, tá? Eh, a gente tá falando que a gente vai centralizar first low, topup, reestruturação, alteração de vencimento, qualquer qualquer mudança em contrato de um cliente envolvido aí, né? Eh, vai ficar tudo num único componente, tá?  
   
 

### 00:17:44

   
**Renan Santos:** Ja.  
**Aurelio Saraiva:** Então assim, uma melhoria que a gente aplica ali deveria impactar basicamente todo mundo que tá conectando naquele componente, ou seja, qualquer nova feature de flexibilização, né, deveria impactar todos os eh todos os produtos automaticamente, tá claro? Baseado em regras de liberação, né? Eh, mas isso tá bem conectado aqui, tá? Essa parte de for long componente de oferta com componente lá de com a frente de reestruturação, tá? Eh, a gente vai começar esse componente lá de cá, tá? usando first la long, eh, sem prever todos os cenários, cenário primeiro inicial ali de, eh, fluxo do caminho feliz, né? Mas esse componente já está sendo analisado aí pelo time lá de reestruturação de offers, tá? Que é o antigo time de price, que eles vão ficar responsáveis por toda essa mecânica aí, tá? De recalcular, de analisar, apresentar propostas diferentes, né? Eh, então vai ter uma frente centralizada para isso, tá?  
**Marcos Masuchi:** Mas deixa, deixa eu tirar uma dúvida. O, voltando ao ponto que eu comentei de que o time squad de estruturação e reestruturação precisa trabalhar primeiro em top lá para poder  
   
 

### 00:18:43

   
**Aurelio Saraiva:** Угуm.  
**Marcos Masuchi:** liberar aqui. A primeira pergunta é em qual componente especificamente esse outro squad tá trabalhando e como que vin esses componentes que estão aqui na tela? E eu perdi a outra pergunta. Eh, e como que isso conecta nesse outro ponto que você falou que você tem um terceiro squad que trabalha que tá trabalhando num outro componente que é esse que você falou de  
**Aurelio Saraiva:** Isso.  
**Marcos Masuchi:** pricing,  
**Aurelio Saraiva:** Eh, Price foi renomeado para offers, né, para paraa parte de oferta.  
**Marcos Masuchi:** tá?  
**Aurelio Saraiva:** Aí a gente tem a frente de reestruturação, tá? Que tá trabalhando em toda a modernização lá de reestruturação e reestruturação, tá? Eh, e a gente tem a frente aqui de de Autoe, tá? Eh, o que que a gente vai usar em comum aqui, tá? Eh, um componente eh chamado Low Application Offers, tá?  
**Marcos Masuchi:** aí  
**Aurelio Saraiva:** Que ele vai que ele vai centralizar toda eh todo o cálculo de oferta de first lan, topup e reestruturação. Então, esse componente é que vai ofertar pro cliente todas as opções que ele tem disponível ali para fazer uma operação, tá?  
   
 

### 00:20:00

   
**Aurelio Saraiva:** Eh, e aí, como a gente é que assim aqui a gente tá centralizando no na visão do roadmap aí do do Renan, né? É mais uma visão de jornada, ou seja, eu tenho uma uma etapa chamada oferta, né? Talvez a gente possa até chamar essa essa etapa aí, talvez de etapa de oferta, né? Não deve de componente, né? Porque eh o componente de oferta acaba envolvendo tanto first low quanto reestruturação, né? Não sei se eu respondi o  
**Marcos Masuchi:** Cara, não, eu tô eu tô tô meio confuso ainda porque eu eu não entendi porque que é o time de estruturação,  
**Aurelio Saraiva:** moçes  
**Marcos Masuchi:** reestruturação. O o que que esse time vai trabalhar em top, você tá por dentro? Tipo, o que que eles vão fazer?  
**Aurelio Saraiva:** vão fazer toda,  
**Marcos Masuchi:** Dá uma explicada.  
**Aurelio Saraiva:** eles vão fazer toda a parte de reestruturação e estruturação. Top é um item dentro de  
**Marcos Masuchi:** Mas isso,  
**Aurelio Saraiva:** reestruturação dentro de um  
**Marcos Masuchi:** mas aí dentro de de que caixa que eles vão trabalhar que Ah,  
**Aurelio Saraiva:** componente chamado e longers.  
   
 

### 00:20:53

   
**Marcos Masuchi:** tá bom. Então, e é esse componente que é o novo que foi criado.  
**Aurelio Saraiva:** Isso aí.  
**Marcos Masuchi:** É isso. Ah, tá. Cara,  
**Aurelio Saraiva:** Sim,  
**Marcos Masuchi:** mas troca uma ideia com a Lu depois que ela comentou que vocês que iam trabalhar nesse componente primeiro.  
**Aurelio Saraiva:** isso não, a gente vai começar ele para para eles não atrasar,  
**Marcos Masuchi:** Ah, boa.  
**Aurelio Saraiva:** tá? A gente vai começar, tá?  
**Marcos Masuchi:** E então é isso.  
**Aurelio Saraiva:** Mas a gente já tá com conversando com eles ali que eles vão assumir em seguida.  
**Marcos Masuchi:** Isso.  
**Aurelio Saraiva:** Então assim,  
**Marcos Masuchi:** E e eles vão trabalhar em top.  
**Aurelio Saraiva:** a gente vai começar para não atrasar e eles vão e eles vão trabalhar top.  
**Marcos Masuchi:** E eles vão trabalhar nesse componente em top. Tá bom. Entendi agora.  
**Aurelio Saraiva:** Basicamente tem os dois times vão trabalhar nesse nessa nesse mesmo componente,  
**Marcos Masuchi:** Entendi,  
**Aurelio Saraiva:** tá?  
**Marcos Masuchi:** entendi,  
**Aurelio Saraiva:** Só que a gente vai acelerar a parte de first lomp ali,  
**Eduardo Maçan:** que é isso?  
**Aurelio Saraiva:** né?  
   
 

### 00:21:21

   
**Aurelio Saraiva:** porque eles ainda estão se reestruturando, né?  
**Marcos Masuchi:** entendi.  
**Aurelio Saraiva:** E eu eu não posso ficar dependendo do time para avançar, né? Eh, só que algum momento a gente vai transferir essa responsabilidade para eles.  
**Marcos Masuchi:** Mas aí uma, desculpa só um uma mas,  
**Aurelio Saraiva:** A gente vai fazer iners, basicamente,  
**Marcos Masuchi:** mas mas uma uma coisa que eu fiquei pensando aqui,  
**Aurelio Saraiva:** tá?  
**Marcos Masuchi:** a gente pode começar sobre isso depois, tá? Mas poderia ter um cenário aonde na verdade esse o time daqui de autoequits trabalha em first loan, aí o time daqui também trabalha em top e o e o de estruturação, estruturação, na verdade trabalha nos produtos de renegociação, como por exemplo pula parcela, alterar data de vencimento. Isso é um, seria um cenário possível. E podemos pensar nisso depois,  
**Eduardo Maçan:** Mas eu acho que isso tá acontecendo,  
**Marcos Masuchi:** tá?  
**Eduardo Maçan:** na verdade, não.  
**Aurelio Saraiva:** É,  
**Marcos Masuchi:** Não, não,  
**Aurelio Saraiva:** é o que tá,  
**Marcos Masuchi:** eles vão não,  
**Aurelio Saraiva:** é o que tá isso.  
**Marcos Masuchi:** mas é que eles vão trabalhar primeiro em top,  
   
 

### 00:22:05

   
**Eduardo Maçan:** Ja.  
**Marcos Masuchi:** né?  
**Aurelio Saraiva:** Não,  
**Ronaldo Dias:** para esta parte, para essa parte de oferta, eles estão com foco mais no do a jornada de estruturação, reestruturação, tá focado mais numa etapa inicial da jornada.  
**Marcos Masuchi:** Tá bom, entendi.  
**Aurelio Saraiva:** É,  
**Marcos Masuchi:** Tem um pedaço desse trabalho que tem que ser feito lá,  
**Aurelio Saraiva:** mas só só  
**Marcos Masuchi:** tá? Entendi.  
**Aurelio Saraiva:** Ja. É, mas mas ô, mas assim, respondendo o seu ponto ali sobre paralelização, tá? Ou seja, um time trabalhando em first low, outro time trabalhando em topup, outro time trabalhando em mudança de parcelas, né? Eh, esse cenário de três frentes de trabalho hoje ela não é viável, tá? Por quê? Porque top e mudança de parcela é o mesmo, é a mesma aplicação, é o mesmo conceito, tá? Hoje a gente consegue dividir porque first law é uma eh acaba tendo uma bifcação diferente, né? E reestruturação top, né? eh, acaba lidando com contrato já existente,  
**Marcos Masuchi:** Não,  
**Aurelio Saraiva:** tá?  
**Marcos Masuchi:** boa.  
   
 

### 00:23:45

   
**Aurelio Saraiva:** Então,  
**Marcos Masuchi:** Entendi.  
**Aurelio Saraiva:** se eu eu não posso ter duas frentes trabalhando em contratos existentes ali,  
**Marcos Masuchi:** Entendi.  
**Aurelio Saraiva:** porque eu teria um conflito de eh o mesmo code base a mesmo ponto eh e assim a gente  
**Marcos Masuchi:** Entendi.  
**Aurelio Saraiva:** poderia ter algumas complicações aí,  
**Marcos Masuchi:** Não entendi. Então,  
**Aurelio Saraiva:** tá?  
**Marcos Masuchi:** por isso que que todo o contexto de contrato existente é no no na outra squad de estruturação, reestruturação. E aí eles vão trabalhar primeiro com top e depois eles vão pegar produtos de renegociação,  
**Aurelio Saraiva:** Sim.  
**Marcos Masuchi:** enfim, eles vão paralisar do lado de lá.  
**Aurelio Saraiva:** Assim.  
**Marcos Masuchi:** E aí esse trabalho que vai ser feito no componente de lo application offer é um trabalho que vai ser é um sei lá um uma uma um desenvolvimento que vai ser utilizado aqui também para poder evoluir por aqui também a partir de top.  
**Aurelio Saraiva:** Isso,  
**Marcos Masuchi:** Entendi.  
**Aurelio Saraiva:** isso aí, entendeu? É, a gente acaba dividindo, ou seja, tem um contrato com acreditas, não tem contrato com acredita, tá? Tem contrato que acreditas, aí fica lá com restauração, first law fica aqui, tá?  
   
 

### 00:24:32

   
**Aurelio Saraiva:** é o que a gente consegue paralelizar nesse momento.  
**Luccas Speranzini:** É, mas mas assim, eh, a discussão que eu tava tendo com SVE o Mazuk, talvez seja isso que vocês tenham discutido, é, eh, dentro da do codebase de contratos existentes, eu eventualmente poderia priorizar produtos de renegociação ao invés de priorizar o  
**Marcos Masuchi:** Mas aí você atrapalha o topup aqui,  
**Luccas Speranzini:** top.  
**Marcos Masuchi:** pelo que eu entendi, você não vai conseguir depois evoluir no caso de uso de top aqui no novo  
**Luccas Speranzini:** Tudo bem, mas é um caso de uso que a gente não sabe se a gente quer priorizar aqui.  
**Aurelio Saraiva:** É, mas aí o ponto é que toda essa esse fluxo novo de reestruturação que tá sendo feito lá, ele tá sendo pensado paraa esteira nova de autoecit. Ele não tá sendo pensado paraa esteira antiga de de autoecit, né? Então,  
**Luccas Speranzini:** Tá.  
**Aurelio Saraiva:** eh, isso para para eu ter um outro case ali no no dentro do fluxo, a gente teria que ter uma volumetria na base, porque assim, eu não vou conseguir pegar a base a base de dados inteira e e aplicar aqui, né? Assim, talvez porque eu não tenha volumetria, ou talvez a esteira não esteja pronta, né?  
   
 

### 00:25:39

   
**Aurelio Saraiva:** Eu tenho que conversar, tá, Lucas?  
**Luccas Speranzini:** É,  
**Aurelio Saraiva:** Mas assim, eu tenho que entender melhor.  
**Luccas Speranzini:** mas eu acho que meu input aqui,  
**Aurelio Saraiva:** Eh,  
**Luccas Speranzini:** Aurélio, para vocês discutirem,  
**Aurelio Saraiva:** sim.  
**Luccas Speranzini:** é, a gente tem uma dor maior em produtos de renegociação do que em produtos de top.  
**Aurelio Saraiva:** Uhum.  
**Luccas Speranzini:** Esse é o input de negócio. E aí acho que vocês podem discutir se é possível, tá, do p\*\*\* domínios diferentes, escopos dos squads diferentes, se é possível a gente inverter a a priorização entre top e produtos de renegociação.  
**Aurelio Saraiva:** Uhum.  
**Luccas Speranzini:** A nossa maior dor em Autoecity hoje é não ter produtos de renegociação plataformizados. Essa é a maior dor. O topup a gente tem um monte de problema,  
**Aurelio Saraiva:** Tá bom.  
**Luccas Speranzini:** a experiência meio cagada, a gente sabe, mas funciona. Demora um, dois dias. a gente gostaria que demorasse horas, demora dois dias, mas funciona. Mas assim, se a gente tiver que a olhar pro negócio que tá pegando, é isso, tá?  
   
 

### 00:26:23

   
**Luccas Speranzini:** a gente tem problemas em em cobrança para para poder ter produtos de renegociação. Mas uma coisa que eu tinha pedido também era só um ponto e aí também vai bem bem no no contexto que a gente tá discutindo aqui. Eu tinha pedido para acho que foi para Amanda, mas para fazer um trabalho em conjunto da gente desenhar essa jornada alto nível aqui de arquitetura, eh, pelos componentes e pelos escupos de cada um, que acho que isso vai me ajudar. Talvez o Mazuk também. Acho que a gente tá com a mesma dificuldade de ver isso como um todo, né? E e alocar isso nos diferentes squats que estão bem trabal que estão trabalhando em escopos bem parecidos. Sim, eu sei, eu entendo que vocês estão se dividindo, mas pra gente seria seria bom olhar o mapa completo.  
**Aurelio Saraiva:** Tá? Eh, respondendo sobre a parte de mudança top ali, tá? Eh, o que eu sugiro, tá, Lucas, que a gente leve esse tema lá para conversar com a Naal e a e a Gabi, tá, que estão nessa frente ali, tá? Porque aqui a gente tá olhando para pra jornada, tá? Então, pra gente, a gente vai plugar um componente que eles criarem lá.  
   
 

### 00:27:20

   
**Aurelio Saraiva:** Se ele for tiver habilitado top, ele vai ser top pra gente aqui. Se tiver habilitado renegocia, eh, como é que você comentou? Renegociação, né?  
**Luccas Speranzini:** Isso reestruturação ou renegociação.  
**Marcos Masuchi:** Yeah.  
**Aurelio Saraiva:** Reestruturação, né? Eh, vai tá habilitado aqui também pra gente, tá? Então, eh, o que esse componente vai fazer, tá? De priorização, vai ser dependendo do do que tá priorizado lá, tá? Então, a minha sugestão é é conversar lá com a outra frente, tá? e verificar o como que priorizaria isso e se faz sentido uma uma mudança na na ordem de de prioridade,  
**Marcos Masuchi:** Aurélio, mas aí assim, uma pergunta para você, na verdade,  
**Aurelio Saraiva:** tá?  
**Marcos Masuchi:** uma reflexão aqui voz alta com com você, com a também, eh, tem algum fórum em conjunto? Porque essa essa discussão aqui tá sendo bem bem legal, assim, bem rica.  
**Eduardo Maçan:** Não.  
**Marcos Masuchi:** Acho que é isso mesmo que a gente a que essa esse essa tríade aí, produto, negócio e e engenharia funcionem.  
   
 

### 00:28:10

   
**Marcos Masuchi:** É o que a gente tá fazendo agora. Eu acho que deveria ter uma uma reunião, um fórum, alguma coisa em conjunto pra gente conseguir colocar isso na mesa. Ja.  
**Aurelio Saraiva:** Isso aí eu acho que entra aquele ponto que a gente comentou ontem, ô Massuk, o da do programa de modernização, que eu acho que a gente tem vários pontos que a gente precisa amarrar, né?  
**Marcos Masuchi:** Mas aquele é o pmol,  
**Aurelio Saraiva:** Talvez a  
**Marcos Masuchi:** né, cara? Mas mas aquele é um pemô com as áreas parceiras,  
**Aurelio Saraiva:** gente  
**Marcos Masuchi:** né? Eu acho que é mais aqui uma uma porque assim, estruturação reestruturação é um subprograma de modernização no geral. Então a gente tá falando do mesmo tema. Minha dúvida,  
**Aurelio Saraiva:** Uhum.  
**Marcos Masuchi:** tem hoje algum forma que você já você analua ou maçã vocês já conversem para sobre isso e de maneira  
**Eduardo Maçan:** Não.  
**Marcos Masuchi:** organizada ou não?  
**Aurelio Saraiva:** Eh, não,  
**Marcos Masuchi:** Vamos, vamos,  
**Aurelio Saraiva:** assim não,  
**Marcos Masuchi:** vamos abrir  
**Aurelio Saraiva:** não tem. Eu tô assim, eu tô em vários, em vários fórum, tá?  
   
 

### 00:28:47

   
**Marcos Masuchi:** um  
**Aurelio Saraiva:** Ô, Massuk, tô em todos os fórum aí, tá? Mas assim, o ponto aqui, tá? É, é que não é, é que não é técnico, tá? Para mim eu acho que é um fora de negócio,  
**Marcos Masuchi:** Sim.  
**Aurelio Saraiva:** mas beleza, com jeito técnica, tá? Então, e esse for a gente não tem,  
**Marcos Masuchi:** Isso.  
**Aurelio Saraiva:** tá?  
**Marcos Masuchi:** Vamos, cara,  
**Aurelio Saraiva:** Esse for a gente não tem.  
**Marcos Masuchi:** eu vou pensar aqui no Eu concordo.  
**Aurelio Saraiva:** Eu acho que a gente precisa ter esse foro para conectar eh algumas coisas,  
**Marcos Masuchi:** Eu concordo. Acho que tem que ser uma tríade aqui,  
**Aurelio Saraiva:** tá?  
**Marcos Masuchi:** produto, negócio, engenharia, a gente discutir, pra gente poder ter essa conversa que a gente tá tendo agora, que devem ter outras pra gente ter também ao longo do tempo.  
**Aurelio Saraiva:** Sim, sim,  
**Marcos Masuchi:** Mas boa,  
**Aurelio Saraiva:** sim.  
**Marcos Masuchi:** vou dar uma pensada aqui como a gente faz. M.  
**Renan Santos:** Boa. Eh, eu alterei aqui, ia até comentar, tá?  
   
 

### 00:29:31

   
**Renan Santos:** Esse fórum poderia ser essa agenda mesmo, porque aqui é uma agenda mais voltada para negócio.  
**Marcos Masuchi:** Concordo. Acho uma boa,  
**Renan Santos:** Poderia incluir essa para cá,  
**Marcos Masuchi:** Renan. Tá inclui estruturação, reestruturação,  
**Renan Santos:** tá?  
**Marcos Masuchi:** como Mas aí conversa com a com a Nalu aí, não sei. Maçã, você quer bater um papo com ela para ver como que como que se insere o tema aqui sem bagunçar o andamento aqui, nem bagunçar o andamento lá. Mas é ter um ponto de contato entre os dois. Eu acho que boa ideia, cara. poderia aproveitar isso  
**Eduardo Maçan:** a gente acho que eh a gente pode aproveitar o imperson e Aurélio,  
**Marcos Masuchi:** aqui.  
**Eduardo Maçan:** a gente faz a gente puxa uma conversa ali, eh, em pessoa e a gente vai alinhando, porque eu acho que assim, primeiro cada frente precisa começar a andar, né? E a gente tá agora começando a ganhar tração, ganhar velocidade.  
**Marcos Masuchi:** Mas é que a gente Mas é que, cara,  
**Eduardo Maçan:** Aí agora passo não,  
**Marcos Masuchi:** se a gente andar pro lado errado, aí a gente tá perdendo tempo, entendeu?  
**Eduardo Maçan:** mas assim e eh uma vez que os times estão andando, agora o momento é a gente se coordenar melhor ali em cima.  
   
 

### 00:30:26

   
**Eduardo Maçan:** a gente, eu concordo, a gente não pode sair andando cada um por uma direção, mas eh se a gente eh não tivesse começado, acho que assim, fazer essas discussões antes dos times começarem a rodar, é impedir que eles comecem ou impedir não,  
**Marcos Masuchi:** Não é, não, mas não tô falando sobre isso. É, é, é a discussão não é essa,  
**Eduardo Maçan:** mas  
**Marcos Masuchi:** né? Na discussão é, a gente precisa ter um ponto de contato entre essas frentes que a gente tá vendo que são muito interligadas, principalmente para poder discutir também tecnologia,  
**Eduardo Maçan:** perfeito.  
**Marcos Masuchi:** engenharia, negócio e produto, os três.  
**Eduardo Maçan:** Sim, sim.  
**Marcos Masuchi:** Aí a proposta é colocar a frente de estruturação e reestruturação nesta reunião aqui também. Eh, eu vou abrir uma tradua ali, vou colocar você também, Aurélio, tá? para e o Renan também.  
**Eduardo Maçan:** Não, perfeito. Acho, o meu ponto era só que acho que agora o momento tá melhor do que tá estaria duas semanas atrás, por exemplo, para falar essa discussão.  
**Renan Santos:** Boa. Eh, mais alguma dúvida aqui, tá, relação ao Road Map? Eh, como a Rafa falou no começo, não tenho outro item de pauta que específico.  
   
 

### 00:31:30

   
**Renan Santos:** Acho que a gente pode rediscutir com a inclusão do do desses do time ali de reestruturação, eh, talvez montar algo parecido com o que o Lucas comentou, né? Não não só a visão road map, mas uma como que se integram esses times, talvez para uma próxima, tá? E aí tem a questão lá de que a Rafa trouxe ali, né? Acho a um ponto de dados também que a gente acabou não conseguindo trazer, tá, de levantamento de métricas, mas acho que agora também não é tão tão necessário aqui, tá, para essa primeira entrega, mas eh também era um item que ficou pendente aí pra gente trazer para esse para esse fórum aqui, tá? Para as próximas agendas, aí se não tiverem mais dúvidas, acho que a gente encerra aqui agora.  
**Marcos Masuchi:** Ô,  
**Renan Santos:** Ah,  
**Marcos Masuchi:** mas não vai ter mais nenhuma pauta,  
**Renan Santos:** é,  
**Marcos Masuchi:** nada.  
**Renan Santos:** eu até tem aqui um um ponto de próximos passos, tá?  
**Marcos Masuchi:** Eu queria, ô, ô, Renan, eu queria sugerir,  
**Renan Santos:** Da.  
**Marcos Masuchi:** cara, se você, se for terminar mais cedo mesmo, e aí não precisa terminar mais cedo, pelo que eu vou falar, a gente já poderia antecipar a reunião que a gente ia ter à tarde, Aurélio, para falar do do Pemmol, a gente já faz agora aqui em 15 minutinhos no final.  
   
 

### 00:32:45

   
**Marcos Masuchi:** Aproveita esse momento, mas aí não fica todo mundo aqui, fica só menos pessoas. Eu chamo o Cadu para cá.  
**Aurelio Saraiva:** É por  
**Marcos Masuchi:** Se der tempo, tá?  
**Aurelio Saraiva:** mim.  
**Renan Santos:** Não, mas não tinha mesmo, tá, cara? A gente só ia citar aqui próximos passos, porque a gente começa esse mês já a olhar para Q2 também. Então, a gente tá estruturando, inclusive tem relação um pouco, tá, com com o assunto ali, né? Mas a gente tá trazendo eh essa visão de Q2, o que que a gente já tem aqui previsto, tá? uma coisa que a gente tinha combinado, que é essa questão do fluxo de fall de um lead que eh não consegue seguir na nova esteira, a gente eh voltar ele para esteira anterior. Então isso a gente já tá prevendo para uma próxima entrega depois da primeira a questão de régua de comunicação, que daí é o que a Rafa falou que a gente tem que alinhar ainda para poder trazer aqui no assunto e a parte melhoria de experiência, tá? Analisar questão de refluxo aí, enfim, eh coisas que a gente vai tratar nas próximas aí. Mas é, não, não, não, não era não faz parte da pauta mesmo, tá?  
   
 

### 00:33:44

   
**Renan Santos:** É mais um citar aqui coisas que a gente tá olhando já pro futuro que ainda não estão tão bem estruturados, tá?  
**Andre Sanches Baliulevicius:** Alguém? Não vou vou pedir fazer um comentário aqui, pedir ajuda de vocês. Entendi. Foi a primeira eh reunião desse escopo que eu que eu tô participando. Mas eu entendo que vários desses componentes eles têm ligação muito forte com o motor de decisão. Então, principalmente quando a gente fala ali de offer, vai sempre chamar o motor para recalcular alguma oferta, um preço, alguma condições de oferta. para ser recalculado, né? E aí, eh, em algum momento eu acho bom colocar time de motores também pra gente encaixar no roadmap, né, as alterações. Isso não necessariamente já está, a gente sabe que tem essa integração, mas tem um roadmap gigante de motores lá e e esses componentes não necessariamente tão super definidos pros próximos quarters. Preciso um pouco mais de organizar um pouco melhor o time de motores para conseguir atender e não deixar garalo aqui.  
**Eduardo Maçan:** Esse ponto que o Mazuk trouxe pra gente continuar aqui já falando é justamente engloba isso também, viu, André?  
   
 

### 00:35:16

   
**Eduardo Maçan:** Eh, a gente montar, a gente tá montando uma, uma governança do programa pra gente antecipar essa, essas discussões e, e assim, eh, motores já tá mapeado aqui, que é um uma interdependência muito forte e já tá indo nessa direção.  
**Andre Sanches Baliulevicius:** É, e eu não quero que eu não quero que vire gargalo,  
**Eduardo Maçan:** Ah.  
**Andre Sanches Baliulevicius:** né?  
**Renan Santos:** É, eu queria cumprimentar. A gente tem um alinhamento, tá, com motores.  
**Andre Sanches Baliulevicius:** Com G, né? Tem tem um papo,  
**Renan Santos:** Isso  
**Andre Sanches Baliulevicius:** algum papo já com GS, né? Mas é que aí tem outros fóruns de definição de roadmap,  
**Renan Santos:** é  
**Andre Sanches Baliulevicius:** de prioridades que a gente vai ter que ver rever.  
**Renan Santos:** boa. É, a o foco das conversas que a gente tem feito ali com motores, eh, incluindo Price e algumas pessoas de crédito ali também, eh, focando nessa primeira entrega. Então, o G já até mostrou para nós um desenho de como seria essa estrutura de políticas.  
**Andre Sanches Baliulevicius:** Ah,  
**Renan Santos:** já pensando no futuro e e uma versão adaptada dessa dessa visão pra primeira entrega, que é um pouquinho mais limitada do que a visão completa que eles têm.  
   
 

### 00:36:12

   
**Renan Santos:** Então eles já tem um plano desse, a gente tá tratando agora sim, mas é uma outra agenda fora essa que é recorrente também. Então a gente tá tratando semanalmente e mas a gente tá muito próximo,  
**Andre Sanches Baliulevicius:** Tá bem.  
**Renan Santos:** tá? E a gente é dependente mesmo, então a gente depende de uma estruturação mínima ali de políticas paraa primeira entrega já. Então, a gente tá bem próximo deles, então.  
**Ronaldo Dias:** A eligibilidade toda já roda no crivo. Toda essa estrutura já tá em motor já.  
**Andre Sanches Baliulevicius:** Não, tá ótimo.  
**Ronaldo Dias:** Tá  
**Andre Sanches Baliulevicius:** Eu vou, a minha maior preocupação é que não virar gargalo,  
**Aurelio Saraiva:** Ab.  
**Andre Sanches Baliulevicius:** né?  
**Ronaldo Dias:** boa.  
**Andre Sanches Baliulevicius:** Tam.  
**Ronaldo Dias:** Importante, mas estamos com cinco semanal com eles,  
**Luccas Speranzini:** Ô Ronaldo,  
**Ronaldo Dias:** tá?  
**Luccas Speranzini:** só para eh reconfirmar aqui coisa que a gente discutiu no passado, mas tem coisa que tá fora do motor que eu entendo que na nova arquitetura vai entrar,  
**Ronaldo Dias:** Aham.  
**Luccas Speranzini:** né? Então, por exemplo, tem eh tem tem o componente de segmentador hoje, né, que é um negócio que fica fora e que faz um papel de motor hoje, né?  
   
 

### 00:37:07

   
**Luccas Speranzini:** Ele faz política de isenção de vistoria, ele faz coisas do tipo. Isso isso tá contemplado ou não tá contemplado?  
**Ronaldo Dias:** O termo segmentador é novo para mim, mas a gente tá focando nesse ponto agora. A ideia é tentar levar mais coisas pro crio,  
**Andre Sanches Baliulevicius:** Ah,  
**Ronaldo Dias:** tá? Então,  
**Andre Sanches Baliulevicius:** tem cálculo de CRT,  
**Ronaldo Dias:** por exemplo, a parte  
**Andre Sanches Baliulevicius:** CRO, segmentador.  
**Ronaldo Dias:** de  
**Andre Sanches Baliulevicius:** É  
**Ronaldo Dias:** o coisas como,  
**Luccas Speranzini:** Isso.  
**Ronaldo Dias:** sei lá, isenção de renda, isenção de vistoria, esse tipo de coisa,  
**Andre Sanches Baliulevicius:** isso.  
**Ronaldo Dias:** a ideia é levar pro crivolo, tá?  
**Luccas Speranzini:** Tá. Então, ponto do André é importante. Bom, vocês vão discutir aí como fazer, mas eh não dá para fazer sem o time de motores,  
**Andre Sanches Baliulevicius:** É,  
**Luccas Speranzini:** né?  
**Ronaldo Dias:** Exato, exato.  
**Andre Sanches Baliulevicius:** é perfeito.  
**Luccas Speranzini:** Tem que  
**Ronaldo Dias:** Estamos diretamente ligado com eles, por isso que a gente tá conversando semanalmente, tá?  
**Luccas Speranzini:** Beleza.  
   
 

### 00:37:50

   
**Luccas Speranzini:** Então, vamos deixá-los aí discutirem isso. Valeu, pessoal. Tem mais algum ponto?  
**Ronaldo Dias:** Valeu,  
**Renan Santos:** Não, acho que sim. Fechamos aqui, tá?  
**Eduardo Maçan:** Eu só vou aproveitar esses 30 segundos para pegar uma garrafa de água e já  
**Renan Santos:** Beleza. Acho que é só esperar o azul voltar.  
**Ronaldo Dias:** Beleza.  
**Renan Santos:** Você quer,  
**Marcos Masuchi:** Vamos lá.  
**Renan Santos:** eu ia perguntar se quer pular pra próxima agenda ou se como nessa aqui mesmo.  
**Marcos Masuchi:** Vamos ficar nesse. Vamos ficar. Ah, mas é que vai bagunçar o transcript, né? Vamos, vamos,  
**Renan Santos:** Talvez.  
**Marcos Masuchi:** vamos entrar no link da reunião que tava tarde. Então, a gente já entra no link lá,  
**Renan Santos:** Tá, deixa eu mandar aqui para todo mundo.  
**Marcos Masuchi:** pode ser? E aí, eh, Rafa, você não precisa participar dessa, tá? A gente tá antecipando uma reunião que a gente ia fazer à tarde, mas se você quiser também entrar, fica à vontade aí. Beleza? Valeu, pessoal.  
**Eduardo Maçan:** Ué, ficamos só nós. Ah, tá. A gente vai para outra, então. Beleza. E mas eu acho que tem tem a ver no sentido de que com isso daqui o PI Planning vai ficar bem mais tranquilo. Sim, sim, sim, sim. Não é, mas o que eu tô dizendo é, se a gente não fizer isso, o PR plan vai ficar pior, porque a gente vai chegar lá tendo que resolver coisas que aqui a gente vai ter resolvido antes. É só isso. Isso, isso, isso. Ah. Так. Ah. Não. Não. Ne. Ja. E aí, meu querido, se a gente for usar uma planilha, eh, vamos linkar o a planilha no em algum lugar, naquela documentação do confluência que a gente tá mantendo para ter um índice de tudo isso, porque senão é muito fácil se perder nesse. O projeto é muito grande, tem muito detalhe. Beleza, maravilha, maravilha. Beleza. E aí, rola fazer esse primeiro sid ali das dependências. Então, tô sim.  
   
 

### A transcrição foi encerrada após 00:52:31

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr