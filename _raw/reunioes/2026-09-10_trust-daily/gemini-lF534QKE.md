# **ð Observações**  

 set. 10, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA5MTBUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1rRW_8ZNG6T0oMHiTOQW9WVlkxjPwh9fF9YnlF534QKE/edit?usp=drive_web&tab=t.bf4sdtktipws) 

  
  

### **Resumo**

Progresso em Document Trust e testes de modelos via validações e ajustes técnicos  
  
**Progresso no Document Trust**  
Alinhamento com Data Science permitiu reconhecer tipo de conta.  
  
**Análise de Crédito e Testes**  
Testes de homologação do novo modelo superaram o legado.  
  
**Avaliação de Ferramenta Pull Request**  
Teste com PR Babys do Arnes revelou necessidade de refinamento.

  
  

### **Decisões**

## **Alinhada**

  - **Adoção de documentação prévia à implementação** Ficou acordado que a equipe passará a documentar as demandas antes da implementação para evitar bloqueios e otimizar o fluxo de trabalho.

  
  

### **Próximas etapas**

  - \[Thiago Lobo da Silva\] Documentar alterações: Gerar a documentação completa sobre as alterações realizadas no Document Trust e na classificação de documentos.
  - \[Thiago Lobo da Silva\] Comunicar Finance Risk: Contatar a equipe de Finance Risk para habilitar a política de segurança necessária.
  - \[Thiago Lobo da Silva\] Validar com Crio: Realizar uma verificação dupla com a equipe do Crio sobre as implementações.
  - \[Luiz Morais\] Executar testes E2E: Realizar testes de ponta a ponta no sistema legado e no novo fluxo.
  - \[Luiz Morais\] Enviar evidências: Publicar as evidências dos testes realizados na thread do Source.
  - \[Luiz Morais\] Finalizar demanda: Encerrar a tarefa de implementação para permitir o deploy em produção.
  - \[Luiz Morais\] Monitorar rollout: Liberar 10 por cento do tráfego na segunda-feira e realizar o acompanhamento do novo fluxo.
  - \[Luiz Morais\] Testar PR Babys: Avaliar o desempenho da ferramenta PR Babys nos próximos dias.

  
  

### **Detalhes**

  - **Document Trust e Classificação de Documentos**: Thiago Lobo da Silva relatou o progresso no alinhamento com a equipe de Data Science, realizando alterações no Document Trust para contemplar a matriz de classificação e o tipo de documento, permitindo reconhecer o tipo de conta enviado. Thiago Lobo da Silva subiu dois pedidos de Pull Request, enviou um documento para o ambiente de Produção e está testando o Document Trust em ambiente de homologação (Stage). O problema da classificação do tipo de documento foi resolvido pelo lado da equipe, restando apenas solicitar à equipe de risco a associação de uma política. Além disso, Thiago Lobo da Silva está trabalhando na documentação dessas alterações, com entrega prevista para o mesmo dia ([00:05:37](https://docs.google.com/document/d/1rRW_8ZNG6T0oMHiTOQW9WVlkxjPwh9fF9YnlF534QKE/edit?ouid=108913238464406425154#heading=h.osksk5ja9gln)).
  - **Alinhamento de Políticas de Risco, Documentação Prévia e Revisões**: Thiago Lobo da Silva planeja se comunicar com o pessoal de risco financeiro para habilitar a política correspondente e realizar uma dupla verificação (double check) com a equipe do Crio, sem impedimentos técnicos. Luiz Morais comentou que ainda não produziu a documentação sobre canvas e avalia que nas próximas demandas será melhor documentar antes de implementar, otimizando o fluxo visto que atualmente há apenas uma pessoa por demanda para garantir velocidade e evitar bloqueios. Adicionalmente, Luiz Morais tratou de um drop, revisou um compêndio único, revisou o pedido de Pull Request de um bot e validou o endpoint de POST de política para biometria ([00:06:50](https://docs.google.com/document/d/1rRW_8ZNG6T0oMHiTOQW9WVlkxjPwh9fF9YnlF534QKE/edit?ouid=108913238464406425154#heading=h.ds8uive9tiv4)).
  - **Tratamento de Análise de Crédito e Testes A/B do Novo Modelo**: Luiz Morais atuou em uma demanda da analista de crédito de alto risco Júlia para casos específicos em que a consulta de serialização retornava vazia, enviando dois pedidos de Pull Request para o Creditas Live (onde roda a biblioteca de Graph) e para o backoffice (responsável por importar a biblioteca). Para a entrega do winner source, Luiz Morais rodou o novo modelo, abriu uma thread de flag para testes A/B comparando percentuais do legado com o novo modelo, enviou dois pedidos de Pull Request para facilitar a mesclagem e já realizou testes em ambiente de homologação (Stage), onde o novo modelo superou o legado. Para finalizar, Luiz Morais executará testes ponta a ponta (end-to-end) no legado e no novo modelo, enviará as evidências e deixará rodando em homologação hoje e amanhã, planejando iniciar o envio de 10% do tráfego a partir de segunda-feira para monitoramento, sem impedimentos ([00:08:59](https://docs.google.com/document/d/1rRW_8ZNG6T0oMHiTOQW9WVlkxjPwh9fF9YnlF534QKE/edit?ouid=108913238464406425154#heading=h.3e3t8ljro20n)).
  - **Avaliação de Ferramenta de Auxílio em Pull Requests**: Luiz Morais testou um pedido de Pull Request utilizando a ferramenta "PR Babys do Arnes", que utiliza Go. A ferramenta demorou bastante devido à falta de cobertura de testes, fazendo com que Luiz Morais interrompesse o processo e fornecesse um prompt direto para resolver o problema, o que acelerou o encerramento. Luiz Morais encontrou o system prompt da ferramenta no repositório e avaliou que, embora a intenção seja excelente, a ferramenta precisa de refinamento, pois consome muito tempo na execução ([00:10:55](https://docs.google.com/document/d/1rRW_8ZNG6T0oMHiTOQW9WVlkxjPwh9fF9YnlF534QKE/edit?ouid=108913238464406425154#heading=h.92mgshqtec9x)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=lYPBteFi8gLlualGcBmnDxIROBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 10, 2026

## **\[Trust\] Daily - Transcrição**

### **00:03:31**

  

**Luiz Morais:** E aí, Thagão? Bom dia.

**Thiago Lobo da Silva:** Bom dia, mano. Beleza,

**Luiz Morais:** Beleza.

**Thiago Lobo da Silva:** só tranquilidade. Aí sim, aí sim, aí sim.

**Luiz Morais:** Pira.

**Thiago Lobo da Silva:** Eu

**Luiz Morais:** Você viu a a manifestação dos robôs?

**Thiago Lobo da Silva:** vi, mano.

**Luiz Morais:** Loucura.

**Thiago Lobo da Silva:** Muito doido. Mano, só tô ansioso para ver, tá ligado? Tipo,

**Luiz Morais:** aqui no Brasil. Opa, aqui colocou aqui agora para

**Thiago Lobo da Silva:** é, ele não vai entrar.

**Luiz Morais:** entrar. na China. Na China alguns lugares já tava o futuro, um mundo diferente daqui, né, cara?

**Thiago Lobo da Silva:** Nossa,

**Luiz Morais:** Brasil a gente não vê quase nada.

**Thiago Lobo da Silva:** a China é doideira, mano. M.

**Luiz Morais:** A China tá tá avançando. Daqui a pouco ela passa os Estados Unidos. Descendo demais a China. Opa,

**Thiago Lobo da Silva:** Acho que vai ser só a gente mesmo, viu, mano?

  
  

### **00:05:37**

  

**Luiz Morais:** é bora tocando aqui.

**Thiago Lobo da Silva:** Bora,

**Luiz Morais:** Ontem eu comecei por mim.

**Thiago Lobo da Silva:** posso começar?

**Luiz Morais:** Bom, começar nesse sentido aqui.

**Thiago Lobo da Silva:** Boa. Eh, bom, sub, tô nesse de alinhar com DS, né? né? Eu tô fazendo algumas alterações de document trust ali para poder ter o classification matr, né? e também o type of document, que Ele pega, né, além de ser um, ele pega o tipo de conta, né, que você manda, ele reconhece o classification que você rega. Eh, subi os dois PS, um documento já foi para Prod, tô testando agora de trust em Stage, tá? Eh, mas aí tá funcionando tudo e classificando o type, né, lá no no documentar isso para DS. E basicamente donda acabou, né? Vai só pedir pro pessoal de risque ali associar uma política e tudo mais. E aí do nosso lado isso tá resolvido. Aí eu tô trabalhando também no em gerar documentação disso daí. Eu vou entregar hoje também e de tudo que foi feito, né? E no mais é isso.

  
  

### **00:06:50**

  

**Thiago Lobo da Silva:** Eh, aí eu vou me comunicar com o pessoal de fin Risc ali também para habilitar a mesma política e dar o double check ali com o pessoal do crio. Ã, e sem impedimentos. Acho que finalizando o teste aqui em stage já dá pra gente dar como do esse cara.

**Luiz Morais:** Boa, cara. Eu também ainda não fiz a documentação das novas da da questão do carvas delas e tudo spike.

**Thiago Lobo da Silva:** Não, pode crer.

**Luiz Morais:** Acho que vale na próxima a gente documentar antes de implementar até pros outros. Praticamente só tá cabendo uma pessoa por demanda, né? velocidade, per bloqueios e tudo.

**Thiago Lobo da Silva:** Uhum.

**Luiz Morais:** Acho que vai nos próximos a gente documentar antes. Ara já colocou, colocou aqui fez o tratamento do drop. Eu lembro que eu fiz a revisão do único compendio e parar o poli.

**Thiago Lobo da Silva:** Mhm.

**Luiz Morais:** Revisão de PR de bote nosso também é o end point de poste aqui de pollice para biometria.

**Thiago Lobo da Silva:** Não tô te ouvindo, viu, mano?

**Luiz Morais:** Oi. Alo. Hello.

**Thiago Lobo da Silva:** Boa. Agora sim.

  
  

### **00:08:59**

  

**Luiz Morais:** Opa, Thagão me escuta agora.

**Thiago Lobo da Silva:** Agora sim.

**Luiz Morais:** Boa. Ontem eu atuei numa trad de analista de auto de crédito de alto risc Júlia.

**Thiago Lobo da Silva:** Mhm.

**Luiz Morais:** Era uns casos bem específicos em que vinha um tipo de de fração lá, a consulta da mo de seralização e vinha vazio. Já mandei eh dois PRs para isso, pro Creditas Live, que é onde tá a do Graph e outro pro backoffice, que é onde importa a lib da do grafel. Eh, em benefit lead form. Ah, acho que você não entrou na de ontem. Então, a delinha entregue os feitos testes do Winner Source de rodar nosso MF novo neles, abrir uma tradução da Flag para fazer teste AB, eh, rodando um percentual com legado e um percentual com novo. É, já coloquei dois PRs para ficar fácil de fazer o o M, porque o PR tava um pouco grande. Ah, já estou testando em stage. No teste já consegui até bater o legado e no novo, abrindo e fechando a flag. Agora, para finalizar esses testes, vou só fazer um end to end de ponta a ponta no legado e no novo.

  
  

### **00:10:55**

  

**Luiz Morais:** Eh, e mandar essas evidências na trad do source. e já encerrar essa demanda pro deploy. Eu vou deixar ele mais hoje, amanhã em stage, rodando esteja aí e a partir de segunda-feira começar a mandar 10% e acompanhar. Pronto.

**Thiago Lobo da Silva:** Show de bola.

**Luiz Morais:** Da minha parte, da minha parte é isso. Sem sem pedimento, sem pais deles. Ontem,

**Thiago Lobo da Silva:** Zer manda bala.

**Luiz Morais:** massa, ontem eu testei aquele PR Babys do Arnes. Ã, ele foi uma proposta legal, ele basicamente ele usa o goal. Agora ele demorou bastante no PR que já tinha atuado e tinha só um faltava cobertura de teste e ele passou mais de 5 minutos S. olhando uma coisa, olhando outra. Aí eu interrompi ele e dei um prompt para ele olhar direto o problema e ele encerrou mais rápido.

**Thiago Lobo da Silva:** Угу.

**Luiz Morais:** Eu vou testar os próximos dias para ver aí. Acho que vale a gente ir testando, mandando mandando replindo. Já achei até o o system prompt do repositório desse comando lá. Qualquer coisa que eu nome po. Proposta legal, a intenção muito boa, mas acho que falta refinar um pouquinho lá. Ele tá gastando muito tempo, demora demais.

**Thiago Lobo da Silva:** Show de bola.

**Luiz Morais:** Valeu, Thagão. Mais alguma coisa ou não?

**Thiago Lobo da Silva:** Acho que é isso, mano.

**Luiz Morais:** Então, valeu. Até mais. Valeu, Pedro. Até mais.

**Thiago Lobo da Silva:** Tamos junto,

**Luiz Morais:** Ciao. Ciao.

**Thiago Lobo da Silva:** mano.

  
  

### **A transcrição foi encerrada após 00:12:56**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr