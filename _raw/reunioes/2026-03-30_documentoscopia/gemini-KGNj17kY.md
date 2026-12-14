# ð Observações  

 30 de mar. de 2026

## Documentoscopia

Convidados [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Gustavo Akira Uekita](mailto:gustavo.uekita@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com)

Anexos [Documentoscopia](https://www.google.com/calendar/event?eid=NjFjdWhrcjY5YzYybDZpdDNlcWdqbXA2YmogaGVucmlxdWUuc291c2FAY3JlZGl0YXMuY29t) 

Registros da reunião [Transcrição](?tab=t.2jutk6w905kd) 

  

### Resumo

Revisão detalhada da documentoscopia Manager e seus requisitos operacionais, com foco na orquestração de chamadas de API assíncronas via eventos Kafka.  
  
**Diferença Documentoscopia Manager/Digital**  
Decisão de utilizar apenas o serviço Documentoscopia Manager, mais seguro e com análise manual opcional, devido aos altos custos e baixa assertividade do serviço Digital. A documentoscopia Manager exige a utilização do flow 'autoacte act' (auto equity) para validação.  
  
**Orquestração da Chamada Manager**  
A documentoscopia Manager é assíncrona, exigindo que o backend escute um evento de sucesso da ingestão (Kafka) para disparar a chamada de API de validação no Serasa. O parâmetro run analysis deve ser false na chamada de ingestão para evitar custo duplicado com o serviço Digital.  
  
**Estrutura de Steps no Backend**  
Foi definida uma nova step validation no backend para a documentoscopia, que deve ocorrer após o upload do documento e deve ter status de erro mapeado. O tratamento de tentativas falhas de biometria e documentoscopia deve ser tratado no frontend como expired para não dar dicas a fraudadores.

### Detalhes

  - **Distinção entre Documentoscopia Manager e Digital**: A discussão inicial focou na diferença entre os serviços de documentoscopia, sendo o "Manager" um serviço mais avançado e seguro de validação de documentos, utilizado na Credit, que representa uma evolução em relação ao "Digital". O serviço "Manager" inclui análise por mesa manual em casos seccionais e é considerado a melhor opção, embora seja mais cara ([00:02:09](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.mlqhbdc44o5x)).
  - **Questões de Custo e Duplicidade no Serviço Digital**: Foi identificado que a documentoscopia "Digital" está gerando um custo elevado devido a problemas de duplicidade ([00:00:00](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.2464cp7zn88l)). O time de fraude não aprova mais a utilização da versão "Digital" devido à sua baixa assertividade, e há planos futuros para removê-la, deixando apenas a "Manager" ([00:03:17](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.js3l1nog4lyt)).
  - **Roadmap e Integração da Documentoscopia Manager**: O time de fraude prefere o uso do serviço "Manager", e está no roadmap do time trazer essa preferência para o componente ([00:03:17](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.js3l1nog4lyt)). Atualmente, o componente dispara o serviço "Digital", exigindo o desligamento desse disparo para que a "Manager" seja chamada ([00:04:10](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.3wvv5iaigqi1)).
  - **Necessidade de Flow e Auto Equity no Manager**: Para a utilização da documentoscopia "Manager", eles deverão utilizar o flow "autoacte act" (auto equity), indicando que o serviço "Manager" possui flow, diferentemente do serviço "Digital" ([00:00:00](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.2464cp7zn88l)).
  - **Discussão sobre a Obrigatoriedade do Flow na Ingestão**: Para a primeira parte do processo, que é a ingestão (componente), não é necessário passar o fluxo, apenas o produto. Para a segunda parte, que é a documentoscopia "Manager", eles precisam passar o produto e o fluxo, que seria o "autoequity" ([00:05:39](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.sob0vv7unfvw)).
  - **Processo de Chamadas Múltiplas de API para Documentoscopia**: O processo de documentoscopia pode envolver três chamadas separadas: uma para criar a intenção de ingestão, uma para o OCR (se necessário) e uma final para a documentoscopia em si, que envolve mandar os \*token IDs\* para análise no Trust ([00:05:39](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.sob0vv7unfvw)).
  - **Análise da Opcionalidade do OCR (Optical Character Recognition)**: O OCR é opcional e necessário apenas se houver a necessidade de extrair dados do documento para gravar e utilizar, como CPF e nome completo ([00:05:39](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.sob0vv7unfvw)). A esteira atual utiliza apenas o CPF e o nome completo para o contrato ([00:06:39](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.jm8p1625oor3)).
  - **Validação de Dados e Comparação com Informações do Burô**: O CPF é validado antes na esteira através de consulta a um burô, o que garante que o CPF informado bate com o da pessoa, e essa validação é feita pela BU. A atualização da ficha com dados extraídos do documento ocorre na esteira antiga usando o nome completo e o CPF ([00:06:39](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.jm8p1625oor3)).
  - **Momento da Chamada da Documentoscopia na Esteira (Sequência)**: A documentoscopia é realizada após a conclusão da ingestão, o que implica que a BU precisa orquestrar as chamadas sequenciais ([00:08:11](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.mez7jfdmolwa)). A premissa inicial de que a análise era automática após o upload do documento não se aplica à documentoscopia, diferentemente da biometria ([00:09:01](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.x458ty95uobn)).
  - **Necessidade de Eventos Assíncronos e Orquestração**: A documentoscopia "Manager" é assíncrona, exigindo que eles chamem o serviço e aguardem o retorno do Serasa para obter o evento de conclusão. Isso significa que o backend precisa ouvir um evento de sucesso da ingestão para disparar a próxima chamada de API, o que requer uma etapa de orquestração ([00:09:33](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.68z78fkyycoe)) ([00:27:18](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.5hw0rupc6gtd)).
  - **\*\*Parâmetro \`run analysis\` e Evitar Custo Duplicado\*\***: Na chamada de ingestão, eles precisam passar o parâmetro \`run analysis\` como \*false\*. Se o parâmetro for \*true\*, ele executa a documentoscopia "Digital" e, posteriormente, eles chamariam a "Manager", resultando na execução de duas documentoscopias e custo duplicado ([00:10:27](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.w3ze2mls4onm)).
  - **Uso do Resultado da Análise da Documentoscopia**: O resultado da documentoscopia "Manager", que chega via tópico (Kafka) ([00:10:27](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.w3ze2mls4onm)) ([00:37:23](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.t97xdi8nhkl8)), será consumido pela política de contrato para fins de análise e decisão, mas não para alterar a ficha com dados extraídos do OCR ([00:11:21](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.23jkq98a6y0l)).
  - **Estrutura de Chamadas para Documentoscopia**: O processo de documentoscopia exige três chamadas: uma para intenção de ingestão, uma para o OCR (opcional) e a terceira para a validação real (documentoscopia no Serasa) ([00:12:00](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.m8uc3ksyb3g7)).
  - **Definindo a Necessidade de Steps no Orquestrador**: Foi sugerido que a documentoscopia seja dividida em duas \*steps\* no orquestrador: uma de usuário (coleta/upload) e uma de backend (validação) ([00:13:47](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.oj8dcaj32imj)) ([00:40:19](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.u15icc6kvbge)). Isso é necessário porque a política de contrato não pode rodar antes da conclusão da análise ([00:14:28](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.e4antu3rcno1)).
  - **Separação de Responsabilidades (Ingestão vs. Análise)**: O componente não unifica a subida do documento com a análise, separando as responsabilidades, o que exige que a BU orquestre as chamadas para OCR e validação, dependendo de suas políticas ([00:14:28](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.e4antu3rcno1)).
  - **Diferença de Integração entre Digital e Manager**: A documentoscopia "Digital" está atrelada ao componente (disparada pelo \`run analysis\`), enquanto a "Manager" não está e precisa ser chamada separadamente após a ingestão para disparar a análise no Serasa ([00:16:14](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.oot3auchju9e)).
  - **Impacto da Substituição de Dados na Ficha (Person)**: A substituição de dados na estrutura \*person\* usando OCR de documentos do cliente é considerada aceitável, pois foi o cliente quem forneceu o documento ([00:19:09](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.cx9u3x86owit)). No entanto, substituir dados com base em informações de burô (como nome de casado) pode ser problemático e é desaconselhado ([00:24:46](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.c6zzep1kavbn)).
  - **Validação de Documento com CPF Diferente (Fraude/Erro)**: Se um documento for submetido com um CPF diferente do CPF da \*person\* para a qual a intenção foi criada, o Serasa fará essa validação ([00:20:02](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.htui5s8l7j6e)). O Serasa irá negar a análise da documentoscopia se o CPF informado não bater com o CPF presente no documento ([00:35:46](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.9voejc7mrnbs)).
  - **Função do OCR e Validação de Dados pelo Serasa**: O OCR extrai os dados, mas não os valida, podendo ter imprecisões ([00:30:30](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.2kvxzrwfkuzx)) ([00:32:18](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.2j3em9gct0k8)). A validação do Serasa (documentoscopia "Manager") verifica a autenticidade do documento e se o CPF no documento corresponde ao CPF da pessoa que está sendo analisada ([00:20:44](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.1zyg0ik7tnli)) ([00:35:46](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.9voejc7mrnbs)).
  - **Confiabilidade da Ingestão no Frontend (Sincronicidade)**: A conclusão do frontend e o evento de sucesso da ingestão no backend (Kafka) tendem a ocorrer no mesmo momento, pois o \*performance event\* só finaliza após o documento ser salvo ([00:41:46](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.mdlyc3em6wh5)). Para a ingestão, o \*callback\* do frontend pode ser considerado confiável, mas o backend precisa ouvir o evento para garantir a execução da próxima etapa ([00:44:35](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.sz8bos1pspuq)).
  - **Mecanismos de Recuperação de IDs de Documento**: Para acionar a validação do "Manager" (que exige o Doc ID), sendo que eles só têm o External ID (LAP), é possível recuperar o Doc ID pesquisando por meio do External ID, tanto no Trust quanto no Documents ([00:49:28](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.iu99k78meahg)).
  - **Configuração de Flow e Produto para Auto Equity**: Para a documentoscopia "Manager", o produto e o fluxo devem ser configurados como "autoequity". O fluxo para documentoscopia é "autorefi", e para biometria é "autoec" ([00:51:25](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.ivj1yvj5w8oc)).
  - **Orquestração da Biometria e a Espera do Usuário**: Diferentemente da documentoscopia, a biometria é totalmente automática e o usuário espera em tela pela análise. Uma vez que a captura é concluída, a biometria é feita e o evento é emitido ([00:53:52](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.50boo9o1o6kf)).
  - **Considerações Finais sobre a Criação de Steps (Biometria)**: Não é necessário criar um \*step\* adicional para biometria, pois o cliente aguarda o resultado em tela, o que minimiza a preocupação com o \*delay\* do processamento do evento pela \*Decision\*. No momento, eles seguirão sem \*step\* adicional, adicionando-o apenas se surgir um problema ([00:56:21](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.ukiwd2lv53en)) ([00:59:38](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.6au0mfdvz32j)).
  - **Validação de Política e Biometria**: A política atual de contrato já oferece uma segurança razoável ao validar informações e barrar processos se as fontes estiverem indisponíveis, o que pode ocorrer em casos de \*timeout\* ([00:58:41](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.zent5gdwuxqk)). No entanto, se a biometria não for concluída a tempo, o processo será descartado no motor de decisão. O Guilherme Malinski acredita que este cenário será um caso raro, dado o baixo índice de ocorrência demonstrado pela Tati ([00:59:38](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.6au0mfdvz32j)).
  - **\*\*Status da \*Step\* de Documentoscopia\*\***: Foi confirmada a definição da nova \*step\* para a ação de documentoscopia no \*backend\* como \`validation\`, que rodará após o \`upload\` do documento. O Renan Santos levantou a questão de que a \*step\* \`document upload\` precisa ter um status de erro mapeado, semelhante ao \`biometric collecting\`, que possui o erro mapeado, pois ambas as \*steps\* podem falhar devido a limites de tentativas ([01:00:21](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.txlttuaswdng)). O Marcelo Rodrigues (Marcelinho) concordou que a \`upload\` também deve ter um erro, pois qualquer dado está sujeito a isso, exceto o texto ([01:01:20](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.d4gsio84652f)).
  - **Tratamento de Erros de Tentativas (Documentoscopia e Biometria)**: O Renato Filippelli questionou como um erro após três tentativas de validação é tratado, e o Gustavo Akira Uekita explicou que, no microfrontend de ingestão de documentos, o status é de \`expired\` ([01:02:15](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.afczq3hbwj7c)). Para a biometria, o tratamento é diferente: o sistema atualmente a rejeita, status \`rejected\`, ao ultrapassar o limite de tentativas. Há planos futuros no Trusth para mudar isso para apenas \`expired\` ([01:04:03](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.u417upeogjeu)).
  - **\*\*Preocupações com Status de Erro no \*Front-end\*\*\***: O Marcelo Rodrigues (Marcelinho) expressou preocupação em usar o status \`rejected\` diretamente no \*front-end\* para a biometria, pois isso pode dar dicas a fraudadores, sugerindo que um status genérico de erro seria mais seguro para tratar ([01:04:03](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.u417upeogjeu)). O Renan Santos concordou que erros de tentativa, onde a pessoa não consegue completar o processo, devem ser tratados como erro, e não como fraude, pois a pessoa não sabe que se trata de uma falha ([01:05:14](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.e45jbvr3krdx)). O Renan Santos confirmou que o \*front-end\* receberá esses erros de cinco tentativas como \`expired\` da biometria ([01:05:52](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.loqiba8phj44)).
  - **Validação de Comprovante de Residência**: O Guilherme Malinski buscou esclarecimento sobre a necessidade de tabular o tipo específico de comprovante de residência (luz, água, gás, etc.) ao salvar nos documentos ([01:05:52](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.loqiba8phj44)). O Aurelio Saraiva confirmou que não é necessário classificar todos os tipos, pois existem inúmeros cenários no Brasil; basta informar que se trata de um comprovante de residência ([01:05:52](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.loqiba8phj44)). Essa simplificação é benéfica, especialmente porque o SDK da T-CED não permite \*upload\* de documentos não estruturados, mas se o tipo for informado (ex: renda) isso facilita o processo ([01:07:14](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.1e41c5a0m9bl)).
  - **Configuração de Expiração e Recriação de Intenção**: O Renan Santos questionou se seria possível definir um prazo de expiração de 30 dias para uma intenção. O Renato Filippelli expressou preocupação com essa decisão, pois o prazo de validade da proposta é definido pela análise de crédito, mas para alto refinanciamento é de 36 horas ([01:07:57](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.l9d80ncx5bvm)). A decisão é que se a biometria estiver inspirada no \*backend\*, o microfrontend não a disponibiliza e uma nova intenção é criada se o usuário entrar na esteira ([01:08:52](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.ikjuftpnu7ta)).
  - **Implementação Futura de Validação de Biometria**: O Vinicius Rodrigues sugeriu adicionar uma \*step\* de \`validation\` para a biometria, mas o Renato Filippelli e o Aurelio Saraiva concordaram que, por ora, a política já garante a segurança, embora possa haver um \*delay\*. O Aurelio Saraiva destacou que a política de biometria atualmente roda de forma autônoma e não está no processo ([01:08:52](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.ikjuftpnu7ta)). No futuro, haverá a necessidade de desacoplar isso para permitir que a BU escolha o momento de execução, integrando-o ao orquestrador ([01:10:01](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.k03avtcxw0uy)).
  - **Próximos Passos e Casos de Uso:**:  O Renan Santos resumiu que os próximos passos envolvem uma nova \*task\* para o Vinicius Rodrigues, tarefas para o Gustavo Akira Uekita para o fluxo e produto, e uma tarefa para o Marcelo Rodrigues (Marcelinho) para a criação no orquestrador ([01:10:01](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.k03avtcxw0uy)). O Marcelo Rodrigues (Marcelinho) compartilhou um caso de uso onde pessoas cadastram o CPF de outra (como o pai ou marido) e o próprio nome, o que complica o fluxo, e o Aurelio Saraiva comentou que isso se refere a empréstimos solicitados em nome de terceiros ([01:10:58](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.7uucqjtfoaaa)).
  - **\*\*Demonstração de Ferramenta de Visualização de \*Workflow\*\*\***: O Aurelio Saraiva demonstrou uma ferramenta de IA (\*Code Cork\*) que, ao receber o arquivo CSV da planilha de \*steps\* e dependências, criou uma representação visual organizada e interativa do \*workflow\* ([01:11:47](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.lnm29pz7d46v)). A ferramenta entendeu o contexto e a ordem de dependência, organizando os passos em paralelo e sequencialmente ([01:13:59](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.hg8nstj8sa8z)). O Renato Filippelli levantou a dúvida se o OTP é obrigatório antes da biometria, mas o Renan Santos e o Aurelio Saraiva esclareceram que ele faz parte do \*workflow\* definido pela BU, mas não é uma dependência obrigatória para a biometria ([01:14:44](https://docs.google.com/document/d/1SuFInQw-BfYGMQ18JkMYLhcYoWOD9t53jMXKGNj17kY/edit?ouid=108913238464406425154#heading=h.rovff9o8roy7)).

### Próximas etapas sugeridas

  - \[Guilherme Malinski\] Enviar Link PR: Enviar link do Pull Request para Renan Santos revisar e aprovar.
  - \[Guilherme Malinski\] Verificar Política Risco: Confirmar com equipe de risco a política de comparação de CPF e nome.
  - \[O grupo\] Atualizar Roadmap Componente: Incluir no roadmap a funcionalidade de trazer o parâmetro de escolha de documentoscopia para o componente.
  - \[Aurelio Saraiva\] Analisar Dependência Gravame: Realizar análise junto ao BSP para remover a dependência de utilizar o nome de Person para realizar o gravame.
  - \[Renan Santos\] Informar Equipe Biometria Atual: Comunicar a equipe responsável pela esteira atual de biometria sobre a necessidade de filtrar eventos por flow.
  - \[Gustavo Akira Uekita\] Criar Flow Autoec Equity: Desenvolver o flow autoec equity para documentoscopia e biometria conforme padronização.
  - \[Renan Santos\] Cadastrar Act Documentoscopia: Inserir a referência act no menu de documentoscopia.
  - \[Vinicius Rodrigues\] Quebrar Tarefa Doc ID: Dividir a tarefa de recuperação do ID do documento em, no mínimo, 2 tarefas menores.
  - \[Marcelo Rodrigues (Marcelinho)\] Criar Tarefa Orquestrador: Puxar tarefa adicional para desenvolver o orquestrador. Garantir mapeamento de erros e novos status discutidos.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=phKPdix2eFGT0Ym6FdbADxIYOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 30 de mar. de 2026

## Documentoscopia - Transcrição

### 00:00:00

   
**Renan Santos:** E aí,  
**Renato Filippelli:** Pessoal vai falar de manager. Não entendo o que que é documentoscopia manager.  
**Renan Santos:** o Henrique? Eu tava com ele numa sala agora,  
**Renato Filippelli:** M.  
**Renan Santos:** por isso que ele trouxe ponto aí. Também não tem dica. que é custo lá o o documentoscopia que não é o manager, eu já esqueci o nome dele, ele tá com uma duplicidade, tá gerando muito custo. Aí o manager não tá com esse problema, mas eu não tenho menor ideia qual que é a diferença. Quer ver? Vamos ver se eles já falaram sobre isso no Slack antes. Cadê? Vou com Vamos abrir o chatzinho. O Slack não pega automático a trad, ele pega só o canal.  
**Renato Filippelli:** Biometria do Não são os dois que tem flow, né? Só um dos  
**Renan Santos:** Ele falou que eu entendi que ele falou lá,  
**Renato Filippelli:** dois.  
**Renan Santos:** ó, se for utilizar documentocopia manager, deverão utilizar sim o flow autoacte act. Então esse manager tem flow, imagina que o outro não tem flow,  
**Renato Filippelli:** Ah,  
**Renan Santos:** né?  
**Renato Filippelli:** biometria não teria flow. É porque são dois serviços diferentes, né?  
   
 

### 00:02:09

   
**Renan Santos:** Ó lá, tem documentoscopia digital e manager. Documentoscopia manager é o serviço mais avançado e seguro de validação de documentos usado na Credit, que representa uma evolução. Para de escrever dada documentoscopia digital. Documentos é mais segura. inclui análise por mesa manual e casos seccionais. E aí, Gustav?  
**Guilherme Malinski:** Опа.  
**Renan Santos:** O Slackbat já tá me falando aqui que que é essa documentos que manager aí, cara. Falou que é melhor que a digital, tá certo? falou que é mais seguro. É isso mesmo. Posso confiar então na Iá?  
**Guilherme Malinski:** Pode maner é melhor.  
**Renan Santos:** Ah, mas a a Iá falou que a  
**Renato Filippelli:** E por por que a BU precisa dessa capacidade de saber qual que  
**Guilherme Malinski:** Eu  
**Renan Santos:** Iá aá falou que não precisa de flow aqui,  
**Renato Filippelli:** usa?  
**Renan Santos:** cara, do manager. Ah, mito, desculpa, ele tá falando do digital. Precisa de flow aí, Guilherme? Sei que tá acordando também com os cara aí.  
**Guilherme Malinski:** ainda não,  
**Renan Santos:** Fala aí.  
**Guilherme Malinski:** mas tô tô vou pegar logo em breve aí. No vi no vi breve em dades.  
   
 

### 00:03:17

   
**Renan Santos:** Quando quando sair teu PR lá, me manda o link também que eu quero  
**Guilherme Malinski:** Vou mandar para você dar uma revisada  
**Renan Santos:** aprovar.  
**Guilherme Malinski:** crítica. Mas o parâmetro quem passa é a BU porque consignado usa lá também. Aí eles usam a digital, acho só eles usam a mais simplesinha lá. Não me engano. É isso, né, Henrique? O signado é digital, né?  
**Henrique Luiz Sousa:** Oi.  
**Guilherme Malinski:** que uso de documentoscopia melhor,  
**Henrique Luiz Sousa:** É isso mesmo.  
**Renan Santos:** E a manager é melhor, então, mas ela é mais cara.  
**Guilherme Malinski:** é mais caro isso.  
**Henrique Luiz Sousa:** É,  
**Renan Santos:** E a gente escolhe qual  
**Henrique Luiz Sousa:** é o time não, o time de fraude não tá quer eh,  
**Renan Santos:** usa  
**Henrique Luiz Sousa:** não aprova mais a utilização da digital porque a assertividade dela é baixa e eles no futuro pretendem tirar a digital e deixar só a  
**Renan Santos:** então tá resolvido. Não, já decidimos que vai ser  
**Henrique Luiz Sousa:** manager.  
**Renan Santos:** menos.  
**Renato Filippelli:** Mas isso não deveria ser um parâmetro da do componente.  
**Henrique Luiz Sousa:** Eh,  
**Gustavo Akira Uekita:** É  
**Henrique Luiz Sousa:** tá no nosso roadmap e trazer pro componente isso,  
   
 

### 00:04:10

   
**Gustavo Akira Uekita:** sim.  
**Henrique Luiz Sousa:** mas é que como quando a gente entregou a a manager, ela não tava vinculada a esse componente. Então, a gente, o componente dispara digital e aí a gente tem que desligar esse disparo e a gente chama a manager, né? E aí na chamada da manager, a manager já tem as referências do documento e ela recupera esse documento em document, entendeu? E aí tem um detalhe que eu que eu chamei vocês aqui que é com relação ao OCR, né? Eh, eh, até rolou uma trads vendo, né, se vai precisar nessa primeira versão ter o ACR do documento ou não, mas eh o time de fraude acho que eles vão encher o saco com relação a isso que eles eles vão vão pedir para ter, porque o OCR alimenta o driver depois lá no crivo. Então, talvez na V1, OK, mas vale manter no radar a inclusão. E aí a gente tá entregando o, tá atualizando o end point que de trust que executa o OCR para que ele salve o resultado também lá em documents já da análise da execução.  
**Renan Santos:** Вот  
**Renato Filippelli:** Vamos por partes,  
**Gustavo Akira Uekita:** Beleza.  
**Henrique Luiz Sousa:** Vamos lá.  
**Renato Filippelli:** então para documentoscopia a gente precisa passar o flow.  
   
 

### 00:05:39

   
**Renato Filippelli:** É  
**Gustavo Akira Uekita:** Para o que que acontece pra primeira parte que é a ingestão,  
**Renato Filippelli:** isso.  
**Gustavo Akira Uekita:** que é o componente, vocês não precisam passar o fluxo, só o produto. Pra segunda parte, que é a documentoscopia manager, vocês precisam passar o produto e o fluxo, que seria autoe equity,  
**Renato Filippelli:** Que que é documentoscopia?  
**Gustavo Akira Uekita:** autoequity.  
**Renato Filippelli:** É melhor,  
**Gustavo Akira Uekita:** Isso sim,  
**Renato Filippelli:** a gente vai ter que chamar duas vezes a PI.  
**Gustavo Akira Uekita:** seria um, na verdade, se for contar o OCR também são três chamados separados, seria a parte de a primeira para você criar a intenção de ingestão, certo? E utilizar o componente.  
**Renato Filippelli:** Sim.  
**Gustavo Akira Uekita:** Terminando a parte de ingestão, você vai pra parte documentoscopia, pra OCR, né? no caso, para vocês pegarem os dados de CR e salvar. Aí vocês chamariam o Trust. Depois disso, vocês teriam a parte final que é de documentoscopia mesmo, que vocês mandariam os toque ids para trust de novo para fazer a análise.  
**Renan Santos:** Tá? Eh, OCR é, entendi que é opcional.  
   
 

### 00:06:39

   
**Renan Santos:** Se eu quero pegar os dados que tava naquele documento e gravar em algum lugar, usar esses dados para alguma coisa, eu preciso desse CF, certo?  
**Gustavo Akira Uekita:** Sim.  
**Renan Santos:** Então esse não é obrigatório, a não ser que eu precise dos dados do documento, que é o que a gente tinha falado lá,  
**Gustavo Akira Uekita:** Exato.  
**Renan Santos:** Renato, de talvez guardar esses dados aqui. Falou que era a gente usa só CPF no na atual.  
**Guilherme Malinski:** Só CPF,  
**Renan Santos:** A atual é CPF e nome, né? Você  
**Guilherme Malinski:** isso. E o nome completo que é importante pro contrato.  
**Renan Santos:** falou  
**Guilherme Malinski:** É isso aí. E aí eu mandei mensagem já tá para Fim OPS e mas tô esperando a mensagem  
**Renan Santos:** e a e a gente atualiza a ficha com esses dados.  
**Guilherme Malinski:** também.  
**Vinicius Rodrigues:** M.  
**Guilherme Malinski:** Isso hoje na na esteira antiga o nome completo e o CPF.  
**Renan Santos:** Mas se o CPF do cara tá errado e vem um CPF diferente no documento, a gente não atualiza. Tem uma  
**Guilherme Malinski:** Não, porque a gente puxa o CPF de outro outra outro birô lá.  
**Renan Santos:** validação.  
**Guilherme Malinski:** A gente confirma, né, se o CPF bate com a pessoa mesmo e confirma ele na  
   
 

### 00:07:27

   
**Renan Santos:** Tem essa validação.  
**Guilherme Malinski:** esteira.  
**Renan Santos:** Então essa validação é a BU que faz hoje  
**Vinicius Rodrigues:** Так.  
**Guilherme Malinski:** O GBU pelo Birô. Isso.  
**Renan Santos:** pelo birô que você diz.  
**Guilherme Malinski:** A gente manda o CPF,  
**Renan Santos:** É lá na na de contrato já.  
**Guilherme Malinski:** eu acho que antes falda já, tá? Porque o cara tem que informar o CPF lá em Acquisition, né?  
**Renan Santos:** Isso de forma CPF no começo da esteira.  
**Guilherme Malinski:** E aí já ele informa o nome também na esteira.  
**Renan Santos:** O nome também, nome completo.  
**Guilherme Malinski:** E aí, se eu não me engano, tem uma alguma política ali.  
**Renan Santos:** M.  
**Guilherme Malinski:** Aí posso ver com a galera de risco depois se eu tenho reunião daqui a pouco. Eh, eles meio que comparam, né?  
**Henrique Luiz Sousa:** Ah.  
**Guilherme Malinski:** Se o CPF tá tá batendo com o mesmo nome que a pessoa informou no leador e rodam outros birus lá e aí confirma, sabe? Tanto que o CPF é a coisa que a galera não mexe lá, fica travada na ficha,  
**Vinicius Rodrigues:** Amen.  
**Renan Santos:** é que não deveria,  
**Guilherme Malinski:** né?  
**Renan Santos:** não deveria mudar o CPF mesmo, né?  
   
 

### 00:08:11

   
**Renan Santos:** Se vier incorreto, tem que cancelar,  
**Guilherme Malinski:** Isso aí barra antes,  
**Renan Santos:** pedir documento.  
**Guilherme Malinski:** sabe? Eu acho que nem chega lá na no comercial com você ferrado.  
**Renan Santos:** É, eh, CR. E aí o último que vocês falaram que é a documentoscopia de fato, isso isso roda hoje na esteira atual lá na política de  
**Gustavo Akira Uekita:** Isso. É,  
**Renan Santos:** contrato,  
**Gustavo Akira Uekita:** não é o hoje em alto, é hoje em alto normalmente o que que acontece? Eles fazem gestão, né?  
**Renan Santos:** certo?  
**Gustavo Akira Uekita:** Eles eles fazem o CR depois e depois por fim eles chamam trust também. Então é tudo a BU que faz.  
**Renan Santos:** Não, beleza. A BU eu entendi o queria saber em que momento a BU chama para ver se a gente tem que ter uma etapa intermediária ou não aqui na nossa estrutura. Se essa  
**Renato Filippelli:** Tem que ter três.  
**Guilherme Malinski:** É no  
**Renato Filippelli:** Eu tô  
**Henrique Luiz Sousa:** A,  
**Renan Santos:** terceira.  
**Henrique Luiz Sousa:** após a conclusão da da ingestão,  
**Renato Filippelli:** entendendo.  
**Gustavo Akira Uekita:** A inestão.  
**Henrique Luiz Sousa:** vocês já poderiam chamar.  
   
 

### 00:09:01

   
**Gustavo Akira Uekita:** Sim.  
**Renato Filippelli:** É que a gente não tá escutando nada de back end aqui.  
**Renan Santos:** Então,  
**Vinicius Rodrigues:** M.  
**Henrique Luiz Sousa:** Ah,  
**Renato Filippelli:** A nossa premissa era não escutar nada,  
**Henrique Luiz Sousa:** tá.  
**Renan Santos:** a gente achou que era automático,  
**Renato Filippelli:** sabe?  
**Renan Santos:** cara. Uma vez que eu subia o documento, automaticamente já dava sequência na  
**Vinicius Rodrigues:** Ja.  
**Renan Santos:** análise.  
**Henrique Luiz Sousa:** Entendi.  
**Gustavo Akira Uekita:** Entendi.  
**Renan Santos:** Então não é nem e biometria é a mesma coisa também, não é automático.  
**Gustavo Akira Uekita:** Não, biometria  
**Renan Santos:** Beleza?  
**Henrique Luiz Sousa:** Ja.  
**Renan Santos:** Biometria. Então a gente tá certo.  
**Gustavo Akira Uekita:** automático.  
**Renan Santos:** Documentoscopia.  
**Henrique Luiz Sousa:** Ja.  
**Renan Santos:** Eu teria que ter uma etapa de orquestrador,  
**Guilherme Malinski:** duas,  
**Renan Santos:** talvez não é, não teria que ter uma mais, né?  
**Guilherme Malinski:** né?  
**Renan Santos:** Tem que ter uma de usuário que é gestão que daí a de usuário,  
**Gustavo Akira Uekita:** Uhum.  
**Renan Santos:** na verdade é mais na prática seria mais a gente discutiu ali, mas enfim, tem gestão que não é necessaramente necessariamente uma etapa, mas que ela roda nessa etapa de usuário.  
   
 

### 00:09:33

   
**Henrique Luiz Sousa:** Угуm.  
**Renan Santos:** Usuário sobe o documento, subiu o documento, finalizou essa etapa front, fronte da sequência. Só que no backend a gente teria que ter uma etapa adicional que vem depois dessa como pending daí, né? Aí essa pending a gente faria talvez para simplificar agora,  
**Gustavo Akira Uekita:** Uhum.  
**Renan Santos:** Renato, faria sem etapa, cara. faz, é que daí imagina que tem um um evento quando termina a gestão,  
**Gustavo Akira Uekita:** Sim,  
**Renan Santos:** evento  
**Gustavo Akira Uekita:** tem um evento de terminalização,  
**Renan Santos:** capa,  
**Gustavo Akira Uekita:** finalização de ingestão, tem de finalização de documentoscopia manager  
**Renan Santos:** pô.  
**Gustavo Akira Uekita:** também.  
**Henrique Luiz Sousa:** É, e a documentoscopia manager,  
**Renan Santos:** Aí na prática eu tenho aqui,  
**Henrique Luiz Sousa:** ela é assíncrona, né? Então você vai chamar e a gente aguarda o retorno do Serasa para dar o evento também de  
**Gustavo Akira Uekita:** M.  
**Renan Santos:** tá?  
**Henrique Luiz Sousa:** conclusão.  
**Vinicius Rodrigues:** A, aí eu entendi que na primeira,  
**Guilherme Malinski:** E escrevendo.  
**Vinicius Rodrigues:** desculpa,  
**Guilherme Malinski:** Pode falar.  
**Vinicius Rodrigues:** alguém falou aí ver se entendi bem.  
   
 

### 00:10:27

   
**Guilherme Malinski:** Fala aí.  
**Vinicius Rodrigues:** Na primeira chamada da intenção não precisa passar o flow. Na segunda que é feita para pro manage aí precisa identificar esse flow.  
**Gustavo Akira Uekita:** Isso,  
**Vinicius Rodrigues:** E o flow também vai ser auto equity, tá?  
**Gustavo Akira Uekita:** isso,  
**Henrique Luiz Sousa:** E na,  
**Renato Filippelli:** M.  
**Vinicius Rodrigues:** E aí com desculpa te falar.  
**Henrique Luiz Sousa:** eh, na ingestão precisa eh passar false naquele run análisis lá que eu que eu te  
**Gustavo Akira Uekita:** isso.  
**Vinicius Rodrigues:** Beleza.  
**Henrique Luiz Sousa:** passei.  
**Vinicius Rodrigues:** Aí você como é que você comentou que você pode gerar um curso duplicado ali? É da no  
**Gustavo Akira Uekita:** É, se você faz o tru  
**Henrique Luiz Sousa:** É porque ele é o true,  
**Vinicius Rodrigues:** serasa.  
**Henrique Luiz Sousa:** ele ele executa a documentoscopia digital e aí a gente quer executar a manager depois, né? Então ele acaba executando as duas documentoscopias.  
**Vinicius Rodrigues:** Entendi. Eu só agora um ponto que eu fiquei curioso. Então, beleza. É, a gente e a gente dispara o manage, mais tarde chega o resultado dessa análise via tópico, né? Acredito que seja um viópico exclusivo de de trust.  
**Gustavo Akira Uekita:** Isso.  
   
 

### 00:11:21

   
**Vinicius Rodrigues:** Que que que auto faz com esse resultado? Alguém sabe responder?  
**Guilherme Malinski:** Como que é?  
**Vinicius Rodrigues:** O que que a gente faz com esse resultado da análise?  
**Guilherme Malinski:** Vin  
**Vinicius Rodrigues:** da documentoscopia. Ah,  
**Marcelo Rodrigues (Marcelinho):** política de contrato analisa,  
**Vinicius Rodrigues:** é o que você comentou,  
**Guilherme Malinski:** daí.  
**Vinicius Rodrigues:** né? Alterar a ficha.  
**Marcelo Rodrigues (Marcelinho):** né?  
**Vinicius Rodrigues:** Basicamente seria isso com o nome e o CPF.  
**Renan Santos:** Então, esse esse esse é o do CR, Vin. Esse é quando eu peço o CR que mexe na ficha.  
**Vinicius Rodrigues:** Ah, boa.  
**Renan Santos:** O resultado da mentoscopia ele vai ser usado na análise de na política de contrato, da imagina. A minha dúvida é se a política de contrato chamava ou não,  
**Guilherme Malinski:** Isso.  
**Vinicius Rodrigues:** Entendi.  
**Renan Santos:** né? Mas ela só consulta o resultado que tem que ser chamada.  
**Guilherme Malinski:** Só consulta o  
**Renan Santos:** Boa.  
**Vinicius Rodrigues:** Ah,  
**Renan Santos:** Chame o Marcelinho.  
**Vinicius Rodrigues:** mas hoje hoje hoje essa integração automática,  
**Guilherme Malinski:** resultado.  
**Vinicius Rodrigues:** então, né?  
**Renan Santos:** Oh.  
**Vinicius Rodrigues:** A política de contrato automaticamente consulta.  
   
 

### 00:12:00

   
**Vinicius Rodrigues:** Ah, tão ótimo. Então, a gente não precisa consumir o resultado.  
**Guilherme Malinski:** É, não. A,  
**Vinicius Rodrigues:** É,  
**Guilherme Malinski:** acho que antes, né, de consultar, vai ter as três, quase as três chamadas aí que que o pessoal comentou, né? Uma para ingestão,  
**Vinicius Rodrigues:** tá perfeito.  
**Guilherme Malinski:** vai ter uma para chamar OCR e a outra para chamar validação, certo? São essas três aí, certo? Chamar validação lá na Cerasa.  
**Henrique Luiz Sousa:** Isso  
**Guilherme Malinski:** Depois que a depois que a gente chama a validação na CERAS,  
**Henrique Luiz Sousa:** é  
**Guilherme Malinski:** o resultado já cai lá. Aí com o time de decision,  
**Renan Santos:** Isso.  
**Guilherme Malinski:** já cai o resultado para eles, eles sobem na política de contrato, que é o que a gente tem hoje, e aí vai ser transparente lá, tá?  
**Henrique Luiz Sousa:** a política de contrato não executa o OCR.  
**Guilherme Malinski:** Se isso.  
**Henrique Luiz Sousa:** Ela só consome as informações. A gente quando entende que precisa do OCR, a gente executa dentro do hoje dentro do do produto, né,  
**Renan Santos:** Boa.  
**Henrique Luiz Sousa:** nas chamadas.  
**Renan Santos:** É, eu ia comentar, eu chamei o Marcelinho também para falar um pouquinho da parte do orquestrador, então, né, que entra, só para dar um resumo.  
   
 

### 00:12:54

   
**Renan Santos:** Você já pegou, Marcelinho, o que que é? A gente tava entendendo que biometria e documentoscopia, eles eram automáticos, né? A gente faz a intenção e daí uma vez que o componente tá rodando, o resto vai tudo sozinho. Pra biometria é assim, pra documentoscopia não. Documentoscopia a gente tem três três end points, vamos dizer assim, né? Três chamadas que a gente tem que fazer. A primeira de intenção, a segunda, uma vez que a intenção foi finalizada, eh, uma vez que o documento foi, subiram o documento e foi finalizado lá, a gente tem a opção de buscar dados de OCR. Aí esse opcional depende se a gente vai fazer essa validação ou não. Na atual, imagino que seja feito também, é importante. E a terceira, a gente tem que chamar também para documentoscopia, para fazer de fato a documentoscopia, que é o que vai no Serasa. Então, seriam três etapas, vamos dizer, né? se for pensar em orquestrador, a grosso modo ali, eh, aí eu te chamei mais para tirar essa dúvida. Eu tava, eu já tava sugerindo aqui nem passar pro orquestrador, tá, para  
**Marcelo Rodrigues (Marcelinho):** Eu acho que deu certo não passar pelo orquestrador,  
   
 

### 00:13:47

   
**Renan Santos:** agilizar.  
**Marcelo Rodrigues (Marcelinho):** porque a tarefa em si é coletar a biometria. Aí como você vai  
**Renan Santos:** Então,  
**Renato Filippelli:** Então,  
**Marcelo Rodrigues (Marcelinho):** coletar  
**Renato Filippelli:** mas esa pera,  
**Renan Santos:** mas a só que a coletar biometria é do do usuário,  
**Renato Filippelli:** eh,  
**Renan Santos:** né? Aí ela conclui antes.  
**Renato Filippelli:** a gente  
**Marcelo Rodrigues (Marcelinho):** isso,  
**Renato Filippelli:** tem,  
**Vinicius Rodrigues:** muitas copias agora no caso,  
**Marcelo Rodrigues (Marcelinho):** desculpa.  
**Vinicius Rodrigues:** né?  
**Marcelo Rodrigues (Marcelinho):** Documentoscopia. É, falei  
**Renato Filippelli:** a gente precisa ter alguém dizendo pra gente acionar os fluxos,  
**Marcelo Rodrigues (Marcelinho):** errado.  
**Renato Filippelli:** né? Hoje tá no orquestrador isso. Se completar a doometoscopia, obrigatoriamente a gente ter que criar esse step pro back end conseguir se chamar e chamar uma nova PI. Acho que vai ter que partir por esse caminho.  
**Marcelo Rodrigues (Marcelinho):** Você fala daquela aquele ponto de segregação da coleta, da análise, né?  
**Renato Filippelli:** É,  
**Marcelo Rodrigues (Marcelinho):** Coleta uma coisa,  
**Renato Filippelli:** tem  
   
 

### 00:14:28

   
**Marcelo Rodrigues (Marcelinho):** análise é outra.  
**Vinicius Rodrigues:** M.  
**Marcelo Rodrigues (Marcelinho):** É, aí sim,  
**Renato Filippelli:** isso.  
**Marcelo Rodrigues (Marcelinho):** nesse caso acho que sim, porque a gente não pode chamar política de contrato antes de ter essa análise, senão ele vai ou dar erro ou vai negar, né?  
**Renato Filippelli:** E às vezes pode dar erro nisso e não tem nem dado para seguir,  
**Marcelo Rodrigues (Marcelinho):** Depende da regra que tá lá dentro.  
**Renato Filippelli:** né?  
**Marcelo Rodrigues (Marcelinho):** Isso. Exato. É, nesse caso, sim. Aí eu acho que faz sentido ter ali no orquestrador essa questão de validação, né? É que é meio esquisito porque se você parar para pensar, né? É a documentoscopia, se você tá pedindo é porque você quer, né? Esse documento com essa validação já é meio esquisito falar que tá separado, né?  
**Renato Filippelli:** É que uma coisa é subir e outra coisa é analisar, pelo que eu entendi, entendeu? Não é não tá no componente não tá unificado.  
**Marcelo Rodrigues (Marcelinho):** Ah, entendi. M.  
**Renato Filippelli:** Eles separaram irresponsabilidades ali.  
   
 

### 00:15:15

   
**Renato Filippelli:** E aí depende da BU se quer executar o OCR ou se quer executar alguma validação de dados que alguma política. Me corrige se eu tiver falando besteira aí, pessoal.  
**Aurelio Saraiva:** Hoje tá,  
**Marcelo Rodrigues (Marcelinho):** Entendi.  
**Aurelio Saraiva:** hoje tá acoplado não, hoje tá separado.  
**Marcelo Rodrigues (Marcelinho):** parado.  
**Renato Filippelli:** Hoje tá separado e a gente a gente não tinha desenhado essas etapas  
**Aurelio Saraiva:** Tá beleza.  
**Renato Filippelli:** adicionais. A gente precisa trazer pro orquestrador para conseguir chamar a essas execuções do lado do dia de  
**Aurelio Saraiva:** Mas a gente consegue executar eh executar a política de fora.  
**Renato Filippelli:** autoe.  
**Aurelio Saraiva:** Hoje não consegue nada faz isso.  
**Renato Filippelli:** Como assim? O consignado só chama documentoscopia.  
**Aurelio Saraiva:** Só chut.  
**Renato Filippelli:** Não tem mais nenhuma chamada para trust ali referente a  
**Aurelio Saraiva:** Mas e a Mas e a E a validação?  
**Renato Filippelli:** documento.  
**Aurelio Saraiva:** Quem chama?  
**Henrique Luiz Sousa:** no consignado.  
**Renato Filippelli:** Provavelmente a política já tá já tá chamando alguma coisa ali por trás. Aí eu não sei dizer tecnicamente,  
**Henrique Luiz Sousa:** Eh,  
**Renato Filippelli:** mas a gente não chama nada de documentoscopia.  
   
 

### 00:16:14

   
**Renato Filippelli:** A gente só faz a intenção de documentoscopia e chama política e não sei se a política faz  
**Vinicius Rodrigues:** M.  
**Renato Filippelli:** alguma coisa.  
**Aurelio Saraiva:** Então, mas aí a  
**Henrique Luiz Sousa:** política só analisa o resultado, né? é que no consignado,  
**Aurelio Saraiva:** No.  
**Henrique Luiz Sousa:** a documentoscopia digital, ela está atrelada ao componente. Então, quando você faz a ingestão, você passa o parâmetro run análises que dispara a documentoscopia digital lá no process.  
**Guilherme Malinski:** E não tem a CR também,  
**Henrique Luiz Sousa:** A, e tem OCR também, é uma das etapas do run análisis.  
**Guilherme Malinski:** né?  
**Henrique Luiz Sousa:** A documentoscopia manager, ela não foi eh integrada ao componente, então a gente utiliza ela utiliza o componente de ingestão para subir em documents e depois a gente precisa chamado a API de documentoscopia manager para disparar a análise lá no CERASA. Ah, após a conclusão aí o resultado desse Junin já escuta. Ah, tem uma política que olha para esse resultado, que lida com isso, beleza, né? a a política sabe lidar lá, né? Aliás, pro fluxo novo talvez precise de uma outra política, mas eh o ponto é que essa manager precisa ser executada também  
   
 

### 00:17:24

   
**Marcelo Rodrigues (Marcelinho):** M.  
**Henrique Luiz Sousa:** dentro do orquestrador em alguma parte, né? Alguém precisa  
**Aurelio Saraiva:** Tá. Eh,  
**Henrique Luiz Sousa:** chamar.  
**Aurelio Saraiva:** eu acho que é até até melhor isso, né? Menos um problema, porque a gente tava até discutindo em outra em outra tradí,  
**Marcelo Rodrigues (Marcelinho):** N  
**Aurelio Saraiva:** né? como é que a gente desacopula mais os componentes de plataforma, né, para eles não executarem políticas no momento da coleta, né? Uma coisa é chamar a coleta, outra coisa executar eh a política, né? É, é estranho, né? Eu não querer validar,  
**Henrique Luiz Sousa:** Угуm.  
**Aurelio Saraiva:** mas eu poderia postergar isso aí para rodar em background e deixar o cliente seguir, por exemplo, em outras etapas, né? Eh, e dar o resultado depois, tá? Então, se me parece já tá para mim já tá OK, já só não tava considerando ali a essa etapa. Para mim tava todo amarrado ali nesse ponto, né? Assim como biometria,  
**Renato Filippelli:** É,  
**Renan Santos:** Não,  
   
 

### 00:18:13

   
**Aurelio Saraiva:** né?  
**Renato Filippelli:** acho que é só a BU que vai precisar orquestrar essas chamadas aí, né? Na verdade, orquestrador/Bu  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Aurelio Saraiva:** Vai ser uma chamada de point  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Aurelio Saraiva:** só.  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Renan Santos:** não só, né? A a parte do CR tem mais coisa ali,  
**Henrique Luiz Sousa:** Ja.  
**Renan Santos:** se a gente for fazer essa validação de fato, né? Porque seria extrair os dados, CPF e nome, por exemplo, e batesse os dados da Lap da Personal, nesse caso, né? Se eles estão condizentes com o que tá ali. E aí tomar uma decisão se não tiver condizente, né? Se o nome tiver diferente, por exemplo, do que a pessoa informou, eh, o que que a gente faz? Tipo, cancela, é Goisone, é descarta. OC3 is não sei se é opcional,  
**Aurelio Saraiva:** Não,  
**Renan Santos:** tá?  
**Aurelio Saraiva:** mas é que tá,  
**Renan Santos:** Pode muito passar isso.  
**Aurelio Saraiva:** eu não preciso executar uma etapa chamada, né? Eu posso só fazer a o vez que o documento foi aprovado, tá?  
   
 

### 00:19:09

   
**Aurelio Saraiva:** Eh, eu imagino que ele deve emitir algum algum evento Cafca. Aí, uma vez que eu faço a emissão do evento Caficca, eu posso escutar esse evento em Person e fazer as correções dos valores com os dados coletados vioc.  
**Renan Santos:** Isso. Mas tem regra aí, né? Eu não posso simplesmente substituir todos os dados, né, que estão na personage.  
**Aurelio Saraiva:** Não, eu vou pegar, a gente pega o que é relevante e coloca o que é relevante.  
**Marcelo Rodrigues (Marcelinho):** M.  
**Aurelio Saraiva:** A gente pode substituir, tá? Por quê? Tá? Eh, porque foi um documento formado pelo cliente, tá? O que a gente mesmo que a gente tá extraindo Vios R, tá? Eh, não veja problema esse processo, tá? O maior problema de gente substituir dados de person ali é quando a gente tá pegando dados de birô, ou seja, eu tô eu tô criando um dado que o cliente não informou para mim. Então, como o cliente informou para mim o documento e a gente extraiu os dados, eu não vejo o problema da gente substituir os dados corretos ali, tá?  
   
 

### 00:20:02

   
**Renan Santos:** Mais uma dúvida então aí e o Guilherme tá com a mão, ele pode já confirmar. Eh, se eu botar um documento de outra pessoa ali, eh, tem uma validação antes da validação que vai pro Seraza, que me fala que é, não é a pessoa que eu tô querendo chamar, ou poderia acontecer  
**Marcelo Rodrigues (Marcelinho):** É que o ponto aqui a gente tá falando de uma troca de CPF, né? Isso aí não pode fazer na operação,  
**Guilherme Malinski:** Так.  
**Marcelo Rodrigues (Marcelinho):** né? Ol, por exemplo, hoje, por exemplo, é proibido, né?  
**Aurelio Saraiva:** Ah, não,  
**Marcelo Rodrigues (Marcelinho):** a  
**Aurelio Saraiva:** não, porque assim, se a pessoa tá fazendo,  
**Gustavo Akira Uekita:** M.  
**Marcelo Rodrigues (Marcelinho):** operação  
**Aurelio Saraiva:** se eu tô chamando validação ali, tá? Assim, quando eu gerei a intenção,  
**Vinicius Rodrigues:** Угу.  
**Aurelio Saraiva:** eu gerei uma intenção para uma person. Sabe, eu tenho um CPF,  
**Marcelo Rodrigues (Marcelinho):** isso.  
**Aurelio Saraiva:** então quando eu rodo a validação ali, né, o Serasa vai dizer, olha só,  
**Marcelo Rodrigues (Marcelinho):** Exato.  
**Aurelio Saraiva:** esse documento aqui bate com a foto do Henrique.  
   
 

### 00:20:44

   
**Aurelio Saraiva:** Henrique CPF, não é só seu documento é válido.  
**Marcelo Rodrigues (Marcelinho):** É mais completo,  
**Aurelio Saraiva:** Então ele deveria deveria rejeitar nesse caso.  
**Marcelo Rodrigues (Marcelinho):** né?  
**Henrique Luiz Sousa:** Uhum.  
**Aurelio Saraiva:** Me corrige aí, gente.  
**Henrique Luiz Sousa:** O Serasa valida isso,  
**Aurelio Saraiva:** Não,  
**Henrique Luiz Sousa:** né? É, a gente é,  
**Gustavo Akira Uekita:** Será valid?  
**Aurelio Saraiva:** Migel.  
**Henrique Luiz Sousa:** a gente submete para ele, ele vai, uma da uma das análises que ele faz é se o documento bate com o CPF que tá analisando.  
**Renan Santos:** Isso é nesse nesse OCR mesmo, né? Quando eu chamo esse OCR,  
**Henrique Luiz Sousa:** Não, não é no OCR, não.  
**Renan Santos:** ele faz isso aqui na validezão.  
**Henrique Luiz Sousa:** É na análise mesmo. É quando chama a documentoscopia manager.  
**Marcelo Rodrigues (Marcelinho):** de baixo.  
**Renan Santos:** É,  
**Marcelo Rodrigues (Marcelinho):** О.  
**Renan Santos:** então isso que eu tava dizendo,  
**Henrique Luiz Sousa:** É,  
**Renan Santos:** eu tava entendendo mesmo que o CR é só extrair dados documento, então não poderia simplesmente extrair dados sem validação,  
**Henrique Luiz Sousa:** exato.  
**Aurelio Saraiva:** Então é,  
   
 

### 00:21:21

   
**Henrique Luiz Sousa:** Uhum.  
**Renan Santos:** né?  
**Aurelio Saraiva:** mas aí que tá, é que eu eu extraí o dado. Uma coisa eu extraí o dado. Se eu vou usar,  
**Marcelo Rodrigues (Marcelinho):** M.  
**Aurelio Saraiva:** eu só vou usar depois que a a validação der um OK, entende? Ou seja,  
**Marcelo Rodrigues (Marcelinho):** Mas,  
**Aurelio Saraiva:** uma vez que a validação der OK,  
**Marcelo Rodrigues (Marcelinho):** mas a gente,  
**Aurelio Saraiva:** eu vou usar os dados do OCR que ele  
**Henrique Luiz Sousa:** M.  
**Aurelio Saraiva:** extraiu.  
**Marcelo Rodrigues (Marcelinho):** mas a gente precisa desse OCR para preencher dados adicionais. Esse é o ponto que eu entendi.  
**Guilherme Malinski:** Cara, é isso que eu ia falar,  
**Aurelio Saraiva:** Só se a gente for preciso.  
**Guilherme Malinski:** tá?  
**Aurelio Saraiva:** Eh, Eh  
**Guilherme Malinski:** Então, o Aurélio comentou um ponto que ele é bem crítico agora, tá? Hoje na esteira antiga de alto, a gente preenche o nome completo do cliente pelo que o birô traz, tá? Da consulta da Infocar.  
**Marcelo Rodrigues (Marcelinho):** M.  
**Guilherme Malinski:** Na infocar a gente consegue saber qual que é o nome completo daquele cliente que tá vinculado ao carro.  
   
 

### 00:22:06

   
**Guilherme Malinski:** E por que que a gente usa essa consulta? Porque às vezes o próprio RG do cliente tá desatualizado. Às vezes subiu um sobrenome a mais,  
**Henrique Luiz Sousa:** M.  
**Guilherme Malinski:** casou, tem um sobrenome a mais. E aí a consulta da Enfocar, se eu não me engano, ela é mais confiável para puxar o nome completo e aí não dá problema lá na hora de fazer um gravame, um zembolso para esse cliente. E aí por isso que a gente não usa do OCR para preencher o dado na ficha. E eu não sei, tá? Até vocês me confirmam. Hoje o dado que é anexado na ficha do MDO, ele já vai paraa person, né, para falar lá o nome completo, a idade, endereço, já vai certinho, né?  
**Renan Santos:** Vai Ja.  
**Guilherme Malinski:** Então hoje lá na esteira antiga de alta a gente usa isso, tá? De um resultado que tá na política de contrato para preencher a ficha. A gente não usa nada de OCR, nada  
**Aurelio Saraiva:** Tá, mas uma dúvida,  
**Guilherme Malinski:** mesmo.  
**Aurelio Saraiva:** eh, existe alguma alguma restrição da parte do processo de gravame?  
   
 

### 00:22:54

   
**Aurelio Saraiva:** Tipo, não, assim,  
**Guilherme Malinski:** Tem  
**Aurelio Saraiva:** se se o o nome que a pessoa informou é diferente do documento que ela  
**Guilherme Malinski:** Não, isso não,  
**Aurelio Saraiva:** informou.  
**Guilherme Malinski:** isso não. Mas tipo assim, o problema é, por exemplo, eh, eu tô tentando vincular um gravame no meu nome, né, Guilherme Gustavo Malinski. Sei lá, eu casei, peguei o sobrenome da minha esposa, vamos supor, Guilherme Gustavo Malinski Oliveira, tá? Tem o Oliveira e já atualizou lá na base, não sei, é alguma coisa assim. Se eu mandar Guilherme Gustavo Malins para fazer o Gravame, ele não vai deixar, tá? Ele vai falar que tá faltando alguma coisa lá. É isso que o Titol confirmou comigo lá de de PSP.  
**Aurelio Saraiva:** Mas é só no processo,  
**Guilherme Malinski:** Ele não deixa você isso.  
**Aurelio Saraiva:** mas é só no processo de gravame, né?  
**Guilherme Malinski:** É isso aí.  
**Aurelio Saraiva:** É,  
**Guilherme Malinski:** Só  
**Aurelio Saraiva:** mas aí talvez é que aí talvez o eh uma coisa é o contrato,  
**Guilherme Malinski:** não  
**Aurelio Saraiva:** né? Outra coisa é o gravame, né?  
   
 

### 00:23:45

   
**Aurelio Saraiva:** O gravam talvez ele deveria consultar em focar para fazer o gravam, mas não necessariamente eu deveria estar associando toda a estrutura de persum coleta a uma informação exclusivamente que é um é um não de birô,  
**Guilherme Malinski:** do  
**Aurelio Saraiva:** né?  
**Guilherme Malinski:** Biru.  
**Aurelio Saraiva:** Mas uma uma informação que é exclusivamente do do Detran, sabe? É uma restrição do detran, isso não é uma restrição do do nossa,  
**Guilherme Malinski:** Ah, não. Isso. Perfeito.  
**Aurelio Saraiva:** né?  
**Guilherme Malinski:** Pro contrato não tem nenhuma validação. A gente pode pôr o nome que quiser ali no contrato, ele vai gerar. E pra salvar também lá em person, tranquilo. Hoje até a gente faz isso, tá? Para endereço, porque pro endereço do cliente a gente tem que formatar para pro formato CIP, né? Tem que tá tudo em maiúsculo, sem acento, sem espaçamento duplo. E a gente criou uma formatação automática lá em BSP, né? A gente fez um inner search para isso, só que no contrato fica com os assentos, fica tudo bonitinho do jeito que é o nome do endereço e para quando chega no gravam ele converte e aí ele tira os assentos, deixa tudo maiúsculo, sabe?  
   
 

### 00:24:46

   
**Guilherme Malinski:** Só para poder vincular. E aí é isso que a gente faz. E provavelmente em persones com acento, esses bonitinho mesmo,  
**Vinicius Rodrigues:** Oliver  
**Guilherme Malinski:** sabe? Daí dá para fazer isso aí que você falou mesmo. Aí já mitiga um pouco do problema.  
**Aurelio Saraiva:** Tá beleza. Eu acho que tal é eh beleza. Aqui no caso de par a gente vai atualizar com OCR, né, com o que precisar, na verdade, né, ali. Se não precisar nada a gente não faz nada, tá? A gente tem que dar uma analisada. E aí com relação ao Gravab, a gente tem que fazer o uma análise ali junto com o BSP para saber como que a gente tira essa dependência de usar o nome do de person para fazer o gravame, né?  
**Guilherme Malinski:** Aí, só uma dúvida rapidinho, atravessando todo mundo. Por que que a gente não pode usar mesmo o nome do biru, no nome completo para salvar em person? Tem alguma lei, alguma  
**Aurelio Saraiva:** Cara, não é não é lei.  
**Guilherme Malinski:** coisa?  
**Aurelio Saraiva:** Existe uma questão de, é, tem a questão de lei de LGPD e outras informações que é, cara, imagine só você informou um nome ali, só que acredita, acredita arbitrariamente consultou um birô que diz que você é casado e tem um sobrenome adicional, só que acreditas não sabem que, por exemplo, há uma semana atrás, eh, você já tinha resolvido o problema do nome ou tava completamente diferente, tipo, você não tinha nem informar ela.  
   
 

### 00:26:12

   
**Aurelio Saraiva:** Supondo que você casou tipo uma semana atrás, sabe? Aí você informar uma informação diferente, aí ela bateu no birô, aí ela depois foi lá e vamos supor removeu o nome. É, é meio, é bem estranho esse processo.  
**Guilherme Malinski:** Entendi. aqui.  
**Renato Filippelli:** Eh, eu acho que tem um problema se a gente consumir esse dado direto em Person, Aurélio, porque a LAAP não vai tá com a versão do que tá na esteira. Como que Auto Lans vai ficar sabendo que foi atualizado em Person? É aquela conversa que a gente teve, né? Quem que atualiza se atualiza todas as propostas com a versão de Person ou não. Eu acho que como é respectivo a esse processo, ainda a gente não consegue padronizar na imperson, tá? Acho que a B tem que fazer isso porque ela que vai pegar o Láp e vai conseguir atualizar a versão de person,  
**Aurelio Saraiva:** Угуm.  
**Marcelo Rodrigues (Marcelinho):** Bom ponto.  
**Renato Filippelli:** entendeu?  
**Marcelo Rodrigues (Marcelinho):** Qual é a versão da da Person? É, tem que tá lá atribuída, né? Até para gravar na lap de novo, né?  
   
 

### 00:27:18

   
**Renato Filippelli:** Senão a a jornada da BU, no caso AutoT, não vai ficar com o nome atualizado porque ele tem o a version específica trabalhando em cima daquela version específica. Não sei se deu para entender.  
**Aurelio Saraiva:** Sì, era para mim  
**Renato Filippelli:** E outro ponto que na verdade posso roubar sua tela.  
**Aurelio Saraiva:** Ja.  
**Renato Filippelli:** Ô Marcelinho, antes de a gente falar de step de fato,  
**Marcelo Rodrigues (Marcelinho):** Obrigado.  
**Renato Filippelli:** para mim ainda não tá claro qual que é a dependência e a sequência das do que que a gente tem que fazer. Eu copiei uma parada aqui de outra coisa, tá? Então, qual que a ideia aqui? O step, o orquestrador, o step de usuário, ele vai chamar a a intenção de documentoscopia, né? Criando doy aí tem um MFE de DOY, eu vou colocar aqui, bem simples, documentoscopia e vai ter o on successi, certo? Não sei se é exatamente esse. Acho que sim. Eh, pelo que eu tô entendendo, a gente, o back end vai precisar ouvir algum evento para chamar uma outra uma outra PI, certo? Que seria, a gente pode falar agora porque nos ajuda no desenvolvimento aqui, no refinamento.  
   
 

### 00:28:34

   
**Renato Filippelli:** Pode ser? Ou a gente vê depois.  
**Renan Santos:** Gustavo tá pronto para falar, cara. Só tá procurando o nome certo, né?  
**Gustavo Akira Uekita:** Eh, vocês querem o evento de injeção?  
**Aurelio Saraiva:** Oi,  
**Renan Santos:** Gestão, sucesso da gestão,  
**Aurelio Saraiva:** Ah.  
**Gustavo Akira Uekita:** Sucesso na injeção.  
**Renan Santos:** né?  
**Renato Filippelli:** Ah, não precisa ser. Depois a gente caça.  
**Gustavo Akira Uekita:** Só um só um segundinho.  
**Renato Filippelli:** Mas é sucesso da ingestão. E  
**Gustavo Akira Uekita:** É o document injection performance.  
**Renato Filippelli:** aí,  
**Gustavo Akira Uekita:** É o evento.  
**Renato Filippelli:** tá? E aí com base nisso,  
**Marcelo Rodrigues (Marcelinho):** Yeah.  
**Renato Filippelli:** se for sucesso, a gente tem que triggar uma outra API de do manager. É  
**Gustavo Akira Uekita:** Isso aí vocês teriam que fazer a chamada pro manager usando os o do  
**Renato Filippelli:** isso.  
**Gustavo Akira Uekita:** ID,  
**Guilherme Malinski:** Não seria pelo CR aí,  
**Gustavo Akira Uekita:** passando produto e fluxo.  
**Guilherme Malinski:** Hugo. Agora  
**Gustavo Akira Uekita:** É, se precisar do OCR, passa pro CR e depois passa para documentos copia.  
   
 

### 00:29:36

   
**Renato Filippelli:** Ainda não tá claro se a gente precisa do OCR ou não. Para mim, cara, não sei se para vocês  
**Renan Santos:** É, eu eu tô com a mão levantada, era para isso mesmo, tá?  
**Renato Filippelli:** está.  
**Renan Santos:** Eu queria entender se o CR é obrigatório eu atualizar os dados com base no documento ou se não é obrigatório. E aí eu entendo, Gui, que você tá já tá negando, falando que não é, mas eu tô pensando do ponto de vista da BU. Eh, se a BU faz isso hoje, eu deveria fazer hoje não deveria copiar, tá? Mas o mínimo eu dev deveria entender por que eles fazem hoje, qual que é o processo. Eh, se fosse manual, por exemplo, eu tivesse recebido um documento na mão, formalização, fosse pegar esse documento, o que que eles fariam? Eles iam pedir paraa pessoa mandar o documento atualizado, eles iam atualizar na mão sem perguntar pra pessoa. Eh, no mínimo a gente teria que entender, tá? Para ver se precisa ou não precisa de fato do seu CR. E aí eu, a minha pergunta, na verdade, essa que eu mandei no chat, tá? Que é o que que a validação do CERA faz com essa informação? Tipo, se lá o nome tiver errado.  
   
 

### 00:30:30

   
**Renan Santos:** E pegando exemplo da Auréli, a pessoa casou, Seras já sabe que ela casou, mas ele mandou um documento que não é casado. Ou o contrário, ele mandou um documento que ele é casado, mas Seraz ainda não sabe que ele casou. Ele vai pegar essa diferença e vai baixar uma nota, ele vai dar um retorno de erro. O que que ele faz lá?  
**Guilherme Malinski:** Eh, na verdade, Renan, eu acho que isso daí não é a validação principal deles, tá? Tipo, eles vão ver se, acho que é o que o Henrique resumiu, tipo, ele vai ver se é um documento verdadeiro, se é um documento válido mesmo. No OCR, ele vai tentar capturar todas essas essas informações que tem no documento e ele só manda, ele não fala se tá certo, se tá errado. Tanto que tem problema, né, no de autofim lá, ele troca uma letra por outra, um número por outro e manda bala, sabe? Ele traz normal pra gente. Meio que isso daí não acontece por ele, sabe?  
**Renan Santos:** Esse é um, esse é o retorno da validação.  
**Guilherme Malinski:** Desse  
**Renan Santos:** Quando eu faço a validação, o Seras, ele me retorna com os dados da pessoa.  
   
 

### 00:31:22

   
**Guilherme Malinski:** isso.  
**Renan Santos:** Ele faz uma CR interno lá já e retorna os  
**Guilherme Malinski:** Então é o nosso CR, sabe?  
**Renan Santos:** dados.  
**Guilherme Malinski:** E é o nosso CR.  
**Gustavo Akira Uekita:** Eh,  
**Guilherme Malinski:** Fala aí, ó,  
**Gustavo Akira Uekita:** assim,  
**Guilherme Malinski:** que você dá dá mais visão  
**Gustavo Akira Uekita:** eh, seguinte,  
**Guilherme Malinski:** aí.  
**Gustavo Akira Uekita:** eles realmente faziam o R interno deles, tanto que se porventura eles não conseguirem analisar,  
**Vinicius Rodrigues:** M.  
**Gustavo Akira Uekita:** automaticamente vai para uma mesa física nos casos de documentoscopia manager. Ã, temos alguns tipos de validação, sim, que é configur que são configurados pelo time de fraude. Antes eles falaram com o Serasa e determinaram alguns casos de sucesso e erro a partir de algumas validações que eles fazem. Não lembro exatamente se tem uma validação de nome, tá? Eu não sei especificamente, por exemplo, com o exemplo da Aurélio, eu não vou saber dizer especificamente sobre esse caso, mas eles têm validações sim sobre dados que eles vêm da pessoa em da pessoa que vem no documento. Como o próprio Guilherme falou, o OCR não é 100% confiável.  
   
 

### 00:32:18

   
**Gustavo Akira Uekita:** Ele tem algumas modificações de trocar letra, trocar número. Eh, na época que a gente tava testando no consignado, dava erro, às vezes trocava uma letra, trocava um número e isso é comum. É da própria, é a própria tecnologia, né? Não tem como ser 100%. Sim. Data de nascimento CPF não mudam.  
**Renan Santos:** É, então eh aí que eu dou exemplo, né? Tipo, para mim,  
**Gustavo Akira Uekita:** Угуm.  
**Renan Santos:** principal que eu minha cabeça, tá? A principal validação que a gente tem que fazer esse documento da pessoa e aí eu entendo que eu tenho que bater o CPF que eles extraiem o CPF que eu tenho. Eh,  
**Gustavo Akira Uekita:** Sì.  
**Renan Santos:** e se tiver dado incorreto, se tiver dado incorreto, acho que varia, pelo que eu entendi, então, né? que o programavam é importante porque se não tiver certo com que o Gravam tem de base, dá erro, pro contrato não faz diferença. Se a pessoa tá casada, casou uma semana e eu fiz o contrato nome dela sem nome de casado, não é inválido legalmente. Imagino eu, né? Não é inválido.  
   
 

### 00:33:19

   
**Renan Santos:** Ele posso fazer esse contrato, ele segue. Então não seria tão problemático. Eh, o que eu tô levantando mesmo é sobre se preciso ser feito por algum motivo, algum outro motivo que a gente não sabe. E quem faz dele, quem que valida que o CPF documento é o CPF da ficha? é a BU ou documentoscopia, o sistema ali, o componente já vai fazer essa validação e retornar algum erro, tipo, ou a validação do Seras vai retornar. Tipo, eu corro o risco, se eu não validar antes, eu corro o risco de do da política de contrato pegar o output lá da validação do do Serasa com o nome de outra pessoa, por exemplo.  
**Gustavo Akira Uekita:** Eh, que eu saiba, tá? A política não pega os dados de OCR, eles são disponibilizados lá no driver, sim, mas que eu tinha conversado com a Bruna da última vez, eles não utilizam, né? Tanto que tava teve, não sei porque teve uma reunião hoje que eles não utilizam esses dados. Eh, depende. Ã, a parte de CPF é verificado sim pelo CERS. Então, se não bater o CPF do cara com o documento, é barrado lá em documentoscopia. Então isso é padrão, mas dados é mais complicado.  
   
 

### 00:34:34

   
**Gustavo Akira Uekita:** Ne.  
**Aurelio Saraiva:** É, mas eu acho que, cara, tem um CPF, um CPF que é o mesmo da assim, vamos lá, a validação, se o documento bate com a ficha, isso é o que a validação já tá já tá sendo feita já. Então isso porque quando eu criei a intenção eu crio com CPF, né? e a política ela vai eh vai me retornar uma validação. Então, teoricamente é a mesma pessoa da da da operação,  
**Renan Santos:** Ja.  
**Aurelio Saraiva:** tá? Agora, a probabilidade de vir um CPF com o nome de outra pessoa, eu diria que é quase zero esse cenário, tá? pode vir aí talvez com o nome, um sobrenome diferente, uma abreviação diferente, mas no geral é o nome da pessoa. A probabilidade de vir aí é tiver esse processo aí é é fraude. É outro tipo de fraude já, né? O cara deu uma boa eh bypass aí nas validações teradas, né?  
**Renan Santos:** Mas, mas é, mas caso de erro, cara. Não vamos dizer que não é fraude, mas é erro. Tenho meu meu, eu tenho meu, minha CNH e CNH da minha esposa no mesmo drive, um arquivo embaixo do outro.  
   
 

### 00:35:46

   
**Renan Santos:** Cliquei errado, foi da minha esposa. Alguém vai saber que eu mandei errado e vai me falar assim: "Cara, você mandou errado, seja na experiência ou vai cancelar ficha". Tipo,  
**Aurelio Saraiva:** Você  
**Renan Santos:** acho que esse é o ponto. CPF é o principal de valor Será saber.  
**Henrique Luiz Sousa:** O Serasa é o Serasa vai negar. É, ó, quando você quando você cria,  
**Aurelio Saraiva:** eita, ele vai  
**Henrique Luiz Sousa:** né,  
**Renan Santos:** Perfeito.  
**Aurelio Saraiva:** negar.  
**Henrique Luiz Sousa:** quando você cria a análise, você tem que informar o CPF que você quer analisar e passar a imagem, passar o documento. Nesse momento, eles vão bater, se o CPF que tá no documento bate com o com o que você  
**Vinicius Rodrigues:** M.  
**Henrique Luiz Sousa:** informou. E aí eles vão ter análises também, eles vão extrair, olhar as informações que estão no documento, vão analisar, em caso de dúvida, eles derivam para uma mesa que aí a mesa vai ter uma pessoa especialista lá que vai fazer a análise ali e vai falar se aquele documento pertence ou não à pessoa.  
**Renan Santos:** Boa. Isso aí mata a primeira validação, que seria a CPF. Então não preciso fazer porque já vai ser feito.  
   
 

### 00:36:37

   
**Renan Santos:** Aí OCR para atualizar dados da pessoa na ficha. Aí que entra a dúvida técnica da transferir, né? Tipo, se a gente vai precisar ou não. Eh, eu eu acho que dá acho que parece opcional, né? Eu poderia seguir sem nisso,  
**Aurelio Saraiva:** Cara,  
**Guilherme Malinski:** É o ponto do Aurélio,  
**Renan Santos:** né?  
**Aurelio Saraiva:** eu colocaria validação sei  
**Guilherme Malinski:** só que é o impedimento, né, Aurélio? Acho que só o seu ponto lá que se a gente usar um dado de birô, né, para salvar na ficha e o cara descasou, né, não quero mais ser sobrenome, né, daí vai ser meio esquisito mesmo pro cliente.  
**Renan Santos:** M.  
**Guilherme Malinski:** Mas eu não, hoje isso acontece, tá? Hoje até com a formalização ali é o que a galera faz. A gente teve essa discussão de usar o nome do  
**Aurelio Saraiva:** É o ponto, o é Guilherme,  
**Guilherme Malinski:** IG.  
**Aurelio Saraiva:** é o o ponto que assim eh a estrutura de perso hoje ela não permite a atualização de dados sistemicamente, sabe?  
**Guilherme Malinski:** Ah, nós ia salvar direto em persona.  
**Aurelio Saraiva:** Eu só permito isso assim,  
   
 

### 00:37:23

   
**Guilherme Malinski:** Entendi.  
**Aurelio Saraiva:** a gente só a gente só permite edição de dados ou através de de o cliente  
**Guilherme Malinski:** Entendi.  
**Aurelio Saraiva:** informou ou o consultor informa manualmente via plataforma de backoffice,  
**Guilherme Malinski:** Entendi.  
**Aurelio Saraiva:** tá?  
**Guilherme Malinski:** Entendi.  
**Aurelio Saraiva:** Eh, até tem alguma, existe algumas exceções no do fluxo, mas essa não não a camada não vai entrar, sabe? A gente tá alimentando dados tipo essa com birou, né? Então, a gente vai ter que resolver isso aí de outra forma aí em BSP, né?  
**Vinicius Rodrigues:** Boa. Aí uma pergunta. Então a gente dispara essa essa validação que vai acontecer no Serasa. Isso vai gerar um resultado que também vai chegar via cáca. Ô Gustavo,  
**Gustavo Akira Uekita:** Isso. Vai chegar um evento de documentoscopia finalizada para vocês.  
**Vinicius Rodrigues:** beleza?  
**Gustavo Akira Uekita:** Eh, aí vocês ouvem o evento, já vai vir com o  
**Aurelio Saraiva:** Ah.  
**Vinicius Rodrigues:** Beleza.  
**Gustavo Akira Uekita:** resultado,  
**Vinicius Rodrigues:** Esse resultado ele é consumido pela política de contrato, correto?  
**Gustavo Akira Uekita:** correto? Futuramente a política de contrato vai bater em decision e eles vão ver o  
   
 

### 00:38:20

   
**Vinicius Rodrigues:** Ah,  
**Gustavo Akira Uekita:** resultado.  
**Vinicius Rodrigues:** é futuramente. Então, hoje na esteira antiga, na esteira atual de auto equity,  
**Gustavo Akira Uekita:** Não, eles vem,  
**Vinicius Rodrigues:** como Ah,  
**Gustavo Akira Uekita:** eles vem futuramente é só na base da esteira.  
**Vinicius Rodrigues:** boa. Então, beleza. Então, aí só para só para alinhar aqui, tá? Finalização da step com o resultado. A gente precisa, a gente ainda vai precisar ouvir o resultado para concluir a step, correto? Aí, Marcelinho, pro orquestrador, apesar que o a gente não tá interessado no resultado, porque quem tem interesse disso é o é a política de contrato  
**Marcelo Rodrigues (Marcelinho):** Então depende, né? A gente tá falando de qual step, porque são dois steps diferentes,  
**Vinicius Rodrigues:** da da step da  
**Marcelo Rodrigues (Marcelinho):** né? Upload e validation.  
**Vinicius Rodrigues:** validação.  
**Marcelo Rodrigues (Marcelinho):** Boa. A validação ela acontecer toda em back end, né? Então,  
**Vinicius Rodrigues:** Isso a gente perfeito.  
**Marcelo Rodrigues (Marcelinho):** para completar realmente ele tem que esperar isso daí  
**Vinicius Rodrigues:** Espero o resultado. Não tá nem não tá interessado, não tá interessado no valor do resultado,  
   
 

### 00:39:07

   
**Marcelo Rodrigues (Marcelinho):** assíncrono.  
**Vinicius Rodrigues:** mas é importante a gente consumir para dar o para dar o compete na tesc. Mais tarde esse resultado é consumido pela pela política de contrato que então decide alguma coisa, né, nega, seja lá o que for. Então,  
**Marcelo Rodrigues (Marcelinho):** É,  
**Vinicius Rodrigues:** beleza,  
**Marcelo Rodrigues (Marcelinho):** e isso é até importante porque a minha política de contrato não pode rodar antes disso, senão ela vai quebrar ou,  
**Vinicius Rodrigues:** perfeito.  
**Marcelo Rodrigues (Marcelinho):** enfim, ela vai dar alguma algum problema na  
**Vinicius Rodrigues:** Boa.  
**Marcelo Rodrigues (Marcelinho):** esteira.  
**Vinicius Rodrigues:** Aí eu tenho outra dúvida. Eh, ali o Renato botou aquele o o callback ali de sucesso no MFA DO. Eh, a gente na na experiência vai vai se basear nesse callback que vem  
**Aurelio Saraiva:** Ah.  
**Vinicius Rodrigues:** rapidamente assim que a gente faz o upload ou a gente tem tem que aguardar o resultado que a gente recebe via tópico, que é o resultado ali da ingestão.  
**Renato Filippelli:** Nesse momento, pra jornada do cliente, a gente vai só vai receber um success do front mesmo.  
**Vinicius Rodrigues:** Isso aí é suficiente pra gente continuar continuar talvez pra próxima tela e entender que aquilo como concluído, né?  
**Renato Filippelli:** Sim. Aí o que a gente precisa amarrar são esses dois novos steps antes de chamar alguma política de de final  
   
 

### 00:40:19

   
**Vinicius Rodrigues:** Sim.  
**Renato Filippelli:** aí.  
**Vinicius Rodrigues:** Aí última pergunta para para essa etapa até a validação, só tem uma step, correto? A segunda step não, não, a gente não precisa ser granular nesse ponto, né? Apesar de ser dois momentos, né? Inestão, anexo e validação. Do ponto de vista do orquestrador, são steps só.  
**Renato Filippelli:** Cara,  
**Marcelo Rodrigues (Marcelinho):** São duas,  
**Renato Filippelli:** são dois  
**Renan Santos:** Vou ter que ser duas do mínimo aí,  
**Marcelo Rodrigues (Marcelinho):** duas não precisa porque assim,  
**Vinicius Rodrigues:** Precisa ser  
**Renan Santos:** cara.  
**Vinicius Rodrigues:** duas.  
**Marcelo Rodrigues (Marcelinho):** uma step tem que ser feita é de um tipo,  
**Renato Filippelli:** Yes.  
**Marcelo Rodrigues (Marcelinho):** ou ela é de back end ou ela é de usuário,  
**Guilherme Malinski:** M.  
**Vinicius Rodrigues:** Ah,  
**Marcelo Rodrigues (Marcelinho):** entendeu?  
**Vinicius Rodrigues:** tá. Você quer dividir pelo Tá. Não,  
**Marcelo Rodrigues (Marcelinho):** Não pode ter  
**Renan Santos:** É que poderia poderia fazer por fora,  
**Vinicius Rodrigues:** perfeita.  
**Renan Santos:** V, mas daí sai do orquestrador, entendeu? Tipo, fica em desacordo com a orquestração centralizada  
**Vinicius Rodrigues:** Não entendi não.  
   
 

### 00:41:03

   
**Vinicius Rodrigues:** É um ótimo, é um ótimo alinhamento mesmo.  
**Guilherme Malinski:** Ja.  
**Renan Santos:** ali.  
**Renato Filippelli:** Mas o ponto aqui é que quem gera o insumo, né, na verdade não é o orquestrador, né, para esses dois pontos.  
**Renan Santos:** Ele pode gerar, né?  
**Marcelo Rodrigues (Marcelinho):** Ele gera a validação.  
**Renan Santos:** Ele vai gerar a partir do do completo, né? Quando primeira que não tá os nomes aí,  
**Marcelo Rodrigues (Marcelinho):** No.  
**Renan Santos:** mas é o ah lá identity document upload for completed, o orquestrador teria que gerar um pending pro novo que a gente não tem ainda, que é o  
**Renato Filippelli:** é que não é isso que vai trigar.  
**Renan Santos:** validation.  
**Vinicius Rodrigues:** É verdade.  
**Renato Filippelli:** A gente precisa ver um evento do do da plataforma de documentoscopia, não é o orquestrador, entendeu?  
**Renan Santos:** Ah, eu entendi que a conclusão ali,  
**Marcelo Rodrigues (Marcelinho):** Não, mas é  
**Renan Santos:** né, é a mesma coisa.  
**Marcelo Rodrigues (Marcelinho):** Ja.  
**Renan Santos:** O evento do back end, a conclusão do front acontece no mesmo momento ali, né? É isso, né, Gustavo? Ou não?  
**Renato Filippelli:** M.  
**Gustavo Akira Uekita:** Tecnicamente sim,  
**Vinicius Rodrigues:** Mm.  
   
 

### 00:41:46

   
**Gustavo Akira Uekita:** por causa que o um performance vai finalizar a partir do momento que já salvou os documentos em document. Então sim, os dois vão eh tem tendência de bater ao mesmo tempo. Pode ter um descasamento bem baixo, 10o de segundo,  
**Renan Santos:** M.  
**Gustavo Akira Uekita:** mas raro. Так.  
**Vinicius Rodrigues:** Aí, ô Renato, o que eu vejo então é que o orquestrador ele vai ter que separar o painting pras duas, correto? Porque ali,  
**Renato Filippelli:** Cara, não, não, não,  
**Vinicius Rodrigues:** ó,  
**Renato Filippelli:** porque ele não tem capacidade de dizer se isso de fato foi executado no backend.  
**Vinicius Rodrigues:** não, exato. Eu falo no início, lá no início da jornada, quando ele mandou o lá eh antes do anexo, o orquestrador já o orquestrador sabe que tá na etapa de documentoscopia,  
**Renato Filippelli:** tá nessa etapa aqui do  
**Marcelo Rodrigues (Marcelinho):** Não  
**Vinicius Rodrigues:** tá?  
**Renato Filippelli:** usuário.  
**Marcelo Rodrigues (Marcelinho):** pode.  
**Vinicius Rodrigues:** E qu em que momento que ele vai mandar o pending paraa etapa de validação,  
**Renan Santos:** M.  
**Vinicius Rodrigues:** sendo que sendo que o gatilho é o resultado de trust.  
**Renato Filippelli:** Então para mim não tá casando  
   
 

### 00:42:43

   
**Aurelio Saraiva:** Então o que a gente é que assim,  
**Renato Filippelli:** isso  
**Marcelo Rodrigues (Marcelinho):** Então,  
**Aurelio Saraiva:** o gatilho é o componente é o componente frontend, tá?  
**Marcelo Rodrigues (Marcelinho):** isso.  
**Aurelio Saraiva:** Ele vai devolver um callback de encerramento dizendo que ele concluiu toda a operação dele.  
**Vinicius Rodrigues:** Certo.  
**Aurelio Saraiva:** Então naquele momento ali, né,  
**Vinicius Rodrigues:** Так.  
**Renato Filippelli:** dessa  
**Aurelio Saraiva:** o front end lá junto com o BFF vai bater na step da LAAP e ele vai marcar com uma step de step de captura como concluída. Então aí a partir desse momento é que o orquestrador vai então iniciar o a step de validação. Aí ele vai liberar um pendo.  
**Renato Filippelli:** Mas para mim eh isso não quer dizer que chegou o evento. O na verdade o a amarração que eu para chamar a próxima PI é de fato se teve um sucesso na ingestão. É isso que diz pra  
**Renan Santos:** Mas o front é sucesso na gestão também, cara. O callback dele é de sucesso, senão ele não vai completar a tarefa,  
**Renato Filippelli:** gente.  
**Renan Santos:** entendeu? Ele não vai completar a tarefa com completed se não for sucesso no callback.  
   
 

### 00:43:30

   
**Vinicius Rodrigues:** No.  
**Renan Santos:** É, Gustavo,  
**Marcelo Rodrigues (Marcelinho):** É,  
**Renan Santos:** ali Bem,  
**Marcelo Rodrigues (Marcelinho):** não é assim Gustão.  
**Aurelio Saraiva:** Por, ô Renato,  
**Renan Santos:** M.  
**Aurelio Saraiva:** porque assim, ó, eh, OK. O front end ele vai lá, ele vai marcar como concluído e ele vai marcar isso na na lap, né? Eh, como complement, tá? O orquestrador, então, ele vai eh liberar uma nova novo uma nova step chamada document  
**Renato Filippelli:** H  
**Aurelio Saraiva:** validation, tá? Pend que vai ser escutado pelo evento, pelo Auto Longs lá, provavelmente, tá? Que que ele vai fazer? Ele vai chamar, ele vai chamar o end point de document. A gente não tá escutando nada nesse momento, eu tô chamando end point. Olha só, inicie a validação, sabe? Eu vou iniciar a validação e eu vou ter um outro processo em background que vou estar escutando eventos, né, da da do Cafca, do resultado dessa validação, porque entendi que ela é síncrona, né? E aí sim, uma vez que eu concluí, eu vou marcar essa step como finalizada na lap.  
   
 

### 00:44:35

   
**Vinicius Rodrigues:** Mas a fonte de verdade é porque é tá, é porque ali a gente no É porque a fonte de verdade é o tópico e não o callback que vem do fronte. Então, quando quando a gente for reagir ao P da análise, pra gente pra gente chamar o end point lá do manager, a gente tem que ter a garantia de que aquela etapa de ingestão foi concluída. E quem pode dizer isso é o evento, é o evento que a gente recebe via cáfica e não o disparo que foi feito pelo  
**Aurelio Saraiva:** Não, mas tá tá sendo Não, não,  
**Vinicius Rodrigues:** fronte.  
**Aurelio Saraiva:** mas tá sendo desenhado para que o front end conclua a etapa e não que a gente receba isso, porque assim, a gente tem isso para documentoscopia, para biometria, para OTP, para avaliação de dados bancários, para cara todos eles, né? Eh, todos eles é o frontend que informa que a step foi concluída.  
**Renan Santos:** A gente tá considerando fronte confiável aí,  
**Renato Filippelli:** Mas aqui é um é aqui,  
**Aurelio Saraiva:** Hã,  
**Renato Filippelli:** aqui é um pouco diferente,  
**Aurelio Saraiva:** não,  
**Renan Santos:** tá?  
**Aurelio Saraiva:** não, não. O front,  
**Renato Filippelli:** tá?  
**Aurelio Saraiva:** beleza.  
   
 

### 00:45:27

   
**Aurelio Saraiva:** O front confiável parece que a gente tem o orquestrador lá e a política final que garante tudo no final, sabe? Mas é,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Aurelio Saraiva:** e tá tudo  
**Marcelo Rodrigues (Marcelinho):** Mas a dúvida que eu fiquei é esse upload aí,  
**Aurelio Saraiva:** bem.  
**Marcelo Rodrigues (Marcelinho):** Gustavo, ele é síncrono, não é? Tô fazendo upload do documento,  
**Vinicius Rodrigues:** Não,  
**Marcelo Rodrigues (Marcelinho):** né? Ali quando eu fizer lá para eu disparar, ele é síncrono. Se ele der pau lá, ele já ele nem me manda evento nem de frontend e nem de back,  
**Gustavo Akira Uekita:** Uhum.  
**Marcelo Rodrigues (Marcelinho):** certo?  
**Gustavo Akira Uekita:** Sim.  
**Marcelo Rodrigues (Marcelinho):** Não tá garantido.  
**Vinicius Rodrigues:** beleza. Essa garantia é porque é porque acho que biometria não tinha essa garantia. Lembro que a gente tinha essa ressalva, pô, confio no callback do Fronte ou espero ou espero escutar o evento do tópico? Porque a gente tinha garantia de que esse esse evento via backend era a garantia,  
**Renan Santos:** Na  
**Vinicius Rodrigues:** a fonte de verdade real que aquela etapa foi concluída.  
   
 

### 00:46:15

   
**Renan Santos:** é só complementando, na documentação da biometria, tá escrito isso, tá? Não confiar na resposta do front, mas daí eu entendo que biometria tem esse porém e documentoscopia. A gente tá entendendo que é sucesso. Se subiu o documento de sucesso, tá confiável, certo?  
**Gustavo Akira Uekita:** É,  
**Renan Santos:** Yeah.  
**Gustavo Akira Uekita:** é que a questão de ser confiável ou não ser confiável sempre foi uma questão de resposta, eh, por causa que não necessariamente é uma questão de pareamento. Por quê?  
**Vinicius Rodrigues:** Так.  
**Gustavo Akira Uekita:** Porque os nossos frontentes já esperam as respostas virem. Basicamente é o quê? A gente espera a conclusão da etapa, seja documentroscopia, seja biometria. A nossa questão sobre ouvir o evento sempre foi questão de detalhamentos. A gente não escreve detalhes no frontend. Por exemplo, ah, a pessoa foi rejeitada por tentativas, a pessoa foi rejeitada porque o a Serasa rejeitou. São duas coisas diferentes. Tanto que esse é um ponto,  
**Vinicius Rodrigues:** Entendi.  
**Gustavo Akira Uekita:** né? Se for rejeitado por tentativas é uma coisa, se for rejeitado por,  
   
 

### 00:47:17

   
**Vinicius Rodrigues:** Só só.  
**Gustavo Akira Uekita:** então não necessariamente,  
**Aurelio Saraiva:** Mhm.  
**Gustavo Akira Uekita:** por isso que a gente fala,  
**Vinicius Rodrigues:** Boa.  
**Gustavo Akira Uekita:** não confia na não confio no resultado do front, mas para documente injection não tem problema por causa que caso que a ingestão  
**Vinicius Rodrigues:** Ah, legal.  
**Gustavo Akira Uekita:** vai quando ela,  
**Aurelio Saraiva:** Eh,  
**Gustavo Akira Uekita:** por exemplo, se a pessoa passou do limite de tentativas, ela vai estar inspirada, que é outra é outro resultado.  
**Aurelio Saraiva:** quer ver, ó? Eh, é que assim, eh, tem a gente tem que entender onde que o componente sendo utilizado, tá? Aqui a gente tem análise, tá? E a gente não quer falar, por exemplo, que a biometria foi falhou muitas vezes, tá? Eu não quero falar que foi rejeitado, simplesmente eu quero coletar, tentou a tentativa do cliente e beleza, deixa ele seguir, tá? E aí só que a gente tem um outro cenário, tá de de uso de biometria, onde a gente tá confiando o resultado do frontend e tá errado, tá? que é o aplicativo. O aplicativo ele antes de você entrar na edição de dados do aplicativo, ele faz da biometria, correto?  
   
 

### 00:48:17

   
**Aurelio Saraiva:** Não sei se vocês já vocês já entraram. Você entra no aplicativo, né? Você vai lá editar seu próprios dados perfil ali e ele faz a biometria para saber se você pode entrar na tela para editar seus dados ou não, tá? A biometria que tá sendo feita ali, ela é puramente estética, tá? É puramente estética. Beleza, tá passando lá, OK, tá valendo, mas eu não tô verificando o resultado da política. Eu só eu deixo o cliente passar, né, para pra tela, eh, de edição e e assim eu não faço nenhuma verificação. Eu posso eu eu posso simplesmente pular, se eu tivesse o caminho de URL, tá? Só no aplicativo, eu acessaria diretamente o perfil e digitaria os dados sem passar por biometria, ou seja, é puramente estético, tá? Então, é um cenário diferente daqui, sabe? Aqui a gente vai ter uma política lá no final que vai verificar se realmente as políticas foram executadas e a biometria é uma delas, né?  
**Vinicius Rodrigues:** a uma dúvida que surgiu, eh, então quando a gente receber a a gente vai receber então a atualização da step, né, para pending, e a gente vai agir faz acionando a validação.  
   
 

### 00:49:28

   
**Vinicius Rodrigues:** Para não nesse ponte de validação, a gente precisa passar o ID do documento, só que nesse momento a gente só tem o externo ID, que é a LAP. A gente consegue recuperar esse doc ID pela por esse externo? Ô Gustavo,  
**Gustavo Akira Uekita:** pela lap.  
**Vinicius Rodrigues:** isso é porque eu tô fazendo todo toda a a a intenção, o externo ID é a lap,  
**Gustavo Akira Uekita:** Uhum.  
**Vinicius Rodrigues:** tipo tudo tudo amarrado em cima da lap. Agora, nesse momento aqui,  
**Renato Filippelli:** Так.  
**Vinicius Rodrigues:** quando quando eu receber esse step de pending,  
**Gustavo Akira Uekita:** Certo.  
**Vinicius Rodrigues:** que eu vou agir fazendo, chamando a validação, eu só tenho a lap em mãos, mas para fazer isso eu preciso do doc ID,  
**Gustavo Akira Uekita:** Certo.  
**Vinicius Rodrigues:** eu consigo recuperar.  
**Gustavo Akira Uekita:** Consegue. Tem,  
**Vinicius Rodrigues:** Ah,  
**Gustavo Akira Uekita:** na verdade,  
**Vinicius Rodrigues:** perfeito.  
**Gustavo Akira Uekita:** tem dois jeitos.  
**Vinicius Rodrigues:** Tem dois  
**Gustavo Akira Uekita:** Você pode bater tanto em document quanto você pode bater em trust.  
**Vinicius Rodrigues:** aí.  
**Gustavo Akira Uekita:** Você pode bater em trust pesquisando pela pelo externo ID pela para pegar a ingestão e dentro dela vai ter os doc ID, salvo daquela ingestão.  
   
 

### 00:50:19

   
**Gustavo Akira Uekita:** Ou você pode pesquisar diretamente em documents os documentos pelo externo ID. Lá,  
**Vinicius Rodrigues:** Boa. Mas é,  
**Gustavo Akira Uekita:** eu recomendo,  
**Vinicius Rodrigues:** mas aí boa,  
**Gustavo Akira Uekita:** eu recomendo pegar por em gestão que aí já tá  
**Vinicius Rodrigues:** legal.  
**Gustavo Akira Uekita:** atrelado.  
**Vinicius Rodrigues:** Não tem, não tem a chance de ter um um outro doc ID lá, né? É o doc ID dessa operação de  
**Gustavo Akira Uekita:** É, se for pesquisado em trusth,  
**Vinicius Rodrigues:** gestão.  
**Gustavo Akira Uekita:** não tem perigo de ter outro ter outra  
**Vinicius Rodrigues:** Tá,  
**Gustavo Akira Uekita:** outra ingestão paraa mesma coisa.  
**Vinicius Rodrigues:** tá, p\*\*\*\*. Maravilha.  
**Renato Filippelli:** Tá? Aí falando de product, como a gente vai começar a ouvir esses eventos, a gente vai ter que ter um específico para esse fluxo, né? Senão a gente vai ouvir eventos da esteira antiga, certo?  
**Gustavo Akira Uekita:** Sim.  
**Renato Filippelli:** A esteira antiga tá usando auto equity e a também é  
**Gustavo Akira Uekita:** Eh,  
**Renato Filippelli:** autoecut.  
**Gustavo Akira Uekita:** eh, nesses casos, né, de ouvir, eh, pro produto de ingestão, vai ser meio  
   
 

### 00:51:25

   
**Vinicius Rodrigues:** Não, mas na verdade para documentoscopia us auto refi,  
**Gustavo Akira Uekita:** ruim.  
**Vinicius Rodrigues:** tá? Ô Renato, acho que biometria que usa autoec.  
**Gustavo Akira Uekita:** É.  
**Renato Filippelli:** É isso  
**Vinicius Rodrigues:** É isso. Acho que acho que sim.  
**Gustavo Akira Uekita:** Uhum.  
**Renato Filippelli:** mesmo.  
**Vinicius Rodrigues:** A pode confirmar.  
**Gustavo Akira Uekita:** Sim,  
**Vinicius Rodrigues:** É isso,  
**Gustavo Akira Uekita:** sim.  
**Vinicius Rodrigues:** né?  
**Gustavo Akira Uekita:** Eh, documento descoper não tem problema, é autorefi.  
**Renato Filippelli:** Boa. Então,  
**Renan Santos:** Mas então,  
**Renato Filippelli:** já matou.  
**Renan Santos:** então tem que cadastrar o act lá no menu de documoscopia ainda,  
**Gustavo Akira Uekita:** Isso.  
**Renan Santos:** tá?  
**Gustavo Akira Uekita:** Tanto aí eu eh eu já cadastrei  
**Renan Santos:** E tem tem cadastrão flow também para documentos.  
**Gustavo Akira Uekita:** os eu já tô cadastrando os dois, que é para ingestão,  
**Renan Santos:** Tá  
**Gustavo Akira Uekita:** você só precisa do produto que vai ser autoequid.  
**Renan Santos:** produto.  
**Gustavo Akira Uekita:** E para documentoscopia manager vai ser vai ser o produto e o fluxo autoecity. A autoe  
   
 

### 00:52:11

   
**Renan Santos:** Tá.  
**Gustavo Akira Uekita:** equity.  
**Renan Santos:** E eu não ouvi aí, mas a questão do ID que o Vini falou, vocês já resolveram também, né? O ID do documento da lá.  
**Gustavo Akira Uekita:** Hum.  
**Vinicius Rodrigues:** Tem recurso para isso,  
**Renan Santos:** É essa tesque você faz a mesma lá, V?  
**Renato Filippelli:** S  
**Renan Santos:** Eu faz uma tesque nova de preço?  
**Vinicius Rodrigues:** cara. Eu posso. Ela vai ficar um pouco maior. Dá para Dá para quebrá-la em pelo menos mais duas ali.  
**Renan Santos:** Tá beleza.  
**Vinicius Rodrigues:** Sem problema.  
**Renan Santos:** Mas daí pode seguir nessas aí mesmo, né? Tipo, quebra elas e faz a  
**Vinicius Rodrigues:** Beleza.  
**Renan Santos:** sequência.  
**Vinicius Rodrigues:** B aí uma uma dúvida que o Renato levantou ali no canal é sobre o flow passado na solicitação de intenção de biometria. Esse flow é  
**Gustavo Akira Uekita:** Uhum.  
**Vinicius Rodrigues:** obrigatório?  
**Gustavo Akira Uekita:** Eh, pro caso de vocês, sim.  
**Renan Santos:** Para nós vai ser obrigatório porque o produto vai ser o mesmo do antiga e nova é o que vai diferenciar  
**Gustavo Akira Uekita:** Exato. É o tec.  
**Renan Santos:** offloading.  
   
 

### 00:53:04

   
**Gustavo Akira Uekita:** Exato. Aí vocês vão poder filtrar pelo fluxo. Aí não vai ter que consumir dois eventos de eventos  
**Renan Santos:** Mas aí eu levanto uma dúvida, tá?  
**Vinicius Rodrigues:** Ah,  
**Renan Santos:** A biometria na esteira atual,  
**Gustavo Akira Uekita:** antigos.  
**Renan Santos:** eles estão filtrando pelo fluxo também, que senão eles vão pegar evento de biometria da nossa.  
**Vinicius Rodrigues:** não, não tem. É, teria que fazer, teria que alterar lá  
**Renan Santos:** Tá, tem que falar com eles lá para alterar também. Ou a gente faz ner ali  
**Vinicius Rodrigues:** isso é assim como a gente fez para as políticas.  
**Renan Santos:** também.  
**Vinicius Rodrigues:** Bem, bem rápido. Ah, então quer dizer que eh, então a gente vai criar um flow específico para essa nova esteira, né? Porque, se eu não me engano, lá é low alguma coisa. Lu, Luan, doc. Perfeito.  
**Renan Santos:** Vamos descer.  
**Vinicius Rodrigues:** E aí, você já tá já tá no radar seu também, Gustavo para  
**Gustavo Akira Uekita:** Sim,  
**Vinicius Rodrigues:** criar.  
**Gustavo Akira Uekita:** já estou criando autoecit autoec equity, tanto para documentoscopia quanto para  
**Vinicius Rodrigues:** Perfeito.  
**Gustavo Akira Uekita:** biometria.  
   
 

### 00:53:52

   
**Vinicius Rodrigues:** Ah, tá. A o o o fluxo vai se chamar autoec também para biometria.  
**Gustavo Akira Uekita:** Isso.  
**Vinicius Rodrigues:** Tudo tudo autoec, então, né?  
**Gustavo Akira Uekita:** Auto equity. Auto equity.  
**Vinicius Rodrigues:** Tá beleza. padronizado.  
**Gustavo Akira Uekita:** padronizado.  
**Renato Filippelli:** A gente falou aqui de documentoscopia, mas tem a mesma necessidade biometria de chamar algum outro end point para rodar alguma  
**Gustavo Akira Uekita:** Não, não.  
**Renato Filippelli:** coisa?  
**Gustavo Akira Uekita:** Peometria não tem necessidade. Peometria é totalmente automático. A pessoa terminou a captura, a gente já faz a biometria e já emiti o evento.  
**Renato Filippelli:** A gente não tá ouvindo evento. Você vê um problema  
**Gustavo Akira Uekita:** Hum.  
**Renato Filippelli:** nisso?  
**Gustavo Akira Uekita:** Não, vocês não vão usar o resultado na hora. Opa,  
**Renato Filippelli:** A gente vai chamar uma política que ela em teoria vai bater e validar tudo isso.  
**Gustavo Akira Uekita:** diretamente.  
**Renato Filippelli:** Não nesse momento, talvez um pouco mais para frente da  
**Vinicius Rodrigues:** M.  
**Gustavo Akira Uekita:** Ah,  
**Renato Filippelli:** esteira.  
**Gustavo Akira Uekita:** não tem problema não.  
   
 

### 00:54:42

   
**Gustavo Akira Uekita:** Eh, vai ser eh, como tudo é, a não ser que tenha dado bo aí no Sera, mas aí vocês não teriam passado da etapa, tá?  
**Vinicius Rodrigues:** Угуm.  
**Gustavo Akira Uekita:** por causa que meio que a gente faz no podem para trust para verificar se o se a biometria foi finalizada, análise, então você o cliente ficaria parado ali se tivesse qualquer problema.  
**Renan Santos:** Ah,  
**Gustavo Akira Uekita:** Então,  
**Renan Santos:** o usuário espera análise então de biometria,  
**Gustavo Akira Uekita:** exato. Em biometria, sim.  
**Renan Santos:** tá?  
**Aurelio Saraiva:** É, só que assim é análise, né?  
**Gustavo Akira Uekita:** Então,  
**Aurelio Saraiva:** Não,  
**Gustavo Akira Uekita:** a ser isso,  
**Aurelio Saraiva:** não política, sabe?  
**Gustavo Akira Uekita:** será?  
**Aurelio Saraiva:** Uma análise, mas não uma política,  
**Renan Santos:** Não,  
**Vinicius Rodrigues:** Mas o insumo,  
**Gustavo Akira Uekita:** Exato.  
**Aurelio Saraiva:** tá?  
**Renan Santos:** beleza.  
**Vinicius Rodrigues:** o insumo paraa política é acontece ali.  
**Gustavo Akira Uekita:** Exato.  
**Vinicius Rodrigues:** Perfeito.  
**Renan Santos:** Tá,  
**Gustavo Akira Uekita:** Vai,  
**Renan Santos:** então terminando uma nova categoria aí,  
**Gustavo Akira Uekita:** o cliente vai ficar parado até o insumo tá pronto.  
   
 

### 00:55:31

   
**Renan Santos:** Marcelinho, pro orquestrador. Uma tarefa que começa customer e termina automática. aqui.  
**Vinicius Rodrigues:** Mhm.  
**Aurelio Saraiva:** Não, gente, não mistura não.  
**Renan Santos:** Ah, seria, né, que eu tô usuário. Não, esse é aí o usuário concluío também, porque o Zuário tá esperando em tela. Aí ele que segue  
**Marcelo Rodrigues (Marcelinho):** Ui, é usuário. Na verdade,  
**Renan Santos:** também.  
**Marcelo Rodrigues (Marcelinho):** é que é assim, a semântica dela é upload. O usuário fez upload. São duas coisas diferentes. Aí tem a outra validação, né? É outra coisa. M.  
**Renato Filippelli:** Mhm. M.  
**Guilherme Malinski:** Não.  
**Renato Filippelli:** Desculpa perguntar de novo,  
**Renan Santos:** aqui.  
**Renato Filippelli:** mas perdão, te pular rapidinho, só para não mudar de assunto aqui. Biometria, de fato, a gente não precisa ter um evento para direcionar ou aguardar um evento, um um success ou fa microfrontend já garante que a gente pode chamar política, no caso do sucesso, né? Ó, eu falei os dois,  
   
 

### 00:56:21

   
**Gustavo Akira Uekita:** Assim, no caso do sucesso, quer dizer que a análise já foi feita,  
**Renato Filippelli:** mas  
**Gustavo Akira Uekita:** já foi emitido o evento. Aí pode ter um aí vai para Deis porque aí decisionem o processo e deixa  
**Renan Santos:** Uma uma coisa,  
**Gustavo Akira Uekita:** disponibilizado para política.  
**Renato Filippelli:** eu não sei se se ainda teria que ter algum step nosso para passar paraa próxima etapa para garantir  
**Renan Santos:** Renato,  
**Renato Filippelli:** que Deci finalizou o processo deles pra gente quando chamar a política consiga obter esses dados.  
**Renan Santos:** não precisa porque o usuário espera em tela a biometria, né? Se ele espera em tela, a conclusão da análise não tem o sistema.  
**Gustavo Akira Uekita:** É,  
**Renato Filippelli:** Para mim acho que não é tão ligado assim,  
**Gustavo Akira Uekita:** é,  
**Renato Filippelli:** pelo que eu tô entendendo.  
**Gustavo Akira Uekita:** é que assim, eh, a análise em trust quando finaliza, beleza, a gente passa paraa frente o cliente tá finalizado em trust, emitir meu evento. É isso que acontece. Agora, se o a gente não espera se desce,  
**Renato Filippelli:** M.  
**Gustavo Akira Uekita:** se ouvi o evento e já processou, isso é verdade. A gente não espera se se De já processou o evento com 100%.  
   
 

### 00:57:29

   
**Gustavo Akira Uekita:** Não é para ter um delay grande entre isso, entre essas partes, entre decide o emissão de evento de trust e decisem consumir o evento. Já teve um problema disso, tá? quando decision aumentou muito o tempo de consumo do evento de biometria ou documentoscopia, não vou lembrar de qual dos dois, e não ficou disponibilizado a tempo para política de contrato, mas no geral isso é pop e acontece, mas é extremamente raro.  
**Vinicius Rodrigues:** Mas é é barato do nosso lado fazer isso, né? Assim, teria que criar um step a mais e um consumo por esse tópico aí, mas é uma garantia de que, pô, a informação tá pronta, política de contrato pode ser chamada.  
**Renato Filippelli:** Sì.  
**Vinicius Rodrigues:** Vocês acham que vale esse preciosismo de fazer isso para  
**Aurelio Saraiva:** É,  
**Vinicius Rodrigues:** agora?  
**Aurelio Saraiva:** eu eu esperaria, gente, tá?  
**Vinicius Rodrigues:** Tá bem.  
**Aurelio Saraiva:** Porque assim, a gente coloca muito step ali, a gente talvez a gente começa a se perder no que precisa, o que não precisa, sabe? Eh, assim, eu seguiria assim,  
**Vinicius Rodrigues:** Por  
**Aurelio Saraiva:** se a gente surgir algum problema, cara,  
**Renan Santos:** Eu  
**Aurelio Saraiva:** a gente vai lá e beleza, cria uma step ali no processo, tá?  
   
 

### 00:58:41

   
**Aurelio Saraiva:** De qualquer jeito, a gente sempre tem a política validando o final tudo, tá?  
**Vinicius Rodrigues:** Sim.  
**Renan Santos:** ia perguntar o que o Gui comentou ali. Quer que falar? É justamente isso. Se a política já não valida.  
**Guilherme Malinski:** É, não é, a gente teve um problema parecido paraa carbigata, tá? O tempo tava muito alto lá em Decision do tempo que a carbig data devolvia a informação. E aí isso vinha na política como fonte indisponível, sabe? A gente tentava buscar um resultado que ainda não tava pronto, então isso aí já não passava pra frente lá com isento de vistoria, sabe? E aí a gente resolveu esse problema, né? Com decis diminuindo o tempo e com a car big data. Mas é o que o Gu falou, o que pode acontecer é: "p\*\*\*, a gente fez a biometria, deu sucess lá, chamei a política de contrato, ela vai rodar alguns tempos lá e ser configurado no motor já ela vai tentar acho que três vezes, se eu não me engano, por padrão, chamar as as análises. Se não der certo, ele vai vir fonte ind disponível. Aí a gente pode abrir no detalhe e ver lá com o Fernando de Motor, sabe?  
   
 

### 00:59:38

   
**Guilherme Malinski:** Acho que já tem uma segurança boa pela política. E aí ele barra, né? Fica a fonte disponível, cai na mesa, o pessoal investiga. Tá mutado. Tá muito mutado,  
**Renan Santos:** Aqui vai ser descartado. Se chegar lá a biometria não foi concluída ainda, descarte  
**Guilherme Malinski:** mas é difícil isso acontecer,  
**Renan Santos:** mesmo.  
**Guilherme Malinski:** tá? Hoje mesmo é isso que assim que funciona, tá? Então é,  
**Renan Santos:** Boa. Espero dar o problema. Então vamos seguir  
**Guilherme Malinski:** vai ser pouco caso,  
**Renan Santos:** assim.  
**Guilherme Malinski:** tá? Acho que vai ser menos de um caso lá que a Tati mostrou porque figura tá bem baixo assim no geral.  
**Renan Santos:** É sim, sim. Já mas é que tá, pô. Já foi difícil chegar lá. Se chegar lá e por causa da biometria, cancelar é f\*\*\*, né, cara? Só porque não terminou de um delay,  
**Guilherme Malinski:** Sim.  
**Renan Santos:** alguma coisa. É triste.  
**Guilherme Malinski:** Não,  
**Renan Santos:** Mas enfim,  
**Guilherme Malinski:** perfeito.  
**Renan Santos:** acho que dá para segurar.  
   
 

### 01:00:21

   
**Guilherme Malinski:** Cara, eu queria só aproveitar para tirar uma dúvida que o Aurel e o Gu tá aqui, só para matar mesmo aqui esse ponto. Não sei se vocês têm mais algum desse de biometria e documentoscopia, só para aproveitar e não precisar de outra gente.  
**Vinicius Rodrigues:** Só, só perguntar, eh, já você já definiu a nova step,  
**Renan Santos:** Eu  
**Vinicius Rodrigues:** ô Marcelinho, para essa ação de documentoscopia do backend?  
**Marcelo Rodrigues (Marcelinho):** O Renan já escreveu, né? É o a identity documentad que a gente já tinha e o validation é a nova.  
**Vinicius Rodrigues:** Boa.  
**Marcelo Rodrigues (Marcelinho):** Vai rodar depois.  
**Vinicius Rodrigues:** Tá. Achei beleza.  
**Marcelo Rodrigues (Marcelinho):** É primeiro upload e depois validation.  
**Renan Santos:** só queria aproveitar que nós estamos falando desses dois também antes do Gu mudar de assunto, que acho que é de contrato que ele quer falar ali. Eh, cara, a gente não apeiou na planilha aqui, tá?  
**Vinicius Rodrigues:** M.  
**Renan Santos:** Que documento upload e biometric collecting. Ah, desculpa, biometric tem aqui, tá? É que eu tô na dúvida se biometric collecting tava com esse nome mesmo. Eu não lembrava se era isso, mas acho que era, porque ele tem o error aqui mapeado, só que o upload não tá mapeado o erro, ele só tem paing completed.  
   
 

### 01:01:20

   
**Renan Santos:** Ele deveria ter um error também, né? Não sei se lá para pro orquestrador foi mapeado com erro.  
**Marcelo Rodrigues (Marcelinho):** É, esse é um bom ponto. O collecting ele, apesar dele tá no front, ele pode dar erro ainda, né?  
**Renan Santos:** É, ó, ele tava com painting completed skiped. Skiped eu sei que não tem nem upload, nem collect. Eu vou tirar do meu metric também, tá?  
**Marcelo Rodrigues (Marcelinho):** É o skip.  
**Renan Santos:** Não dá para skipar,  
**Marcelo Rodrigues (Marcelinho):** A gente pode tirar.  
**Renan Santos:** mas ele tem que ter compr,  
**Vinicius Rodrigues:** O,  
**Renan Santos:** né? O de documento upload também, né?  
**Vinicius Rodrigues:** o erro, no caso seria, por exemplo, ultrapassar o máximo de tentativas ali, né? E aí o castrador tem que descartar esse cara, não sei.  
**Renan Santos:** Isso.  
**Marcelo Rodrigues (Marcelinho):** É, é verdade. O upload também vai ter isso aí, porque em teoria qualquer dado. Então é, tirando esses que são texto, né, que aí  
**Renan Santos:** É, o que tem texto não dá para ter, não dá para ter erro teoricamente. É mais que tem de validação, mas eu tô entendendo que valida porque limita, né?  
   
 

### 01:02:15

   
**Renan Santos:** Se eu tentar três vezes vai dar um erro, daí não vai, não vai deixar o usuário tentar mais vezes. É isso, né?  
**Marcelo Rodrigues (Marcelinho):** É porque tem uma microvalidação,  
**Renan Santos:** Se usuário não consegue,  
**Marcelo Rodrigues (Marcelinho):** né,  
**Renan Santos:** é, se o usuário não consegue seguir,  
**Marcelo Rodrigues (Marcelinho):** da  
**Renan Santos:** aí teria  
**Marcelo Rodrigues (Marcelinho):** experiência.  
**Renato Filippelli:** Deixa eu só ajudar a direcionar Gu Gustavo, a Kira. Eh, um error, se passar de três validações que a BU tá mandando,  
**Gustavo Akira Uekita:** Uhum.  
**Renato Filippelli:** ele gera um evento on faed ou um error.  
**Gustavo Akira Uekita:** Que olha,  
**Renato Filippelli:** Ah.  
**Gustavo Akira Uekita:** eh, eu não lembro como tá no CJ, tá? Como tá feito, fazendo lá,  
**Marcelo Rodrigues (Marcelinho):** Oh.  
**Gustavo Akira Uekita:** porque eu não mexi nessa parte. Mas assim, o que que acontece? Hoje a gente inspira a gente inspira a ingestão, a gente mantém ela como inspirado e a gente sobe o e a gente sobe o resultirado. Inspirado. Isso no eu tô falando do microfront, tá?  
   
 

### 01:03:07

   
**Renato Filippelli:** Microfront change tem esse status de espirado inspirado não só por  
**Gustavo Akira Uekita:** Isso. Temos essa status de inspiração.  
**Renato Filippelli:** tempo, pode ser também por quantidade.  
**Gustavo Akira Uekita:** Isso em documentoscopia, em documento ingesto, desculpa.  
**Renato Filippelli:** Então,  
**Renan Santos:** E se o cliente,  
**Renato Filippelli:** em  
**Renan Santos:** eu posso fazer uma nova solicitação,  
**Renato Filippelli:** do  
**Gustavo Akira Uekita:** É,  
**Renan Santos:** uma nova inestão.  
**Gustavo Akira Uekita:** se vocês podem sim chamar Trust de novo para criar uma nova ingestão. Sem problema.  
**Renato Filippelli:** Mas aí acho que é a regra era do se a gente quer fazer isso por conta de risco, tem tudo isso aí. Mas assim,  
**Gustavo Akira Uekita:** Exato.  
**Renato Filippelli:** o status, pelo que eu tô entendendo, documentad error, tem o  
**Gustavo Akira Uekita:** É, a gente lançou o evento, a gente lançou o um result de expired.  
**Renato Filippelli:** expired.  
**Gustavo Akira Uekita:** Eu não sei como ficou. para pro próprio widget para subir, né? Por causa que a gente sobe do microfrontend como expired e aí o widget vê como ele passa para cima. Eh,  
**Renato Filippelli:** E o dia do biometт.  
   
 

### 01:04:03

   
**Gustavo Akira Uekita:** de de biometria é um pouquinho diferente por causa que biometria ele quando ele passa do limite de tentativas ele é  
**Renan Santos:** Não,  
**Gustavo Akira Uekita:** rejeitado, ele fica como rejected atualmente.  
**Renan Santos:** nem erro, nem direto da música.  
**Gustavo Akira Uekita:** Eh, é uma coisa que a gente tá mudando em que vai mudar em trusth, tá? Eu mapei essa mudança de de por tentativas tá só inspiração, não rejeição, mas por enquanto ainda é o é o comportamento.  
**Marcelo Rodrigues (Marcelinho):** Então, se a gente tomar cuidado aqui, se a gente colocar rejected, a gente tá dando dica pro paraa pessoa que o status é rejeitado, né? Se alguém for fraudar,  
**Gustavo Akira Uekita:** Sim.  
**Marcelo Rodrigues (Marcelinho):** porque esse step aí de todo step de customer vai pro front. Aí não sei se vale a gente deixar genérico, erro mesmo e tratar. É, exatamente. Aí a gente treina.  
**Renan Santos:** É por isso que eu até falei, cara, a gente não quer por tentativa, talvez ali deveria passar, entendeu? É que eu tô tô na dúvida do que que é uma tentativa de biometria. O que que a gente considera uma tentativa?  
   
 

### 01:05:14

   
**Renan Santos:** Tipo, botei o rosto de um minuto, eu tentando encaixar o rosto, não foi. Aí ele falou: "Cara, erro, tenta, começa de novo o processo." Isso é um erro mesmo.  
**Gustavo Akira Uekita:** Sim,  
**Renan Santos:** Eu posso fazer isso cinco vezes. Agora se ele pegar e ver,  
**Gustavo Akira Uekita:** sim,  
**Renan Santos:** cara, você é o Guilherme, você não é o Renan, ele vai me dar um erro também.  
**Gustavo Akira Uekita:** não rejeitad direto.  
**Renan Santos:** Ele dá o rejo. Então, em teoria se  
**Marcelo Rodrigues (Marcelinho):** Mas assíncrono, né? Mas assíncrono, né?  
**Gustavo Akira Uekita:** E isso,  
**Marcelo Rodrigues (Marcelinho):** Ele vai aceitar  
**Renan Santos:** for  
**Gustavo Akira Uekita:** ele já vai para, ele vai aceitar,  
**Marcelo Rodrigues (Marcelinho):** agora.  
**Gustavo Akira Uekita:** vai passar para análise e aí a análise vai rejeitar o  
**Renan Santos:** tá, então sem problema.  
**Gustavo Akira Uekita:** cargo.  
**Renan Santos:** Se ele passar, tá OK.  
**Guilherme Malinski:** Yeah.  
**Renan Santos:** E o erro OK também porque é erro de tentativa. A pessoa não sabe que é fraude. Ela errou porque ela botou a cara errada ali ou botou a cara do cachorro.  
   
 

### 01:05:52

   
**Renan Santos:** Boa.  
**Vinicius Rodrigues:** A gente a gente captura mesmo,  
**Renan Santos:** Aí o É aí o meu problema no front,  
**Vinicius Rodrigues:** né?  
**Renan Santos:** tá? Quando dá erro de cinco tentativas, o front vai receber isso como expired. Não sei se eu travei, que eu vi congelar um pouquinho a cara de vocês. Ah, então acho que é o front quando ele dá esses cinco erros, deu cinco erros, ele vai retornar como expired da biometria. Acho que é obstáculo que tá trabalhando. A gente pode ver a S também daí se quiser puxar outro assunto até o Gustavo normalizar ali,  
**Guilherme Malinski:** Mano, é muito rápido.  
**Renan Santos:** Mas  
**Guilherme Malinski:** É só para matar aqui mesmo. Ô Aurélio, a gente tá desenvolvendo lá renda e residência para validação automática. E aí a nossa dúvida é na renda, não vou falar da residência que é melhor. Na residência o cliente ele pode enviar tanto uma conta da TV, da luz, da água, do gás, dados móveis, ele pode enviar qualquer coisa em formalização para que comprove que é o endereço dele mesmo. A gente precisa fazer essa tabulação para salvar lá em docums. Só posso ou pra gente só putz, eu tô enviando uma residência, não importa se é conta de luz, de água.  
   
 

### 01:07:14

   
**Guilherme Malinski:** É tranquilo isso. A gente tem que tá do lado.  
**Aurelio Saraiva:** Só não pode ser só retência mesmo.  
**Guilherme Malinski:** p\*\*\*,  
**Aurelio Saraiva:** Não precisa,  
**Guilherme Malinski:** que  
**Aurelio Saraiva:** não precisa colocar todas as classificação não,  
**Guilherme Malinski:** bom.  
**Aurelio Saraiva:** porque a gente não consegue saber, sabe, todos os cenários.  
**Guilherme Malinski:** p\*\*\* que bom,  
**Aurelio Saraiva:** No Brasil a gente tem 100 tipo de forma de residência  
**Guilherme Malinski:** né? Então, senão fodeu. Nossa, senão fodeu porque a gente tava tentando até fazer no front end lá as p\*\*\*,  
**Aurelio Saraiva:** diferente.  
**Guilherme Malinski:** vou enviar a luz para tentar mitigar um pouco, mas já que não precisa, pra gente é muito melhor,  
**Aurelio Saraiva:** Não, não.  
**Guilherme Malinski:** até porque se a gente for usar perfeito.  
**Aurelio Saraiva:** Só o tipo documento já já ajuda.  
**Guilherme Malinski:** Maravilha.  
**Aurelio Saraiva:** Ja.  
**Guilherme Malinski:** p\*\*\*, salva muito isso daí já. Show de bola. Era só isso. Até o Gu vai ficar feliz porque a SDCA certa que vai validar isso para tirar a foto na hora, ela não permite subir documento não estruturado.  
   
 

### 01:07:57

   
**Guilherme Malinski:** Só que se a gente informar, p\*\*\*, o cara vai enviar uma renda, não importa qual seja,  
**Gustavo Akira Uekita:** Alô,  
**Guilherme Malinski:** pra gente já mata também,  
**Gustavo Akira Uekita:** alô.  
**Guilherme Malinski:** sabe? E aí, Gu, voltou?  
**Gustavo Akira Uekita:** Opa,  
**Aurelio Saraiva:** Fechou.  
**Guilherme Malinski:** Show.  
**Gustavo Akira Uekita:** voltei. Caiu  
**Renato Filippelli:** Cara, acho que é isso.  
**Renan Santos:** Gustavo, a dúvida era do front lá se ele consegue identificar se foi inspirado por tempo ou inspirado por erro.  
**Gustavo Akira Uekita:** Eh, por tempo ou por erro? Sim, por tempo. Por tempo e por erro a gente inspira em documentoscopia, né? na parte de ingestão, na parte de de biometria, não. A gente só por tempo atualmente e dá rejeitado quando é por tentativa.  
**Renan Santos:** Boa. Diferente. Só dá para diferenciar aí. Teria que ver só quando for pegar Renato e como que a gente identifica certinho ali. Aliás,  
**Aurelio Saraiva:** M.  
**Renan Santos:** nin é o fronte, né? Com mate lá depois.  
   
 

### 01:08:52

   
**Renato Filippelli:** É o front,  
**Renan Santos:** Tem com o Mateus  
**Renato Filippelli:** é a função automágica lá.  
**Renan Santos:** depois.  
**Renato Filippelli:** Auto um success, um rejected, sei lá.  
**Vinicius Rodrigues:** M.  
**Renan Santos:** É, tem que pegar esses status do callback e mapear certo qual que vai ser o status lá, porque acho que isso não tava muito detalhado na tesquec de da parte front ali, tá? Eh, e aí a reação do orquestrador, se for, se for onde identificar que tá inspirado, como que a gente a gente trataria como error, né? Eu colocaria lá identicar uma nova? tinha comentado, tinha comentado sobre isso, é que é que se tivesse, que você tinha falado, Renato, né, botar 30 dias ali, dá para botar 30 dias, né, para inspirar uma intenção. até resolve esse problema de inspirado, não vai espirar, tipo, se se durar 30 dias a intenção, é o tempo que a ficha dura normalmente mesmo pras  
**Renato Filippelli:** É, na verdade me preocupa essa decisão porque em novo consignado, quem decide quanto tempo dura a proposta é análise de crédito, é o time de motores. Mas conversando com o Vini em alto refim, se eu não me engano, tá 36 horas.  
   
 

### 01:10:01

   
**Renato Filippelli:** Hoje acho que a gente poderia manter. O que vai acontecer do nosso lado é que se não tem, se a biometria tá inspirada a nível de back end, ele e a gente nem disponibiliza pro microfrontend e ele já cria um novo uma nova intenção se ele entrar na  
**Aurelio Saraiva:** É,  
**Renato Filippelli:** esteira.  
**Aurelio Saraiva:** poderia ser 24 horas que deria igual.  
**Renan Santos:** Entendi. Vai refazer tensão.  
**Renato Filippelli:** Sim.  
**Renan Santos:** Beleza, então não tem problema. Eh, aí o Vini deu a ideia de fazer um validation paraa biometria também. A gente faria isso agora também ou não  
**Renato Filippelli:** Não, acho que a política já garante.  
**Renan Santos:** precisa.  
**Renato Filippelli:** É como a gente conversou, vai dar tam ali,  
**Vinicius Rodrigues:** Eh,  
**Renato Filippelli:** mas tá dentro da do escopo da política.  
**Aurelio Saraiva:** É o o de o de biometria, né? É que assim, a gente não controla a política que roda, se eu não me engano, tá? Ela roda, ela roda sozinha.  
**Vinicius Rodrigues:** sim.  
**Aurelio Saraiva:** Então por isso que ela não tá dentro do nosso processo aqui, tá? Mas algum momento a gente vai ter que voltar lá pro componente de biometria, né?  
   
 

### 01:10:58

   
**Aurelio Saraiva:** E desacoplar isso, né? Eh, e permitir com que a BU escolha o momento que ela quer executar. Aí sim vai pôr questadora, né?  
**Renan Santos:** Tá, vai ser o futuro, né?  
**Aurelio Saraiva:** E é futuro.  
**Renan Santos:** E entra lá no entrar lá no WordP.  
**Aurelio Saraiva:** Isso por enquanto a resposta era que é só a coleta é o suficiente,  
**Renan Santos:** Bom,  
**Aurelio Saraiva:** né?  
**Renan Santos:** e entrando no roadmap do tipo de trust ali pro futuro eles decidirem quando que eles vão conseguir fazer isso. E a gente adapta aqui, tá?  
**Vinicius Rodrigues:** Так.  
**Renan Santos:** Beleza, galera. Acho que fechamos. Então,  
**Aurelio Saraiva:** Se  
**Renan Santos:** espero que o resumo seja bom aqui da para simplificar, mas em teoria uma tesca a mais que o Vini vai puxar. O Gustavo já tá com as tesques dele ali também já para colocar o o flow e o e o product ali para ter muito mais.  
**Marcelo Rodrigues (Marcelinho):** E mais uma para mim do orquestrador.  
**Renan Santos:** Ah, você tem que criar no questionador também lá.  
**Marcelo Rodrigues (Marcelinho):** Isso. Vou puxar aqui só  
**Renan Santos:** Beleza, fechamos então.  
   
 

### 01:11:47

   
**Vinicius Rodrigues:** Beleza.  
**Renan Santos:** Valeu, obrigado, pessoal, pelo ajudo.  
**Marcelo Rodrigues (Marcelinho):** uma curiosidade rápida que vocês estavam falando lá do nome lá atrás, né?  
**Vinicius Rodrigues:** Угуm.  
**Marcelo Rodrigues (Marcelinho):** Já vi vários casos na esteira de autoecit atual que a pessoa cadastra o CPF do pai e coloca o nome dela ou do marido, o nome dela. Aí via sempre bagunçado lá, maior bagaceira para arrumar depois desse cadastro.  
**Aurelio Saraiva:** É, esse é os casos que é,  
**Marcelo Rodrigues (Marcelinho):** Mas é raro.  
**Aurelio Saraiva:** esse é os casos que aparece que a pessoa pede empréstimo no nome do de outra  
**Renan Santos:** Você  
**Marcelo Rodrigues (Marcelinho):** É,  
**Aurelio Saraiva:** pessoa.  
**Marcelo Rodrigues (Marcelinho):** então ele não ia nem pro maldade. Ah, que não sabia como que é, não sei o quê. Fica falando assim, né?  
**Aurelio Saraiva:** É sempre dulinha, né?  
**Marcelo Rodrigues (Marcelinho):** É,  
**Renan Santos:** só tem certeza que é fraude depois que o dinheiro cai pra pessoa errada e a pessoa certa reclama, né, cara?  
**Marcelo Rodrigues (Marcelinho):** só depois que  
**Renan Santos:** Até lá não é fraude. Até lá pode ter dúvida.  
   
 

### 01:12:34

   
**Marcelo Rodrigues (Marcelinho):** valida  
**Renan Santos:** Ah, eu errei,  
**Aurelio Saraiva:** Olha  
**Renan Santos:** putz, foi sem querer. Não sabia que até depois, na verdade, pode o cara falar isso. Não sabia que eu não podia pegar,  
**Marcelo Rodrigues (Marcelinho):** renome a conta bancária.  
**Renan Santos:** não podia pegar empréstimo no nome da minha mãe. Não sabia que a lei não permite. Não sei se a lei permite também. É isto. Boa. Obrigado, pessoal.  
**Aurelio Saraiva:** só,  
**Renan Santos:** Então,  
**Aurelio Saraiva:** eh, já que acabou aí,  
**Renan Santos:** tá  
**Aurelio Saraiva:** compartilhar o negócio rapidinho aqui.  
**Renan Santos:** bom.  
**Aurelio Saraiva:** Olha o que o cor que tem tem feito aí. Olha só. Peguei aquela planilha ali, ó, de steps, né? E pedi para ele arrumar aqui. Olha só, ele organizou para mim, ó, visualmente, cara, toda aquela planilha lá que de step,  
**Marcelo Rodrigues (Marcelinho):** Caramba, hein?  
**Aurelio Saraiva:** dependências e tudo mais. Ó,  
**Marcelo Rodrigues (Marcelinho):** Olha que top.  
   
 

### 01:13:19

   
**Marcelo Rodrigues (Marcelinho):** Um doser, ó, cara. Certinho,  
**Vinicius Rodrigues:** Caramba,  
**Marcelo Rodrigues (Marcelinho):** cara.  
**Aurelio Saraiva:** ele construiu, cara. construi um HTML do zero com  
**Marcelo Rodrigues (Marcelinho):** completo.  
**Aurelio Saraiva:** tudo.  
**Vinicius Rodrigues:** pô. Até o até os emo emoji não, os segurinha ali, né?  
**Aurelio Saraiva:** É, não, ele botou as figurinhas, ó,  
**Renan Santos:** Já  
**Aurelio Saraiva:** só de cliente automático.  
**Vinicius Rodrigues:** Tudo.  
**Aurelio Saraiva:** Eh, backofice você não tem porque a gente não tem nenhuma.  
**Renan Santos:** já na documentação lá, cara. Eu acho que eu cheguei a criar. Deixa eu ver se eu acha o link aqui. O f\*\*\* é que tá mudando, cara. Na verdade, deixa quieto,  
**Vinicius Rodrigues:** Uff.  
**Renan Santos:** porque alterei a planilha agora. A documentação que eu fiz já tem que alterar também porque a conta da verdade hoje é a planilha aqui. Mas é lá é textual, tá? Fiz cunha também, mas textual.  
**Renato Filippelli:** E como você fez isso aí, Oralho? Foi  
   
 

### 01:13:59

   
**Aurelio Saraiva:** Eh, usando o cork,  
**Renato Filippelli:** Ш.  
**Renan Santos:** É aquele que o Ronaldo falou cedo,  
**Aurelio Saraiva:** né?  
**Renan Santos:** Renato, queria chegar um e-mail pra gente, acreditar a testar.  
**Marcelo Rodrigues (Marcelinho):** Já chegou e-mail  
**Aurelio Saraiva:** Eh,  
**Renan Santos:** Já chegou o e-mail?  
**Aurelio Saraiva:** isso é o code cork ali,  
**Marcelo Rodrigues (Marcelinho):** aí.  
**Renan Santos:** É.  
**Aurelio Saraiva:** assim, aí você instala, né? Eh, é o Geminai GPT desktop aqui. E aí você, aí eu subi só o o CSV, né, da planilha e pedi para ele criar uma representação visual de tudo, todo o conteúdo, né, e assim ele criou por conta própria,  
**Marcelo Rodrigues (Marcelinho):** Ele entendeu tudo, né? Sozinho, sem  
**Aurelio Saraiva:** entendeu?  
**Renato Filippelli:** Mas ele ele entendeu que documentoscopia precisa reagir a um evento backend ou  
**Marcelo Rodrigues (Marcelinho):** contexto.  
**Aurelio Saraiva:** Tudo sem contexto ou se  
**Renato Filippelli:** não?  
**Aurelio Saraiva:** tiver lá para Lilia, se tiver na planilha vai,  
**Renato Filippelli:** Já pensou?  
**Aurelio Saraiva:** né?  
**Marcelo Rodrigues (Marcelinho):** Caramba.  
   
 

### 01:14:44

   
**Renato Filippelli:** Boa.  
**Marcelo Rodrigues (Marcelinho):** É,  
**Aurelio Saraiva:** Mas eh,  
**Marcelo Rodrigues (Marcelinho):** mas o Gimin  
**Aurelio Saraiva:** cara, o negócio é bem interessante pra gente levar, por exemplo, às vezes a gente tem alguns documentos que são complexos, sabe, de compreender e às vezes e a gente pode pegar isso aí na no corque ali, né, e pedir para ele quear uma representação temporária só para participar de alguma reunião, discutir, né? E depois a gente segue na planilha, né?  
**Marcelo Rodrigues (Marcelinho):** E o que é legal que ele colocou ordem de dependência, né? Ó que top, ó.  
**Aurelio Saraiva:** É, eu pedi,  
**Marcelo Rodrigues (Marcelinho):** É um depois do outro, depois do outro,  
**Aurelio Saraiva:** eu pedi para ele seguir a Eu pedi para ele seguir a workflow,  
**Marcelo Rodrigues (Marcelinho):** né? Ó lá.  
**Aurelio Saraiva:** né?  
**Marcelo Rodrigues (Marcelinho):** Todas aquelas são em paralelo, ó. Aí espera o approved para depois parar o de baixo ações do cliente.  
**Aurelio Saraiva:** É, tá aqui, ó, todas aqui, ó, todas a profit para começar de baixo. Ações do cliente rodam em paralelo, né?  
   
 

### 01:15:29

   
**Aurelio Saraiva:** Todos os step completed. Então aí vai paraa formalização e aí tem  
**Renato Filippelli:** Posso causar para variar?  
**Aurelio Saraiva:** hã vai,  
**Renato Filippelli:** Posso causar para variar? OTP, o TP ele tem que ser obrigatório antes de ir paraa biometria,  
**Aurelio Saraiva:** né?  
**Renato Filippelli:** né? Ou não necessariamente?  
**Aurelio Saraiva:** Não é não é obrigatório, não é uma  
**Renan Santos:** Ele faz parte do work flow que a gente montou para BU,  
**Aurelio Saraiva:** dependência.  
**Renan Santos:** mas não é uma dependência necessariamente ali. Aliás, o ATP não é uma dependência do modo geral, né? Tipo,  
**Aurelio Saraiva:** Ok.  
**Renato Filippelli:** É,  
**Renan Santos:** é mais  
**Renato Filippelli:** novo consignado, a gente depois do aceite de proposta a gente de fato validava se o usuário tinha acesso  
**Renan Santos:** de  
**Renato Filippelli:** ao aos dados dele ali do  
**Renan Santos:** Isso, mas ele mas eu não preciso ser obrigatoriamente depois da oferta.  
**Renato Filippelli:** OTP.  
**Renan Santos:** Eu posso fazer isso em qualquer momento, né?  
**Renato Filippelli:** Isso para biometria, bom, não tem diferença, né? É só mais uma validação assim.  
**Renan Santos:** É, se a biometria fosse, por exemplo, um link por e-mail, aí era obrigatório, como é o caso do contrato, contrato lá de vocês, vocês mandam por e-mail, então obrigatoriamente antes do contrato vocês deveriam ver se a pessoa tem acesso e-mail. Também faz sentido, mas para biometria, como é em tela, da quantos pela não tem tanta necessidade. Mesma coisa telefone, tipo, ah, se o teu comercial se comunica por telefone com a pessoa. Talvez seja mais interessante você fazer uma TP antes para saber se o telefone ela tem acesso antes de jogar WhatsApp,  
**Renato Filippelli:** Так.  
**Renan Santos:** no caso, não sei como é que o TP faz ali, se ele manda um WhatsApp, um SMS, mas você poderia ter essa confirmação antes de mandar para comercial para você não não ter trabalho adicional.  
**Aurelio Saraiva:** É, o ponto é que precisa estar autenticado, só tá, Renato? Só que aí a diferença é, eu posso dar outicado onde eu fiz uma confirmação de ATP, uma ou autenticado sem uma confirmação de OTP, né? Só isso.  
**Renato Filippelli:** O 100 seria como um jaquisition lá do  
**Aurelio Saraiva:** É, já que existe, né?  
**Renato Filippelli:** Lan,  
**Aurelio Saraiva:** Quando chega no nosso LF ali e a gente não faz OTP, né? Eu tô autenticado sem OTP,  
**Renato Filippelli:** rapaz.  
**Aurelio Saraiva:** né?  
   
 

### A transcrição foi encerrada após 01:17:44

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr