# **ð Observações**  

 jul. 22, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Mateus Alcova](mailto:mateus.alcova@creditas.com.br) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA3MjJUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/192APfjC3v5uFnL3oobDmOeuNaPOboAV9l2NHiTOV_-Q/edit?usp=drive_web&tab=t.nu9w1t8igfof) 

  
  

### **Resumo**

Reunião abordou melhorias de integração, estabilidade sistêmica, estratégias de migração de banco e atualizações em fluxos operacionais.  
  
**Integração e estabilidade técnica**  
Discutiu-se a automatização de status no Slack e a resolução de gargalos de memória em contêineres.  
  
**Migração e conformidade operacional**  
Decidiu-se adotar migração gradual do banco de dados para evitar riscos operacionais e garantir conformidade em auditorias.  
  
**Backoffice e documentação**  
Alinhou-se o progresso da renda mínima no Backoffice e a integração de um novo provedor de documentoscopia.

  
  

### **Próximas etapas**

  - \[Luiz Morais\] Finalizar PRs: Revisar e reagir aos comentários nos PRs da implementação de renda mínima para finalizar a entrega.
  - \[Luiz Morais\] Apoiar Thiago: Apoiar Thiago nas atividades de confirmação de renda caso Luiz finalize suas próprias tarefas primeiro.
  - \[Gustavo Akira Uekita\] Discutir Política: Discutir com Fernando a diferenciação de tipos de documentos na política de documentoscopia para evitar erros de análise.
  - \[Gustavo Akira Uekita\] Fornecer Exemplos: Fornecer exemplos de casos aprovados e reprovados para que o time de fraude verifique os resultados do novo fornecedor.
  - \[Time de fraude\] Testar Driver: Testar o novo driver de comprovante de renda e residência durante a noite.
  - \[Gustavo Akira Uekita\] Monitorar Atualização: Criar uma atividade de acompanhamento para a atualização da política de documentoscopia necessária para o segundo provedor.

  
  

### **Detalhes**

  - **Integração do Slack com o Calendário**: Luiz Morais e Gustavo Akira Uekita discutiram a possibilidade de conectar o calendário ao Slack para que o status do usuário seja atualizado automaticamente, evitando a necessidade de alterações manuais sempre que houver uma reunião ([00:03:25](https://docs.google.com/document/d/192APfjC3v5uFnL3oobDmOeuNaPOboAV9l2NHiTOV_-Q/edit?ouid=108913238464406425154#heading=h.ao4gqkyxkjyj)).
  - **Estabilidade Operacional e Problemas de Sistema**: Ronaldo Dias relatou instabilidades técnicas recentes que afetaram as áreas de aquisição de clientes e de qualidade de produto (PQ). Foi identificado que problemas de gerenciamento de memória em contêineres "zumbi" (pods) causaram gargalos de consumo, mas o reinício desses componentes resolveu a situação ([00:04:45](https://docs.google.com/document/d/192APfjC3v5uFnL3oobDmOeuNaPOboAV9l2NHiTOV_-Q/edit?ouid=108913238464406425154#heading=h.ucgkdlnmujo9)).
  - **Riscos no Reprocessamento de Dados**: Ronaldo Dias destacou os riscos de reprocessar grandes volumes de dados em sistemas como o de crédito imobiliário (Home), enfatizando a importância de respeitar os limites operacionais para evitar falhas sistêmicas. Houve uma reflexão sobre incidentes passados com o Relational Database Service (RDS), reforçando a necessidade de realizar operações de manutenção fora do horário comercial para proteger outras áreas, como a de Collections ([00:07:01](https://docs.google.com/document/d/192APfjC3v5uFnL3oobDmOeuNaPOboAV9l2NHiTOV_-Q/edit?ouid=108913238464406425154#heading=h.kplzr6bq44ia)).
  - **Migração do MongoDB para PostgreSQL**: A equipe discutiu o plano para migrar o sistema Trust do MongoDB para o PostgreSQL, visando melhorar a governança e reduzir o volume físico de dados. Embora o PostgreSQL ofereça resiliência, a migração apresenta desafios técnicos, incluindo a necessidade de adaptar a estrutura para o paradigma relacional. Os participantes debateram sobre estratégias de migração, concordando que abordagens graduais são preferíveis a mudanças do tipo "Big Bang", apesar das dificuldades em gerenciar atualizações de dados antigos devido a requisitos de auditoria ([00:10:02](https://docs.google.com/document/d/192APfjC3v5uFnL3oobDmOeuNaPOboAV9l2NHiTOV_-Q/edit?ouid=108913238464406425154#heading=h.tt4fyou1c7wg)).
  - **Contexto Profissional e Histórico de Carreira**: A conversa incluiu um breve momento de descontração sobre experiências passadas com linguagens de programação mais antigas, como o COBOL, destacando trajetórias profissionais de longa data na área de tecnologia ([00:16:05](https://docs.google.com/document/d/192APfjC3v5uFnL3oobDmOeuNaPOboAV9l2NHiTOV_-Q/edit?ouid=108913238464406425154#heading=h.u2u758wpnyis)).
  - **Lógica de Exibição de Renda**: A equipe discutiu a implementação da confirmação de renda, especificamente sobre quais dados exibir na interface: a renda informada, presumida ou confirmada. Ronaldo Dias alertou para os riscos de exibir a "renda presumida", mencionando que, no sistema de crédito imobiliário, essa informação é restrita para evitar manipulações por parte da equipe comercial para atingir comissões ([00:16:45](https://docs.google.com/document/d/192APfjC3v5uFnL3oobDmOeuNaPOboAV9l2NHiTOV_-Q/edit?ouid=108913238464406425154#heading=h.411g01w0lch2)).
  - **Progresso da Implementação de Renda Mínima no Backoffice**: Luiz Morais forneceu um status sobre a inclusão da renda mínima no Backoffice, um trabalho que envolve modificações em quatro repositórios. O progresso está em fase de revisão de Pull Requests e coordenação com o Thiago, com a expectativa de finalizar as tarefas até sexta-feira e realizar a implementação na segunda-feira ([00:20:50](https://docs.google.com/document/d/192APfjC3v5uFnL3oobDmOeuNaPOboAV9l2NHiTOV_-Q/edit?ouid=108913238464406425154#heading=h.wr3p2vehyy74)).
  - **Gerenciamento de Documentoscopia e Novos Provedores**: Gustavo Akira Uekita relatou ajustes feitos no Documentoscopia Manager para evitar a emissão de eventos duplicados de política, adicionando o grupo de documentos aos dados para diferenciar tipos como identidade, renda e residência. Além disso, a equipe está integrando um novo provedor de documentoscopia, com planos de ação definidos e testes em andamento pela equipe de fraude ([00:24:28](https://docs.google.com/document/d/192APfjC3v5uFnL3oobDmOeuNaPOboAV9l2NHiTOV_-Q/edit?ouid=108913238464406425154#heading=h.t8u1cryv6abt)). Também foi reforçada a necessidade de atualizar as políticas de documentoscopia para suportar o segundo provedor ([00:25:50](https://docs.google.com/document/d/192APfjC3v5uFnL3oobDmOeuNaPOboAV9l2NHiTOV_-Q/edit?ouid=108913238464406425154#heading=h.z9c3c72cz9ze)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=mMpnrQQATgltYut8Zn2dDxIROAIIigIgABgFCA&detailid=standard&screenshot=false&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 22, 2026

## **\[Trust\] Daily - Transcrição**

### **00:03:25**

  

**Luiz Morais:** Bom dia, que tudo bom?

**Gustavo Akira Uekita:** Bom dia, Luiz. Tudo bom? E

**Luiz Morais:** Beleza.

**Gustavo Akira Uekita:** você?

**Luiz Morais:** Que Henrique clicou em recusar. Acho que ele não vai entrar hoje,

**Gustavo Akira Uekita:** Não,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** ele tem outra reunião agora.

**Luiz Morais:** É reunião. É. Poxa, cara, eu não consegui colocar aqui no meu esse calendariozinho dizer que tá na reunião em outra reunião. Não procurei muito. Tu sabe algum plugin, alguma coisa no leque para aparecer aqui

**Gustavo Akira Uekita:** teria que conectar com seu calendar,

**Luiz Morais:** esse.

**Gustavo Akira Uekita:** se eu não me engano, o Slack no seu calendar para ele saber,

**Luiz Morais:** Hum.

**Gustavo Akira Uekita:** senão você vai ter que fazer isso toda vez manual. Não é o ideal, mas tem o conector do Slack com o com Cender, se eu não me engano.

**Luiz Morais:** Thagão disse que não vai, né? Será que Gu vai entrar?

**Gustavo Akira Uekita:** Nossa, menor ideia.

**Luiz Morais:** Ah, Ronaldo,

**Ronaldo Dias:** Bom dia,

**Luiz Morais:** boa.

**Ronaldo Dias:** galera.

**Gustavo Akira Uekita:** com dia

  
  

### **00:04:45**

  

**Luiz Morais:** Bom dia. E vai entrar.

**Ronaldo Dias:** Todo mundo bom?

**Gustavo Akira Uekita:** Ronaldo.

**Luiz Morais:** Tudo bom?

**Ronaldo Dias:** Não. Opa, graças a Deus. Acho que estão resolvendo o bop. Dois dias de bope.

**Gustavo Akira Uekita:** Oh,

**Ronaldo Dias:** Cada cada dia estourou um BOPE num canto diferente ali, afetando a gente. Ontem Acquisition parou de mandar lead aí.

**Gustavo Akira Uekita:** no.

**Ronaldo Dias:** Hoje é que existe tá mandando o LD, mas a PQ morreu.

**Gustavo Akira Uekita:** Nossa Senhora. Nossa.

**Ronaldo Dias:** Ai,

**Gustavo Akira Uekita:** Ai ai.

**Ronaldo Dias:** agora voltou, voltou. Entrou, entrou três, três clientes.

**Luiz Morais:** parecendo a Serasa.

**Gustavo Akira Uekita:** Boa.

**Ronaldo Dias:** Tá, tá difícil, hein, cara. Tá difícil, hein?

**Gustavo Akira Uekita:** Nossa, graças. Graças a Deus. Hoje em dia a gente tem dois conhecedor de biometria.

**Ronaldo Dias:** É, vive mais tranquilo, né?

**Gustavo Akira Uekita:** Nossa.

**Luiz Morais:** Oh, num paz enorme.

**Ronaldo Dias:** Não, pior que eu tenho a suspeita que esses problemas que a gente tá tendo foi um gerado pelo outro,

**Gustavo Akira Uekita:** Caraca.

  
  

### **00:05:46**

  

**Ronaldo Dias:** porque o o problema de não ving lead rolou algum problema de B2B que não criou lead pra gente na nova esteira não importa que a gente não tá aceitando B2B

**Gustavo Akira Uekita:** Uhum.

**Ronaldo Dias:** ainda. Só que é o que o pessoal fez.

**Gustavo Akira Uekita:** Certo.

**Ronaldo Dias:** reprocessou, só que aí mandou uma pancada numa talcada só e deixou o po, um alguns dos podes de do do Acquisition é zumbi.

**Gustavo Akira Uekita:** No.

**Ronaldo Dias:** Ele faz uma gestão de de de fila ali, tem um worker em memória e sei lá, aquela parada dá uma aspirada de vez em quando ali no spring. Quando você vê uma pancada muito forte, ele não gerencia muito bem, quando estoura memória, alguma coisa assim. E aí, tipo, entrava um pouquinho porque alguns potes estavam health, os outros estavam health, mas não tava health o consumo assíncrono dele.

**Gustavo Akira Uekita:** Mhm.

**Ronaldo Dias:** E ficou assim um bom tempo. Aí a galera restartou, pode, voltou a entrar normal. Aí eu acho que a PQ deve ter tombado porque foram naquele limiar, talvez foram reprocessar porque o quem ficou perdido no meio do caminho ficou para trás,

**Gustavo Akira Uekita:** Uhum.

**Ronaldo Dias:** foram reprocessar, talvez foram no limar que aquisition aguentou, mas a pequena não

  
  

### **00:07:01**

  

**Gustavo Akira Uekita:** Aí faltou, faltou com a pastinha na PQ,

**Ronaldo Dias:** faltou.

**Gustavo Akira Uekita:** acabou.

**Ronaldo Dias:** Aí eu avisei, ó, se for reprocessar home, home é tudo mais lento. Home entra 2.000 clientes diluído em 24 horas. Se vocês mandarem,

**Gustavo Akira Uekita:** Nossa,

**Guilherme Malinski:** M.

**Ronaldo Dias:** vai, ah, vamos falar, pô, 50 clientes em um minuto é muita coisa para home. Então,

**Gustavo Akira Uekita:** caraca.

**Ronaldo Dias:** fora o fluxo normal que já entra, né? Então, vocês t que sei lá, uns 30, 14 uns 15 minutos aí, porque aí ele gerencia o volume normal com o volume adicional, sem derrubar tudo.

**Gustavo Akira Uekita:** É, tem que ir por bet que senão

**Ronaldo Dias:** É, vai diluir daí eu roda de madrugada, que de madrugada é meio de boa, né? Mas acho que a galera foi para alto.

**Gustavo Akira Uekita:** Sim.

**Ronaldo Dias:** Eu tô chutando, tá? Não participei desse pop aí agora, mas tem muita cara de que foram reprocessar algo e derrubou de vez de novo. Só que agora em outro ponto.

**Gustavo Akira Uekita:** É igual uma vez quando a gente tava repro eh a gente tinha uma época em trust que a gente não não tava processando inspirados, né, que a gente não tava esperando biometria.

  
  

### **00:07:58**

  

**Ronaldo Dias:** Uhum.

**Gustavo Akira Uekita:** Aí quando a gente foi processar de novo, a gente teve que fazer um bet durante a madrugada para isso, para não impactar durante com horário comercial.

**Ronaldo Dias:** Cara, essas de madrugada é desesperadora também, viu?

**Gustavo Akira Uekita:** Nossa.

**Ronaldo Dias:** Uma vez eu peguei o, não sei se deve ter pegado essa fase também de atualização de RS, todo mundo sai atualizando os RS.

**Gustavo Akira Uekita:** Ah, lembra.

**Ronaldo Dias:** Eh, a gente atualizou tudo, tudo tranquilo, tudo transparente, né? Foi bem facinho de fazer.

**Gustavo Akira Uekita:** Uhum.

**Ronaldo Dias:** Só que em home a gente era aer do RDS do Cama, do Journey,

**Gustavo Akira Uekita:** Nossa,

**Ronaldo Dias:** e era um banco com 26 ter de dados. Eh,

**Gustavo Akira Uekita:** Jesus.

**Ronaldo Dias:** acho que ele deve ter talvez mais memória, era 128 GB de memória. Era mais memória do que alguns alguns notebooks da Creditas tem de HD. Aí a gente foi restartar, fui eu e o pessoal de de datita madrugada para não afetar nada,

**Gustavo Akira Uekita:** M.

**Ronaldo Dias:** né, Cara, o banco não voltava. Não voltava.

**Gustavo Akira Uekita:** Nossa\!

**Ronaldo Dias:** Aí vai a gente lá 3 horas da manhã acionar o suporte da WS.

  
  

### **00:09:09**

  

**Ronaldo Dias:** Aí você vai naquela escadinha, né? Você começa a falar com o suporte aqui do Brasil, aí os caras não resolve, aí já botam war room com o cara lá da Índia e aí vai que vai, cara, para mim. E aí eu tava vendo 5 da manhã, cara, o som nasceu. Eu falei: "Cara, se der 7, 8 horas já era, mano. Metade acreditas vai est parado aqui, porque auto depende disso, home funciona sem isso. E collections para também.

**Gustavo Akira Uekita:** Nossa S.

**Luiz Morais:** lá no governo.

**Ronaldo Dias:** Por sorte voltou.

**Luiz Morais:** Uma vez encheu um disco,

**Ronaldo Dias:** Por sorte voltou.

**Luiz Morais:** uma vez encheu um disco de 500 ta cara de dados.

**Ronaldo Dias:** Nossa,

**Luiz Morais:** Servidor de dados

**Ronaldo Dias:** você é louco, cara.

**Gustavo Akira Uekita:** Senhor,

**Ronaldo Dias:** Não tenho ideia do tamanho do banco do do headshift, do Radhift da Acreditas.

**Luiz Morais:** Mo.

**Gustavo Akira Uekita:** é isso verdade.

**Ronaldo Dias:** Esse deve ser gigantesco,

**Gustavo Akira Uekita:** Esse deve ser pesado.

**Ronaldo Dias:** cara.

**Gustavo Akira Uekita:** Nossa

**Ronaldo Dias:** Beleza,

**Gustavo Akira Uekita:** Senhora.

**Ronaldo Dias:** que ele é feito para lidar com polometria grande e tudo, né?

  
  

### **00:10:02**

  

**Ronaldo Dias:** Diferente. Não que o post não seja robusto, mas não é dedicado específico para esses volumes absurdos, né?

**Gustavo Akira Uekita:** É, e por exemplo aqui a gente ainda vai ter que migrar pro post ainda.

**Ronaldo Dias:** Ah, a gente tá no no mongo,

**Gustavo Akira Uekita:** Nossas aplicações tem nossas aham nossas aplicações aqui em trash tá tudo em

**Ronaldo Dias:** né?

**Gustavo Akira Uekita:** mongo.

**Ronaldo Dias:** Caraca,

**Gustavo Akira Uekita:** Aí a gente vai ter que pensar além de migrar trust. É isso daí vai dar o que falar eh vai

**Ronaldo Dias:** vai dar um trabalhinho, hein, cara? p\*\*\*,

**Luiz Morais:** É, é, não é tão simples,

**Ronaldo Dias:** migração de dados é pauleira.

**Luiz Morais:** hein?

**Gustavo Akira Uekita:** dar o que falar.

**Ronaldo Dias:** Migração de dados é pauleira.

**Gustavo Akira Uekita:** Além do que pensar nos indexar formatação para provedor, porque a gente tá aqui com poformista pro provedor um tempinho ainda.

**Ronaldo Dias:** É, nossa, não, mas e o o triste é que a mudança é basicamente para dar melhor governança pra gente, porque eu descobri que do ponto de vista de custo é muito barato, talvez é mais barato rodar na Atlas do que rodar no RDS.

**Gustavo Akira Uekita:** Nossa,

  
  

### **00:11:11**

  

**Luiz Morais:** É mesmo,

**Ronaldo Dias:** É barato.

**Gustavo Akira Uekita:** carac.

**Ronaldo Dias:** É barato.

**Luiz Morais:** é o RDS é caro que só,

**Ronaldo Dias:** Atlas é caro,

**Luiz Morais:** né?

**Ronaldo Dias:** cara.

**Luiz Morais:** Agora o RDS é bem mais resiliente para alguns sentidos,

**Ronaldo Dias:** Eh,

**Luiz Morais:** principalmente se entrar.

**Gustavo Akira Uekita:** M.

**Luiz Morais:** O problema mais do relacionar é quando tem consistência eventual. A gente acho que não tem problema, eu não lembro se a gente tem problema de consistência eventual, não temos não, né? Agora lá no no convêno, por exemplo, tinha muita disputa por saldo de vagas,

**Gustavo Akira Uekita:** M.

**Luiz Morais:** etc., que tinha muito problema com consistência eventual. Tinha a questão do Tribunal de Justiça também, eh, criava dois protocolos com dois processos com o mesmo protocolo.

**Ronaldo Dias:** E lasqueira.

**Luiz Morais:** Aí era varrer o imposto, Cris, para lidar com isso. Mas acho que nessa parte trust vai ser mais tranquilo, vai ser mais o custo mesmo, porque a mudança vai ser muito grande. a gente vai ter que mudar todo o paradigma pro relacional, aí isso vai ter um esforço maior. Mas por outro lado, a gente vai dar uma comprimida muito grande no tamanho físico dos nossos dados.

  
  

### **00:12:11**

  

**Luiz Morais:** Isso dá uma aliviada além da toda o poder de residência da da escala eh de replicação,

**Gustavo Akira Uekita:** Угуm.

**Luiz Morais:** zonamento

**Ronaldo Dias:** Talvez até um caminho mais eh talvez um caminho mais suave de

**Luiz Morais:** horizontal,

**Ronaldo Dias:** migração é manter os dois convivendo no primeiro momento. Eh,

**Luiz Morais:** é é fazer

**Ronaldo Dias:** então, tipo, a partir de tal momento, tudo entra num RDS e aí a gente

**Luiz Morais:** um fazer um estrangulamento ali mais pass mais gradual,

**Ronaldo Dias:** é que Big Bang,

**Luiz Morais:** né? né?

**Ronaldo Dias:** cara, geralmente é traumático,

**Luiz Morais:** Big bem é barril.

**Ronaldo Dias:** viu?

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** E sabe uma coisa ruim? Eh, às vezes o por a gente não ter consistência virtual vai ser mais tranquilo aqui,

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** mas a gente fez uma migração lá no governo e tivemos sérios problemas para definir qual o a configuração mesmo, se a gente faria replicação síncrona, síncrona, como a gente lidaria com consultas que precisaria de consistência eventual, outras não, isso dá um trabalho enorme,

**Ronaldo Dias:** Ne.

**Luiz Morais:** vai reduzir pra gente, já que a gente não tem disputa saldo, nada do tipo, né?

  
  

### **00:13:19**

  

**Luiz Morais:** Então, facilita bastante.

**Ronaldo Dias:** É, o único ponto chato, eu acho que do da uma migração gradativa aqui do nosso, é que não dá para usar,

**Luiz Morais:** Угуm.

**Ronaldo Dias:** eu acredito que não dá para usar aquela estratégia do eu atualizo no get, né? Eu já fiz essa estratégia. Então, por exemplo, eu tenho uma estrutura nova, eu crio tudo na nova. Quando eu tenho um get que eu não tenho na nova, eu consulto na velha. Se eu tenho na velho, eu retorno e atualizo a nova. E aí eu vou meio que eu sob demando atualizando. Eu honero um pouquinho de forma simples, eu vou atualizando a estrutura nova. Só que no nosso, acho que a gente não tem essa frequência de getmente pro passado mais remoto e a gente precisa manter para uma questão regulatória, né?

**Gustavo Akira Uekita:** Mhm.

**Ronaldo Dias:** Acho que a gente mede com um dado que é diretamente auditável aqui, né? Então,

**Gustavo Akira Uekita:** Sì.

**Ronaldo Dias:** pelo menos por 5 anos, que é uma janela bem grande e o pior da Creditas crescendo e a plataforma sendo mais usada os últimos 5 anos, com certeza, quanto mais você vier pro recente, mais concentra volume de dados. Eh, então não funciona tão bem esse essa estratégia, mas eu já usei no passado para outros usas foi menos traumático.

  
  

### **00:14:26**

  

**Ronaldo Dias:** Aí chega depois de um tempo rodando, né, você já tem uma volumetria pequena para migrar e aí putz, aí você faz um betzão e e migra. Mas é mais controlado do que você pegar um volume, ah,

**Luiz Morais:** É um ETL.

**Ronaldo Dias:** faz um ETL e migra.

**Gustavo Akira Uekita:** M.

**Ronaldo Dias:** Melhor do que fazer logo de cara já e ter um bac gigantesco ali de mentação

**Luiz Morais:** É,

**Gustavo Akira Uekita:** Ej

**Luiz Morais:** normalmente dá mais problema aí quando tem você tem leitura após escrita,

**Ronaldo Dias:** de

**Luiz Morais:** imediatamente após escrita. Existe várias estratégias, tem o select for update, tem o o existe algumas estratégias,

**Ronaldo Dias:** é não costuma ter esse formato.

**Luiz Morais:** mas a gente acho que não tem muito não, né? né? Leitura após

**Ronaldo Dias:** Onde eu trabalhava não tinha essa esse problema porque a gente era condicionado a lidar com isso,

**Luiz Morais:** escrito.

**Ronaldo Dias:** porque a gente já trabalhava naquela estrutura de réplica de escrita e leitura pela volumetria,

**Gustavo Akira Uekita:** M.

**Ronaldo Dias:** né? Aqui não é tanto no caso,

**Luiz Morais:** O delay é que é o problema,

**Ronaldo Dias:** é o problema que você já tem que saber que você vai lidar com um delay de replicação de dados.

**Luiz Morais:** né?

  
  

### **00:15:20**

  

**Ronaldo Dias:** Você não pode eh escrever e num milésimo seguinte ali já querer ler e você não vai

**Luiz Morais:** Read after right.

**Ronaldo Dias:** ter.

**Luiz Morais:** É que read after right com inconsistência eventual.

**Ronaldo Dias:** É, você tem que saber lidar com isso.

**Luiz Morais:** Não, com consistência eventual.

**Ronaldo Dias:** E às vezes o ruim é que é o ruim é que às vezes processo de aplicação demorava um

**Luiz Morais:** Desculpa.

**Ronaldo Dias:** bocado, né? A gente gerenciava ali, tipo, ah, o normal vai levar 5 segundos, vai, só que às vezes levava bem mais. Valeu aquira, porque senão nós vai longe aqui,

**Gustavo Akira Uekita:** Eh,

**Ronaldo Dias:** ó.

**Gustavo Akira Uekita:** e eu falei assim:

**Ronaldo Dias:** Daqui a pouco nós tá aqui, ó, falando de cobol. A cara da Érica é demais aqui,

**Gustavo Akira Uekita:** "Não lembra disso,

**Ronaldo Dias:** né? Nós escovando

**Gustavo Akira Uekita:** lembra de Cobol?" Não,

**Ronaldo Dias:** bit.

**Gustavo Akira Uekita:** eu tive que fazer isso na faculdade já,

**Erika Miwa Takahama:** Entendi tudo, gente.

**Gustavo Akira Uekita:** já tava,

**Luiz Morais:** อื

**Gustavo Akira Uekita:** já tava triste já.

**Ronaldo Dias:** Ai, eu fiz um curso cobol também.

**Luiz Morais:** M.

  
  

### **00:16:05**

  

**Gustavo Akira Uekita:** Mas nossa,

**Ronaldo Dias:** Não gostei não. Não gostei não.

**Gustavo Akira Uekita:** lembra disso,

**Ronaldo Dias:** Falei, paga bem,

**Gustavo Akira Uekita:** não.

**Ronaldo Dias:** mas dinheiro não é tudo na vida.

**Gustavo Akira Uekita:** Exatamente.

**Ronaldo Dias:** Eu não sou tão vel assim não, tá gente?

**Gustavo Akira Uekita:** Eu eh pessoal,

**Ronaldo Dias:** Isso aí foi em 2007, tá?

**Gustavo Akira Uekita:** eu não sou velho não. Eu só eu só tive que fazer pela faculdade mesmo. Que nossa senhora, eu lembro que era fazer leitura escrita de arquivo,

**Ronaldo Dias:** Aí a IB era IBM

**Gustavo Akira Uekita:** era um infernos.

**Ronaldo Dias:** tentando formar programador também na minha faculdade.

**Gustavo Akira Uekita:** Era isso

**Ronaldo Dias:** Foi isso.

**Luiz Morais:** E

**Ronaldo Dias:** Ah,

**Guilherme Malinski:** Nossa,

**Ronaldo Dias:** então fog.

**Gustavo Akira Uekita:** mesmo.

**Guilherme Malinski:** 2007 eu tinha 4 anos e eu tava na creche, mano. Caraca,

**Ronaldo Dias:** Agora eu desculpe que eu sou velho.

**Guilherme Malinski:** hein,

**Ronaldo Dias:** Sim,

**Gustavo Akira Uekita:** 2007 eu tinha 5

**Guilherme Malinski:** manos.

**Ronaldo Dias:** eu tava na cara.

**Luiz Morais:** Eu já,

  
  

### **00:16:45**

  

**Ronaldo Dias:** Então eu sou velho, gente.

**Gustavo Akira Uekita:** anos.

**Ronaldo Dias:** Eu tava, eu tava na faculdade em 2007,

**Luiz Morais:** eu já tinha 20 anos já, então não tá sozinho não.

**Ronaldo Dias:** eu já tava na faculdade. Então tá bom.

**Luiz Morais:** Eu já tinha 20 anos

**Ronaldo Dias:** Valeu, Luiz. Essa galera que é muito

**Luiz Morais:** também.

**Gustavo Akira Uekita:** É.

**Ronaldo Dias:** jovem.

**Gustavo Akira Uekita:** Bora lá para dele, pessoal. Eh, o Thiago, o Thiago não,

**Ronaldo Dias:** Bora.

**Gustavo Akira Uekita:** não tá, mas ele tá fazendo a parte de confirmação da de renda, né?

**Ronaldo Dias:** Acho que ele mandou um resumo ali no canal,

**Gustavo Akira Uekita:** Isso.

**Ronaldo Dias:** né?

**Gustavo Akira Uekita:** Ele mandou o resumo lá no canal. E bora lá. Vamos partir pro Luiz.

**Ronaldo Dias:** Deixa eu só aproveitar do do Thiago ali. Ele levantou que ele tem um ponto de dúvida, não sei se a Érica e o Gui conseguiram ver ali.

**Gustavo Akira Uekita:** Sim.

**Ronaldo Dias:** Eh, ele perguntou qual renda que a gente exibe, porque a gente passa a ter três rendas possíveis agora, né, que é a renda informada,

  
  

### **00:17:30**

  

**Gustavo Akira Uekita:** Is

**Ronaldo Dias:** a renda presumida, que é quando ele passou pelo renditas, né?

**Gustavo Akira Uekita:** presumida.

**Ronaldo Dias:** No caso não vai cair aqui para uma análise manual, mas é um cenário possível. E tem a renda confirmada, que é a renda que a pessoa confirmou com base no nos documentos.

**Gustavo Akira Uekita:** Mhm.

**Ronaldo Dias:** Não sei se faz sentido a gente ter esses três campos ou se a gente tem um único campo de renda e prioriza a exibição entre eles. Aí,

**Gustavo Akira Uekita:** Угуm.

**Ronaldo Dias:** acho que aqui não Estamos talvez uma ajuda de vocês para ver a melhor forma de que dá com

**Guilherme Malinski:** Ah.

**Luiz Morais:** Mas eu acho que ele tá lidando com o card em que vai informar a renda.

**Ronaldo Dias:** isso.

**Luiz Morais:** Eu acho que ele tá falando do da exibição dessa renda que ele vai salvar.

**Ronaldo Dias:** Isso. Exato.

**Luiz Morais:** Então acho que a própria renda que vai ser salva é

**Ronaldo Dias:** Acho que é lá no é lá no visualizador de lápis, eu imagino que esse ponto é isso,

**Luiz Morais:** informada.

**Ronaldo Dias:** pelo que eu entendi. Sim.

**Luiz Morais:** Eh, eu vou dar uma checadinha que eu não tive tempo de dar uma lida direito lá, mas eu acho que ele vai ser exibir a mesma renda que ele tá salvando, que é a renda informada, né?

  
  

### **00:18:28**

  

**Ronaldo Dias:** É, mas será é a confirmada ele que ele tá salvando.

**Luiz Morais:** ali é confirmada,

**Ronaldo Dias:** Mas a gente sobrescreve a exibição da informada ou ou é interessante pra gente manter a informada como

**Luiz Morais:** né? A, esse ponto é interessante.

**Ronaldo Dias:** histórico?

**Gustavo Akira Uekita:** É,

**Ronaldo Dias:** Acho que esse é um ponto a se

**Gustavo Akira Uekita:** é um ponto interessante.

**Guilherme Malinski:** M.

**Ronaldo Dias:** pensar.

**Erika Miwa Takahama:** É, eu sei que no MDO de antiga agora a gente tem essas duas informações separadas, então tem um informada e a pessoa coloca lá o confirmada. Eh, eu seguiria, eu acho que eu orientaria de seguir com a mesma forma que a gente tem hoje, né, Esteira? Eu presumido, eu não lembro o que que era

**Ronaldo Dias:** A presumida,

**Erika Miwa Takahama:** agora.

**Ronaldo Dias:** eu acho que tem até uma polêmica com ela, tá? Em home, não sei como é que é alta, tá? em home a gente não exibia porque eh

**Gustavo Akira Uekita:** M.

**Ronaldo Dias:** quando a gente colocava a renda presumida, havia uma tendência do consultor comercial manipular a renda do usuário, porque uma das entradas da renda presumida é a renda informada para ficar tentando extrair o máximo daquele cliente.

  
  

### **00:19:31**

  

**Ronaldo Dias:** A galera é comissionada, gente. Então eles são engenhosos.

**Gustavo Akira Uekita:** c\*\*\*\*\*\*.

**Ronaldo Dias:** Então, por uma questão de segurança, a gente não exibia exatamente quanto a gente presumiu de renda. A gente só falava se foi aprovado ou não. E a gente limitava o número de vezes que o cliente podia eh rodar a a checagem de renda presumida para evitar esses esse stress teste aí do comercial para tentar chegar ali, ah, e se eu botar que o cara ganha 12, será que ele vai falar que vai dar um choro a mais de renda aqui? Esse cliente passa. Eles fazem esse tipo de coisa. Então, a gente travou, tá? Não sei se em alta tem esse controle, talvez por isso que só exibam as duas, tá?

**Gustavo Akira Uekita:** Faz sentido. Ou então manter as duas, a informada e a confirmada. Luis.

**Luiz Morais:** Boa. Ã, deixa eu abrir rapidinho aqui. Eu já estou implementando essa tesque aí de inclusão de renda mínima no backofice. Ah, eu marquei todos os owners lá na traden já tinha concordado em direct. Bertolinho também já deu um OK.

  
  

### **00:20:50**

  

**Luiz Morais:** O resto não se manifestou ainda, mas eh como eu marquei todos os

**Ronaldo Dias:** Ja. Yeah.

**Luiz Morais:** grande parte da manifest já tô implementando aqui, inclusive o Claudinho

**Ronaldo Dias:** Quem cala concent,

**Luiz Morais:** eh vi que o Claudinho acabou de terminar que tava mais de meia hora

**Ronaldo Dias:** tá?

**Luiz Morais:** processando os quatro PRs. Eh, apesar de envolver quatro repositórios, a mudança é pequena, né? No L application proposal já no ponto que já tem tudo em memória, os parâmetros. Depois no low application, basicamente para adicionar a renda mínima nas conditions que ele já salva. Outra alteraçãozinha no credit lab, que é o onde fica as squies do graphic, só para incluir o campo. E no backofice também, no ponto que ele já lê essas conditions, só para adicionar o campo no get e exibir, é na mesma área que já exibe as demais, apesar de envolver quatro repositórias, ficou uma mudança pequena ali, basicamente extensões. Vou fazer as revisões do PR. Hoje a meta, o foco é matar esses PRs aí. E já tô no essa curva aí de finalização

**Ronaldo Dias:** Aí não sei se teu caso, tá Luiz? Você finalizando,

  
  

### **00:22:05**

  

**Luiz Morais:** já.

**Ronaldo Dias:** deu tudo certo aí? Se tiver algo, você consegue apoiar ali o Thiago também,

**Gustavo Akira Uekita:** Оa.

**Ronaldo Dias:** eh, paraa gente sair mais rápido do outro lado. Se a gente conseguir, acho que tá caminhando, pelo visto, pra gente conseguir fechar até sexta, talvez colocar na segunda no ar ali, né, me parece.

**Luiz Morais:** É, tá indo bem. Eh, eu inclusive eu fiz uma passagem de contexto para Thago, porque eu tinha atuado nessa parte primeiro do que ele. Ele já subiu alguns PRs. Vou verificar se ainda falta algum. Eh, mas acho que ele já tá também já trabalhando aí os PRs dele. Eu até já fiz revisões, já aprovei um PR, outro PR eu vi que o deixou comentários que fazem sentido. Vou deixar esperar ele aguardar ele reagir os comentários do que e ao terminar aqui, eu vou ver se ainda fica algum rebote dele aí. Se tiver a gente já pega também,

**Ronaldo Dias:** Tá.

**Luiz Morais:** tá?

**Ronaldo Dias:** É porque pelo que ele pelo que ele deixou ali na mensagem,

**Luiz Morais:** Fazer um pé.

**Ronaldo Dias:** né, ele vai responder os comentários do PR e vai começar o card de confirmação de

**Gustavo Akira Uekita:** Угуm.

**Ronaldo Dias:** renda na na tela da tarefa.

  
  

### **00:23:16**

  

**Ronaldo Dias:** E aí, acho que talvez só teria essa questão que a gente discutiu aqui, que eu acho que é no visualizador. Eu não sei se tem mais algum outro ponto, né, que ele talvez não listou ali,

**Luiz Morais:** Boa. Se eu terminar essa daqui primeiro do que a dele,

**Ronaldo Dias:** né?

**Luiz Morais:** eu posso até pegar a outra ou então fazer um PR no final. Não é garantido que eu termine não, porque são quatro PRs aí envolvendo comentários.

**Ronaldo Dias:** É bastante coisa para revisar, testar, né?

**Luiz Morais:** É teste, tá feito o teste para local, validação local, eh, os testes tem reagir a comentários, alguns possíveis fixos, ajustes, sugestões, né? Mas eu vou paralelo aqui vendo como que eu consigo contribuir com eles aqui pra gente acelerar essa demanda.

**Ronaldo Dias:** По

**Gustavo Akira Uekita:** Boa.

**Luiz Morais:** da minha Apois só isso.

**Gustavo Akira Uekita:** 1.2.

**Luiz Morais:** Fora isso, eu só revisei outros PRs também, precisa citar todos aqui. Tem bloqueios também.

**Gustavo Akira Uekita:** Boa. Eh, da minha parte, ontem eu fiz a adequação de 10 para não ouvir os eventos de política, né, de documentoscopia manager, porque não faz sentido eles que vão emitir um evento de análise completa pra gente e a gente vai emitir um evento que eles mesmos já tenham a resposta.

  
  

### **00:24:28**

  

**Gustavo Akira Uekita:** Então ficaria uma duplicação além de adicionar o document group também. Então agora lá em 10 tem a informação de que que grupo de documento tá dentro daquela análise. Por exemplo, a manager hoje tem três tipos de documento. Pode ser documento de identidade, documento de renda ou documento de residência. Aí dentro da política agora eles podem saber qual o tipo de documento que a gente que tá sendo analisado. Eh, tanto que esse é um ponto que eu tô discutindo lá com o Fernando para saber como eles estão diferenciando isso dentro da política de documentoscopia, porque até agora eu não sei se eles estão fazendo essa diferenciação. é um ponto a ser discutido, porque se não tiverem fazendo essa discussão, provavelmente todo, tipo, toda lead que passar por pelas três etapas vai ter algum erro na política de documentoscopia. Ã, eu já tô fazendo também as tarefas da certa em relação à inclusão do novo fornecedor de documentoscopia. Já fiz a primeira tarefa, já coloquei os o Spike e o plano de ação lá dentro do próprio épico e peguei alguns, tô pegando alguns exemplos de aprovado, reprovado pro time de, pro time de fraude verificar os resultados que são possíveis do fornecedor.

  
  

### **00:25:50**

  

**Gustavo Akira Uekita:** Além disso, tô pegando exemplos também pro time de fraude testar hoje à noite com o novo driver feito para comprovante de renda e residência que ficou pronto e vai ser instalado hoje. Além disso, tô fazendo a implementação, continuando a implementação do segundo provedor. Beleza? Mais algum ponto, pessoal?

**Luiz Morais:** Valeu. Eu vi lá até já aprovei os P do do novo provedor.

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** Bacana.

**Gustavo Akira Uekita:** Boa. Eh, eu também vou eu também vou criar uma, tem uma,

**Ronaldo Dias:** M.

**Gustavo Akira Uekita:** vou ter criar uma atividade aqui pra gente acompanhar o atualização do da nova política, né? Vai ter que atualizar a política para o segundo provedor de documentoscopia. Então é bom a gente ir acompanhando e ter isso aí no radar, porque pra gente subir o segundo provedor, a gente precisa esperar o a política tá pronta. Beleza? Fechou. Okay. Bom,

**Ronaldo Dias:** Então,

**Gustavo Akira Uekita:** um bom dia,

**Ronaldo Dias:** boa,

**Gustavo Akira Uekita:** pessoal.

**Ronaldo Dias:** boa, galera.

**Gustavo Akira Uekita:** Bom trabalho.

**Ronaldo Dias:** Bom trabalho aí.

**Guilherme Malinski:** Valeu, galera.

**Luiz Morais:** Valeu,

**Ronaldo Dias:** Valeu.

**Erika Miwa Takahama:** Valeu,

**Ronaldo Dias:** Tchau.

**Erika Miwa Takahama:** pessoal.

**Luiz Morais:** pessoal.

**Gustavo Akira Uekita:** Tchau.

  
  

### **A transcrição foi encerrada após 00:27:19**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr