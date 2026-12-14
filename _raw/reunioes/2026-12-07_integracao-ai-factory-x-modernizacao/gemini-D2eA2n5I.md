# **ð Observações**  

 dez. 7, 2026

## **Integração AI Factory x Modernização**

convidado [Henrique Hideki](mailto:henrique.hideki@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Beatriz Sanches Da Silva](mailto:beatriz.sanches@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Isabella Sakis](mailto:isabella.sakis@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Yasmin Alves](mailto:yasmin.alves@creditas.com.br) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [Maria Moreira](mailto:maria.moreira@creditas.com.br) [Mateus Malvar](mailto:mateus.malvar@creditas.com) [Yara Sampaio](mailto:yara.braga@creditas.com) [Larissa Castioni](mailto:larissa.castioni@creditas.com) [David Alves Pereira](mailto:david.pereira@creditas.com) [Rodolfo Ferreira De Lima](mailto:rodolfo.lima@creditas.com) [Willian De Oliveira Goncalves](mailto:willian.goncalves@creditas.com) [~~Guilherme Dekker~~](mailto:guilherme.dekker@creditas.com.br) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Victor Hugo Moreira De Souza~~](mailto:victor.souza@creditas.com)

Anexos [Integração AI Factory x Modernização](https://calendar.google.com/calendar/event?eid=MWV2MGE3c2N0ZHBkZGoxanVyMW04bHFqYWpfMjAyNjEyMDdUMTcwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/12lLOJspaCG8mzoPlbYTL9HFmKwdLD0AsH7LD2eA2n5I/edit?usp=drive_web&tab=t.d6kdyn9h8mhd) 

  
  

### **Resumo**

Planejamento de rollout abordou integrações de relatórios e atualizações de API, com foco na estabilidade para o primeiro trimestre.  
  
**Rollout de vistoria e IA**  
Planejamento inicial definiu o tratamento de avarias e o transbordo assistido durante a fase shadow. IA gerará outputs para facilitar análises futuras sem retrabalho.  
  
**Integração e versão AutoVist**  
Migração para nova API trará recursos aprimorados e facilidade na solicitação de fotos. Subida do sistema foi agendada para o dia 18 após ajustes.  
  
**Planejamento do primeiro trimestre**  
Fluxo de renda foi finalizado prevendo auditorias conjuntas e prioridade na manutenção dos serviços. Análise documental apresentou menor complexidade por usar fontes terceirizadas.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Postergação da migração para Autobist versão 2** A adoção da versão 2 da API Autobist para captação de fotos foi postergada para futura avaliação de necessidade.

  

## **Alinhada**

  - **Transbordo transparente na fase de shadow** Ficou alinhado que o transbordo no rollout de vistoria funcionará de forma transparente durante a fase de shadow.
  - **Lançamento inicial da versão 0% para renda** O fluxo de renda terá sua primeira versão lançada a 0% para validar o retorno correto de agentes e fontes de dados.

  
  

### **Próximas etapas**

  - \[Tatiana Nogueira\] Integrar PDF Analise: Investigar como funciona a integração do PDF de análise para permitir o preenchimento automático na plataforma operacional.
  - \[The group\] Analisar fotos vistorias: Analisar as fotos das vistorias da última semana para verificar a disponibilidade de imagens e necessidade de novas implementações.
  - \[The group\] Alinhar infraestrutura: Realizar o alinhamento com os times sobre a infraestrutura técnica e o cronograma de implementação.
  - \[Tatiana Nogueira\] Ajustar parametros: Ajustar os parâmetros de renda para garantir a padronização entre produtos.

  
  

### **Detalhes**

**Planejamento para o Rollout de Vistoria**: Tatiana Nogueira iniciou o planejamento para o rollout de vistoria, que se encontra atualmente na fase shadow. O fluxo estabelecido prevê tratar avarias e, caso ocorram avarias graves, realizar o transbordo para um analista ou consultor no formato de decisão assistida. Tatiana Nogueira destacou a necessidade de gerar um output facilitador por parte da inteligência artificial para que a análise posterior não precise ser feita do zero ([00:01:21](https://docs.google.com/document/d/12lLOJspaCG8mzoPlbYTL9HFmKwdLD0AsH7LD2eA2n5I/edit?ouid=108913238464406425154#heading=h.dqurx9pcvtfl)). Ficou acordado que o transbordo será executado de forma transparente durante o período de shadow, com posterior alinhamento junto aos times envolvidos ([00:01:48](https://docs.google.com/document/d/12lLOJspaCG8mzoPlbYTL9HFmKwdLD0AsH7LD2eA2n5I/edit?ouid=108913238464406425154#heading=h.aiongemkkooj)).

-----

**Integração de Relatórios e Documentação de Vistoria**: Tatiana Nogueira conversou com Rodolfo sobre a integração do relatório de análise gerado pelo sistema de decisão, anexado em formato PDF na plataforma ([00:02:12](https://docs.google.com/document/d/12lLOJspaCG8mzoPlbYTL9HFmKwdLD0AsH7LD2eA2n5I/edit?ouid=108913238464406425154#heading=h.d1rt4dyyw1sm)). Houve debate sobre o nível de acoplamento dessa solução após a recente migração da plataforma Alexandria para o sistema Decis ([00:02:49](https://docs.google.com/document/d/12lLOJspaCG8mzoPlbYTL9HFmKwdLD0AsH7LD2eA2n5I/edit?ouid=108913238464406425154#heading=h.wl9fuoczcl0j)). Tatiana Nogueira pontuou que áreas como biometria e documentoscopia não geram esse PDF atualmente, exigindo verificação técnica com o sistema Decis ([00:03:12](https://docs.google.com/document/d/12lLOJspaCG8mzoPlbYTL9HFmKwdLD0AsH7LD2eA2n5I/edit?ouid=108913238464406425154#heading=h.u96ukxdy2hxz)). Adicionalmente, o fluxo possui áudio completo que pode ser convertido em PDF para envio automático ao portal de operações e ao sistema Decis ([00:03:42](https://docs.google.com/document/d/12lLOJspaCG8mzoPlbYTL9HFmKwdLD0AsH7LD2eA2n5I/edit?ouid=108913238464406425154#heading=h.o7tggbfyzmwd)).

-----

**Versão da API do AutoVist e Uso do Car Big Data**: Tatiana Nogueira apontou que a nova versão do AutoVist utiliza uma versão antiga da API do AutoVist, gerando restrições em fluxos de pendência e direcionamento para consultores ([00:04:20](https://docs.google.com/document/d/12lLOJspaCG8mzoPlbYTL9HFmKwdLD0AsH7LD2eA2n5I/edit?ouid=108913238464406425154#heading=h.qdq2kte89t6m)). A migração futura para a versão V2 trará recursos aprimorados e facilidade na solicitação de fotos como alavanca de melhoria de software ([00:05:18](https://docs.google.com/document/d/12lLOJspaCG8mzoPlbYTL9HFmKwdLD0AsH7LD2eA2n5I/edit?ouid=108913238464406425154#heading=h.awze12rwn0w0)). Foi discutido o uso do Car Big Data para suprir a ausência de imagens de clientes, visto que o Car Big Data fornece até cinco fotos, enquanto a política exige fotos específicas como frente, dois lados e traseira ([00:06:14](https://docs.google.com/document/d/12lLOJspaCG8mzoPlbYTL9HFmKwdLD0AsH7LD2eA2n5I/edit?ouid=108913238464406425154#heading=h.af28menmzj9m)). Após problemas de lentidão no AutoVist e alinhamentos de infraestrutura com a equipe de escalation, a subida está agendada para o dia 18 ([00:08:37](https://docs.google.com/document/d/12lLOJspaCG8mzoPlbYTL9HFmKwdLD0AsH7LD2eA2n5I/edit?ouid=108913238464406425154#heading=h.kvq60t8qrts4)).

-----

**Planejamento de Renda e Cronograma para o Primeiro Trimestre**: Tatiana Nogueira informou que o fluxo de residência está em fase de aprovação e direcionamento para a mesa. O kickoff, o planejamento e o desenho estrutural do fluxo de renda foram finalizados, prevendo a subida da primeira versão a 0% após a vistoria e a execução de auditorias conjuntas com os consultores ([00:09:38](https://docs.google.com/document/d/12lLOJspaCG8mzoPlbYTL9HFmKwdLD0AsH7LD2eA2n5I/edit?ouid=108913238464406425154#heading=h.9u8sp2s35ghn)). Para o primeiro trimestre, a prioridade principal é manter todos os serviços em funcionamento, sendo renda o pioneiro, seguido por discussões sobre formalização em conjunto com Maria ([00:10:58](https://docs.google.com/document/d/12lLOJspaCG8mzoPlbYTL9HFmKwdLD0AsH7LD2eA2n5I/edit?ouid=108913238464406425154#heading=h.8fkkvs3l5ao4)).

-----

**Infraestrutura Técnica, Escopo de Crédito e Formalização**: Tatiana Nogueira ressaltou que a organização da operação exigiu ofuscar dados e estruturar a infraestrutura técnica para absorver o Data Graph ([00:11:28](https://docs.google.com/document/d/12lLOJspaCG8mzoPlbYTL9HFmKwdLD0AsH7LD2eA2n5I/edit?ouid=108913238464406425154#heading=h.j4riif8azqur)). Após a consolidação de renda e residência, o escopo restante abrange crédito e auto, avaliando a necessidade de reaplicar serviços de biometria e documentos ([00:12:31](https://docs.google.com/document/d/12lLOJspaCG8mzoPlbYTL9HFmKwdLD0AsH7LD2eA2n5I/edit?ouid=108913238464406425154#heading=h.6ssw6m6e0dlg)). Tatiana Nogueira indicou que a renda pode transacionar para home antes da formalização e que o processo deve ser padronizado entre produtos, apesar de existirem parâmetros específicos por produto ([00:13:07](https://docs.google.com/document/d/12lLOJspaCG8mzoPlbYTL9HFmKwdLD0AsH7LD2eA2n5I/edit?ouid=108913238464406425154#heading=h.r1k179hf4olv)). Foram levantadas considerações sobre a vistoria de home terceirizada e a análise de relatórios, mencionando a possibilidade de utilização de CFTV ([00:14:01](https://docs.google.com/document/d/12lLOJspaCG8mzoPlbYTL9HFmKwdLD0AsH7LD2eA2n5I/edit?ouid=108913238464406425154#heading=h.z6vj2xqnw4yi)).

-----

**Análise de Documentos, Vistoria de Renda e Validação de Etapas**: Tatiana Nogueira avaliou que a vistoria de renda apresenta menor complexidade por se basear em documentos fornecidos por terceiros contratados, reduzindo riscos de fraudes, embora possam ocorrer desafios na análise jurídica em razão do volume de documentação e de dependentes ([00:14:42](https://docs.google.com/document/d/12lLOJspaCG8mzoPlbYTL9HFmKwdLD0AsH7LD2eA2n5I/edit?ouid=108913238464406425154#heading=h.i18gpietczyp)). Tatiana Nogueira mencionou a utilização de uma fonte da verdade para validar os passos e a realização de verificações de consistência ([00:16:34](https://docs.google.com/document/d/12lLOJspaCG8mzoPlbYTL9HFmKwdLD0AsH7LD2eA2n5I/edit?ouid=108913238464406425154#heading=h.6ovxiyuebqtt)). Por fim, foram discutidas a automação de planilhas e a utilização do coletor desenvolvido por Renato ([00:17:10](https://docs.google.com/document/d/12lLOJspaCG8mzoPlbYTL9HFmKwdLD0AsH7LD2eA2n5I/edit?ouid=108913238464406425154#heading=h.4irfto2qdato)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=bq-9mRa3_3gO5H4zLvd1DxIROAIIigIgABgBCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 dez. 7, 2026

## **Integração AI Factory x Modernização - Transcrição**

### **00:00:00**

  

**Tatiana Nogueira:** a gente vai começar o planejamento para fazer o rollout de vistoria. A gente tá em shadow agora a gente tem eh algumas atualizações que nós vamos puxar e na sequência já olhar para fazer as aprovações. Ver se internet. Ah, e aí então no cronograma, o que que a gente vai fazer? a gente vai puxar a partir de avarias, eh, que aí é solucionar, né, quando tem avaria e quando não tem, eh, para transir jogar para transbord se tiver avarias graves e tudo mais, e na sequência já, eh, tentar subir a vistoria para conseguir provar.

  
  

### **00:00:47**

  

**Tatiana Nogueira:** E aí a gente precisaria fazer mais ou menos o mesmo alinhamento que a gente fez com renda, não, endereço, endereço. Mas me tira uma dúvida. Quando você transbordar, vai transbordar para um analista, consultor. É isso. Isso. Tá alinhado com alguém de lá dos times. Vocês puxar ele é transparente, tá?

  
  

### **00:01:06**

  

**Tatiana Nogueira:** Só diminuir, então. Mas ele já tem. Ah, tá bom. Vai subir como uma decisão assistida. É a que tem hoje até, na verdade, né? O fluxo atual. Fluxo atual tá tendo uma camada anterior que pode decidir automaticamente. É, não, mas aqui eu acho que muda um pouco, né?

  
  

### **00:01:21**

  

**Tatiana Nogueira:** Hoje quando sobe pro analista, ele tem que fazer do zero. Eh, quando subi da da IA, a IA já fez uma análise, né? Fez primeiro rolar en essa primeira análise não sobe pro pro analista. Vocês vão gerar algum output facilitar o output que pode facilitar. É, isso seria legal. É, a gente vai ter sim, inclusive e a partir da decisão, né?

  
  

### **00:01:48**

  

**Tatiana Nogueira:** Por isso que ele toma dá o transporte, coloca lá motivo, ah, meu transbordo, eh, joguei com o transbordo por isso, por exemplo. É, depois só tem que alinhar lá com os times, né, como que vai funcionar. Nem seja interessante utilizar isso no início. Isso é perder do shadow, né, eu diria que é simplesmente transporta transparente por hora e aí depois que a gente aprender um pouco mais a gente fala.

  
  

### **00:02:12**

  

**Tatiana Nogueira:** Sim, justo. Mas eh é meio que já pensando em aprovado, né, sério, né? Muito bem che ah já já entendi. Já já participa. Então tava comentando com Rodolfo disso, né? Porque assim a análise lá ela já tem o sentido cri tipo cri falar cribo, mas na verdade é decision, né? Decis des o des anexa.

  
  

### **00:02:31**

  

**Tatiana Nogueira:** Eu acho que aquele PDF lá que é anexado lá é o des que intermedia isso, né? Que sobe lá na plataforma em documents o desmedia isso daí. uma historia. Os documentos que você roda no desexo do cripto anexo fal anexo do crio. É, é, vai ficar com PDF do cripo, mas é o PDF com relatório da análise.

  
  

### **00:02:49**

  

**Tatiana Nogueira:** Eh, da análise, né? Eu acho que daria para plugar nisso daí e aí já sa já aparece na plataforma automólica. Sucesso. Seria legal. Eu não sei se isso tá muito acoplado hoje, porque esse documento a gente a gente pegava do Alexandria, isso foi recentemente em migrado na plataforma do Alexandria para ir pro 10. Eu não sei o quanto está amarrado ali com crio essa solução, tá?

  
  

### **00:03:12**

  

**Tatiana Nogueira:** Tanto que hoje a gente não tem esse PDF quando vem de trust. As partes de biometria, documentoscopia não gera esse PDF. Passa nem por decis até passa, mas não tem PDF porque não passa todo o crime em si nessa parte. Talvez seja um 10, por exemplo, para fazer essa essa perninha. É, a gente pode, eu vou pingar, vou deixar isso como de entender como que isso funciona, que aí meio que já ganha a documentação lá dentro.

  
  

### **00:03:42**

  

**Tatiana Nogueira:** Entra pronto. É. E o nosso a gente não tem um PDF hoje, né? Mas a gente já tem um áudio completo que aí é só fazer o PDF que é subir lá no portal de operações e aí sobe indecí automaticamente. Aí só tem que ver o tamanho do PDF não vai dar problema. Mas aí como a gente vai criar maior que acho que a gente tá com problema do dossier nosso pequenin Mas acho que a o política de contrato já é gigantesca já a de ser também é que ali você o PDF com características próprias não um

  
  

### **00:04:20**

  

**Tatiana Nogueira:** PDF de análise todas as fontes externas estatus extern boa e aí para eu quer falar desculpa eu ia perguntar um outro ponto lembro que a gente teve uma discussão não lembro como é que ficou isso. Eh, que hoje o novo acte usa a versão antiga da P da Autobist. Ah, é verdade. Eh, isso. Eh, e aí tinha alguma restrição, se eu não me engano, para quando tivesse algum refluxo, alguma pendência, alguma coisa assim.

  
  

### **00:04:52**

  

**Tatiana Nogueira:** Eh, nessa entrega seguimos tudo pela antiga e quando tiver uma coisa do tipo, vocês vão deriva pro pro consultor aí. AP1 a gente tem que chegar com car big data. Aí assim quear precisar de foto, a gente chama o car big data e torna na foto, entendeu? Mas isso é meu agora. É. E aí assim, eh, porque essa é a aí tem toda uma melhoria, né?

  
  

### **00:05:18**

  

**Tatiana Nogueira:** Se a gente fizer o equival aí para para V2 de de chama de tanto eh tanto para tirar as fotos, quadramento e tudo mais, você tem alguns recursos e é mais fácil de solicitar as formas, né? mais direcionado. Eh, e aí a gente só deve fazer isso se a gente não vem nenhum tipo de se o gan tiver por baixo.

  
  

### **00:05:49**

  

**Tatiana Nogueira:** Vamos oportunidade para fazer esse seria uma alavanca de melhoria de sof. Então isso deve entrar mais pra frente se tiver necessidade, né? Prioridade de todos os agentes que a gente fazer benefício. Qual que é o benefício do carping da data aí? É que não tem cliente não mesa de fotos cabidato mesmo que traz a foto.

  
  

### **00:06:14**

  

**Tatiana Nogueira:** A gente tem ah de foto com clientes a base de foto com carbidata. Ah, entendi. Para ele fazer análise lá, porque assim, a gente usa o carboidata na no skip, né, antes, né, no skip. Aí ele passa de alguma forma, mas tem foto ainda, né? E fica isso até um ponto que nova artista, né?

  
  

### **00:06:36**

  

**Tatiana Nogueira:** falou que vai pr pra gente que não vento de aí seria no nosso caso, né? Tem fora não é que resolvam aqui porque dependendo eu não sei qual que é a regra que usam hoje na política se não encontrou uma foto no carboidrata ou se não encontrou expente é porque talvez a gente precise de uma foto que é uma foto específica aqui na lateral tá aí tem no carro de data e aí é objeto e a gente teria fotos adicionais então o carro de data pode ser pra gente sabe Ah, mesmo ele já tendo passado no fluxo,

  
  

### **00:07:18**

  

**Tatiana Nogueira:** aí a gente precisa dar. A gente tá com a Sky para pegar as latas que já entraram na semana entrar semana e avançada em vez tem fotos. Aham. Que se tiver resolve assim tiverão pra gente é se não tiver foto nenhuma para que implementar, né? É porque tal é legal para investigar, mas pode ser que a política precise de fotos, por exemplo, precise de foto de todos os car frente, uma foto dos dois lados e uma foto da traseira do carro.

  
  

### **00:07:46**

  

**Tatiana Nogueira:** Aí quando você conseguiu todas a foto, sei lá, da traseira do carro, por exemplo. E aí na vistoria caiu pra vistoria, a pessoa fez, só que querem uma foto da frente. Pode ser que fazer especulando. Eles eles mandaram uma placa que tinha 150 fotos. Fotos. É isso. Aí a gente vem, a gente cria outra coisa também, né?

  
  

### **00:08:14**

  

**Tatiana Nogueira:** A quantidade, a política, ela previs. Aí dependendo do caso, se você muda lá, ele demora mais tempo. Coloca intermediária cidade. É porque lá no carro que deita é até cinco fotos, por exemplo. Aí pode ser que mande duas. É, aí pode ser que mande menos e aí você filtra por quantidade de tempo e aí a gente tem que ver a linha mais ou menos o tempo.

  
  

### **00:08:37**

  

**Tatiana Nogueira:** Ah, preciso só do último mês. É que aí a gente precisa 100 fotos a crescente cinco fotos. Aí pode ser que pra gente assim, mas é isso. Acho que teve até o problema de tava pop, né, no autoex. E aí delay e não conseguia eh exentar o Achou. Vamos saber boa. E aí a gente vai aí a gente vai precisar desses alinhamentos de do step, né?

  
  

### **00:09:09**

  

**Tatiana Nogueira:** E saber o step os estão fazendo a parte de infraestrutura, né? Com com a escalation. Ah, o escalation. Aí eles estão fazendo isso e aí a gente deve entrar na sequência já planejando e aí precisar saber praticamente o evento, né? E a foi da infraestrutura que eles fizeram basicamente, né, essas coisas. E aí se vai ser spike, eu acho que vai ser mais para frente.

  
  

### **00:09:38**

  

**Tatiana Nogueira:** Eh, e homologar essa parte de a gente tá subir dia 18. Nossa, que rápido, né? É o o residência, o de residência tá de boa? Tá funcionando. Tá enchedo ou tá tá enchendo? estão fazendo agora, né, a parte de aprovar e levar pra mesa. Boa. É, eu terminei agora o o Ah, era esse bom aí de renda, de renda a gente tá, a gente fez um kickoff, eh, a gente abriu o planejamento, a gente fez o desenho, estrutura do que que a gente vai validar e o que nas versões,

  
  

### **00:10:24**

  

**Tatiana Nogueira:** tá? E agora desenhamos da gente já aí vem depois da de vistoria a gente separa estável. Ah, é verdade. Aí você primeiro rende está a primeira versão 0%. a gente vai subir ver se se os agentes também a e as fontes, né, de dados já estão voltando corretamente. Faz o a trabalho ali de auditoria junto com o pessoal dos consultores, né, quando já tiver encho, se tiver tudo OK.

  
  

### **00:10:58**

  

**Tatiana Nogueira:** Bom, e Q1, vocês já sabem como é que é o cronograma de vocês? É, que que vocês vão priorizar? Eu acho que é deixar tudo no ar, né? Ou de renda ser o primeiro, né? que é um início de que depois eu não sei aí vai ser mas que eu tava conversando com a Maria é que seria de formalização, mas pode ser que essa prioridade tenha belezaia com ela mesmo.

  
  

### **00:11:28**

  

**Tatiana Nogueira:** Legal é muita coisa é muita coisa e aí assim eh pra gente pegar a coordenação, é você tinha o IQ externo, né? também não tinha não. Externo entra é parte do que eles olham na nessa etapa hoje. Eles olham entendi. Mas assim, pra gente pegar organização, a gente viu que precisaria ofquear as coisas, a gente precisaria fazer uma infraestrutura técnica ali.

  
  

### **00:11:57**

  

**Tatiana Nogueira:** É. absorver o dang graph provavelmente ou do tempo pra gente conseguir executar porque é mais fácil, né? É, é bem mais conosco. Hoje já a gente já deveria estar usando assim, a gente deu um jeitinho para entregar, mas a gente já depois de formalização, dado que você teriam visto renda residência, só sobra crédito em alto, né?

  
  

### **00:12:31**

  

**Tatiana Nogueira:** E aí talvez, sei lá, eu nem sei se precisaria assim zone de biometria, documentos. Eu acho que não faz sentido cair, então ou a gente olhar, porque em teoria a gente já tem um serviço validando isso. Bacana já de aprovação. Parece muito esforço para para pouco ganho de leitura. Eu acho que na verdade o trabalho de crédito é mais tem uma coisa ou outra que cai acho que de overde lá de overde coisa.

  
  

### **00:13:07**

  

**Tatiana Nogueira:** É, aí a gente tem que balancear também porque é o desejo da gente ir para home. É, eu acho que aí é talvez faz mais sentido ir para home do que a gente tem que balancear porque assim, renda, a renda ela já pode ir paraa Rome. Então até antes de formalização acontecer aqui, a gente passa, se tiver conta, né, eh, caso já já passa para lá.

  
  

### **00:13:31**

  

**Tatiana Nogueira:** Isso melhor, né? Igual, vai ter que ser igual. A ideia é que renda seja igual para qualquer produto. É uma obriga boa, você sabe, né? Aí eu vou vou ajustar aqui. Mas é que pra gente a gente só tem alguns parâmetros de dependendo do produto. Eu concordo com você deveria ser igual, mas é uma briga perigó bota quase que um wish ali.

  
  

### **00:14:01**

  

**Tatiana Nogueira:** R tá parâmetro. faz um strategzinho da parametrização. Ih, mas não não de restante porque tudo é operação no ali. Eu tô com medo da mistoria de homistoria de home na verdade que terceirizada é terceirizada analisar o relatório que mandaram, né? Eu acho que esse lado mais tranquilo. Não tem home big pegar a câmera lá.

  
  

### **00:14:42**

  

**Tatiana Nogueira:** Câa podia pegar CFC, como é que chama? CFTV CFTV pegar um CFTV por hackear todo mundo Acho que ontem vocês não teria spoiler de desafio. Acho que jurídico. Éí, é trabalho bom. Trabalho foi contar a vistoria de R. Eu acho que até mais simp é só o documento. L é o documento lá e aí tipo avaliar se PDF lá tá fazendo sentido com com a realidade do cooperator.

  
  

### **00:15:25**

  

**Tatiana Nogueira:** É que se é falso. Eu acho que falso não, porque é um terceiro contratado pela gente, né? Então mais difícil por eu aqui suportar e não sei se existe, mas eu acho que não. De nada, mas eu acho que não, tá? São são poucas empresas que a gente trabalha. Eu acho que vez tá faltando alguma informação que é relevante, como não é um documento que vem, né?

  
  

### **00:15:54**

  

**Tatiana Nogueira:** coisa não todo o parceiro vai estar tão padronizado. Não sei nem quanto tem tendência nisso hoje. Tranquilo, né? É fica mais tranquilo. Provavmente vocês vão ter um desafio, é análise jurídica. Aí é muita documentação envolvida, muitos casos, muitos dependentes. Tô atrasada. Ah, não, não tô não. Eu lembro que a gente tinha conversado.

  
  

### **00:16:34**

  

**Tatiana Nogueira:** Deixa eu ver ser boa, né? Esqueceu. É boa. Boa. Esquece. É uma boa fonte da verdade dos steps. É. E eu cque nela. Eu falei assim: "E aí ó, vê se o step tá batendo lá". Ele viu alguns que estavam fora e continua. Então agora a tá falando acreditar para mesmo e eu acho que ela tá só leitura não tá acho que edição tá só para nós.

  
  

### **00:17:10**

  

**Tatiana Nogueira:** Não tem permissão para para sobrescrever editar para mim já. Ah. Ah, tá do que você fala. Ah, modificar mais fácil que entra. Sabia? Dá para fazer um c automático. Ele varreu o projeto do adestrador adestrador e pediu para ele materializar para mim. Ah, não, foi isso que eu fiz.

  
  

### **00:17:30**

  

**Tatiana Nogueira:** Mas eu achei que ele tinha feito com playwing, então acho que não. Acho que ele fez direto. Ele consegue direto. Tem permissão o Google não tinha permissão de edição. Ele só criava uma planilha nova. Sabia pode ele foi assim, ó. Linha linha adiciona mizinou. É o collect. É alguma coisa que mesmo você quer saber o nome da inspection. Isso mesmo. Collecto do Renato. Tá bajara nomes dos nossos. Posso parar de gravar? Na verdade,

  
  

### **A transcrição foi encerrada após 00:18:33**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr