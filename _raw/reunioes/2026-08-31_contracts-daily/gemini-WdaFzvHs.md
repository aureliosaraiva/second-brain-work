# **ð Observações**  

 ago. 31, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA4MzFUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/19bEYYEDUPvwQnByyPEs8OotA0sg5Eq7HR91WdaFzvHs/edit?usp=drive_web&tab=t.lba1plcar9ge) 

  
  

### **Resumo**

Discussão sobre estruturação de eventos, status do projeto de crédito consignado e validação de orquestração em staging.  
  
**Estruturação de eventos SNS**  
Decidiu-se priorizar o reaproveitamento de eventos existentes para evitar redundância. A estrutura do evento será alinhada com os padrões de Creditas.  
  
**Status projeto consignado**  
O projeto de crédito consignado manteve taxa de conversão de 91%. Testes de contratos seguem dependentes da estabilização de plataformas.  
  
**Validações e desenvolvimento**  
A orquestração foi validada com sucesso no ambiente de staging e movida para concluída. Seguem ajustes em telas e avaliação da validade de tokens.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Definição de validade do token** A definição sobre a validade do token de 4 horas e a necessidade de implementar assinatura manual na tela permanece pendente de conclusão.

  

## **Alinhada**

  - **Validação de reuso de eventos** A equipe definiu que a prioridade é validar a possibilidade de reaproveitar eventos existentes antes de proceder com a criação de um novo evento específico.
  - **Adiantamento da reabilitação do RAM** A reabilitação do RAM será suspensa até que a análise de dados confirme se a questão da assinatura em tela é a causa da queda na conversão do consignado.

  
  

### **Próximas etapas**

  - \[Maicon Barbosa Fiuza\] Validar evento: Analisar se existe a necessidade de criar um novo evento SNS ou se algum existente pode ser reaproveitado.
  - \[Maicon Barbosa Fiuza\] Testar implementação: Executar testes da implementação de contrato e conta BSP no ambiente de staging.
  - \[Natan Rodrigues De Oliveira\] Analisar dados: Participar de reunião com Henrique Guimarães para revisar os dados de assinatura em tela e verificar eventuais problemas.
  - \[Natan Rodrigues De Oliveira\] Criar Pull Request: Submeter o Pull Request referente aos alertas no Datadog Monitor.
  - \[Renata Dias Batista\] Finalizar alterações: Implementar os ajustes solicitados na tela.
  - \[Natan Rodrigues De Oliveira\] Concluir testes: Finalizar os testes de consignado assim que as instabilidades das plataformas forem resolvidas.

  
  

### **Detalhes**

  - **Avaliação de Evento para SNS**: Maicon Barbosa Fiuza e Renato Filippelli discutiram a necessidade de criar um novo evento para o SNS, ponderando se seria possível reaproveitar um evento existente para evitar redundância. Maicon Barbosa Fiuza observou que o evento antigo enviava o contrato completo, enquanto a nova necessidade envolveria apenas o envio do status e da CCB. Eles concordaram que a criação de um novo evento deve ser evitada se for possível utilizar ou incrementar um já existente, para não poluir o domínio com eventos genéricos. Maicon Barbosa Fiuza comprometeu-se a verificar se é possível reaproveitar algum evento antes de avançar com a criação de um novo ([00:00:06](https://docs.google.com/document/d/19bEYYEDUPvwQnByyPEs8OotA0sg5Eq7HR91WdaFzvHs/edit?ouid=108913238464406425154#heading=h.a456lcwxa0en)).
  - **Testes de Contrato de Consignado**: Natan Rodrigues De Oliveira informou que está processando os testes do contrato de consignado. O progresso depende da estabilização das plataformas, e os testes serão completados assim que essas instabilidades forem resolvidas ([00:03:43](https://docs.google.com/document/d/19bEYYEDUPvwQnByyPEs8OotA0sg5Eq7HR91WdaFzvHs/edit?ouid=108913238464406425154#heading=h.33qwl1c6y2d4)).
  - **Code Review e Estruturação de Eventos**: Maicon Barbosa Fiuza atualizou o status das revisões de código, incluindo as partes de "contract finish" e "activate", além de um pedido de revisão pendente com o time do "banquinho". Em relação ao evento do SNS, Maicon Barbosa Fiuza mencionou que, seguindo o feedback de Renato Filippelli, a intenção é alinhar a estrutura do evento com a Creditas em vez da SCD. Maicon Barbosa Fiuza planeja validar a possibilidade de reaproveitamento de eventos antes de finalizar a implementação no "contract" e no "BSP account", cujos rascunhos já estão em andamento ([00:09:00](https://docs.google.com/document/d/19bEYYEDUPvwQnByyPEs8OotA0sg5Eq7HR91WdaFzvHs/edit?ouid=108913238464406425154#heading=h.i4xk9dcbt4l3)).
  - **Status do Projeto de Crédito Consignado**: Natan Rodrigues De Oliveira apresentou dados sobre o projeto de crédito consignado, relatando que, na sexta-feira, a taxa de conversão atingiu 91%, mantendo-se dentro do intervalo observado antes das mudanças recentes. Natan Rodrigues De Oliveira realizará uma reunião com Henrique Guimarães, da área de Business Analytics, para analisar dados específicos do dia e verificar se a assinatura em tela é um problema. Paralelamente, Natan Rodrigues De Oliveira está consultando Gabriel Júnior, da equipe de Components, sobre a busca do "score" na "decision", que impacta a originação em aproximadamente 5%. A estratégia atual é investigar esses dados antes de considerar a reabilitação do RAM para o fluxo de "leitad", visando evitar aumentos desnecessários de custo ([00:10:24](https://docs.google.com/document/d/19bEYYEDUPvwQnByyPEs8OotA0sg5Eq7HR91WdaFzvHs/edit?ouid=108913238464406425154#heading=h.juk548ky7bf5)).
  - **Monitoramento via Datadog**: Natan Rodrigues De Oliveira está desenvolvendo uma tarefa para implementar alertas no repositório utilizando o Datadog Monitor. A previsão é que o pull request (PR) seja aberto ainda hoje ([00:12:45](https://docs.google.com/document/d/19bEYYEDUPvwQnByyPEs8OotA0sg5Eq7HR91WdaFzvHs/edit?ouid=108913238464406425154#heading=h.owkdul4h2b1x)).
  - **Validade do Token de SMS**: Renata Dias Batista abordou a questão do token de SMS, que possui uma validade de 4 horas, o que impede o envio de um segundo token durante esse período. A equipe ainda não definiu se implementará a assinatura manual na tela ou se manterá o sistema atual de tokens ([00:12:45](https://docs.google.com/document/d/19bEYYEDUPvwQnByyPEs8OotA0sg5Eq7HR91WdaFzvHs/edit?ouid=108913238464406425154#heading=h.owkdul4h2b1x)).
  - **Desenvolvimento de Telas**: Renata Dias Batista forneceu uma atualização sobre o progresso das telas, mencionando que tanto Renata Dias Batista quanto Natan Rodrigues De Oliveira estão testando fluxos diferentes. Ajustes adicionais estão sendo implementados na tela com base nas solicitações recentes ([00:13:51](https://docs.google.com/document/d/19bEYYEDUPvwQnByyPEs8OotA0sg5Eq7HR91WdaFzvHs/edit?ouid=108913238464406425154#heading=h.g4hbaf7yrjv7)).
  - **Orquestração e Validação em Staging**: Renato Filippelli informou que o trabalho desenvolvido pelo time de orquestração foi enviado e validado com sucesso no ambiente de staging. A tarefa foi movida para "Done", e Renato Filippelli comunicou que avisará o time caso surja qualquer necessidade de ajuste ([00:13:51](https://docs.google.com/document/d/19bEYYEDUPvwQnByyPEs8OotA0sg5Eq7HR91WdaFzvHs/edit?ouid=108913238464406425154#heading=h.g4hbaf7yrjv7)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=a9XuCQcdiKbWz51CSomIDxISOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 31, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:00:06**

  

**Renato Filippelli:** Так.

**Maicon Barbosa Fiuza:** E aí, Renato? Bom dia. Beleza,

**Renato Filippelli:** Beleza,

**Maicon Barbosa Fiuza:** mano?

**Renato Filippelli:** mano. Eh, acho que não vale a pena não.

**Maicon Barbosa Fiuza:** Você acha que já vale a pena criar com um nome novo lá?

**Renato Filippelli:** Uhum.

**Maicon Barbosa Fiuza:** Eu acho que eu vou botar lá, mano. Já.

**Renato Filippelli:** Senão a gente vai precisar criar de novo, pedir acesso. Mas eu acho que tem um Oxe,

**Maicon Barbosa Fiuza:** Uhum.

**Renato Filippelli:** deixa aqui Arming Language, sei lá. Eh, esse evento não existe hoje? Acho que ele já existe, não

**Maicon Barbosa Fiuza:** Não é que o nome é parecido.

**Renato Filippelli:** existe.

**Maicon Barbosa Fiuza:** Esse daí não. Só tem por SNS.

**Renato Filippelli:** Quantos que o status change?

**Maicon Barbosa Fiuza:** Eu

**Renato Filippelli:** Mas e não daria para usar o que a gente tem hoje?

**Maicon Barbosa Fiuza:** vou dar uma olhada, mas eu acho que não. Deixa eu ver.

  
  

### **00:02:53**

  

**Natan Rodrigues De Oliveira:** E aí, gente?

**Maicon Barbosa Fiuza:** E aí, Natan?

**Natan Rodrigues De Oliveira:** Bom dia,

**Maicon Barbosa Fiuza:** Bom

**Renato Filippelli:** Yeah.

**Maicon Barbosa Fiuza:** dia.

**Renato Filippelli:** Porque o nome é bem parecido, cara. Tá, para mim são dois eventos fazendo a mesma coisa, olhando o nome,

**Maicon Barbosa Fiuza:** Uhum.

**Renato Filippelli:** mais nada eu vi.

**Maicon Barbosa Fiuza:** Esse antes ele mandava o contrato todo, né? Eu falei:

**Renato Filippelli:** Tá.

**Maicon Barbosa Fiuza:** "Ah, acho que é muita coisa tu ficar mandando contrato também". Aí esse novo, né? Teoricamente seria só para mandar o status que tava o novo que foi e o a CCB ali, né?

**Natan Rodrigues De Oliveira:** Так.

**Maicon Barbosa Fiuza:** Aí a gente buscaria lá no BSP account em contra de esperar CCB ali, né, que eles parece que eles precisam do contrato todo

**Renato Filippelli:** Tá,

**Maicon Barbosa Fiuza:** lá.

**Renato Filippelli:** entendi.

**Maicon Barbosa Fiuza:** Aí eu vou dar uma olhada no outro lá que eu não sei se o outro tem a CCB, se tiver e teoricamente, né, tem um status

  
  

### **00:03:43**

  

**Renato Filippelli:** É, se se der para faltar campo,

**Maicon Barbosa Fiuza:** novo.

**Renato Filippelli:** incrementar, talvez. Mas assim, tem que ser domínio claro, né?

**Maicon Barbosa Fiuza:** Uhum.

**Renato Filippelli:** Se a gente começar a poluir, não faz sentido. E talvez esse evento tá muito genérico pro propósito que ele faz hoje. Esse que você tá criando talvez ser mais específico,

**Maicon Barbosa Fiuza:** Uhum.

**Renato Filippelli:** se for necessário criar

**Maicon Barbosa Fiuza:** Não,

**Renato Filippelli:** parte.

**Maicon Barbosa Fiuza:** boa. Ah,

**Renato Filippelli:** Угуm.

**Maicon Barbosa Fiuza:** acho que vai ser massa também ali já deixar ele pronto já quando for migrar ali, né? Ele mesmo não vai precisar mexer, mas então é vai é facilitar mesmo.

**Natan Rodrigues De Oliveira:** Ja.

**Renato Filippelli:** Oui tá fora. Kinda. Não entrou. M.

**Natan Rodrigues De Oliveira:** Ô re, eu tô passando o seu contrato de consignado aqui, tá? Só tô esperando a as instabilidades das plataformas se resolverem, aí eu completo o teste.

**Renata Dias Batista:** Угуm.

**Natan Rodrigues De Oliveira:** Beleza?

  
  

### **00:09:00**

  

**Henrique Luiz Sousa:** E aí, pessoal, bom dia.

**Maicon Barbosa Fiuza:** Bom

**Henrique Luiz Sousa:** Ja.

**Renata Dias Batista:** Bom dia,

**Maicon Barbosa Fiuza:** dia.

**Renato Filippelli:** Yeah.

**Maicon Barbosa Fiuza:** Boa. Vou compartilhar aqui então. Vou gritar

**Natan Rodrigues De Oliveira:** Manda aí, manda aí.

**Maicon Barbosa Fiuza:** também. Boa, boa. Tem um code review. Esse é da primeira parte ali do contract finish e do activate. Eu vi que o Natan deixou uns comentários ali na sexta, eu respondi. Depois puder mais dar mais uma olhadita lá, Natã. Aí tem um do banquinho também que eu mandei lá pro time do banquinho. Vou dar uma olhada para ver se eles já revesaram, senão vou pedir novamente. Aí tem esse último aqui que é do que é o SNS, que é para ir para cá ficar também. Aí eu abri agora os abros. Aí o Renato até deixou um comentário lá que talvez faça mais sentido a gente já criar com a ideia da estrutura nova, né, na dentro da Creditas, não da SCD.

  
  

### **00:10:24**

  

**Maicon Barbosa Fiuza:** Aí eu vou fazer essa alteração e primeiro vou validar ali se dá para reaproveitar algum evento que a gente já tem, né, ou realmente a necessidade deste deste novo. Aí tirando isso a parte da implementação em si, né, tanto no contrat quanto no BSP account também já tá em draft ali já. Aí liberando esse do evento, eu já puxo para testar esse cara aí em stagion. Vou para o Natan. Eita, de coisa, hein? Pode pular esse daqui, né,

**Natan Rodrigues De Oliveira:** Pode não tem card não.

**Maicon Barbosa Fiuza:** mano?

**Natan Rodrigues De Oliveira:** Esse aí também consignado. Gente, seguinte, eh, consignado ainda, tá? Eu ainda tô acompanhando, tá? Na sexta-feira eu deixei habilitado e eu vi agora no quicksite que a gente ficou com 91% de conversão, que tava mais ou menos dentro ali eh do range antes mesmo de subir essa essa essa nova mudança ali para conseguir nada. Eh, aí hoje eu já habilitei hoje assim que eu entrei, né, por volta das 9. Eh, vou deixar hoje o dia todo também.

  
  

### **00:11:37**

  

**Natan Rodrigues De Oliveira:** E aí, um pouco mais tarde eu vou ter uma reunião com Henrique Guimarães, que é do de Business Analytics, para ele me mostrar os dados de intrad mesmo, um pouco mais específicos, pra gente ver eh se realmente é um problema ou não a questão da assinatura em tela. Eh, em paralelo, eu tô vendo também com o Gabriel Júnior lá de Components, porque ele comentou que a questão do score,

**Renato Filippelli:** Yeah.

**Natan Rodrigues De Oliveira:** né, a busca do score lá em decision tava impactando a originação de consignado em aproximadamente 5%, e foi justamente a diferença das médias que a gente viu aí ao subir a assinatura em tela. Então eu vou pegar todos esses dados aí eh e ver se realmente é um problema ou não a questão da assinatura em tela. Se for um problema, aí sim eu falo com o Renato pra gente ver de reabilitar o RAM lá pra lá pro leitad formado, tá? Pra gente pegar alguns casos e realmente ver ali a experiência do cliente. Então,

**Henrique Luiz Sousa:** Что?

**Natan Rodrigues De Oliveira:** antes da gente habilitar o RAM para ver essa questão de custos aí, né, que aumenta o custo, a gente pelo menos identifica se é um problema ou não. Beleza? Essa é a estratégia que eu tô seguindo por agora.

  
  

### **00:12:45**

  

**Natan Rodrigues De Oliveira:** Indo ali pro épico de baixo. Eh, beleza. Eu só tô eu tô atacando em paralelo aquele card ali, tá? Pra gente colocar os alertas no próprio repositório via data do Dog Monitor. Eh, eu acho que eu abro o PR para vocês ainda hoje, beleza?

**Maicon Barbosa Fiuza:** Boa.

**Natan Rodrigues De Oliveira:** É isso.

**Maicon Barbosa Fiuza:** Isso daqui é o Sete, né?

**Natan Rodrigues De Oliveira:** É. Ah, boa, boa. Amanhã eu falo, Amanhã eu desligo tudo, tá?

**Maicon Barbosa Fiuza:** Beleza.

**Natan Rodrigues De Oliveira:** Fechou. M.

**Maicon Barbosa Fiuza:** Deixar para Renata. Agora tem dois cards aqui com a R.

**Renata Dias Batista:** Ahã. Esse dia está o token. Eh, a gente não chegou ali a a uma conclusão ainda. Então, o token tem validade de 4 horas quando a gente manda o primeiro SMS. O segundo token não vai porque ele ainda tá no tempo ali de de validade, né? Então, esse aí eh andaram olhando para ver o que que era, se a gente colocava a assinatura lá eh manual na tela ou não, mas ainda não foi definido.

  
  

### **00:13:51**

  

**Renata Dias Batista:** Eh, e o de baixo eh eu montei a tela, o Natan tá testando um fluxo, eu tô testando outro e aca acabou de me mandar aqui algumas coisinhas pra gente poder alterar de novo na tela. Então, tô finalizando isso aí.

**Maicon Barbosa Fiuza:** Deixar vale. Deixa, viu? Ah, com o Renato. Acho que ele subiu, né, Renato? Cara

**Renato Filippelli:** Isso. A gente subiu e validamos em stage ali.

**Maicon Barbosa Fiuza:** aqui.

**Renato Filippelli:** O o Gustavo puxou do time de de orquestração. A princípio nenhum ajuste mais aí eu mve pra don, mas surgindo alguma coisa, eu aviso vocês.

**Maicon Barbosa Fiuza:** Demais aqui. Tá fgado de quadro.

**Renato Filippelli:** Isso.

**Maicon Barbosa Fiuza:** Isso, gente. Uma furadeira bem agora em cima da minha cabeça aqui.

**Natan Rodrigues De Oliveira:** Pós deles ou hoje não temos?

**Henrique Luiz Sousa:** minha parte não, não.

**Natan Rodrigues De Oliveira:** Fechou. Bom monstro, gente.

**Henrique Luiz Sousa:** Boa,

**Renata Dias Batista:** Vai lent

**Henrique Luiz Sousa:** valeu, gente. Boa semana. M.

**Maicon Barbosa Fiuza:** Gente,

**Renato Filippelli:** Ч. M. desligar trabalho. Так.

  
  

### **A transcrição foi encerrada após 00:19:32**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr