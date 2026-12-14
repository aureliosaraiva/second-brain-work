# **ð Observações**  

 jul. 23, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Mateus Alcova](mailto:mateus.alcova@creditas.com.br) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA3MjNUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1rE-LMWPSp4qKp8YLT1YwRpTY8cLd0zX2j94CNeDr_Ec/edit?usp=drive_web&tab=t.jxrlodwyyohj) 

  
  

### **Resumo**

Reunião de alinhamento técnico sobre implementação de renda mínima e revisão de sistemas legados  
  
**Implementação de renda mínima**  
Foram submetidos 5 Pull Requests para o backoffice. Decidiu-se manter o escopo atual para garantir liberação rápida antes de promover evoluções arquiteturais.  
  
**Descontinuação do sistema Cliio**  
O sistema Cliio foi considerado obsoleto e sem futuro. A equipe decidiu cessar investimentos e esforços de desenvolvimento na ferramenta.  
  
**Encerramento e migração**  
A reunião foi encerrada antecipadamente para migrar a discussão sobre a renda mínima para um fórum de alinhamento maior.

  
  

### **Próximas etapas**

  - \[Luiz Morais, Gustavo Akira Uekita, Henrique Luiz Sousa\] Participar Reunião: Discutir alinhamentos pendentes sobre o tema de renda mínima na sala aberta pelo Renan.

  
  

### **Detalhes**

  - **Início da reunião e espera por participantes**: Luiz Morais e Gustavo Akira Uekita iniciam a conversa aguardando a entrada de Henrique Luiz Sousa. Luiz Morais menciona que já se passaram seis minutos do horário previsto e que eles precisam dar continuidade à agenda ([00:01:34](https://docs.google.com/document/d/1rE-LMWPSp4qKp8YLT1YwRpTY8cLd0zX2j94CNeDr_Ec/edit?ouid=108913238464406425154#heading=h.6e0l2kvril5a)).
  - **Implementação de renda mínima no backoffice**: Luiz Morais informa que submeteu cinco Pull Requests (PRs) referentes à inclusão de renda mínima no backoffice ([00:01:34](https://docs.google.com/document/d/1rE-LMWPSp4qKp8YLT1YwRpTY8cLd0zX2j94CNeDr_Ec/edit?ouid=108913238464406425154#heading=h.6e0l2kvril5a)). Marcelinho e Felipell propuseram mover o cálculo para o sistema Price, mas Luiz Morais está analisando a viabilidade da mudança, dado que o Price possui apenas um dos quatro parâmetros necessários para o cálculo. Luiz Morais está avaliando se deve adicionar as dependências necessárias agora ou se é melhor prosseguir com a liberação atual e promover a evolução arquitetural em um PR futuro para garantir a liberação rápida da funcionalidade ([00:03:09](https://docs.google.com/document/d/1rE-LMWPSp4qKp8YLT1YwRpTY8cLd0zX2j94CNeDr_Ec/edit?ouid=108913238464406425154#heading=h.wkrculpku8um)).
  - **Revisão do sistema Cliio**: Luiz Morais menciona que está revisando o trabalho de Gustavo Akira Uekita no sistema Cliio. Ambos concordam que o sistema é antigo, não será mais utilizado e que não vale a pena investir esforços no contexto ([00:03:09](https://docs.google.com/document/d/1rE-LMWPSp4qKp8YLT1YwRpTY8cLd0zX2j94CNeDr_Ec/edit?ouid=108913238464406425154#heading=h.wkrculpku8um)). Gustavo Akira Uekita confirma que o pessoal da Serasa solicitou a migração, mas como a ferramenta não terá uso futuro, o foco no Cliio será descontinuado ([00:04:21](https://docs.google.com/document/d/1rE-LMWPSp4qKp8YLT1YwRpTY8cLd0zX2j94CNeDr_Ec/edit?ouid=108913238464406425154#heading=h.9minehlkhg19)).
  - **Status das tarefas e bloqueios**: Luiz Morais comenta que possui cards bloqueados, o que é intencional devido a mudanças de priorização conforme solicitações recebidas. Luiz Morais também menciona que o fluxo de auto apresenta problemas, embora a causa possa ser temporária ([00:04:21](https://docs.google.com/document/d/1rE-LMWPSp4qKp8YLT1YwRpTY8cLd0zX2j94CNeDr_Ec/edit?ouid=108913238464406425154#heading=h.9minehlkhg19)). Gustavo Akira Uekita observa que também possui bloqueios intencionais de priorização em suas tarefas ([00:05:28](https://docs.google.com/document/d/1rE-LMWPSp4qKp8YLT1YwRpTY8cLd0zX2j94CNeDr_Ec/edit?ouid=108913238464406425154#heading=h.knpk248wtpre)).
  - **Atualizações de tarefas de Gustavo Akira Uekita**: Gustavo Akira Uekita relata que está quase finalizando suas tarefas, tendo implementado a lógica de flags. Foram adicionadas duas novas tarefas ao épico: uma para a implementação de template ID dinâmico, baseado no tipo de produto e documento, e outra para verificar a emissão de eventos do vendor orchestration. Gustavo Akira Uekita confirma que já realizou testes em ambiente de stage, verificou a parte de vendor orchestration e deixou as evidências registradas nos respectivos PRs ([00:05:28](https://docs.google.com/document/d/1rE-LMWPSp4qKp8YLT1YwRpTY8cLd0zX2j94CNeDr_Ec/edit?ouid=108913238464406425154#heading=h.knpk248wtpre)). Além disso, Gustavo Akira Uekita informa que a tarefa de verificação de exemplos para o time de fraude foi concluída ([00:06:36](https://docs.google.com/document/d/1rE-LMWPSp4qKp8YLT1YwRpTY8cLd0zX2j94CNeDr_Ec/edit?ouid=108913238464406425154#heading=h.2v4ysdazpa9g)).
  - **Encerramento da reunião para alinhamento sobre renda mínima**: Henrique Luiz Sousa entra na reunião e informa que Renan abriu uma sala para discutir os temas relacionados à renda mínima. Henrique Luiz Sousa sugere que o grupo participe para fechar os alinhamentos necessários. Luiz Morais e Gustavo Akira Uekita concordam e encerram a conversa para migrar para a reunião indicada ([00:06:36](https://docs.google.com/document/d/1rE-LMWPSp4qKp8YLT1YwRpTY8cLd0zX2j94CNeDr_Ec/edit?ouid=108913238464406425154#heading=h.2v4ysdazpa9g)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=jCVJeFeHQJiBk8ciyj5LDxIROAIIigIgABgFCA&detailid=standard&screenshot=false&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 23, 2026

## **\[Trust\] Daily - Transcrição**

### **00:01:34**

  

**Luiz Morais:** Bom dia, Jaqueira, tudo

**Gustavo Akira Uekita:** Luis,

**Luiz Morais:** bem?

**Gustavo Akira Uekita:** beleza?

**Luiz Morais:** Pessoal vai entrar Henrique.

**Gustavo Akira Uekita:** É, ninguém falou nada.

**Luiz Morais:** Pera deixar um xizinho aqui. Não, foi do outro.

**Gustavo Akira Uekita:** Não, o Henrique Henrique tá aqui.

**Luiz Morais:** Henrique

**Gustavo Akira Uekita:** É, ele estaria busy agora, né? Estaria com outra reunião.

**Luiz Morais:** quase não fica

**Gustavo Akira Uekita:** É que se for ver pela pelo padrão, né? Nossa senhora.

**Luiz Morais:** esperar. Já passou os 5 minutos,

**Gustavo Akira Uekita:** Que que é?

**Luiz Morais:** né?

**Gustavo Akira Uekita:** O Thiago não falou nada. Thiago não falou nada por enquanto. Gu também não.

**Luiz Morais:** Já passou 6 minutos. entando aqui. A gente tá correndo. Qualquer coisa de entrar, a gente

**Gustavo Akira Uekita:** Uhum. Beleza,

**Luiz Morais:** Ã, seguir da esquerda paraa direita aqui. Eh, eu já mandei os cinco PRs dessa inclusão de renda mínima no

**Gustavo Akira Uekita:** Uhum.

  
  

### **00:03:09**

  

**Luiz Morais:** backoffice.

**Gustavo Akira Uekita:** Certo.

**Luiz Morais:** Marcelinho e Felipell

**Gustavo Akira Uekita:** Fip.

**Luiz Morais:** estão propondo mover o cálculo para Price. Eu estou analisando porque Price só tem um dos quatro parâmetros necessários

**Gustavo Akira Uekita:** Угуm.

**Luiz Morais:** para esse cálculo. Tô fazendo essa análise que ã seria viável fazer eh fazer isso agora, porque teria que adicionar dependências 10. ou se é melhor propor a gente subir dessa forma e fazer evolução, essa evolução aí, esse alinhamento arquitetural maior em próximo PR liberar logo essa renda mínima no Bec. Em resumo, é basicamente isso. Fora isso, acompanhando os PRs. Ah, revisei alguns, que você tá olhando do cliio lá, né? Como é um negócio bem antigo,

**Gustavo Akira Uekita:** Ah sim.

**Luiz Morais:** eu tô bem quase assistindo lá.

**Gustavo Akira Uekita:** Ah, não, fica tranquilo. Isso daí eu resolvo. Eu tô, eu já analiso,

**Luiz Morais:** Eh,

**Gustavo Akira Uekita:** já tenho com

**Luiz Morais:** tá morto também. Não adianta muito correr atrás desse contexto, né? Não tem perigo de voltar mais não,

  
  

### **00:04:21**

  

**Gustavo Akira Uekita:** Ah, não, não tem nem perigo. Tá,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** tá trust. Na verdade, o pessoal da da Serasa tava reclamando com a gente que a gente ainda tava usando. É o contrário. Pessoal tava falando pra gente, o Seras já tava reclamando que a gente não migrou ainda para outro negócio que a gente não vai nem usar, fica

**Luiz Morais:** Boa. Então,

**Gustavo Akira Uekita:** tranquilo.

**Luiz Morais:** não vou nem investir nesse aí, ó. Tem uns cards que estão em block.

**Gustavo Akira Uekita:** Do block.

**Luiz Morais:** Eu fui pausando um para pegar, priorizar outro, conforme o pessoal ia pedindo e por coincidência deu três, né? Eh, então, principalmente esses esses daqui de de stage, né? Se você alguém se liberar depois, se quiser puxar aí, fica tranquilo. Eu vou que libera porque o pessoal tá só joguei a único no fluxo do auto de novo e serada não tá funcionando estrela,

**Gustavo Akira Uekita:** Mhm.

**Luiz Morais:** né? pelo menos pode ter sido algo temporário desquen minhas partes são isso. Sem bloqueios na minha tesque deles também

**Gustavo Akira Uekita:** É, bloqueios,

  
  

### **00:05:28**

  

**Luiz Morais:** não é não na não na minha tesca que eu bloqueio

**Gustavo Akira Uekita:** na verdade tem, né? Mas é o é o é o

**Luiz Morais:** intencional né de priorização,

**Gustavo Akira Uekita:** bloquea. Beleza. Uhum.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** Eh, das minhas tarefas, eu já tô com basicamente um pé já em terminar elas. Eu já implementei toda a parte de flag, toda a parte de falta um, falta uma tarefa da certa que eu já eu adicionei hoje. Что? né? Eu adicionei duas novas tarefas nesse épico para uma para adicionar o template ID dinâmico, né, que agora o template ID é dinâmico por tipo de produto, tipo de documento. E também eu adicionei mais uma tarefa para eh verificar se tá sendo tudo corretinho a parte do de emissão de eventos do vendor orcestration,

**Luiz Morais:** Угу.

**Gustavo Akira Uekita:** já que a gente adicionou ele. Mas eu já fiz testes em stage, já tá verificando no orchestration lá, deixei os deixei as evidências no meu PF. Ã, na verdade o o Gabriel tinha colocado meu brand para stay em vez da dele.

  
  

### **00:06:36**

  

**Gustavo Akira Uekita:** Então eu já aproveitei, já testei e já falei assim: "Ah, tá bom, colocou a minha,

**Luiz Morais:** Já.

**Gustavo Akira Uekita:** já testa aqui já e já vamos". Já coloquei as evidências lá no PR, já tá tudo certinho. Eu também tô verificando a parte, eu já foi para don toda a questão lá de verificar novos exemplos pro time de fraude, etc, que já tá pronto. Então não precisa se preocupar com essas questão.

**Luiz Morais:** Valeu.

**Gustavo Akira Uekita:** É o time de Opa\!

**Luiz Morais:** Eh,

**Henrique Luiz Sousa:** E aí, gente?

**Gustavo Akira Uekita:** Aí

**Luiz Morais:** tudo bom,

**Henrique Luiz Sousa:** Eh, rapidão,

**Luiz Morais:** pessoal?

**Gustavo Akira Uekita:** Henrique.

**Henrique Luiz Sousa:** o Renan abriu uma sala pra gente falar sobre o aquela os temas da renda mínima.

**Luiz Morais:** É isso,

**Henrique Luiz Sousa:** Acho que vale a gente dar um dar um pulinho lá para fechar esses alinhamentos.

**Luiz Morais:** isso.

**Gustavo Akira Uekita:** Tá bom.

**Luiz Morais:** Já vou entrar agora aqui.

**Gustavo Akira Uekita:** Tá

**Luiz Morais:** Valeu, pessoal.

**Henrique Luiz Sousa:** Valeu,

**Luiz Morais:** Bom dia,

**Henrique Luiz Sousa:** gente.

**Gustavo Akira Uekita:** bom.

**Luiz Morais:** tá?

  
  

### **A transcrição foi encerrada após 00:07:40**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr