# **ð Observações**  

 set. 21, 2026

## **Integração AI Factory x Modernização**

convidado [Henrique Hideki](mailto:henrique.hideki@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Beatriz Sanches Da Silva](mailto:beatriz.sanches@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Isabella Sakis](mailto:isabella.sakis@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Yasmin Alves](mailto:yasmin.alves@creditas.com.br) [Victor Hugo Moreira De Souza](mailto:victor.souza@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [~~Guilherme Dekker~~](mailto:guilherme.dekker@creditas.com.br) [~~Renato Zannon~~](mailto:renato.zannon@creditas.com.br)

Anexos [Integração AI Factory x Modernização](https://calendar.google.com/calendar/event?eid=MWV2MGE3c2N0ZHBkZGoxanVyMW04bHFqYWpfMjAyNjA5MjFUMTcwMDAwWiBiZWF0cml6LnNhbmNoZXNAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/17MrPZ1tcbRkhSBrOjSrq0nw6Fe2s4pODVJ-Y25AP0EA/edit?usp=drive_web&tab=t.wjx2vp1hcaq5) 

  
  

### **Resumo**

Reunião discutiu transbordo automático e integração via Twilio e Zoho.  
  
**Escopo e Transbordo Automático**  
Foco prioritário mudou para transbordo automático devido a férias. Transferência de conversas na Twilio ocorrerá com filas específicas.  
  
**Integração e Webhooks**  
Fluxo de mensagens na Twilio direciona para fila humana com disparo de webhooks para o CRM Bridge atualizar o Zoho.  
  
**Priorização e Entregas**  
Equipe definiu priorizar transbordo automático e item 2A, com testes bem-sucedidos na BSP para lançamento.

  
  

### **Decisões**

## **Alinhada**

  - **Migração para o foco em transbordo automático** A equipe alinhou a substituição do transbordo parcial pelo transbordo automático por atender melhor aos resultados esperados.
  - **Definição do escopo da carteira ponta a ponta** Ficou estabelecido que 100% dos leads passarão primeiro pela inteligência artificial, realizando o transbordo para o comercial sem retorno posterior à IA.
  - **Utilização opcional do ID da Lape** A equipe alinhou o envio do ID da Lape como atributo no transbordo, tratando-o como opcional para contemplar todos os cenários.
  - **Tratamento de handoff e conclusão do transbordo** O grupo definiu finalizar o transbordo nesta semana, tratando os casos com IK como handoff para os consultores da modernização e adiando outras discussões para a próxima semana.
  - **Implementação de regra de bloqueio no handoff** Victor implementará uma regra no handoff para que a IA realize o transbordo diretamente sem tentar responder às mensagens dos clientes.
  - **Priorização do item 2A por Isabella** Isabella priorizará o item 2A para garantir que a IA não continue conversando ou interaja com o cliente após o transbordo para a planilha.

  
  

### **Próximas etapas**

  - \[Isabella Sakis\] Validar fila de transbordo: Validar com a equipe de communication a criação da fila de transbordo e o direcionamento de mensagens.
  - \[Isabella Sakis\] Atualizar planilha: Disponibilizar o nome do campo para adicionar à planilha de conversas.
  - \[The group\] Mapear coluna: Mapear a coluna na planilha para que os dados enviados pela inteligência artificial apareçam corretamente.
  - \[Renan Santos\] Analisar integrações: Realizar levantamento para identificar as integrações necessárias entre o CRM Bridge e a Twilio e o Zoho.
  - \[Aurelio Saraiva\] Investigar serviço: Verificar com o time de communication o que o serviço de origination border faz atualmente.
  - \[Isabella Sakis, Renan Santos\] Definir flag: Discutir no canal interno a necessidade de implementar uma flag individual por lead para o fluxo da inteligência artificial.
  - \[Isabella Sakis\] Configurar encerramento IA: Desenvolver a funcionalidade onde a IA encerra as interações imediatamente após realizar o transbordo para a fila do consultor.
  - \[Victor Hugo Moreira De Souza\] Implementar transbordo IQ: Configurar no prompt da IA a instrução para transbordar casos de clientes com IQ para o atendimento humano.
  - \[Victor Hugo Moreira De Souza\] Alinhar dados IQ: Alinhar com Isabella Sakis sobre o campo de identificação de IQ e a utilização correta dessa informação no prompt.
  - \[Isabella Sakis\] Subir documentos: Finalizar a implementação e subir a funcionalidade de validação para documentos de renda e residência.
  - \[Raul\] Adicionar botão transbordo: Incluir um botão na experiência do cliente para solicitar o transbordo para o atendimento humano.
  - \[Tatiana Nogueira\] Verificar cobertura: Verificar com Thiago Corga a cobertura do trabalho do Zé durante seu período de férias.

  
  

### **Detalhes**

  - **Mudança para Transbordo Automático**: Beatriz Sanches Da Silva abre a reunião pontuando que, devido às férias de Ridec e Decker, o escopo prioriza o transbordo automático em detrimento do parcial, o que empurra a entrega da esteira completa um pouco para frente ([00:00:53](https://docs.google.com/document/d/17MrPZ1tcbRkhSBrOjSrq0nw6Fe2s4pODVJ-Y25AP0EA/edit?ouid=108913238464406425154#heading=h.bn3ssn6qpazt)). Tatiana Nogueira alinha que o transbordo via planilha (parcial) já vinha sendo executado, restando aprimorar a passagem de bastão ([00:05:01](https://docs.google.com/document/d/17MrPZ1tcbRkhSBrOjSrq0nw6Fe2s4pODVJ-Y25AP0EA/edit?ouid=108913238464406425154#heading=h.hzehkenb1vk8)).
  - **Transferência de Conversas e Permissões**: Isabella Sakis explica que a entrega da transferência de conversas para o consultor na Twilio e a carterização podem ocorrer de forma independente, direcionando os leads para uma fila específica ([00:05:55](https://docs.google.com/document/d/17MrPZ1tcbRkhSBrOjSrq0nw6Fe2s4pODVJ-Y25AP0EA/edit?ouid=108913238464406425154#heading=h.35v07kstbagu)). Tatiana Nogueira relata dificuldades de acesso de um consultor no portal do agente, ao que Renan Santos orienta solicitar permissão via IAM, enquanto Isabella Sakis confirma a inserção do link da conversa na planilha ([00:07:07](https://docs.google.com/document/d/17MrPZ1tcbRkhSBrOjSrq0nw6Fe2s4pODVJ-Y25AP0EA/edit?ouid=108913238464406425154#heading=h.c2q8cqsmgzr0)).
  - **Escopo da Carterização Ponta a Ponta**: Renan Santos detalha que a carterização comercial no portal de operações foca no modelo ponta a ponta, onde um consultor associado a uma LAP acompanha o caso até a conclusão ou pagamento, sem retornar à inteligência artificial após o transbordo. Beatriz Sanches Da Silva questiona sobre a criação da nova fila na Twilio, e Isabella Sakis indica que a equipe tentará realizá-la de forma autônoma ou com o apoio de communication ([00:08:48](https://docs.google.com/document/d/17MrPZ1tcbRkhSBrOjSrq0nw6Fe2s4pODVJ-Y25AP0EA/edit?ouid=108913238464406425154#heading=h.uph5m5cear6)).
  - **Fluxo de Integração e Webhooks na Twilio**: Renan Santos descreve o fluxo onde as mensagens chegam na Twilio e a inteligência artificial atende até o limite de sua capacidade, transbordando para uma nova fila humana quando necessário ([00:10:50](https://docs.google.com/document/d/17MrPZ1tcbRkhSBrOjSrq0nw6Fe2s4pODVJ-Y25AP0EA/edit?ouid=108913238464406425154#heading=h.e2d14w8pskh)). A mudança de fila na Twilio dispara um webhook com os dados do cliente e o e-mail do consultor para que o CRM Bridge realize a carterização no Zoho ([00:13:27](https://docs.google.com/document/d/17MrPZ1tcbRkhSBrOjSrq0nw6Fe2s4pODVJ-Y25AP0EA/edit?ouid=108913238464406425154#heading=h.g6z92scvl8bx)).
  - **Mapeamento de Dados e Desafios de LAPs Múltiplas**: Renan Santos aponta a dificuldade de associar conversas na Twilio a uma LAP específica devido à falta de um ID próprio, dependendo de buscas por CPF e telefone ([00:14:19](https://docs.google.com/document/d/17MrPZ1tcbRkhSBrOjSrq0nw6Fe2s4pODVJ-Y25AP0EA/edit?ouid=108913238464406425154#heading=h.4sahiuu7ziee)). Isabella Sakis sugere enviar o ID da LAP como atributo no transbordo para agilizar o processo, embora se deva considerar a LAP como opcional devido a cenários legados e múltiplos registros para o mesmo cliente ([00:17:06](https://docs.google.com/document/d/17MrPZ1tcbRkhSBrOjSrq0nw6Fe2s4pODVJ-Y25AP0EA/edit?ouid=108913238464406425154#heading=h.ec3sk4ouhz1b)).
  - **Tratamento de Leads Rejeitados e Origination Border**: Isabella Sakis aponta que leads sem proposta aprovada ficam em um limbo na Twilio e sugere unificar o envio de leads aprovados para o Origination Border na nova esteira ([00:20:18](https://docs.google.com/document/d/17MrPZ1tcbRkhSBrOjSrq0nw6Fe2s4pODVJ-Y25AP0EA/edit?ouid=108913238464406425154#heading=h.fmnbjyhgyu5j)). Aurelio Saraiva e Renan Santos discutem a necessidade de conversar com o time de communication para compreender o papel exato do serviço Origination Border e onde conectar os eventos de step ([00:22:17](https://docs.google.com/document/d/17MrPZ1tcbRkhSBrOjSrq0nw6Fe2s4pODVJ-Y25AP0EA/edit?ouid=108913238464406425154#heading=h.8vugbheftzfh)).
  - **Fluxo Inverso de Alterações no Zoho e Sincronização**: Renan Santos explica o fluxo inverso a partir do Zoho e da LAP, onde ações como descarte de leads ou transferência entre consultores acionam o CRM Bridge para sincronizar as informações e atualizar a Twilio ([00:26:39](https://docs.google.com/document/d/17MrPZ1tcbRkhSBrOjSrq0nw6Fe2s4pODVJ-Y25AP0EA/edit?ouid=108913238464406425154#heading=h.a2syna9qayxc)). Beatriz Sanches Da Silva questiona os prazos, e Renan Santos esclarece que a equipe está avaliando as necessidades de integração em "spikes" antes de consolidar as tarefas e estimar o esforço total ([00:29:25](https://docs.google.com/document/d/17MrPZ1tcbRkhSBrOjSrq0nw6Fe2s4pODVJ-Y25AP0EA/edit?ouid=108913238464406425154#heading=h.9bfv068mjdwj)).
  - **Esforços de Desenvolvimento e Tarefas Técnicas**: Renan Santos enumera as tarefas mapeadas, incluindo a criação de fila em communication, transbordo da inteligência artificial, criação da carteira comercial no Zoho, endpoints para webhooks e adaptação da tela de backoffice, ressaltando que os testes entre os sistemas serão a etapa mais complexa ([00:30:29](https://docs.google.com/document/d/17MrPZ1tcbRkhSBrOjSrq0nw6Fe2s4pODVJ-Y25AP0EA/edit?ouid=108913238464406425154#heading=h.o7cgrlup89dx)).
  - **Encerramento de Conversas e Flag de Elegibilidade**: Isabella Sakis aborda o problema do encerramento de conversas que acabam reiniciando na inteligência artificial, propondo o uso de uma flag individual por lead para evitar retornos indesejados após o transbordo ([00:34:44](https://docs.google.com/document/d/17MrPZ1tcbRkhSBrOjSrq0nw6Fe2s4pODVJ-Y25AP0EA/edit?ouid=108913238464406425154#heading=h.pr398qsehioz)) ([00:39:51](https://docs.google.com/document/d/17MrPZ1tcbRkhSBrOjSrq0nw6Fe2s4pODVJ-Y25AP0EA/edit?ouid=108913238464406425154#heading=h.e7jnmrxgam9s)). Renan Santos e Isabella Sakis discutem a viabilidade de identificar se o lead está carterizado consultando o Zoho via CRM Bridge ([00:41:02](https://docs.google.com/document/d/17MrPZ1tcbRkhSBrOjSrq0nw6Fe2s4pODVJ-Y25AP0EA/edit?ouid=108913238464406425154#heading=h.fhzdckqh4pcq)).
  - **Canais de Notificação no Slack e Uso da Twilio**: Tatiana Nogueira e Renan Santos discutem o acesso da equipe comercial aos canais de notificação no Slack para resumos e alertas ([00:44:26](https://docs.google.com/document/d/17MrPZ1tcbRkhSBrOjSrq0nw6Fe2s4pODVJ-Y25AP0EA/edit?ouid=108913238464406425154#heading=h.eljdfu4t341o)). Renan Santos pontua que, na esteira antiga, o time comercial utiliza exclusivamente a Twilio como notificação de mensagens, tornando o Slack desnecessário para essa finalidade ([00:45:54](https://docs.google.com/document/d/17MrPZ1tcbRkhSBrOjSrq0nw6Fe2s4pODVJ-Y25AP0EA/edit?ouid=108913238464406425154#heading=h.88xr373crore)).
  - **Volumetria do Agente de Inteligência Artificial**: Tatiana Nogueira e Isabella Sakis verificam os dados de volumetria da última semana, registrando 230 conversas frente a 190 do período anterior ([00:47:50](https://docs.google.com/document/d/17MrPZ1tcbRkhSBrOjSrq0nw6Fe2s4pODVJ-Y25AP0EA/edit?ouid=108913238464406425154#heading=h.7f4gjznr7ngs)). Tatiana Nogueira decide manter o agente ligado e propõe alinhar com Raul e Érica a inclusão do botão de abandono na experiência da squad ([00:49:30](https://docs.google.com/document/d/17MrPZ1tcbRkhSBrOjSrq0nw6Fe2s4pODVJ-Y25AP0EA/edit?ouid=108913238464406425154#heading=h.etihwkwk16ba)).
  - **Validação de Documentos e Tratamento de Rejeições**: Isabella Sakis atualiza que as modificações para documentos de renda e residência foram enviadas para revisão, enquanto Victor Hugo Moreira De Souza e Isabella Sakis apontam ajustes nos prompts para alinhar a pré-validação da inteligência artificial com a rigorosa documentoscopia ([00:50:14](https://docs.google.com/document/d/17MrPZ1tcbRkhSBrOjSrq0nw6Fe2s4pODVJ-Y25AP0EA/edit?ouid=108913238464406425154#heading=h.4ozh8l54f9mt)). Renan Santos discute o cenário de rejeição na documentoscopia e a possibilidade de criar um fluxo de refluxo para o cliente ou consultor em vez de realizar o descarte automático ([00:52:30](https://docs.google.com/document/d/17MrPZ1tcbRkhSBrOjSrq0nw6Fe2s4pODVJ-Y25AP0EA/edit?ouid=108913238464406425154#heading=h.mlm7qwhz92pq)).
  - **Tratamento de Leads com Indicação Qualificada (IQ)**: Renan Santos avisa que a ativação de leads com Indicação Qualificada (IQ) retornará no dia seguinte e sugere adaptar a inteligência artificial para transbordar caso não saiba atender esses casos ([00:55:17](https://docs.google.com/document/d/17MrPZ1tcbRkhSBrOjSrq0nw6Fe2s4pODVJ-Y25AP0EA/edit?ouid=108913238464406425154#heading=h.dt0hb2g6kqsn)). Victor Hugo Moreira De Souza e Renan Santos discutem a necessidade de capturar os dados de IQ através do campo de acquisition ou das regras de política de contrato para evitar descartes incorretos ([00:56:53](https://docs.google.com/document/d/17MrPZ1tcbRkhSBrOjSrq0nw6Fe2s4pODVJ-Y25AP0EA/edit?ouid=108913238464406425154#heading=h.kj5411gqph0k)).
  - **Priorização do Transbordo e Incentivo aos Clientes**: Renan Santos abordou o problema de escolher entre priorizar o transbordo ou realizar ligações imediatas aos clientes, argumentando que a abordagem ponta a ponta aumenta a conversão. Tatiana Nogueira questionou essa prioridade, ponderando sobre a garantia de que o cliente realmente cairia no agente. Renan Santos argumentou que as quedas ocorrem atualmente por falta de incentivo, mencionando também que a equipe está em período de férias. O consenso foi priorizar o transbordo e avançar com o incentivo ao atendimento ponta a ponta ([00:59:21](https://docs.google.com/document/d/17MrPZ1tcbRkhSBrOjSrq0nw6Fe2s4pODVJ-Y25AP0EA/edit?ouid=108913238464406425154#heading=h.7ii545w0iume)).
  - **Execução e Paralelização do Transbordo com Victor Hugo Moreira De Souza**: Beatriz Sanches Da Silva propôs finalizar o transbordo nesta semana, indicando que Victor Hugo Moreira De Souza tratasse os casos com IK como handoff, enquanto os consultores de modernização tratam o restante ([01:00:11](https://docs.google.com/document/d/17MrPZ1tcbRkhSBrOjSrq0nw6Fe2s4pODVJ-Y25AP0EA/edit?ouid=108913238464406425154#heading=h.626osvh5wdsf)). Isabella Sakis pontuou que precisa realizar ajustes nas informações vindas da API, mas que partes da conversa podem ser resolvidas diretamente via prompt ([01:01:06](https://docs.google.com/document/d/17MrPZ1tcbRkhSBrOjSrq0nw6Fe2s4pODVJ-Y25AP0EA/edit?ouid=108913238464406425154#heading=h.wi7pfh6qz6vv)). Renan Santos sugeriu paralelizar o transbordo com Victor Hugo Moreira De Souza, e o consenso foi que Victor Hugo Moreira De Souza pode implementar a regra de prompt independentemente de um novo deploy ([01:00:11](https://docs.google.com/document/d/17MrPZ1tcbRkhSBrOjSrq0nw6Fe2s4pODVJ-Y25AP0EA/edit?ouid=108913238464406425154#heading=h.626osvh5wdsf)).
  - **Priorização do Ponto 2A para Interrupção da Inteligência Artificial**: Beatriz Sanches Da Silva e Renan Santos discutiram a necessidade de impedir que a inteligência artificial continue interagindo com o cliente após a realização do transbordo ([01:01:06](https://docs.google.com/document/d/17MrPZ1tcbRkhSBrOjSrq0nw6Fe2s4pODVJ-Y25AP0EA/edit?ouid=108913238464406425154#heading=h.wi7pfh6qz6vv)). Beatriz Sanches Da Silva solicitou que Isabella Sakis priorize o item 2A dessa lista para assegurar que casos transferidos para a planilha não abram conversas em outros cenários. O consenso estabeleceu que Isabella Sakis priorizará essa entrega e Victor Hugo Moreira De Souza deixará as instruções prontas para ativação imediata ([01:01:47](https://docs.google.com/document/d/17MrPZ1tcbRkhSBrOjSrq0nw6Fe2s4pODVJ-Y25AP0EA/edit?ouid=108913238464406425154#heading=h.ndxwljhmljul)).
  - **Status e Testes da Integração Topup**: Tatiana Nogueira relatou o problema de instabilidade na integração topup, explicando que a ferramenta está sendo ligada e desligada para testes e correções de pequenos cenários, com previsão inicial de entrega para o dia 8. Beatriz Sanches Da Silva cobrou o andamento devido a desalinhamentos prévios sobre o funcionamento do transbordo de perfil. O consenso foi atingido quando Tatiana Nogueira confirmou que os testes na BSP foram bem-sucedidos e Tatiana Nogueira garantiu que o recurso será lançado oficialmente ainda nesta semana ([01:02:39](https://docs.google.com/document/d/17MrPZ1tcbRkhSBrOjSrq0nw6Fe2s4pODVJ-Y25AP0EA/edit?ouid=108913238464406425154#heading=h.xmmz03tu9z6a)) ([01:04:29](https://docs.google.com/document/d/17MrPZ1tcbRkhSBrOjSrq0nw6Fe2s4pODVJ-Y25AP0EA/edit?ouid=108913238464406425154#heading=h.jdbn1ay71l2a)).
  - **Alinhamento Final das Entregas da Semana**: Beatriz Sanches Da Silva conduziu o fechamento consolidando as responsabilidades técnicas, determinando que Isabella Sakis priorize a criação da fila e o item 2A, enquanto as equipes de comunicação e ferramentas ajustam o CRM e a plataforma Azure para efetivar o transbordo. Adicionalmente, Victor Hugo Moreira De Souza aplicará o bloqueio no handoff, e a equipe trabalhará para entregar renda e residência nesta mesma semana. O consenso encerrou a reunião com o alinhamento completo das entregas pactuadas ([01:05:29](https://docs.google.com/document/d/17MrPZ1tcbRkhSBrOjSrq0nw6Fe2s4pODVJ-Y25AP0EA/edit?ouid=108913238464406425154#heading=h.1ct58ps4ad2x)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=vpVqS47YwDNW_wWtlZIpDxIROBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 21, 2026

## **Integração AI Factory x Modernização - Transcrição**

### **00:00:53**

  

**Renato Filippelli:** ب

**Aurelio Saraiva:** Beleza. Так.

**Kauan Takeda:** Hello. Boa tarde,

**Aurelio Saraiva:** E boa tarde,

**Renato Filippelli:** Boa tarde, Sh. Yeah.

**Isabella Sakis:** Oi, boa tarde pessoal.

**Renato Filippelli:** Boa tarde, Ok.

**Kauan Takeda:** Boa tarde,

**Beatriz Sanches Da Silva:** Boa tarde, pessoal.

**Renato Filippelli:** Boa tarde,

**Isabella Sakis:** Boa tarde, Ok.

**Renan Santos:** Boa tarde,

**Isabella Sakis:** Boa tarde.

**Tatiana Nogueira:** Boa tarde.

**Marcelo Rodrigues (Marcelinho):** ดี

**Beatriz Sanches Da Silva:** Boa tarde.

**Isabella Sakis:** Oi, boa tarde.

**Tatiana Nogueira:** Olha, Andolou já.

**Beatriz Sanches Da Silva:** Foi uma semana só. Férias rápida.

**Tatiana Nogueira:** R

**Beatriz Sanches Da Silva:** Hum. Boa. Tá. que do nosso lado, o Ridec e o Decker não vão entrar porque ambos estão de férias. Tem alguém do lado de vocês que a gente precisa esperar entrar aqui?

**Tatiana Nogueira:** podemos começar. Right.

**Beatriz Sanches Da Silva:** Boa. Seguinte, eu estava de férias, né, mas eu já entendi aqui com o pessoal o que aconteceu na última semana e vi que teve uma tratativa que o Renan também puxou lá no grupo de modernização que a gente ficou de confirmar aqui no nessa agenda,

  
  

### **00:05:01**

  

**Tatiana Nogueira:** É, eu acho que Ah,

**Beatriz Sanches Da Silva:** mas só para ver se eu tô na mesma página que todo mundo e se todo mundo tá na mesma página.

**Tatiana Nogueira:** vai lá. Boa.

**Beatriz Sanches Da Silva:** Eh, a gente agora entendeu que transbordo parcial talvez não atenda e tenha os mesmos resultados que a gente imaginou que teria. Então, a gente mudou pro foco seu transbordo automático. Aí tem coisas que devem ser feitas aqui do nosso lado e coisas que vocês também estão fazendo do lado de vocês quanto a carterização e afins. E aí isso faz com que a gente também atrase pasta completa, né? A gente joga e passa completa um pouquinho pra frente porque a gente tá priorizando o transbordo. Estamos na mesma página, certo?

**Tatiana Nogueira:** Isso daí eu só preciso entender porque assim a gente já tá fazendo transbordo na planilha, né, que é o parcial que a gente tá chamando. Eh, e aí a gente teve esse alinhamento na semana passada de melhorar essa passagem de bastão, né?

  
  

### **00:05:55**

  

**Tatiana Nogueira:** Aí esse melhorar a passagem de bastão, esse transbordo que que a gente tá contemplando? Eh, porque a gente aqui do lado de CJ, a gente tá criando a carteira ainda, né? Qual que é a evolução que vocês já previram?

**Isabella Sakis:** Eh, eu vou falar aqui, mas eu tô com um pouquinho sem voz. Resultados do Imperson. Não, já tava, eu já fui assim para São Paulo, mas piorei. Eh, mas o que a gente consegue entregar é em duas partes, na verdade, uma delas é de transferir a conversa pro consultor na tuílio e a outra é fazer com que essa transferência na tuího, que é a empurrada também chame caracterização, que é o que vocês estão construindo. Então, a gente consegue entregar as duas coisas de forma independente. Aí eu tô puxando essa parte já de conseguir transferir a conversa pro consultor na tuío. Aí vai ser direcionado para algum dos dos consultores que estiverem na fila que for criada, a fila destinada só para esses leads. Yes.

**Tatiana Nogueira:** Tá. Eh, aí eu também tinha pedido, Isa, para colocar para o link da conversa, né?

  
  

### **00:07:07**

  

**Tatiana Nogueira:** Eh, lá na planilha, o que eu fiz, eu perguntei para você, ah, qual que é o caminho, né? Aí eu disponibilizei lá pro comercial e aí eles conseguiram acessar, mas parece que teve um consultor que não conseguiu da falei até pra Ana Brum te procurar, não sei se ela te procurou, porque não sei se é do seu lado alguma coisa ou se é alguma coisa do nosso lado aqui de permissionamento também,

**Renan Santos:** acessar a planilha da

**Tatiana Nogueira:** não acessar aquela conversa no portal do agente.

**Renan Santos:** tá a conversa em teoria é no backoffice agora lá aí a permissão de

**Tatiana Nogueira:** Isso é a gente.

**Renan Santos:** backoffice não necessariamente acho que a M que dava acesso lá né? Vocês podem pedir para IAM eu acesso lá a ferramenta ali, tá?

**Tatiana Nogueira:** Ah, tá bom. Eh, porque daí,

**Isabella Sakis:** Eh,

**Tatiana Nogueira:** Isa, se for te dar trabalho e colocar na planilha o link lá, nem precisa, entendeu? Eu já ensinei.

**Isabella Sakis:** eu coloquei agora de manhã já.

**Tatiana Nogueira:** Ah, coloca. Ah,

**Isabella Sakis:** Eh,

  
  

### **00:08:00**

  

**Tatiana Nogueira:** então tá.

**Isabella Sakis:** já eu tava só esperando algum caso para mandar para vocês,

**Tatiana Nogueira:** Uhum.

**Isabella Sakis:** mas eu coloquei lá conversa. Aí eu não sei se tem que fazer algum mapeamento para que vá do make pra planilha. Provavelmente sim.

**Tatiana Nogueira:** Ah, tá bom.

**Isabella Sakis:** Ou adicionar a coluna lá.

**Tatiana Nogueira:** não está aparecendo na planilha, então

**Isabella Sakis:** É, não cheguei a olhar. Eu tô tô enviando. Aí depois eu vou mandar lá qual é o nome do do campo para ver o que que tem que ser feito para adicionar. Mas aí é com vocês. Isso tem que mapear. Eh, e o Alice, a o Wallace veio falar comigo,

**Tatiana Nogueira:** Uhum.

**Isabella Sakis:** não sei se é esse o consultor,

**Tatiana Nogueira:** Ah, ele é,

**Isabella Sakis:** ele veio perguntar como pedir permissão.

**Tatiana Nogueira:** é, acho que não deve ser ele porque ele é líder, mas é, ele deve tá vendo pro time dele, então.

**Isabella Sakis:** Tá aí, eu mandei para ele lá o formulário para pedir permissão paraa plataforma.

**Tatiana Nogueira:** Ah, então pronto, então tá resolvido.

  
  

### **00:08:48**

  

**Tatiana Nogueira:** Mas se aparecer na planilha, já que você fez, melhor ainda. Tá beleza. É, aí eu só preciso pegar a conversa aqui no slide porque eu tinha falado para colocar o Kauan e a Naionara na

**Renan Santos:** M.

**Tatiana Nogueira:** conversa de hoje pra gente já falar de alguma coisa, né? Alguém lembra? Não vou pesquisar aqui.

**Renan Santos:** É a carterização mesmo. Vou compartilhar aqui o

**Tatiana Nogueira:** Mas o que que especificamente que a gente ia falar? A gente precisa refinar alguma coisa?

**Renan Santos:** mais ou menos.

**Beatriz Sanches Da Silva:** Antes de eu entrar nisso,

**Renan Santos:** Deixa eu

**Beatriz Sanches Da Silva:** não sei se vocês vão falar sobre eh quem vai criar essa fila já existe lá na Tuilho, que a que a Isa vai direcionar a Mas aí quem vai criar a gente,

**Renan Santos:** ainda não.

**Beatriz Sanches Da Silva:** vocês como que ficou isso?

**Renan Santos:** Acho que vocês,

**Isabella Sakis:** Eh,

**Renan Santos:** se possível.

**Isabella Sakis:** eu puxei para ver se a gente consegue fazer aqui sozinho essa criação de fila e redirecionamento. E o que a gente não conseguir da gente vai puxar a communication.

  
  

### **00:09:42**

  

**Beatriz Sanches Da Silva:** Beleza, fechou. Pode, pode puxar aí, Renan.

**Renan Santos:** Boa. Então, peguei ali o da tradou fazer um resumo primeiro do que que é a caracterização que a gente tá falando. Eu tô num época errado. Pera aí. Descagada. Ah, tá aqui o Deixa abrir ele. Chegar o comentário aqui para me esquecer, tá? Então, a gente tá falando aqui da caracterização, né, do time comercial no portal de operações. A gente discutiu bastante sobre carteira ponta a ponta e carteira para decisões existidas, tá, lá no presencial. E antes disso a gente já tava com essa ideia também. Então a gente tá focando aqui no que seria a carteira ponta a ponta, tá? Um comercial associado a uma LP. Esse comercial atende essa láp até o final. Ele é responsável pelo fechamento, pela conclusão daquela lápida ali, seja o descarte, seja até o pagamento, tá? Eh, uma vez transbordado da IAP pro comercial nesse modelo, a não volta mais para IAP. Toda conversa passa só com comercial.

  
  

### **00:10:50**

  

**Renan Santos:** Então essa esse é o escopo aqui em relação à conversa, tá? o no detalhe aqui o que a gente tem eh como seria isso já com as integrações que a gente tem eh, hoje e que a gente vai criar novas, tá? Então, sempre que o cliente responder uma régua transacional ou quando ele enviar uma mensagem no WhatsApp ali, né, que chegue para nós aqui, a gente pode incentivar isso de outras formas, tá? Eh, sempre 100% dos leaders vão falar com a em todos os casos, tá? A gente não vai ter nenhum filtro antes aqui que não caia para o atendimento, pelo menos nessa primeira entrega. Aá vai atender esse cliente até onde ela conseguir, até onde ela puder. Se a Ia entender que não consegue atender aquele cliente, seja por falta de feature, seja porque ela não entendeu o que o cliente quer, seja porque o cliente pediu para falar com humano, qualquer que seja o cenário, ela vai transbordar, vai fazer o transbordo pro comercial, que a gente chama, tá? Que que é esse transbordo pro comercial?

  
  

### **00:11:43**

  

**Renan Santos:** Hoje é a planilha que a gente estava conversando mais cedo. Hoje a Iá manda uma mensagem para um point que a gente tem lá no make e esse make cria uma nova linha numa planilha que o time comercial tá usando. Eh, hoje tava com problema ainda que eu imagino que a gente vai resolver, que a IA depois de transbordar ela Ela recebia a resposta de volta e continuava.

**Aurelio Saraiva:** Что?

**Renan Santos:** Isso acho que vocês iam ajustar ao longo da semana ali. Não sei se já foi concluído, tá? Mas em tese, mesmo cenário, mesmo agora na planilha, quanto próximo, quando a transborda e a não responde mais que cliente. Toda mensagem vai para tu nesse cenário aqui. Ou no caso ali da planilha deveria ser tu também, mas enfim, vamos focar novo aqui. Toda toda a mensagem vai paraa Twily. Aliás, deixa eu voltar atrás aqui no que que é a integração com a Twil aqui, tá? Na prática, as mensagens não chegam para Iá, tá? Elas chegam na trilho, a Twil segmenta como uma mensagem que vai para Iá e coloca numa fila da IA lá que não tem nenhum atendimento humano.

  
  

### **00:12:38**

  

**Renan Santos:** Eh, vamos corrigindo aí se não se não for isso, tá? Mas é o que eu tinha entendido lá, cai para uma fila lá que uma fila fica tipo num limbo ali, daí a eh não cai para nenhum atendimento humano. Ah, quando a transborda, na prática, o que ela faz é transferir para uma fila que tem humanos. Ela transfere da fila da Iakaca, não tem ninguém para uma fila que tem pessoas lá. Na antiga, isso é feito uma fila específica lá, a gente vai criar uma nova aqui para ser feita aqui. Então, uma das atividades é criar essa fila para ir a poder transbordar para essa fila nova. Nessa fila nova vão ter os consultores que atendem na estrutura nova, que hoje são dois, é o Lucas e mais um lá para esqueci o nome, não é o L, é o outro outro cara lá. Vão ter essas duas pessoas nessa fila e aí eles vão conseguir conversar com o cliente pela TIL naturalmente como fazem na antiga. Eh, e aí a deixa de interferir, né? e a deixa de responder as mensagens fica sempre comercial.

  
  

### **00:13:27**

  

**Renan Santos:** Então esse processo aqui IA transborda lá paraa trilho, na prática ela tá trocando a fila lá na trilho, tá? Eh, quando acontece uma mudança de fila na trilho, a gente recebe uma notificação de web hook da Til lá, do sistema da do time da Twil de Communicator, que avisa pra gente o os dados do lead ali e para qual consultor aquele lead foi associado. Então, quando a gente joga para uma fila, a Till vai procurar um consultor disponível. O primeiro que ela achar que tá disponível base nas regras dela lá, ela vai marcar. Quando ela marca, ela manda uma bhook pra gente. N est chega hoje assim, né? Então vai ser uma réplica aqui. Manda o web pra gente com dados do cliente e com a o e-mail do consultor para poder fazer a carterização do nosso lado, tá? Na esta antiga carterização do MDO, na nova a carterização vai ser feita aqui no na Z, tá? Então o que que vai ser esse fluxo de carterização na nova? Mesmo esquema.

  
  

### **00:14:19**

  

**Renan Santos:** Webhook vai enviar um webhook pra gente avisando os dados da proposta. Por que que eu tô falando dos dados da proposta? Eh, na verdade eles tem o dado do cliente lá, só eles não mandam pra gente a lato nem nem o ID. Eles vão mandar o CPF do cliente ou o telefone e a gente tem que buscar a LAAP com base nesses dados, tá? O problema que já existia nessa antiga é um problema que a gente vai continuar tendo aqui porque ainda não foi resolvido. Aí a gente tem que lidar com isso, tá? Então a Twin quando rolar uma caracterização, ela manda o web hook. Quem vai ouvir esse web hook, pelo que a gente conversou aqui, se é bridge, que é o sistema que se conecta com a Zoo, tá? vai ouvir o web, eh, vai buscar a LAP relacionada aos dados desse cliente. e vai enviar para Zorro como carterização. Então esse aqui é o processo de conversa quando a gente transbordar eh pro consultor, ele mandou hook falando qual que é a fila e qual que é o qual que é a fila, não, né?

  
  

### **00:15:14**

  

**Renan Santos:** Qual que é o consultor associado. CRM Bridge busca os dados da ficha e manda para Zorro ficha mais eh e-mail do consultor. Eh, o portal de operações seria o paralelo ao MDO lá que o pessoal olha o a ficha do cliente, tá? Então eles vão eles, eles têm a trilho para poder ver quais são os clientes na carteira e tudo mais para conversar. O portal é mais uma lista ali, é mais um reforço eh para eles terem essas informações, enfim, fora da trilho também, tá? Eles sabem quantos livros tem na carteira deles e e enfim. Eh, em resumo, vai ser só isso, tá? Basicamente visualização aqui do portal de operações para eles poderem ver a carteira e poder clicar ali para ir para detalhe da ficha de cada de cada link, tá boa? Fiz o caminho completo aqui, se tiverem dúvidas, vou responder do Renato primeiro aqui. Não tem, cara, não tem um ID que relaciona o que a gente manda para Twitter. Eh, a gente até manda para Twitter uma ficha do MDO lá que vira um campo, mas eles não guardam do lado deles um ID da Lap, um ID do core, por exemplo, para associar, tá?

  
  

### **00:16:13**

  

**Renan Santos:** Eh, isso é um problema lá atrás, quando eles tinham de comunicação, ele era interno, a gente conseguia criar uma conversa para cada ficha de forma separada. Nawil não tem como, pelo que eu entendi, não sei se descobriram uma forma, tá? Mas foi implementada dessa forma porque não tinha como associar uma conversa com cada ficha. Paraa tril é sempre um telefone e aquele telefone eu não consigo começar uma conversa e associar com uma ficha e uma segunda conversa com uma segunda ficha, mesmo que seja do mesmo telefone, né? Então, para eles lá é sempre telefone. Então, quando o cliente manda mensagem, eles conseguem a partir do telefone pegar o CPF do cliente e mandar pra gente. Só que eles não tem como saber qual que é a LAP relacionada à conversa que ele tá trazendo. Então, o que a gente faz lá é eles mandarem web com esses dados. A gente busca do nosso lado uma ficha ativa com aqueles dados CPF mais telefone e tem alguns probleminhas com isso, mas hoje é como funciona na esfera antiga e é como a IA tem feito também, se eu não me engano.

  
  

### **00:17:06**

  

**Renan Santos:** quer cumprimentar iso.

**Isabella Sakis:** O que eu ia dizer é que eu ainda precisaria validar com communication isso, mas olhando o código e como é implementada a chamada desse web hook, me parece que como com os leads da esteira nova, os leads vão ser eh 100% todos enviados para quando forem pro consultor humano vão ser enviados do nosso fluxo da IA, eh a gente consegue mandar atributos nesse transbordo. Aí e o que eu pensei que talvez a gente poderia mandar como atributo esse ID da Lape da Lap esse end point de carterização podia ser direto com a ID da Lap sem precisar ser com o telefone CPF, mas ainda precisa de validação com communication para ver se tá OK para eles, se não vai interferir em outros fluxos. Mas eu entendo que na esteira legada, Isso não é possível, porque sempre a conversa é a partir da mensagem que chega do cliente e é isso que é empurrado pros consultores. E aí só com o número de telefone e CPF eles não conseguem saber qual que é a LAP. Aí diferente da IA que a gente já associa a conversa a uma láp sempre.

  
  

### **00:18:18**

  

**Isabella Sakis:** Então, a gente já vai ter essa LAP no momento do transbordo e a gente consegue enviar atributos para para esse end point de transbordo. E aí, atualmente a gente já envia como atributo eh o produto, os os dados do lead, né? Enfim.

**Renan Santos:** Boa. Acho que dá para dá para ter, dá para mandar o atributo, dá para retornar o atributo, mas não dá pra gente assumir que sempre vai ter ele. Então, de qualquer forma, eu eu acho que funciona, tá? Para nós facilita. Se já receber a LAP, é muito mais rápido que eu buscar láp direto do que ficar buscando pro CPF. Então, reduzo um processamento ali, mas a gente vai ter que eh vai ter que considerar que a LAAP é opcional, porque vai ter cenários em que ele não tem. Talvez a gente comece com essa ideia de 100% a e a BU chegue pra gente, fale que não quer assim, pensando em alto e pode ser que outra BU não queira assim. Eh, sei lá, home quer sempre que caia pro consultor e em alguns cenários e outros não, outros vai para então não é hoje é 100% para alto, mas pode ser que mude para alto, pode ser que mude para outros produtos.

  
  

### **00:19:23**

  

**Renan Santos:** Então a gente não tem certeza que vai seguir dessa forma, mas acho que acho que vale a pena. Se a gente tiver como já associar a lápis lá, eh, é melhor, cara. A gente a gente tem o um outro problema da esta antiga é múltiplas lápis pro mesmo cliente, porque lá é comum o cliente criar e ficar com duas na esteira ao mesmo tempo. Então isso dificultava bastante também a questão de associar que a gente espera não ter na nova, tá? Eh, então eu acredito que a gente vai conseguir seguir sem esse problema na nova. E aí você pode considerar sempre a última lap da pessoa, alguma coisa do tipo, né?

**Isabella Sakis:** Ah, perfeito. Eu acho uma boa assim considerar como opcional e já surgiu com as três possibilidades assim de eh LAP, telefone, CPF. Sobre a pergunta do Marcelinho aqui, sobre a funcionalidade do do WhatsApp, permitir um ID. Eu não sei muito bem como avançou isso, mas se que o communication ia lidar com isso. Então não tenho mais detalhes. Não sei se alguém aqui na cal tem.

  
  

### **00:20:18**

  

**Renan Santos:** Não tenho também. Eh, mas não sei como que eles vão lidar, porque se eles receber só um ID sem telefone, não vão lidar de forma alguma. Tem que armazenar o ID em algum lugar,

**Isabella Sakis:** Sim,

**Renan Santos:** né?

**Isabella Sakis:** sim. Ah, aí sobre essas outras questões, eh, por exemplo, na esteira antiga, quando entra um lead que não tem proposta aprovada, que foi rejeitado em crédito, enfim, que já foi descartado, ele vai para uma fila de visitante ou de limbo. os leads da esteira nova, eles estão realmente ficando num limbo, eles não estão indo para pra fila nenhuma, porque a gente só selecionar o lead, ele tem um, essa pessoa tem uma lapiva com o status oning, né? Aí sim. A a gente direciona para Iá. Se não tem, aí ela fica lá num limba, não sei muito bem para qual fila tá indo,

**Renan Santos:** Eu

**Isabella Sakis:** se tá indo para alguma fila da estegada. Aí, se vocês quiserem que isso seja direcionado para alguma fila da esteira nova, tem que ser feito alguma coisa relacionada a isso, uma redirecionamento.

  
  

### **00:21:19**

  

**Renan Santos:** não entendi isso. antes de para ou depois que a transbordar

**Isabella Sakis:** É porque a IA ela faz uma um intercept, né, lá na Til, ela intercepta quando chega a mensagem e vê,

**Renan Santos:** certo.

**Isabella Sakis:** ah, essa lápia é válida, então manda para se não segue no fluxo. E o fluxo que tem lá é da esteira legada. Se não reconhece o lead, vai para um uma fila de limbo. Então,

**Renan Santos:** Entendi.

**Isabella Sakis:** se vocês quiserem que vá para alguma outra fila que seja da esteira nova, acho que talvez tenha colocar um redirecionamento lá na tuilho. E também tem uma outra coisa que é atualmente, lembra René, que quando a gente começou a atender, a gente precisava que os leads fossem mandados paraa Origination Border, para Origination Border conhecer os leads da Estera Nova, né? assim que o crédito fosse aprovado. Aí a gente tá fazendo isso do nosso lado. Eu entendo que agora que vocês vão ter essa integração, vale a pena passar para fazer do lado de vocês para ficar tudo unificado, né?

  
  

### **00:22:17**

  

**Isabella Sakis:** Então quando o crédito for aprovado, mandar pela primeira vez o lead pro origination border. Faça parte do serviço de vocês também.

**Renan Santos:** Boa. Eu concordo que não deveria ficar na EA, mas não acho que deveria ficar nesse ser bridge aqui, tá? Ele é para conectar com a zorra o objetivo dele ali. Eh, mas não sei, tá? A gente precisa ter mesmo, porque lá a gente tinha o communication, né? Comunication refim, que é quem fazia esses trâmites e tem uma parte que acabava no se engagement. Então a gente tinha um um sistema de carterização e um sistema de comunicação. Ambos ali estavam sendo usados em alguns cenários, tá? Não sei, Aurélio, se a gente tem a ideia de manter algum desses sistemas, não não manter exatamente o sistema, mas esse conceito de ter um sistema communication faz integrão, ou se deveria ser a própria LAP. LAP quando identificar que foi aprovado um lead ela integrar com esse origination border de communication.

**Aurelio Saraiva:** Mas se ela foi, o lead foi aprovado, isso emite um step e step é mandado para communication.

  
  

### **00:23:18**

  

**Renan Santos:** A step é mandada para communication,

**Aurelio Saraiva:** Tudo é tudo eh é mandado para CR maior e é mandado para para segment.

**Renan Santos:** mas aqui é diferente, tá? Não é communication CRM, não é ele é um sistema deles lá que é o origination border o nome. Eh, se eu tô entendendo, esse sistema deveria ouvir esse evento e ele lidar com isso lá,

**Aurelio Saraiva:** É, talvez, não, não sei, tá? Teria que dar, eu preciso entender o que que esse serviço exatamente faz, tá? Pra gente olhar certinho.

**Renan Santos:** tá?

**Aurelio Saraiva:** Mas eh, teoricamente a gente já tem esses eventos aí de step, tá? Que deveria ter essa função. Então, precisa saber onde que a gente vai conectar, né?

**Renan Santos:** Boa. Então, preciso de uma conversa com tipo de comunication para entender ali, tá?

**Aurelio Saraiva:** Так.

**Isabella Sakis:** que todas as alterações do lead, seja carterização ou mudança de fila, eh quando ele vai ser descartado, elas precisam ser mandadas para origination border. Então na esteira legada, isso tudo tá concentrado em communication auto refim, que reage a todos esses eventos de aprovação em crédito, carterização, descarte,

  
  

### **00:24:22**

  

**Aurelio Saraiva:** Угу.

**Isabella Sakis:** etc. E aí paraa Estera Nova,

**Aurelio Saraiva:** Угуm.

**Isabella Sakis:** quando a gente foi começar a atender com com IA, a gente viu que não tava sendo encontrado lead. Então a gente eh chegou na daí até conversei com Francisco de Comunication, daí ele falou isso, ah, todos os leads precisam ser mandados paraa Origination Border para que eles sejam reconhecidos. Aí, então a gente adicionou lá um listener do evento de crédito aprovado para mandar ele, que aí no fim só manda o CPF e o produto. Só isso que é mandado.

**Renan Santos:** E a fila também às vezes, né, acho que tem esse fluxo, né, de escolher a fila.

**Isabella Sakis:** Eh, nesse caso, como ainda não tinha para ter nova, daí não é mandado fila nenhuma.

**Renan Santos:** Ah, boa. Tá.

**Aurelio Saraiva:** Tá. Eh, eu vou puxar um papo ali com communication para ver o que que o serviço origination board tá fazendo, né? Porque pelo nome ele só deveria ser um gate, assim como ser breeder, né? Ele não deveria ter regra nenhuma para fazer tomar qualquer tipo de decisão Угу.

  
  

### **00:25:25**

  

**Isabella Sakis:** É, eu entendo que ele funciona como um gator mesmo.

**Renan Santos:** Ja.

**Isabella Sakis:** Ele é, ele não consome nenhum evento, daí ele é chamado para enviar os dados do líde

**Renan Santos:** Isso a gente aciona eles vend points. Olha, eles não consomem no evento interno. Boa. Mais alguma dúvida desses pontos? Acho que de comunication tem que conversar com eles lá. Eh, só que é blocker aqui, tá? Eu se eu preciso mandar já na hora da carterização, eu já tenho que nesse fluxo aqui, eu teria que ter isso já, tá? Na verdade, não, porque tá no tá na I ainda, né? Mas acho que no futuro para tirar da Iá esse processo e trazer para interno aquilo.

**Isabella Sakis:** Isso. E aí é, não é blocker pra gente conseguir transferir a conversa pro consultor. Então toda essa questão da comunicação com origination border, ela é interessante para que se mantenha na tuilha atualizado qual é o consultor, qual é o status, enfim.

**Renan Santos:** M.

**Isabella Sakis:** Mas pra gente conseguir transferir da IA pro consultor, a gente só precisa transferir para essa fila que seria transbordo da IA da nova esteira, em que estariam lá esses consultores.

  
  

### **00:26:39**

  

**Isabella Sakis:** Então,

**Renan Santos:** Boa.

**Isabella Sakis:** a gente não precisa necessariamente que eh seja caracterizado para eles, para que eles consigam atender nailho. Так.

**Renan Santos:** Beleza, fechou. Então agora esse é o caminho de ida aqui, tá? da mensagem até a caracterização. Eh, tem um caminho aqui, uma vez que tá na Zorro, o Bit caracterizado, algumas coisas podem acontecer aqui, tá? Eu posso descartar o lead que entra um pouco nisso que a ISA tava comentando. Eu tenho que sincronizar com a trilha algumas dessas coisas. Eu posso descartar o lead aqui na Zorro, eu posso transferir de um consultor pro outro. Acho que de status primeiro a gente tem descartado e pago. São os estatus que importam mais ali, tá? Eh, a curto prazo. Esses dois são os principais. Tem um terceiro status, eh, tem esses dois status, tem um terceiro caso, que não é bem um status que acontece na serra antiga, que é o desassociar. Eu não descarto o lead, mas eu desassocio daquela pessoa, a consultor que tá ali, depois que ele faz as tentativas.

  
  

### **00:27:42**

  

**Renan Santos:** Então ele tem umas regras lá de três tentativas e fez três tentativas de contato, sem sucesso, eu desassocio o lead e lá na estrela antiga ele volta pro surprise. Como aqui não tem esse dinâmica de surprise, pode ser que esse status não exista, tá? Uma vez que tá com aquele comercial, se ele não conseguir contato, ele descarta. Eh, não, não vai ter cenário de voltar para uma fila, tá? A gente não tem isso. Então aqui se o se o descartar, na verdade, não, né? Porque o cliente pode entrar como eh auto serviço ainda, ele pode seguir. Então a gente tem que saber como lidar com esses casos, tá? Do comercial não conseguir entrar em contato. Mas a princípio não deveria ter essa essa feature, tá? De levar ele para uma fila. É possível fazer na zorro, mas não tá no escopo inicial aqui, tá? E o segundo caso ali é de transferência que eu comentei. Então, uma pessoa eh que é liderança ali dos consultores pode trocar de consultor, pode pegar uma lap que tá com consultor e passar para um outro consultor.

  
  

### **00:28:34**

  

**Renan Santos:** Tanto a transferência quanto a alteração de status, elas precisam ser informadas lá para cri nesse mesmo processo do origination board que a gente comentou. Eh, e nesse caso aqui, como a origem é Azorro, a gente usaria o próprio CRM Bridge para isso, tá? É por isso que eu tô chamando de caminho inverso. Azorro faz alguma alteração. CRM Bridge escuta isso como evento da Zorro. Então vai escutar um evento de, nesse caso aqui é de troca lá de de troca de perfil ali, né? Troca de usuário de da ficha, quem que é o usuário associado com aquela ficha. E a gente tem que informar a Twiler, porque lá na Twitter tem que sincronizar. Então a Twil vai tirar do consultor anterior e colocar pro consultor que eu passei como consultor novo. Essa aqui é a dinâmica. Então tem esse cenário aqui a partir da Zorro e vai ter um cenário que não tava desenhado aqui, tá? Que a gente precisa também que é a partir da própria LAP. Quando a Lap atualizar hoje o CRM Brit já vai ainda não escuta o que a gente tá ajustando, tá?

  
  

### **00:29:25**

  

**Renan Santos:** Mas ele vai passar a ouvir eventos da LAP de alteração de status para atualizar na Zoom. Então quando a LAP for descartada eu desassocio aqui o comercial. Quando a LAP for paga, agora não lembro se preciso dos dois, mas acho que é principalmente descartado ali, que é o principal. Eh, e a mesma coisa eu tenho que fazer com a Twil. Quando a Lápis for descartada, eu vou desassociar na Zorro o lead e esse desassociar vai ter que ser enfirmado para Twil. Ele vai ter esse caminho também, tá? Não tá muito claro no desenho, mas tem esse cenário. Então são eh essas coisas que a gente tem que fazer do nosso lado aqui, tá? Alguma dúvida dessa dessa volta? Yeah. de alteração da Zorro ou alteração de status da LP.

**Beatriz Sanches Da Silva:** Não. Aí, Renan, só para entender próximos passos. Eu entendi que que vocês vão fazer isso, mas já tem uma previsão de quando vocês vão conseguir ter isso certinho.

**Renan Santos:** Ainda não. A gente tá avaliando primeiro o que que seria necessário paraa integração com a trilho ali pro CR Bridge integrar com a trilho.

  
  

### **00:30:29**

  

**Renan Santos:** A gente vai ter uma segunda verificação para integrar com a Azorro. Eh, o que que precisa para integrar com a Zorro em relação a evento, ouvir eventos da Zorro e tudo mais. ali o que que a gente consegue de informação. Eh, são duas spikes basicamente ali, uma vez que a gente tenha isso finalizado, a gente vai ter as tarefas já mapeadas,

**Beatriz Sanches Da Silva:** Угуm.

**Renan Santos:** tá? Com as tarefas certinho, a gente consegue ter uma uma visão, um de esforço mais ampla. Teoricamente, o que eu mandei lá no canal seria mais ou menos ali o que a gente precisaria, tá? O tinha uma lista dessa aqui que tava marcando se areal ou não, mas acho que não tá na história aqui. Enfim, mas esses três primeiros aqui seriam mais acho que os dois primeiros aqui. Enfim, a gente teria aqui o essa criação da nova fila lá no em communication, tá? O transbordo da IA paraa fila lá. que é o time de ar faz o web hook aqui também é communication e aqui o que eu tô colocando como communication é o que eu tinha combinado com a ISA lá de time da IA ver se eles conseguem implementar.

  
  

### **00:31:35**

  

**Renan Santos:** Então talvez vocês mesmos consigam se depender de communication senão a responsabilidade mesmo lá pelo sistema e tudo é é de communication tá a só tem que ver se a gente consegue fazer nurs e daqui para baixo é tudo suj tools, tá? Então, o que a gente teria aqui do nosso lado? Criar uma carteira comercial eh na Zovon, que é a estrutura lá de carterização mesmo, eh, os mesmos moldes de autofim ali que a gente já tem, tá? Então, seria uma uma réplica. Isso aqui pode ser que a gente dependa de alguma de um de um bem fornecedor, né? É, do time da web lá, que é quem fez as integrações com a Zorra. Eh, talvez a gente não dependa. Em teoria, o time de corporate tools conseguiria ajudar aqui, só que nas últimas conversas que a gente teve com eles, eles estão bem cheio de coisas lá e não vão conseguir atuar tão logo em demandas nossas, tá? Mas pode ser que a gente também consiga atuar. Então vai verificar aqui com junto com o time se a gente mesmo consegue puxar essa integração sem depender de nenhum time externo, tá?

  
  

### **00:32:35**

  

**Renan Santos:** O restante é tudo nosso mesmo. Então são as integrações ali criadas. me pedir point para receber a hook do da trilho, criar o o web hook na Zorro lá, né, para para acionar o bridge quando for alterado. E ouvir esse end point, esse web hook da Zorro no ser bridge. É basicamente a transcrição. Ali que eu não coloquei aqui que faz diferença aqui, tá? eh a questão de ouvir os estatus Ouvir troas de status. É que esse aqui já tá em desenvolvimento, mas eu vou colocar aqui para referência, tá? Trocas de status da LP. Flu aqui carteira. Isso aqui, tá? Eu vou deixar aqui, mas isso a gente já tá fazendo outro outra demanda, né? E daí por último seria adaptar a tela, tá? A gente tem uma tela de backof lá já que já existe paraa integração da Zorro com autofim. A gente usaria a mesma tela pro time comercial. Então a adaptação é pequena ali. A gente só tem que na Zorro associar a LAAP com times diferentes lá que acho que ainda não acontece.

  
  

### **00:33:51**

  

**Renan Santos:** Então lápis que são de autofim entram pro fluxo altofim. Lápis que são de autoection entra pro fluxo doe act. Em teoria a tela já estaria funcional. talvez uma adaptação outra, mas seria simples, tá? Então acho que aqui a hoje para te dar uma previsão é uma, a gente tá com mais dúvidas aqui do que de fato vai ser o esforço, tá? Eh, acho que para testar vai ser mais complexo até do que o desenvolvimento em si, porque ele é relativamente simples. São trocas de web hooks ali entre sistemas que a gente tem que ficar sincronizando. O teste é mais chato do que testar em stage, é um pouco chato lá. Eh, dá para fazer, né? Dá para fazer o teste, mas é meio chatinho de de montar os cenários. E a Zorro não tem muita visão, mas acho que a Zorra é um pouco mais tranquilo ali de integrar que a gente tem acesso a linha mais complexo também. Então é isso.

**Beatriz Sanches Da Silva:** Boa, obrigada,

**Renan Santos:** F.

  
  

### **00:34:44**

  

**Isabella Sakis:** Eh, sobre os dois primeiros item itens ali, na verdade, o um e o três que é communication. Aí, só para atualizar, Bia, esses são o que eu falei pro Renan que talvez a gente consiga fazer por aqui. Aí se a gente não, na verdade pro três, eu não tenho uma ideia e daí eu vou validar com o pessoal de comunication, vou mandar pro Francisco lá para ver se tá OK. Daí eu dou atualizações entre hoje e amanhã para vocês sobre esses itens. E aí o que eu lembrei de falar, Renan, foi sobre aquela questão de quando eh transborda, a conversa é encerrada e daí acaba voltando para Iá. Isso tá acontecendo hoje porque a gente não tá fazendo um transbordo,

**Renan Santos:** Kom.

**Isabella Sakis:** né? a gente tá encerrando a conversa e daí quando encerra a conversa, se o cliente manda uma nova mensagem, inicia uma nova lá na Tilho. E aí pros leades da nova esteira, a gente não tá tendo a elegibilidade da com flag específica por leídia, é uma flag global. Então, diferente da esteira antiga, que é uma flag por lap, na esteira nova é uma flag global, então a gente não desliga nada quando tem um transbordo.

  
  

### **00:35:53**

  

**Isabella Sakis:** Só que aí dier, a diferença é que a gente fazendo o transbordo, certo? que transferindo a conversa pro consultor na tuílio, a gente não vai encerrar essa conversa, a gente só vai tirar a Iáali e transferir a conversa pro consultor. A conversa não vai ser encerrada, o consultor vai dar andamento nela. E aí, pra gente decidir se precisa ter uma flag individual por lead, aí eu queria ver com vocês eh se quando esse consultor encerrar a conversa, depois que ele encerrar e o lead mandar uma nova mensagem para quem deve ir isso, se deve ir para Iar de novo, aí a gente continua com a flag global, senão a gente tem que mudar para uma flag individual.

**Renan Santos:** Boa. Eh, em teoria, se a se a lápis tá caracterizada, sempre vai pro comercial. Uma vez que caracterizou para alguém, mantém com essa pessoa. Uma dúvida que eu tenho que tirar aqui de fluxo é no caso de descarte. Se no caso de descarte a gente remove a associação do consultor comercial com a lápis, porque se a gente remover eh, eu teria que associar uma pessoa nova.

  
  

### **00:37:04**

  

**Renan Santos:** Não, eu consigo manter a mesma pessoa, né? Não consigo necessariamente direcionar para menos pessoa. Conseguir até consegue, tá? Mas tem que ver qual que é a regra que eles querem ali. Eh, se descartar e eu não tirar a associação do comercial que tava com aquela láp anteriormente, aí a não precisa falar, vai cair para aquela pessoa e aquela pessoa atende de novo. Só precisa garantir que vai pra fila certa, né? Daí é problema da trilho lá, direcionar mensagem pra fila correta. Eh, se a gente tirar a associação daquela lap depois descartada, eh, aí a gente tem duas opções. Aí atender de novo ou jogar para uma fila aleatória e vir para uma pessoa aleatória. Jogar para uma fila aleatória, não, jogar para uma fila de atendimento comercial e cair para uma pessoa aleatória e a gente carterizar, empurrada mesmo no modelo tradicional sem passar pela essas duas possibilidades, tá? Mas acho que é mais negócio do que necessariamente uma dúvida técnica. Ali a gente teria que entender qual que é o cenário, tá?

  
  

### **00:37:52**

  

**Renan Santos:** se eu preciso tirar o comercial da ficha quando é descartado. Primeiro ponto, e se eu tirar, quem que atende quando o cliente mandar no site e volta? E aqui eu tô considerando que a gente descarta o lead, ele pode ser revivido, tá? Eh, porque a gente tem um cenário da estira antiga em que eu descarto e eu tenho que criar um lead novo. Então, a gente não lidou muito com isso ainda, tá? Mas eu tô entendendo que a gente, se uma vez que a pessoa tem uma proposta, desde que seja a mesma placa e os mesmos dados da pessoa ali de account, né? Eh, eu poderia ser lig, só preciso rodar de novo naquela lap, sei lá, a pessoa levou três meses para voltar rodar na área de novo e tal, mas poderia ser a mesma lap. Não preciso criar uma lapva. Só que de novo, a gente não tem esse cenário hoje ainda, pelo menos não tão bem mapeado para saber exatamente como funcionário.

**Tatiana Nogueira:** Eu só ia acrescentar um ponto que hoje a gente tá tá replicando a esteira como é hoje em relação ao atendimento comercial.

  
  

### **00:38:48**

  

**Tatiana Nogueira:** Então é isso que o Renan falou mesmo de eh o Lídia entrou lá pro consultor, ele vai ficar para sempre, ele não voltaria ali para pro agente. Masa, eu só queria deixar no radar que a gente vai querer testar mais para frente, voltar para IA, tá? Não sei se muda alguma coisa, tá, Isa, mas eh a ideia é assim, vamos migrar tudo do formato que é hoje, mas depois que a gente tiver já com a esteira controlada, funcionando, eh aí a gente faz um teste AB, onde um eu mantenho no consultor ficando de ponta a ponta e outro eu vou ver se eh eu habilito ele voltar lá pro gente e poder voltar pro consultor, né, e fazer na ordem que ele achar melhor.

**Isabella Sakis:** Tá? Eh, quando for fazer isso aí, provavelmente a gente vai ter que fazer alguma coisa específica para isso funcionar, porque desse jeito que eu falei agora, quando encerra a conversa e cria uma nova, é uma conversa totalmente nova. Os dados da Lapinda vão ser os mesmos, mas a o histórico da conversa que o LD teve com a IA não vai vir do jeito que é hoje.

  
  

### **00:39:51**

  

**Isabella Sakis:** Então, a a IA só tem acesso ao que tá dentro da do histórico da própria conversa. assim que ela é encerrada e criada uma nova, um novo histórico. Mas aí sobre isso da flag, então vocês acham que já tem que mudar para uma flag individual ou a gente pode seguir assim e aí quando achar que é necessário mudar? Porque aí se o lead mandar, se é encerrada a conversa, le manda mensagem de novo e inicia uma nova conversa.

**Renan Santos:** Eh, criar uma flag que você diz que esforço que é para fazer isso.

**Isabella Sakis:** é pequena, é uma modificação que a gente tem que fazer no no end point de elegibilidade atual que a gente usa lá o torre refinim ainda.

**Renan Santos:** você consegue deixar individual e agora eh nunca voltar para IA. Quando a gente quiser voltar para ser só ligar algo assim,

**Isabella Sakis:** Não, daí precisam ser feitas outras coisas quando quiser que volte paraá, porque aí a gente vai querer recuperar histórico, né, de conversa, enfim.

**Renan Santos:** tá? Eu não sei se eu entendi o que que é a flag.

  
  

### **00:41:02**

  

**Isabella Sakis:** Ah, precisaria de mais detalhas. Eu posso te mandar no privado pra gente tomar essa decisão? Daí eu mando um desenhozinho de como tá.

**Renan Santos:** Tá, tá mais mais prático ali. Leva, leva no canal lá, a gente discute no canal dele.

**Isabella Sakis:** Ah, tá. Eh, e também isso precisa porque a gente não tem esse reconhecimento de carterização no azorro, né? Porque nós ter relegado também, ah, conhece que aquele lead tá com um consultor, aí a gente não manda para se a gente já tivesse esse reconhecimento de carterização, aí não precisaria desse tratamento por flag, sabe?

**Renan Santos:** Tem como fazer, né?

**Isabella Sakis:** Boa noite.

**Renan Santos:** A, o backofice ele aciona o, o Azorro. Acho que a Naionarapode confirmar para mim aqui, tá? É via CRM Bridge, né, na que o que o Bacof usa ali, tipo, ele tem um end pointed que retorna a carteira lá do do da Z, só que hoje ele traz por pelo usuário que tá solicitando, né? Então, eu logado ali, ele vai retornar o que tá pro meu nome.

  
  

### **00:42:03**

  

**Renan Santos:** O que você precisaria era tipo algo parecido, mas que eu tenha possa passar o e-mail da pessoa, não é nem o e-mail, né, do cliente. Nesse caso, eu tenho que passar os dados do cliente, a lapis e a partir da laporar se tá, se tem alguém caracterizado ou não, né? Algo assim,

**Isabella Sakis:** É isso. partir da lapornar caracterizado.

**Renan Santos:** pô. Mas acho que é possível fazer, né? Na pode confirmar ali, mas acho que é viável sim. Bom, entendi como sim, como podemos fazer isso aí se precisarem. Só tô na dúvida se é agora ou depois, porque tipo agora a gente não vai precisar, né? Acho que quando for ter esse teste, talvez vale a pena a gente entrar nesses detalhes aí de como a identificar e tudo mais. Eh, só que eu tô eu tô na dúvida agora, tipo, se você ligar a flag global que você falou lá, você sempre que sempre que descartar IA, você já consegue hoje aí a não retomar mais a conversa com aquele mesma com aquela mesma lápis ou já precisaria saber se tá caracterizado ou não?

  
  

### **00:43:02**

  

**Isabella Sakis:** Não, aí se eu colocar essa flag individual, depois que é transbordado, desliga essa flag e não volta mais para

**Renan Santos:** Tá, fechou. Então isso vai precisar, tá? Eu não sei se eu coloco aqui na lista junto.

**Isabella Sakis:** tá.

**Renan Santos:** Acho que sim, né? Não foi, foi bem.

**Isabella Sakis:** É, pode ser junto com os primeiros itens ali e a transbord. Pode fazer parte desse a transbordar para nova fila. M.

**Renan Santos:** Beleza. Mais algum ponto?

**Tatiana Nogueira:** Eu queria perguntar sobre aquela notificação que tá mandando no slack eh do bote. Deixa eu até achar aqui.

**Renan Santos:** Certo?

**Tatiana Nogueira:** Ela a gente o time comercial tá dentro ou não tá recebendo?

**Renan Santos:** A que tá no canal Notifications lá, que era nossa, que a gente fez com o Cloud. Sim, eles conseguem ver.

**Tatiana Nogueira:** Não, um que começou a aparecer agora. Tô tentando achar aqui.

**Renan Santos:** Ah,

**Tatiana Nogueira:** Não sei se foi.

**Renan Santos:** aquele outro canal que colocaram a gente,

**Tatiana Nogueira:** É.

**Renan Santos:** acho que naquele eles não tão.

  
  

### **00:44:26**

  

**Renan Santos:** É porque lá é,

**Tatiana Nogueira:** Faz sentido eles estarem.

**Renan Santos:** então lá é pra gente ver resumos da conversa. Aquele canal que eu não entendi, tá? Tem um, se vocês quiserem mostrar, não sei se você tem via acesso ali, vocês têm,

**Tatiana Nogueira:** Como é que é o nome do canal para eu achar aqui,

**Renan Santos:** eu sei que é que eles têm três canais lá.

**Tatiana Nogueira:** por favor?

**Renan Santos:** Tem um que é resumo de todas as conversas do cliente que eu entendi que meio que traz pro Sle conversas,

**Tatiana Nogueira:** Achei.

**Renan Santos:** né, nas trads ali.

**Tatiana Nogueira:** É sales.

**Renan Santos:** Esse foi que colocaram a gente. Aí tem outros dois canais lá privados que são de notificação. Esse a gente não tá. Um é de notificação de uma coisa,

**Tatiana Nogueira:** Não,

**Renan Santos:** outro de outra que eu não lembro,

**Tatiana Nogueira:** não. Eu tô falando desse AI Factory Sales, Alerts, Nova Arquitetura.

**Renan Santos:** tá?

**Tatiana Nogueira:** Acho, acho, adoro que a gente misturar português e inglês.

**Renan Santos:** C você acha que o a dúvida se

  
  

### **00:45:04**

  

**Tatiana Nogueira:** Eh,

**Renan Santos:** comercial deveria ter acesso a esse canal,

**Tatiana Nogueira:** é, não,

**Renan Santos:** mas por quê?

**Tatiana Nogueira:** pô, é porque da saber o alerta de que chegou o cliente, ele vai ter já as informações do lead,

**Renan Santos:** Mas acho que ele é diferente, né? Não sei qual que era a proposta lá te dia,

**Tatiana Nogueira:** né?

**Renan Santos:** eh, se era só para ter as conversas e tal, mas em teoria as conversas pegam lá no backofice depois com a permissão certa, né?

**Tatiana Nogueira:** Porque na dúvida

**Isabella Sakis:** Sì.

**Beatriz Sanches Da Silva:** É, esse canal é quando abre uma conversa, então um cliente vai falar com aá, aí a gente manda essa notificação para que a gente consiga acompanhar esse essas conversas.

**Renan Santos:** é mais interno pra gente ter acesso aqui e poder fazer alguma análise, né?

**Tatiana Nogueira:** tá bom,

**Beatriz Sanches Da Silva:** Quero acompanhar aqui as conversas para ver se eu tô tendo,

**Tatiana Nogueira:** tá bom.

**Beatriz Sanches Da Silva:** tipo, se tem algum problema geral.

**Tatiana Nogueira:** Uhum.

**Beatriz Sanches Da Silva:** Aí eu vou clicando nas conversas e vou lá.

  
  

### **00:45:54**

  

**Tatiana Nogueira:** Tá bom, fechou. E eu ia perguntar mais alguma coisa,

**Renan Santos:** Mas,

**Tatiana Nogueira:** mas eu esqueci.

**Renan Santos:** mas tem, tá, Tati, eles têm um canal de alerta lá de de notifica de transbordo,

**Tatiana Nogueira:** Tá pegando por lá também.

**Renan Santos:** se eu não me engano, só que é da es antiga. Aí não sei se vale usar o mesmo canal, se vale criar um igual paraa nova, como é que fica. É que em teoria uma vez que vá para trilho,

**Tatiana Nogueira:** Ah,

**Renan Santos:** não precisa notificar no sl.

**Tatiana Nogueira:** sim. Precisa.

**Renan Santos:** Inclusive, já até tinha conversado disso, tá? Hum.

**Tatiana Nogueira:** Aham.

**Renan Santos:** Eh, a Ana Brum comentou que hoje lá o time de comercial nest antiga só usa Twil como notificação de mensagens.

**Tatiana Nogueira:** Tá

**Renan Santos:** Eles não usam nenhuma notificação pro Slack mais nada do tipo, tá? Então é suficiente chegar na T para eles.

**Tatiana Nogueira:** bom. É, não sei se ficou claro aqui, daí hoje a dor tá sendo o consultor conseguir dar continuidade nesse atendimento.

  
  

### **00:46:42**

  

**Tatiana Nogueira:** Então não, ele não tá pegando o histórico da conversa. Daí por isso que a gente tá fazendo todas essas melhorias, tá? Eh, a, e a outra dúvida que eu ia perguntar, na última agenda, a gente combinou de desligar eh eh, como é que fala? De desligar pro consultor atender os casos de abandono, né? E aí a gente tinha falado:

**Renan Santos:** Что?

**Tatiana Nogueira:** "Ah, vamos fazer isso quando a gente tiver o transbordo funcionando, né, do agente pro consultor". Mas também a gente tinha falado de fazer isso quando a gente tivesse estimulando mais o cliente a usar a eh aí a gente fez uma um ajuste simples ali na régua transacional, eh, faz uma semana, eh incentivando ele a falar, é só em uma das comunicações. E aí a gente ficou de ver volumetria, não sei se alguém aqui conseguiu olhar.

**Renan Santos:** Era

**Tatiana Nogueira:** Não sei se o Vittor ou a Isa, não sei com quem que ficou, se era o Zé, não lembro quem que tinha ficado de olhar isso, porque se tiver sendo mais chamado, se o agente esver sendo mais acionado, aí a gente já poderia desligar.

  
  

### **00:47:50**

  

**Tatiana Nogueira:** Alguém sabe me responder se na última semana o agente tá sendo mais acionado?

**Renan Santos:** o Zé que tinha ficado de verificar mesmo,

**Tatiana Nogueira:** Ai, tá de férias.

**Renan Santos:** mas lá naquele dia o vídeo Yeah. Tinha alguma parada que ele pegou lá, mas era porque você tinha as conversas, né? Estava analisando as conversas e conseguiu ver que teve um aumento, né? Mas não sei se era muito quente o número lá que a gente tinha.

**Victor Hugo Moreira De Souza:** É, o que eu tinha comentado no presencial foi que tinha percebido um aumento em dois dias, né, mais ou menos uns 20,

**Tatiana Nogueira:** Uhum.

**Victor Hugo Moreira De Souza:** 30% de aumento na quantidade de conversas,

**Tatiana Nogueira:** Mas daí não pode ser do IQ Renan.

**Victor Hugo Moreira De Souza:** mas aí tinha ficado pendente Ч.

**Renan Santos:** Tem porque o IK incentivar mais a conversa.

**Tatiana Nogueira:** Não,

**Renan Santos:** Eh,

**Tatiana Nogueira:** não incentivar,

**Renan Santos:** ah,

**Tatiana Nogueira:** mas é aumentar o volume.

**Renan Santos:** aumento do volume.

**Tatiana Nogueira:** É,

**Renan Santos:** Não, a gente não aumentou o volume na prática,

  
  

### **00:48:30**

  

**Tatiana Nogueira:** não, né?

**Renan Santos:** né? Porque o ainda fica limitado 18%.

**Tatiana Nogueira:** Ah, tá bom.

**Renan Santos:** continuar.

**Tatiana Nogueira:** Ô, Vitor, você consegue olhar agora se dessa semana paraa última como é que se mudou muito?

**Isabella Sakis:** do que eu tenho dos dados aqui no no dashboard que a gente teve na última semana 230 conversas, na semana anterior a gente tinha dado 190. Aí pra gente ter uns dados mais assertivos,

**Tatiana Nogueira:** Uhum.

**Isabella Sakis:** acho que precisava do Zé ou do Mate também vai começar a olhar para isso.

**Tatiana Nogueira:** Tá, mas aumentou um pouquinho, né?

**Renan Santos:** Você falou que o Zero tá de férias, mas quem cobre ele daí dá para não fazer porque o Zé não tem.

**Tatiana Nogueira:** Era o Thiago Corga, mas eu não sei se ele vai cobrir nisso também.

**Renan Santos:** Ah, tem que cobrindo, né? Tem cobrindo o que precisar, né?

**Tatiana Nogueira:** É, eu falo com ele então qualquer coisa.

**Renan Santos:** Tá.

**Tatiana Nogueira:** Mas então vamos deixar ligado ainda.

**Renan Santos:** A questão era do do abandono. Eh, acho que depende do transbordo. Transbordo paraa planilha é suficiente pra gente desligar, certo?

  
  

### **00:49:30**

  

**Renan Santos:** Essa era o combinado lá, né? Isso já acontece.

**Tatiana Nogueira:** Tô na dúvida. É, já acontece. Mas eu tô na dúvida porque a gente tinha falado também, Renan, agora que eu lembrei, de colocar o botão na experiência. A gente esqueceu de pôr na planning da squad, né?

**Renan Santos:** Sim, esquecemos.

**Tatiana Nogueira:** E nem cabe. Acho. Posso parar alguma coisa.

**Renan Santos:** Dá para paralisar sim. Não é tão complexo,

**Tatiana Nogueira:** Ah,

**Renan Santos:** só que é dá sim,

**Tatiana Nogueira:** vamos refinar agora as deixa ver se eu

**Renan Santos:** dá para incluir ali, link, mas é que daí depende da Érica ou Raul pelo menos estarem disponíveis lá,

**Tatiana Nogueira:** queria chamar o

**Renan Santos:** tá? Só pra gente ver se faz uma cópia do, se for uma copiar o que tem na C antiga, é fácil de fazer ali,

**Tatiana Nogueira:** Raul.

**Renan Santos:** tá?

**Tatiana Nogueira:** Eu vou chamar o Raul porque ele já fez o protótipo,

**Renan Santos:** Tá fechando.

**Tatiana Nogueira:** tá? Então vamos deixar ligado ainda. Vamos ver esses pontinhos.

  
  

### **00:50:14**

  

**Renan Santos:** Boa. Eu tava escrevendo aqui, mas sobrou um tempinho, Isa, aquele campo ficha do MDO lá, vocês estão mandando a ficha do backofice quando mandam para acho?

**Isabella Sakis:** Eh, para sera antiga, a gente tá mandando a ficha do MDO, mas aí agora adicionando o transbordo nestera nova, a gente consegue colocar o link do backoffice.

**Renan Santos:** Ah, porque eles vão reclamar disso com toda certeza se não tiver um linkzinho lá.

**Isabella Sakis:** Sim, tá bom, dá para colocar. Eh, eu lembrei de dar só um retorno para vocês também sobre os documentos de de renda e

**Renan Santos:** Угу.

**Tatiana Nogueira:** Угуm.

**Isabella Sakis:** residência. Identidade já foi semana passada, né? Renda e residência. Daí eu combinei com o Marcelinho como a gente podia fazer. Aí eu já fiz a modificação do lado de vocês, inclusive fiz um aí, tá lá para revisão. E aí só falta finalizar do nosso lado e daí em breve a gente vai subir também essa semana.

**Renan Santos:** Bom, aqueles problemas do de identidade lá foi resolvido e tudo.

**Isabella Sakis:** Eh, a gente tá identificando qual que é frente verso, mas aí tem alguns que estão parando na análise da documentoscopia por questão de que a nossa análise do documento, ela não tá com tantas regras rígidas quanto a documentoscopia.

  
  

### **00:51:26**

  

**Isabella Sakis:** Aí o Víor tá alinhando isso com a Bruna lá. para deixar o nosso promptado também,

**Renan Santos:** Так.

**Isabella Sakis:** porque digamos que a gente tava deixando passar mais coisas sem foto de identidade e tal.

**Renan Santos:** Entendi. Vocês fazem uma pré-avalidação com a IA, essa pré-validação deixava passar mais errinhos, vamos dizer assim, tipo, eh, que a documentoscopia não aceita e daí travava lá,

**Isabella Sakis:** Isso

**Renan Santos:** tá? O que que a gente tá fazendo com os leades que param na documentoscopia? Não tem o que fazer hoje. É, descartar,

**Isabella Sakis:** descartado.

**Renan Santos:** tá? Eh, a gente tem a um tema tém que a gente não trouxe que era de refluxo de documentoscopia e biometria. Biometria é menos

**Tatiana Nogueira:** A gente tinha despriorizado porque tinha pouco caso, né? Então tá tendo mais agora.

**Renan Santos:** agora com a IA tende a ter mais assim, dá para corrigir no prompio e tal lá, mas ela tende a ser menos assertiva do que a tela lá daoscopia da do do fornecedor. Eh,

**Tatiana Nogueira:** Hum.

  
  

### **00:52:30**

  

**Renan Santos:** então pode ser que a gente tenha mais cenários desses, né?

**Tatiana Nogueira:** No agente,

**Renan Santos:** Isso é porque a gente pensa assim,

**Tatiana Nogueira:** porque o agente tá dando o link direto.

**Renan Santos:** ó, a gente pega, não, não dá o link do, ele pede a foto dos documentos, pede foto ver documento.

**Tatiana Nogueira:** Ah, tá bom.

**Renan Santos:** Só que se a pessoa mandar uma foto, é que eu não sei um exemplo,

**Tatiana Nogueira:** Cagada.

**Renan Santos:** vamos dizer meio razurada ali e tal, que a IA consegue entender e aceita,

**Tatiana Nogueira:** Uhum.

**Renan Santos:** a gente manda pra documentoscopia lá do fornecedor e o fornecedor não aceita. Aí dá eh não é nem refluxo,

**Tatiana Nogueira:** Refluxo.

**Renan Santos:** né? Descarte nesse caso é hoje, mas poderia ser um refluxo para voltar para IA e pedir pro cliente fazer.

**Tatiana Nogueira:** Ah, é pro consultor,

**Renan Santos:** Outra opção é mandar pro site, tá?

**Tatiana Nogueira:** mandar pro site. Mandar pro consultor. Não,

**Renan Santos:** É porque o consultor mandaria pro site.

**Tatiana Nogueira:** vamos resolver isso no prompt do agente.

**Renan Santos:** Acho que ao invés de É, não,

  
  

### **00:53:12**

  

**Tatiana Nogueira:** Não vamos descartar.

**Renan Santos:** mas mesmo que mand pro consultor é que uma vez que é descartado,

**Tatiana Nogueira:** Não,

**Renan Santos:** uma vez que é não,

**Tatiana Nogueira:** não, não descarta.

**Renan Santos:** uma vez que é rejeitada,

**Tatiana Nogueira:** Não dá para É esse.

**Renan Santos:** ele já é descartado automático. A gente teria que puxar do nosso lado de qualquer forma.

**Tatiana Nogueira:** Ah, é do nosso lado o Scart.

**Renan Santos:** Sim, para ter isso, para ter refluxo,

**Tatiana Nogueira:** Ah,

**Renan Santos:** mesmo que seja o consultor fazendo,

**Tatiana Nogueira:** calma,

**Renan Santos:** entendeu? Porque a documentoscopia foi rejeitada.

**Tatiana Nogueira:** lembrei. Uhum.

**Renan Santos:** A gente teria que faz isso,

**Tatiana Nogueira:** Mas dá fall.

**Renan Santos:** teria que fazer cair para para consultor em vez para Alberto.

**Tatiana Nogueira:** Eu lembrei que a gente despriorizou,

**Renan Santos:** Esse é o seu mas enfim tem esse item também,

**Tatiana Nogueira:** né?

**Renan Santos:** tá? Se a gente quiser colocar no bolo ali, não sei se é mais prioritário que os dois,

**Tatiana Nogueira:** Sim. Tem que ver volumetria,

**Renan Santos:** só que é,

  
  

### **00:53:47**

  

**Tatiana Nogueira:** mas primeiro tem que ser do nosso lado.

**Renan Santos:** então, só que a gente vai passar a incentivar a conversa com a IA, então é mais gente que vai deixar de fazer no site,

**Tatiana Nogueira:** Entendi.

**Renan Santos:** tentar fazer pelo WhatsApp e esse esse cenário pode acontecer mais vezes.

**Beatriz Sanches Da Silva:** Ja. Yeah. A gente tá aqui olhando internamente para, beleza, a gente vai enriquecer regra ou não, o que que a gente vai fazer para trabalhar no pronte? Essa questão do descarte é importante do lado de vocês.

**Tatiana Nogueira:** É, mas assim, ó, a gente o, vamos supor que ele foi vial do serviço, ele pode ter mandar errado também, entendeu? E aí vai descartar. Eh, então acho que o mesmo risco que vai ter na gente é o risco que a gente já tem hoje no alto serviço.

**Renan Santos:** Tenho dúvida se lá na tela Alexandro faz uma pré-validação de alguns documentos,

**Tatiana Nogueira:** É,

**Renan Santos:** tá?

**Tatiana Nogueira:** o que a gente pode o que a gente pode fazer de quique,

  
  

### **00:54:33**

  

**Renan Santos:** Mas de fato pode acontecer da mesma forma.

**Tatiana Nogueira:** Renan, é não tratar o refluxo, mas direcionar pro consultor, tipo, quer dizer, vai tá tratando, né? Vai gerar o refluxo pro consultor, já dá o mesmo trabalho, né? Acho.

**Renan Santos:** É, gerar o refluxo,

**Tatiana Nogueira:** É,

**Renan Santos:** seja pro cliente ou pro consultor,

**Tatiana Nogueira:** dá mais um trabalho.

**Renan Santos:** é o mesmo trabalho.

**Tatiana Nogueira:** É,

**Renan Santos:** A gente tem que adaptar o orquestrador,

**Tatiana Nogueira:** tá no tá bom.

**Renan Santos:** mas dá para fazer as duas coisas,

**Tatiana Nogueira:** Vou olhar volum para

**Renan Santos:** tá? Dá para gerar um refluxo pro cliente hoje?

**Tatiana Nogueira:** Uhum. Tá bom.

**Renan Santos:** O esforço do nosso lado. Eu falo hoje tem que desenvolver comata hoje.

**Tatiana Nogueira:** É, vamos ver quando que a gente prioriza, então, mas a gente avisa vocês.

**Renan Santos:** Boa. Acho que é legal só ficar de olho no volume, tá? Se a gente tiver perdendo muito lead, porque por causa de dentro da comandoscopia,

**Tatiana Nogueira:** É, mas eu acho que o agente não vai influenciar aqui,

  
  

### **00:55:17**

  

**Renan Santos:** especificamente,

**Tatiana Nogueira:** entendeu? Tipo, se a gente tá perdendo no alto serviço, a gente também vai perder no agente. Às vezes o agente pode até ajudar melhor assim com as orientações ali. E quando tiver o agente de backoffice,

**Renan Santos:** tá?

**Tatiana Nogueira:** né, ele faz uma pré-validação ali.

**Renan Santos:** Beleza. Manti.

**Victor Hugo Moreira De Souza:** Ô pessoal, só fazer uma perguntinha. Quando a gente começou a atender com a gente de A, a gente não ia atender nenhum lead com IQ. A gente já tá recebendo o lead que pode ter IQ na no estira.

**Tatiana Nogueira:** Tá desligado,

**Renan Santos:** Não,

**Tatiana Nogueira:** né?

**Renan Santos:** não mais, mas vai vai ligar essa semana de novo, tá? Acho que já era bom adaptar de alguma forma a IA. Se ela não souber atender, talvez ela deveria já transbordar para consultor comercial. A família já seria o nosso primeiro case de transbordo por perfil aí,

**Victor Hugo Moreira De Souza:** Tá.

**Renan Santos:** mas se ela souber como lidar, ok.

  
  

### **00:56:07**

  

**Renan Santos:** Ah, na prática não é tipo, é um bloco adicional do que o usuário tem que fazer lá, né? Imagino. Não, digo assim, não, não precisa fazer pelo cliente, mas ela pode deixar o cliente passar e talvez tirar dúvida. Seria o ideal,

**Victor Hugo Moreira De Souza:** Uhum.

**Renan Santos:** né? Não descartar.

**Victor Hugo Moreira De Souza:** Qual que é a previsão da gente começar a receber esse tipo de rede de novo?

**Renan Santos:** Var amanhã, cara. finaliza hoje e liga amanhã de novo. Vem no campo. Não, a gente vai ter um campo novo. Então tem tem uns problemas aí, tá? Você consegue saber se é IQ com base no que o cliente fala, então se o cliente fala para Iar para te perguntar e tal, ou lá no campo britform e hoje fica só existia para cá. Então é um primeiro campo que você tem informação sobre IQ do cliente. O segundo, o segundo ponto onde a gente vai saber que cliente tem que é depois da análise de formalização automática, política, política de contrato.

  
  

### **00:56:53**

  

**Renan Santos:** A política de contrato vai retornar se o lead tem Q, esse já quase confirmado, tá? Não, no maioria dos casos ele vai confirmar. Por isso ten certeza que Ele tem que eh nesses dois cenários ainda não tem esse campo débit, tá? Então eu vou ter um campo de acquisition lá no início, que é o campo débit colateral debit lá de acquisition. Depois eu vou ter no campo de da política ali, eu tenho res external e qo que a política retorna e vai tendo em vai ter um campo que é um retorno, esse retorno da política vai ser salvo em você vai ter esse dado em AS é outro nome que a gente colocou lá line, depois a gente documenta melhor. Eh, e aí vai ter um terceiro cenário que aí sim vai proit, tá? Esse débito tá lá que é quando cadastro o IQ. Só que esse cadastro do IQ vai ser só depois da assinatura do contrato. Então, na prática o que que a gente faz? Se a política de contrato retorna que o LED tem IQ, a gente espera ele aprovar, provado de formalização, ele passa pela revisão de dados, ele passa pela assinatura do contrato.

  
  

### **00:57:50**

  

**Renan Santos:** Depois de assinar o contrato, a gente gera uma tarefa comercial pro comercial entrar em contrato com o cliente para solicitar o boleto de quê? E aí aí que é feito o cadastro em débito, tá?

**Isabella Sakis:** Uhum.

**Renan Santos:** Então tem esses três cenários onde pode ter alguma informação sobre quê?

**Isabella Sakis:** Ah, resumindo, então, no início, enquanto o L tá recém entrando, a gente não tem essa informação,

**Renan Santos:** Não tem, não tem na LAP nenhum sistema eh plataforma que não seja aquisível.

**Isabella Sakis:** tá?

**Victor Hugo Moreira De Souza:** Ô, Isa. E aí, com essa informação de acquisition, seria igual a gente trata na arquitetura antiga de seu campo lá. buleano de tem IQ, não tem? E o quanto que ele estimou o teu IQ,

**Isabella Sakis:** Sim, dá pra gente puxar daí. A diferença é que nesse a já vem isso sem precisar constar aquisition. Daí nesse caso a gente teria que consultar acquisition também.

**Victor Hugo Moreira De Souza:** tá?

**Renan Santos:** Isso.

**Victor Hugo Moreira De Souza:** É um ponto importante, tá?

  
  

### **00:58:37**

  

**Victor Hugo Moreira De Souza:** Porque o que a gente isso vai eh requerer desenvolvimento por parte da ISA, né? Hoje o que a gente faz com lead Q é só confirmar. Então, todo mundo que chega, independente do que ele falou no lead form, a gente reconfirma com lead e aí se ele confirmar que ele é IQ ou consórcio, a gente acaba descartando e encerrando a conversa. Então, enquanto a gente não fizer essa parte do nosso lado, a gente não vai conseguir tratar o lead com IQ com qualidade, né? Dizendo quanto que ele realmente tem te aprovado baseado no IQ. Máximo seria realmente dúvidas ali, tentar adiantar algum documento, mas pode ficar uma experiência meio ruim se a gente não priorizar isso, tá? E a gente já tá priorizando bastante coisa. Vídeo aí, transbordo, passe completo e tudo mais.

**Renan Santos:** Sim, é, o mais importante é não descartar. Ele pode ter uma experiência ruim, mas pelo menos ele segue.

  
  

### **00:59:21**

  

**Renan Santos:** Eh, se isso foro, acho que tentaria encaixar, tá? Eh, e aí, Tati, acho que é mais importante do que o transbordo agora, né?

**Tatiana Nogueira:** Sim,

**Renan Santos:** Porque a gente quer ligar e que já era para ter ligado na verdade,

**Tatiana Nogueira:** sen não vai era para ter ligado.

**Renan Santos:** né? É,

**Tatiana Nogueira:** Eu só tô pensando ser mais prioritário porque quem garante que esse cliente vai cair no agente?

**Renan Santos:** tem caído. A gente pegou alguns cenários lá, né?

**Tatiana Nogueira:** Ah, sim.

**Renan Santos:** É que é o que eu falo, tipo, hoje cai pouco porque a gente não incentiva.

**Tatiana Nogueira:** Mas isso,

**Renan Santos:** A gente tá indo para um caminho de incentivar. Em teoria, eu vou incentivar todo o L que tem aqui também a falar com falar

**Tatiana Nogueira:** isso. E o ponta, eu a carteira vai permitir o ponto a ponta, que é que a gente sabe que sabe, faz aumentar a conversão.

**Renan Santos:** Boa. Não dá para multiplicar isso, então tem que escolher um.

**Tatiana Nogueira:** Ah, não, nai,

**Renan Santos:** E que vai tirar férias logo também.

  
  

### **01:00:11**

  

**Renan Santos:** Esse time tem tá todo tirando férias aí.

**Tatiana Nogueira:** ai, brincadeira. Eh,

**Isabella Sakis:** Eu vou mesmo.

**Tatiana Nogueira:** deixa a falar, tô na dúvida. Que que a gente faz?

**Beatriz Sanches Da Silva:** Boa. Eh, vamos lá. A Isa já começou ver esse negócio de transbordo e se a gente finaliza esse negócio de transbordo essa

**Tatiana Nogueira:** Eu

**Beatriz Sanches Da Silva:** semana e o que tiver com o IK, Vittor, você trata como handof, você transborda isso daí e os consultores da modernização trata. E aí semana que vem a gente começa a falar sobre isso. De quê?

**Tatiana Nogueira:** super concordo. Ah.

**Renan Santos:** Transbordo dá para paralelizar al o Vitor faz precisa de desenvolvimento.

**Beatriz Sanches Da Silva:** É, o Vittor vai colocar na regra do pronto falando se tiver que manda embora. Só que eu não sei se vai precisar de algum desenvolvimento do seu lado para colocar na memória se tem que ou não alguma informação assim. Mas eu acredito que seja baixo se tiver esforço, certo?

  
  

### **01:01:06**

  

**Isabella Sakis:** Hoje de informação vindo da PI, eu preciso fazer, mas é tranquilo. Mas se for só tipo ali da conversa, daí dá para ser só via prompt. Yeah.

**Renan Santos:** Mas O transbord a gente vai resolver agora com o que a Isa tá fazendo. Se você só falar para ir a transbordar quando for e não tentar responder nada, resolve, né? Ela vai tentar transbordar, que é esse transbordo clínico que a gente vai tentar fazer, aliás, que é o de hoje que ele vai fazer paraa planilha já, né?

**Beatriz Sanches Da Silva:** Ele vai fazer para planilha. Exato.

**Renan Santos:** Acho que já funciona. Só que tem o problema da continuar conversando, esse é importante talvez puxar antes, né? Ele vai ser importante para cáização também. Acho que vale priorizar ele e daí ele resolve pros dois cenários já. Até pros outros leaders que estão caindo para planilha,

**Beatriz Sanches Da Silva:** O 2A que você tá falando,

**Renan Santos:** porque a gente tá que você é é o IAnão falar mais com o cliente depois de

  
  

### **01:01:47**

  

**Beatriz Sanches Da Silva:** né?

**Renan Santos:** transborda.

**Beatriz Sanches Da Silva:** Justo que é o ponto 2A da sua listinha,

**Renan Santos:** E boa é que eu não vi que eu tava com a tela.

**Beatriz Sanches Da Silva:** que faz parte também dessa entrega de trorno.

**Renan Santos:** Isso. Esse dois exatos exatamente.

**Beatriz Sanches Da Silva:** Boa. Talvez Isa, não sei como você tá usando aí, prioriza esse 2A que ele faz parte do dois, basicamente faz parte da entrega de transbordo dessa semana, porque aí a gente consegue garantir que esses casos de que a gente transborda pra planilha também não vão abrir conversa em nenhum outro caso. E aí você continua essa semana trabalhando para criar fila e tudo mais.

**Isabella Sakis:** Uhum. Beleza,

**Beatriz Sanches Da Silva:** Pode ser.

**Isabella Sakis:** pode ser.

**Renan Santos:** Boa. Fechou. Aí pode fazer já Victor,não precisa esperar a gente fazer o deploy. chegar qualquer L com IAmesmo que não vai chegar porque a gente tá desligando a fonte lá, mas já pode deixar aí a instruída e quando ligado a gente já tem isso pronto.

  
  

### **01:02:39**

  

**Beatriz Sanches Da Silva:** Bem, beleza, Victor.Depois você puxa a Isasó para entender o campo e como você usa a informação, tá? Eh, beleza. Tem uma dúvida também. Eh, a gente já tá já tá ligado o teu pap?

**Renan Santos:** B. Eu

**Tatiana Nogueira:** T A gente tá ligando e desligando que daí a gente encontra um negocinho, aí corrige, aí desliga, daí liga de novo, testa. Mas assim, ó, eu tô falando isso faz tempo, mas essa semana eu acho que sai.

**Renan Santos:** não vou, eu vou até pular pra minha próxima agenda aqui. Caiu.

**Beatriz Sanches Da Silva:** Opa, travou computador.

**Renan Santos:** Lor de top até o computador tremeu.

**Isabella Sakis:** M.

**Beatriz Sanches Da Silva:** Nem quis mais,

**Renan Santos:** Ah,

**Beatriz Sanches Da Silva:** rapaz.

**Renan Santos:** não chega. Falou, Tati, faz uma pausa, Tati.

**Beatriz Sanches Da Silva:** Não é porque você falou, Renan, tipo, ah, a gente vai ter o primeiro transbordo por perfil. Tecnicamente top, se tivesse funcionando, já talvez a gente já teve transbordo.

  
  

### **01:03:43**

  

**Renan Santos:** Eu ainda sou, acredita que o IAvem antes, né? A Tati,

**Beatriz Sanches Da Silva:** Justo,

**Renan Santos:** a Tati tem que ser mais otimista,

**Beatriz Sanches Da Silva:** justo.

**Renan Santos:** mas eu não preciso. Na verdade, PV antes.

**Beatriz Sanches Da Silva:** Não, beleza, sem problemas.

**Renan Santos:** É que o top é mais complexo lá porque eles,

**Beatriz Sanches Da Silva:** Você

**Renan Santos:** a Tati atou aí. Ela até comentou que é não deu, você travou e não pegamos nada do que você comentou ali.

**Beatriz Sanches Da Silva:** falou sozinha.

**Tatiana Nogueira:** É, tá tudo preto aqui para mim, gente. Até travou o negócio. Vocês viram como é que tá esse topup, né?

**Renan Santos:** Esto.

**Beatriz Sanches Da Silva:** Energia pesadíssima, menina.

**Tatiana Nogueira:** Ah, você viu o negócio tá tá punk. Eh, não entrou, Bia. Eh, a gente tá fazendo vários testes. Eh, a gente fez mais um hoje de manhã. Eh, só tô vendo a parte da do de BSP,

**Beatriz Sanches Da Silva:** Valeu, Renato.

**Tatiana Nogueira:** tá? Eh,

  
  

### **01:04:29**

  

**Beatriz Sanches Da Silva:** Tá bom.

**Tatiana Nogueira:** eh, eu acho que tipo, eu acho que deu certo, tá? Sendo bem sincero, o time só tava validando ali, então essa semana eu acho que sai de verdade.

**Beatriz Sanches Da Silva:** Não, beleza. Eu só falei isso porque desde que você falou que ia sair, a gente construiu aqui a o transbordo de top.

**Tatiana Nogueira:** Obrigada. Era dia 8,

**Beatriz Sanches Da Silva:** E aí,

**Tatiana Nogueira:** gente.

**Beatriz Sanches Da Silva:** é, aí tecnicamente o René tinha falado: "Ah, vai acontecer o primeiro transbord de perfil". Só que eu falar, mas já tá rolando o Vitopap. Mas não, não estava. Mas tranquilo, sem problema, né? Só para confirmar mesmo, pra gente também acompanhar no nosso lado se tá funcionando o transbordo que a gente

**Tatiana Nogueira:** Tá,

**Beatriz Sanches Da Silva:** colocou.

**Tatiana Nogueira:** a gente vai divulgar lá no canal de releases, mas essa semana vai sair.

**Beatriz Sanches Da Silva:** Beleza? Então aqui, só para com só para resumir tudo que a gente falou, basicamente a Isa vai priorizar aqui o desenvolvimento do do 2A ali, que é depois do transbordo, eh a gente fala para ir a ficar quieta, ela não vai interagir.

  
  

### **01:05:29**

  

**Beatriz Sanches Da Silva:** Isso faz parte da entrega de transbordo automático que tange do nosso lado, que é a questão de transferir da fila da IA paraa fila do consultor lá na Tuilho. Em paralelo a isso, vocês vão trabalhar tudo com as questões do CRM ali, com Azurro pra gente ter o transbordo efetivamente. Então tem parte nossa, tem parte de vocês que aí tange communication, CJ Tools e um monte de gente. E paralelo isso, o Victorvai colocar o bloque aqui no handoff para que se foi que ele transborda, já que a gente não tá priorizando isso nesse momento, isso fica pros próximos passos. Segunda que vem a gente fala sobre isso e a gente tá trabalhando também para conseguir essa semana entregar renda e residência também. Então bem possível que saia renda e residência essa semana também. Beleza, T pessoal.

**Tatiana Nogueira:** Fechado. Valeu, gente.

**Beatriz Sanches Da Silva:** Valeu, tchau. Ja.

**Isabella Sakis:** Beleza, valeu, tchau.

**Victor Hugo Moreira De Souza:** Valeu,

**Isabella Sakis:** Okay.

**Victor Hugo Moreira De Souza:** pessoal.

  
  

### **A transcrição foi encerrada após 01:09:40**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr