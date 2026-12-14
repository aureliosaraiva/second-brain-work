# **ð Observações**  

 ago. 21, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA4MjFUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1UlOfTGgpCs2Nkm3GWTQrDvwfljkDXc-p9Tl8km9TgL4/edit?usp=drive_web&tab=t.1hfwinx2uwtc) 

  
  

### **Resumo**

Discussão sobre melhorias de fluxo, estabilidade de sistemas, e alinhamento estratégico de processos operacionais e técnicos.  
  
**Otimização de dados contratuais**  
Decidiu-se que a alteração de dados no produto Consignado exige a geração de um novo contrato para manter a conformidade. A necessidade de campos no Inner Curce será investigada.  
  
**Estabilidade e melhorias operacionais**  
A implementação de validação no AutoEquity mantém estabilidade operacional após ajustes. Atualizações no acesso aos documentos no Backoffice agora permitem consulta simplificada entre contratos originais e assinados.  
  
**Gestão de entregas técnicas**  
A divisão de solicitações de mudança em partes menores visa agilizar revisões. A investigação sobre métricas de eventos busca garantir precisão na visibilidade dos dados de orquestração.

  
  

### **Próximas etapas**

  - \[Maicon Barbosa Fiuza, Natan Rodrigues De Oliveira\] Investigar uso dados: Verificar se os dados de pagamento atualizados estão sendo consumidos por algum sistema. Analisar a viabilidade de desativar a atualização dessas flags caso não haja uso identificado.
  - \[Natan Rodrigues De Oliveira\] Adaptar assinatura tela: Avaliar a viabilidade técnica de implementar a funcionalidade de exibição para autoexec seguindo o modelo de consignado. Calcular o tempo necessário para essa implementação e comparar com o cronograma do time de orquestração.
  - \[Renata Dias Batista\] Submeter PRs menores: Dividir o código em solicitações de revisão menores para facilitar a análise e aprovação pela equipe técnica.
  - \[Renato Filippelli\] Notificar time component: Avisar a equipe de componentes sobre a nova funcionalidade de acesso a documentos original e assinado no backoffice. Orientar o time sobre como direcionar os usuários para esta tela.
  - \[Erika Miwa Takahama\] Verificar métricas Mixpanel: Investigar a consistência das métricas e eventos de consignado e autoexec na ferramenta. Validar as informações com o colaborador responsável para garantir que os dados estejam sendo registrados corretamente.

  
  

### **Detalhes**

  - **Investigação sobre o uso de dados no Inner Curce**: Maicon Barbosa Fiuza abordou a atualização dos dados de pagamento e de veículos no Inner Curce, questionando se esses campos são realmente utilizados pelas aplicações ([00:03:59](https://docs.google.com/document/d/1UlOfTGgpCs2Nkm3GWTQrDvwfljkDXc-p9Tl8km9TgL4/edit?ouid=108913238464406425154#heading=h.1ls28tfqyk0v)). Natan Rodrigues De Oliveira sugeriu investigar se há consumo desses dados e, caso contrário, suspender a atualização por meio da \*flag\* para verificar se haverá impacto ([00:07:50](https://docs.google.com/document/d/1UlOfTGgpCs2Nkm3GWTQrDvwfljkDXc-p9Tl8km9TgL4/edit?ouid=108913238464406425154#heading=h.rm8sz1xr205)). Natan Rodrigues De Oliveira enfatizou que, para conformidade no produto Consignado, a prática correta é gerar um novo contrato quando há necessidade de alteração de dados, como uma nova chave PIX, em vez de alterar registros existentes ([00:09:02](https://docs.google.com/document/d/1UlOfTGgpCs2Nkm3GWTQrDvwfljkDXc-p9Tl8km9TgL4/edit?ouid=108913238464406425154#heading=h.ffve1ryq3e4x)).
  - **Validação de ativos e gerenciamento de flag**: Maicon Barbosa Fiuza informou que a \*flag\* de validação de ativos foi ativada nesta manhã. O sistema está operando normalmente para casos que não possuem a versão 1 de endereço de ativos, e Maicon Barbosa Fiuza continua monitorando um caso específico que contém os endereços para garantir a estabilidade do processo ([00:10:12](https://docs.google.com/document/d/1UlOfTGgpCs2Nkm3GWTQrDvwfljkDXc-p9Tl8km9TgL4/edit?ouid=108913238464406425154#heading=h.pllaetyuqr3y)).
  - **Ajustes e estabilidade da validação no AutoEquity**: Natan Rodrigues De Oliveira implementou um ajuste de texto no \*tooltip\* do AutoEquity, que já está em produção, mantendo a \*flag\* em 100%. Não foram relatados problemas após a implementação durante o período da noite e da manhã, porém, Natan Rodrigues De Oliveira optou por aguardar até segunda-feira para considerar o processo finalizado, permitindo que o represamento de dados do final de semana ocorra ([00:11:20](https://docs.google.com/document/d/1UlOfTGgpCs2Nkm3GWTQrDvwfljkDXc-p9Tl8km9TgL4/edit?ouid=108913238464406425154#heading=h.d3i9tozcb2ok)).
  - **Avaliação do fluxo de assinatura em tela para AutoEquity**: Natan Rodrigues De Oliveira está investigando a viabilidade técnica de adaptar o fluxo de AutoEquity para exibir a assinatura na tela, de forma similar ao que já é realizado no Consignado. Natan Rodrigues De Oliveira avaliará o tempo necessário para essa implementação e comparará com o cronograma de entregas e testes \*end-to-end\* do time de orquestração para decidir sobre a viabilidade do investimento ([00:12:20](https://docs.google.com/document/d/1UlOfTGgpCs2Nkm3GWTQrDvwfljkDXc-p9Tl8km9TgL4/edit?ouid=108913238464406425154#heading=h.1rkdks9s50pm)).
  - **Gestão de Pull Requests**: Renata Dias Batista informou que o \*pull request\* anterior estava bloqueado e, devido à falta de revisão por parte de Mateus, a decisão foi dividir o trabalho em \*pull requests\* menores. Essa abordagem visa facilitar a revisão e acelerar a liberação das alterações pela equipe ([00:12:20](https://docs.google.com/document/d/1UlOfTGgpCs2Nkm3GWTQrDvwfljkDXc-p9Tl8km9TgL4/edit?ouid=108913238464406425154#heading=h.1rkdks9s50pm)).
  - **Melhoria no acesso a documentos no Backoffice**: Renato Filippelli implementou uma atualização no \*backoffice\* que disponibiliza botões distintos para acessar o documento original e o documento assinado, facilitando o acesso ao contrato a partir da \*landing page\*. Embora tenha sido discutido se a funcionalidade seria útil para o time comercial, concluiu-se que o comercial geralmente atua antes da assinatura do contrato, mas a funcionalidade permanece disponível como uma melhoria para consulta ([00:13:36](https://docs.google.com/document/d/1UlOfTGgpCs2Nkm3GWTQrDvwfljkDXc-p9Tl8km9TgL4/edit?ouid=108913238464406425154#heading=h.uzzzxufddg6m)).
  - **Monitoramento de métricas de eventos**: Erika Miwa Takahama iniciou uma verificação sobre o monitoramento dos eventos de Consignado e AutoEquity na ferramenta de métricas, questionando se o padrão de eventos está sendo capturado corretamente. Natan Rodrigues De Oliveira e Erika Miwa Takahama discutiram a possibilidade de ajustar a visão dos eventos de forma independente da unidade de negócio, visto que a orquestração estava tratando os padrões de forma específica, e Erika Miwa Takahama realizará uma investigação adicional na ferramenta para garantir a visibilidade dos dados ([00:15:46](https://docs.google.com/document/d/1UlOfTGgpCs2Nkm3GWTQrDvwfljkDXc-p9Tl8km9TgL4/edit?ouid=108913238464406425154#heading=h.2r1etngcssdm)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=jNy_wuTaSNBLLSy6m0cHDxISOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 21, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:02:28**

  

**Maicon Barbosa Fiuza:** E aí, Renato? Bom dia.

**Renato Filippelli:** Beleza. Угу.

**Maicon Barbosa Fiuza:** Beleza.

**Erika Miwa Takahama:** Bom dia,

**Maicon Barbosa Fiuza:** Bom

**Renato Filippelli:** Bom dia.

**Maicon Barbosa Fiuza:** dia,

**Renato Filippelli:** Bom dia. Já nasceu lá na Não tem criança, mas eu canto essa música. Papai,

**Maicon Barbosa Fiuza:** um hit desse,

**Renato Filippelli:** mamã pedrada,

**Maicon Barbosa Fiuza:** né?

**Erika Miwa Takahama:** Классно.

**Maicon Barbosa Fiuza:** Aham.

**Renato Filippelli:** né? Nem sobrinha. Da onde que eu escuto isso, cara? Uma boa pergunta.

**Erika Miwa Takahama:** A pergunta é,

**Maicon Barbosa Fiuza:** T a É levantou aí

**Renato Filippelli:** Quem não escuta?

**Erika Miwa Takahama:** e tem alguém que nunca escutou essa música?

**Maicon Barbosa Fiuza:** a grande pergunta.

**Renato Filippelli:** É, acho que é

**Renata Dias Batista:** Bom dia, gente.

**Maicon Barbosa Fiuza:** Bom dia,

**Renato Filippelli:** bom dia.

**Erika Miwa Takahama:** Bom dia,

**Renata Dias Batista:** Qual que é a música?

**Erika Miwa Takahama:** Yeah.

  
  

### **00:03:59**

  

**Renato Filippelli:** Eh, não sei o nome, mas é assim, ó. Bom dia. O sol já nasceu lá na fazendinha.

**Renata Dias Batista:** Eh, não tem criança, não sei de onde ver, mas já vi.

**Renato Filippelli:** É isso. É,

**Renata Dias Batista:** É,

**Renato Filippelli:** é esse dilema que a gente tá agora.

**Renata Dias Batista:** sim.

**Renato Filippelli:** Mundo Bita. Mundo Bita, a fazendinha. Acorda o bezerro e a vaquinha. que já cocuricou dona galinha. Ó, tô aprendendo partes novas. Só se

**Maicon Barbosa Fiuza:** parte também é novidade.

**Renato Filippelli:** abrir

**Maicon Barbosa Fiuza:** Так.

**Natan Rodrigues De Oliveira:** ou

**Maicon Barbosa Fiuza:** Bora começar mandar aqui pra gente. Ah, vou começar comigo mesmo. Deixa eu ver. Esse cara aqui, eu gerei o documento ali do Inner Curce. Eu vi que o Natan até deixou um comentário ali sobre a gente dar uma olhada ali mais a fundo se alguém realmente utiliza ali os dados que a gente atualiza, né, de de pagamento e de do Ai, meu Deus.

  
  

### **00:07:50**

  

**Maicon Barbosa Fiuza:** esqueci do carro, do veículo ali, né? Aí eu tô dando uma olhada nesse ponto. Tirando isso,

**Renato Filippelli:** Ка.

**Maicon Barbosa Fiuza:** eu mandei também a solicitação ali para, deixa eu ver o nome dela, Ingrid Rodriges, que é a Lá do time de banking, para verificar ali quando que eles podem dar uma olhada no nosso plano ali também e indicar uma pessoa para ajudar a gente com as validações, código de reviews ali da implementação.

**Renato Filippelli:** Bom, eh, a sua dúvida era mais quem que quais aplicações que usam alguns eventos ou se de fato é

**Maicon Barbosa Fiuza:** É porque isso é se de fato é utilizado porque é a gente que ouve,

**Renato Filippelli:** utilizado.

**Maicon Barbosa Fiuza:** mas a gente atualiza e não sei se alguém olha essa esses campos atualizados aqui do nosso lado, sabe? Não sei

**Renato Filippelli:** Mas tá, eu ia falar,

**Maicon Barbosa Fiuza:** se

**Renato Filippelli:** talvez a gente perguntar para pro dono da aplicação se para alguém sobre isso, mas é nós mesmos,

**Maicon Barbosa Fiuza:** é isso que é f\*\*\*.

**Renato Filippelli:** né?

**Maicon Barbosa Fiuza:** Aí o Natan até deu uma sugestão da gente, se a gente não encontrar nada nessa investigação de quem usa da usa da gente parar de atualizar com flag ali por um tempo.

  
  

### **00:09:02**

  

**Maicon Barbosa Fiuza:** Se alguém reclamar, a gente liga a freg de novo.

**Natan Rodrigues De Oliveira:** Assim, só para dar um contexto também, eu não sei o por existe essa atualização, tá? Mas eu acho que seria importante a gente manter em banco de dados os dados que foram parar no contrato, né? A aqueles dados que o cliente assinou aí, por exemplo, eh isso é usado mais ali para um contexto de participante para consignado. Quando a gente não consegue fazer desembolso, eles pedem uma nova chave Pix. Eh, Auto precisou fazer isso esses dias, só que eles cancelaram o contrato e geraram um novo contrato com a nova chave PIDS corrigida. Aí eu acho que quando o consignado vier para pra Nova Esteira, eu entendo que esse deveria ser o passo o passo correto a se fazer, né? a gente gera um novo contrato, o cliente assina até pra gente ficar eh a gente ficar resguardado ali dessas alterações. E aí por isso que eu assim eu eu acho que ninguém consome, tá? Eu acho que não são informações que alguém consome, que alguém precisa. E aí para manter essa esse compliance aqui do nosso lado, essa conformidade, eu acho que seria interessante a gente só não consumir mais.

  
  

### **00:10:12**

  

**Natan Rodrigues De Oliveira:** Mas aí seria bom a gente primeiro fazer esse teste para ver se tem algum impacto, né? Para ver se a gente sente alguma coisa. Só uma sugestão aí.

**Maicon Barbosa Fiuza:** Uhum. Boa. Aqui é a validação do do asset ali, né? Ah, liguei a flag hoje de manhã. Ontem rodou com a flag desligada, tá funcionando normalmente. Agora de manhã com a flag ligada, os casos que não possuem o asset ali na não possuem V1, né, de asset, endereço. Aí tá passando normal. Tô esperando passar um caso ali que tem a o Eders ali para mandar esse cara paraa Don ali, mas por enquanto eu tô acompanhando esse esse cara aqui. E do meu lado é isto. Deixa eu ir pro Natão.

**Natan Rodrigues De Oliveira:** Gente, eh, eu fiz a ali em pequenas evoluções, ô,

**Maicon Barbosa Fiuza:** Foi mal.

**Natan Rodrigues De Oliveira:** Maicon,

**Maicon Barbosa Fiuza:** Deixa eu ir lá.

**Natan Rodrigues De Oliveira:** você puder expandir, eh, eu fiz um ajuste bem rapidinho, aquele que eu comentei ontem na na da, né?

  
  

### **00:11:20**

  

**Natan Rodrigues De Oliveira:** O Eduardo me ajudou ali passando o texto que a gente precisa usar no toip de valor aitar para autoect. Já tá em produção, tudo certinho. Eh, se puder inclusive colocar para Dani que já passou essa parte de validação. Eh, ali embaixo. Eu só queria aguardar pelo menos passar o final de semana, passar o represamento, o fim do represamento que acontece no domingo ali. E aí segunda-feira a gente pode colocar ali para Dani, tá? Mas a em teoria nada aconteceu por enquanto. A gente mantém a flag em 100%. A gente foi dormir. Falta falar, mas é, eu mantive a flag em 100%. Eh, de ontem para hoje, então, passou a madrugada, passou noite, manhã, tal, ninguém reclamou, então, acho que já tá estável, tá? Mas eu deixaria para fechar mesmo na segunda-feira. Beleza? É isso aí.

**Renato Filippelli:** Também espero que a gente todos tenham ido dormir.

**Natan Rodrigues De Oliveira:** Só para adicionar um importante,

**Renato Filippelli:** Faz parte.

  
  

### **00:12:20**

  

**Natan Rodrigues De Oliveira:** só para deixar aí também registrado, eh, em paralelo, eu tô só investigando assim como que a gente como que a gente conseguiria adaptar o fluxois de autoecut para exibir a tela, a assinatura em tela, assim como a gente fez em consignado. É, e aí a partir dessa avaliação eu vou avaliar o tempo que a gente conseguiria entregar isso caso a gente for implementar, tá? Aí a gente compara com quando o time lá de orquestrador consegue fazer as entregas, os testes toend pra gente avaliar se faz sentido ou não a gente investir nisso,

**Maicon Barbosa Fiuza:** เ

**Natan Rodrigues De Oliveira:** tá? Então tô fazendo essa avaliação em paralelo, beleza? M.

**Maicon Barbosa Fiuza:** Beleza, mano. Deixa eu ir para R.

**Renata Dias Batista:** Eh, meu PR continua travado lá e aí eu parti em PRs menores, eh,

**Maicon Barbosa Fiuza:** Uma

**Renata Dias Batista:** já que o Mateus não não deu conta lá de de olhar. Eu cobrei ele umas duas vezes, não vou cobrar mais. E aí eu vou começar a subir eles agora, que aí a gente vai ter ali e perros menores, né? Vai ficar mais fácil para pra galera dar uma olhadinha e liberar pra gente.

  
  

### **00:13:36**

  

**Maicon Barbosa Fiuza:** boa, mano. Tem com Renato.

**Renato Filippelli:** Ah, eu subi um ajuste ontem no backofice. Nossa, a Érica, você não pode ver essa tela. Eh, você não pode ver,

**Erika Miwa Takahama:** Eu vi no Eu vi no Melis.

**Renato Filippelli:** tá? Tá bom. Eh, eu subi um ajuste ali no no backofice pra gente disponibilizar o documento original e o e o assinado, né? São dois botões diferentes. Tinha subido uma parte, só que faltou a autenticação e tava dando erro na hora de abrir o documento original. Mas enfim, eh, acho que isso vai facilitar o pessoal, caso queiram ter acesso ao contrato a partir da LP. Isso para cross produto, tá? Eu validei alguns do de benefícios também, funcionou. Acho que é bom, se a gente precisar pegar o contrato, o pessoal acaba pedindo pra gente. Vou até marcar o pessoal de component nessa notificação que dá para direcionar para essa tela para o pessoal acessar, sabe?

**Erika Miwa Takahama:** Pro time de comercial, isso também é útil.

**Renato Filippelli:** Eu

**Erika Miwa Takahama:** aqui.

  
  

### **00:14:50**

  

**Renato Filippelli:** acho que eles atuam antes do contrato na real, né? Depende na verdade, né?

**Erika Miwa Takahama:** Ah, não é? Eh, se tiver tiver contr assinatura pendente, eles vão atuar, mas se já tiver assinado,

**Maicon Barbosa Fiuza:** Eu

**Erika Miwa Takahama:** eles não não tem mais o que fazer, realmente.

**Renato Filippelli:** Não tem mais o que fazer por

**Maicon Barbosa Fiuza:** lembro uma vez que o Dan, que ele acho que ele é de alto,

**Erika Miwa Takahama:** É,

**Renato Filippelli:** enquanto.

**Maicon Barbosa Fiuza:** ele comentou que volta e meia tinha alguns chamados que o pessoal abria pedindo o contrato assinado. Ah, eu acho que vai ajudar o pessoal para mim já ter disponibilizado

**Renato Filippelli:** Qual que

**Erika Miwa Takahama:** sabe por quê?

**Renato Filippelli:** é?

**Erika Miwa Takahama:** É porque o comercial agora tá entrando na esteira e aí eu tava fazendo vários vídeos de orientação para eles,

**Maicon Barbosa Fiuza:** ali.

**Erika Miwa Takahama:** né, como se fosse um treinamento. E aí eu não sei se eu falo alguma coisa sobre essa tela, mas acho que acho que por enquanto não precisa, mas eu acho que talvez no futuro faça sentido, sim.

**Renato Filippelli:** É isso.

  
  

### **00:15:46**

  

**Maicon Barbosa Fiuza:** É isto, gente, de quadro. Acho que é

**Erika Miwa Takahama:** Eh, deixa eu perar rapidinho, Natã, sobre o consignado.

**Maicon Barbosa Fiuza:** isto.

**Erika Miwa Takahama:** Eh, as métricas já estão rolando certinho no segment do os eventos,

**Natan Rodrigues De Oliveira:** Eu vou eu vou verificar,

**Erika Miwa Takahama:** na verdade,

**Natan Rodrigues De Oliveira:** tá? Vou

**Erika Miwa Takahama:** tá? Porque eu vou até perguntar pro João,

**Natan Rodrigues De Oliveira:** verificar.

**Erika Miwa Takahama:** porque eu sei que ele acompanha e ele não me falou nada se tava normal lá aparecendo para ele. E aí eu vou perguntar aqui porque não sei se eu acho que tem um padrão diferente, né? As mé os eventos de autoecity com consignado, então não sei como que tá o padrão deles lá.

**Natan Rodrigues De Oliveira:** Pô, eu eu tava perguntando pro João também e aí ele sempre falou que tava OK, assim, que ele ele não que ele não notou nada.

**Erika Miwa Takahama:** Tava ah tá.

**Natan Rodrigues De Oliveira:** Mas realmente eu acho que vale vale a pena investir um pouco nisso aí, porque confesso que eu não sei se eu coloquei todos ali que estavam no componente, tá?

  
  

### **00:16:42**

  

**Erika Miwa Takahama:** Tá. Eh, tem como a gente fazer uma visão nossa,

**Natan Rodrigues De Oliveira:** Você

**Erika Miwa Takahama:** independente da BU, tem,

**Natan Rodrigues De Oliveira:** tá falando no

**Erika Miwa Takahama:** né? Esperam.

**Natan Rodrigues De Oliveira:** Mixper

**Erika Miwa Takahama:** É porque o evento pro para consegnado e para autoequet é o mesmo. Tecnicamente é,

**Natan Rodrigues De Oliveira:** lá pro ID a gente a gente iria manter o mesmo.

**Renato Filippelli:** ter

**Erika Miwa Takahama:** né? Tá,

**Natan Rodrigues De Oliveira:** É beleza.

**Erika Miwa Takahama:** eu vou dar uma mexida no mix para ver se tem como.

**Natan Rodrigues De Oliveira:** Eh,

**Erika Miwa Takahama:** Então,

**Natan Rodrigues De Oliveira:** tinha um tinha um ponto lá que a gente tinha conversado até de colocar a BU, né? Acho que foi até você que trouxe.

**Erika Miwa Takahama:** eh, foi, mas esse é um padrão que orquestração tava colocando nos eventos,

**Natan Rodrigues De Oliveira:** A gente pode ver isso sim.

**Erika Miwa Takahama:** tá? Então, acho que se a gente seguir o mesmo deveria

**Natan Rodrigues De Oliveira:** Hum, entendi,

**Erika Miwa Takahama:** ter,

**Natan Rodrigues De Oliveira:** entendi. Vou olhar para isso com mais calma aqui, tá, Érica? Eu não,

**Erika Miwa Takahama:** tá?

**Natan Rodrigues De Oliveira:** eu não vou saber te responder agora,

**Erika Miwa Takahama:** Tranquilo.

**Renato Filippelli:** อ

**Erika Miwa Takahama:** Vou perguntar aqui pro João também qualquer coisa.

**Natan Rodrigues De Oliveira:** tá? Fechou.

**Erika Miwa Takahama:** Obrigada.

**Natan Rodrigues De Oliveira:** Fechou.

**Erika Miwa Takahama:** Não sei se é esse não, Renato, que ele tá puxando.

**Renato Filippelli:** No backend, esse nome ele pode estar renomeando,

**Erika Miwa Takahama:** Ah, tá, tá beleza.

**Renato Filippelli:** mas você falou de orquestrador com base na Lap,

**Natan Rodrigues De Oliveira:** Boa.

**Renato Filippelli:** provavelmente a origem essa esse campo.

**Erika Miwa Takahama:** Tá beleza.

**Natan Rodrigues De Oliveira:** Bom,

**Renato Filippelli:** Valeu, pessoal.

**Erika Miwa Takahama:** Valeu,

**Natan Rodrigues De Oliveira:** valeu,

**Erika Miwa Takahama:** pessoal.

**Natan Rodrigues De Oliveira:** gente.

**Renato Filippelli:** Eu não

**Natan Rodrigues De Oliveira:** Fou.

**Renata Dias Batista:** Gente,

**Maicon Barbosa Fiuza:** Valeu,

  
  

### **A transcrição foi encerrada após 00:18:05**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr