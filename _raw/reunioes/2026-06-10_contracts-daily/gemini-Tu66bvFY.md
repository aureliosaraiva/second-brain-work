# ð Observações  

 jun. 10, 2026

## \[Contracts\] Daily

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA2MTBUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1VF5WjEi-8wVOCnbpSshAIjPx3XaPqkBQDKHTu66bvFY/edit?usp=drive_web&tab=t.kshxu1uhkkwa) 

  
  

### Resumo

Reunião abordou estruturas contratuais, atualizações de integrações técnicas e evoluções no sistema de assinatura de documentos.  
  
**Integrações e documentação técnica**  
A equipe confirmou que ajustes contratuais são geridos pela unidade de negócios, dispensando intervenção técnica. A documentação das APIs de template será centralizada no repositório oficial.  
  
**Evolução de funcionalidades**  
A funcionalidade de geração de contratos um para 1 foi validada com sucesso, eliminando processos manuais. O desenvolvimento da tela de assinatura avança com foco em novas tarefas organizacionais.  
  
**Status de assinaturas**  
A integração do backend para Iframe e ClickSign segue para liberação imediata. O spike para assinatura automática foi concluído e será apresentado à equipe.

  
  

### Próximas etapas

  - \[Natan Rodrigues De Oliveira\] Compartilhar documentação API: Disponibilizar o guia de utilização das interfaces de programação de aplicação de modelos para a equipe. Verificar o armazenamento do material no repositório ou no Confluence.
  - \[Renata Dias Batista\] Criar tarefas assinatura: Definir e registrar as atividades para as telas de assinatura. Organizar os processos conforme a possibilidade de paralelização.
  - \[Natan Rodrigues De Oliveira\] Ajustar variáveis contrato: Realizar as modificações necessárias nas variáveis de contrato para concluir o épico.
  - \[Maicon Barbosa Fiuza\] Apresentar spike assinatura: Apresentar os resultados da análise técnica realizada sobre o fluxo de assinatura automática às 3 horas da tarde.

  
  

### Detalhes

  - **Estrutura de Contratos da Autoecity**: Guilherme Malinski indagou se as alterações na estrutura de contratos da Autoecity, incluindo casos com reestruturação e cartão, exigiriam ajustes por parte da equipe de desenvolvimento ([00:00:19](https://docs.google.com/document/d/1VF5WjEi-8wVOCnbpSshAIjPx3XaPqkBQDKHTu66bvFY/edit?ouid=108913238464406425154#heading=h.so8sfkakc4s1)). Natan Rodrigues De Oliveira esclareceu que a unidade de negócios (BU) é responsável por modificar o conteúdo dos templates e utilizar as APIs apropriadas para a geração dos documentos, não sendo necessária qualquer ação corretiva da equipe técnica ([00:02:21](https://docs.google.com/document/d/1VF5WjEi-8wVOCnbpSshAIjPx3XaPqkBQDKHTu66bvFY/edit?ouid=108913238464406425154#heading=h.80e59zpdrnqw)).
  - **Documentação das APIs de Template**: Natan Rodrigues De Oliveira informou que existe uma documentação sobre como utilizar as APIs de template e comprometeu-se a compartilhá-la através do Confluence ou do repositório para auxiliar quem precisar realizar alterações nos modelos. Maicon Barbosa Fiuza adicionou que Felipe havia atualizado o repositório de templates recentemente e que o pull request (PR) correspondente já havia sido aprovado ([00:03:20](https://docs.google.com/document/d/1VF5WjEi-8wVOCnbpSshAIjPx3XaPqkBQDKHTu66bvFY/edit?ouid=108913238464406425154#heading=h.8k45ewqv3a3z)).
  - **Atualização de Saúde de Henrique Luiz Sousa**: Henrique Luiz Sousa relatou ter passado por um incidente de saúde na segunda-feira, quando apresentou um pico de pressão alta (21 por 12) enquanto estava no escritório. Após atendimento no pronto-socorro e medicação, a pressão estabilizou para 15 por 10 e, posteriormente, 9 por 6. Henrique Luiz Sousa está trabalhando de casa, medicado, e tem agendado um exame de monitorização ambulatorial da pressão arterial (MAPA) de 24 horas. A equipe enfatizou a importância da manutenção da saúde e da prática de exercícios físicos ([00:04:07](https://docs.google.com/document/d/1VF5WjEi-8wVOCnbpSshAIjPx3XaPqkBQDKHTu66bvFY/edit?ouid=108913238464406425154#heading=h.7lwxtga5zd14)) ([00:05:41](https://docs.google.com/document/d/1VF5WjEi-8wVOCnbpSshAIjPx3XaPqkBQDKHTu66bvFY/edit?ouid=108913238464406425154#heading=h.u29gdg6dui0z)).
  - **Integração de Backend (Iframe e ClickSign)**: Renata Dias Batista comunicou que a avaliação do pull request referente ao backend do Iframe e ClickSign foi concluída após a correção de detalhes relacionados ao código do Copilot. O objetivo da equipe é realizar o merge e a liberação desta funcionalidade hoje ([00:07:19](https://docs.google.com/document/d/1VF5WjEi-8wVOCnbpSshAIjPx3XaPqkBQDKHTu66bvFY/edit?ouid=108913238464406425154#heading=h.c51byd2q7k6w)).
  - **Desenvolvimento da Tela de Assinatura**: Renata Dias Batista apresentou a implementação da tela de assinatura, esclarecendo que as dificuldades iniciais estavam relacionadas à API do envelope e não ao Signer como pensado anteriormente. Renata Dias Batista planeja criar novas tarefas para organizar o desenvolvimento, utilizando os comandos do Harness para paralelizar o trabalho quando possível ([00:07:19](https://docs.google.com/document/d/1VF5WjEi-8wVOCnbpSshAIjPx3XaPqkBQDKHTu66bvFY/edit?ouid=108913238464406425154#heading=h.c51byd2q7k6w)).
  - **Recebimento de Templates e Variáveis de Contrato**: Natan Rodrigues De Oliveira confirmou a implementação do recebimento de templates, permitindo que André teste o envio de modelos de outros perfis sem alterações complexas, atendendo ao prazo do final do mês. Para concluir o épico, Natan Rodrigues De Oliveira está ajustando as variáveis de contrato, o que permitirá testes em ambiente de staging para as equipes de estruturação, reestruturação e Autoecity ([00:08:25](https://docs.google.com/document/d/1VF5WjEi-8wVOCnbpSshAIjPx3XaPqkBQDKHTu66bvFY/edit?ouid=108913238464406425154#heading=h.yekeadholsa9)).
  - **Geração de Contratos Um para N**: Guilherme Malinski destacou o sucesso da atualização que permite gerar mais de um contrato para uma mesma aplicação, funcionalidade testada e validada em tempo real. Essa melhoria elimina a necessidade da equipe da Autoecity realizar fallbacks manuais no sistema antigo ([00:09:39](https://docs.google.com/document/d/1VF5WjEi-8wVOCnbpSshAIjPx3XaPqkBQDKHTu66bvFY/edit?ouid=108913238464406425154#heading=h.ocusfmq19avk)).
  - **Visualização do Backoffice**: Natan Rodrigues De Oliveira e Maicon Barbosa Fiuza confirmaram que a tarefa referente à visualização de encerramento de contratos no backoffice foi adiada e não está sendo processada no momento ([00:10:35](https://docs.google.com/document/d/1VF5WjEi-8wVOCnbpSshAIjPx3XaPqkBQDKHTu66bvFY/edit?ouid=108913238464406425154#heading=h.g5n735und719)).
  - **Spike de Assinatura Automática**: Maicon Barbosa Fiuza concluiu o spike para assinatura automática utilizando o Harness. Uma apresentação para a equipe foi agendada para as 15:00 daquele dia para demonstrar o documento e os resultados preparados ([00:10:35](https://docs.google.com/document/d/1VF5WjEi-8wVOCnbpSshAIjPx3XaPqkBQDKHTu66bvFY/edit?ouid=108913238464406425154#heading=h.g5n735und719)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=htQ6q5uUq16Qq-iTL7RyDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 10, 2026

## \[Contracts\] Daily - Transcrição

### 00:00:19

  

**Maicon Barbosa Fiuza:** E aí, Nathan? Belezita.

**Natan Rodrigues De Oliveira:** E mar bom tudo bom meu bom

**Maicon Barbosa Fiuza:** Tudo bom, meu bom?

**Renata Dias Batista:** Bom dia,

**Maicon Barbosa Fiuza:** Bom dia.

**Guilherme Malinski:** E aí, galera? Belê.

**Maicon Barbosa Fiuza:** E aí,

**Guilherme Malinski:** Problema B.

**Maicon Barbosa Fiuza:** guia?

**Natan Rodrigues De Oliveira:** E aí, G? Ô, eu vi que tu mandou Vi que tu mandou uma mensagem no grupo que que é aquilo ali?

**Guilherme Malinski:** Eh, esses são todos os contratos de autoecity, inclusive os que têm reestruturação, estruturação com cartão, incluso também na operação. Acho que não só não só cartão, mas tudo, sabe? o que tem e o que não tem cartão. Eh, aí uma dúvida, isso daí é o é o sei lá, eu ia falar markd, mas não é não sei se é markdow, não consegui acessar direito os arquivos ali, não tem Word aqui no meu notebook, mas esse daí é toda a estrutura que jurídico monta para poder usar o template. E aí a BU vai lá e modifica o próprio template,

**Natan Rodrigues De Oliveira:** Você

**Guilherme Malinski:** coloca na estrutura de de enviar pro cliente e mandar para assinatura.

  
  

### 00:02:21

  

**Guilherme Malinski:** Do nosso lado, dado que agora tem esse fluxo de cartão, teve alteração em cláusula de de contrato, vai mudar alguma coisa pra gente aqui? Não, né? Porque agora como vai ficar do lado da BU, a gente não precisa se preocupar com isso,

**Maicon Barbosa Fiuza:** Так.

**Guilherme Malinski:** né?

**Natan Rodrigues De Oliveira:** tá falando de template mesmo do conteúdo.

**Guilherme Malinski:** Isso do conteúdo do contrato,

**Natan Rodrigues De Oliveira:** É, eles têm que alterar aqui, né?

**Guilherme Malinski:** isso

**Natan Rodrigues De Oliveira:** Então eles teriam que fazer o ajuste lá no template deles e usar as API pro paraa edição desses

**Guilherme Malinski:** tá? Então pra gente não muda nada,

**Natan Rodrigues De Oliveira:** documentos.

**Guilherme Malinski:** tipo, a gente não tem que fazer nada para eles. Eles têm que fazer para para poder gerar o contrato, certo?

**Natan Rodrigues De Oliveira:** Em teoria, sim.

**Guilherme Malinski:** Tá bom. É só para ver se não tem nada fugindo, porque eu achei estranho ela me mandar para eu olhar, ver se tá tudo certo pra gente poder construir. Então, fiquei meio preocupado, mas show de bola.

**Natan Rodrigues De Oliveira:** Ah, não. Beleza. É, aí assim, eh, eu acho que alguém tinha pedido alguma vez, eu não tô lembrando quem, mas pediram uma documentação de como usar as API lá do template, né?

  
  

### 00:03:20

  

**Natan Rodrigues De Oliveira:** Aí eu fiz essa documentação, só não tô lembrando a gente tem essa documentação já. Aí quem precisar fazer essa alteração, a gente pode

**Guilherme Malinski:** Opa,

**Natan Rodrigues De Oliveira:** compartilhar.

**Guilherme Malinski:** já me manda então que daí eu já vou mandando pra galera que vai precisar passar por conta isso aqui, só para eles não esquecerem de nenhum detalhe, tá? Eles vão vendo lá do lado

**Natan Rodrigues De Oliveira:** Uhum.

**Guilherme Malinski:** deles.

**Natan Rodrigues De Oliveira:** Beleza. Eu vou ver se tá no confluência ou no próprio repositório

**Maicon Barbosa Fiuza:** Uhum.

**Guilherme Malinski:** Show. Beleza.

**Maicon Barbosa Fiuza:** Eu acho que até o Felipe tava atualizando um um ontem lá no nosso rep

**Natan Rodrigues De Oliveira:** ali.

**Maicon Barbosa Fiuza:** templatezinho até aprovei o PR dele.

**Henrique Luiz Sousa:** E aí, pessoal, bom dia.

**Maicon Barbosa Fiuza:** E aí, Henriquinha? Bom

**Guilherme Malinski:** Henrique tá melhor.

**Natan Rodrigues De Oliveira:** Bom dia.

**Henrique Luiz Sousa:** Beleza? Tô, tô bem.

**Guilherme Malinski:** Graças a Deus, man.

**Natan Rodrigues De Oliveira:** Tava mal.

  
  

### 00:04:07

  

**Guilherme Malinski:** Que

**Henrique Luiz Sousa:** p\*\*\*,

**Maicon Barbosa Fiuza:** dia,

**Guilherme Malinski:** bom.

**Henrique Luiz Sousa:** segunda-feira eu fiquei com a pressão alta lá, cara, no escritório.

**Natan Rodrigues De Oliveira:** Sério,

**Henrique Luiz Sousa:** Fui no ambulatório,

**Natan Rodrigues De Oliveira:** cara?

**Henrique Luiz Sousa:** a enfermeira olhou lá, tava 21 por 12, tive que ir correndo pro pronto socorro.

**Natan Rodrigues De Oliveira:** Caramba.

**Henrique Luiz Sousa:** Aí lá no pronto socorro eu tive, fui, fui medicado, a minha pressão abaixou, desceu para 15, por 10. Aí eles me liberaram, só que eu tenho que passar por um cardiologista correndo.

**Guilherme Malinski:** Porque esse era legal. p\*\*\* susto, mano. Do nada,

**Henrique Luiz Sousa:** É.

**Guilherme Malinski:** do nada o Henrique do lado da bombeira aqui em cima no prédio.

**Maicon Barbosa Fiuza:** Ка.

**Natan Rodrigues De Oliveira:** Sent.

**Guilherme Malinski:** Pera aí.

**Henrique Luiz Sousa:** É, mano. Não, o pior é que, tipo, ela falou assim: "Ah, você tem que ir pro hospital". Eu falei: "Tá bom, então eu vou pegar minhas coisas lá e desço aqui, né?" Aí ela falou:

  
  

### 00:04:52

  

**Guilherme Malinski:** Então

**Henrique Luiz Sousa:** "Não, você não pode sair daqui mais, você tem que já ir direto, a bombeira vai lá buscar suas coisas". falou: "Putz, tá tudo esparramado na mesa,

**Guilherme Malinski:** Beleza.

**Henrique Luiz Sousa:** vou vai pedir para quem pegar isso aí?" Ela falou: "Ah, então só se você for junto com ela". Eu falei: "Putz,

**Guilherme Malinski:** Aia

**Henrique Luiz Sousa:** tá, tá bom, né? Fazer o quê?" Aí subiu, vai,

**Guilherme Malinski:** sóa,

**Henrique Luiz Sousa:** sobe eu e a e a bombeira lá. Mas engraçado que eu não tava sentindo nada, tipo, tava normal assim, eu só eu só fui ver que a pressão tava alta porque eu tô fazendo o acompanhamento dela, né?

**Guilherme Malinski:** na verdade,

**Henrique Luiz Sousa:** E enfim,

**Guilherme Malinski:** né?

**Henrique Luiz Sousa:** aí eu peguei as coisas lá e até brinquei com a bombeira, falei: "p\*\*\*, que vergonha, né? Todo mundo vai ficar me olhando agora. Você você tá chegando aqui comigo?" Aí ela deu risada, falou assim: "Ó, você você ia ver que vergonha seria se você chegasse de cadeira de rodas. Aí aí sim todo mundo ia ver.

  
  

### 00:05:41

  

**Natan Rodrigues De Oliveira:** Caramba, cara.

**Henrique Luiz Sousa:** Ai, mas aí eu fui,

**Guilherme Malinski:** Um susto mesmo.

**Henrique Luiz Sousa:** é,

**Natan Rodrigues De Oliveira:** melhores,

**Henrique Luiz Sousa:** aí depois eu voltei para cá, tô tô tô de casa, né? E tô tomando tomando remédio.

**Natan Rodrigues De Oliveira:** mano.

**Henrique Luiz Sousa:** Minha pressão ontem tava baixa. Ontem tá ficou 9 por 6 o dia todo. Aí tá. Vou precisar passar mesmo pelo pelo cardiologista, fazer os exames para ver se eu vou precisar tomar remédio, se eu não vou.

**Natan Rodrigues De Oliveira:** Ah, é, é bom, é

**Henrique Luiz Sousa:** E E é é acho que amanhã amanhã eu tenho já o mapa de

**Natan Rodrigues De Oliveira:** importante.

**Henrique Luiz Sousa:** pressão para fazer. Tem que retirar o aparelho lá. Vou ficar 24 horas com ele.

**Natan Rodrigues De Oliveira:** Nossa, melhoras,

**Henrique Luiz Sousa:** Foi isso, né? Minha a minha saga aí.

**Natan Rodrigues De Oliveira:** mano.

**Renata Dias Batista:** Ó, gente,

**Henrique Luiz Sousa:** Obrigado.

**Renata Dias Batista:** fazer exercício, viu? Eu já fui, agora Henrique tá indo. Vamos deixar essa fila parar aí, porque tá difícil, né,

  
  

### 00:06:29

  

**Henrique Luiz Sousa:** Verdade, hein?

**Renata Dias Batista:** Henrique?

**Henrique Luiz Sousa:** Verdade. Ó, eu já comecei ontem. Eu fiz caminhada na no horário do

**Renata Dias Batista:** É,

**Natan Rodrigues De Oliveira:** Legal,

**Renata Dias Batista:** tem que

**Natan Rodrigues De Oliveira:** legal. Legal.

**Henrique Luiz Sousa:** almoço.

**Natan Rodrigues De Oliveira:** Boa, mano. Posso compartilhar aqui então?

**Henrique Luiz Sousa:** É, você é novo, Gui, mas é bom já começar,

**Natan Rodrigues De Oliveira:** É,

**Henrique Luiz Sousa:** hein, cara?

**Natan Rodrigues De Oliveira:** tu tem 19 anos,

**Henrique Luiz Sousa:** É.

**Natan Rodrigues De Oliveira:** né? Mas é bom começar mesmo,

**Guilherme Malinski:** Não, 19 também não,

**Natan Rodrigues De Oliveira:** mano.

**Guilherme Malinski:** né? Ai,

**Natan Rodrigues De Oliveira:** Cadê o camb aqui?

**Guilherme Malinski:** ai.

**Natan Rodrigues De Oliveira:** Mas é bom começar,

**Henrique Luiz Sousa:** Что?

**Natan Rodrigues De Oliveira:** mano.

**Guilherme Malinski:** Ah, mano, eu fiz um tempão aí, desanimei,

**Natan Rodrigues De Oliveira:** Não espera não.

**Guilherme Malinski:** nunca mais voltei.

**Natan Rodrigues De Oliveira:** Ó, pequenas pequenas evoluções aqui. Não temos nada.

  
  

### 00:07:19

  

**Natan Rodrigues De Oliveira:** Eh, iframe e click sign. Esse aqui é o back end, né? Quer comentar?

**Renata Dias Batista:** Esse aí a gente tava eh avaliando ali com o per ficou muito grande, tinha bastante coisinha ali para poder corrigir eh do copilot e tudo mais. Então já tá redondinho agora para poder fazer o merge hoje e liberar isso aí. Então, só coloquei lá paraos meninos darem mais uma olhada, apesar de tá meio grande, mas eh para poder liberar lá.

**Natan Rodrigues De Oliveira:** Fechou. Então já tá prestes a subir, né? Legal.

**Renata Dias Batista:** Isso.

**Natan Rodrigues De Oliveira:** Eh, criação das telas de assinatura você apresentou ontem, né?

**Renata Dias Batista:** Isso. E aí, então, eu fiquei de conseguir rodar. Eu rodei, mas eu acho que eu já fechei os track tudo, que o meu computador hoje não aguentou. Eh, mas então o tinha o aqui lá que eu tinha falado que era do do Signer, eu tava tentando fazer com ela, não deu certo, era do envelope mesmo, então eu consegui abrir a telinha. Eh, então que eu consegui fazer e fiquei de explicar, né, melhor ali as tarefas paraa gente poder entender essa parte melhor.

  
  

### 00:08:25

  

**Natan Rodrigues De Oliveira:** Так.

**Renata Dias Batista:** Eu já eh fiz ali um uma descrição melhor e também definir ali o que que dá para paralelisar ou não. E aí eu já vou criar as tarefas agora paraa gente já poder liberar isso aqui a parte para começar

**Natan Rodrigues De Oliveira:** Boa aí,

**Renata Dias Batista:** já.

**Natan Rodrigues De Oliveira:** eh, pergunta, você usou aquele aqueles comandos do harness que a gente tem?

**Renata Dias Batista:** Sim. Não sei.

**Natan Rodrigues De Oliveira:** Deu certo? Bom, legal. Muito bom. Fechou. Indo aqui para outros segmentos. Eh, esse cara subiu ontem adicionar recebimento de templates. Agora o André já vai conseguir testar ali, tá? Mandar os templates pra gente dos outros perfis sem precisar fazer muita alteração, dado prazo apertado aí pro final do mês, né? Então isso aqui já foi. E para fechar o épico, só falta o ajuste nas variáveis de contrato que eu tô pegando agora pela manhã, tá? E depois disso aí realmente esperar o pessoal ficar pronto do lado deles pra gente fazer os testes instag, tanto o time de estruturação, reestruturação quanto o time de autoecity ali migrando os perfis da esteira antiga barra atual, né?

  
  

### 00:09:39

  

**Natan Rodrigues De Oliveira:** Beleza. Ah, esse aqui, esse aqui tá conosco por quê?

**Guilherme Malinski:** aqui, cara. Não sei. Acho que jogaram sem querer aí no nosso board, então depois eu giro daí. Mas eu ia comentar do outro, mano. Você subiu lá aquela atualização do um para N. Acho que é legal comentar, tá? A gente testou ao vivo, quem sabe faz ao vivo, né? O Nat tinha acabado de subir ali, a gente testou e funcionou, tá? de poder gerar mais de um contrato ali pra mesma lap.

**Natan Rodrigues De Oliveira:** Bom

**Guilherme Malinski:** Então, só para comentar e foi muito bom isso daí também, tá? Agora a gente já avisou lá a galera pro do antigo Autoecity para eles conseguirem não precisar mais fazer fallback para continuar gerando de forma manual no autoefot lá testaram, deu certo. Eles só vão ver se fluxo do cartão lá vai funcionar certinho também para eles, né? Mas é mais do lado deles lá. Mas é isso, show de bola aí também

**Natan Rodrigues De Oliveira:** Tá legal, mano. Que bom. Esse aqui vou pular.

  
  

### 00:10:35

  

**Natan Rodrigues De Oliveira:** Não é nosso. Eh, tá. Visualização encramento de contrat com backoffice. Backoffice ficou para depois, né?

**Maicon Barbosa Fiuza:** Exatamente.

**Natan Rodrigues De Oliveira:** Vou pular aqui então. Eh, assinatura automática.

**Maicon Barbosa Fiuza:** Boa. Fechei o spike desse cara agora cedo. Aí montei também ali utilizando o nosso Harners,

**Natan Rodrigues De Oliveira:** Ma

**Maicon Barbosa Fiuza:** né? Usei a aquele de spike, montei o documento e preparei uma apresentação agora à tarde ali. Aí eu tentei achar um horário ali na agenda de vocês também. Concorrida do guia do Henrique, mas eu achei um horário ali às 3 aí para apresentar ali. A gente tá tá pronto, viu?

**Natan Rodrigues De Oliveira:** Boa. Fechou. Fechou. Eh, debord. É isso. Então, pessoal, fechamos aqui. Algum comentário, algum aviso?

**Guilherme Malinski:** Nenhum, mano.

**Henrique Luiz Sousa:** Acho que hoje

**Guilherme Malinski:** Tranquilo,

**Henrique Luiz Sousa:** não.

**Natan Rodrigues De Oliveira:** Beleza, gente. Abraço para vocês. Bom almoço. Valeu.

**Guilherme Malinski:** galera.

**Henrique Luiz Sousa:** Valeu,

**Guilherme Malinski:** Bom aí.

**Henrique Luiz Sousa:** gente.

**Guilherme Malinski:** M.

**Maicon Barbosa Fiuza:** Valeu,

**Natan Rodrigues De Oliveira:** Falou.

**Henrique Luiz Sousa:** Vamos.

**Natan Rodrigues De Oliveira:** M.

  
  

### A transcrição foi encerrada após 00:11:46

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr