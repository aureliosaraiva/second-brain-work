# ð Observações  

 jun. 16, 2026

## Refining politica de documentoscopia manager

convidado [Gustavo Akira Uekita](mailto:gustavo.uekita@creditas.com) [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com)

Anexos [Refining politica de documentoscopia manager](https://calendar.google.com/calendar/event?eid=M3M5bDVsM2U1MXI5NGx2ZzI5dGkycHBnc2kgZ3VzdGF2by51ZWtpdGFAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1xg4bDUaUk3Qgum7u17FPxypJpcERn3_OsqP_BC5leLw/edit?usp=drive_web&tab=t.nhuicvlgen36) 

  
  

### Resumo

A reunião consolidou a arquitetura do endpoint de integração com foco na eficiência dos processos assíncronos.  
  
**Arquitetura do endpoint Trust**  
O sistema utilizará um endpoint único estruturado para a execução de políticas individuais de forma assíncrona. Esta estratégia simplifica a integração e garante a idempotência através do controle de bloqueio.  
  
**Integração de eventos técnicos**  
O sistema centraliza a emissão de eventos para atuar como fonte única de verdade. O payload de participantes é extraído internamente para eliminar o envio de informações sensíveis nas chamadas.  
  
**Desempenho de leitura ótica**  
A implementação prioriza a fluidez da experiência do usuário, integrando o reconhecimento ótico de caracteres com um temporizador de 30 segundos. O lançamento segue para avaliar o desempenho em ambiente real.

  
  

### Próximas etapas

  - \[Gustavo Akira Uekita\] Validar caminho arquitetural: Validar com Aurelio o desenho da implementacao do endpoint para garantir que atenda as expectativas da esteira.
  - \[Thiago Lobo Da Silva\] Fazer follow-up fraude: Realizar acompanhamento no grupo com o time de fraude para definir o uso de politicas separadas.
  - \[Gustavo Akira Uekita\] Confirmar tratamento erros: Validar o comportamento do sistema para cenarios de erro e expirado na execucao de politicas.
  - \[Gustavo Akira Uekita\] Confirmar Regras: Confirmar regras de negócio e expectativas com Aurel sobre a execução das políticas.
  - \[Guilherme Malinski\] Validar Tempo Espera: Validar com Tati o tempo de espera aceitável para o resultado da política durante a reunião de garantidor.
  - \[Guilherme Malinski\] Avisar Liberação Acesso: Comunicar no canal do time quando os acessos de produção da Certa forem liberados para testes.
  - \[Gustavo Akira Uekita\] Compartilhar Credenciais: Compartilhar as credenciais e o C URL dos testes de OCR e documentoscopia de homologação.
  - \[Gustavo Akira Uekita\] Implementar modificações: Realizar as alterações no sistema discutidas na reunião.
  - \[Gustavo Akira Uekita\] Conversar com Aurére: Alinhar os pontos técnicos necessários com Aurére.
  - \[Gustavo Akira Uekita\] Conversar com D: Alinhar os pontos técnicos necessários com D.
  - \[Gustavo Akira Uekita\] Finalizar Spike: Concluir o Spike e apresentá-lo para a equipe.

  
  

### Detalhes

  - **Rotina de automação de transcrições**: Henrique Luiz Sousa implementou uma nova rotina que captura transcrições e as salva em um diário de bordo automaticamente, gerando os itens de ação (todos) pendentes para que eles possam acompanhar as atividades sob sua responsabilidade.
  - **Proposta de novo endpoint para Trust**: Gustavo Akira Uekita propõe a criação de um novo endpoint para que as Unidades de Negócios (BUs) possam executar políticas por meio do Trust. A ideia é que o Trust funcione inicialmente como um proxy para o serviço de Decisioning, retornando um status 202 Accepted para indicar que a requisição foi aceita e que o processamento será assíncrono.
  - **Idempotência**: Henrique Luiz Sousa enfatiza a importância de garantir a idempotência para que, caso o produto acione o serviço múltiplas vezes, o resultado da execução da política seja o mesmo, evitando processamentos redundantes. Gustavo Akira Uekita confirmou que este ponto foi contemplado nas mudanças recentes ([00:01:08](https://docs.google.com/document/d/1xg4bDUaUk3Qgum7u17FPxypJpcERn3_OsqP_BC5leLw/edit?ouid=108913238464406425154#heading=h.yprh1usk95yq)).
  - **Execução individualizada de políticas**: Durante a discussão sobre a estruturação das chamadas, Henrique Luiz Sousa explica que o time de orquestração, principal cliente, tem a expectativa de executar políticas individualmente (por exemplo, política de renda ou de endereço) para permitir maior flexibilidade na recuperação de fluxos de trabalho ([00:03:19](https://docs.google.com/document/d/1xg4bDUaUk3Qgum7u17FPxypJpcERn3_OsqP_BC5leLw/edit?ouid=108913238464406425154#heading=h.h89nx9k5dyl6)).
  - **Design da API**: Após o debate, o grupo decide manter um endpoint único, mas estruturar o contrato para permitir a especificação da política a ser executada. A distinção entre políticas de documentos estruturados e não estruturados será gerenciada via contrato, garantindo que o Trust faça a mediação sem que as BUs precisem conhecer os detalhes técnicos do fornecedor ([00:05:39](https://docs.google.com/document/d/1xg4bDUaUk3Qgum7u17FPxypJpcERn3_OsqP_BC5leLw/edit?ouid=108913238464406425154#heading=h.oaemuzbubz9f)).
  - **Separação de políticas e regras de negócio**: Guilherme Malinski esclarece que as políticas devem ser tratadas de forma separada e exclusiva. Cada política conterá regras de negócio específicas, e a BU deverá informar o produto para garantir a consulta correta da regra, mantendo o depara de centros de custo já planejado ([00:08:41](https://docs.google.com/document/d/1xg4bDUaUk3Qgum7u17FPxypJpcERn3_OsqP_BC5leLw/edit?ouid=108913238464406425154#heading=h.s2vm2z2h6gil)).
  - **Chamadas individuais vs. Lotes**: O time decide não implementar processamento em lote (batching) neste momento, optando por chamadas individuais para cada política no mesmo endpoint. Isso evita complexidade excessiva e potenciais riscos de timeout no lado do Trust ([00:10:32](https://docs.google.com/document/d/1xg4bDUaUk3Qgum7u17FPxypJpcERn3_OsqP_BC5leLw/edit?ouid=108913238464406425154#heading=h.tp7ty24u8m6a)).
  - **Payload de participantes**: Gustavo Akira Uekita esclarece que o payload de participantes, enviado ao Decisioning, será extraído internamente pelo Trust a partir da entidade de gerenciamento de documentos. Isso libera as BUs da necessidade de enviar essa informação ou lidar com dados sensíveis diretamente na chamada HTTP ([00:12:34](https://docs.google.com/document/d/1xg4bDUaUk3Qgum7u17FPxypJpcERn3_OsqP_BC5leLw/edit?ouid=108913238464406425154#heading=h.qcfq063skm9t)).
  - **Tratamento de status e erros**: O grupo discute os possíveis status de retorno (approved, rejected, error, expired). Gustavo Akira Uekita se compromete a validar os cenários de erro e expired com o time de fraude para definir o comportamento adequado, uma vez que casos de erro nem sempre são recuperáveis ([00:17:47](https://docs.google.com/document/d/1xg4bDUaUk3Qgum7u17FPxypJpcERn3_OsqP_BC5leLw/edit?ouid=108913238464406425154#heading=h.894yrnhjx6jp)) ([00:20:58](https://docs.google.com/document/d/1xg4bDUaUk3Qgum7u17FPxypJpcERn3_OsqP_BC5leLw/edit?ouid=108913238464406425154#heading=h.d4ih2m1faw2o)).
  - **Fluxo Assíncrono e Retentativas**: O Trust retornará um 202 Accepted após a chamada bem-sucedida ao Decisioning. A implementação de retentativas internas será considerada em evoluções futuras, mantendo a simplicidade para a primeira versão da solução ([00:23:20](https://docs.google.com/document/d/1xg4bDUaUk3Qgum7u17FPxypJpcERn3_OsqP_BC5leLw/edit?ouid=108913238464406425154#heading=h.q09xv0zh02hm)).
  - **Fonte única de eventos**: É decidido que as BUs devem consumir os eventos emitidos pelo Trust em vez dos eventos diretos do Decisioning. Isso estabelece o Trust como a fonte da verdade e simplifica a integração para os consumidores, que precisarão apenas filtrar o campo do novo ID de política ([00:25:29](https://docs.google.com/document/d/1xg4bDUaUk3Qgum7u17FPxypJpcERn3_OsqP_BC5leLw/edit?ouid=108913238464406425154#heading=h.ap6nov6fwdt0)).
  - **Spike e requisitos técnicos**: Gustavo Akira Uekita detalha as mudanças necessárias, incluindo o novo endpoint \`execute\_policy\`, a utilização do \`find\_document\_object\` para identificar tipos de documentos, e a necessidade de um novo client para comunicação com o Decisioning. O sistema responderá 404 caso não encontre documentos relacionados ao grupo e ao external ID ([00:29:35](https://docs.google.com/document/d/1xg4bDUaUk3Qgum7u17FPxypJpcERn3_OsqP_BC5leLw/edit?ouid=108913238464406425154#heading=h.n9z2da4wc7ne)).
  - **Alinhamento arquitetural**: Existe uma pendência para alinhar com Aurélio sobre a visão do Trust. Henrique Luiz Sousa sugere validar se o desejo é que o Trust funcione como um simples proxy ou como um serviço inteligente que gerencia retentativas e erros, visando evitar sobrecarga para as BUs ([00:31:47](https://docs.google.com/document/d/1xg4bDUaUk3Qgum7u17FPxypJpcERn3_OsqP_BC5leLw/edit?ouid=108913238464406425154#heading=h.agyxyappsdxe)).
  - **Controle de concorrência e idempotência**: O time decide que o controle de idempotência ocorrerá travando a execução (lock) baseada no \`external\_id\` e \`document\_id\` enquanto houver um processo em andamento, impedindo a criação de novas instâncias até que um status final seja alcançado ([00:35:23](https://docs.google.com/document/d/1xg4bDUaUk3Qgum7u17FPxypJpcERn3_OsqP_BC5leLw/edit?ouid=108913238464406425154#heading=h.n25j8y5j004b)).
  - **Monitoramento e resiliência**: O grupo debate cenários catastróficos onde o Decisioning não retorna resposta. Foi discutida a implementação de um timer ou monitoramento para identificar pedidos perdidos e, possivelmente, adotar um padrão de projeto "Outbox" no futuro para aumentar a resiliência e a integridade dos dados ([00:37:34](https://docs.google.com/document/d/1xg4bDUaUk3Qgum7u17FPxypJpcERn3_OsqP_BC5leLw/edit?ouid=108913238464406425154#heading=h.gbxyrotzyzsc)) ([00:41:27](https://docs.google.com/document/d/1xg4bDUaUk3Qgum7u17FPxypJpcERn3_OsqP_BC5leLw/edit?ouid=108913238464406425154#heading=h.94a9e0n1alul)).
  - **Expectativas de tempo de resposta**: Guilherme Malinski observa que o tempo total de ingestão atual é de cerca de 26 segundos. O grupo irá alinhar com Tati sobre o tempo de espera aceitável para o resultado da política, visando calibrar alarmes e evitar problemas na experiência do usuário ([00:45:28](https://docs.google.com/document/d/1xg4bDUaUk3Qgum7u17FPxypJpcERn3_OsqP_BC5leLw/edit?ouid=108913238464406425154#heading=h.z4n8dyse9iwc)) ([00:51:40](https://docs.google.com/document/d/1xg4bDUaUk3Qgum7u17FPxypJpcERn3_OsqP_BC5leLw/edit?ouid=108913238464406425154#heading=h.z0f3x6ghy7kh)).
  - **Ambiente de testes e contratos**: Guilherme Malinski informa que o contrato de produção da API da "Certa" já foi disponibilizado e será compartilhado no canal do time. O ambiente de homologação já está liberado, e Gustavo Akira Uekita confirmou que já realizou testes de OCR e documentoscopia ([00:53:32](https://docs.google.com/document/d/1xg4bDUaUk3Qgum7u17FPxypJpcERn3_OsqP_BC5leLw/edit?ouid=108913238464406425154#heading=h.3ho4nhyh1nit)) ([00:55:19](https://docs.google.com/document/d/1xg4bDUaUk3Qgum7u17FPxypJpcERn3_OsqP_BC5leLw/edit?ouid=108913238464406425154#heading=h.h39c6nubuglq)).
  - **Validação de Regras de Negócio via OCR**: Henrique Luiz Sousa relatou ter realizado benchmarks anteriores, incluindo para o Dark Bank, e coletado dados para validação da equipe de fraude. Guilherme Malinski sugeriu utilizar o OCR recebido pelo endpoint para aplicar regras de negócio, como a identificação do cargo em comprovantes de renda para impedir, por exemplo, que estagiários solicitem crédito, o que resultaria na exibição de uma tela solicitando o envio do documento correto ([00:57:20](https://docs.google.com/document/d/1xg4bDUaUk3Qgum7u17FPxypJpcERn3_OsqP_BC5leLw/edit?ouid=108913238464406425154#heading=h.u85ma5ke37qh)).
  - **Cronograma de Execução do OCR**: A equipe debateu o momento ideal para rodar o OCR em relação à política de crédito ([00:58:16](https://docs.google.com/document/d/1xg4bDUaUk3Qgum7u17FPxypJpcERn3_OsqP_BC5leLw/edit?ouid=108913238464406425154#heading=h.lkalyr47zt9n)). Luiz Morais e Gustavo Akira Uekita estabeleceram que o OCR não deve ser executado antes, mas sim de forma paralela durante a etapa de "finish", junto com outras análises como a de documentos, para garantir a validade do arquivo antes de prosseguir com a política ([00:59:15](https://docs.google.com/document/d/1xg4bDUaUk3Qgum7u17FPxypJpcERn3_OsqP_BC5leLw/edit?ouid=108913238464406425154#heading=h.vv18nkg62o7a)).
  - **Gestão de Limite de Tempo e Experiência do Usuário**: Com o objetivo de evitar atrasos excessivos na análise, a equipe concordou em implementar um timer de 20 a 30 segundos. Caso o OCR não retorne dentro deste período, o sistema prosseguirá com a finalização do processo para manter a fluidez da experiência do usuário, utilizando a tela de carregamento (polling) que já consta no design da Érica ([01:00:16](https://docs.google.com/document/d/1xg4bDUaUk3Qgum7u17FPxypJpcERn3_OsqP_BC5leLw/edit?ouid=108913238464406425154#heading=h.wb1qo7robrr8)).
  - **Desempenho do OCR e Rollout**: Sobre a latência do OCR, Gustavo Akira Uekita e Luiz Morais observaram que os tempos de cerca de 20 segundos obtidos em testes de staging não representam necessariamente o desempenho em produção, onde esperam recursos mais robustos e maior velocidade ([01:02:44](https://docs.google.com/document/d/1xg4bDUaUk3Qgum7u17FPxypJpcERn3_OsqP_BC5leLw/edit?ouid=108913238464406425154#heading=h.prd0pwugfdib)). Dada a contratação já efetuada do serviço, a equipe concluiu que não é produtivo discutir a contratação neste momento e optou por seguir com o rollout, ajustando a implementação conforme necessário com base nos resultados reais de produção ([01:04:33](https://docs.google.com/document/d/1xg4bDUaUk3Qgum7u17FPxypJpcERn3_OsqP_BC5leLw/edit?ouid=108913238464406425154#heading=h.o7k9pkd1pmaz)).
  - **Próximos Passos**: Gustavo Akira Uekita se comprometeu a realizar as modificações discutidas, alinhar o processo com Aurére e D, e apresentar o Spike pronto para a equipe ([01:05:30](https://docs.google.com/document/d/1xg4bDUaUk3Qgum7u17FPxypJpcERn3_OsqP_BC5leLw/edit?ouid=108913238464406425154#heading=h.kpsh4akw9oek)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=eVdXJbE_cYi8HuI2igm3DxIUOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 16, 2026

## Refining politica de documentoscopia manager - Transcrição

### 00:00:01

  

**Henrique Luiz Sousa:** É,

**Luiz Morais:** Tá

**Henrique Luiz Sousa:** é só só para para comentar,

**Luiz Morais:** vendo?

**Henrique Luiz Sousa:** eu fiz o eu fiz uns umas rotinazinhas que pega as transcrições, né? Aí ele salva num diário de bordo, coisa que eu fazia manualmente, agora ele tá fazendo automático para mim e ele já gera os toos e e adiciona para que

**Luiz Morais:** Tem

**Henrique Luiz Sousa:** eu acompanhe depois, porque eu principalmente os que têm atuação da minha parte, né? Então eu fico com o meu ti todo atualizado agora pelo pela rotina. O próximo passo é a rotina começar a resolver eles.

**Gustavo Akira Uekita:** É.

**Luiz Morais:** clones também, né?

**Gustavo Akira Uekita:** Uhum.

**Henrique Luiz Sousa:** É.

**Gustavo Akira Uekita:** Boa. Eh, em relação ao que a gente tá prevendo aqui,

**Luiz Morais:** Tak.

**Gustavo Akira Uekita:** é a gente criar mais um mais um end point para a pessoal de pessoal das BU poderem executar as políticas por Trust,

**Henrique Luiz Sousa:** Угу.

**Gustavo Akira Uekita:** né? A ideia é que Trust seja por enquanto um proxy, né, para questão de 10. Depois a gente pode ver se no futuro tivermos mais formadores de decisão, né, sem ser 10 ou crio em si.

  
  

### 00:01:08

  

**Gustavo Akira Uekita:** A ideia é criar um novo end point com o 202 accepted para que a gente vai devolver um 202 accepted. E por que o 202? Porque basicamente as políticas rodam em A5, tá? Então, basicamente, 10 vai lá, vai tentar executar em uma em uma em uma fila deles e isso vai demandar um tempo. E a gente vai retornar e a gente vai ouvir o retorno de 10 pelo Decis, uma análise complita de V2, que é um evento que eles emitem no CPC. Vou falar,

**Henrique Luiz Sousa:** Eh, bom, eh, eh, o ponto que eu tinha comentado da ID em potência,

**Gustavo Akira Uekita:** Henrique.

**Henrique Luiz Sousa:** né? Eu não sei se acabou ficando claro ou não. Eh, a gente tá garantindo que se o produto chamar a gente cinco vezes, ele vai ter o mesmo resultado. A gente não vai executar decision cinco vezes, né?

**Gustavo Akira Uekita:** Sim,

**Henrique Luiz Sousa:** Boa, boa.

**Gustavo Akira Uekita:** sim. Esse daí é um dos pontos que a gente interessou no na última mudança.

**Henrique Luiz Sousa:** Tá.

**Gustavo Akira Uekita:** Isso foi corrigido.

  
  

### 00:02:08

  

**Gustavo Akira Uekita:** Temos alguns pontos para discutir principalmente, né,

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** que ã a primeiro ponto que a gente tem que discutir se vai ser só um end point novo ou se a gente vai criar mais end points em relação à política, né, que o que que acontece atualmente a gente não divide entre documentoscopia manager de documentos estruturados e não estruturados. Ele é a mesma entidade dentro de Tus que sea documentoscopia manager, já que é uma documentoscopia que acontece com possibilidade de ir paraa mesa. Beleza, pessoal? Nesse conceito tá tudo certinho para todo mundo. Ã, e para executar política, a gente teria dois caminhos, né? A gente fazia um só end point, ele falava o external ID, a gente se resolvia a partir do tipo de documento que existe dentro de trust, certo? Ou a gente poderia falar para ele, ó, temos aqui o a política de documentos estruturados, documentos não estruturados. Você pode adicionar qualquer uma das duas e a partir do tipo de documento a gente fala se tem ou não tem documento documento das CPS managers para aquele externo ID, para aquela política. Beleza? São duas

**Henrique Luiz Sousa:** Tá?

  
  

### 00:03:19

  

**Henrique Luiz Sousa:** Eh, bom, já vou vou trazer a a minha visão, tá?

**Gustavo Akira Uekita:** possibilidades.

**Henrique Luiz Sousa:** Eh, das agendas que eu participei com o pessoal lá de orquestração e que que agora são os nossos principais clientes, eles têm a expectativa de poder executar as políticas de forma individual, tá?

**Gustavo Akira Uekita:** M.

**Henrique Luiz Sousa:** Então eles, o ideal seria que nós tivéssemos um, pode ser um parâmetro na API, tá? A gente pode ter uma API só, mas ter uma forma de sinalizar qual política eles querem executar. Eu quero executar a política de renda, eu quero executar a política de endereço. Ou se a gente quiser fazer um plus, a gente pode até pôr uma opção executar todas as políticas, né, né, relacionadas para essa LAP,

**Gustavo Akira Uekita:** Sì.

**Henrique Luiz Sousa:** tá tudo bem, mas o desejo de quem do nosso cliente é poder fazer essa execução individualizada.

**Gustavo Akira Uekita:** Ah, sim. Eh, a ideia mesmo era para fazer execut execução de todas as políticas, porque era para facilitar nesse sentido de a a B faz uma chamada só, ela não tem que ficar se preocupando que que ela tá chamando, né? Mas como a a em específico,

**Henrique Luiz Sousa:** Uhum.

  
  

### 00:04:33

  

**Gustavo Akira Uekita:** que é o orquestrador, pessoal de orquestração quer ter esse controle, a gente pode sim fazer sem problemas. Eu modifico aqui, não é? Tenho

**Henrique Luiz Sousa:** Uhum. Tá. Só para dar um pouquinho mais de contexto.

**Gustavo Akira Uekita:** problema.

**Henrique Luiz Sousa:** Por que dessa necessidade? porque eh mais para frente eles vão começar a trazer mais inteligência pro workflow. Então, a hora que eh o processo foi ficou completo e eles perceberam que um lead tá sendo reprovado por causa do comprovante, eles vão direcionar o fluxo de novo paraa captura de um comprovante, vão capturar e eles querem executar a política só pro comprovante que eles que eles estão tratando,

**Gustavo Akira Uekita:** Beleza.

**Henrique Luiz Sousa:** entendeu? Então é um eh é uma forma de deixar mais flexível paraa plataforma poder se recuperar em eventos futuros.

**Gustavo Akira Uekita:** Faz sentido. A grande questão para mim é se a gente vai ter políticas diferentes para comprovante de renda e residência.

**Henrique Luiz Sousa:** Угу.

**Gustavo Akira Uekita:** Porque o que eu tinha entendido durante as conversas com fraude é que seria um grande uma grande política que faria a parte de componentes de não estruturados e eles iam derivando.

  
  

### 00:05:39

  

**Gustavo Akira Uekita:** Eh, aí aí beleza, isso muda um pouquinho do Spike se for várias políticas, né?

**Luiz Morais:** Mesmo sendo várias políticas,

**Henrique Luiz Sousa:** Угу.

**Gustavo Akira Uekita:** Ah,

**Luiz Morais:** aquela muda o payloads ou

**Gustavo Akira Uekita:** eh, provavel muda o payload por causa que o Paul ID vai ser diferente,

**Luiz Morais:** não?

**Gustavo Akira Uekita:** né? O ID da política vai ser diferente aqui pra gente mandar.

**Luiz Morais:** Hum. Mas muda só o valor do do payload,

**Gustavo Akira Uekita:** Ah,

**Luiz Morais:** o valor do do da política ou o formato?

**Gustavo Akira Uekita:** não. Sim, mas é esse o ponto mesmo. O formato

**Luiz Morais:** Porque se o formato foro, aí a gente pode atender políticas diferente,

**Gustavo Akira Uekita:** pode

**Luiz Morais:** como é um requisito, mantendo eh atendendo isso via contrato, eles podendo passar os valores que eles querem, sem necessariamente ter mais que um API.

**Gustavo Akira Uekita:** Ah, não. Sim,

**Luiz Morais:** Agora, se os formatos mudam,

**Gustavo Akira Uekita:** sim.

**Henrique Luiz Sousa:** Угу.

**Luiz Morais:** aí sim faria sentido ter mais de uma pergunta.

**Gustavo Akira Uekita:** Ah, ah, não é que ah, o jeito que entrar e o jeito que sair são os mesmos na teoria, tá?

  
  

### 00:06:33

  

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** Então faz sentido uma

**Gustavo Akira Uekita:** a para BU não tem eh a BU não tem diferenças em chamar

**Luiz Morais:** aí.

**Gustavo Akira Uekita:** uma política ou outra, porque Trust que vai fazer esse meio de campo, né?

**Henrique Luiz Sousa:** Угуm.

**Gustavo Akira Uekita:** Então, a BU não tem que saber como a gente chama API de, como a gente chama 10, quais são os campos. Isso não é relevante para BU por causa que quem tá fazendo esse meio de campo é a gente.

**Luiz Morais:** Então,

**Gustavo Akira Uekita:** Então a ideia Ah,

**Luiz Morais:** nesse caso, desculpa

**Gustavo Akira Uekita:** então a ideia é que o quê? A Bus chama a gente seja por um end point, seja por três end points, a gente vai fazer mesmo, vai fazer a pegar as documentos copias managers referentes à aquela externoid, seja para comprovante de renda, seja para comprante de residência. Aí a gente pode ver pelo tipo de documento enviado, né, naquela documentoscopia. E a gente faz a chamada para 10. Agora o que eu tô falando é quantas políticas são importa só pra gente fazer o meio de campo, pra gente fazer essa resolução. Paraa B1 em si não vai ter diferença.

  
  

### 00:07:35

  

**Gustavo Akira Uekita:** A teoria é de acordo com que a gente tá falando, é um end point só com

**Luiz Morais:** Então, essa diferença interna faz sentido a gente ter um API só e com o contrato já prevendo

**Gustavo Akira Uekita:** uma

**Henrique Luiz Sousa:** Угу.

**Luiz Morais:** essa flexibilidade, essa variação de que seja só de valores e não de formatos.

**Gustavo Akira Uekita:** beleza. A gente pode sim fazer uma uma só end point. A gente vai lá, coloca um tipo de algum campo para eles informarem qual das políticas eles querem rodar, né? Se ele vai ser comprovante de renda ou residência, sem problemas. Eh, tem alguns pontos pendentes, tanto que vocês podem ver que que eh, por exemplo,

**Henrique Luiz Sousa:** Ô,

**Gustavo Akira Uekita:** o formato da política, o que que a

**Henrique Luiz Sousa:** rapidinho, rapidinho. É, eh, eu diria que a gente vai, eh, pra gente tentar trabalhar com políticas separadas, tá? a gente vai conversar com o pessoal de fraude ainda,

**Gustavo Akira Uekita:** Ja.

**Henrique Luiz Sousa:** mas nesse cenário de reexecução por parte do produto já eh acho que seria importante que ela fosse separada. Aí eu não sei se o o Gui e ou Thiago tiveram alguma atualização lá da conversa com com o time de fraude ontem, né?

  
  

### 00:08:41

  

**Henrique Luiz Sousa:** Mas eu diria que nós deveríamos considerar que as políticas são separadas, uma paraa documentoscopia, se for o mesmo end point, né? uma para residência e uma para renda,

**Luiz Morais:** Mas não teria teria problema em ser mesmo point políticas separadas, Henrique? Acho que não,

**Henrique Luiz Sousa:** não tem problema.

**Luiz Morais:** né? Pode ser mesmo de point,

**Henrique Luiz Sousa:** Acho que eles eles é a eh a gente abstrai para quem tá chamando,

**Luiz Morais:** só que separado. Boa.

**Henrique Luiz Sousa:** né? Só é importante que quem tá chamando fale:

**Luiz Morais:** Perfeito.

**Henrique Luiz Sousa:** "Ó, eu quero essa, essa ou a outra".

**Thiago Lobo Da Silva:** Isso, eles eles estão conversando com o time de drivers lá também para alinhar, né, como eles vão utilizar. Mas aí eles pediram até um follow-up lá,

**Luiz Morais:** Perfeito.

**Thiago Lobo Da Silva:** aliás, eu pedi para eu fazer um follow-up no grupo com eles para ir definindo isso, tá? Pra gente falar lá que que eles decidiram comers também, tá?

**Guilherme Malinski:** Mas daria, mas daria para ser individual,

**Gustavo Akira Uekita:** Ah,

**Henrique Luiz Sousa:** Boa.

  
  

### 00:09:35

  

**Guilherme Malinski:** tá? Uma política para cada uma, tá? Sigudo aí, tá?

**Henrique Luiz Sousa:** É, o ideal seria,

**Guilherme Malinski:** Daí é aí,

**Gustavo Akira Uekita:** tá.

**Henrique Luiz Sousa:** né?

**Guilherme Malinski:** tipo, ela vai ser exclusiva contendo apenas esse critério. E daí para cada produto a autoome vai ter as regras específicas construídas de negócio dentro dessa política, né? Então, que nem você falou, Henrique, a gente vai abstrair para quando for chamar a experiência de documentos eh experiência, não, desculpa, quando for chamar a política de renda ou residência, vai ter que informar lá também o produto para poder consultar justamente a regra daquele produto e e pegar esse resultado. No.

**Gustavo Akira Uekita:** Ah, sim. é que a gente vai ter que fazer um, a gente vai continuar com o deparo que a gente tem três, pelo menos pelo pela ideia que a gente teve que do Spiking inicialmente,

**Henrique Luiz Sousa:** Угу.

**Gustavo Akira Uekita:** né? A gente continua com os deparos pra gente ter os centros de custos baseados no que

**Henrique Luiz Sousa:** Угу.

**Gustavo Akira Uekita:** a que a BU vai passar pra gente como produto e fluxo e isso também vai ser enviado paraa política.

  
  

### 00:10:32

  

**Gustavo Akira Uekita:** Então, tecnicamente essa parte já é meio que o que a gente vai fazer.

**Henrique Luiz Sousa:** Ah,

**Gustavo Akira Uekita:** Pode falar.

**Henrique Luiz Sousa:** tem um outro detalhe. A gente precisa mapear o centro de custo do nosso lado.

**Gustavo Akira Uekita:** Ah, não, isso tá mapeado mesmo.

**Henrique Luiz Sousa:** Ah\! Ah\! Ah\! Beleza. Não, não lembrava da gente ter conversado disso,

**Gustavo Akira Uekita:** Tá po falar nesse

**Henrique Luiz Sousa:** mas show.

**Luiz Morais:** Então todos estão concordando com um end point, políticas separadas, end points, separar as políticas via contratos. Agora sobre a questão de lote, vocês acham que faz sentido aí de criar recebendo ali a rede políticas para vir uma ou n, no caso venha em lotes ou não faz sentido, seria melhor chamadas individuais.

**Gustavo Akira Uekita:** Ã,

**Luiz Morais:** Desculpa.

**Gustavo Akira Uekita:** do jeito que o Henrique tava falando, a gente pode fazer em primeiro momento. em políticas separadas, né? por causa que a necessidade da BU aparentemente é chamar uma política de cada vez e aparentemente é tempos diferentes.

**Luiz Morais:** Aí já políticas separadas em chamadas separadas,

**Gustavo Akira Uekita:** Então faz sentido isso.

  
  

### 00:11:31

  

**Henrique Luiz Sousa:** M.

**Luiz Morais:** né? Cada request uma política.

**Gustavo Akira Uekita:** Isso.

**Luiz Morais:** No mesmo point,

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** mais requests separados.

**Gustavo Akira Uekita:** isso porque senão a gente também vai ter que lidar com a gente chamando duas vezes,

**Henrique Luiz Sousa:** No.

**Gustavo Akira Uekita:** três vezes, 10 na mesma chamada para dar uma resposta pro cliente. É, não sei se seria o ideal,

**Luiz Morais:** M.

**Gustavo Akira Uekita:** por causa que pode ser que a gente demore demande de um tempo para fazer as chamadas, tem risco de time outra errada do nosso lado. Ã, tá bom? Esse é o primeiro ponto. Então, decidido que a gente vai fazer um end point só para as todas as políticas, só que a BU pode escolher qual política ela vai utilizar por cada chamada. Então, fez a primeira chamada, comprovante de residência, fez a segunda chamada, comprovante de renda, fez a terceira chamada, documentos estruturados, que eu acho em primeiro momento não tem, mas já vamos deixar preparado. Caso tenha no futuro, a gente adiciona. Só falar,

**Henrique Luiz Sousa:** Eh,

**Gustavo Akira Uekita:** Henrique.

  
  

### 00:12:34

  

**Henrique Luiz Sousa:** eu fiquei um outro ponto que eu fiquei com dúvida e eu não entendi a sua resposta muito bem é o que é o payload de participantes que você

**Gustavo Akira Uekita:** Tá bom. Vamos lá, percipantes.

**Henrique Luiz Sousa:** colocou.

**Gustavo Akira Uekita:** Basicamente são todas as pers relacionadas à aquela chamada, beleza? Então, basicamente, eu vou pegar person,

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** que foi relacionada aquela documentoscopia manager e vou mandar para para 10 junto,

**Henrique Luiz Sousa:** M.

**Gustavo Akira Uekita:** que é a payload de participantes. Eu vou checar, mas isso é muito mais sobre como a gente vai chamar política do que realmente alguma coisa que a B tenha que se preocupar, porque caso a política não demande isso,

**Henrique Luiz Sousa:** Hum.

**Gustavo Akira Uekita:** eu a gente pode simplesmente retirar, mas como a gente não tem nenhuma certeza da política, eu já fiz o mapeamento caso preciso.

**Henrique Luiz Sousa:** Tá. Mas aí nesse caso não, o correto não seria tipo caso a hora que chama a

**Gustavo Akira Uekita:** Угу.

**Henrique Luiz Sousa:** gente, a gente executa a política para todos os, vamos falar do do cenário de renda, né? Comprovante de de renda. Aí a eles ah chamaram a gente para executar para lapis X. Aí eu vou pegar todos os comprovantes dessa lap X, né?

  
  

### 00:13:44

  

**Henrique Luiz Sousa:** E para executar.

**Gustavo Akira Uekita:** Угу. Sì.

**Henrique Luiz Sousa:** É.

**Gustavo Akira Uekita:** Sim.

**Henrique Luiz Sousa:** E e aí pode ser que tenha um no futuro lá aquele perfil garantidor, por exemplo, né, que ah colete o meu comprovante de renda e o do garantidor do meu empréstimo.

**Gustavo Akira Uekita:** M.

**Henrique Luiz Sousa:** Então eu queria, eu vou precisar executar para esses, para essas duas, para esses dois que estão pers diferentes. Esse e essa informação a gente consegue recuperar na lap, né? Ao invés deles passarem pra

**Gustavo Akira Uekita:** a gente consegue eh,

**Henrique Luiz Sousa:** gente.

**Gustavo Akira Uekita:** na verdade nunca, eu não tô nem levando em consideração que eles vão passar pra gente.

**Henrique Luiz Sousa:** Sim.

**Gustavo Akira Uekita:** Eu tô levando em consideração tudo que tá dentro de documentos eh da própria entidade.

**Henrique Luiz Sousa:** tá lá em documents já tem essa informação,

**Gustavo Akira Uekita:** Então,

**Henrique Luiz Sousa:** então.

**Gustavo Akira Uekita:** já temos a informação de que aquela documentoscopiamento já é relacionada aquele aquela parte específica. Então, eu não tô eu não tô pegando informações,

**Henrique Luiz Sousa:** Hum.

**Gustavo Akira Uekita:** por exemplo, de document ou de qualquer outro lugar que a BU me fale, por exemplo.

  
  

### 00:14:42

  

**Gustavo Akira Uekita:** Não tem erro,

**Henrique Luiz Sousa:** M.

**Gustavo Akira Uekita:** não tem questão da BU ter que mandar todas as personas. Eu tô pegando a person daquela documento CP manager que a gente tá mandando pra política. Então, basicamente é o que que acontece. Beleza?

**Henrique Luiz Sousa:** M.

**Gustavo Akira Uekita:** Vamos pensar que a gente tenha os dois comprovantes de renda do garantidor e do e do quem tá pegando empréstimo, certo? Eu vou pegar duas documentos copias manager,

**Henrique Luiz Sousa:** Certo.

**Gustavo Akira Uekita:** certo? E mandar até aí tudo bem.

**Henrique Luiz Sousa:** Aham. É, você vai pegar as duas pela lap.

**Gustavo Akira Uekita:** Aí eu vou pegar as duas Aí eu vou pegar as duas pers que existem lá,

**Henrique Luiz Sousa:** Ah, tá. Hum.

**Gustavo Akira Uekita:** ou seja,

**Henrique Luiz Sousa:** Hum.

**Gustavo Akira Uekita:** a person da primeira e a person da segunda e mandar como participante paraa política.

**Henrique Luiz Sousa:** Ah.

**Gustavo Akira Uekita:** Aí a partir disso,

**Henrique Luiz Sousa:** Uh.

**Gustavo Akira Uekita:** a política vai fazer a parte do driver, que vai pegar todo as informações de documentos com Pener pra gente não mandar dados sensíveis também por chamada HTTP.

  
  

### 00:15:35

  

**Gustavo Akira Uekita:** E pelo menos por enquanto pode ser que a política fale que eu tenho que mandar todas as informações,

**Henrique Luiz Sousa:** M.

**Gustavo Akira Uekita:** mas aí vai ser muito sobre a construção da política e a gente pode mudar isso no meio do caminho, não tem problema. Mas isso aqui é é mais sobre como a gente vai fazer as chamadas, quais vão ser os end points e como a gente pega informações que possivelmente a gente vai

**Henrique Luiz Sousa:** Tá. Ah,

**Gustavo Akira Uekita:** ter.

**Henrique Luiz Sousa:** então tá. Tá. O participante, na verdade, ele não é um, não é o payload do post que a gente recebeu. Ele é o payload pra gente chamar decision. Ah, perfeito,

**Gustavo Akira Uekita:** Isso eh a gente tudo que eu coloquei lá sobre payload de decisioning,

**Henrique Luiz Sousa:** matou.

**Gustavo Akira Uekita:** basicamente, né, que é o da política. Eh,

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** na verdade eu nem coloquei payload paraa parte de execução da política por enquanto, porque não tinha nenhum tipo de informação que a PU tinha que passar pra gente. Tudo que tem payload,

**Henrique Luiz Sousa:** Mhm.

**Gustavo Akira Uekita:** exatamente, é de decision.

  
  

### 00:16:29

  

**Gustavo Akira Uekita:** É tudo que a gente manda para decision. Eh, tanto que eu não sabia sobre a tanto que tem a parte de metadata e de assets que não tá completo, porque eu não sei se eu vou ter que mandar e se da onde vai vir. Possivelmente a gente vai ter que mandar, tá, pessoal? H, metadata, possivelmente alguma coisa pode ser que a gente tenha que mandar e o ID da política são as três coisas que faltam pra gente fechar a política como um todo, mas a parte de chamadas em si não tem nenhum payload por enquanto. Eu vou colocar lá o document type pra gente saber qual política a gente vai executar no futuro. Beleza?

**Henrique Luiz Sousa:** Beleza.

**Gustavo Akira Uekita:** Boa. Aqui a parte de depotência que vocês tinham falado,

**Henrique Luiz Sousa:** Угу.

**Gustavo Akira Uekita:** né, que a gente vai pegar o lock do, vai fazer um lock vias, pelo external ID, mas como a gente vai fazer a parte de document para chamar política, eu vou fazer o lock pelo Externo ID e pelo documente. Ah, caso eles chamem por outro tipo de documento, que eu acho difícil, né? O TTL não é tão grande assim, mas caso aconteça, a gente tem essa flexibilidade de não bloquear uma chamada de legítima.

  
  

### 00:17:47

  

**Gustavo Akira Uekita:** Pode falar,

**Henrique Luiz Sousa:** Boa. Eh, eu qu eu tenho uma pergunta que acho que vai determinar um pouquinho como que vai,

**Gustavo Akira Uekita:** Rit.

**Henrique Luiz Sousa:** como que funciona aí, tá? Mas eh vamos pensar que a gente foi a gente recebeu lá a chamada da esteira de auto para executar política pro comprovante de renda, tá? Aí beleza, nós chamamos decisioning e aí decisioning tem os retrais dele ali,

**Gustavo Akira Uekita:** Mhm.

**Henrique Luiz Sousa:** tem alguma os tratamentos que ele faz lá, né? Que que o Decisionin pode responder para nós? Ele pode sucesso,

**Gustavo Akira Uekita:** Approv it. Reproved.

**Henrique Luiz Sousa:** reprovado. Aí a política reprovou. É um status final para nós.

**Gustavo Akira Uekita:** Sim.

**Henrique Luiz Sousa:** Beleza.

**Gustavo Akira Uekita:** approved, reproved, error,

**Henrique Luiz Sousa:** Hum.

**Gustavo Akira Uekita:** expired

**Henrique Luiz Sousa:** Hum.

**Gustavo Akira Uekita:** e é status

**Henrique Luiz Sousa:** Tá. Grayone, beleza. Eh, approved e reproved são status finais.

**Gustavo Akira Uekita:** final.

**Henrique Luiz Sousa:** Grazone, ele vai entrar no decisões assistidas.

  
  

### 00:18:42

  

**Gustavo Akira Uekita:** Sim,

**Henrique Luiz Sousa:** Agora, falando no erro e expired, o que que a gente tem que fazer quando acontece erro, erro e expired,

**Gustavo Akira Uekita:** temos dois cenários de erro e expit.

**Henrique Luiz Sousa:** tá?

**Gustavo Akira Uekita:** Pode ser que algo dentro da política tenha que mudar e aí não adianta a gente ficar

**Henrique Luiz Sousa:** Hum.

**Gustavo Akira Uekita:** retentando, né, até mudarem a política.

**Henrique Luiz Sousa:** No no expired,

**Gustavo Akira Uekita:** No error,

**Henrique Luiz Sousa:** no error.

**Gustavo Akira Uekita:** no error.

**Henrique Luiz Sousa:** Tá. Uhum.

**Gustavo Akira Uekita:** O Expirate não me explicaram muito bem, sendo bem sincero. O que que acontece no expired?

**Henrique Luiz Sousa:** Tá.

**Gustavo Akira Uekita:** Aparentemente era uma questão de que uma política podia ficar muito tempo sem ser executada e pode ser que tenha algumas eh tem algumas políticas que têm tempo de validade, né? Mas no nosso caso,

**Henrique Luiz Sousa:** Tá,

**Gustavo Akira Uekita:** aparentemente, isso não serviria, não, não aconteceria nos nossos

**Henrique Luiz Sousa:** tá bom.

**Gustavo Akira Uekita:** casos.

**Henrique Luiz Sousa:** Eh, acho que vale a gente entender se esses dois cenários tem eh retentativa funciona, né?

  
  

### 00:19:44

  

**Henrique Luiz Sousa:** E aí a gente,

**Gustavo Akira Uekita:** Mhm.

**Henrique Luiz Sousa:** eu vi que a gente tá prevendo retentativas do nosso lado também, né? mais boa. Eh, mas e senão a gente entender como que a gente trata esses dois casos.

**Gustavo Akira Uekita:** M.

**Henrique Luiz Sousa:** Por que que eu tô perguntando isso? Eh, na minha concepção, a nossa ID em potência deveria garantir que se a validação do comprovante de endereço foi chamada uma vez para aquela LAP e ela não está num status final ainda, eh,

**Gustavo Akira Uekita:** M.

**Henrique Luiz Sousa:** outra chamada não deveria outra outra tentativa não deveria ser criada. Eu deveria responder para quem tá chamando created ali e ou o created não, né? O accepted, né?

**Luiz Morais:** Mas, mas aí no caso se respirar,

**Gustavo Akira Uekita:** É,

**Luiz Morais:** se asirar a gente vai saber por evento,

**Henrique Luiz Sousa:** Então aí se expirar,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** sim.

**Henrique Luiz Sousa:** aí a gente tem que entender se o espirar nós um um reprocessamento funciona e aí a gente vai ter as as os mecanismos para reprocessar, né, as retentativas ou se expirar não tem mais o que fazer do nosso lado. Aí se expirar se for uma ação final aí cairia no mesmo cenário,

  
  

### 00:20:58

  

**Gustavo Akira Uekita:** Uhum.

**Henrique Luiz Sousa:** né?

**Gustavo Akira Uekita:** Eh, em

**Henrique Luiz Sousa:** Mas se tá num status que não tem recuperação,

**Gustavo Akira Uekita:** rela

**Henrique Luiz Sousa:** quem tá de fora chamando não vai adiantar mais nada. Então,

**Luiz Morais:** É.

**Henrique Luiz Sousa:** será que a gente deveria dar essa opção?

**Luiz Morais:** confirmar, né?

**Gustavo Akira Uekita:** o que que acontece? A gente precisa confirmar esses pontos. Ah, apesar de que eu falei com 10 e 10 tem a residência interna deles, né? Então, muito rara e casos de error normalmente não são recuperáveis. normalmente, tá? Tem casos que são, tem casos que não são, aí depende muito.

**Henrique Luiz Sousa:** Mhm.

**Gustavo Akira Uekita:** Eh, por isso que eu me me veio a tendência de deixar mais com a retentativa exterentativas internas que não vão gerar nenhum tipo de recuperação, né? Mas eu vou confirmar de novo só para ter certeza.

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** H, eu venho com a resposta pra gente bater o martelo sobre isso,

**Henrique Luiz Sousa:** Boa. Legal. Eh, só para só complementando, eu acho importante a gente ter essa inteligência,

  
  

### 00:21:58

  

**Gustavo Akira Uekita:** mas

**Henrique Luiz Sousa:** tá? Se é recuperável, a gente recupera paraa BU não precisar chamar, pra gente poder falar pra BU assim: "Olha, você chama uma vez, se deu erro, não adianta tentar de novo porque não vai". Aí a gente vai ter que chamar o pessoal de fraude política para para eh para depois

**Gustavo Akira Uekita:** promotor justo.

**Henrique Luiz Sousa:** conseguir reprocessar isso, entendeu?

**Gustavo Akira Uekita:** É bem bem possível. Eh, por isso que eu já fiz nesse sentido de emitir o evento de erro para nesse cenário a gente demonstrar que não adianta retornativos. H, aí ele, a PU vai ver que deu error policy.

**Henrique Luiz Sousa:** Boa.

**Gustavo Akira Uekita:** Aí ela pode, aí a gente pode acionar tanto 10 quanto acionar pessoal de eh prut, né,

**Henrique Luiz Sousa:** Frud. Uhum.

**Gustavo Akira Uekita:** em relação a isso.

**Henrique Luiz Sousa:** Boa.

**Gustavo Akira Uekita:** Mas eu vou reconf eu vou confirmar essas essas esses detalhes e e eu volto com uma

**Henrique Luiz Sousa:** M.

**Gustavo Akira Uekita:** resposta mais definitiva junto com as mudanças de do end point e também da dos tipos. Eh, então essa primeira parte tecnicamente vai mudar um pouco por causa que eu vou aceitar também o document group, ou seja, eu vou aceitar o grupo de documentos do para acionar política, né?

  
  

### 00:23:20

  

**Gustavo Akira Uekita:** Então vai ter o grupo de de residência, que é o proof residence, vai ter o de renda que é como statement. Aí a partir disso, eu vou juntar todos os dons daquele external ID, daquele grupo e mandar para e mandar pra política. Beleza? Eu respondo 202 caso deu tudo certo em 10. Eu retento três vezes caso dá alguma alguma coisa tenha falha em 10. Se não der, eu vou, se der tudo errado, eu vou mandar para pra BU que deu erro 500 por

**Henrique Luiz Sousa:** M.

**Gustavo Akira Uekita:** causa na chamada de para um fornecedor externo que é o 10. E caso dê certo eu respondo um 202 salvando o ano ID em todos os as os documentos managers que foram enviados. Beleza?

**Henrique Luiz Sousa:** Hum. Uma dúvida.

**Gustavo Akira Uekita:** Pode falar.

**Henrique Luiz Sousa:** Eh, a gente, então, a gente recebe a requisição,

**Gustavo Akira Uekita:** Certo,

**Henrique Luiz Sousa:** chama decisioning, só depois a gente fala que deu certo pro pro

**Gustavo Akira Uekita:** certo. Sim,

**Henrique Luiz Sousa:** produto.

**Gustavo Akira Uekita:** porque a gente pode até fazer uma cenário de representativas internas pra gente fazer isso assim que, mas eu achei muito,

  
  

### 00:24:31

  

**Henrique Luiz Sousa:** É,

**Gustavo Akira Uekita:** como se fala? Eu achei muito para uma primeira versão.

**Henrique Luiz Sousa:** tá bom.

**Gustavo Akira Uekita:** Eh,

**Henrique Luiz Sousa:** É, pode ser, pode ser. Tá. É,

**Gustavo Akira Uekita:** eh.

**Henrique Luiz Sousa:** seria legal. a gente recebe a recebe uma solicitação de de execução de política, responde para eles, OK, né? Já libera quem tá chamando e a gente a gente tem com os nossos mecanismos aqui de retry e tudo mais, a gente garante que o Decision vai executar, mas acho que pode ser over para uma primeira versão. Acho que essa versão assim fica mais simples como você desenhou.

**Gustavo Akira Uekita:** Mas eu vou colocar como evoluções futuras, tá, pessoal?

**Luiz Morais:** teriam que ficar fazendo poli caso demore

**Gustavo Akira Uekita:** Eu vou colocar é e poem

**Luiz Morais:** demais.

**Henrique Luiz Sousa:** Угуm.

**Gustavo Akira Uekita:** nesse sentido, eu acho que não vai dar certo por causa que 10 ele sempre emite o evento pelo menos uma vez. Então mesmo que a gente fique fazendo polling, a gente só vai aumentar o prout em

**Luiz Morais:** Não, eu falo assim,

**Gustavo Akira Uekita:** 10.

  
  

### 00:25:29

  

**Luiz Morais:** o se por acaso esse tempo aí que eles chamam a gente, a gente chama decide, a gente retorna para eles 202, eles vão consultar como via polin ou via vão receber o evento

**Gustavo Akira Uekita:** Eles vão receber o evento lá de documentos copia manager performance para manter o mesmo evento. A gente só vai mudar o tipo de status final que vai ter o status final agora de

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** approv

**Luiz Morais:** Então acrescenta naquele

**Gustavo Akira Uekita:** policy.

**Henrique Luiz Sousa:** E aí o que a gente salvado a resposta de decí a gente acrescenta lá também no evento,

**Luiz Morais:** evento,

**Henrique Luiz Sousa:** né?

**Gustavo Akira Uekita:** Exato. vai ter o approve de policy,

**Henrique Luiz Sousa:** É.

**Gustavo Akira Uekita:** rejected policy, expired. Eh, aí a gente pode decidir os o os estatus finais depois.

**Luiz Morais:** basicamente quem escutar tava decí vai poder continuar escutando só lendo o campo novo,

**Henrique Luiz Sousa:** No,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** Na verdade,

**Henrique Luiz Sousa:** eh.

**Gustavo Akira Uekita:** o o o bom seria que eles só escutassem trust, na minha visão,

**Luiz Morais:** Quem já escuta Version hoje?

**Gustavo Akira Uekita:** por causa que aí ah,

  
  

### 00:26:23

  

**Luiz Morais:** Quando mudar isso daí, continua escutando o mesmo evento ou

**Gustavo Akira Uekita:** é o mesmo evento, só que a o Paul ID vai ser diferente,

**Luiz Morais:** vai

**Gustavo Akira Uekita:** então provavelmente eles vão só filtrar e e descartar,

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** né?

**Henrique Luiz Sousa:** É,

**Luiz Morais:** fatoração fica

**Henrique Luiz Sousa:** é.

**Luiz Morais:** pequena.

**Henrique Luiz Sousa:** Quem chama por trust escuta de trust, né? Quem chama decision escuta de lá.

**Gustavo Akira Uekita:** Exato.

**Henrique Luiz Sousa:** Agora nada impede deles quererem ignorar o nosso e pegar direto de Decision

**Gustavo Akira Uekita:** Sim,

**Henrique Luiz Sousa:** também.

**Gustavo Akira Uekita:** sim. Mas eu gostaria que eles se mantivessem só conhecendo o Trush,

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** já que a gente se propôs a ser um proxy e resolver esse tipo de de

**Henrique Luiz Sousa:** Угуm.

**Gustavo Akira Uekita:** complexidade, né?

**Luiz Morais:** Boa. A gente vai emitir daqui,

**Gustavo Akira Uekita:** Quanto

**Luiz Morais:** eles vão escutar o que a gente emite,

**Henrique Luiz Sousa:** О.

**Luiz Morais:** o que a gente emite, não mais o que desejam emite. Acho que é legal ele escutar o nosso, talvez, né, para não ter mistura aí.

  
  

### 00:27:10

  

**Gustavo Akira Uekita:** Sim, não tem esse tipo de dificuldade para BU, né? Porque se você for pensar, quando elas só escutam um tipo de evento e vem só de um lugar,

**Henrique Luiz Sousa:** Ja.

**Gustavo Akira Uekita:** fica mais fácil deles se identificarem e também deles fazerem a própria parte do desenvolvimento.

**Luiz Morais:** E e a gente pode enriquecer aqui futuramente com alguma coisa, então é bom que eles escutem com uma só fonte de verdade.

**Gustavo Akira Uekita:** E

**Luiz Morais:** Mas no caso vai mudar praticamente para eles,

**Gustavo Akira Uekita:** também

**Luiz Morais:** vai mudar a assinatura do evento e alguns campos a mais, né?

**Gustavo Akira Uekita:** sim, mas basicamente eles não vão ter que escutar tanta coisa mais, tá? Eles só vão, como eu acho que eles escutam via string, pelo menos o resultado, se for um N1, eles vão ter que adicionar o algum N1 a mais, né? Os N1 a mais que a gente vai adicionar. Mas não vai ter nenhum tipo de impacto muito grande. Mas eh e como todos os os nossos consumidores atualmente utilizam trust só como um sinal de avanço, eh eh a maioria deles não escutam eles não verificam o status, né? Então eu acho que não vai quebrar nenhum tipo de consumidor nossa turma.

  
  

### 00:28:19

  

**Gustavo Akira Uekita:** Beleza? Boa. Aí o vai processar síncrono. A gente vai ouvir o evento cáfica de completed a análise completed. A gente vai identificar o don pelo análisis o 10 análises ID que a gente salvou, né, que é o an ID que vai ter nos 10 pra gente não ter, a gente não atualizar todos os tons relacionados à aquele externoid, porque pode ser que tenha documentos copias managers relacionadas ao mesmo externo ID. mas com finalidades diferentes, né? Pode ser que tenha documentos estruturados, pode ser, por exemplo, a parte de comprovante de renda, comprovante de residência, como vão ser diferentes, pode ser que a gente tenha os dois no mesmo fluxo, né? Eh, as partes da expedit eu vou rever depois. Demais, atualiza o status e publica document manager varid V1. OK? Alguma dúvida? Boa.

**Luiz Morais:** Oh. M.

**Gustavo Akira Uekita:** Vai ter esse inovent point que vai ser o execute policy de documentos copia manager. No futuro eu penso em fazer também para biometria, para biometria, né?

  
  

### 00:29:35

  

**Gustavo Akira Uekita:** Mas por enquanto fica só para documento desculpager, já que biometria ainda não tem nenhum tipo nem nenhuma política separada. vai ter um novo método de execute policy a gente vai usar o find document object que já existe para pegar o tipo de documento. Beleza? Um novo client pra gente chamar 10, já que a gente não tem nenhum tipo de integração com 10 atualmente. Um cical listener publisher vai ser o mesmo que a gente já tem. Os novos os novos status em no documento manager análisis. o 10 análises ID que é o ID pra gente fazer tracking. O find by external ID já existe. E o find by 10 análises ID. Basicamente é esse o spike, tá pessoal? Essas são as mudanças que a gente vai ter que fazer. Vai vai ter alguns algumas questões de aqui. Eu já tô mostrando o que seria feito, certo? Com os 404. A, se a gente não encontrar nenhum tipo de dom relacionado àquele document group e aquele externo ID, a gente faz retorno 404. Beleza, pessoal?

  
  

### 00:30:49

  

**Gustavo Akira Uekita:** 404. Esse cara aqui, eu tô pensando nisso. Eu acho que a gente vai ter que colocar o producto tá chamando, caso tenha produtos que os utilizem menos no external ID, mas eu acho que não existe esse caso. Pode existir, gente? Alguém sabe? Senão eu vou confirmar com Aurélio alguém.

**Luiz Morais:** Não tenho

**Henrique Luiz Sousa:** Como é que é? Não

**Luiz Morais:** essa

**Gustavo Akira Uekita:** Eh,

**Henrique Luiz Sousa:** entendi.

**Gustavo Akira Uekita:** pode ter que pode ser que um produto use mesmo a mesma lap, tipo do é mais ela única.

**Luiz Morais:** mais de um produto.

**Henrique Luiz Sousa:** Não, a LAP é única.

**Gustavo Akira Uekita:** Beleza.

**Henrique Luiz Sousa:** Lap é um identificador único da do

**Gustavo Akira Uekita:** Então esse então esse esse daqui é overing

**Henrique Luiz Sousa:** empréstimo.

**Gustavo Akira Uekita:** meu e 500 na falha de chamada post de 10 pro primeiro momento. Aí depois a gente faz a indepência em viíncrono.

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** Beleza?

**Henrique Luiz Sousa:** É beleza. Ô Akira,

**Gustavo Akira Uekita:** Pode falar.

  
  

### 00:31:47

  

**Henrique Luiz Sousa:** tem um só acho que um ponto rápido, tá? A gente falou daqueles dois caminhos,

**Gustavo Akira Uekita:** F.

**Henrique Luiz Sousa:** né, de a BU chamar a gente e esperar a gente dar uma resposta para

**Gustavo Akira Uekita:** Mhm.

**Henrique Luiz Sousa:** ela E aí a gente tá transferindo pra BU a questão de fazer os retrais caso dê erro indecisioning, né, ou dê alguma falha do nosso lado. Ã,

**Gustavo Akira Uekita:** Assim

**Henrique Luiz Sousa:** o caminho que eu tinha comentado é meio que aquele tipo um fire e forget, né? Então eles a gente recebe a requisição e a gente garante que ela vai ser processada. Eh, só que a gente vai ter que a gente acaba recebendo um pouco do tratamento também do de erros ali, né?

**Gustavo Akira Uekita:** iso.

**Henrique Luiz Sousa:** Eh, a gente tem que ter uma validação inicial que tem os parâmetros necessários, mas a gente garante que ela que ela foi iniciada. Acho que esses dois pontos a gente vai precisar validar com o Aurélio,

**Gustavo Akira Uekita:** Belez

**Henrique Luiz Sousa:** que que ele tem de visão de de melhor caminho pra gente seguir, tá? Eh, pensando em simplicidade da solução, eu gosto da da sua proposta, mas vale alinhar as expectativas com o as necessidades da esteira que eles estão desenhando também, tá?

  
  

### 00:33:01

  

**Luiz Morais:** A simplicidade que a Keira fala é deixar paraa própria BU retentar,

**Gustavo Akira Uekita:** Bo

**Luiz Morais:** né?

**Henrique Luiz Sousa:** É,

**Luiz Morais:** Aí no caso o Henrique tá levantando a possibilidade da gente entregar esse essa

**Henrique Luiz Sousa:** é. Uhum.

**Luiz Morais:** transação mais completa,

**Henrique Luiz Sousa:** É,

**Luiz Morais:** né?

**Henrique Luiz Sousa:** talvez pra gente não ser um proxy com um proxy proxy mesmo, pra gente ter um pouquinho de inteligência,

**Luiz Morais:** Perfeito.

**Henrique Luiz Sousa:** valesse a pena a gente pensar nisso. Mas acho, acho que é importante a gente alinhar as expectativas, tá? E aí eu ia já pedir para você, antes de fazer de de começar essa implementação, puxar um papo com Aurélio para dar uma validada na no caminho se é o que ele tá que ele tá que ele esperava mesmo, porque ele acabou trazendo essa necessidade para nós ali. Aqui a gente fecha o refinamento e dá uma validada.

**Gustavo Akira Uekita:** Beleza? Eh, esse ponto é realmente interessante. Eh, só uma questão de visão mesmo, que o que que vai ser trust. É que a primeira momento eu achei que era realmente um próx porque foi o que pelo menos tava sendo conversado.

  
  

### 00:34:04

  

**Gustavo Akira Uekita:** Eh, temos questão de simplicidade também pra gente entregar mais um pouco mais rápido também. E porque a as chamadas de política atualmente são dessa maneira, mas eh pensando em futuro, eu realmente concordo que Trust poderia fazer toda a parte de de execução, lidar com as questões de 10.

**Luiz Morais:** Nós teremos conhecer mais um pouco de regras, né?

**Gustavo Akira Uekita:** É,

**Luiz Morais:** Talvez

**Gustavo Akira Uekita:** mas eu acho que não fica tão ruim a gente também só fazer uma potência de chamaram a gente, a gente garante que chegou em 10. Aí a partir daí a gente Sim,

**Luiz Morais:** aí de potência tranquila.

**Gustavo Akira Uekita:** mas

**Luiz Morais:** É mais a questão de se vale a pena, por exemplo, a questão do expir, vale a pena mais um retry ou não.

**Gustavo Akira Uekita:** sim também sim.

**Luiz Morais:** Aí já é uma regra.

**Gustavo Akira Uekita:** Mas nessa questão de regras, etc., eu vou dar uma confirmada mais e conversar com o Aurel sobre o que eles esperavam. Mas as tarefas basicamente são essas, pessoal. Não tem muito mais o que ser feito,

**Luiz Morais:** Eu

**Gustavo Akira Uekita:** né? Vai ser só essas últimas dúvidas que eu vou tirar. Ã, alguma, alguma dúvida, algum comentário em cima de o que a gente conversou agora?

  
  

### 00:35:23

  

**Luiz Morais:** achei legal. Achei que ficou um simples que funciona bem. Tem essa questão aí do que vai ver com Aurélio que é mais um uma questão de do que o negócio da visão, né? Mas eu acho que não vai fazer grave de diferença também.

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** Vai ficar bom. Por um lado a gente entrega mais completo, por outro vai ficar simples também. Depende muito de uma questão mais mais de padrão mesmo. E eu acho que a refaturação vai ficar bem pequena. Aí ele vai performar legal. E fora esses pontos que tem que confirmar, acho que não precisa mais de um ajuste não.

**Henrique Luiz Sousa:** É,

**Gustavo Akira Uekita:** Boa.

**Henrique Luiz Sousa:** você registrou aquela questão da e da impotência também.

**Gustavo Akira Uekita:** Ah, sim.

**Henrique Luiz Sousa:** É só é ao invés de de 4 segundos aí a gente vai garantir que

**Gustavo Akira Uekita:** Que

**Henrique Luiz Sousa:** enquanto aquela requisição que chegou está é processável ainda, né? Ela está em processamento, que outra não seja

**Gustavo Akira Uekita:** aí eu posso, a gente pode fazer o seguinte,

**Henrique Luiz Sousa:** criada.

**Gustavo Akira Uekita:** enquanto tiver um, se já tiver um 10 aid, a gente não executa mais nenhum, nenhuma política até retornar um status final.

  
  

### 00:36:30

  

**Henrique Luiz Sousa:** Uhum. Sim. E como que a gente controla os os desanálises a ID que estão em andamento?

**Gustavo Akira Uekita:** H, pelo retorno que eh des dó,

**Henrique Luiz Sousa:** Tá, mas a gente vai salvar onde

**Gustavo Akira Uekita:** a gente a gente salva em trust,

**Henrique Luiz Sousa:** isso?

**Gustavo Akira Uekita:** basicamente todos os eventos que des vai fazer, a gente vai a gente vai atualizar esse status dentro de trust pra gente ter a prova de pode,

**Henrique Luiz Sousa:** Tá.

**Gustavo Akira Uekita:** por exemplo,

**Henrique Luiz Sousa:** Mas em qual documento a gente vai criar um documento novo para controlar isso?

**Gustavo Akira Uekita:** rejected

**Luiz Morais:** Collection.

**Gustavo Akira Uekita:** é na mesma collection. A ideia é manter a collection como centro de verdade em relação à análise daquele

**Henrique Luiz Sousa:** Hum. Tá. Mas e aí? Vamos supor que a gente tá,

**Gustavo Akira Uekita:** documento.

**Henrique Luiz Sousa:** como estamos trabalhando com contexto assíncrono, vamos supor que Dijan morreu lá e não não retornou nada para nós. Como que a gente sabe que a gente precisa ter alguma ação nisso?

**Gustavo Akira Uekita:** The Decision morreu. Uma boa pergunta, porque se De morreu e não retornou

**Luiz Morais:** Não tá coberto aí aqui cenário.

  
  

### 00:37:34

  

**Gustavo Akira Uekita:** nada, não. Ah, não. Sim, não tá coberto esse cenário porque seria um cenário bem catastrófico, mas se desse,

**Luiz Morais:** Mas acho que vale,

**Gustavo Akira Uekita:** mas o que que a gente faria,

**Luiz Morais:** viu?

**Gustavo Akira Uekita:** por exemplo, a gente colocaria um timer, porque basicamente é o que dá para fazer, porque se formos pensar na parte de 10, se ele não emite um evento pra gente saber o que aconteceu com aquele ano ID, a gente pode colocar um timer de não sei quanto tempo e a gente começar a fazer um É igual que a gente faz com todas as partes assíncronas de trust. a gente coloca um timer que a gente espera a resposta via, seja via web hook, seja via evento na plataforma e a gente espera aquele tempo e começa a fazer um polling para saber o

**Luiz Morais:** Eu acho que vale esse time para ver os que estão perdidos,

**Gustavo Akira Uekita:** resultado.

**Luiz Morais:** porque se a gente mandar no momento que eles estiverem reiniciando, pode acontecer alguma coisa lá, pode haver perdas.

**Gustavo Akira Uekita:** Ã, mas aí entrou o seguinte, qual o tempo limite? Porque vai que 10 não

**Luiz Morais:** Aí pode ser bem pequeno.

  
  

### 00:38:47

  

**Luiz Morais:** Aí pode ser bem pequeno,

**Gustavo Akira Uekita:** executa,

**Luiz Morais:** só para recuperar mesmo alguma situação bem atípica que a gente concorda que vai ser bem atípica,

**Gustavo Akira Uekita:** não. Sim.

**Luiz Morais:** mas só para a gente aumentar bastante nossa nossa resiliência, a gente colocar um pólen, pode ser um tempo aí, eles têm inspiração lá de do processamento, tem algum time out? Se eles não têm, a gente pode colocar bem alto. Se tem que ter cuidado com esse timeout aí, mas o tempo não precisa ser tão

**Gustavo Akira Uekita:** É, é que normalmente vai para DLQ,

**Luiz Morais:** pequeno.

**Gustavo Akira Uekita:** se eles não conseguem executar, etc. Eles tem o as partes de filas e depois vai para

**Luiz Morais:** É, quanto mais tem que ser alto para dar tempo eles fazerem essa resiliência deles

**Gustavo Akira Uekita:** DQ,

**Luiz Morais:** aí,

**Gustavo Akira Uekita:** vai para DQ, depois eles reexecutam.

**Luiz Morais:** mas o risco maior é se se perder enquanto tá no caminho entre a gente e eles, né? tão processando lá o pódio dele tá recebendo antes de persistir e morreu, reiniciou.

**Gustavo Akira Uekita:** Ah,

**Luiz Morais:** caso bem atípico mesmo.

  
  

### 00:39:43

  

**Luiz Morais:** Então não precisa ser algo tão grande.

**Gustavo Akira Uekita:** se

**Luiz Morais:** Pode ser um tempo, um time out do, aliás, uma frequência maior para que dê tempo, eles mandar para DLK e voltar

**Gustavo Akira Uekita:** ah não, se for no sentido da gente até eles, eh,

**Luiz Morais:** e

**Gustavo Akira Uekita:** é que eu entendi o medo de não retorno, né, que é Tipo, eles não estiverem, eles estiverem executando a política e por qualquer razão pode morrer e não retornou a nenhum tipo de resposta.

**Luiz Morais:** eu acho que eles têm retra resiliência deles de LQs, né,

**Gustavo Akira Uekita:** Não,

**Luiz Morais:** que aí vai cobrir.

**Gustavo Akira Uekita:** isso

**Luiz Morais:** vai ser mais uma perda no em algum ponto eh de falha que não tenha

**Gustavo Akira Uekita:** é

**Luiz Morais:** resiliência, por exemplo, da gente para eles. A gente mandou essa essa parte aí também a gente não persistiria aqui, a gente iria fazer um retry,

**Gustavo Akira Uekita:** não, não.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** A gente ia tentar um retry porque a PI deles provavelmente devolveria um 502. A gente teria o retrial e

**Luiz Morais:** Acho acham que faz sentido a gente se envolver com isso agora ou deixa,

**Gustavo Akira Uekita:** man.

  
  

### 00:40:37

  

**Luiz Morais:** já que a possibilidade é mínima e aí se surgir a necessidade a gente implementa?

**Gustavo Akira Uekita:** Porque assim, eu até entendo que pode ao ver esse cenário, tá?

**Luiz Morais:** Pode bem raro,

**Gustavo Akira Uekita:** Mas é um cenário, é um cenário aonde 10 não consiga mais

**Luiz Morais:** né?

**Gustavo Akira Uekita:** executar.

**Henrique Luiz Sousa:** A gente precisa precisa saber de alguma forma. A gente não precisa tratar, mas a gente precisa

**Luiz Morais:** Ah, boa. Perfeito. Acho que queria para saber.

**Henrique Luiz Sousa:** saber.

**Luiz Morais:** E aí, se houver necessidade a gente trata. Acho que assim fica bom.

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** Que que vocês

**Gustavo Akira Uekita:** eh,

**Henrique Luiz Sousa:** Mas aí o quê?

**Gustavo Akira Uekita:** é que mas mas aí eu mas aí a minha pergunta mesmo,

**Luiz Morais:** acham?

**Henrique Luiz Sousa:** Teria um alarme, monitor, um

**Gustavo Akira Uekita:** tipo,

**Henrique Luiz Sousa:** hum.

**Gustavo Akira Uekita:** e eles emitem error se eles não conseguem executar?

**Henrique Luiz Sousa:** Tá bom. Não, nesse cenário. OK. Mas sei lá, se se falha alguma coisa no mecanismo de resiliência deles.

**Gustavo Akira Uekita:** Eh

  
  

### 00:41:27

  

**Henrique Luiz Sousa:** Eh, quando a gente tá trabalhando com sistemas assíncronos, eh cada aplicação tem que ter a sua, o seu mecanismo de resiliência. Você não pode construir uma uma aplicação confiando na resiliência da outra, entendeu? Esse é o ponto.

**Gustavo Akira Uekita:** sim,

**Henrique Luiz Sousa:** Então, a gente pode não tratar esse problema, mas a gente precisa alarmar se ele acontecer.

**Gustavo Akira Uekita:** Ah, não. O meu ponto é o que vai ser o ponto de a gente fazer o alarme,

**Henrique Luiz Sousa:** Eh,

**Gustavo Akira Uekita:** porque eh nesse cenário

**Luiz Morais:** A criar um monitor ali que pegasse eventos que a gente manda para ele e não tem respostas que vai ser

**Gustavo Akira Uekita:** não é que nesse cenário a gente não

**Henrique Luiz Sousa:** tá.

**Luiz Morais:** uma forma mais tem

**Gustavo Akira Uekita:** tem resposta, porque se eu for fazer o pól não vai ter mudança na análise no sentido de 10,

**Henrique Luiz Sousa:** Hum.

**Luiz Morais:** resposta.

**Gustavo Akira Uekita:** né? Eh, nesse cenário não tem,

**Henrique Luiz Sousa:** É.

**Gustavo Akira Uekita:** a gente teria que ter um timeout de execução da política interna. Aí, beleza, a gente pode fazer um time out de execução de política interna, a gente vê, a gente marca o timing de execução da política num metadapado, pode ser.

  
  

### 00:42:27

  

**Gustavo Akira Uekita:** E a gente e a gente fala assim, beleza, passou esse tempo,

**Henrique Luiz Sousa:** Mhm.

**Gustavo Akira Uekita:** a gente marca como inspirado do nosso lado e manda reexecutar, fazer alguma coisa nesse sentido. a gente libera para reecução ou se a gente tiver responsável por isso, a gente faz a a própria execução.

**Henrique Luiz Sousa:** Uhum. A gente tem um tem um padrão de projeto chama Obox pattern, eh, não lembro se é transaction transactional Outbox ou é Outbox pattern,

**Luiz Morais:** É outboxing.

**Henrique Luiz Sousa:** que quando você recebe uma eh sempre que você tem que fazer a comunicação com uma aplicação externa, você cria essa uma tabela de Outbox e você adiciona uma entrada nessa tabela. E aí quando você aciona, você cria uma máquina de estado ali dentro da de baseado nesses registros e quando você se comunica com a com o mecanismo externo ali,

**Gustavo Akira Uekita:** He.

**Henrique Luiz Sousa:** com fornecedor, qualquer outra coisa, você vai atualizando os status desse registro e aí ele chega a um status final, que é quando a ação foi concluída. Então, talvez a gente possa pensar em alguma coisa nessa linha aí, tá?

**Luiz Morais:** Boa. Aí atende

**Henrique Luiz Sousa:** Pode ser para uma V2, tá? Mas eh é importante a gente tomar cuidado porque senão o que que vai acontecer?

  
  

### 00:43:37

  

**Luiz Morais:** também.

**Henrique Luiz Sousa:** Se decidem falhar por qualquer motivo que não nos der uma resposta, vai virar um bope de alto pra gente atuar.

**Luiz Morais:** Uhum. Uhum.

**Henrique Luiz Sousa:** E aí cai naquele cenário da gente ser reativo e não

**Gustavo Akira Uekita:** Ah, sim.

**Henrique Luiz Sousa:** proativo.

**Gustavo Akira Uekita:** Mas é, mas essa justamente não é nem a questão de a gente fazer esse porno, tá, pessoal? É, eu só quero saber qual é o qual o mecanismo que a gente vai utilizar.

**Henrique Luiz Sousa:** Hum.

**Gustavo Akira Uekita:** Por quê? Porque uma coisa é a é 10 mudar o status. 12 status,

**Henrique Luiz Sousa:** Mm.

**Gustavo Akira Uekita:** eles emitem o evento. Isso, beleza? Mesmo que seja via evento ou via GET,

**Henrique Luiz Sousa:** Угуm.

**Gustavo Akira Uekita:** a gente consegue fazer a mudança do status. Sem isso, que é o cenário onde vocês estão apontando, né? Que é um cenário aonde 10 falhou e não conseguiu se recuperar de forma alguma e não

**Henrique Luiz Sousa:** Угуm.

**Gustavo Akira Uekita:** conseguiu nem mudar o status.

  
  

### 00:44:34

  

**Gustavo Akira Uekita:** Eh, a gente não tem nem mesmo que a gente fizesse o get, a gente não teria nenhuma mudança no status em de análise

**Henrique Luiz Sousa:** Tá,

**Gustavo Akira Uekita:** para Então,

**Henrique Luiz Sousa:** entendi. Entendi. Eh,

**Gustavo Akira Uekita:** então é

**Henrique Luiz Sousa:** aí você vai considerar com você vai determinar um tempo limite e é baseado nesse tempo

**Gustavo Akira Uekita:** isso,

**Henrique Luiz Sousa:** limite que você vai ter o alarme.

**Gustavo Akira Uekita:** isso.

**Luiz Morais:** Esse tempo limite, principalmente se a gente não tiver retrai interno,

**Henrique Luiz Sousa:** É.

**Luiz Morais:** eu acho que ele já é suficiente. Agora, se a gente tiver entrar interna e se a gente tiver alta recorrência,

**Gustavo Akira Uekita:** Так.

**Luiz Morais:** acho que vale evalu ir para um

**Henrique Luiz Sousa:** É, é, a gente começa com esse tempo limite e aí pode,

**Luiz Morais:** outbox.

**Henrique Luiz Sousa:** vamos tentar entender ali eh, o o tempo que Deci leva para responder, o tempo máximo, sei lá, pô, o tempo máximo deles é 40 minutos, tá bom? Vamos colocar 50, né? Ah,

**Gustavo Akira Uekita:** Sim,

**Henrique Luiz Sousa:** ou quanto tempo alto tá disposto a esperar pelo resultado da política?

  
  

### 00:45:28

  

**Gustavo Akira Uekita:** também tem isso.

**Henrique Luiz Sousa:** Auto tá disposto a esperar, ó, nesse fluxo o do cliente é 10 minutos, cara. Se passou de 10 minutos, tem que alarmar pra gente ver o que tá acontecendo. Aí eu não sei se o Gui já tem essa informação. O Gui normalmente tem uns números aí na

**Guilherme Malinski:** É o de alto que eu tinha alinhado lá com a Tati para o fluxo de renda e residência,

**Henrique Luiz Sousa:** manga.

**Guilherme Malinski:** até 20 segundos ali eles poderiam esperar, tá? Mas daí, tipo, vai depender muito do restante dos componentes, né? O de vistoria mesmo ali,

**Henrique Luiz Sousa:** Tá.

**Guilherme Malinski:** ele tem uma experiência embedada, ela demora bastante já e aí eles podem querer mudar,

**Gustavo Akira Uekita:** Tá, então

**Guilherme Malinski:** tá?

**Henrique Luiz Sousa:** Mas 20 segundos para política executar ou 20 segundos

**Gustavo Akira Uekita:** M.

**Henrique Luiz Sousa:** para só fazer pra parte de captura ali para pro processamento que a gente faz interno.

**Guilherme Malinski:** A gente tá falando de renda e residência, né?

**Henrique Luiz Sousa:** É.

**Guilherme Malinski:** O tempo total ali depois que eu coleto o documento e solicito uma ingestão para validação de documento lá na certa é é 26 segundos, não é?

  
  

### 00:46:30

  

**Guilherme Malinski:** Alguma coisa assim?

**Henrique Luiz Sousa:** Hum.

**Guilherme Malinski:** E aí isso já aí é uma dúvida,

**Henrique Luiz Sousa:** Tá.

**Guilherme Malinski:** tá?

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** Isso já considera o a resposta na política ou não?

**Gustavo Akira Uekita:** Não.

**Henrique Luiz Sousa:** Não. Eh,

**Luiz Morais:** No.

**Henrique Luiz Sousa:** a política a gente tá desenhando ela separado. Então, como que tá?

**Guilherme Malinski:** Tá bom.

**Henrique Luiz Sousa:** Agora a gente tem um mecanismo de ingestão, né? Então eles vão, fazem a captura e a valida,

**Gustavo Akira Uekita:** Uhum.

**Guilherme Malinski:** Tá

**Henrique Luiz Sousa:** a comunicação com a certa é a que, né? É isso, não é aqui.

**Gustavo Akira Uekita:** Isso.

**Henrique Luiz Sousa:** Então a gente já,

**Guilherme Malinski:** certo.

**Henrique Luiz Sousa:** o componente já liberou pro próxima etapa. Aí a hora que concluiu a comunicação,

**Gustavo Akira Uekita:** Угуm.

**Henrique Luiz Sousa:** a gente tem o evento de que concluiu a comunicação,

**Guilherme Malinski:** Entendi.

**Henrique Luiz Sousa:** né? e vai ter um determinado momento em que a auto vai querer chamar a política para validar o documento, para validar o resultado do fornecedor.

  
  

### 00:47:15

  

**Guilherme Malinski:** Tak.

**Henrique Luiz Sousa:** Auto chamou a gente, aí a gente nós eh essa validação da política também é assíncrona, né? Então o auto vai chamar, nós vamos ter um um evento que fala do resultado da política. Mas a a nossa dúvida é, tem um tempo limite para o para esse evento da do resultado da política para autoconsumir? ou sei lá, eu imagino que tenha, né? A esteira avança rápido,

**Guilherme Malinski:** Sim.

**Henrique Luiz Sousa:** mas quanto seria esse tempo? Quanto tempo alto poderia esperar pelo resultado da

**Guilherme Malinski:** É, aí eu aí eu só vou devolver com outra.

**Henrique Luiz Sousa:** política?

**Guilherme Malinski:** A gente sabe mais ou menos em média o tempo que demora da política retornar o

**Gustavo Akira Uekita:** Eh,

**Guilherme Malinski:** resultado.

**Gustavo Akira Uekita:** como a política não tá pronta e nem foi feita ainda, então a gente não tem nenhum tipo de métrica.

**Guilherme Malinski:** Documentoscopia,

**Gustavo Akira Uekita:** Aí sim,

**Guilherme Malinski:** a gente sabe como que é

**Henrique Luiz Sousa:** Yeah.

**Guilherme Malinski:** biometria.

**Gustavo Akira Uekita:** é que por ser uma política única de contrato, né,

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** a gente não tem esses tempos separados.

  
  

### 00:48:11

  

**Henrique Luiz Sousa:** Cara, mas a de contrato ela ela levava tipo 4 5 minutos,

**Guilherme Malinski:** Entendi.

**Henrique Luiz Sousa:** não é? Aí foi otimizada para ficar menos perto de um minuto,

**Gustavo Akira Uekita:** Sim,

**Henrique Luiz Sousa:** um negócio assim. Não é para ser muito demorado,

**Gustavo Akira Uekita:** é no máximo um minuto.

**Henrique Luiz Sousa:** né?

**Guilherme Malinski:** É, então

**Gustavo Akira Uekita:** Eh, hoje em dia no máximo é um minuto política de contrato,

**Guilherme Malinski:** é,

**Henrique Luiz Sousa:** Tá.

**Gustavo Akira Uekita:** pelo menos em benefício, que eles têm um timeout lá de no máximo um minuto e a execução é feita a partir

**Henrique Luiz Sousa:** Uhum. Tá.

**Guilherme Malinski:** tá. Se for uma política única,

**Gustavo Akira Uekita:** disso.

**Henrique Luiz Sousa:** Humum.

**Guilherme Malinski:** cara, deve ser menos tempo ainda, né? Eu acredito.

**Henrique Luiz Sousa:** Eh, tá.

**Guilherme Malinski:** É porque 3 minutos lá hoje,

**Gustavo Akira Uekita:** Sim.

**Henrique Luiz Sousa:** Eu acho que é assim.

**Guilherme Malinski:** eh, aí lembrando de alta, eu acho que é isso mesmo. E demora muito porque lá tem uma política que é enfocar que ela demora muito, cara.

  
  

### 00:48:47

  

**Guilherme Malinski:** Ela é muito ruim. E a Z API também elas são as dois, duas piores lá, elas demoram bastante tempo. Mas eu é uma pergunta boa, eu vou ver com a Tati lá. Eu tenho uma reunião mais tarde que eu marquei aqui de garantidor. Eu posso pôr na pauta para comentar sobre isso aqui também para perguntar

**Gustavo Akira Uekita:** Beleza.

**Henrique Luiz Sousa:** Boa.

**Guilherme Malinski:** esse tempo de espera aí.

**Henrique Luiz Sousa:** Eh, esse é um um tio, né, pra gente avançar, mas não é um impeditivo, né? A gente consegue deixar parametrizado começar com,

**Guilherme Malinski:** Certo?

**Henrique Luiz Sousa:** sei lá, 2 minutos enquanto desenvolve e a gente atualiza isso depois. Yeah.

**Guilherme Malinski:** 2 minutos pra gente esperar em tela para que dê um

**Gustavo Akira Uekita:** Não, não, não, não,

**Guilherme Malinski:** resultado,

**Gustavo Akira Uekita:** não. A gente só tá falando aqui,

**Luiz Morais:** 2 minutos para bater no execute policy,

**Gustavo Akira Uekita:** já saiu da experiência.

**Luiz Morais:** né? Para bater nesse handp aí,

**Henrique Luiz Sousa:** É,

**Guilherme Malinski:** tá?

**Henrique Luiz Sousa:** eh,

**Luiz Morais:** né?

  
  

### 00:49:31

  

**Guilherme Malinski:** Uma vez que demora 2 minutos pro resultado devolver. O que o qual que seria o comportamento? A gente só guarda e deixa pronto para consultar. É isso,

**Gustavo Akira Uekita:** Ah,

**Guilherme Malinski:** né?

**Gustavo Akira Uekita:** a questão é tipo assim, ã, se eles vão chamar política final e como eles vão e tipo assim, quanto tempo eles estão dispostos a esperar por pela resposta de truste da política?

**Guilherme Malinski:** Tá.

**Gustavo Akira Uekita:** Porque assim, eles já vão ter a resposta nossa do de do provedor. Eles já vão ter saído da tela de documentoscopia já faz um, já vai fazer um tempo,

**Guilherme Malinski:** Tá bom.

**Gustavo Akira Uekita:** provavelmente, mas aí é mais sobre o tempo de back end mesmo com o tempo de espera de política.

**Guilherme Malinski:** Tá.

**Gustavo Akira Uekita:** Pode ser que atrapalhe lá na frente aumentando o tempo de espera na última tela,

**Henrique Luiz Sousa:** que aconteceu.

**Gustavo Akira Uekita:** alguma coisa nesse

**Luiz Morais:** sendo ainda mais específico,

**Gustavo Akira Uekita:** sentido.

**Luiz Morais:** é em quanto tempo eles vão bater nesse end point execute policy e quanto tempo eles podem esperar pela por essa resposta. M.

**Gustavo Akira Uekita:** Sim. quando eh qual vai ser o eh quando eles vão bater em quando eles vão chamar política de documentos não estruturados, por exemplo, e quanto tempo eles estão dispostos a esperar por essa resposta de política.

  
  

### 00:50:38

  

**Henrique Luiz Sousa:** É, quanto tempo depois de pedir a política eles precisam da resposta?

**Gustavo Akira Uekita:** Exato. Eh, chamou a política. Quanto tempo eles precisam? Quanto tempo eles vão esperar pela pela resposta da política?

**Henrique Luiz Sousa:** É isso. É só um um mecanismo de segurança, Gui, que a gente vai implementar do nosso lado para, em caso de uma falha lá em Decisioning, né, que toda a resiliência deles tenha falhado, a gente alarmar que algo não tá normal do lado de lá, entendeu? Aí vai alarmar aqui pra gente investigar.

**Guilherme Malinski:** Entendi, entendi. Tá bom.

**Gustavo Akira Uekita:** É tipo,

**Henrique Luiz Sousa:** entendeu?

**Gustavo Akira Uekita:** é cenário catastrófico, deu tudo errado e a gente precisa investigar.

**Henrique Luiz Sousa:** Eh,

**Gustavo Akira Uekita:** É basicamente

**Henrique Luiz Sousa:** eh,

**Guilherme Malinski:** Tá

**Henrique Luiz Sousa:** eh, esse alarme é pra gente para a gente evitar que auto venha acionar a

**Guilherme Malinski:** bom.

**Henrique Luiz Sousa:** gente,

**Gustavo Akira Uekita:** isso.

**Henrique Luiz Sousa:** entendeu? Que ele eles abram um BOP lá e falam: "Ó, tenho 10 execuções da política aqui, 10 contratos travado porque parou lá na na no comprovante de renda, né?

  
  

### 00:51:40

  

**Guilherme Malinski:** Tá.

**Henrique Luiz Sousa:** Então, pra gente não deixar isso acontecer, a gente põe esse alarme e aí a gente precisa calibrar esse tempo pra gente atuar e verificar o que que tá

**Guilherme Malinski:** Entendi. Tá bom.

**Henrique Luiz Sousa:** acontecendo.

**Guilherme Malinski:** Eh, tá beleza. Eu vou ver lá com eles esse tempo de segurança aí, só pra gente poder passar para eles. Mas aí acho que até para alinhar,

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** se demorar até 3 minutos, para eles tranquilo, né? Como vai ter uma hubizar lá o status de todos os documentos, não tem problema, né? pro cliente vai ficar tudo informado ali se ele tá em análise ainda, se ele já foi aprovado,

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** se ele precisa refazer alguma coisa, né? Então, paraa experiência vai ser tudo bem, mas eu entendi o ponto,

**Henrique Luiz Sousa:** Boa.

**Guilherme Malinski:** tá? É mais pra gente poder criar um monitoramento ali em cima do tempo que tá demorando trazer um resultado, né?

**Henrique Luiz Sousa:** É

**Guilherme Malinski:** Eh, mas aí é que essa essa pergunta também ela vai ela vai

**Gustavo Akira Uekita:** Ja.

**Henrique Luiz Sousa:** isso.

  
  

### 00:52:33

  

**Guilherme Malinski:** ajudar a gente no momento que a gente construir a política também, né? Porque daí a gente vai saber o tempo que ela tá demorando em média para para executar e aí a gente vai ter uma noção do tempo que ela vai tá fora do padrão, né? Não sei se a perguntar para eles,

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** acho que eles vão devolver pra gente olhar para isso também, mas eu posso ver com a Tátila.

**Henrique Luiz Sousa:** Boa.

**Gustavo Akira Uekita:** Eh,

**Henrique Luiz Sousa:** E é legal que se a gente implementar um um esqueminha de outbox, aí a gente tem fácil tempo de execução de tempo de resposta do fornecedor, né?

**Luiz Morais:** é ótimo para isso e até é para consultar isso e até para outras consultas.

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** Fica bem fácil da gente consultar isso,

**Henrique Luiz Sousa:** Eh,

**Luiz Morais:** monitorar.

**Henrique Luiz Sousa:** acho que vale a gente depois bater um papo, uma agenda específica sobre isso, pra gente implementar o outbox para todos os fornecedores,

**Gustavo Akira Uekita:** Sì.

**Henrique Luiz Sousa:** não só para para decisioning,

**Gustavo Akira Uekita:** 10.

**Henrique Luiz Sousa:** tá?

**Gustavo Akira Uekita:** É, seria bom a gente colocar mais, principalmente biometria, documentoscopia, porque às vezes já chegou umas coisas bem estranha

  
  

### 00:53:32

  

**Henrique Luiz Sousa:** Eh,

**Gustavo Akira Uekita:** já.

**Henrique Luiz Sousa:** é um outro um outro papo que vale também a gente fala, pensar no nosso banco Postgre e de repente a gente até começar o outbox já no postgre ao invés

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** Boa.

**Gustavo Akira Uekita:** Tá bem.

**Henrique Luiz Sousa:** de de deixar

**Luiz Morais:** Tá boa.

**Henrique Luiz Sousa:** no Sim.

**Luiz Morais:** A gente pode ir criando as coisas novas já no post,

**Henrique Luiz Sousa:** Sim.

**Guilherme Malinski:** Cara,

**Luiz Morais:** principalmente eu que não precisa de relacionamento, como isso daí.

**Guilherme Malinski:** E aproveitando um pouco o que a gente tá comentando de tempos aqui,

**Henrique Luiz Sousa:** Boa.

**Guilherme Malinski:** o acho que é o o não sei se é o Cô, mas o o rapaz lá da Certa, ele ele, enquanto eles estão liberando o ambiente de produção pra gente poder fazer os testes lá em Prod do CR e do fluxo completo, eles já mandaram aqui o contrato da API para esse serviço aqui pra gente,

**Henrique Luiz Sousa:** M.

**Guilherme Malinski:** tá, de produção. Então, pra gente poder fazer aquele teste depois,

**Henrique Luiz Sousa:** Uh.

**Guilherme Malinski:** eu vou mandar ali no nosso grupo e aí eu vou avisando também quando eles liberarem os acessos paraa gente ir organizando quando que dá para fazer esse teste em produção, tá?

  
  

### 00:54:32

  

**Guilherme Malinski:** daquela massa de documentos aqui do nosso

**Henrique Luiz Sousa:** Beleza. Eh,

**Guilherme Malinski:** lado.

**Henrique Luiz Sousa:** eu t tava pensando em dependendo do momento em que eles liberarem, eu mesmo puxar para não parar o pessoal do do time para olhar isso aí,

**Guilherme Malinski:** Tranquilo, belezinha. Eu não sei,

**Henrique Luiz Sousa:** tá?

**Guilherme Malinski:** eu não sei o que que que é.

**Gustavo Akira Uekita:** M.

**Guilherme Malinski:** Nossa, desculpa cortar totalmente o ritmo da agenda,

**Henrique Luiz Sousa:** Hum.

**Guilherme Malinski:** mas o que que é o contrato aqui que ele mandou aqui?

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** Tipo, para que que serve isso?

**Henrique Luiz Sousa:** É o é o formato dos dados que a gente tem que eh que a gente prepara para fazer a chamada para eles, né? Então, a gente tem a PI deles, o contrato é o payload que a gente manda paraa

**Guilherme Malinski:** Então, tipo, por exemplo,

**Henrique Luiz Sousa:** PI.

**Guilherme Malinski:** eles esperam receber um CPF, uma, um, sei lá, uma data, um nome,

**Luiz Morais:** O formato do Jzon,

**Guilherme Malinski:** um arquivo.

**Henrique Luiz Sousa:** Isso é

**Luiz Morais:** assim falando numa linguagem mais alta,

**Guilherme Malinski:** Ah, tá legal.

  
  

### 00:55:19

  

**Luiz Morais:** é o formato do Jon que é trocado. M.

**Henrique Luiz Sousa:** é

**Guilherme Malinski:** Tá,

**Gustavo Akira Uekita:** У

**Guilherme Malinski:** tá bom, entendido. Mandei aqui no nosso canal lá e aí eu vou avisando quando ele liberar, tá? Tá testado ali.

**Henrique Luiz Sousa:** beleza. Maravilha.

**Guilherme Malinski:** Pronto.

**Henrique Luiz Sousa:** Eles liberaram homologação também ou não?

**Guilherme Malinski:** Homolog já tá liberado, tá?

**Henrique Luiz Sousa:** Tá liberado,

**Guilherme Malinski:** Mas já.

**Henrique Luiz Sousa:** cara. Você me passa.

**Guilherme Malinski:** Ô, aqui, você tem aí fácil do de homolog isso.

**Henrique Luiz Sousa:** Você tem?

**Gustavo Akira Uekita:** O quê?

**Henrique Luiz Sousa:** Ah, o Aquira tem. Beleza.

**Gustavo Akira Uekita:** A do J. Tenho,

**Henrique Luiz Sousa:** É.

**Gustavo Akira Uekita:** tem tem ver

**Henrique Luiz Sousa:** Tá bom. Depois me passa. Você já você já você chegou a testar já o o ambiente deles.

**Gustavo Akira Uekita:** já,

**Henrique Luiz Sousa:** Ah,

**Gustavo Akira Uekita:** já.

**Henrique Luiz Sousa:** depois passa para mim um o parte aí do que você fez.

  
  

### 00:55:53

  

**Gustavo Akira Uekita:** Eu

**Henrique Luiz Sousa:** Não sei como que foi. Você tem o já as credenciais, o cur, alguma coisa assim.

**Gustavo Akira Uekita:** vou passar o C, as credenciais que eu tenho. Eh, eh,

**Henrique Luiz Sousa:** Beleza.

**Gustavo Akira Uekita:** mas eu já testei o OCR, tanto tanto o OCR quanto documentoscopia de documentos que é o

**Henrique Luiz Sousa:** Hum.

**Gustavo Akira Uekita:** GF. Eu só não,

**Henrique Luiz Sousa:** Aham.

**Gustavo Akira Uekita:** eu só não testei documentoscopia manager

**Henrique Luiz Sousa:** Tá bom.

**Gustavo Akira Uekita:** mesmo.

**Henrique Luiz Sousa:** Não, eu vou, eu vou só no CR mesmo.

**Luiz Morais:** É rápido a CR.

**Henrique Luiz Sousa:** É,

**Gustavo Akira Uekita:** Uhum.

**Henrique Luiz Sousa:** beleza.

**Luiz Morais:** É rápido o CR del É rápido o ACR

**Guilherme Malinski:** Oi.

**Gustavo Akira Uekita:** Tá rápido.

**Henrique Luiz Sousa:** Beleza.

**Gustavo Akira Uekita:** É rápido.

**Guilherme Malinski:** É 23 segundos,

**Luiz Morais:** deles.

**Guilherme Malinski:** né? Acho que era isso,

**Gustavo Akira Uekita:** É,

**Guilherme Malinski:** né?

**Gustavo Akira Uekita:** já 20 e poucos segundos.

**Guilherme Malinski:** A mé aí uma dúvida,

  
  

### 00:56:34

  

**Gustavo Akira Uekita:** alguma coisa nesse sentido,

**Luiz Morais:** Segundos.

**Guilherme Malinski:** ô Henrique, só para morrer de certeza,

**Henrique Luiz Sousa:** Hum.

**Guilherme Malinski:** cara.

**Henrique Luiz Sousa:** É.

**Guilherme Malinski:** uma vez que a gente vai ter o resultado do fornecedor

**Gustavo Akira Uekita:** På

**Henrique Luiz Sousa:** Hum.

**Guilherme Malinski:** eh pela API, certo? A gente vai ter alguma coisa assim, né? Tipo aquele resultado que normalmente a gente não usa porque tem as regras de disco,

**Henrique Luiz Sousa:** Certo. Uhum.

**Guilherme Malinski:** né?

**Henrique Luiz Sousa:** Hum.

**Guilherme Malinski:** Se o OCR a gente consegue pegar ele independente da da política, de esperar o resultado da política.

**Henrique Luiz Sousa:** Sim. O resultado do CR retorna para nós.

**Gustavo Akira Uekita:** então,

**Guilherme Malinski:** Tá?

**Gustavo Akira Uekita:** Então, basicamente já vai est salvo em document

**Henrique Luiz Sousa:** É. É.

**Guilherme Malinski:** Tá.

**Henrique Luiz Sousa:** Aí o o script que eu quero fazer,

**Gustavo Akira Uekita:** Ч.

**Henrique Luiz Sousa:** eu quero coletar os tempos de resposta das chamadas que for fazer e os dados, né, que é para pro time de fraude validar o os dados que eles repassaram com o que a

**Guilherme Malinski:** Perfeito.

  
  

### 00:57:20

  

**Henrique Luiz Sousa:** PI realmente retornou.

**Guilherme Malinski:** Aí.

**Henrique Luiz Sousa:** Vamos ver se é isso aí.

**Luiz Morais:** Henrique vai fazer um benchmark.

**Guilherme Malinski:** Aí só.

**Gustavo Akira Uekita:** О.

**Luiz Morais:** Olha aí, cara. L daí

**Henrique Luiz Sousa:** Eu já fiz várias,

**Guilherme Malinski:** Opa.

**Henrique Luiz Sousa:** cara. Dark Bank, eu que eu fiz o benemark também. que eu que coletei os dados deles lá pro time de fraude validar,

**Guilherme Malinski:** Aí,

**Henrique Luiz Sousa:** que é o validador de Pix,

**Guilherme Malinski:** só para morrer de só para morrer de certeza,

**Henrique Luiz Sousa:** né?

**Guilherme Malinski:** eu conseguiria usar esse OCR que a gente consegue receber ele pelo end point para fazer algum alguma algum refluxo de regra de negócio. Então, por exemplo, o documento de renda, eu sei que ele consegue identificar o cargo daquele oleite. em autoequity,

**Gustavo Akira Uekita:** M.

**Henrique Luiz Sousa:** M.

**Guilherme Malinski:** a gente não aceita estagiário para poder fazer uma solicitação de crédito. Então, uma vez que eu entendo que no OCR veio que o cargo daquele comprovante de renda, ele é um estagiário, eu preciso mostrar uma tela para ele fazer o envio de um documento correto.

  
  

### 00:58:16

  

**Guilherme Malinski:** Eu consigo fazer isso sem esperar uma política?

**Luiz Morais:** Aí aí você vai ter que rodar o OCR antes da política, né?

**Henrique Luiz Sousa:** É, mas o OCR vai ser rodado antes, né? Ele vai executar durante a análise. Aí a gente coleta, recebe a resposta e salva no documento. Nesse momento já tá disponível. A política vai validar o resultado do fornecedor. O fornecedor falar: "Ah, é fraude ou não". Então a gente pode usar, se você usar ele antes da política, você pode estar usando um OCR fraudulento. Esse aqui é o

**Luiz Morais:** Mas com esse timeout do OCR, será que vai funcionar? Se a política for muito rápida? Tem alguma política abaixo desses 20 segundos?

**Henrique Luiz Sousa:** risco.

**Luiz Morais:** Hein? Vocês sabem?

**Gustavo Akira Uekita:** Ah, é que tipo assim o Sérg, se quando a gente for chamar a política O OCR já vai tá já vai tá

**Luiz Morais:** Já tem que estar aqui.

**Gustavo Akira Uekita:** salvo. É por causa que o quê? para a gente dar OK para passar paraa frente,

**Luiz Morais:** Ok.

**Gustavo Akira Uekita:** né, paraa política ser executado ou qualquer coisa, até o cliente ser mandado paraa frente, o erro tem que tá validado junto com a parte de de documento.

  
  

### 00:59:15

  

**Guilherme Malinski:** Так.

**Gustavo Akira Uekita:** Então,

**Luiz Morais:** Análise.

**Gustavo Akira Uekita:** basicamente o que não não é antes eh eh

**Luiz Morais:** Já vai fazer parte da análise? Não vai ser antes. Então vai aumentar bastante o nosso time out,

**Gustavo Akira Uekita:** pelo menos eh pelo menos o que eu entendi da OCR é o seguinte,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** ã a gente tem aquela tela lá de comprovante não aceito. Esse essa tela não vai ser executada por enquanto porque a gente não tem o CR pra gente ter certeza que aquele documento não é um documento de residência ou identidade pelo menos ou qualquer tipo de documento. É, quando a gente tiver o CR, a gente vai executar ele durante o finish, né,

**Luiz Morais:** Hum.

**Gustavo Akira Uekita:** lá do lado de trush paralelo,

**Luiz Morais:** Paralelo, né? Boa.

**Gustavo Akira Uekita:** pra gente ter certeza que aquele,

**Luiz Morais:** Enquanto tá fazendo análise no CERAS, etc., Tá rodando o OCR

**Gustavo Akira Uekita:** na verdade, antes mesmo de passar pra frente documento desculpa manager,

**Luiz Morais:** também.

**Gustavo Akira Uekita:** provavelmente vai ter que esperar o OCR pra gente ter certeza que aquele documento é um documento válido pra gente não gastar chamada. Pensa assim, ã, pode ser que é um documento autêntico, mas não é o o tipo de documento que a gente pediu.

  
  

### 01:00:16

  

**Gustavo Akira Uekita:** Pode ser que ele mandou muito comprovante de renda, mas a gente pediu de residência

**Luiz Morais:** Eu teria que esperar o ACR até para fazer análise,

**Gustavo Akira Uekita:** e

**Luiz Morais:** não será? análise de documentoscopia mesmo.

**Gustavo Akira Uekita:** de verify a Sim.

**Luiz Morais:** Se for o nosso timeout vai aumenta bastante. Ter que

**Gustavo Akira Uekita:** É

**Guilherme Malinski:** É, tem um ponto,

**Luiz Morais:** revivar.

**Guilherme Malinski:** a gente tem que pensar que vai ter um timer lá,

**Gustavo Akira Uekita:** que

**Guilherme Malinski:** que é o que a BU vai aceitar esperar. Se vi durante esse tempo, a gente dá um refluxo. Se não vim, ele segue a experiência normal.

**Gustavo Akira Uekita:** é beleza. A gente pode, a gente coloca um timer de, não sei, eu acho que 30 segundos,

**Guilherme Malinski:** É,

**Luiz Morais:** É,

**Gustavo Akira Uekita:** 20 segundos.

**Luiz Morais:** sendo

**Guilherme Malinski:** tem aquela tela lá hoje já já tem uma telinha lá de timer,

**Luiz Morais:** assim,

**Guilherme Malinski:** né, que acho que tá 10, 20 segundos, alguma coisa assim na no Figma da Érica lá. Aí a gente usa ela para isso.

  
  

### 01:01:01

  

**Gustavo Akira Uekita:** Aí a gente se passar desse tempo a gente marca como finish e espera restorno do

**Guilherme Malinski:** Isso.

**Luiz Morais:** boa.

**Gustavo Akira Uekita:** R.

**Luiz Morais:** Não, sendo assim combina

**Guilherme Malinski:** Isso.

**Gustavo Akira Uekita:** Mas é para isso que existe aquela tela de polemen, na verdade, a tela de pollem do Beleza. Isso aqui e ã aquela tela de polem da verdade é paraa espera do OCF na teoria, por causa que o processo de finished ele é automático.

**Henrique Luiz Sousa:** Так.

**Gustavo Akira Uekita:** Você mandou o documento, finish, já deu finished atualmente. Quando a gente colocar isso, ele vai continuar pend, vai ter o timer lá. Deu o timer, a gente coloca como finish. Caso não falou Henrique,

**Luiz Morais:** Valeu, Henrique.

**Henrique Luiz Sousa:** Valeu, gente. Eh,

**Gustavo Akira Uekita:** caso não.

**Henrique Luiz Sousa:** tem aquela ZP lá. Acho que vocês estão todos no invite. Acho que vale a gente acompanhar lá depois.

**Gustavo Akira Uekita:** Sim,

**Luiz Morais:** Sim,

**Henrique Luiz Sousa:** Falou, gente.

**Luiz Morais:** dá espiada.

**Gustavo Akira Uekita:** ele falou a gente verdade tem da ZUP.

  
  

### 01:01:52

  

**Luiz Morais:** Falou

**Gustavo Akira Uekita:** Mas só para fechar, é aquele aquele aquele negócio de loading, né? O polem vai servir para aquilo.

**Luiz Morais:** ele em tese tá esperando pelo OCR também, né? Dessa forma funciona, mas nem sempre o OCR vai pode chegar antes.

**Gustavo Akira Uekita:** Exato.

**Luiz Morais:** O o OCR demorar demais vai meio que deixa para lá,

**Gustavo Akira Uekita:** Deu eh de a gente vai colocar um timer.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** Deu time out, passa pra frente, deu,

**Luiz Morais:** Ah,

**Gustavo Akira Uekita:** faz finish it,

**Luiz Morais:** perfeito,

**Gustavo Akira Uekita:** a gente espera o CR. O CR voltou, a gente salva em document. Salvou em document.

**Luiz Morais:** perfeito.

**Gustavo Akira Uekita:** Aí temos outro problema que pode ser que o OCR demore muito. Aí se eles forem utilizar

**Luiz Morais:** É 20 segundos. Eu amarreio, cara.

**Gustavo Akira Uekita:** a

**Luiz Morais:** Um tem vários benchmarks aí de 200

**Gustavo Akira Uekita:** é barril,

**Luiz Morais:** mos.

**Gustavo Akira Uekita:** cara. Bem sincero, certa não é o melhor lugar de benchmark, pelo menos que eu testei.

  
  

### 01:02:44

  

**Gustavo Akira Uekita:** É que eu testei staging também, né? Eu tenho que dar esse torcer.

**Luiz Morais:** Esse esse esse 200 esses 20 segundos é de teste, não é de de P99.

**Gustavo Akira Uekita:** E não, não, isso daí não é de produção e nem e nem de P90.

**Luiz Morais:** 98

**Gustavo Akira Uekita:** Eu acho que tinha dado 20 pontos algumas segundos.

**Luiz Morais:** foi de teste, teste,

**Gustavo Akira Uekita:** É test stage,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** não tem muito o que fazer, né? Tem

**Luiz Morais:** Que produção seja mais,

**Gustavo Akira Uekita:** que

**Luiz Morais:** a tendência é produção talvez seja um pouco menor, mesmo que tenha concorrência, né?

**Gustavo Akira Uekita:** é porque os recursos vão ser mais fortes também, né?

**Luiz Morais:** Depende.

**Gustavo Akira Uekita:** Se for pensar. A Certa é uma empresa até que pequena, então a gente tem que eh o ambiente de stage pode ser que não seja tão forte.

**Luiz Morais:** É,

**Gustavo Akira Uekita:** Então eu tenho eu tenho esperanças que

**Luiz Morais:** esse tempo aí vai requerer atenção no tempo aí porque tá alto,

**Gustavo Akira Uekita:** diminui.

**Luiz Morais:** tomar tá bem acima do mercado.

  
  

### 01:03:36

  

**Luiz Morais:** Acho que eu compartilhei uns benchmarks para vocês, né?

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** V bem

**Gustavo Akira Uekita:** É que eles fazem um monte de verificação também.

**Luiz Morais:** abaixo.

**Gustavo Akira Uekita:** é que o pipeline ele é formado a partir de uma um objeto que a gente configura lá dentro de de dentro do da plataforma deles, né? A gente tem a plataforma da

**Luiz Morais:** justifica também, mas eu acho que a gente rodando esse paralelo,

**Gustavo Akira Uekita:** C.

**Luiz Morais:** eu acho que pode funcionar, porque o pole ele tá bem próximo do pol, mas na verdade o a gente teria que isso seria uma condição para análise, né? Pode analisar ou

**Gustavo Akira Uekita:** Ah, por pode assim,

**Luiz Morais:** não.

**Gustavo Akira Uekita:** é, é a grande questão.

**Luiz Morais:** Acho que só vai,

**Gustavo Akira Uekita:** Pra política vai ter que tá tudo pronto.

**Luiz Morais:** acho que só na hora a gente vai saber.

**Gustavo Akira Uekita:** Pra política no final vai ter que tá tudo pronto. Então,

**Luiz Morais:** Uhum.

**Gustavo Akira Uekita:** vai ter que ter o gatilho tanto da polí, vai ter que ter o gatilho de documentál e ou e vai ter que esperar o OCR, se for.

**Luiz Morais:** É, pra política.

  
  

### 01:04:33

  

**Luiz Morais:** Eu acho que esse tá esse tempo aí, essa latência, acho que tá razoável, porque a política é mais demorada, né? Enquanto isso,

**Gustavo Akira Uekita:** Se vocês vão passar pra frente.

**Luiz Morais:** eles vão fazer outras coisas lá. A gente pode até conversar um jeito que eles batem aqui, pede, a gente eh eh espera um pouquinho o OCE, espera 5 segundos para depois mandar a política. Tem como a gente até equalizar um pouco isso? Agora paraa análise é que esse tempo aí pode não ser bom, mas deixa eu ver, né?

**Gustavo Akira Uekita:** Dá,

**Luiz Morais:** Já tá contratado,

**Gustavo Akira Uekita:** dá para chamar,

**Luiz Morais:** já tá contratado aí o projeto.

**Gustavo Akira Uekita:** dá para chamar já.

**Luiz Morais:** O então não adianta nem discutir muito,

**Gustavo Akira Uekita:** Basicamente já.

**Luiz Morais:** nem especular muito. É melhor ir para para rollout.

**Gustavo Akira Uekita:** Então, eu já eu só aceitei, eu falei assim, gente, é ou ter ou é esse OCR ou é não saber o que que o cliente tá mandando.

**Luiz Morais:** É,

**Gustavo Akira Uekita:** Então,

**Luiz Morais:** é, não adianta nem discutir, nem conversar muito, senão vai parecer vai ser

  
  

### 01:05:30

  

**Gustavo Akira Uekita:** vai parecer vai parecer mais

**Luiz Morais:** ruim.

**Gustavo Akira Uekita:** vontade.

**Luiz Morais:** É, vamos pro rollout e a gente vê.

**Gustavo Akira Uekita:** Deixa eu ver.

**Luiz Morais:** Qualquer coisa a gente ajusta e se não der para usar a gente reporta eles trocarem, né?

**Gustavo Akira Uekita:** A gente qualquer coisa a gente faz um, a gente chama o CRD no durante algum momento mais oportuno.

**Luiz Morais:** Eu

**Gustavo Akira Uekita:** A gente não usa os dados de OEC na maioria dos casos. A gente só usa como um verificador, caso volte mais cedo.

**Luiz Morais:** coloco um timeout ali para poder, não um time out, mas um limite de tempo para poder chamar a análise. Por exemplo, se passou, vamos supor que é nosso timeout no pront da ingestão tá 15 segundos. E aí o o upload demorou quatro, aí o OCR demorou, seu OCR demorar 10, beleza? Ainda tá dentro. Aí a gente chama a análise depois, dependendo do tempo de análise. Agora se o OCR demorar demais, aí a gente ignora o OCR, chama a análise, aguarda o retorno da análise junto com o retorno do OCR para poder chamar a política. Pode fazer algo assim, né? Na hora a gente vê, acho que já que tá contratado, as situações, acho que não faz sentido nem a gente ficar discutindo em calcet pro laud mesmo.

**Gustavo Akira Uekita:** Sim. Aí, beleza, pessoal. Vou fazer essas essas modificações que a gente conversou. Eu vou conversar com a Aurére, vou tentar conversar com D. E terminando isso, eu volto com as volto com o Spike já pronto para todo mundo ver.

**Luiz Morais:** Valeu. Eu acho que ficou bom.

**Gustavo Akira Uekita:** Beleza?

**Luiz Morais:** Ficou aquele simples que funciona somente o necessário, mas eh tudo que é necessário. Acho que tá ótimo. Com essas confirmações aí, acho que preciso de ajuda.

**Gustavo Akira Uekita:** E daqui a pouquinho,

**Luiz Morais:** Valeu, pessoal.

**Gustavo Akira Uekita:** valeu, pessoal. Até mais.

**Luiz Morais:** Co?

**Gustavo Akira Uekita:** Ciao. Ciao.

  
  

### A transcrição foi encerrada após 01:07:16

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr