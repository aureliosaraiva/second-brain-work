# **ð Observações**  

 nov. 16, 2026

## **\[Orchestration\] Refinamento Técnico**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari](mailto:mariana.sampaio@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Luiz Morais](mailto:luiz.morais@creditas.com) [~~Mateus Alcova~~](mailto:mateus.alcova@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Raul Sobota~~](mailto:raul.sobota@creditas.com) [~~Kauan Takeda~~](mailto:kauan.takeda@creditas.com.br) [~~Naionara Ramos De Maceda~~](mailto:naionara.maceda@creditas.com)

Anexos [\[Orchestration\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=ZzA4dTdpb3Y2dWU5NWJpZTZzM29idWRkMGRfMjAyNjExMTZUMTgwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?usp=drive_web&tab=t.2qf4i14wpcpy) [Gravação](https://drive.google.com/file/d/1m6sq7tI73dyPpX34Yx2qnC5WPHOAxBgH/view?usp=drive_web) 

  
  

### **Resumo**

Sprint priorizou edições e cancelamento de tarefas de coleta via alinhamento técnico.  
  
**Sprint e Priorizacao de Edicao**  
Equipe ajustou permissões para automação total de campos e definiu foco na entrega da sprint atual.  
  
**Fluxo de Endereco e Coleta**  
Decidiu-se cancelar tarefas de coleta se houver alteração de endereço antes do envio do comprovante.  
  
**Arquitetura e Orquestracao**  
Alinhou-se que a gravação de dados exige emissão obrigatória de etapa no orquestrador.

  
  

### **Decisões**

## **Alinhada**

  - **Priorização da funcionalidade de edição de dados** A equipe alinhou priorizar integralmente as entregas de edição de dados nesta semana, adiando a iniciativa do garantidor caso não seja possível a paralelização.
  - **Adiamento de melhorias estruturais para cancelamento no backoffice** A equipe concordou em adiar melhorias arquiteturais complexas para o cancelamento de tarefas no backoffice, optando por permitir que análises já iniciadas sejam concluídas com os recursos atuais.
  - **Retorno da cadeia ao detectar pendências** O fluxo de trabalho deve retornar ao início caso sejam encontradas pendências ou alterações antes de habilitar uma tarefa.
  - **Bloqueio de edição no status pending** A edição de dados deixa de ser permitida a partir do momento em que o QC muda para pending.
  - **Emissão obrigatória de step por gravação** A emissão de um step é obrigatória sempre que houver a gravação de uma operação ou alteração.
  - **Abordagem inicial implementada no front-end** A implementação inicial seguirá diretamente pelo front-end em vez de reagir a eventos, conforme o desenho final acordado.

  
  

### **Próximas etapas**

  - \[Tatiana Nogueira\] Verificar Tradou: Verificar com Isa a situação da tradou de análise de crédito manual e o comportamento da IA quando um lead não está apto para atendimento ou está em período de análise.
  - \[Vinicius Rodrigues\] Review PRs: Realizar o review dos PRs de crédito e, após a aprovação, ligar para confirmar as informações.
  - \[Tatiana Nogueira, Ronaldo Dias\] Implementar Segmentação: Discutir amanhã com o pessoal de motores a viabilidade de implementar a segmentação e as flags de lead.
  - \[The group\] Cancelar tarefa de coleta: Implementar o cancelamento da tarefa de coleta no orquestrador ao detectar uma alteração de endereço durante o processo, reiniciando a cadeia a partir da política de isenção.
  - \[The group\] Bloquear edicao de endereço: Bloquear a edição do formulário de endereço no momento em que a tarefa de Controle de Qualidade (QC) entrar em estado pendente.
  - \[Vinicius Rodrigues\] Salvar diagrama: Salvar o diagrama de fluxo do orquestrador em formato SVG para que Erika Miwa Takahama possa visualizar e analisar as definições acordadas.

  
  

### **Detalhes**

**Gestão de Leads no Grayzone pela Inteligência Artificial**: Tatiana Nogueira levantou uma discussão sobre o registro de leads no origination border após a aprovação de crédito. Ronaldo Dias explicou que a inteligência artificial avalia o status do lead (ativo ou inativo) para decidir se atua, mas com a entrada do Grayzone, o lead passa a ficar ativo mesmo sem aprovação ([00:00:04](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.kqyrblkqpfsw)). Tatiana Nogueira questionou como a inteligência artificial deveria tratar um lead nessa situação, ponderando que a ferramenta deveria transbordar para a equipe humana ou informar que a proposta está em análise. Houve debate sobre governança e responsabilidade, avaliando se esse controle deve permanecer na inteligência artificial ou ser gerenciado pela Business Unit ([00:01:02](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.wji0rly30x0t)) ([00:04:09](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.nrfx3uwa2fu1)).

-----

**Definição de Responsabilidade e Comportamento da Esteira Antiga e Nova**: Vinicius Rodrigues detalhou que na LAP, o lead permanece com status Grayzone até passar pela mesa de crédito, impedindo simulações antecipadas porque os limitadores e o LTV ainda não foram definidos ([00:02:52](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.xchbea1iioe)). Ronaldo Dias e Vinicius Rodrigues discutiram a diferença entre a esteira antiga (onde o lead vai para o consultor comercial apenas após a aprovação) e a esteira nova (onde todos os leads são direcionados para a inteligência artificial), levantando dúvidas sobre o limbo em que o cliente fica na esteira antiga quando envia mensagens antes da aprovação ([00:04:09](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.nrfx3uwa2fu1)).

-----

**Atualização de JPR e Prioridades da Sprint**: Marcelo Rodrigues (Marcelinho) atualizou que as permissões de edição para nome, e-mail e telefone foram ajustadas para o modo automático e agora são editáveis por todos ([00:07:05](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.ufrelridhhri)). Tatiana Nogueira sugeriu priorizar a edição na semana corrente e manter o discovery de renda e garantidores apenas se houver capacidade de paralelização ([00:08:05](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.3gpyl9psmjt)). Ronaldo Dias concordou em focar totalmente na funcionalidade de edição para garantir a entrega no final do mês, alinhamento que Tatiana Nogueira já havia validado com Gabi e Forcano. Vinicius Rodrigues informou que faltava apenas a revisão dos PRs de crédito para prosseguir com a liberação ([00:09:05](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.24jkvuc7qe4z)).

-----

**Abordagem Inicial para Edição de Endereço e Fluxo de Isenção**: Marcelo Rodrigues (Marcelinho) e Vinicius Rodrigues discutiram a inversão de ordem na priorização de entregas, focando no que entrega mais valor e possui menor complexidade, reutilizando a estrutura para dados pessoais e endereço ([00:10:37](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.jsvc0gcv5008)). Marcelo Rodrigues (Marcelinho) mencionou a necessidade de cancelamento da tarefa de coleta (collecting), e Vinicius Rodrigues pontuou que isso dependerá de decisões de design do fluxo. Ronaldo Dias destacou que, se o endereço for validado e isento, o número de pessoas afetadas é menor, e que a tarefa de coleta é aberta assim que o lead sai do motor ([00:11:24](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.lqqhlkad57e2)).

-----

**Desenho do Fluxo de Endereço com Verificação de Dados Alterados**: Vinicius Rodrigues apresentou um desenho de fluxo baseado em conversas com consultores comerciais e a equipe de formalização. Segundo a proposta, quando o lead é criado, ele passa pela política de isenção; se for isento, segue para a preparação antes do Conheça Seu Cliente, caso contrário, vai para coleta e análise de comprovante via backoffice ([00:13:26](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.9wxcqnkwe78e)). Vinicius Rodrigues explicou que o fluxo possui checkpoints para identificar se há dados sujos (dados de endereço alterados), permitindo cancelar a cadeia de coleta e reprocessar a análise automática sem alterar a experiência do cliente ([00:14:36](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.9qiw27jv05jv)).

-----

**Cenários de Alteração de Endereço Durante a Coleta Pendente**: Vinicius Rodrigues explicou que se um dado sujo for identificado após a coleta, a analista de formalização pode atualizar os dados de endereço no backoffice com base no comprovante enviado pelo cliente. Ronaldo Dias e Vinicius Rodrigues concordaram que o comprovante enviado é o documento que possui validade jurídica para a operação ([00:15:38](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.9zw0nyj4d5oy)). Vinicius Rodrigues acrescentou que, se o analista pender o processo e houver dados sujos na tratativa do pendenciamento, a cadeia pode ser reprocessada para garantir a segurança da análise ([00:16:52](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.u5jar7yi0lb7)).

-----

**Desafios Arquiteturais e de Performance na Verificação de Dados Sujos**: Ronaldo Dias levantou um caso em que o consultor comercial altera o endereço do cliente após o step de coleta já estar aberto e pendente ([00:19:06](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.wds9uke0rvx2)) ([00:21:45](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.973v9a1ynaq3)). Luiz Morais alertou que consultas contínuas para verificar se os dados estão limpos podem sobrecarregar o sistema e prejudicar a performance arquitetural ([00:23:55](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.tnz160nv70tt)). Ronaldo Dias sugeriu alternativamente cancelar toda a cadeia de tarefas não concluídas e reiniciar a checagem de isenção desde o início sempre que houver mudança de endereço ([00:25:54](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.xhx483s7kti4)).

-----

**Tratamento de Debounce e Disparo de Sinais no Orquestrador**: Marcelo Rodrigues (Marcelinho) esclareceu que o conceito de dados sujos serve para reaproveitar código, mas que o orquestrador atual reage apenas a sinais de conclusão de steps ([00:26:54](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.3ott05knowkn)) ([00:31:53](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.2zmulbusxsjr)). Marcelo Rodrigues (Marcelinho) e Vinicius Rodrigues discutiram a inclusão de um sinal adicional no orquestrador (stateful) para acionar o fluxo quando houver alteração de endereço ([00:32:46](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.gdpkxn9qxi9j)). Ronaldo Dias ponderou que a introdução de um alerta de confirmação na interface após a edição de endereço já mitiga o risco de múltiplos salvamentos rápidos pelo usuário, conhecido como efeito "dedinho nervoso" ([00:34:35](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.wu74z5ytzk1c)).

-----

**Riscos de Condição de Corrida (Race Condition) no Processamento Assíncrono**: Marcelo Rodrigues (Marcelinho) explicou o risco de condição de corrida (race condition) em processos assíncronos, onde múltiplos pods poderiam processar dados desatualizados simultaneamente caso um cancelamento não seja controlado ([00:36:24](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.unvw9h8tuok6)). Luiz Morais sugeriu consultar o ID da cadeia ou o status de cancelamento antes de salvar as operações críticas, embora Marcelo Rodrigues (Marcelinho) tenha ressaltado que o orquestrador opera baseado em steps e não em IDs de cadeia ([00:37:59](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.l8gtlixgilus)) ([00:41:06](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.t26gohgh7rq)).

-----

**Discussão sobre Bloqueio de Tela versus Cancelamento de Tarefas**: Ronaldo Dias avaliou a possibilidade de bloquear a edição de endereço enquanto a isenção estivesse em andamento, mas Marcelo Rodrigues (Marcelinho) argumentou contra misturar regras de interface com o workflow do orquestrador ([00:41:47](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.2f8xvqiefgo1)). A equipe concluiu que a melhor alternativa inicial é focar no cancelamento da tarefa de coleta quando ocorrer uma nova edição de endereço antes da conclusão do envio ([00:44:57](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.55zskzfc5lct)).

-----

**Complexidade no Cancelamento de Tarefas de Backoffice e Análise de Comprovantes**: Marcelo Rodrigues (Marcelinho) detalhou que o cancelamento de tarefas de backoffice é mais complexo porque a aplicação de baixa cria entidades de análise que continuam abertas mesmo se o step for concluído ([00:51:10](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.kck57ye8e4fh)). A equipe decidiu que, caso o cliente já tenha feito o upload do comprovante, o processo deve seguir até o término da análise atual, evitando refatorações arquiteturais complexas e urgentes para um caso de uso raro (corner case) ([00:52:00](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.8rt0mdzwbr0)).

-----

**Impacto no Fluxo Atual e Alinhamento com Stakeholders**: Erika Miwa Takahama questionou se a solução adotada alteraria o funcionamento esperado pela área comercial em relação à flexibilidade de residência ([00:53:50](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.bb9cu3ovvn8b)). Marcelo Rodrigues (Marcelinho) explicou que o caminho feliz funcionará perfeitamente quando o endereço for editado antes do upload, mas que casos em que o documento já foi enviado seguirão o fluxo normal para evitar retrabalho técnico complexo ([00:55:58](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.8ssbq4xu2bmp)). Erika Miwa Takahama expressou preocupação sobre o alinhamento com stakeholders, e a equipe concordou em testar o cenário rigorosamente para evitar falhas ([00:56:47](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.2pcp8bxyjg6l)).

-----

**Verificação de variáveis de alteração e controle na esteira de coleta**: Vinicius Rodrigues e Marcelo Rodrigues (Marcelinho) discutem o tratamento para quando uma operação estiver parada na etapa de coleta, estabelecendo que se houver detecção de alteração na variável de dirt, a etapa de coleta deve ser cancelada e a operação retornará ao início da cadeia, alinhada à política de isenção. Vinicius Rodrigues argumenta que o mesmo procedimento não deve ser feito na análise de comprovantes para evitar complexidade, visto que a pessoa analista pode já estar trabalhando no caso ([00:58:30](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.qvvljjhatwat)). Ronaldo Dias corrobora que o cancelamento nem sempre resolve nessa fase, pois o trabalho pode já estar em andamento. Marcelo Rodrigues (Marcelinho) e Vinicius Rodrigues concordam que o controle de qualidade (QC) atua como um grande guardião para verificar pendências antes de habilitar novas tarefas ([00:59:29](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.93fn8b3gssni)).

-----

**Bloqueio de edição a partir da pendência do controle de qualidade**: Marcelo Rodrigues (Marcelinho) sugere que, no momento em que o controle de qualidade muda para o status de pending, a operação não deve mais permitir edições para evitar problemas operacionais. Vinicius Rodrigues concorda com a medida. Ronaldo Dias avalia que essa mudança coincide com o fechamento de pasta e não aparenta ser um problema ([01:00:23](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.tg864a35f8l8)). Marcelo Rodrigues (Marcelinho) aponta que as dificuldades surgem porque a atividade comercial é fluida e de ponta a ponta, o que torna difícil criar uma tarefa controlada que possa surgir a qualquer momento ([01:01:11](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.9kge83p5271)).

-----

**Arquitetura do orquestrador e emissão de etapas**: Luiz Morais questiona se parte do processo de orquestração estaria sendo executada pelo executor, ao que Vinicius Rodrigues esclarece que todas as caixas e condições ocorrem no orquestrador ([01:01:11](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.9kge83p5271)). Marcelo Rodrigues (Marcelinho) explica que o orquestrador utiliza variáveis em memória e que o único ponto de atenção é que, toda vez que uma gravação for realizada (como um endereço), é obrigatória a emissão de uma etapa (step), caso contrário a alteração passa despercebida. Luiz Morais e Marcelo Rodrigues (Marcelinho) alinham que o comando de gravação refere-se ao registro de operações executadas ([01:02:07](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.xwg68rio2sma)).

-----

**Trade-off de implementação e salvamento do diagrama**: Vinicius Rodrigues aborda o trade-off técnico da solução, ponderando que a abordagem ideal original seria reagir ao evento de lap atualizada, mas optou-se por seguir diretamente no front-end inicialmente por questões de custo, embora a solução ideal traga maior escalabilidade. Luiz Morais e Vinicius Rodrigues concluem que o desenho final atende às necessidades do processo. Por fim, Vinicius Rodrigues responde a Erika Miwa Takahama informando que é possível salvar o diagrama em formato SVG para que ferramentas possam realizar a leitura ([01:02:58](https://docs.google.com/document/d/1TMruG7xXicGXYv5hYksTSx56GaGHc2RsfyQjCuu9k4M/edit?ouid=108913238464406425154#heading=h.u5ss8fc8zja8)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=8J3dFT8Uhfun-j2TED-mDxISOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 16, 2026

## **\[Orchestration\] Refinamento Técnico - Transcrição**

### **00:00:04**

  

**Tatiana Nogueira:** Eu tô desde sexta-feira para ler a tradou, que ela falou alguma coisa de registro do lead no origination border após aprovação em crédito. É uma trade. Ela mandou na quinta,

**Ronaldo Dias:** Eh,

**Tatiana Nogueira:** na verdade.

**Ronaldo Dias:** tá.

**Tatiana Nogueira:** Eu vi que respondeu.

**Ronaldo Dias:** Isso aí. Quer um resumo rápido?

**Tatiana Nogueira:** Lad em análise de crédito manual. Rone. Quero.

**Ronaldo Dias:** Quer um resumo rápido? Vamos lá.

**Tatiana Nogueira:** Uhum.

**Ronaldo Dias:** como que como tá funcionando hoje o o a o momento que a IA entende que ela precisa atuar.

**Tatiana Nogueira:** Hum

**Ronaldo Dias:** Ela basicamente tá olhando para status do lead. Se o lead está ativo, ela atende.

**Tatiana Nogueira:** hum.

**Ronaldo Dias:** Se o lead não está ativo, ela não atende. O ponto é, hoje isso não era uma dor tão grande,

**Tatiana Nogueira:** Que a gente não tratava Gron.

**Ronaldo Dias:** porque Exato. O lead ele basicamente ele entrava na na análise de crédito. Se ele fosse negado, ele já era descartado. Então,

**Tatiana Nogueira:** Hum.

  
  

### **00:01:02**

  

**Ronaldo Dias:** se mesmo o cliente tentasse interagir com a IA, ela já veria que é um descarte. Então,

**Tatiana Nogueira:** Uhum.

**Ronaldo Dias:** isso problema. Porém, com a entrada do Grayzone, eh, o lead passa a ficar ativo, ainda que ele não esteja aprovado.

**Tatiana Nogueira:** Hum.

**Ronaldo Dias:** E aí gera um efeito

**Tatiana Nogueira:** E a Iá não sabe tratar. Mas o que que a Iá poderia fazer para tratar um lead Gray? Porque ele precisa que passe pela mesa, certo? No máximo ele falaria, ó, sua proposta está em análise, né?

**Ronaldo Dias:** eh sim. E aí o ponto que ela trouxe de questionamento é que isso não deveria estar,

**Tatiana Nogueira:** Boa tarde,

**Ronaldo Dias:** esse cultur não deveria estar na IA. A provocação dela é que a gente deveria gerenciar isso do nosso lado, eh,

**Tatiana Nogueira:** mas como é que eu vou saber? Tá na EA.

**Ronaldo Dias:** para saber que pode atender ou não.

**Tatiana Nogueira:** Aí ela tem que transbordar pra gente falando.

**Vinicius Rodrigues:** No.

**Tatiana Nogueira:** Não,

**Ronaldo Dias:** Eh, acho que poderia mandar uma marcação pro pro paraa Iá dizendo que agora tá lá.

  
  

### **00:01:58**

  

**Ronaldo Dias:** Esse é um lead apto para ser atendido pela IA.

**Tatiana Nogueira:** é, mas assim, aí a senhora não vai conseguir atender,

**Ronaldo Dias:** Eu

**Tatiana Nogueira:** né? vai conseguir falar ao vivo. Sua proposta tá em análise. Em breve você receberá um retorno.

**Ronaldo Dias:** não sei o que acontece. Eu não sei o que acontece na esteira antiga quando não é legível para Iá e o cliente manda mensagem.

**Tatiana Nogueira:** Eu vou perguntar para pra Isa nessa tradera atual, né?

**Luiz Morais:** É sobre o endereço.

**Tatiana Nogueira:** É um bom ponto.

**Luiz Morais:** É, tem relação com o endereço?

**Ronaldo Dias:** Não, não é,

**Tatiana Nogueira:** Não,

**Ronaldo Dias:** é o momento que a,

**Tatiana Nogueira:** é dois anos.

**Ronaldo Dias:** que a IA tá atendendo o cliente, eh, quando ele toma, ele tá no GR zone de crédito, porque o cliente já tem cliente que já começa a conversar, falar com a IA e o Lid ainda não foi aprovado. Aí a I começa a tentar, ela é treinada pr falou com ela, ela tenta simular, ela entende que o começo é simulação, só que aí às vezes ela, se deu grezone, ela não consegue simular nenhum cenário provavelmente com esse cliente.

  
  

### **00:02:52**

  

**Luiz Morais:** Entendi. É porque o Gustavo Nolasco tava questionando exatamente a mesma coisa.

**Ronaldo Dias:** Aí é controlar.

**Tatiana Nogueira:** M.

**Luiz Morais:** devia passar para motores outra coisa que tá sendo feito pela IA relativ endereço.

**Ronaldo Dias:** Boa.

**Tatiana Nogueira:** minut.

**Ronaldo Dias:** Mais um dá só mais um minutinho. Marcelinho tava com a gente na outra.

**Vinicius Rodrigues:** Inclusive, eh, enquanto tá em GR zone, a gente nem pode simular porque os inventadores ainda não foram definidos, né? Porque de quando se deu grisone no motor, a soberania passa a ser da mesa. Então a gente não pode entregar para ele uma simulação baseada em limitadores que a mesa ainda não definiu, principalmente baseado no na análise de risco que ela faz. Se for taxista Uber, ela desce o LTV. Então teria uma cara expectativa mais à frente depois que os limitadores fossem sobrescritos, né?

**Ronaldo Dias:** É, principalmente nesse caso que deu GRON, porque é bem possível que aconteça algum tipo de de mudança de limite,

**Vinicius Rodrigues:** Sim.

**Ronaldo Dias:** né?

**Vinicius Rodrigues:** Só para eh uma coisa, Ronaldo, eh dá pra gente saber que tá em GR zone, porque na Lap, né, a gente tem um subcurso de crash análisis e aí fica com status de GRON, ele só assume de reject depois que passa pela mesa.

  
  

### **00:04:09**

  

**Vinicius Rodrigues:** Eh, não sei se se acredito que a IA usa o MCP da LAP, né, mas eles têm esse sumo para decidir se a IA o que vai o que a IA vai responder, né?

**Ronaldo Dias:** É, mas acho que o o ponto deles conseguirem é fato.

**Vinicius Rodrigues:** Tranquilo.

**Ronaldo Dias:** Acho que a questão mais que ela trouxe ali, pelo que eu entendi, tá? É uma questão de governança e responsabilidade. Se esse controle deveria continuar lá com eles ou se deveria ser algo que fique do lado da BU e

**Vinicius Rodrigues:** Uhum.

**Ronaldo Dias:** a gente sinaliza que aquele lead tá pronto para ser atendido pela IA.

**Vinicius Rodrigues:** Hum. Tem que

**Ronaldo Dias:** É um ponto que depende, tá, da ótica. Eu não vejo um problema eles fazerem lá do jeito que você falou. Eh, o ponto da governança, ele fica mais latente para mim no cenário que tá na na esteira antiga, porque lá tem as duas coexistindo. Tem o lead que eles direcionam puramente paraa IA e a IA sabe que pode atender a partir daquele ponto e o lead que fica eh restrito a consultor.

  
  

### **00:05:13**

  

**Vinicius Rodrigues:** Угуm.

**Ronaldo Dias:** Hoje na Estela Nova todo mundo é Iá, não existe esse perfil que vai pro consultor eh exclusivamente. Então é um ponto para se pensar aqui. Será que realmente se a gente for nessa linha faz sentido esse overhead da gente criar uma marcação aqui do nosso lado, dizendo que o lead tá apto para ser atendido pela IA, sendo que no fim do dia todo o lead vai ser atendido pela IA.

**Vinicius Rodrigues:** Uhum. Tá. É, se fazer um paralelo com o consultor comercial que carteriza esse lead nesse intervalo de tempo que tá em greyzone, ele sabe que o lead tá em GR zone, né? O consultor sabe que o lead tá tá na mesa e aí ele não faz nada ou não sei como é que ele

**Ronaldo Dias:** É,

**Vinicius Rodrigues:** interage ali com o cliente. Então,

**Ronaldo Dias:** o ideal acho que era falar no máximo que o lío dele tá em análise, né? Acho que uma resposta padrão ali,

**Vinicius Rodrigues:** sim,

**Ronaldo Dias:** ó. O sorista tá sendo seu sua sorista tá sendo analisada.

  
  

### **00:06:03**

  

**Ronaldo Dias:** Não tenho mais detalhes para te passar.

**Vinicius Rodrigues:** sim. Boa, bom ponto. Até porque na esteira antiga a carterização para para comercial só acontece depois que o lí aprovado em crédito. E a e a e a o evento aprovado em crédito, ele tem duas fontes. Ou ele foi aprovado automaticamente ou ele foi aprovado pela mesa. E aí depois disso que a gente leva o lead pro o lead pro surprise comercial. Então, na na teoria,

**Ronaldo Dias:** É,

**Vinicius Rodrigues:** né, um comercial só carteiriza um lead que já foi aprovado tanto tanto automaticamente quanto manualmente.

**Ronaldo Dias:** então eu tenho uma uma hipótese aqui. Eu acho que o cliente manda mensagem fica no limbo até ele ser aprovado. Certeza. Certeza. Mas talvez é o que me parece, porque nesse caso não vai para CX,

**Vinicius Rodrigues:** Ja.

**Ronaldo Dias:** que o número é diferente. Se a IA não responde na esteira antiga e o consultor também não, porque ele carteriza mais tarde, o cliente manda mensagem, talvez o máximo que ele vai receber uma resposta automática configurada no número ali do WhatsApp que eu não sei se tem,

  
  

### **00:07:05**

  

**Vinicius Rodrigues:** Sim, um bom ponto.

**Ronaldo Dias:** mas é vale a gente entender como tá na antiga ali também. pode direcionar um pouco decisão. Mas boa, turma, eh, refinamento de hoje tem um tema específico ou vocês queriam aproveitar pra gente avançar em edição em algum outro ponto ou tem algum outro tema de refinamento?

**Marcelo Rodrigues (Marcelinho):** Eh, acabei de atualizar lá, tá? Eles meregiaram JPR tava em automático,

**Vinicius Rodrigues:** Você

**Marcelo Rodrigues (Marcelinho):** agora tá valendo.

**Ronaldo Dias:** Boa.

**Marcelo Rodrigues (Marcelinho):** Então,

**Ronaldo Dias:** Então agora nome,

**Marcelo Rodrigues (Marcelinho):** agora a gente pode ir pro próximo tópico.

**Ronaldo Dias:** email, telefone tá editável por todo mundo.

**Marcelo Rodrigues (Marcelinho):** Isso

**Ronaldo Dias:** Boa.

**Vinicius Rodrigues:** acha que dá para falar de endereço, Marcelin? esse refim.

**Marcelo Rodrigues (Marcelinho):** é, acho uma boa. Acho que dá para explorar, né? Ah,

**Vinicius Rodrigues:** É até,

**Marcelo Rodrigues (Marcelinho):** você já tinha levantado um bocado de coisa, né,

**Vinicius Rodrigues:** é,

**Marcelo Rodrigues (Marcelinho):** V?

**Vinicius Rodrigues:** acho que já tá, já tá redondo, assim,

**Marcelo Rodrigues (Marcelinho):** Угу.

**Vinicius Rodrigues:** agora é mais a gente eh abstrair as regras que a gente levantou e pensar de como e como levar isso pro código.

  
  

### **00:08:05**

  

**Vinicius Rodrigues:** Foi aquele papo que a gente teve ali na no fim da sexta, mas acho que a ideia tá redonda ali, o desenho. Ô, oi, Tati.

**Tatiana Nogueira:** Eu vou precisar de para outra, mas acho que eu consigo voltar depois. Eu só lembrei de uma iniciativa. Eh, eu passei para hoje de manhã pro R, né, as prioridades da semana, que geralmente eu e o Renan a gente manda, né, daí ela não tava mandando. Eh, eu coloquei a parte da edição mesmo, né, e, eh, discovery da parte de renda, né, de edição de renda e continuar com garantidor ali. Mas se vocês falarem, tá, vamos parar garantidor, é uma é uma opção também, tá? Aí vocês definem aí, me avisa. Só que eu lembrei de uma que a gente não pôs na lista, Rô, eh, a segmentação, as flags lá,

**Ronaldo Dias:** Eh, eu tentaria cozinhar pelo menos essa semana essa segmentação aí, Tati.

**Tatiana Nogueira:** tá? Vamos falar disso amanhã então lá com o pessoal de motores para ver se dá para cozinhar,

**Ronaldo Dias:** Tá? Eh, e aqui para essa semana eu colocaria top um

  
  

### **00:09:05**

  

**Tatiana Nogueira:** tá bom?

**Ronaldo Dias:** edição. E se não tiver como paralelizar a edição entre a gente que tá atuando ali, aí sim eu avançaria com alguma coisa do garantidor.

**Tatiana Nogueira:** Isso.

**Ronaldo Dias:** senão eu tentaria full edição,

**Tatiana Nogueira:** Fechado.

**Ronaldo Dias:** porque não sei sua opinião,

**Tatiana Nogueira:** Concordo.

**Ronaldo Dias:** mas é melhor garantir que a gente fechea o mês com edição mais

**Tatiana Nogueira:** Ah, ligados.

**Ronaldo Dias:** redondo possível do que não ter edição e ter o garantidor

**Tatiana Nogueira:** Uhum. Isso porque eu já deixei alinhado ali com É,

**Ronaldo Dias:** ou dois pássaros na mão voando,

**Tatiana Nogueira:** eu já deixei alinhado com a Gabi,

**Ronaldo Dias:** que é dos,

**Tatiana Nogueira:** com Forcano que tudo bem se garantidor d uma segurada,

**Ronaldo Dias:** tá?

**Tatiana Nogueira:** tá? Eu vou para outra, mas daí eu volto. Eh,

**Vinicius Rodrigues:** Tá.

**Tatiana Nogueira:** deixa eu ver o Luiz só rapidinho.

**Vinicius Rodrigues:** Só só um ponto passar na frente,

**Tatiana Nogueira:** Hum.

**Vinicius Rodrigues:** Luiz. Eh, crédito, só falta, só falta o review dos PRs, tá? E aí,

**Tatiana Nogueira:** Ah,

  
  

### **00:09:52**

  

**Vinicius Rodrigues:** assim que der bom,

**Tatiana Nogueira:** eu nem olhei a tradu aquela.

**Vinicius Rodrigues:** então, assim que der bom,

**Tatiana Nogueira:** Vai naquele outro caminho,

**Vinicius Rodrigues:** dá para Posso ligar,

**Tatiana Nogueira:** tá bom?

**Vinicius Rodrigues:** né? Só para confirmar.

**Tatiana Nogueira:** Pode,

**Vinicius Rodrigues:** Ah, beleza.

**Tatiana Nogueira:** pode sim.

**Vinicius Rodrigues:** Só esperar o review já e já liga, então.

**Tatiana Nogueira:** Tá,

**Vinicius Rodrigues:** Valeu. Até mais.

**Tatiana Nogueira:** valeu. Ô Luiz, precisa ouvir o que você vai falar,

**Luiz Morais:** Não.

**Tatiana Nogueira:** então tá bom,

**Luiz Morais:** Eh, pode ir.

**Tatiana Nogueira:** vou fugir então.

**Luiz Morais:** Tranquilo.

**Tatiana Nogueira:** Valeu. Depois eu volto.

**Luiz Morais:** Valeu.

**Vinicius Rodrigues:** C

**Luiz Morais:** É só para registrar, pessoal, que aqu eu tô fazendo algumas tesques de edição. Agora mesmo eu peguei uma tava comentando com ele, mas é que lá não tem como avançar, eu toco lá no garantidor, viu?

**Marcelo Rodrigues (Marcelinho):** Boa.

**Ronaldo Dias:** Não fechou. Vamos nessa linha. Se não tiver o que o que avançar o travamos aí, não dá paraar. Não adianta tentar colocar todo mundo para fazer se não tem tarefa, né?

  
  

### **00:10:37**

  

**Ronaldo Dias:** Aí a gente avança no no outro tema.

**Luiz Morais:** É, daria para ficar fazendo drafts aqui no das outras edições, mas pode ter muito retrabalho. Acho que não compensa e também não acelera muita coisa.

**Marcelo Rodrigues (Marcelinho):** É, ficou pior.

**Ronaldo Dias:** Eh,

**Luiz Morais:** M.

**Marcelo Rodrigues (Marcelinho):** É,

**Ronaldo Dias:** Eh

**Marcelo Rodrigues (Marcelinho):** ah, só pra gente repassar aqui, é que eu acho que algumas coisas eh como que a gente tá conduzindo, né? A gente inverteu aqui a ordem, a gente tá priorizando o que é mais que entrega mais valor e o que é mais simples, né, de fazer do ponto de vista de de complexidade do refluxo, né? Então, o que a gente fez aqui, ele só reabre no youror customer,

**Luiz Morais:** Tirar logo da fila,

**Marcelo Rodrigues (Marcelinho):** né?

**Luiz Morais:** né?

**Marcelo Rodrigues (Marcelinho):** Já tá lá. É isso. É isso, exatamente. Mas aí a estrutura ela já vai ser reaproveitada nos outros, tá? O de dados pessoais aqui de endereço é um ponto que a gente não tem hoje.

  
  

### **00:11:24**

  

**Marcelo Rodrigues (Marcelinho):** A gente precisa fazer cancelamento da teste de collect collecting, né?

**Vinicius Rodrigues:** Mais ou menos, né?

**Marcelo Rodrigues (Marcelinho):** A gente precisa

**Vinicius Rodrigues:** É, vai depender do depender de algumas decisões aqui que a gente pode tomar, mas potencial potencialmente não,

**Marcelo Rodrigues (Marcelinho):** pode falar. Оп.

**Vinicius Rodrigues:** mas eu mostro o desenho mais tarde. Mas potencialmente sim, vai ter que cancelar.

**Ronaldo Dias:** É porque eu a gente poderia, eu acho que uma vez que o endereço tá validado, pode Sei que alguém queira trocar, mas a gente já tá falando de um N muito menor de pessoas que talvez queira fazer isso. Eh, mas muito provavelmente a gente já abre a tarefa de coleta cedo,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Ronaldo Dias:** porque o lead sai do motor, a gente já roda a política de isenção de residência. Então, é bem provável que ele já tenha eh a tarefa aberta no momento que ele chegou numa etapa onde ele consiga editar isso.

**Marcelo Rodrigues (Marcelinho):** Exato.

**Ronaldo Dias:** Да.

**Marcelo Rodrigues (Marcelinho):** E é por isso que a gente tem que mandar um cancel lá, né?

  
  

### **00:12:26**

  

**Marcelo Rodrigues (Marcelinho):** Até porque, tipo, senão vai ficar sempre aberta aquela tarefa lá e o cliente vai se atrapalhar. Eu tenho que fazer isso aqui na tela. sendo que às vezes ele até foi isento já e passa batido, né? arvestador não tá nem olhando. M.

**Vinicius Rodrigues:** Mas é é tá. É, é porque tem tem talvez tenha uma forma de de não deixar tesque pendente enquanto a gente, por exemplo, tá rodando uma política de isenção, que é aquele lance lá que eu tava conversando com você, Marcelin de a gente vai a todo momento ali no workflow original verificar se tá sujo, né? Eh, e aí a gente ali nos baseado nos checkpints onde a gente vai fazer isso, eu pensei numa forma aqui onde não tem essa tesque de coleta eh eh aberta sem necessidade, sabe? Talvez aí já facilita um pouco o escopo. Quer que eu mostre o desenho mais fácil, né?

**Marcelo Rodrigues (Marcelinho):** por favor.

**Ronaldo Dias:** Acho que é mais fácil porque acho que o tema da vez aqui é esse.

  
  

### **00:13:26**

  

**Marcelo Rodrigues (Marcelinho):** Acho que é mais fácil.

**Vinicius Rodrigues:** É.

**Marcelo Rodrigues (Marcelinho):** Ah.

**Vinicius Rodrigues:** Bora lá. Aí, beleza, vamos lá. Eh, então, eh, o que tá aqui, tá, foi baseado numa conversa que a gente teve com com alguns consultores comerciais e com a ta de formalização. Então, hoje na dele, eu falei mais cedo, né, de que a gente tá preocupado em só monitorar as edições que acontecem antes do QIC, depois que o Elite passou pelo QIC. teoricamente já tá e já tá no âmbito de formalização e não não vai terá terá edição, né? Então, qual que é a ideia aqui? Eh, inicialmente quando o leite é criado, ele já é ele já passa pela política de isenção. Se ele for isento, ele vem direto para cá,

**Ronaldo Dias:** Так.

**Vinicius Rodrigues:** que é lá pro ponto onde a gente tenta, mescla todos os as análises de documentos antes de mandar para QIC. Então ele fica parado aqui um tempo enquanto todas as análises estão sendo feitas. Caso contrário, né, caso ele não seja caso ele não seja isento, aí a gente vai pra coleta e da coleta sempre cai paraa análise do comprovante via backofice.

  
  

### **00:14:36**

  

**Vinicius Rodrigues:** E aí que que a gente tava imaginando? Eh, a gente vai ter alguns checkpoints ali no nosso workflow que a gente sempre vai parar para olhar se tá sujo. O sujo é é que tem uma que tem uma a gente identificou que tem um os dados foram alterados, os dados de endereço. E aí, qual que é a ideia? Eh, se a gente identificar que tá que tem que tem um dado sujo antes de antes de de a gente abrir a tesque de coleta, que que a gente pode fazer aqui? A gente nem abre a tesque de coleta e já reprocessa a cadeia de endereço. Então, a gente cancela essa chain, né? A gente para por aqui e abre nova e inicia novamente, começando pela pela análise automática. Então, do ponto de vista do cliente, nada mudou. Beleza? Eh, outro ponto onde que a gente pode pode identificar que houve alteração é aqui depois da depois depois da coleta, depois da coleta, eh, a gente combinou que o que a gente entendeu ali com comercial, tá?

  
  

### **00:15:38**

  

**Vinicius Rodrigues:** Eh, não tem problema a gente a gente identificar que tem um dado sujo aqui depois da coleta e mandar pra formalização, porque o que vai acontecer? O que vai acontecer é que formalização vai potencialmente receber o endereço diferente daquilo que tá no comprovante. E aí o que ela pode fazer é o seguinte, se o comprovante eh tá no endereço do cliente, tá certo? A própria analista de formalização aqui na análise de comprovante, tá? Ela pode alterar os dados ali eh, na os dados de endereço para ficarem eh coerentes com o que tá eh no comprovante.

**Ronaldo Dias:** Ela corrige com base no comprovante,

**Vinicius Rodrigues:** Perfeito.

**Ronaldo Dias:** que é o que vale.

**Vinicius Rodrigues:** É o comprovante que vale. Exato.

**Luiz Morais:** Pessoal,

**Vinicius Rodrigues:** É o comprovante que vale.

**Luiz Morais:** rapidinho, desculpa interromper. Eh, vou atrás também. Vocês se importam se gravar?

**Vinicius Rodrigues:** Não tem problema.

**Ronaldo Dias:** Não, acho que era, na verdade, era bom, né?

**Luiz Morais:** Pronto.

**Ronaldo Dias:** Aí foi.

**Vinicius Rodrigues:** Oi. Valeu. Então, eh, só recapitulando esse cenário aqui, né, que é o cenário onde a gente identificou que teve uma mudança eh de dados depois que o documento já foi coletado.

  
  

### **00:16:52**

  

**Vinicius Rodrigues:** Então, vai cair pro analista e esse analista só vai atualizar o endereço no backoffice de acordo com o que tá no comprovante. Então, hoje eles já fazem isso, tá? Eh, se se por acaso o endereço que o cliente colocou na Lid Form eh tiver diferente do que ele do que ele manda no comprovante, ele já faz ele já faz essa alteração, porque o que manda é o comprovante, então tá OK. Eh, beleza. Mas o que pode acontecer é do analista pendar. Quando ele pendar, a gente vai passar pela pela mesma checagem aqui de dado sujo. Se o dado tiver sujo na tratativa do pendenciamento, que que a gente pode fazer? A gente pode reprocessar toda a cadeia novamente. Por quê? Porque na teoria a gente vai reprocessar aí, a análise e novamente vai voltar pro mesmo ponto que é o de coleta. Do ponto de vista do cliente, nada mudou. O que a gente fez aqui nesse nesse cenário é que a gente tá garantindo que, pô, como tem um dado novo de endereço, eu vou reexecutar porque pode ser que esse lento e eu Sens.

  
  

### **00:17:58**

  

**Vinicius Rodrigues:** precisa abrir essa essa análise de coleta. Se não tiver dado sujo, se não tiver um dado novo de endereço, a oenciamento para pro pro cliente acontece normalmente. E aí, eh, beleza? E aí ele fica nesse nesse mecanismo aqui até ele convergir, que ele até ele conseguir ser aprovado ou ser isento. Pode falar, Ronaldo?

**Ronaldo Dias:** Posso tirar uma dúvida rapidinho?

**Vinicius Rodrigues:** Pode sim.

**Ronaldo Dias:** Eh, é mais esse primeiro, a primeira checagem ali de do sujo, né?

**Vinicius Rodrigues:** Okay.

**Ronaldo Dias:** Aqui está trazendo um cenário de a gente verificaria antes de abrir a coleta, né? É, aqui é o cenário de, sei lá, por alguma razão, a, o clientou antes da gente ter aberto o step novo.

**Vinicius Rodrigues:** Perfeito.

**Ronaldo Dias:** Na prática, o que eu imagino que deve acontecer, só para ver se tá coberto,

**Vinicius Rodrigues:** Uhum.

**Ronaldo Dias:** eh, é o cliente enviar depois do step estar aberto, enquanto ele ainda está pending. Acho que esse é o mais provável de acontecer.

**Marcelo Rodrigues (Marcelinho):** Exato. É muito comum.

**Vinicius Rodrigues:** O o cliente enviar o quê?

  
  

### **00:19:06**

  

**Ronaldo Dias:** Não, desculpa. o o consultor alterar o endereço do cliente depois do step já estar aberto,

**Vinicius Rodrigues:** Aham.

**Ronaldo Dias:** depois do step pending.

**Vinicius Rodrigues:** Uhum.

**Ronaldo Dias:** E aí, eh, eu não sei se tá se contemplaria no próximo ali, porque eu acho que é é um é um use case diferente,

**Vinicius Rodrigues:** N.

**Ronaldo Dias:** porque nesse caso que você tinha comentado do segundo cheque, o cliente teria feito o envio do documento. Nesse caso, o cliente ele pode ter um pending do da coleta, eh, ele pode ter rodado isenção de de endereço e ele pode ter sido insento. Aí ele, só que aí continuaria aberto o step de coleta ainda, né? Nesse caso,

**Vinicius Rodrigues:** Então, deixa eu deixa eu ver se entendi a o ponto é inclusive quando você começou falar, eu já identifique esse esse trechinho aqui, ele é muito rápido, né?

**Ronaldo Dias:** isso

**Vinicius Rodrigues:** Porque do momento que a roda a gente roda a isenção para abrir a step de coleta, pô, é o tempo da gente executar a política. Então, a chance de ter uma alteração de dados ali é muito curto.

  
  

### **00:20:04**

  

**Vinicius Rodrigues:** Então, talvez isso aqui fique só com uma garantia de que é um checkpoint, mas a gente talvez removê-lo não vai fazer a diferença aqui no fluxo.

**Ronaldo Dias:** eu acho que é Mas se sei lá,

**Vinicius Rodrigues:** Agora

**Ronaldo Dias:** reprocessamos algo, ficou represado isso aqui, não conseguiu rodar e a gente tá reecutando depois de um tempo, aí pode ter mudança.

**Vinicius Rodrigues:** pode ser bom ponto.

**Ronaldo Dias:** Acho que aí pode acontecer.

**Vinicius Rodrigues:** Bom ponto. O tempo entre dois steps pode ser muito rápido no cenário feliz ou muito demorado em

**Ronaldo Dias:** É,

**Vinicius Rodrigues:** em numa numa retenção.

**Ronaldo Dias:** ou pode levar um final de semana no cenário infeliz.

**Vinicius Rodrigues:** Bom ponto aí. O ponto que você trouxe é o seguinte, Ronaldo. Eh, então ele vai abrir a step de coleta, o cliente vai vai eh anexar o documento e depois

**Ronaldo Dias:** Não, nesse caso ele não anexou,

**Vinicius Rodrigues:** disso ah,

**Ronaldo Dias:** ele só alterou o endereço.

**Marcelo Rodrigues (Marcelinho):** No,

**Vinicius Rodrigues:** ele não ele não anexou. Ah, não, mas aí vai funcionar porque veja bem o que acontece na prática, tá?

  
  

### **00:20:54**

  

**Vinicius Rodrigues:** eh um cenário onde ele não anexou e teve alteração do comercial, é porque o comercial já tá em contato com ele. E aí o que vai o que vai acontecer é o consultor comercial editando os dados para para corrigir os dados com com dado que o cliente forneceu. E aí o próprio consultor comercial vai orientar o cliente a fornecer o comprovante respectivo à aqueles novos dados.

**Ronaldo Dias:** é que ele poderia

**Marcelo Rodrigues (Marcelinho):** Não, mas ele pode ser isento. Na maioria do cenário ele vira isento quando troca endereço.

**Vinicius Rodrigues:** Mas mas veja bem, mas eh Ah, tá. Aí vocês vem aqui uma forma de de não derivar esse lead pra

**Marcelo Rodrigues (Marcelinho):** M.

**Vinicius Rodrigues:** backofice.

**Ronaldo Dias:** de eu não ter que enviar um comprovante para um cliente que não precisaria, porque vamos imagina o cenário, a gente tem aquele, eu sei que a gente talvez tá resolvendo o problema no lugar errado,

**Vinicius Rodrigues:** Aham.

**Ronaldo Dias:** mas a gente tem aqueles casos de CP que é para uma cidade toda lá no leador que o pessoal não preenche o endereço completo.

  
  

### **00:21:45**

  

**Ronaldo Dias:** a gente tem o CEP, que é o CEP da cidade toda e o número. Eh, quando o consultor pegar esse cliente aqui, se ele digitar o endereço correto desse cliente, há uma grande chance dele ficar insento. Só que aí o step de coleta já vai est aberto, provavelmente.

**Vinicius Rodrigues:** Bom ponto. Entendi. Nesse caso, o o que o que a gente vai desperdiçar, por exemplo, se a gente não fizer nada e deixar seguir, o que vai acontecer é a gente gastar tempo com analista de formalização, tendo que analisar o documento que não precisaria, certo?

**Ronaldo Dias:** É,

**Vinicius Rodrigues:** O despedício que é esse.

**Ronaldo Dias:** é gerando uma, é, gerando um atrito com o cliente de enviar algum comprovante,

**Vinicius Rodrigues:** Ah, os dois, na verdade, né? Bom,

**Ronaldo Dias:** né?

**Vinicius Rodrigues:** bom ponto.

**Luiz Morais:** Nesse cenário não pode só cancelar o step de coleta, né?

**Ronaldo Dias:** É que acho que o a solução do Vin tava tentando evitar. Isso que eu tô vendo,

**Vinicius Rodrigues:** É.

**Ronaldo Dias:** se a gente consegue de algum jeito evitar o cancelamento.

  
  

### **00:22:35**

  

**Vinicius Rodrigues:** É, nesse caso aqui não vai rolar, vai ter que cancel.

**Ronaldo Dias:** Mas e se a gente completar ele?

**Marcelo Rodrigues (Marcelinho):** Ah,

**Ronaldo Dias:** O de coleta é a mesma coisa que cancelar,

**Marcelo Rodrigues (Marcelinho):** mas é tanto faz. É,

**Ronaldo Dias:** né?

**Luiz Morais:** É tudo faz,

**Ronaldo Dias:** Eu tô falando de completar,

**Luiz Morais:** né? Yeah.

**Marcelo Rodrigues (Marcelinho):** é o cancelar não é uma dor.

**Ronaldo Dias:** a mesma coisa que cancelar, né?

**Marcelo Rodrigues (Marcelinho):** Acho é só uma coisa nova que a gente tem que fazer.

**Vinicius Rodrigues:** Ô,

**Marcelo Rodrigues (Marcelinho):** Acho que é de dor,

**Vinicius Rodrigues:** mas eh aí,

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** mas vem um ponto, vem um ponto importante aqui, Marcelinho, hoje que que como que a gente sabe que houve um DIF? A gente sabe que houve um DIF quando a gente recebe um sinal, certo? E aí antes da gente processar aquele sinal, a gente verifica se o dado tá sujo.

**Marcelo Rodrigues (Marcelinho):** Mas dif do quê?

**Vinicius Rodrigues:** Então falei DIF, eh, DT dado sujo.

**Marcelo Rodrigues (Marcelinho):** Ah, desculpa.

  
  

### **00:23:13**

  

**Vinicius Rodrigues:** É, desculpa.

**Marcelo Rodrigues (Marcelinho):** Ah,

**Vinicius Rodrigues:** Então,

**Marcelo Rodrigues (Marcelinho):** que susto.

**Vinicius Rodrigues:** então como é que a como é que a gente é como é que a gente monitora e esse dado sujo?

**Marcelo Rodrigues (Marcelinho):** Achei que era o outro.

**Vinicius Rodrigues:** A gente recebe um sinal ali para aquele para aquele falou que a gente tá.

**Marcelo Rodrigues (Marcelinho):** Угуm.

**Vinicius Rodrigues:** E antes da gente processar aquela step, aquele sinal, a gente verifica se o dado tá sujo. Então a gente é, a gente não fica, a gente fica fazendo pulling no dado. A gente ele, a gente geralmente sabe que o dado tá sujo através de um sinal de um, que uma step foi concluída ou um sinal de uma step atualizada. Aqui para esse cenário, eh, o o a step tá pendem, então a gente não tá recebendo nada, naquele meia. Como que a gente vai saber que o dado tá sujo sem ter um avanço na esteira? Entendem? que tipo, a este não vai avançar e ao mesmo tempo a gente tem que reagir a um dado que já tá sujo.

  
  

### **00:23:55**

  

**Marcelo Rodrigues (Marcelinho):** Complicou. Ha.

**Ronaldo Dias:** بس

**Vinicius Rodrigues:** Aí, aí muda um pouco o mecanismo que a gente tava adotando aqui. He.

**Marcelo Rodrigues (Marcelinho):** Sim.

**Luiz Morais:** Então, acho que deve resolver o problema conceitualmente. Agora, performaticamente, ele pode acabar fazendo mais consultas do que necessárias, consultas pesadas, né? não é a versão arquitetural melhor as performáticas, né? Acho que talvez temporariamente pode até usar como abordagem para resolver o problema, mas com o tempo pode ficar enchando a performance, essas consultas para ver se tá limpo, fica pesada demais.

**Vinicius Rodrigues:** Sim, é o que a gente tá querendo evitar, né? Por isso que a gente só reage a step quando o sinalzinho chega, né? É um um hook, né? É, é o contrário, pô. Mas é verdade.

**Luiz Morais:** Mas se a opção mais performática for demorar, essa opção aí, eu acho que agora não seria uma agressora não. M.

**Ronaldo Dias:** Mas pensando aqui,

**Marcelo Rodrigues (Marcelinho):** É, mas acho que o problema é outro, não é? Desculpa falar

**Ronaldo Dias:** eh, pensando aqui, talvez eu vou, talvez eu vou jogar pro caminho, pro outro caminho.

  
  

### **00:25:00**

  

**Ronaldo Dias:** O, a gente já tá falando, eu esqueci o nome do termo que você, que o que o Vini usou ali, né? O Não,

**Marcelo Rodrigues (Marcelinho):** quando sujo.

**Ronaldo Dias:** não é o pacotinho de workflow de de Não, não, workflow de de a cadeia de tarefas, né,

**Vinicius Rodrigues:** Isso.

**Ronaldo Dias:** do compante de residência.

**Vinicius Rodrigues:** Aham.

**Ronaldo Dias:** Na prática, a gente tem um conjunto eh limitado de tarefas que tão envolvidas nesse escopo aqui, que é a de isenção,

**Vinicius Rodrigues:** Perfeito.

**Ronaldo Dias:** lá no começo automática, a de coleta, a de análise backoffice. Eh, não tem uma análise automática desse aqui, né?

**Vinicius Rodrigues:** Aqui aqui aqui eu ocultei porque ele fica dentro do escopo de coleta,

**Ronaldo Dias:** Tá,

**Vinicius Rodrigues:** mas tá,

**Ronaldo Dias:** mas é um step de coleta.

**Vinicius Rodrigues:** mas também. Aham. Aham.

**Ronaldo Dias:** E tem o novo que CJ2 colocou lá, que é que é um de do consultor quando tem dois refluxos, tá?

**Vinicius Rodrigues:** Bom, bom ponto. Sim.

**Ronaldo Dias:** Qual Qual que é o ponto que eu fiquei pensando aqui?

  
  

### **00:25:54**

  

**Vinicius Rodrigues:** Uhum.

**Ronaldo Dias:** Se a gente tivesse eh qualquer mudança de endereço, será que o correto não deveria ser? Eh, a gente manda um sinal aí, eu não sei ideia de como fazer aqui exatamente, tá? E a gente cancela tudo que não está concluído dessa desse conjunto e reabre do início de novo a checagem de isenção e ela encadeia o restante. Porque se tem coisa rodando e tudo mais, deveria ser cancelado. A gente tá falando de cancelar. Será que não cancela tudo de uma vez? Que aí não tem essa gestão de tá sujo. Tipo, eu troquei o número do imóvel, cara. Cancela tudo que tava rodando do imóvel e reabre lá no começo de novo e segue a cadeira de novo do início. uma refaz a jornada do endereço.

**Luiz Morais:** Começa a cadeia, né?

**Vinicius Rodrigues:** M.

**Luiz Morais:** M.

**Marcelo Rodrigues (Marcelinho):** Então isso não,

**Luiz Morais:** Yeah.

**Marcelo Rodrigues (Marcelinho):** mas é para dar esse efeito. Na verdade, esse esse conceito do sujo é para reaproveitar o mesmo código. Imagina que eu tenho o mesmo conceito do código, certo?

  
  

### **00:26:54**

  

**Marcelo Rodrigues (Marcelinho):** Se eu chamar esse mesmo método, ele vai lá e pega e É, é porque eh,

**Ronaldo Dias:** É,

**Marcelo Rodrigues (Marcelinho):** enfim, dá para você chamar o mesmo método,

**Ronaldo Dias:** é,

**Marcelo Rodrigues (Marcelinho):** né, também no MG.

**Ronaldo Dias:** é que eu tô é que eu tô com a cabeça simplista, mas para mim é do tipo, eh, eu pego todos os steps, todos esses steps que eu falei, esses cinco steps que eu falei, verifico quem ainda tá pending. Quem tá pending eu dou um cancelar e aí eu abro um pending do início de novo fazendo. Tipo,

**Vinicius Rodrigues:** Uhum.

**Ronaldo Dias:** eu não tenho essa gestão de saber o que tá o que tá sujo ou não em diferentes momentos. Logo de cara eu já cancelo tudo.

**Marcelo Rodrigues (Marcelinho):** É aquela solução recursiva que a gente tinha falado,

**Vinicius Rodrigues:** Mas então,

**Marcelo Rodrigues (Marcelinho):** né, Linho?

**Vinicius Rodrigues:** então, mas aí eu não sei se é isso ou se o Ronaldo tá falando de tipo a gente vai receber um sinal dizendo que o endereço foi atualizado e a gente vai reagir.

**Marcelo Rodrigues (Marcelinho):** Isso.

  
  

### **00:27:42**

  

**Marcelo Rodrigues (Marcelinho):** O step, por exemplo, o step,

**Ronaldo Dias:** A gente é é pode ser um,

**Marcelo Rodrigues (Marcelinho):** mas a gente rezar de imediato.

**Ronaldo Dias:** sei lá, eu tô criando coisas aqui, talvez vai chutando,

**Vinicius Rodrigues:** Uhum.

**Ronaldo Dias:** talvez tenha caminhos melhores. surgi um step de e address changing, residência address change, por exemplo,

**Vinicius Rodrigues:** Tá.

**Ronaldo Dias:** quando ele completa, eh, ele sai cancelando toda a cadeia de endereço e abrindo o de isenção,

**Vinicius Rodrigues:** Mas é mais ou menos isso que a gente tá fazendo aqui, né?

**Marcelo Rodrigues (Marcelinho):** Iso.

**Ronaldo Dias:** tá?

**Vinicius Rodrigues:** Se se S tem.

**Ronaldo Dias:** É que é aí que tem a minúcia da implementação que aí já me escapa aqui da coisa, tá?

**Vinicius Rodrigues:** Aham. Imagine, imagine que em vez, imagine que em vez de dis aqui a gente tem um sinal chegando, mas o sinal tem que chegar e a gente tem, a gente tem que eh ler esse sinal em algum momento do workflow, entende?

**Ronaldo Dias:** É, é, será que será que a gente não deveria?

**Vinicius Rodrigues:** É que Aham.

**Ronaldo Dias:** É que eu não sei o, o fluxo exato aqui, tá?

  
  

### **00:28:35**

  

**Ronaldo Dias:** Será que não deveria ser? Eu vejo os steps que eu tenho e eu vou lá na lap e marco o step na lap como cancelado e o orquestrador ignora quando é cancelado? Não sei se eu tô tirando orquestrador da orquestração. Nesse caso,

**Marcelo Rodrigues (Marcelinho):** É quem deveria cancelar, acho que é o orquestrador,

**Ronaldo Dias:** nesse caso é melhor ser orquestrador,

**Marcelo Rodrigues (Marcelinho):** na verdade.

**Vinicius Rodrigues:** É,

**Ronaldo Dias:** né?

**Vinicius Rodrigues:** tem tem que ser,

**Ronaldo Dias:** Eu tô tirando dele,

**Marcelo Rodrigues (Marcelinho):** É correto.

**Vinicius Rodrigues:** tem que ser.

**Ronaldo Dias:** tá?

**Marcelo Rodrigues (Marcelinho):** É, mas assim, não, mas tudo bem. Acho que reagir ao step é mais a questão assim, a cada edição eu vou ficar fazendo isso,

**Vinicius Rodrigues:** Isso.

**Marcelo Rodrigues (Marcelinho):** eu vou ficar rodando várias vezes o skip. Ele muda uma vírgula salva, pá, eu rodo muda outra vírgula salva, pá, rodo de novo.

**Ronaldo Dias:** É que o endereço é um bloco, né? Pro bloco do endereço não tem um problema.

**Marcelo Rodrigues (Marcelinho):** É, mas depende de quantidade de saves, né?

  
  

### **00:29:14**

  

**Marcelo Rodrigues (Marcelinho):** O save quando ele clicar em salvar, ele vai mandar o dado. Se ele tem o dedinho nervoso de altera o negócio, salva, altera de novo, salva,

**Ronaldo Dias:** Ah,

**Marcelo Rodrigues (Marcelinho):** ele vai ficar,

**Ronaldo Dias:** ele vai ficar rodando a política de de isenção de novo.

**Vinicius Rodrigues:** Ah.

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** Mas

**Marcelo Rodrigues (Marcelinho):** É.

**Ronaldo Dias:** Eu acho que a gente tá inerente a esse processo aqui. sempre que você tem uma edição que um sistema reage a ela, eu acho que vai

**Marcelo Rodrigues (Marcelinho):** Mais ou menos. O que a gente fez lá foi diferente enquanto ele não concluir o step, falou: "Olha, eu terminei, eu declaro encerrado minhas atividades." Ele manda um step de close de formalização, entendeu? Por isso que ele tá dentro daquela step de formalização, ele inicia, tá? Eu só vou, pode editar quantas vezes quiser, pode mandar um monte de step aqui no meio. Só que quando eu completar a formalização, aí sim eu vou olhar se teve pelo menos uma no meio desse caminho Control aberto.

  
  

### **00:29:59**

  

**Ronaldo Dias:** O Luiz tá com a mão dormente já, coitado.

**Marcelo Rodrigues (Marcelinho):** Falei

**Ronaldo Dias:** Mas eh eu só ia comentar que acho que nesse cenário funciona legal pra formalização,

**Luiz Morais:** No.

**Ronaldo Dias:** mas pras partes do comercial eu tenho um pouco de receio porque se você pode ficar muito tempo sem ter nenhuma,

**Marcelo Rodrigues (Marcelinho):** é então isso.

**Ronaldo Dias:** se só faltar a a coleta do endereço, a solução trava nesse caso.

**Vinicius Rodrigues:** É, vamos ter que pensar em alguma coisa.

**Ronaldo Dias:** Mas fala aí, Luís,

**Luiz Morais:** É,

**Ronaldo Dias:** se você tem a bala de prato e a gente tá aqui.

**Luiz Morais:** não, eu tô resamente levantando, baixando, que na hora que eu ia tocar vocês tocavam no ponto, mas pelo que eu vi, até pelo que eu tava dando uma olhada aqui, desculpe se eu tiver ignorância nesse que você já tem mais eh, como é que se diz? eh experiência aí com o orquestrador, mas pelo que eu vi seria isso mesmo, quando tiver sujo, mandar um signal e a partir daí ele pegar tudo que tá pending ou open e aí cancelar e aí recriar de novo como se tivesse criado.

  
  

### **00:30:53**

  

**Luiz Morais:** Agora a gente tá discutindo também essa questão do trigger, né? O que é que vai trigar, o que é que vai ficar escutando? Pelo que eu verifiquei aqui, acho que tem que ser o sistema que faz a alteração mesmo. Na hora que chega nesse step, o step vai fazer, ele checa as condições para fazer. Se não tiver eh, se tiver sujo, por exemplo, como o Vin tá falando aí, suja uma condição, né? Naturalmente ele pode ter outra coisa. Se se tiver sujo, ele vai lá, manda o signal para fazer essa checar os queitão pendamento e recriar de novo.

**Ronaldo Dias:** Ja. a gente consegue mandar uns, a gente tá falando de ver se tá se tá tá sujo e mandar um sinal que cancela o restante, né? É mais ou menos o aqui.

**Luiz Morais:** Dá um sinal que ele vai ficar lendo os e vai cancelar.

**Ronaldo Dias:** O signal a gente só manda num momento que completa algum step hoje ou daria para ser a qualquer momento,

**Marcelo Rodrigues (Marcelinho):** O único signal que a gente tem é de step.

  
  

### **00:31:53**

  

**Marcelo Rodrigues (Marcelinho):** O orquestrador hoje ele só escuta step, né?

**Ronaldo Dias:** tá?

**Marcelo Rodrigues (Marcelinho):** A gente tava indo para aquela abordagem, lembra, de de fazer automático. Ah, tem motoração na lap, ele vai lá e reage. Só que é aquele ponto do Aurélio que a gente vai aumentar a complexidade ali, porque o restador tá começando a fazer DIF e chamando outros end points que putz, vai aumentar muito a complexidade.

**Vinicius Rodrigues:** muito Ja.

**Marcelo Rodrigues (Marcelinho):** Então a gente voltou paraa abordagem de step. Em teoria, qual que é a visão ali que o trouxe pra gente? Você vai fazer uma atividade, é step pending, faz atividade, step completed. Essa a visão que ele tinha trazido. O problema é que aqui também não encaixa direito, né? Então por isso que a gente tem que rever essa abordagem.

**Ronaldo Dias:** É,

**Marcelo Rodrigues (Marcelinho):** E aí,

**Ronaldo Dias:** eu acho que dá pra gente emular essa essa leitura do step, porque no fim do dia você tem um step. O ruim é que assim, esse step ele pode estar sendo completado toda vez que você dá um save no endereço.

  
  

### **00:32:46**

  

**Vinicius Rodrigues:** Sim, mas é, ó, o esse esse sinal que vocês comentaram, né, que é o sinal de houve alteração, ele vai existir, tá? É porque é esse sinal que a gente lê para marcar que o que tá sujo, que a gente tem é um nosso orquestrador é stateful, né? Então a gente guarda essa informação de que, ó, tá sujo, mas o a gente precisou receber esse sinal que hoje a gente já tá emitindo, por exemplo, para dados pessoais ali, né, de de e-mail. É essa é esse mesmo sinal. Agora a gente vai ter um para endereço. O problema é que o que a gente tá querendo resolver aqui é quando eu tô aqui com a teste de coleta pendente, eh, esse eu nunca eu eu apesar do sinal já apesar do sinal chegar, eu nunca eu não consigo consumir até que chega a próxima step aqui, que seria a step de coleta concluída. Então eu fico no nesse limbo. Daria pra gente então fazer, será que não dá pra gente fazer um eh de tempos em tempos monitorar esse esse esse esse esse estado aqui, esse esse objeto para ver se

  
  

### **00:33:49**

  

**Marcelo Rodrigues (Marcelinho):** Não, V, não precisa. O aí assim é uma questão de detelagem, não é que não dá para fazer, dá para você reagir na hora que vem um step, lembra o a weight que a gente coloca?

**Vinicius Rodrigues:** Aham.

**Marcelo Rodrigues (Marcelinho):** É uma condição hora mais que você bota no weight lá, workflow.

**Vinicius Rodrigues:** Mas, mas esa aí, Marcelinho, quando você Então veja bem, você você o orquestrador acabou de dar pending na tesca de coleta.

**Marcelo Rodrigues (Marcelinho):** Beleza,

**Vinicius Rodrigues:** Beleza? Tem agora tem duas. Agora a gente geralmente a gente dá dá um a noite dessa tesque, correto?

**Marcelo Rodrigues (Marcelinho):** perfeito. E isso um or,

**Vinicius Rodrigues:** Agora tem duas.

**Marcelo Rodrigues (Marcelinho):** né? com OR, terminal exception, ele faz um monte de or lá dentro do W, ele já faz hoje. Ele não espera só o complete. Ele vai esperar se ele mandar um sinal de aborte, né? Tipo, ah, error é cancel, né?

**Vinicius Rodrigues:** Ah, tá.

**Marcelo Rodrigues (Marcelinho):** É tipo cancel não é que ela

  
  

### **00:34:35**

  

**Vinicius Rodrigues:** Você só quer incluir aqui agora esse esse outro sinalzinho. Quem chegar primeiro define o Ah,

**Marcelo Rodrigues (Marcelinho):** isso acorda ele.

**Vinicius Rodrigues:** beleza. Faz sentido.

**Marcelo Rodrigues (Marcelinho):** E assim, tecnicamente dá para fazer. A única questão era o debalce disso daí, será que a gente tem que fazer algum tratamento assim? Mas cara, para simplificar a parada dá para fazer.

**Ronaldo Dias:** É, eu eu não lidaria. Pode ser que eu não tô enxergando um problema de curto prazo aqui,

**Vinicius Rodrigues:** Não,

**Ronaldo Dias:** tá?

**Vinicius Rodrigues:** mas faz sentido.

**Ronaldo Dias:** Com o debounce no sentido de ah, o usuário ficou trocando uma vírgula e salvando, trocando uma vírgula e eu salvando. Eh, não parece o uso corriqueiro do sistema.

**Vinicius Rodrigues:** Uhum.

**Ronaldo Dias:** Eh, e só da gente botar um alert de confirme no depois da edição, o usuário já tem menos tendência de ficar fazendo desse jeito, porque é um clique a mais.

**Vinicius Rodrigues:** Eh,

**Ronaldo Dias:** Só de interface já mitiga um pouco,

**Vinicius Rodrigues:** M.

**Ronaldo Dias:** porque você faz aquela o usuário preencheu, salvou.

  
  

### **00:35:25**

  

**Ronaldo Dias:** Se fosse no blur do campo salvar, daí eu concordo que virá uma loucura. Mas se você fez lá salvar, confirma que você está salvando o endereço? Sim, você tá salvando os dados. Só isso já inibe do da pessoa querer ficar trocando a cada e 10 segundos modificar alguma coisa, sabe?

**Vinicius Rodrigues:** Boa. Eh, mas olha só, tem um ponto interessante aqui, né? Eh, depois que a gente identificar que o dado tá sujo, a gente vai vai reiniciar a cadeia, né? Se alguém der um, dois updates na sequência, a cadeia já foi iniciada. a gente já não, a gente para, para de monitorar aquela,

**Luiz Morais:** M. Yeah.

**Vinicius Rodrigues:** esse, esse step por um momento, porque a gente, a gente não fica olhando o tempo todo para, para, pô, endereço atualizado, endereço, não. a gente tem momentos específicos e a gente definiu que aqui vai ser um desses momentos que a gente fica monitorando essa edição. Mas quando a gente tá aqui, por exemplo, na na análise da automática ou até um pouco mais na frente, a gente não fica parado olhando isso, a gente deixa, então de certa forma já tem uma um tempo de retenção, né?

  
  

### **00:36:24**

  

**Vinicius Rodrigues:** Ainda tem um debounce ali dessa dessa edição de endereço.

**Marcelo Rodrigues (Marcelinho):** É assim. É sim, de fato. É porque assim, por que que a gente a gente faz isso, tá? Isso é um tratamento artificial para não causar problema. Por que que acontece? É o que a gente fala da flecha lançada, né? Quando você manda step pending, principalmente os automatic, o que que vai acontecer? Ele vai começar a processar. A qualquer momento tem alguém processando, o POD vai pegar para trabalhar. Aí imagina nesse meio tempo eu vou lá o pendo. Se eu der pendo, vão ter dois podes trabalhando a mesma coisa. Aí esse pód aqui que começou com os dados sujos, ele começa, mas ele tem uma lentidão. Aí esse novo que começou, ele começa rapidinho e termina e grava. Aí esse outro com dado sujo vem e grava em cima, entendeu? Isso é um problema. Aí é qual a decisão que toma?

  
  

### **00:37:09**

  

**Marcelo Rodrigues (Marcelinho):** Entendeu? Aí por isso que a gente quer matar a concorrência. Enquanto não termina o processamento dessa parada, você vai fazer o checkp só quando terminar esse step. Por isso que a gente fez o segurou para não complicar o o caos que ia ser, né?

**Ronaldo Dias:** É,

**Vinicius Rodrigues:** Sim.

**Ronaldo Dias:** mas da forma como tá até o desenho aqui, eu acho que ele contorna isso de certa forma, né? Porque vamos lá, primeira vez que eu passei aqui, eu tô lá com a tarefa, passei, não fui isento, tô com a tarefa tarefa de coleta. Fui lá e troquei o endereço, salvei. Ele vai fechar as coisas aqui, né, como a gente falou, e vai abrir o o step de novo de análise automática.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Ronaldo Dias:** Só que eu só vou olhar de novo pro sinal quando ele concluir a checagem automática. Então mesmo se eu editei de novo,

**Marcelo Rodrigues (Marcelinho):** Isso se você fizer híbrido,

**Ronaldo Dias:** agora se eu editei de novo, vamos lá. Editei de novo e ele tava rodando análise automática.

  
  

### **00:37:59**

  

**Ronaldo Dias:** Eh, em teoria eu, a gente esperaria ele concluir a análise automática para olhar de novo pro sinal, certo?

**Marcelo Rodrigues (Marcelinho):** depende de como você construir,

**Vinicius Rodrigues:** Sim.

**Ronaldo Dias:** Tá.

**Marcelo Rodrigues (Marcelinho):** porque a gente tava falando solução A ou B. Essa é uma C. É, é a mais B,

**Vinicius Rodrigues:** Sim.

**Ronaldo Dias:** Qual vai ser?

**Marcelo Rodrigues (Marcelinho):** entendeu? Fala aí, Luiz. Fala aí.

**Luiz Morais:** Opa. E se olhar pro do ID da cadeia, quando você tá processando, tem um cara que tá processando, aí há um cancelamento da cadeia enquanto ele tá processando. Antes dele finalizar, ele olhar pro cháid, pro ID da cadeia para ver se ele persiste, se ele faz o que ele tinha que ser feito, senão ele só abandona para evitar que ele adite e o

**Marcelo Rodrigues (Marcelinho):** Então é,

**Luiz Morais:** outro que partiu depois adite também.

**Marcelo Rodrigues (Marcelinho):** é que não é assim, Tipo, ah, é um ID,

**Luiz Morais:** M.

**Marcelo Rodrigues (Marcelinho):** ele não gera ID, imagina como se fosse uma linha de código. Que que é a cadeia?

  
  

### **00:38:55**

  

**Marcelo Rodrigues (Marcelinho):** você chamam sync procedure.

**Luiz Morais:** Yeah.

**Marcelo Rodrigues (Marcelinho):** Isso é uma cadeia que a gente fala de abertura, né? Então você fala assim: "Olha, agora a partir daqui a procedure e chama esse método." Que que esse método faz? Ele vai primeiro, ele vai de forma sequencial. Primeiro análise de isenção. Se for isenta, ah, não, isento é coleta. Então ele é sequencial nesse ponto, só que ele é paralelo perante os outros. Então eu abro comprovante de residência, biometria para lá. Então ele abre em paralelo. Então cada cha independente do ass proceder.

**Luiz Morais:** Mas no ritmo seria de um sujo escrever junto com o novo.

**Marcelo Rodrigues (Marcelinho):** O problema não é no orquestrador, o problema é no é no Long Product.

**Luiz Morais:** Hum. No executor, né?

**Marcelo Rodrigues (Marcelinho):** Isso, no Long Product.

**Luiz Morais:** o executor. Então, o problema não seria o executor que tá ali executando, mas aconteceu alguma coisa, cancelou aquele, disparou outra execução e ele escreve junto com a nova execução.

  
  

### **00:39:46**

  

**Luiz Morais:** Seria isso?

**Marcelo Rodrigues (Marcelinho):** Isso porque ele é assíncro.

**Luiz Morais:** Então, e se esse cara souber que se deve escrever ou não, ele consultar, por exemplo, se o ID da cadeia já acabou, ele tá morto, se não, ele simplesmente para o que ele tá fazendo. Quando ele tá processando, processando, aí chega o momento que ele vai, por exemplo, alterar o estado da lata. Ele vai fazer alguma coisa, vai criar outra coisa. Se nesse momento ele consultasse para saber se se ele deve continuar ou não,

**Marcelo Rodrigues (Marcelinho):** É, ele poderia poderia ter esse tratamento lá dentro, né? Mas não é transacional,

**Ronaldo Dias:** antes de completar ele verificar se o step que ele tá fazendo já tá dirt ou

**Marcelo Rodrigues (Marcelinho):** né?

**Luiz Morais:** ele verifica.

**Ronaldo Dias:** não.

**Luiz Morais:** É engatador.

**Marcelo Rodrigues (Marcelinho):** Não, vê se tá cancelado, né?

**Luiz Morais:** Ti é aí podia ver se o se o chadi que ele tava

**Ronaldo Dias:** Tá cancelado.

**Marcelo Rodrigues (Marcelinho):** Esse esse dirt é muito interno,

**Ronaldo Dias:** É, é interno, né?

**Marcelo Rodrigues (Marcelinho):** tá?

**Luiz Morais:** trabalhando ainda tá ativo ou não.

  
  

### **00:40:27**

  

**Marcelo Rodrigues (Marcelinho):** Só que você tem que ficar fazendo o get lá no end point para saber se o status é pendap.

**Luiz Morais:** É, tem que fazer o get na hora que for escrever pelo menos,

**Vinicius Rodrigues:** Sim.

**Ronaldo Dias:** Ah, não, mas eu acho que daria para opinião aqui,

**Luiz Morais:** né?

**Ronaldo Dias:** tá? Talvez eu fazer só esse get no final antes de completar.

**Luiz Morais:** É só no final,

**Ronaldo Dias:** Então,

**Luiz Morais:** só na hora que ele for fazer algo que realmente bagunçaria.

**Vinicius Rodrigues:** Угуm.

**Ronaldo Dias:** assim, nesse caso aqui, a gente trigou crio, chamou, deixa aí, né? Tipo, foi quando a resposta não tem como cancelar também.

**Marcelo Rodrigues (Marcelinho):** Isso não tem como cancelar. Esse é o ponto.

**Ronaldo Dias:** Quando o crio volta à resposta,

**Luiz Morais:** Что?

**Ronaldo Dias:** antes de eu dar o complet, talvez ele ele confirmar se no orquestrador se essa atividade que ele tá

**Marcelo Rodrigues (Marcelinho):** Isso.

**Ronaldo Dias:** tentando completar, se ela ainda é válida.

**Marcelo Rodrigues (Marcelinho):** Então, mas o problema é que pode ser que não seja dele. A gente não tem um assim, ah,

  
  

### **00:41:06**

  

**Vinicius Rodrigues:** Sim.

**Marcelo Rodrigues (Marcelinho):** esse é meu e aquele é dele.

**Ronaldo Dias:** Ah, tá.

**Marcelo Rodrigues (Marcelinho):** Eu olho o estado atual. Ah, tá rodando, tá? Alguém deu pending, né? Então vai, vai passar, entendeu? ele não tem um identificador de que, ah, esse aqui foi a minha, o meu ticket de execução,

**Luiz Morais:** em alguns pontos críticos ele perguntar assim:

**Marcelo Rodrigues (Marcelinho):** por isso que Mas

**Luiz Morais:** "Fesso get, devo continuar, devo continuar, eu paro aqui.

**Marcelo Rodrigues (Marcelinho):** é que o ponto é como é que ele vai conseguir ver que parou, porque imagina que esse ponto transacionou rapidamente para cancel, certo? Eu não olhei ainda, só que logo depois que aconteceu, não abriu o chain de novo, ele saiu de cancel, foi para penin de novo. Então, se piscar muito rápido,

**Luiz Morais:** Mas aí já é outro ad.

**Marcelo Rodrigues (Marcelinho):** você nem vê.

**Luiz Morais:** Já é outra cadeia.

**Marcelo Rodrigues (Marcelinho):** Não existe ID,

**Vinicius Rodrigues:** É a gente cadeia não.

**Marcelo Rodrigues (Marcelinho):** ele só olha step.

**Luiz Morais:** Não,

  
  

### **00:41:47**

  

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Não existe. Não tem ID assim, ele só é só step. Você não tem outro controle além do step. Qual que é o nome? Qual que é o valor dele?

**Ronaldo Dias:** Galera,

**Luiz Morais:** teria que criar tem temporal tem Yeah.

**Ronaldo Dias:** galera, talvez Yeah. Solução simplista aqui pra gente destravar o negócio. Eh, na falando falando de endereço, o problema de endereço pra gente dessas múltiplas execuções são é análise automática lá do começo. Quando chegou no backoffice já não tem mais essa questão da das coisas ser processadas tão real time ali para um race cong, ele fica muito mais incomum.

**Marcelo Rodrigues (Marcelinho):** É, mas não existe sempre,

**Ronaldo Dias:** Será que a gente não deveria bloquear a edição do endereço enquanto um step de

**Marcelo Rodrigues (Marcelinho):** né?

**Ronaldo Dias:** isenção não tá concluído? A gente falou de ir até no Youror Customer,

**Vinicius Rodrigues:** Hum.

**Ronaldo Dias:** por exemplo. Então, talvez eu vou de no Youror Customer e depois do step de análise concluído para esse bloco de de dado.

  
  

### **00:42:45**

  

**Vinicius Rodrigues:** Você quer bloquear o form enquanto tiver na análise automática?

**Ronaldo Dias:** É.

**Vinicius Rodrigues:** É muito rápido.

**Ronaldo Dias:** Não,

**Marcelo Rodrigues (Marcelinho):** Eh

**Ronaldo Dias:** mas aí depois de concluir ele vai abrir a coleta, aí já não tem mais race condition. Aí ele poderia alterar, a gente cancela tudo e abre de novo análise automática.

**Marcelo Rodrigues (Marcelinho):** Mas o problema é que a gente fica amarrando a tela com fluxo, com workflow,

**Ronaldo Dias:** Exato.

**Marcelo Rodrigues (Marcelinho):** né?

**Ronaldo Dias:** É, tem esse ruim.

**Marcelo Rodrigues (Marcelinho):** Uma coisa assim, a gente falar que até onde a gente avança a etapa, eu acho que tudo bem, né? Porque ó, depois que você fez uma análise, não pode mais mexer na tela. Eu acho que isso é meio negócio, né? Agora, desse ponto aí já é meio complicado, porque você mexe aqui, você vai quebrar lá, né?

**Ronaldo Dias:** É, e talvez é uma solução que funciona para esse, não vai funcionar em todos os casos.

**Marcelo Rodrigues (Marcelinho):** É, eu acho que a solução mais simples é o cancel mesmo, a gente mandar o cancel lá dentro, só que ele só vai funcionar com a tarefa automática de do colet, na verdade de coleta, só de coleta vai funcionar, porque se ele já tiver em análise, por exemplo, se ele já fez o pelo Beco você vai ter que analisar, porque a gente hoje, bom, a não ser que a gente cria uma um cancelamento de entidade de análise.

  
  

### **00:43:51**

  

**Marcelo Rodrigues (Marcelinho):** Hoje não existe.

**Vinicius Rodrigues:** Sim,

**Ronaldo Dias:** Aí até difícil de de fazer isso.

**Vinicius Rodrigues:** tá, mas ó, ó, minha opinião aqui, tá? O que a gente quer entregar é permitir a edição de dados e reagir a essa edição. Na solução que eu iniciei aqui, a gente atendia essa essa edição, então ela acontecia. Só que a gente encontrou ali alguns cenários onde, por exemplo, a gente potencialmente obrigaria o o cliente a coletar o endereço que já não precisava, porque ele potencialmente poderia ser isento e ou também a análise de formalização, tá tá analisando o endereço que também já poderia ter sido insento. Só que a edição aconteceu, a gente conseguiu eh entregar um fluxo onde é onde tem uma edição e tem alguém que analisa esse documento. É, se a gente for tentar reagir a cada alteração, aí é onde aumenta a complexidade, que é que é o que a gente tá tentando, a gente tá vendo aqui, né? A cada ponto do fluxo, eu eu potencialmente tenho que iniciar, refazer, né, reabrir a cadeia de chain e aí é onde fica tudo mais difícil.

  
  

### **00:44:57**

  

**Marcelo Rodrigues (Marcelinho):** Mas você pode fazer No. na só na o a reação você pode fazer só na coleta, entendeu?

**Vinicius Rodrigues:** Só na essa. Essa sim.

**Marcelo Rodrigues (Marcelinho):** Só no weight da coleta.

**Vinicius Rodrigues:** Aham. Perfeita.

**Marcelo Rodrigues (Marcelinho):** Então se você colocar a condição do a weight,

**Vinicius Rodrigues:** Também essa.

**Marcelo Rodrigues (Marcelinho):** ela workflow a weight na coleta, só na hora que vier o sinal, ele vai sair da coleta, vai mandar cancelar.

**Vinicius Rodrigues:** Beleza. É isso aí.

**Marcelo Rodrigues (Marcelinho):** próprio orquestrador vai lá e e através de outro step,

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** ele vai lá, ele mesmo cancela e começa a chin de novo lá do início.

**Vinicius Rodrigues:** Sim. Não, não. Isso aí a gente precisa por conta do do limbo lá, né? Que o usuário que não o usuário que

**Marcelo Rodrigues (Marcelinho):** Isso que eu caminho feliz o usuário que quer ficar isento.

**Vinicius Rodrigues:** não é é o usuário que não que o o consultor,

**Ronaldo Dias:** Eh

**Vinicius Rodrigues:** por exemplo,

**Marcelo Rodrigues (Marcelinho):** É.

**Vinicius Rodrigues:** não orientou ele a não anexar porque o endereço foi atualizado.

  
  

### **00:45:44**

  

**Vinicius Rodrigues:** Porque na no MDO que acontece? No MDO tem um detalhe que quando eles editam o endereço, a análise do flex acontece em seguida. É tipo muito rápido. Eh, aqui a gente não tem essa mesma.

**Marcelo Rodrigues (Marcelinho):** Acho que sim.

**Vinicius Rodrigues:** Eh,

**Marcelo Rodrigues (Marcelinho):** Vai acontecer rápido,

**Ronaldo Dias:** vai acontecer a mesma coisa,

**Marcelo Rodrigues (Marcelinho):** né?

**Ronaldo Dias:** né?

**Marcelo Rodrigues (Marcelinho):** Tá.

**Vinicius Rodrigues:** não,

**Ronaldo Dias:** que essa droga é rápido para reagir,

**Vinicius Rodrigues:** não é que não é que lá é que lá é instantâneo. Tipo, ele eles ele altera,

**Ronaldo Dias:** tá?

**Marcelo Rodrigues (Marcelinho):** É porque é tudo aqui,

**Vinicius Rodrigues:** vai para além do tempo,

**Marcelo Rodrigues (Marcelinho):** né? No chama crio,

**Vinicius Rodrigues:** eh,

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** vai para além do tempo,

**Marcelo Rodrigues (Marcelinho):** Era tudo na

**Vinicius Rodrigues:** a informação tá lá. Aqui ainda tem um um um delay, né?

**Marcelo Rodrigues (Marcelinho):** é um segundo a mais.

**Vinicius Rodrigues:** Eh,

**Ronaldo Dias:** Oh.

**Marcelo Rodrigues (Marcelinho):** V.

**Vinicius Rodrigues:** eh, não, não, Marcelinho, eu tô, o, o ponto que eu tô querendo dizer é o seguinte, eh, é para esse, esse gap que a gente encontrou aqui do de a gente ter que reagir a edição na coleta, entende?

  
  

### **00:46:25**

  

**Vinicius Rodrigues:** A gente isso aí a gente vai ter que fazer, quer, quer poder quer voltar o lead aqui para análise.

**Marcelo Rodrigues (Marcelinho):** É, é que o grande pulo é que a esteira antiga ela fecha a atividade e aqui a gente não fecha a atividade. Um step lançado ele fica, entendeu? até que ele mude o novo estado dele. Lá você abre e fecha o que você quiser. E a fonte de dados é a mesma.

**Vinicius Rodrigues:** Sim.

**Ronaldo Dias:** Mas só para ver se eu peguei aqui, tá? Tá, gente, eh, Marcelinho tava comentando da gente cancelar o step de coleta quando tem uma medição.

**Vinicius Rodrigues:** Isso.

**Ronaldo Dias:** Então, esse caso, o cenário que tá em aberto, eh, ele seria contornado. Eh, deixa eu pensar aqui. Eu tô, sendo bem sincero, eu tô menos preocupado com, eu acho que vai ser case o caso do do cliente do do consultor editar dedinho nervoso na tela duas vezes com endereços diferentes.

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** É, pois é.

**Ronaldo Dias:** Talvez a gente tá quebrando demais a cabeça com algo que talvez aconteça muito pouco.

  
  

### **00:47:33**

  

**Marcelo Rodrigues (Marcelinho):** é, mas não é nem por isso. Eh, essa solução da gente cancelar a tarefa é porque precisa cancelar mesmo,

**Ronaldo Dias:** É, não é,

**Marcelo Rodrigues (Marcelinho):** não pode mais aparecer,

**Ronaldo Dias:** e é esse ponto.

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** Так.

**Ronaldo Dias:** Talvez eu focaria nessa, no caminho de vamos cancelar a tarefa de coleta e a de backoffice também ali. Acho que é o mesmo esquema, né? Não, só essas duas também. Não podemos esquecer da nova que foi adicionada, né? as três tarefas de usuário. E eu deixaria seguir a de análise, assumindo o risco de que podemos ter esse problema de a pessoa trocar o endereço muito rápido e o processo tá rodando.

**Luiz Morais:** E se criar uma execution guard alguma coisa que tenha que ficar consultando só em operações críticas se deve continuar ou não, se a tareca tá cancelada ou não.

**Marcelo Rodrigues (Marcelinho):** É que num sistema síncrono, quando você manda, é que não entendi o ponto, é porque assim, acho que já a gente já eh vamos lá, como que funciona o workflow, né?

  
  

### **00:48:30**

  

**Marcelo Rodrigues (Marcelinho):** Imagina assim, Workflow, ele vai fazer tudo que ele puder. Então, imagina que você tem um código lá, vamos falar que é um como se fosse um TypeScript, é o JavaScript. Vai, você tá chegando lá, é o primeiro código que ele vai falar. Ele vai o comando assim, olha, vai lá e cria um step pending para fazer o o automático ali, ó, o skip validation. Bota pending. E aí na linha de baixo o que ele fala? Olha, não avance workflow, fique aguardando até que apareça um novo step do tipo eh competed, entendeu? Então ele não vai avançar naquela linha, ele fica travado naquela linha esperando para avançar. E aí o que acontece? Você vai lá, roda, roda lá o crio. Do aqui em paralelo, o sistema que escuta o pending, ele vai rodar o crivo, processa lá, terminou, compl. Terminou complete no step, ele vai, é esse cara que tá sempre escutando tudo e aí ele vai, opa, meu sinal aqui agora bateu, eu vou avançar na próxima linha.

  
  

### **00:49:27**

  

**Marcelo Rodrigues (Marcelinho):** Próxima linha. Agora eu quero coleta do comprovante de residência. Ele bota lá o collecting customer pending e aguarda o collecting customer ficar completed, entendeu? Termina, espera o cliente subir isso daí. Aí ele fica esperando lá, ele vai mostrar na tela lá, o cliente vai lá fazer a pilot subir. Só que ele não vai fazer isso agora. Que que vai acontecer? O vai chegar lá o consultor, ele vai fazer um uma atualização na tela. A atualização na tela, ela vai emitir um outro step que nem que a gente tava combinando lá. Quando ele atualiza na tela, ele vai dar um step completed de tipo, ah, o endereço foi alterado. Address, eh, que nem o Ronaldo falou, change lá, por exemplo, completed. Quando tem esse order completed, o que que acontece? Se a gente deixasse do jeito que tá, ele vai ignorar, porque ele tá esperando aquele outro step do collect, entendeu? A condição atual no fluxo é: "Eu só vou avançar se eu esperar o outro".

  
  

### **00:50:24**

  

**Marcelo Rodrigues (Marcelinho):** Então, qual que é a ideia? a gente também coloca, ah, ou se vier um step tal, você também vai liberar essa linha. Ah, beleza. Aí que ele vai fazer, ele vai pra próxima linha. Aí na próxima linha a gente tem que ver. Pera aí, mas por que que avançou para cá? Aí eu vou fazer uma análise. Ah, eu avancei por foi por causa do step que eu recebi de cancelamento ou foi por causa do meu step novo lá de colecta que concluiu, entendeu? E ele vai fazer. Então, é assim que funciona o fluxo ali dentro. Mas vai funcionar. ele vai avançar, entendeu? O ponto é que a gente vai reagir de imediato. É diferente daquele fluxo que a gente tava falando de ah, não, acumula e espera no momento oportuno. Mas eu acho que não tem problema por ela é controlada. A gente tá falando só dessa tarefa aí de coleta de comprovante.

  
  

### **00:51:10**

  

**Marcelo Rodrigues (Marcelinho):** Agora vamos pro segundo cenário. Imagina que eu passei coleta do comprovante, aconteceu, certo? O o cliente subiu o comprovante, aí vai ficar aí na análise de backoffice, certo? Ou seja, o time de formalização vai fazer análise desse comprovante que ele já subiu. Aí o comercial vai lá e edita. Será que tem esse caminho? Comercial vai lá e edita, porque se o comercial for lá editar, ele vai est esperando na tarefa de backofice, entendeu? Aí como é que a gente vai fazer para cancelar essa tarefa de backofice? A gente vai ter que fazer mais desenvolvimento para cancelar também a tarefa de backoffice, porque ele já avançou daquele ponto, entendeu? Porque o cliente chegou a fazer upload. É um outro cenário, entendeu? E aí esse doffice é um pouco pior. Por quê? Como é que funciona do backoffice? Quando você manda step pain em backoffice, quem cria a entidade de análise é a low application.

  
  

### **00:52:00**

  

**Marcelo Rodrigues (Marcelinho):** Só de você mandar um step backofice pending, a L application vai lá dentro dela e cria uma entidade chamada análises e coloca lá. E o que o backoff se enxerga é essa entidade de análises. Então você pode concluir o step, a entidade de análise continua aberta, você não pode, entendeu? Então tem que fazer esse tratamento. Então o que que a que tem que fazer? Tem que voltar lá na low application falar: "Olha, se você receber um step aqui e tal, tem que cancelar todas em aberto, por exemplo, entendeu? Aí você vai ter que controlar essa parada também, que é coisa que a gente não faz hoje. Então, aumenta a complexidade, entendeu? Então, acho que o mais simples é a gente fazer ali, ó, coleta de residência, mas se o cliente já fez upload, meu amigo, agora vai seguir. Aí vai ter que terminar lá para depois fazer refluxo, entendeu? Por isso que a gente falou em quebrar em pedacinhos, porque senão a gente tem que fazer melhorias, várias melhorias, né, de arquitetura.

  
  

### **00:52:51**

  

**Marcelo Rodrigues (Marcelinho):** No futuro a gente pode ver essa questão de cancelamento, entendeu? Mas eu acho que não faria agora, porque isso aí vai ter outras tretas pra gente fazer.

**Vinicius Rodrigues:** Sim.

**Luiz Morais:** Agora mais fácil é deixar ele terminar, né?

**Marcelo Rodrigues (Marcelinho):** Isso é, por exemplo, a dor vai ser só se o cliente já fez upload. Se o cliente não fez upload, lindo, vai funcionar perfeito como a gente queria. Agora o cliente fez upload, já era, ele avançou. Agora você tem que terminar a análise lá em backof para poder devolver o controle e aí depois você pode editar o endereço mais para frente, pode, mas não vai ser nesse momento aí porque eu tô esperando uma análise lá, que senão a gente vai ter que desenvolver outro trecho lá, que isso daí é um corner case, eu acho.

**Vinicius Rodrigues:** Over

**Luiz Morais:** Essas melhorias agora nem é recomendável, né? Então que tá apontando para deixar ele terminar e seguir por esse caminho e adiar essas melhorias aí, porque fazer essas melhorias, reestruturação, as pressas, não é arriscado, não vai ficar bom e ainda vai travar os prazos de agora.

  
  

### **00:53:50**

  

**Marcelo Rodrigues (Marcelinho):** Exato.

**Luiz Morais:** Então tá apontando mais deixar ele terminar mesmo e resolver com o que tem hoje.

**Erika Miwa Takahama:** Eh,

**Luiz Morais:** Ne.

**Ronaldo Dias:** M.

**Erika Miwa Takahama:** só um ponto é que acho que é essa solução então altera a forma como funciona a esteira, né, de comparando com a que tem antiga, porque eu lembro que o comercial trouxe pra gente um em algum momento aí eh essa necessidade de ter a edição do endereço ali para poder tornar aquele cliente flex residência, eh, com a solução que você tá falando lá agora.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Erika Miwa Takahama:** Então não teria como, se ele já enviou um um comprovante aqui de residência, ele vai seguir no final até até o final, precisando desse comprovante. É isso.

**Marcelo Rodrigues (Marcelinho):** É que se ele já subiu, ele já tem o comprovante lá. É só analisar.

**Ronaldo Dias:** Eh, acho que sim, não, Médio, acho que é bom até confirmar aqui, ó,

**Marcelo Rodrigues (Marcelinho):** É.

**Ronaldo Dias:** porque se ele já enviou um comprovante, teria que a mesa analisar esse comprovante que foi enviado.

  
  

### **00:54:46**

  

**Ronaldo Dias:** Se a mesa rejeitar, ele volta pro coleta. Aí eu acho que aqui ele poderia trocar o endereço novamente,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Ronaldo Dias:** por mais que ele já completou antes, então atenderia. Eu acho que o único comportamento aqui é se a pessoa enviou um documento, eh, se ele alterar o endereço, aí aqui pode ter um descasamento, a gente tem que ver certinho. A pessoa mandou um comprovante, alterou o endereço,

**Vinicius Rodrigues:** Так.

**Ronaldo Dias:** a mesa pode aprovar esse comprovante que foi enviado, só que o endereço que tá cadastrado é outro.

**Marcelo Rodrigues (Marcelinho):** Exato.

**Ronaldo Dias:** Aí pode dar ruim nessa linha pode dar ruim,

**Erika Miwa Takahama:** M.

**Vinicius Rodrigues:** Como é que é? Desculpa, eu não entendi.

**Ronaldo Dias:** ó. Imagina que eu dei meu endereço perituba aqui, tá? E enviei um comprovante. Fui lá pro backoffice. Nesse meio tempo, troquei para um endereço meu em Santo André. Eh, só que vamos dizer que o endereço de Pirituba, o comprovante estava válido, tava no meu nome. A operação segue considerando uma validade do meu comprovante de Pirituba, só que o meu endereço que vai tá em personado.

  
  

### **00:55:58**

  

**Marcelo Rodrigues (Marcelinho):** Aí tem aquele ponto do dirt lá que o Vini falou que pode ajudar, porque a gente faz o híbrido, o A + B lá que a gente falou.

**Ronaldo Dias:** É, eu acho que vai ter que vai ter que ser uma solução híbrida, pelo visto.

**Marcelo Rodrigues (Marcelinho):** É,

**Ronaldo Dias:** Eu acho que vai ter que ter esse esse check aí do dirt maker aí no depois do backoffice também,

**Marcelo Rodrigues (Marcelinho):** é exato.

**Ronaldo Dias:** porque pode ter uma decisão que foi tomada em cima de um endereço errado.

**Marcelo Rodrigues (Marcelinho):** Alguém mexeu na parada aqui. Eu preciso fazer refluxo de novo. Mas, mas percebe, Erika, tá aqui o ponto assim, o caminho feliz vai funcionar porque assim, a o cliente chegou lá, bateu lá, mas tá conversando com o comercial, ele não subiu nada. Se ele não subiu nada, o comercial editou. Na hora vai funcionar. Ele vai, ele vai rodar de novo, vai identificar que é isento e vai passar batido e já pronto. Não precisa de ninguém.

**Erika Miwa Takahama:** Entendi.

  
  

### **00:56:47**

  

**Marcelo Rodrigues (Marcelinho):** O problema é só se ele subir realmente que aí ele vai ficar vai azedar aí o cara você aí vai botar, vai ter que voltar.

**Erika Miwa Takahama:** Entendi. Então, acaba não alterando tanto. a forma como funciona hoje, né?

**Marcelo Rodrigues (Marcelinho):** É, eu acho que estraga só o corner case mesmo, porque aí assim,

**Erika Miwa Takahama:** Uhum.

**Marcelo Rodrigues (Marcelinho):** aí é que esbarra na coisa técnica que a gente falou, né? A gente não fez nada de cancelamento de uma análise de backfice hoje. Esse é o ponto. Pô, vale a gente gastar maior tempo olhando isso aí no detalhe para essa funcionalidade que vai ser corner cave, isso daí a gente separar, né?

**Erika Miwa Takahama:** Boa. Tá. Eh, só fiquei preocupada se caso precisaria alinhar com os stakeholders, né, essa alteração.

**Marcelo Rodrigues (Marcelinho):** Mas eu acho que dá para fazer até essa correção ali que o o ponto rolado é importante e a gente vai ter que fazer esse cenário, acho que até no pressure test para não escorregar.

  
  

### **00:57:34**

  

**Marcelo Rodrigues (Marcelinho):** É meio complicadinho, né? eh tentar reproduzir isso, porque a gente vai ter que colocar uma flag ali dentro desse tempo que por mais que eu não assim, eu não lembra que eu falei do workflow a weight, né, que eu tava falando, ó, o workflow vai parar tudo, não vai continuar, ele tá ali esperando a análise do backofice concluir, certo? Então ele tá em workflow a weight e análise de backof se concluir chega um step aqui e toda vez que eu edito na tela e salvo, meu step tá apontando aqui. Esse step que acontece, por mais que eu não mexo e não acorde o meu workflow, ele continua dormindo, que ele tá esperando nesse outro step que não tem nada a ver, ele tem sim um código aqui que a gente consegue manipular a variável na memória. Então, olha, chegou um step e tal, eu vou lá e sujo. Esse essa marcação de sujo que a gente falou, olha, sujou, aquela minha análise foi invalidada. O sujar, o dirt é o minha análise foi invalidada, ela não não condiz mais.

  
  

### **00:58:30**

  

**Marcelo Rodrigues (Marcelinho):** Aquilo que eu aprovei esquece. E aí que acontece quando a gente sair daquilo lá que eles aprovaram, a próxima coisa que a gente tem que fazer é uma checagem dessa variável de dirt. Pera aí, mas teve uma mudança nesse meio tempo? Teve, invalidou, vou ter que fazer refluxo. Aí você abre o refluxo para trás. Por isso que a gente falou que não era trivial esse tratamento. A gente tem que combinar certinho porque tem essas nuances aí de processo e quanto que a gente reage. Mas funciona. Fizem algum ponto aí. Vem Luiz.

**Vinicius Rodrigues:** Então, então só para então fechamos nessa solução aqui mesmo, né? Eh, toda vez que ela tiver aqui parada na step de coleta, a gente vai verificar se tem veterção, porque se se tiver, a gente cancela a step de coleta e volta ele para o início da cadeia, que é para na política de isenção. Se o mesmo pode acontecer aqui na análise de comprovantes, mas a gente não faz nada.

  
  

### **00:59:29**

  

**Vinicius Rodrigues:** Porque para nãoar complexidade, até porque o analista já pode estar trabalhando nisso aqui, né? Aí, pô,

**Ronaldo Dias:** Cancelar também às vezes não resolve porque ele já pode estar mexendo,

**Vinicius Rodrigues:** não é

**Ronaldo Dias:** né?

**Marcelo Rodrigues (Marcelinho):** Exato.

**Luiz Morais:** C.

**Marcelo Rodrigues (Marcelinho):** É, exato.

**Vinicius Rodrigues:** boa.

**Marcelo Rodrigues (Marcelinho):** Tem isso também, né? A gente nunca sabe o pending é nem encostei ou estou trabalhando.

**Vinicius Rodrigues:** É,

**Marcelo Rodrigues (Marcelinho):** A gente não tem um discernimento.

**Vinicius Rodrigues:** não tem o do Não tem, não tem, né?

**Ronaldo Dias:** É,

**Marcelo Rodrigues (Marcelinho):** É, pode ter a possibilidade do no futuro,

**Ronaldo Dias:** mas aí,

**Luiz Morais:** Вот.

**Marcelo Rodrigues (Marcelinho):** né?

**Ronaldo Dias:** mas aí a gente olharia No.

**Luiz Morais:** Yeah.

**Ronaldo Dias:** na completude dela, se tá se se teve mudança no meio do caminho,

**Marcelo Rodrigues (Marcelinho):** É se exato

**Vinicius Rodrigues:** Tá aqui antes do

**Ronaldo Dias:** que é esse cheque ali no aprovado.

**Vinicius Rodrigues:** QC, né? O o QC é um grande é um grande guardios,

**Ronaldo Dias:** É isso.

**Vinicius Rodrigues:** né? Se pô, se é aqui, antes de a gente habilitar essa tarefa, a gente verifica se tem alguma coisa pendente, se tiver, não só para interesse, tá?

  
  

### **01:00:23**

  

**Vinicius Rodrigues:** Mas outras eh que a gente vai vai ter volta lá pro início, essa cadeia, né? Eh,

**Ronaldo Dias:** Essa cadeia específica é vira o nosso guarde reio de provavelmente vai ser bem semelhante pra renda

**Vinicius Rodrigues:** boa. Sim, sim,

**Ronaldo Dias:** também.

**Vinicius Rodrigues:** sim, sim.

**Marcelo Rodrigues (Marcelinho):** Mas aí era bom o no customer de chegou em Noor Customer, não pode mais editar.

**Vinicius Rodrigues:** Na verdade,

**Marcelo Rodrigues (Marcelinho):** Aí

**Vinicius Rodrigues:** aqui é no trechinho que vai trigar o o pend do QC, né? lá no orquestrador.

**Marcelo Rodrigues (Marcelinho):** isso é na hora que virou o QC para pending, eu acho que o mais prudente aqui para evitar dor de cabeça é não permitir mais editar.

**Vinicius Rodrigues:** Ah, não.

**Marcelo Rodrigues (Marcelinho):** Ah,

**Vinicius Rodrigues:** Perfeito.

**Marcelo Rodrigues (Marcelinho):** quero mexer em alguma coisa.

**Vinicius Rodrigues:** Isso.

**Ronaldo Dias:** É,

**Marcelo Rodrigues (Marcelinho):** Faz formalização editar, por exemplo. Vai ser um corner case.

**Ronaldo Dias:** eu acho que é porque vira o fechamento de pasta. Eu acho que não tem não parece ser um problema.

**Vinicius Rodrigues:** Isso.

**Marcelo Rodrigues (Marcelinho):** Isso.

  
  

### **01:01:11**

  

**Vinicius Rodrigues:** О.

**Marcelo Rodrigues (Marcelinho):** Porque a gente não tem uma atividade controlada do comercial. Tudo isso tá doendo por causa disso. A gente não tá com uma atividade na esteira, sabe, do comercial bem marcadinha.

**Ronaldo Dias:** É,

**Marcelo Rodrigues (Marcelinho):** Estou começando terminando.

**Ronaldo Dias:** é porque é que o trabalho do comercial é fluido, né?

**Marcelo Rodrigues (Marcelinho):** É,

**Ronaldo Dias:** Então não é difícil também criar essa.

**Marcelo Rodrigues (Marcelinho):** é de ponta a ponta, né?

**Ronaldo Dias:** É. Como é que você cria uma tarefa que pode surgir, não surgir ou ser criada a qualquer momento?

**Marcelo Rodrigues (Marcelinho):** É isso aí.

**Ronaldo Dias:** Boa, turma. Eu preciso ir para outra, mas eu acho que temos um direcional aí do que vocês me explicaram. Parece que a solução atende o que a gente precisa.

**Marcelo Rodrigues (Marcelinho):** Preciso pode falar.

**Ronaldo Dias:** Aí, Luiz.

**Luiz Morais:** Beleza. A prioridade é resolver. Acho que resolve, né? Agora eu tenho a impressão de que parte do processo de orquestração tá sendo feito pelo pelo executor aí, né?

**Vinicius Rodrigues:** Não, aqui tudo é noquestrador.

  
  

### **01:02:07**

  

**Luiz Morais:** Vai cadou que vai aper

**Marcelo Rodrigues (Marcelinho):** É tudo isso aí é o questador.

**Vinicius Rodrigues:** Tudo, tipo, cada caixinha, cada cada eh condição é no adquistrador.

**Marcelo Rodrigues (Marcelinho):** única coisa que ele vai fazer para fora

**Luiz Morais:** mesmo que vai checar o dirt, ele mesmo que vai.

**Vinicius Rodrigues:** Isso.

**Luiz Morais:** Ah, então

**Marcelo Rodrigues (Marcelinho):** é que a gente tem variáveis que a gente pode colocar dentro do workflow. Você coloca variáveis em memória e vai processando, né?

**Luiz Morais:** então

**Marcelo Rodrigues (Marcelinho):** Aí a única coisa é o step. O que o pessoal vai ter que fazer é toda vez que você gravar tem que emitir um step. Esse é um negócio meio zoado que me incomoda um pouco.

**Luiz Morais:** gravar que você fala é gravar a operação. Eu tô executando alguma coisa, eu vou fazer um um right daquela operação tal.

**Marcelo Rodrigues (Marcelinho):** Isso. Se você gravar endereço, tem que emitir o step. Se você não emitir o step, vai passar batida, ninguém vai perceber, porque o step que é sinal,

  
  

### **01:02:58**

  

**Vinicius Rodrigues:** A gente, É,

**Marcelo Rodrigues (Marcelinho):** né, da alteração.

**Vinicius Rodrigues:** a gente tinha pensado naquela solução ideal lá, né, que era reagir, vai lá que era reagir ao evento de de ao evento da da Lap atualizada, mas aí a gente entendeu que dava para seguir fazendo direto no front ali inicialmente, né? Mas esse é o grande tradeoff, né? Às vezes a solução mais a solução melhor é a que custa mais, só que é o que deixa mais escalável também.

**Luiz Morais:** É,

**Vinicius Rodrigues:** Boa. Acho que é isso, pessoal.

**Luiz Morais:** beleza.

**Vinicius Rodrigues:** Acho que a gente chegou num num desenho legal aqui.

**Luiz Morais:** A massa acho que vale colocar aí no

**Vinicius Rodrigues:** Boa. Valeu.

**Luiz Morais:** alguma coisa.

**Vinicius Rodrigues:** Tem. É, tem.

**Luiz Morais:** lugar aí consegue ver.

**Vinicius Rodrigues:** Cara, bom ponto. Eh, acho que não, acho que ela não consegue. Consegue sim, porque eu consigo salvar em SVG e a E a consegue ler esse, esse diagrama. Acho que eu já fiz isso outra vez. Acho que é isso. Então,

**Erika Miwa Takahama:** Boa. Valeu,

**Vinicius Rodrigues:** valeu,

**Erika Miwa Takahama:** pessoal.

**Vinicius Rodrigues:** até mais.

**Luiz Morais:** Valeu,

**Vinicius Rodrigues:** Ciao.

**Luiz Morais:** Was?

  
  

### **A transcrição foi encerrada após 01:04:17**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr