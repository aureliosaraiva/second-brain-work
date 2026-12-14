# **ð Observações**  

 dez. 3, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjEyMDNUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?usp=drive_web&tab=t.ikv3lz3zkwhw) 

  
  

### **Resumo**

Revisão de processos da esteira e ajustes de crédito e endereços com realocação de equipe  
  
**Ajustes de Crédito e Fluxos**  
A cadeia de reanálise bloqueará a edição de dados enquanto a validação de renda roda em paralelo. O time definiu ocultar a calculadora durante a análise para evitar ofertas inválidas.  
  
**Tratamento de Endereços Incompletos**  
A equipe aceitará leads sem número para exigir comprovação posterior e evitar descartes indevidos. A sincronização do endereço de licenciamento ocorrerá após a finalização da política de contrato.  
  
**Realocação e Suporte Técnico**  
As atividades da squad de modernização de home foram pausadas temporariamente por incertezas de negócio. Novos desenvolvedores receberão suporte e documentação para mitigar lacunas no domínio Auto.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Tratativa para leads com endereço incompleto** A proposta de aceitar leads com endereço incompleto obrigando a comprovação de residência foi discutida, mas pendências sobre a obrigatoriedade de dados como o CEP foram deixadas para validação com o time de negócio.

  

## **Alinhada**

  - **Restrição de permissões para criação de steps** Ficou alinhado restringir a criação de steps na Lap apenas para produtos autorizados e grupos específicos para evitar bypass na esteira.
  - **Realização de teste de remoção de fallback** Ficou acordado subir o código sem fallback para descartes de leads por um período de teste de uma semana.
  - **Travamento da calculadora durante análise de crédito** Ficou acordado esconder a calculadora e bloquear a edição de dados enquanto a análise de crédito estiver em andamento.
  - **Realocação de equipe para times de orquestração** Ficou decidido pausar a modernização de home e realocar os profissionais para apoiar os times de Orquestração e CJ2.
  - **Momento de sincronização do endereço de licenciamento** A sincronização do endereço do cliente para o endereço de licenciamento do asset deve ocorrer apenas após a finalização da política de contrato, independentemente do status de aprovação.
  - **Tratamento de número opcional na análise** Os atributos de análise de contrato devem tratar o número do endereço como opcional.
  - **Substituição do log de descarte** O log de descarte deve ser substituído por uma métrica para rastrear leads que entram com endereço incompleto.

  
  

### **Próximas etapas**

  - \[Gustavo Bertolino\] Mapear Ajustes: Mapear os ajustes da esteira alinhados em conversas com os times comercial e de crédito.
  - \[O grupo\] Aprovar PR: Aprovar o último PR do stack de esteira para permitir a continuidade dos ajustes.
  - \[Marcelo Rodrigues (Marcelinho)\] Revisar IA: Revisar a solução de IA do backoffice para entender as alterações realizadas no projeto.
  - \[Vinicius Rodrigues\] Alterar Backoffice: Alterar o backoffice para utilizar a referência da esteira LAP na exibição da renda confirmada.
  - \[Vinicius Rodrigues\] Preparar Refluxo: Preparar o fluxo de reanálise de crédito para suportar a capacidade de lidar com refluxos.
  - \[Vinicius Rodrigues\] Enviar Release: Enviar release no canal de comunicação informando sobre as mudanças no fluxo de edição de renda confirmada.
  - \[Renan Santos\] Agendar Reunião: Agendar reunião com o time de crédito para alinhar questões sobre alçada e política de preços.
  - \[Gustavo Bertolino\] Redesenhar Fluxo: Refazer o desenho do fluxo da nova cadeia para contemplar as mudanças de alinhamento recente.
  - \[Renan Santos\] Atualizar escopo LAP: Solicitar que a analista inclua todos os dados de endereço, além do número, como requisitos na criação da LAP.
  - \[Renan Santos\] Consultar regras de negócio: Verificar com o setor de negócios se leads com dados de endereço incompletos, incluindo ausência de CEP, devem ser descartados ou prosseguir.
  - \[Renan Santos\] Implementar bloqueio CJ Tools: Integrar a tarefa 549 para impedir a aprovação manual de tarefas quando o endereço do cliente não estiver completo.
  - \[Renan Santos\] Comunicar time de Trust: Informar a equipe de Trust sobre a responsabilidade de validar a completude do endereço caso optem pela automação da checagem de comprovante de residência.
  - \[Renan Santos\] Atualizar artefato: Atualizar o artefato do projeto seguindo as novas regras de endereço e logs.
  - \[Renan Santos\] Solicitar aprovação: Solicitar a autorização do épico junto ao responsável.
  - \[Renan Santos\] Criar épico: Solicitar a criação do épico após a conclusão da revisão do artefato.
  - \[O grupo\] Apoiar novo membro: Prestar suporte e compartilhar contexto técnico com o novo integrante Léo.
  - \[Gustavo Bertolino\] Reunir para revisão: Agendar uma reunião com o time à tarde para validar o desenho da solução ajustada.

  
  

### **Detalhes**

**Restrição de Permissionamento na LAP**: Marcelo Rodrigues (Marcelinho) propôs funilar o permissionamento na LAP, habilitando inicialmente apenas para autoact e restringindo a criação de step para internal client, consultant, Projecttec ou Prodtec ([00:03:16](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.wu6i9ohvprl5)). Ronaldo Dias questionou se o controle de acesso seria por grupo associado ao token, ao que Renato Filippelli e Marcelo Rodrigues (Marcelinho) confirmaram que o Kong possui a funcionalidade para restringir por grupo de e-mail, aumentando a segurança contra vulnerabilidades ([00:07:22](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.o4gfmtr4efn5)). Marcelo Rodrigues (Marcelinho) defendeu manter o acesso o mais restrito possível, abrindo novos PRs conforme novas necessidades surgirem ([00:06:17](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.i83pdp18lpgb)).

-----

**Ajustes na Cadeia de Reanálise de Crédito e Reprecificação**: Gustavo Bertolino informou que enviará o PR da nova cadeia e ajustará o fluxo conforme alinhamento com comercial e crédito, especificando que a cadeia de reanálise bloqueará a edição de dados. Qualquer edição de renda liberará a etapa de reprficação em paralelo, sem a necessidade de rodar a validação de renda simultaneamente ([00:08:16](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.m13mvtviw6x8)). Marcelo Rodrigues (Marcelinho) comentou que revisará a solução de IA do BFF e alinhará os PRs com Vinicius Rodrigues para manter o fluxo correto ([00:11:49](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.ijgsgvnyvj9j)).

-----

**Atualizações de Testes e Desenvolvimento da Esteira**: Mariana Munari concluiu os ajustes e testes em stage para enviar as alterações para frente ([00:11:49](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.ijgsgvnyvj9j)). Mateus Alcova realizou o merge do Creditas Lab para desbloquear Vinicius Rodrigues e testou o step de comprovante de renda automática, observando que os testes caíam na esteira antiga devido à idade menor que 50 anos e ao preenchimento manual do lead form. Marcelo Rodrigues (Marcelinho) lembrou que o fallback do legado pode ocorrer caso o sistema caia ([00:12:54](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.fzspcjn69e8n)).

-----

**Teste de Remoção de Fallback no Descarte de Leads**: Renan Santos detalhou o PR em code review para remover o código de fallback por um período de teste de uma semana, atendendo à solicitação da Tati para evitar descartes incorretos ([00:14:56](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.5em7io7g3k0m)). Mateus Alcova questionou se a engenharia realiza descartes direcionados à esteira antiga, ao que Renan Santos explicou que alguns cenários, como garantidores não donos, justificam o descarte ([00:16:55](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.308hkpw0m0jb)). Renan Santos planeja subir o código logo após a daily, caso nenhum problema seja identificado ([00:17:49](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.nej2cgssk4my)).

-----

**Falta de Estrutura Unificada de Motivos de Descarte**: Marcelo Rodrigues (Marcelinho) alertou que a LAP carece de uma estrutura unificada de motivos de descarte, encontrando-se espalhados por diversas análises ([00:17:49](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.nej2cgssk4my)). Renan Santos confirmou que já havia comentado sobre o ponto com a Tati e ressaltou que, embora o embargo em si possa não ser necessário imediatamente, a estrutura de motivos de descarte é essencial, embora ainda não tenha sido discutida a forma de implementação ([00:18:55](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.33hzg71ah6vr)).

-----

**Atualizações de Renda Confirmada e Refluxo**: Vinicius Rodrigues enviou para Doni a alteração no backoffice para exibir a renda confirmada usando a referência da LAP, preparando a task para lidar com o refluxo e habilitar o fluxo de edição de renda confirmada ([00:18:55](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.33hzg71ah6vr)). Marcelo Rodrigues (Marcelinho) e Vinicius Rodrigues discutiram os pontos de desenvolvimento, concluindo que o step de comprovante de renda automática gera warning por ora e que a mesa utiliza a renda informada enquanto a reanálise de crédito não exige novas ações imediatas ([00:20:06](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.wp3si50fzwo)).

-----

**Brainstorming e Inversão da Análise de Crédito**: Gustavo Bertolino e Marcelo Rodrigues (Marcelinho) resumiram o brainstorm intensivo realizado, definindo que a análise de crédito rodará antes e que a edição de renda reabrirá em paralelo a validação de renda e a escolha da oferta ([00:21:01](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.19r4pschufes)). Marcelo Rodrigues (Marcelinho) detalhou que a sequência executará o proposal plan e o proposal choice ([00:22:04](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.og8pdqs5thhw)).

-----

**Travas da Calculadora e Edição de Dados**: Vinicius Rodrigues apontou a necessidade de esconder a calculadora durante a análise de crédito para evitar que o cliente visualize ofertas inválidas ([00:22:53](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.yrjsgg4rg8gp)). Gustavo Bertolino e Marcelo Rodrigues (Marcelinho) argumentaram que manter a calculadora aberta para o backoffice e ocultar a oferta enquanto a validação de renda roda simplifica o escopo ([00:23:49](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.s6j8eh3lvd0t)). Ronaldo Dias sugeriu bloquear apenas o botão de cálculo ou exclusão de proposta e impedir a edição de dados propostos se houver pendências na análise de crédito ([00:28:06](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.66eukxyjimy2)).

-----

**Ajustes Finais sobre Refluxo e Ocultação de Ofertas**: Vinicius Rodrigues e Marcelo Rodrigues (Marcelinho) alinharam que, em caso de refluxo gerado por divergência na validação de renda, a mensagem informando a impossibilidade de confirmar a renda aparecerá para o usuário ([00:25:59](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.nhw6j4ukhvwe)). Gustavo Bertolino mapeou as regras para garantir o bloqueio da edição de dados e a ocultação da calculadora durante a execução da análise de crédito ([00:27:18](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.sbtkw6qkgfje)).

-----

**Realocação de Equipe para Orquestração e CJ2**: Ronaldo Dias comunicou a pausa temporária nas atividades da squad de modernização de home devido a incertezas de negócio, visando evitar retrabalho. Como resultado, Renato Filippelli retornará para atuar em orchestration e contracts, enquanto Leonardo Willers e Marson serão realocados para apoiar em CJ2, com comunicação oficial prevista para a daily seguinte ([00:29:03](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.32un19kl5n60)).

-----

**Alçada de Crédito e Integração com Motores**: Marcelo Rodrigues (Marcelinho) e Renan Santos discutiram o processo de alçada de crédito, abordando a necessidade de uma nova política baseada no valor para evitar chamadas excessivas à calculadora ([00:32:19](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.tvnaywgxh5gc)). Ronaldo Dias sugeriu utilizar o valor máximo aprovado ou o limitador baseado no LTV, enquanto Renan Santos propôs usar o valor do veículo menos o LTV máximo como referência inicial ([00:33:10](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.h42cvr844rlm)). Marcelo Rodrigues (Marcelinho) mencionou a existência de um assunto paralelo sobre política considerando o preço para atender a auditorias do Banco Central, sugerindo tratar ambos os temas em um fórum conjunto com Lilian ou Flávio ([00:34:45](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.vl6p6anhe3kc)).

-----

**Apresentação do Épico para Tratamento de Endereços Incompletos**: Renan Santos apresentou o épico para tratar leads com endereço incompleto na LAP, explicando que atualmente ocorre descarte por falta de número devido a falhas internas ou B2B ([00:36:25](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.fs04ubn2ydlt)). A solução proposta consiste em aceitar o lead sem número, forçando a comprovação de endereço para que o formulário complemente os dados faltantes, além de exigir o endereço completo na análise manual do CJ Tools ([00:37:20](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.fvzr8lj75i5k)) ([00:43:39](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.rxa1n9u4jn5n)).

-----

**Validação de Endereço e Tratamento de CEP na LAP**: Gustavo Bertolino, Vinicius Rodrigues e Renan Santos debateram se a política de crédito deve ser acionada no caso de endereços incompletos, concordando em mantê-la rodando para aproveitar dados relevantes ([00:40:06](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.5yg6mu2kb55x)) ([00:52:23](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.hfjynqg4db67)). Vinicius Rodrigues e Renan Santos discutiram o cenário de ausência de CEP, avaliando se o sistema deve barrar o lead ou prosseguir para encaminhar à análise manual ([00:53:51](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.9iff7msg6eo)) ([00:55:27](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.7yghnha648lu)).

-----

**Ajustes na Análise Manual e Próximos Passos de Endereço**: Renan Santos detalhou que a análise manual exigirá o preenchimento completo do endereço para aprovar a tarefa, resgatando a task 549 para o CJ Tools ([00:43:39](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.rxa1n9u4jn5n)). Vinicius Rodrigues apontou um efeito colateral no sincronismo do endereço do cliente para o licenciamento de veículos caso o dado esteja inválido ou incompleto ([00:59:19](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.kbparxf67h6v)).

-----

**Sincronização do Endereço de Licenciamento para Clientes B2B**: O debate inicial envolveu a divergência de entendimento entre Renan Santos e Vinicius Rodrigues sobre o preenchimento do endereço de licenciamento para cadastros B2B. Renan Santos acreditava inicialmente que o campo iniciava vazio ou era tratado na etapa de formalização, enquanto Vinicius Rodrigues esclareceu que o campo já vem pré-preenchido com o endereço do cliente caso este seja o proprietário do veículo ([01:00:23](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.1anlj2l8x1j9)). A discussão ressaltou que edições manuais isoladas na pessoa sem a devida sincronização com o ativo geram inconsistências, exigindo cautela para evitar dados incorretos no contrato ([01:01:19](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.foo9ljsftzy8)).

-----

**Fluxo e Momento da Sincronização de Endereço**: A equipe discutiu as implicações de realizar a sincronização automática de endereços entre a pessoa e o ativo, avaliando se o processo ocorreria prematuramente com campos incompletos. Renan Santos e Gustavo Bertolino ponderaram sobre a possibilidade de postergar a sincronização ou criar uma etapa específica na análise de formalização para mitigar falhas em endereços que nascem sem número, cenário recorrente em cadastros B2B ([01:05:21](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.b8zbvjofh757)).

-----

**Esclarecimento sobre a Ordem de Sincronização e Regras de Endereço**: Vinicius Rodrigues corrigiu um entendimento anterior, explicando que a sincronização do endereço de licenciamento ocorre efetivamente após a finalização da política de contrato, independentemente de aprovação ou rejeição, utilizando os dados atualizados do cliente ([01:07:58](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.c5xzvzfat9dr)). Com essa confirmação, a equipe validou que o fluxo opera conforme o esperado e concordou em aceitar registros de endereços sem número para ativos e análises de garantidores quando o cadastro principal estiver completo ([01:08:40](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.e1hzok6awqak)).

-----

**Ajustes em Logs de Descarte e Artefatos do Épico**: Renan Santos propôs substituir o uso de logs de descarte tradicionais por uma métrica específica para rastrear leads que entram com endereços incompletos, mantendo um registro distinto para monitorar o volume expressivo proveniente de parcerias B2B ([01:10:31](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.nmszwzl8a4zb)). Mateus Alcova manifestou apoio à medida, e Renan Santos encarregou-se de atualizar o artefato correspondente, confirmar as regras de complemento no backoffice e solicitar a autorização do épico, mantendo as tarefas independentes operando separadamente ([01:11:45](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.olg3afg5b1i)).

-----

**Onboarding e Suporte para Novos Integrantes da Equipe**: A equipe debateu a chegada de novos desenvolvedores vindos do produto Home, recomendados por Ronaldo, que possuem lacunas de contexto no domínio Auto ([01:13:10](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.50o0vp3r1275)). Para mitigar essa deficiência, discutiu-se a alocação de suporte inicial e o uso de documentações, códigos e ferramentas de inteligência artificial para compilar contextos de reuniões passadas, embora Marcelo Rodrigues (Marcelinho) tenha alertado sobre a necessidade de filtrar imprecisões originadas em discussões de negócios ([01:13:53](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.62rhk9fawzud)).

-----

**Revisão do Desenho da Solução e Próximos Passos**: Gustavo Bertolino informou que concluiu o desenho técnico da solução ajustada e que realizará uma conferência minuciosa do fluxo antes de convocar a equipe no período da tarde. A reunião foi encerrada com o alinhamento de que o grupo se reunirá novamente para bater o martelo sobre os detalhes finais da implementação do ativo ([01:15:36](https://docs.google.com/document/d/1iwAzjccEvRxxz8KPjboxRVJs6cW4br9z8udSYGygXHU/edit?ouid=108913238464406425154#heading=h.uriij7p01dgp)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=xDKkmr7zDV6ywbfDIwG3DxIWOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 dez. 3, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:02:08**

  

**Mateus Alcova:** Renato, beleza. Ah, eu não te escuto, cara. Será que Ah, tá. Será que sou eu?

**Renato Filippelli:** Não, acho que agora Beleza.

**Mateus Alcova:** Oi. Beleza. Já. Ô, eu comprei uma telinha também, cara. Telinha de você tem da da marcar zopa lá, aquela telinha portátil.

**Renato Filippelli:** A minha Acer, mano.

**Mateus Alcova:** Aí, sir. Legal. Ela é quantas polegadas? 14, 15.

**Renato Filippelli:** Deixa eu ver se ela fala aqui na configuração.

**Mateus Alcova:** Sabe por quê?

**Renato Filippelli:** 16.

**Mateus Alcova:** É porque eu comprei 16.

**Renato Filippelli:** Não, 16 por 9 ou não sei,

**Mateus Alcova:** Não,

**Renato Filippelli:** mano.

**Mateus Alcova:** acho que essa é a escala dela.

**Renato Filippelli:** Ah,

**Mateus Alcova:** Legal. Legal. É que foi engraçado porque eu escolhi, tipo, por R$ 20 a mais eu saí de 16 polegadas para 17, né? Aí chegou aqui 17 é muito grande e eu gosto de colocar embaixo do monitor assim, né? Eu tô estranhando aqui ainda. Engraçado,

**Renato Filippelli:** mas é muito bom,

**Mateus Alcova:** mano.

  
  

### **00:03:16**

  

**Renato Filippelli:** mano.

**Mateus Alcova:** É da É da hora. Dá uma diferença, né?

**Marcelo Rodrigues (Marcelinho):** E aí, bom dia, pessoal?

**Ronaldo Dias:** Bom dia, pessoal.

**Renato Filippelli:** Bom dia, Ja.

**Mateus Alcova:** Bom dia, M.

**Marcelo Rodrigues (Marcelinho):** Ja. Pessoal, aproveitando esse tempo aqui, eh, tava pensando da gente dar uma funilada na no permissionamento ali da Lap. Que que vocês acham? No pelo menos a gente pode ir aos poucos, né, só habilitar por enquanto para autoact, mas talvez expandindo depois para outros produtos. Mas para a gente só permitir criar step internal client e eh consultant Anti.

**Renato Filippelli:** Ja. Já tá assim,

**Marcelo Rodrigues (Marcelinho):** que seja da Projecttec,

**Renato Filippelli:** Marcinho.

**Marcelo Rodrigues (Marcelinho):** mas que seja Prodtec,

**Renato Filippelli:** Ah,

**Marcelo Rodrigues (Marcelinho):** né?

**Renato Filippelli:** tá.

**Marcelo Rodrigues (Marcelinho):** Porque hoje acho que tá qualquer um, até o consultor consegue mandar um step lá.

**Renato Filippelli:** É, cheguei a dar uma olhada nisso. Eh, eu vi esses dois, eu não me adentrei no detalhe de de restringir os consult, mas acho que faz sentido.

  
  

### **00:06:17**

  

**Marcelo Rodrigues (Marcelinho):** E eu pensei no caso de AutoT até de repente ser mais restritivo a gente colocar só o nosso, sabe?

**Renato Filippelli:** eh, tipo consultante. Eh,

**Marcelo Rodrigues (Marcelinho):** consulta de qualquer backoffice, qualquer pessoa que seja tripulante.

**Renato Filippelli:** mas eu acho que a gravação não deveria, né?

**Marcelo Rodrigues (Marcelinho):** É, a gravação de step é meio complicada porque ela pode dar byp na esteira.

**Renato Filippelli:** Eu acho que eu restringiria também a o post.

**Marcelo Rodrigues (Marcelinho):** Eu acho que assim, até nós raramente, acho que até agora a gente nem precisou assim, né? Acho que a gente só criou, sei lá, para reprocessar pending, a gente criou, né? a gente chegou uma vez ou outra na sustentação, por isso que acho que pensei pelo menos sei lá ou Prodtec ou nosso e KLO

**Renato Filippelli:** Acho que faz sentido assim.

**Marcelo Rodrigues (Marcelinho):** e a gente vai expandindo conforme tem as necessidades de uso, né? Acho que melhor gente ficar fechado e depois ir abrindo conforme for precisando.

**Gustavo Bertolino:** Bom dia, pessoal.

**Ronaldo Dias:** Bom dia.

**Marcelo Rodrigues (Marcelinho):** Bom dia,

  
  

### **00:07:22**

  

**Renato Filippelli:** Bom dia, M.

**Ronaldo Dias:** Dá para ter esse esse esse controle de acesso por teria que implementar um controle de acesso por grupo? não seria nativo ali do do token, né? Porque eu acho que hoje ele só tá você só fala o tipo dele se é internal client consultant ou customer. E acho que isso eu ten que ter segregação de acesso por padrão, né?

**Marcelo Rodrigues (Marcelinho):** mas ele, o token, aquele token, ele fica gigantão por causa do dos Google Groups.

**Ronaldo Dias:** Ah, tá. Tá. Então seria colocar um grupo associado a ele.

**Marcelo Rodrigues (Marcelinho):** Exato. Então você fala só que aí na aplicação,

**Renato Filippelli:** É o o Kong tem essa feiture

**Marcelo Rodrigues (Marcelinho):** né? Ah, o Kong já ele consegue já chegar nesse nível também em dúvida isso.

**Renato Filippelli:** já.

**Marcelo Rodrigues (Marcelinho):** Acho que já, né?

**Renato Filippelli:** O pessoal acho que de dá uma olhada em 10, eles fazem alguma coisa disso aí que eles restringem por e-mail, grupo de e-mail mesmo.

**Renan Santos:** Yeah.

**Marcelo Rodrigues (Marcelinho):** Isso porque é melhor ainda no Kong, porque a cara nem vulnerabilidade de Java não pega, sabe?

  
  

### **00:08:16**

  

**Marcelo Rodrigues (Marcelinho):** mais protegido.

**Mateus Alcova:** Marcelinho, aí você colocaria o product, é isso? Como?

**Marcelo Rodrigues (Marcelinho):** Isso ou prod technology ou até mais restrito, por exemplo, só o nosso por enquanto.

**Mateus Alcova:** Entendi. Perfeito.

**Marcelo Rodrigues (Marcelinho):** Aí de repente a catel precisa, a gente abre o novo PR e manda o Cong. Eu acho que até melhor assim, o ideal é a gente ser o mais restrito ah possível, né, para evitar qualquer tipo de problema, né?

**Renato Filippelli:** Так. Sì.

**Gustavo Bertolino:** Podemos começar aqui a dele.

**Ronaldo Dias:** Manda bala aí.

**Gustavo Bertolino:** Boa. Eh, eu vou mandar paraa frente lá o PR da nova cadeia. Só tem o último PR da caludda ali do do stack de PR, se puderem dar um approve ali, porque aí eu já vou eu já vou fazer os ajustes ali que a gente já vou mapear os ajustes que a gente eh alinhou ontem, eh dado a conversa com o pessoal lá de de comercial e crédito, tá? Aí esses ajustes visam eh preencher as lacunas que a gente facilitar o fluxo, né, que a gente tinha pensado inicialmente e aí eh fazer conforme eles passaram lá, né, de só a cadeia de reanálise de crédito bloquear ali a edição de dados, mas qualquer edição já eh eh de renda passar a liberar ali a etapa de de de reprficação para eles já terem aquilo aquilo ali disponível,

  
  

### **00:10:28**

  

**Marcelo Rodrigues (Marcelinho):** Ja.

**Gustavo Bertolino:** sem a gente precisar ter a validação de renda ali rodando. n então a gente vai meio que colocar em paralelo esses esse essas etapas e aí se a renda acusar que tem alguma coisa diferente, aí a gente reabre a reprficação e aí o cliente ou backoffice vai fazer de novo essa esse recálculo. Com a reanálise, que é o caso de alterar a situação profissional. Aí a gente teria uma situação mais blocante, que aí a gente bloqueia a edição de dados ali e aí enquanto não rodar essa reanálise, eh, esse essa edição não vai ser permitida, tá? E aí com a reanálise, aí sim ele vai ter ou não ali uma reprficação também para para ser feita, tá? E aí é isso aí. A gente tem a questão do do fluxo de a também que a gente levantou esse ponto ontem. Eu queria entender um pouco melhor ali com o Marcelinho depois. Mas é isso da minha parte.

**Marcelo Rodrigues (Marcelinho):** Bom, essa tesquec aí eu tava conversando com o Vini, ó, Vini entrou, eh, essa que tá em development, eh, para para ele dar continuidade lá, porque tem vários assuntos rolando ali.

  
  

### **00:11:49**

  

**Marcelo Rodrigues (Marcelinho):** você estão ajudando os outros times ali com esses assuntos. Então, tem a IA é lá que tá com a solução de IA de Beffice. Eles passaram lá e eu vou revisar. Tá, então vou focar nisso daí para porque eles mudaram o que a gente tinha conversado lá. Eu quero entender agora porque foi mudado, né, aquilo ali para que os perros estão diferentes do que a gente tinha combinado. Eh, aí eu vou acho que só trocar, né? Você você vai puxar mesmo essa de Ah, beleza. Então essa daí vai vai ficar com essa que tá em onde é do veículo, né, que a gente não vai fazer agora, vai fazer na sequência depois quando terminar, né, como a validação de placa, né?

**Gustavo Bertolino:** Boa. M.

**Mariana Munari:** Bom dia. Eu finalizei os ajustes que eu comentei ontem, que o Harley estava trazendo. Também fiz outros ajustes que precisei para fazer funcionar corretamente por parte do BFF. Também fiz as alterações da das mensagens que eu comentei que eu tinha passado pra Érica.

  
  

### **00:12:54**

  

**Mariana Munari:** E aí, como eu não consegui finalizar os testes ontem, eu tô finalizando eles agora em stage para poder passar paraa frente.

**Mateus Alcova:** Galera, do meu lado, ontem eu fiz o merge do Creditas Lab lá, alteração, aí desbloqueou o Vini, tá? Eh, e aí o que tá em COD review que eu mandei para para eh para vocês verem, é mais o comprovante de renda automática ali, né, o STEP. Eh, já tô testando aqui com vários cenários, eh, criando uma person de forma manual e tal. Eh, só que eu notei uma coisa, eu nos meus testes eu não tô caindo na nossa nova esteira. Eu ainda não mandei o Cloud investigar o que tá acontecendo, mas eu tô caindo na esteira antiga. Eh, mesmo preenchendo o CPF inicial 8, a placa que eu sempre usei no end to end.

**Marcelo Rodrigues (Marcelinho):** É a idade,

**Mateus Alcova:** É.

**Marcelo Rodrigues (Marcelinho):** né? A idade tem que ser mais de 50 também,

**Mateus Alcova:** Ah, tá. Faz sentido.

**Marcelo Rodrigues (Marcelinho):** mas é,

**Mateus Alcova:** Eu tô colocando a verdade e eles mudaram o lead formí preenchendo de forma manual.

  
  

### **00:14:05**

  

**Mateus Alcova:** Então, coloc tô colocando uma outra data. Esqueci desse detalhe. Valeu, Marcelinho. Acho que é isso aí.

**Marcelo Rodrigues (Marcelinho):** mas tem outro fator que pode influenciar, tá? Se o sistema de top lá do legado cair, ele também vai fazer fallback se ele tiver indisponível,

**Mateus Alcova:** Ah, tá. Beleza.

**Marcelo Rodrigues (Marcelinho):** né?

**Mateus Alcova:** Tá bom.

**Marcelo Rodrigues (Marcelinho):** M.

**Mateus Alcova:** Bom saber. Beleza. Ã, e aí? É, depois eu queria ver, Renan, eh, eu pegaria garantidor mesmo. É a ideia já ou viria pegaria outra coisa.

**Renan Santos:** seria o aquele complemento para endereço para quando vencem um número a gente não bloquear o L esteira nova, mas forçar ele a fazer o a comprovação do endereço.

**Mateus Alcova:** Perfeito.

**Renan Santos:** Já tem não tem a tesque ainda, tá? Mas eu é o que eu ia mostrar ontem no refim, que acabou não dando tempo,

**Mateus Alcova:** Tá bom. Legal.

**Renan Santos:** mas eu posso mostrar no pós dele rapidinho porque eu queria apresentar para vocês antes de gerar o que não acho que não precisa ser épico.

  
  

### **00:14:56**

  

**Renan Santos:** Ele sugeriu três testes ali, mas eu queria revisar com você se esse um épico próprio, enfim, mais isso.

**Mateus Alcova:** Tá bom, perfeito. Acho que eu não aguardo aí, então.

**Gustavo Bertolino:** Vai lá,

**Renan Santos:** Essa tá em C review lá, já tá. Eh, eu adiantei essa aí mais para ajudar com a questão da data ali que a Tati trouxe, tá? A Tati eh acabou vendendo essa data porque ela imaginou que fosse flag, por isso que ela eh marcou com até cometida de ponto. Ontem a gente decidiu para subir hoje de manhã, que é meio corrido quando tem desenvolvimento, né? Alguém tem que parar ali. Aí ela imaginou que era flag, eu identifiquei lá que não era, mas a gente conversou na trade, o ajuste é relativamente simples, é um arquivo só que eu alterei. E aí eu fui pelo caminho simples que é só remover o código, tá? Qual que é o único problema disso? eh tem uma ideia de deixar esse voltar com o FBEC de uma forma um pouco mais inteligente, que é eu dependendo do motivo de descarte, aí talvez esse COD teria que voltar em algum momento, tá?

  
  

### **00:15:56**

  

**Renan Santos:** Ou pelo menos uma adaptação dele, mas assim, zero problema, a gente revisa com a Tátic depois priorização, quando que ela espera ter isso, tá? O outro possível problema é que isso é um teste que eles querem, já tinham provocado a gente várias vezes, tá? para desligar o falback, por eh na prática não faz diferença. O lead vai o lead vai ser descartado aqui, não segue aqui e e poderia seguir na ser antiga. O problema é que a galera aproveita o fall descartar o lead em momentos que não precisava descartar.

**Gustavo Bertolino:** Mm.

**Renan Santos:** Então sabendo que não tem fallback e e eles não vão poder atender isso desde né antiga, tipo entre aspas ganho, a gente em teoria consegue forçar um pouco mais aqui, o pessoal descartar mais tarde, só quando não tiver mais o que fazer mesmo, tá? Então é mais esse o o cenário. Eh, a ideia é testar durante uma semana, pelo que a Tati falou, tá? Então vou subir esse código uma semana pelo menos, se não tiver nenhum problema em relação a isso de descarte, sei lá, lead tentando eh ser recriado no ping, enfim, alguma coisa do tipo.

  
  

### **00:16:55**

  

**Renan Santos:** Eh, a gente segue por uma semana e daí daqui uma semana a gente vê o que faz, então ou se antes trouxer outro ponto,

**Mateus Alcova:** Renan, mas eh teriam algum ponto onde a gente engenharia descarta por tipo, pô, resolva lá na esteira antiga, será que também não seria legal revisitar?

**Renan Santos:** tem cenários,

**Mateus Alcova:** Eh,

**Renan Santos:** tá?

**Mateus Alcova:** tá.

**Renan Santos:** Tem tem cenário de, vou dar um exemplo, a gente tem o próprio garantidor. O garantidor ele entra na nossa esteira, a gente identifica que ele é não dono e a gente descarta. Esse lead tá no bolo que vai ficar sem continu sem continuidade.

**Mateus Alcova:** Tem que continuar mesmo. Tem por hora. Perfeito, cara.

**Renan Santos:** Isso n então a decisão foi essa por enquanto como um teste,

**Mateus Alcova:** Yeah.

**Renan Santos:** tá? Pode ser que passe dois dias, eles vem que o valor do fallinha caiu muito e peça para religar. Então é é um teste, né?

**Ronaldo Dias:** É, mas ponto interessante, tá? Dos leads que a gente dá fallback, quase nada de garantidor fecha.

  
  

### **00:17:49**

  

**Ronaldo Dias:** Garantidor tem uma conversão bem ruim. Eh, o que fecha atualmente é o cliente que cai na análise de documentação. renda, residência, vistoria, esse tipo de coisa, formalização e tem um percentual pequeno que ficou ali pendente de completar alguma etapa, sei lá, biometria, documentoscopia. Ele escolheu a oferta, mas não fez tudo que tinha que fazer. E aí esse também acaba fechando mais pouquinho, já num volume bem menor. Tem uma tabelinha de com a distribuição de em que ponto o cliente caiu versus ele fechar na estiga, tá?

**Renan Santos:** Boa aí, só fechando aqui, tá para review lá, se puderem aprovar, eu pretendo subir logo aqui no final daily já, se não tiver nenhum problema. Se enxergar algum problema também avisem que eu já peço informação.

**Marcelo Rodrigues (Marcelinho):** É só um ponto, Renan, eh, talvez não seja tão trivial a questão do descarte, tá? Só um ponto de atenção aí. A gente não tem hoje na Lap um motivo de descarte,

**Renan Santos:** Sim,

**Marcelo Rodrigues (Marcelinho):** ele fica espalhado em 1000 motivos,

**Renan Santos:** sim.

  
  

### **00:18:55**

  

**Marcelo Rodrigues (Marcelinho):** viu? Análises aí.

**Renan Santos:** É,

**Marcelo Rodrigues (Marcelinho):** M.

**Renan Santos:** eu já eu tinha comentado com a Tati já há algum tempo isso, você já reforçou ali. Eu ia eh eu ia complementar, mas é aquilo, eh talvez não precise do do embargo em si, mas pelo menos a estrutura de motivo de descarte é necessário e a gente não discutiu ainda o como fazer isso. M.

**Gustavo Bertolino:** V

**Vinicius Rodrigues:** Boa. Essa que tá em desenvolvimento, mandei pra Doni, eh, que é alterar o backoffice ali para poder usar a a referência da LAP, né, para exibir a renda confirmada. E agora vou puxar a tese que comentou, que é preparar o supercurso c análisis, poder lidar com refluxo. Acho que do lado é isso. Ah, boa. E com como com backoffice mediado, a gente já pode aí habilitar então o fluxo de edição de renda confirmada, tá? Aí mais tarde já manda a release ali no canal para anunciar essa mudança.

**Marcelo Rodrigues (Marcelinho):** Eh, tinha eram quais pontos mesmo, V? Todos estão desenvolvidos já.

  
  

### **00:20:06**

  

**Vinicius Rodrigues:** Renda confirmada é mais simples,

**Marcelo Rodrigues (Marcelinho):** A dificuldade certa.

**Vinicius Rodrigues:** né?

**Mateus Alcova:** É,

**Vinicius Rodrigues:** Por quê?

**Marcelo Rodrigues (Marcelinho):** Ah,

**Mateus Alcova:** falta o meu só do do step de comprovante de renda automático, só que aparentemente ele só dá zone por hora, né, Marcelinho? Então também não é um impeditivo,

**Vinicius Rodrigues:** E é exato.

**Mateus Alcova:** tá? M.

**Vinicius Rodrigues:** E esse é mais na Esse é mais com comportamento da mesa, né? É a mesa alterando a renda confirmada, precisando recalcular. Então, por enquanto a gente só usa informada e tá OK.

**Marcelo Rodrigues (Marcelinho):** bom. É que o pra mesa funcionar tem que ver a

**Mateus Alcova:** Yeah.

**Vinicius Rodrigues:** Certo?

**Marcelo Rodrigues (Marcelinho):** reanálise, né? Deixa eu ver. Ah, não.

**Vinicius Rodrigues:** Ah,

**Marcelo Rodrigues (Marcelinho):** A gente não precisa de reanálise de crédito.

**Vinicius Rodrigues:** não é só proposal o plan, né?

**Marcelo Rodrigues (Marcelinho):** É a primeira. Uhum.

**Vinicius Rodrigues:** Proposal o plum e refluxo para pro cliente para tela de oferta.

**Marcelo Rodrigues (Marcelinho):** Acho que é isso.

  
  

### **00:21:01**

  

**Marcelo Rodrigues (Marcelinho):** A gente teve uma conversa ontem até para atualizar aí, né, pessoal? Ontem foi intenso aí o brainstorm que a gente fez o time todo.

**Gustavo Bertolino:** Nossa, cara.

**Mateus Alcova:** tarde inteira.

**Marcelo Rodrigues (Marcelinho):** Até aca aí, coitada.

**Gustavo Bertolino:** É, eu tô refazendo o desenho aqui para contemplar as mudanças que a gente alinou ontem, já para mapear os pontos ali que precisam ser ajustados, tá?

**Marcelo Rodrigues (Marcelinho):** Mas ficou bom, deu para simplificar ali, né? Conversando com eles, ficou um pouquinho mais simples ali a solução. E então não é muita mudança que a gente vai ter que fazer da solução.

**Gustavo Bertolino:** Hum.

**Marcelo Rodrigues (Marcelinho):** É só basicamente a inversão para rodar análise de crédito antes. E o detalhe da do proposal plan, eu não lembro se a gente tinha comentado do proposal plan também na jogada. Acho que não, né, G?

**Gustavo Bertolino:** É, ele vai reabrir, ele vai reabrir assim que que haver, se houver edição de renda, a gente vai reabrir em paralelo validação de renda e e a e a escolha da oferta ali já com já com a renda informada alterada, que era que era o plano inicial lá.

  
  

### **00:22:04**

  

**Marcelo Rodrigues (Marcelinho):** É que proposal é diferente. Proposal plan não é é o choice.

**Gustavo Bertolino:** Isso vai rodar os dois,

**Marcelo Rodrigues (Marcelinho):** Propos o plan eu recálculo

**Gustavo Bertolino:** na verdade. Isso vai rodar os dois. Vai rodar. Assim que alterar já já vai reabrir os dois, certo?

**Marcelo Rodrigues (Marcelinho):** em sequência proposal plan,

**Gustavo Bertolino:** Isso,

**Marcelo Rodrigues (Marcelinho):** depois proposal choice.

**Gustavo Bertolino:** isso, isso. A cadeia de proposal play, proposal choice. Tô eu tô chamando aqui de escolha da oferta,

**Marcelo Rodrigues (Marcelinho):** Boa. Uhum.

**Gustavo Bertolino:** tá? Então vai reabrir as duas em paralelo.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Gustavo Bertolino:** Então a escolha da a isso vai repercutir como vai ficar aberto lá pro pro usuário refazer o cálculo já baseado na renda alterada. Quanto isso tá rodando a validação de renda? Se a validação de renda ela não acatar o que foi informado aqui, aí isso aqui vai ser cancelado e vai reabrir uma um cadeia de novo de escolha da oferta de repres. Vamos chamar assim.

  
  

### **00:22:53**

  

**Vinicius Rodrigues:** M. Uhum. Mas tem um detalhe aqui, né? Ontem no finalzinho a gente eh confirmou com o Vini que que quem precisa ter acesso a calculador,

**Marcelo Rodrigues (Marcelinho):** Что?

**Vinicius Rodrigues:** a calculador, a oferta é só o backoffice. Então a gente a gente roda o proposal plame quando alterar a renda e o e aí o backoffice já fica habilitado para pro o comercial poder escolher uma oferta. Mas a a tela de oferta pro cliente a gente deveria abrir só depois que a renda for confirmada, que é o gap que a gente queria que o que a gente queria resolver, né? Alterou a renda, imediatamente o backoff já poderia ver, já poderia conseguir ver a as as novas propostas, só que pro cliente só faz sentido depois que ele vê a renda confirmada.

**Gustavo Bertolino:** Poxa,

**Vinicius Rodrigues:** Aí,

**Gustavo Bertolino:** queria, eu queria simplificar do tipo, só reabrir o step,

**Marcelo Rodrigues (Marcelinho):** Ah,

**Gustavo Bertolino:** sabe? Independente se é o backof,

**Marcelo Rodrigues (Marcelinho):** isso.

**Gustavo Bertolino:** se é o cliente, os dois vão estar fazendo recálculos ali de qualquer maneira.

  
  

### **00:23:49**

  

**Gustavo Bertolino:** É, é a oferta do cliente no final das contas, né? Então, se o BOF se alterar, ele também tá alterando algo do cliente. Aí eu não queria entrar nesse nessa especificação assim porque eu acho que vai criar um pouco mais o escopo,

**Marcelo Rodrigues (Marcelinho):** Si.

**Ronaldo Dias:** M.

**Gustavo Bertolino:** né? A gente já tá meio apertado de prazo.

**Vinicius Rodrigues:** Cara, mas e é, vamos nessa. É porque você não você não precisa abrir a tela de a step de oferta para pro backoffice poder escolher uma nova oferta. Lembra que a a calculadora sempre fica aberta?

**Gustavo Bertolino:** Aham.

**Marcelo Rodrigues (Marcelinho):** Então é só que tem é sim tem esse ponto, só que assim, a gente já vai ter que adicionalmente criar uma trava, né, que hoje não existe,

**Vinicius Rodrigues:** Que seria isso?

**Marcelo Rodrigues (Marcelinho):** que é esconder a oferta enquanto tiver em eh naquele início ali da de processamento.

**Gustavo Bertolino:** que é lá é enquanto tiver enquanto tiver rodando a validação de

**Vinicius Rodrigues:** Uhum.

**Gustavo Bertolino:** renda, né?

**Marcelo Rodrigues (Marcelinho):** Isso,

**Gustavo Bertolino:** E é toda a cadeia, tipo, é todos os steps de renda ali,

  
  

### **00:24:34**

  

**Marcelo Rodrigues (Marcelinho):** isso.

**Gustavo Bertolino:** a porque eles podem entrar em qualquer um deles,

**Marcelo Rodrigues (Marcelinho):** Exato.

**Gustavo Bertolino:** né?

**Vinicius Rodrigues:** esconder a calculadora,

**Marcelo Rodrigues (Marcelinho):** É aí,

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** mas aí eu não vejo o problema,

**Gustavo Bertolino:** Isso.

**Marcelo Rodrigues (Marcelinho):** Vini. Ele pode ir no al serviço, não precisa ficar ali empatando com o consultor, entendeu? Fica disponível para ele. Se o consultor selecionar lá e confirmar para ele, tá bom? Se ele for para, tá bom. Se ele for pelo auto serviço, tá bom. Não tem motivo de esconder

**Gustavo Bertolino:** É porque se ele completar, ele vai ficar no step seguinte. Enquanto isso tá rodando a validação de renda.

**Marcelo Rodrigues (Marcelinho):** não.

**Gustavo Bertolino:** Se a validação de renda acusar que não tá que não tá batendo,

**Marcelo Rodrigues (Marcelinho):** E reduziu.

**Gustavo Bertolino:** ela vai cancelar ela vai cancelar essa essa oferta e vai abrir de

**Marcelo Rodrigues (Marcelinho):** É

**Gustavo Bertolino:** novo o a cadeia de de reprecificação.

**Marcelo Rodrigues (Marcelinho):** isso.

**Vinicius Rodrigues:** Bom, beleza.

  
  

### **00:25:13**

  

**Marcelo Rodrigues (Marcelinho):** E aí vai ter que escolher de novo a proposta.

**Gustavo Bertolino:** Então vai de é aí vai de novo aparecer para ele a escolha de oferta

**Vinicius Rodrigues:** É isso.

**Gustavo Bertolino:** ali.

**Vinicius Rodrigues:** o o efeito o efeito colateral que eu que eu queria evitar era justamente o cliente ver a e essa oferta ainda sem ainda ela não sendo considerada válida. Mas vamos nessa.

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** Se a gente revisa isso depois.

**Gustavo Bertolino:** É, então assim,

**Marcelo Rodrigues (Marcelinho):** mas é é como funciona hoje na esteira.

**Gustavo Bertolino:** é, se se ela não é válida, então a gente deveria bloquear para ambos, para reanálise e para validação de renda.

**Marcelo Rodrigues (Marcelinho):** Não, mas assim, vamos pelo mais simples,

**Gustavo Bertolino:** Что?

**Marcelo Rodrigues (Marcelinho):** galera. Acho que não faz sentido.

**Vinicius Rodrigues:** Vamos lá.

**Marcelo Rodrigues (Marcelinho):** O que a gente conversou ontem foi que, tipo, o grande ponto deles é, eles falam ali que olha, uma renda não confirmada e pará, entendeu? O o que daria pra gente fazer para amenizar isso aí, colocar lá como pendente confirmação, sei lá, alguma coisa assim, nem precisa,

  
  

### **00:25:59**

  

**Vinicius Rodrigues:** Ne.

**Marcelo Rodrigues (Marcelinho):** porque o que vai acontecer é, na verdade, é, se tiver um refluxo, porque a gente vai colocar um monte de refluxo, a gente já vai ter que sinalizar que, olha, alterou a fizemos uma validação da sua renda e alterou a proposta. A gente já não tem como botar essa esse aviso lá na tela.

**Vinicius Rodrigues:** A quando quando é quando pendencia assim, aí ele é uma é um refluxo,

**Marcelo Rodrigues (Marcelinho):** Isso. Exato.

**Vinicius Rodrigues:** mas no se no cenário de vocês não é refluxo.

**Marcelo Rodrigues (Marcelinho):** Não, mas lá na frente é refluxo.

**Vinicius Rodrigues:** Ah, lá na frente.

**Marcelo Rodrigues (Marcelinho):** Se eu se eu reabrir,

**Vinicius Rodrigues:** Boa.

**Marcelo Rodrigues (Marcelinho):** entendeu? Então a primeira não interessa até porque essa confirmada, se ela for confirmada desse jeito, beleza para ele,

**Gustavo Bertolino:** A gente acata.

**Marcelo Rodrigues (Marcelinho):** tipo, é a cata, entendeu?

**Vinicius Rodrigues:** É porque, vamos lá,

**Marcelo Rodrigues (Marcelinho):** Ah,

**Vinicius Rodrigues:** não é,

**Marcelo Rodrigues (Marcelinho):** não.

**Vinicius Rodrigues:** não necessariamente é a primeira tela de oferta. Essa já é a segunda tela de oferta depois que a renda foi alterada.

  
  

### **00:26:39**

  

**Vinicius Rodrigues:** Então, primeir beleza.

**Marcelo Rodrigues (Marcelinho):** Beleza.

**Vinicius Rodrigues:** Então,

**Marcelo Rodrigues (Marcelinho):** Mas aí o que acontece?

**Vinicius Rodrigues:** é

**Marcelo Rodrigues (Marcelinho):** Ele falou que ganhava X, aí na hora do vamos ver ele não ganha X. Então ele te lascou, falou: "Cara, desculpa, mas você não ganha isso, ó". Aí você vai ter que escolher outra oferta aqui,

**Vinicius Rodrigues:** sim, sim.

**Marcelo Rodrigues (Marcelinho):** porque você não ganha isso. A gente não conseguiu confirmar sua renda. O importante é aquela mensagem, não conseguimos confirmar sua renda.

**Ronaldo Dias:** Yeah.

**Marcelo Rodrigues (Marcelinho):** K. tiver o refluxo lá na frente.

**Vinicius Rodrigues:** Uhum. Boa.

**Marcelo Rodrigues (Marcelinho):** E aí acho que fica bem mais simples,

**Vinicius Rodrigues:** Mas é,

**Marcelo Rodrigues (Marcelinho):** não precisa um monte de coisa.

**Vinicius Rodrigues:** fechou. Vamos nessa. Mas aí então o os pontos que a gente tem é tem que esconder a calculadora enquanto tiver em análise de crédito.

**Marcelo Rodrigues (Marcelinho):** Isso,

**Gustavo Bertolino:** Isso é isso.

**Vinicius Rodrigues:** Esse ainda tem que ser a gente tem que fazer e o e e criar uma

  
  

### **00:27:18**

  

**Gustavo Bertolino:** Isso, isso eu tô mapeando aqui,

**Marcelo Rodrigues (Marcelinho):** isso aí.

**Gustavo Bertolino:** tá?

**Vinicius Rodrigues:** nova regra para aquele botão lá de edição de dados, né? que ele ele não a gente combinou de que ele vai você não pode editar enquanto tiver na análise, né? Que a gente foi o que a gente parou,

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** não conseguiu finalizar ontem na conversa. Yeah.

**Gustavo Bertolino:** é porque assim aí o backoffice ele teria que olhar a a o step o a o step de análise de crédito para ver se ele tiver pendente, a gente nem deixa a edição aqui aberta.

**Marcelo Rodrigues (Marcelinho):** Isso. Qualquer uma delas. É isso aí.

**Gustavo Bertolino:** É.

**Marcelo Rodrigues (Marcelinho):** A ideia que não pode, é, na verdade é travar geral, né? Travar toda a edição e consulta da proposta se tiver em

**Gustavo Bertolino:** É, entendi que isso aqui também vai ficar travado,

**Marcelo Rodrigues (Marcelinho):** crédito.

**Gustavo Bertolino:** ó.

**Marcelo Rodrigues (Marcelinho):** Isso,

**Gustavo Bertolino:** Isso aqui não vai aparecer.

**Marcelo Rodrigues (Marcelinho):** isso também não vai nem conseguir calcular isso aí.

  
  

### **00:28:06**

  

**Gustavo Bertolino:** É isso aí.

**Marcelo Rodrigues (Marcelinho):** É, enquanto tiver em crédito, eu acho que não precisa fazer nada. Tipo, é bom, só acho que não precisaria travar o resto, né, do cliente. Ele quiser subir os outros comprovantes, não tem problema. Boa. Então é bastante difícil, né?

**Gustavo Bertolino:** E aí o o que me é o que me preocupa também é aquele fluxo de a que vocês mencionaram

**Marcelo Rodrigues (Marcelinho):** Travar.

**Gustavo Bertolino:** ontem. Tipo, não tô seguro se a gente tá cobrindo isso ou não aqui,

**Marcelo Rodrigues (Marcelinho):** Sim.

**Gustavo Bertolino:** sabe? E se a gente vai já, pelo que eu entendi, isso já faz parte do escopo, né?

**Marcelo Rodrigues (Marcelinho):** Sim. A gente precisa cobrir o fluxo de A. Sim. Vamos ver como é que vai ser.

**Gustavo Bertolino:** Ô Ronaldo, fala aí se tava com com a mão levantada.

**Ronaldo Dias:** Boa, galerinha, só vou dar um recadinho porque eu tenho que um um hard stop aqui na sequência. Eh, o recadinho, uma sugestão, talvez o de bloquear, sugestão primeiro, tá? O de bloquear, talvez dá para bloquear só o botão calcular.

  
  

### **00:29:03**

  

**Ronaldo Dias:** Eh, já tem um controle de step nesse botão, ele não calcula em todo momento. Não calcular ou excluir proposta. Então, opção vocês avaliarem aí. Mas recadinho, eh, que que acontece? Squad de modernização de home está num período de mais incertezas de negócio do que o negócio quer em relação à modernização e tudo mais. O pessoal tava trabalhando em umas coisas que não são mais estruturais, mas sempre tem um risco de ter algum retrabalho depois. E a gente tem bastante trabalho aqui. Então, o que que a gente preferiu fazer? Eh, a gente vai pausar o que tá sendo feito lá, porque pode ser que o que a gente faça não não vai ser aquilo depois. E a gente vai realocar a galera para apoiar aqui em Orquestration e em CJ2, tá? Então, com isso a gente tem a volta do Renato. Acho que esse é um movimento mais normal aqui, tá? Então,

**Gustavo Bertolino:** M.

**Ronaldo Dias:** Renato. volta eh orchestration e contracts. Ele já tava com trx e home, tá?

  
  

### **00:30:04**

  

**Ronaldo Dias:** E as a volta dos que não foram não foi, foi mais ou menos, né? Mas agora ele pode puxar a tarefa aqui oficialmente, tá? Eh, e a gente deve ter, eu vou bater o nome certinho, num primeiro momento, eu sugeri ali com o Renan do Lel para cá, o Leonardo Willers, e o Marson ir lá para CJS, tá? Então, eh, devemos fazer o quanto antes, porque dado que já vio direcional, a gente deve comunicar eles na na daily deles daqui a pouquinho e, provavelmente amanhã, mais tardar, segunda, eles já estão aqui com com a gente apoiando também. Belê? Então, como ele eles têm um pouquinho de contexto do que já tava sendo visto para home, mas muito provavelmente eles devem chegar colando junto com algum de vocês, pareando, encontrando um caminho aí de apoiar.

**Gustavo Bertolino:** Так.

**Ronaldo Dias:** Belê?

**Gustavo Bertolino:** Beleza,

**Ronaldo Dias:** Então, esse é o recadinho.

**Gustavo Bertolino:** Ren? Você falou que que tinha um pós daily para falar.

**Marcelo Rodrigues (Marcelinho):** Так.

**Renan Santos:** Eu tenho eh já acabou a

**Mateus Alcova:** Ah.

**Renan Santos:** dele aqui, tá?

  
  

### **00:31:15**

  

**Renan Santos:** Mas eu tenho esse horário disponível. Então, quem tiver quem puder ficar, eu posso já passar o contexto, tá? É sobre edição. Edição não, né? Aceitar ali dis com endereço incompleto, tá? Tá exando. Eu tô, já criei o epico aqui, aproveitei que já tinha o contexto, mas demo se a gente entender que tem que mudar alguma coisa. Eh, tem algum outro ponto de pose que vocês queiram trazer antes? Daí eu já posso apresentar?

**Marcelo Rodrigues (Marcelinho):** tem só um assunto que tá rolando paralelo, mas acho que eh é mais nós a Tati, né, Renan, que é aquela questão lá do

**Renan Santos:** É, eu eu eu sugiro a gente já marcar lá porque ela perguntou se a gente marcava entre nós ou já com time. Eu já marcaria com time de crédito lá, tá?

**Marcelo Rodrigues (Marcelinho):** eh,

**Renan Santos:** se achar que funciona, porque eu eu tenho algumas sugestões, só que eu preciso que eles digam se faz sentido ou não, sabe?

**Marcelo Rodrigues (Marcelinho):** é porque assim, é, só dando um contexto aqui, aquele assunto que a gente já falou aqui, né, com o time também do do processo de Eh, como é que eles chamaram?

  
  

### **00:32:19**

  

**Marcelo Rodrigues (Marcelinho):** É alçada, né? Alçada de crédito eles chamaram. Tipo, dependendo do valor que dela na no crédito, eh, ele deriva com uma alçada de aprovação. Aí a gente tem aquela dualidade que a gente sempre fala aqui, né? Análise de crédito não tem preço. A gente chama análise de crédito e já vem aí depois a gente roda proposal plano. A ideia é que precisaria de uma nova política para validar isso e a gente informa qual que foi o valor para não ficar chamando a calculadora lá dentro, né? Porque o atraid do trou vai alimentar muito. Seria uma orquestração dentro do do crio, né?

**Ronaldo Dias:** Mas eles têm um valor.

**Marcelo Rodrigues (Marcelinho):** Chama, chama. Yeah.

**Ronaldo Dias:** Uh. um valor máximo aprovado já em AC. Não tem alguma coisa próxima disso? Meio baseado no LTV, alguma coisa do tipo?

**Renan Santos:** Tem essa inclusive é a minha sugestão para eles lá,

**Marcelo Rodrigues (Marcelinho):** Então, mas mas não funciona,

**Renan Santos:** mas não é o final.

  
  

### **00:33:10**

  

**Vinicius Rodrigues:** Não,

**Ronaldo Dias:** É,

**Vinicius Rodrigues:** mas coisa.

**Ronaldo Dias:** eu eu eu sei que ela não é exata,

**Marcelo Rodrigues (Marcelinho):** não funciona bem porque eh

**Vinicius Rodrigues:** Aham.

**Ronaldo Dias:** mas será que não a gente não precisa, será que o a exatidão tem que ser na risca? Outra possibilidade, só para eu fugir para outra,

**Marcelo Rodrigues (Marcelinho):** é um bom ponto.

**Ronaldo Dias:** gente, dando meus 5 centavos. Eh, tem aquele step novo que a gente criou que é para pegar o CR da Greyzone. Putz, dependendo, eu sei que tá tirando regra do motor, mas dependendo e ali,

**Vinicius Rodrigues:** Boa.

**Renan Santos:** Mas

**Ronaldo Dias:** ele já roda depois de proposal play,

**Vinicius Rodrigues:** Mas e Aham.

**Ronaldo Dias:** não é?

**Vinicius Rodrigues:** Mas o limitador de valor máximo da do empréstimo é é um teto, mas e e ele e o motor ele ele não define esse teto baseado no no eh em especificidades do lead. Eh, quem define o teto, o limite máximo para aquele cliente é o é os limitadores, é o conjunto dos limitadores. Eh, e aí e aí considera, por exemplo, eh CR Ben, comprometimento de renda operacional.

  
  

### **00:34:04**

  

**Vinicius Rodrigues:** Então esse limitador que vem da política, ele é só um teto, porque a gente, apesar do do quanto o le tiver de dinheiro e de LTV, não pode ultrapassar esse limite. Quase que um ticket máximo,

**Renan Santos:** Boa.

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** É, ele é muito alto, né? Talvez ele ele vai ficar barrando várias vezes,

**Vinicius Rodrigues:** Ele é muito alto.

**Marcelo Rodrigues (Marcelinho):** vai ficar abrindo a salda para muita gente, né?

**Vinicius Rodrigues:** Se eu não me engano,

**Renan Santos:** Mas acho que é um Mas aqui o Acho que ele usa o valor,

**Vinicius Rodrigues:** agora tá vindo 120.000.

**Renan Santos:** ele tem o valor do veículo, né? Ele tem de onde pegar o valor do veículo, que a gente já tem isso no análise de crédito, certo? A minha ideia era pegar o valor do veículo menos não,

**Marcelo Rodrigues (Marcelinho):** Sim.

**Renan Santos:** né? Passar pelo LTV máximo ali o percentual que é basicamente 80 90% sei lá, e usar esse valor como referência. Não é exato porque tem outros limitadores que podem reduzir, né?

  
  

### **00:34:45**

  

**Marcelo Rodrigues (Marcelinho):** Mhm.

**Renan Santos:** Mas é uma referência que eles poderiam usar dentro da análise de crédito independente de price. Mas enfim, acho que é isso que eu eu levaria para eles,

**Marcelo Rodrigues (Marcelinho):** Sim.

**Renan Santos:** se isso funciona para eles confirmar se tem, enfim, os dados lá. E acho que aquele grupo mesmo que tá ali, Marcelinho, alguém de motores para poder olhar essa parte de motores ali, se eles conseguem buscar os dados e de crédito para decidir. Só que eu não sei se seria com a Júlia daí, tá? Acho que daí seria legal chamar ou a Lilian ou o Flávio.

**Marcelo Rodrigues (Marcelinho):** É que assim, eh, tem um outro assunto que já tá também paralelo que a me puxou para mim conversar comigo aí. que acho que a gente vai ter que ter alguma política ali também que vai considerar preço, entendeu?

**Renan Santos:** É,

**Marcelo Rodrigues (Marcelinho):** Por isso que eu pensei,

**Renan Santos:** a gente pode ampliar a É.

**Marcelo Rodrigues (Marcelinho):** gente, já fazer a solução definitiva, porque aí já pega essas duas e essa daí ela vai entrar rasgando aqui, tá?

  
  

### **00:35:30**

  

**Marcelo Rodrigues (Marcelinho):** Ele porque, mas aí assim vai ser innerce, talvez, ah, porque é uma tipo auditoria, sabe, de banco central, tal. Então, é por isso que eu queria conversar direito ali para se organizar dessas coisas que estão chegando ali, né?

**Renan Santos:** Tranquilo. Vamos. Acho que dá para tratar no mesmo assunto, com o mesmo fórum ali.

**Marcelo Rodrigues (Marcelinho):** Uhum. Beleza.

**Renan Santos:** Vou pegar a tela aqui, então. Eh, vou tentar ser bem breve. Inclusive,

**Vinicius Rodrigues:** M.

**Gustavo Bertolino:** M.

**Renan Santos:** gostei muito do fato que ele criou aqui porque é curto só durante esses cruzinho aí que dar quatro telas só já fiquei feliz que não é aquele que você nem consegue clicar com o mouse e e baixar. É óbvio que o assunto é mais simples,

**Marcelo Rodrigues (Marcelinho):** Yeah.

**Renan Santos:** né? Daí é mais fácil, mas eh tentar resumir aqui, tá? Então que que é que que é essa entrega, né? Tipo l endereço incompleto, entra na esteira e vai paraa análise manual de residência. Isso aqui que é o resumo do que que a gente vai querer fazer aqui, tá?

  
  

### **00:36:25**

  

**Renan Santos:** Problema que a gente tem hoje, a gente tem um bloqueio para lido, eh, com endereço incompleto. Eh, em resumo aqui é mais número, tá? O que ela pegou em sete dias aqui foi só número. Nenhum outro lead veio com com o restante do endereço incompleto. Mas a gente tem esse bloqueio por dois cenários, tá? número acontece em alguns casos lead for não passar o número mesmo tendo esse número internamente. Eh, ou o top, por exemplo, que tem o número e por algum motivo a gente não copia o número do lead anterior. Então, são dois casos aqui de que é uma falha mais interna, né? A gente tem esse número, não consegue trazer. Eh, e tem casos de B2B que às vezes o próprio parceiro não manda o número e às vezes ele manda e mesmo que ele mande, B2B não repassa pra gente. Então tem aí a falha pode ser interna ou externa ali nação B2B. Eles não vão resolver na causa raiz de nenhum desses casos, tá? Não como prioridade.

  
  

### **00:37:20**

  

**Renan Santos:** Então o LFM nos casos em que ele não traz número, vai continuar a se trazer. Top ali, acho que precisa de algumação manual também e parcerias também, tá? Eh, então qual que a solução que a gente pensou aqui para para poder testar B2B, que a gente precisa considerar B2B na esteira, é de aceitar o lead mesmo sem o número, porém forçar uma comprovante de renda. Acho que foi até a ideia do Vini numa agenda atrás aí que a gente fez, né? Comprovar o o endereço de renda dele. Por que que isso resolve? Eh, na comprovação de endereço tem o formulário para complementar o endereço. Eh, então a a pessoa já verifica o comprovante e preenche, complementa o endereço com que vier de comprovante, se ele tiver incompleto ou se tiver faltando algum, é, completa isso, faltando algum número ali. O o time de comercial também tem opção hoje de digitar endereço que a gente tá fazendo, tá? Por que que não dá para forçar para eles? daria mais trabalho pra gente, porque não não é obrigatório que passe por um humano para poder fazer essa adição de endereço ou o usuário pode seguir sozinho.

  
  

### **00:38:24**

  

**Renan Santos:** Então, nesse caso, usuário que segue sozinho, ele ele conseguiria seguir com o endereço incompleto. Então, isso não funciona pra gente porque ele vai travar mais pra frente, ele trava em customer. Em alguns cenários, ele trava no customer e tem cenário de de endereço, não relacionado ao número especificamente que trava em contrato depois. Então, é ruim pra gente de qualquer forma, tá? Então, travar, obrigar o le subir um comprovante de residência, resolve,

**Vinicius Rodrigues:** O

**Renan Santos:** porque ele vai ser obrigado a passar por uma análise humana ou pelo menos uma análise que a gente sabe que vai comprovar complementar o endereço dele automático, uma vez que aí a começar a atender isso também, tá? Fechou? Esse é o é a motivação aqui, tá? M. Eh, qual que é o escopo? Ah, ela enfiou dentro aqui mesmo. Esse troço tava lá para cima, tá? Eh, o escopo, eh, vamos passar pelo fluxo aqui, na verdade. Enfim, o escopo é o que eu já expliquei. Então, a ideia é na criação da Láp.

  
  

### **00:39:14**

  

**Renan Santos:** Ah, ele tem aqui, ó. Boa. Etapa que já existe, segue igual, etapa que muda. Perfeito. Então, na criação da LAP, hoje a gente tem a trava que eh descarta o lead se viesse um número. A gente vai remover essa trava, ele vai seguir um gol em e ser opcional. Ele tá focando muito no número aqui, tá? E eu pedi para ela olhar endereço completo, outros dados de endereço, porque a gente tem um cenário de endereço incompleto no caso de CP. Tem CPS que não retornam rua, bairro e às vezes cidade. Acho que é isso, rua, bairro e cidade. Eh, isso é passa pelo litforme. A linforme não trava. Então ela pode vir com o número porque a pessoa preenche o número do litforme obrigatório, mas sem o restante do endereço porque o o esse CEP não tem esses dados, tá? Então existe esse cenário também. Eu acho que ela não pegou nenhum caso, por isso que ela tá colocando número. Mas a ideia é que a gente não tr Ah, não, desculpa, ela tá pegando número porque a gente só trava por número.

  
  

### **00:40:06**

  

**Renan Santos:** A ideia é tirar a trava, mas é só para vocês saberem que eh outros dados também, não é só número, tá? Apesar dela tá aqui, exção de residência. Então, o que que a gente vai fazer? Hoje a gente já consulta a a política. Caso o endereço esteja incompleto, a gente nem precisa eh consultar a política. A gente já pode rejeitar direto a a Step, tá? Não

**Gustavo Bertolino:** É melhor deixar rodar a a política de qualquer maneira aí, em vez de a gente tomar essa decisão de maneira premeditada.

**Renan Santos:** tem necessidade, cara, porque ela, em teoria ela só, entendi, tem tem um ponto que faz sentido, tá?

**Gustavo Bertolino:** É que assim,

**Renan Santos:** Porque ela pode ter outros dados.

**Gustavo Bertolino:** a gente tá é, a gente tá absorvendo uma coisa que na verdade é da política, né?

**Renan Santos:** É, não tem necessidade para o paraa isenção, porque eu sei que eu eu sei que eu não vou isentar. Então, nesse sentido, eu acho que não precisa. Eu tô pensando aqui que pode ter dados dessa política que o pessoal consiga aproveitar.

  
  

### **00:41:02**

  

**Renan Santos:** Aí eu acho válido rodar ela. Então, deixa eu comentar aqui já. E acho que não vai não tem custo para nós disso aqui também. ao político. Boa. Aí o envio de comprovante não muda, que é etapa do cliente, vai ser exatamente igual. Validação automática hoje pode aprovar sem analista. Na verdade não pode, tá? Porque ela tá automática ela tá, ela retorna. Acho que não deveria ter tesque aqui, tá? M. Você é f\*\*\*

**Gustavo Bertolino:** M.

**Renan Santos:** que a gente tem controle, tá? Essa tec hoje é do time de trust ali. Pode ser que eles passem a a fazer análise automática, mas eu não vejo problema, tá? Porque se eles forem fazer uma uma análise automática de comprovante de endereço, eles têm que lidar também com completude do endereço noformo office necessário, tá? Então acho que fica dentro do escopo deles. Eu vou pedir pela tirada aqui porque daí não tem mudança, tá?

**Vinicius Rodrigues:** Como é que é, Ren? Você tá assumindo que essa política, essa validação automática do comprovante já considera o endereço completo?

  
  

### **00:42:40**

  

**Renan Santos:** ela deveria eh saber que se o endereço não tiver completo, ela tem que completar.

**Vinicius Rodrigues:** Mas a a política, essa política, ela não olha só pro comprovante e e relaciona ela com com o cliente. Tipo, aquele comprovante é válido e pertence a esse cliente. Ele não olha para do backoffice.

**Renan Santos:** Não olha para dado hoje não. Hoje não olha. Eh, hoje a é que hoje ela não olha porque ela não precisa, né?

**Vinicius Rodrigues:** Exato.

**Renan Santos:** Como ela sempre vai gray zone,

**Vinicius Rodrigues:** Так.

**Renan Santos:** a gente sempre vai jogar pro mano, a gente tem esse fluxo garantido de endereço, de completo do endereço. Se Trush decidir automatizar isso aqui, eles têm que lidar com esse problema de cumpletura de endereço. Talvez a verificação tenha ficado o lado deles. Enfim, eh, por isso que eu tô colocando aqui a ressalva, tá? A gente não vai ter mudança agora, mas fica a ressalva do fluxo automático. Deixa eu lembrar o que eu escrever aqui.

**Vinicius Rodrigues:** Вот.

**Renan Santos:** Fica a ressalva do fluxo automático validar se endereço está completo.

  
  

### **00:43:39**

  

**Gustavo Bertolino:** Mas aí Trust precisaria acessar e ir até o backof. Não entendi essa esse ponto também.

**Vinicius Rodrigues:** É, eh, ele a além de analisar o comprovante, né, ou documento, ele tem que olhar pros dados de endereço que que dá que tá que tá impresso para garantir que eles estão completos.

**Gustavo Bertolino:** Ah, sim. Uhum.

**Renan Santos:** Boa. Então, validação automática. Fechamos aqui. Análise manual. O que que muda na análise manual? Tá. Eh, já tem os campos lá para competentar endereço e tudo mais, só que a gente pegou um cenário uma vez que o endereço não tava completo e a proposta foi aprovada e ele seguiu incompleto e deu os problemas lá. Acho que esse na época foi de contrato ainda.

**Vinicius Rodrigues:** Угуm.

**Renan Santos:** Eh, e a gente criou uma tes ficou para CJ Tools, que era para não aprovar a tarefa. sem o endereço completo, só que a gente não chegou a implementar. Então, a minha proposta aqui é puxar essa tesc que tá lá, essa 549, que inclusive eu já puxei para dentro do escopo do eco aqui, tá?

  
  

### **00:44:53**

  

**Renan Santos:** Resumindo bem aqui o que que é, tá? Então o analista não consegue completar a tarefa. se o endereço não tiver completo, é algo que a gente já fez em outras tarefas, tá? Então imagino que não é nada muito complexo ali, né? É mais complexo do que simplesmente forçar no formulário, mas é viável para fazer. E por fim, L CMER não mudaria, ele em teoria vai passar sempre receber endereço. A gente nunca vai rodar customer sem o endereço completo. Essa é a premissa da entrega.

**Marcelo Rodrigues (Marcelinho):** Mas a validação automática a gente vai alterando na política ou do nosso lado?

**Renan Santos:** Essa aqui a gente não altera hoje porque hoje ela ela ela sempre roda GR

**Marcelo Rodrigues (Marcelinho):** É.

**Renan Santos:** zone.

**Marcelo Rodrigues (Marcelinho):** Ah, tá. É verdade. Hoje é sempre, mas quando for colocar tem que lembrar aí se a gente vai jogar pro crio, talvez essa regra tá no crio, né? E o parâmetro com opcional ali.

**Renan Santos:** Isso é aí eu não sei como que eles vão fazer com a IA.

  
  

### **00:45:47**

  

**Renan Santos:** A gente já trouxe esse ponto, tá? de que quando eles forem atender as tarefas de backoffice de residência, eles têm que completar o endereço e já existe essa essa premissa lá do fluxo de a. Então, do lado deles ali funciona,

**Marcelo Rodrigues (Marcelinho):** Hum.

**Renan Santos:** só que a IA vai atender o pós, a IA vai atender esse aqui, né, que é o backoffice.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** Então,

**Marcelo Rodrigues (Marcelinho):** Pecof.

**Renan Santos:** se esse se esse aqui passar automático,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** o endereço não estiver completo, e não resolve. tem que ser do lado deles

**Marcelo Rodrigues (Marcelinho):** É. Aí talvez a gente nem precisa criar uma política de validação automática, né? Se a já faz ali,

**Renan Santos:** a longo a longo prazo.

**Marcelo Rodrigues (Marcelinho):** não é?

**Renan Santos:** Por isso que a gente teve aquela discussão,

**Marcelo Rodrigues (Marcelinho):** Não,

**Renan Santos:** né, que é a a minha proposta lá no início é que aí a retência fica sem ir para precofice,

**Marcelo Rodrigues (Marcelinho):** não, mas é assim,

**Renan Santos:** né?

  
  

### **00:46:26**

  

**Marcelo Rodrigues (Marcelinho):** a IA ela é mais cara teoricamente, então tá certo ela responder no Residência Becofs.

**Renan Santos:** Cara, depende do fornecedor. Eles falaram que é bem barato hoje. É óbvio que o barato hoje não é barato sempre, né? Mas tem fornecedor que é mais caro,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** cara, para fazer o CR, por exemplo.

**Marcelo Rodrigues (Marcelinho):** Então, mas só que ela é mais ampla, ela faz uma análise mais não determinística ali, né? Tipo,

**Renan Santos:** Mas ainda assim, cara, de custo, pelo menos eles falaram pra gente, e eles são mais baratos do que as análises que a gente faz pro fornecedor.

**Marcelo Rodrigues (Marcelinho):** Aham.

**Renan Santos:** Então,

**Marcelo Rodrigues (Marcelinho):** Isso não é que é que o Automatic geralmente é assim, eu chamo um sistema, não tem nada não determin nosso lado. A gente pode chamar política, chamar uma coisa lá fora, entendeu?

**Renan Santos:** não entendo,

**Marcelo Rodrigues (Marcelinho):** Mas é um é um código nosso fixo ali que chama.

**Renan Santos:** tá?

**Marcelo Rodrigues (Marcelinho):** E a análise manual ela é mais ampla por você pode fazer edição, você pode fazer ela é tipo aqui uma pessoa f na tela, ela tem muito mais flexibilidade essa análise backoffice aí, né?

  
  

### **00:47:19**

  

**Renan Santos:** Isso. Mas é é que o rção automática, ele tem questão de fraude aqui também que hoje a gente não atribui a nossa IA essa responsabilidade obrigatória ali de verificação de fraude.

**Marcelo Rodrigues (Marcelinho):** Ah, sim, sim.

**Renan Santos:** Eh,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** mas é o único porque é que o fornecedor ele tem antifraude e tem o ACR. o SR do fornecedor, o custo não vale a pena, porque aí para nós é mais barato. Mais barato,

**Marcelo Rodrigues (Marcelinho):** Да.

**Renan Santos:** óbvio, contando só tokens, né? A gente não tá contando o custo dos desenvolvedores, do time, toda estrutura que se for embutir isso, talvez fique mais parelho, mas eh mas entende-se que é mais barato paraa gente do que para oferecedor.

**Marcelo Rodrigues (Marcelinho):** Mas é, mas a manutenção é baixa, né? Você cria uma vez assim, você vai dando poucas manutenções, né?

**Renan Santos:** É exato.

**Gustavo Bertolino:** Yeah.

**Marcelo Rodrigues (Marcelinho):** Угу.

**Renan Santos:** Mas ou antifraude deixa que ainda acabaria tendo de um fornecedor externo. Então é mais provável que steps que continue separado do futuro.

  
  

### **00:48:06**

  

**Renan Santos:** Deixa eu só dar o OK para ele. Ah, esperar se tiver mais comentário, daí ele faz toda uma coisa. Seguindo aqui então o que que ele sugeriu de tarefas, tá? Eh, nossa, muito, muito detalhezinho aqui. Na L application. Por que que mudança na Low Application? Queria seu com endereço que houver sem descartar por campo. O descarte hoje tá na low application.

**Gustavo Bertolino:** o descarte

**Renan Santos:** Aquele descarte que ele falou aqui, ó. É na na lap mesmo que tá então, né? Nascard lead vai para alegado.

**Vinicius Rodrigues:** É, é porque quando a gente,

**Mateus Alcova:** É hoje não falei

**Vinicius Rodrigues:** ah, desculpa, vai lá. É que quando a gente vai criar os dados baseados em acquisition, se não tem o número, a gente não cria person.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** E aí? E aí?

**Marcelo Rodrigues (Marcelinho):** Nem queria.

**Vinicius Rodrigues:** Então, a lap fica sem person. Lá na frente quando vai avançar com lead, fala: "Opa, LAP não tem um principle". E aí descarta aí aí descarta aquela lap automaticamente.

  
  

### **00:49:01**

  

**Renan Santos:** Tá. Então essa aqui é a mudança.

**Marcelo Rodrigues (Marcelinho):** Mas é esse campo obrigatório em person?

**Vinicius Rodrigues:** Não, não é obrigatório em personatório pra gente, né?

**Marcelo Rodrigues (Marcelinho):** Então a gente a gente vai ter que então na verdade passar a criar person.

**Vinicius Rodrigues:** A gente assumiu como obrigatório isso.

**Marcelo Rodrigues (Marcelinho):** Acho que essa proposta então, né?

**Vinicius Rodrigues:** Criar peça mesmo se não tiver o número.

**Marcelo Rodrigues (Marcelinho):** Ah, entendi.

**Vinicius Rodrigues:** Exato.

**Gustavo Bertolino:** Isso

**Renan Santos:** Boa.

**Mateus Alcova:** mesmo ou qualquer outro dado de endereço, né? Porque o endereço e só para entender,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Mateus Alcova:** ele vem de acquisition, então porque eu não preencho ele.

**Marcelo Rodrigues (Marcelinho):** Sim.

**Vinicius Rodrigues:** Aquisition manda o você bota o CP, né,

**Gustavo Bertolino:** é misto.

**Vinicius Rodrigues:** lá no lead form.

**Renan Santos:** C

**Mateus Alcova:** Ah, é o CEP, verdade, lembrei do CP.

**Vinicius Rodrigues:** Aí, aí é tanto que quando a quando a gente vai criar a peça,

**Mateus Alcova:** Legal.

**Vinicius Rodrigues:** a gente pega, bate no CPI, que é IPI que ele acreditas, e busca o endereço completo.

  
  

### **00:49:40**

  

**Mateus Alcova:** Aham.

**Vinicius Rodrigues:** Aí é nesse que pode vir faltando os dados que o Renan comentou, né, que é é rua e bairro. Cidade vai vir porque não tem CP sem cidade, né? Eh, o que acontece é ter um CEP único pela cidade inteira. Então a cidade vai é garantido que tem mais bairro e e Exato.

**Marcelo Rodrigues (Marcelinho):** É, esse é um número era importante.

**Renan Santos:** é ruim.

**Mateus Alcova:** Eh,

**Renan Santos:** Eu já vi isso em cidade, cara. Não sei se era o mesmo problema do CP,

**Vinicius Rodrigues:** Ô louco.

**Renan Santos:** mas teve campo, já veio endereço só com o país ali. Mas aí pode ser que alguém modificou,

**Vinicius Rodrigues:** Sim.

**Renan Santos:** pode ser coisa antiga,

**Vinicius Rodrigues:** Não,

**Mateus Alcova:** mas

**Vinicius Rodrigues:** mas aí, mas aí só para só para ficar claro, a gente vai assumir que se não tiver cidade também tá OK de seguir.

**Renan Santos:** tá? OK.

**Mateus Alcova:** É,

**Renan Santos:** Isso aqui qualquer

**Mateus Alcova:** eu acho que eh qualquer dado, né, Renan? Então, de endereço, que é o que, na verdade, os dados obrigatórios que não forem preenchidos, só o complemento que não é obrigatório, né, quando se fala de endereço, né?

  
  

### **00:50:25**

  

**Renan Santos:** isso.

**Mateus Alcova:** Perfecto.

**Renan Santos:** É, mas é um bom ponto agora,

**Mateus Alcova:** Beleza.

**Renan Santos:** tá? Porque eu coloquei para dados de completude lá, que é quando falho que é rua, bairro e ela pegou cidade porque eu falei cidade, mas é porque Vini falou cidade sempre vem. Eh, só que se do CEP vier incorreto, por exemplo, não vier nenhum CEP, a gente pode seguir também. Não tem porque a gente travar aqui, porque se eu vou obrigar fazer a comprovação e tem que táar,

**Marcelo Rodrigues (Marcelinho):** É, o comprovante já serve como preenchimento, né?

**Mateus Alcova:** É,

**Renan Santos:** então acho que é qualquer dado de endereço daí,

**Mateus Alcova:** faz sentido.

**Renan Santos:** tá? Eu vou pedir para ela deixar mais claro aqui só,

**Mateus Alcova:** Beleza.

**Renan Santos:** mas pode ser qualquer dada.

**Marcelo Rodrigues (Marcelinho):** Sh.

**Mateus Alcova:** Ela

**Renan Santos:** Beleza. A observação daí vocês lem depois lá. Eu vou postergar aqui. Vamos direto pro próximo. Long products. Uma regra, uma regra só. É, é engraçado que eu falo coisa no chat para ela que não é para ela colocar no texto, mas ela vai e coloca.

  
  

### **00:51:24**

  

**Renan Santos:** Ela tinha sep ela,

**Marcelo Rodrigues (Marcelinho):** K.

**Mateus Alcova:** se baseia,

**Renan Santos:** ela,

**Mateus Alcova:** né?

**Marcelo Rodrigues (Marcelinho):** Uma

**Renan Santos:** ela tinha criado duas tarefas de Lord. Eu perguntei, mas por que que são duas? Eu não entendi. É porque parecia a mesma coisa nas duas que ela descreveu. Eu falei: "Para mim parece a mesma coisa". Aí ela me respondeu no chat, "Ah, não, é uma regra só, não precisa ser dúa." Só que ela falou aqui, ó, tipo, uma regra só.

**Marcelo Rodrigues (Marcelinho):** regressa.

**Renan Santos:** Endereço home do requester completo aplicado em dois pontos da cadeia de residência. Acho que isso que ela tinha feito, dois pontos. Na exção de endereço incompleto, grava resid validation como reject sem chamar a policy. Aqui eu vou só reforçar, né? Na validação automática do comprovante, endereço incompleto vira GRE zone para o caso sempre passar. Aqui é sem mudança.

**Gustavo Bertolino:** a gente preenche algum dado de endereço com o resultado desse skip,

**Vinicius Rodrigues:** Não.

**Gustavo Bertolino:** por exemplo,

**Vinicius Rodrigues:** Угуm.

  
  

### **00:52:23**

  

**Gustavo Bertolino:** veio algum valor pendente e aí no nessa política teve retorno ali.

**Renan Santos:** A política não preenche nenhum dado hoje. Ela nem traz dados, acho, do endereço. Ela ela consome os dados que a gente passa para ela, né?

**Gustavo Bertolino:** M.

**Renan Santos:** Uma dúvida que eu fiquei agora, a gente abrindo para qualquer dado de endereço, eu não sei se, por exemplo, o CP não é obrigatório para ela. Se eu não tiver CP, não faz sentido rodar política. Ela deve ser o mínimo que ela precisa ter receber.

**Gustavo Bertolino:** É, então tô pensando nesse cenário de tipo rodar a política mesmo que a gente vai tipo forçar o rejected ali, sabe?

**Vinicius Rodrigues:** Por Ла.

**Gustavo Bertolino:** Porque na na minha na minha cabeça deveria rodar a política justamente para ela

**Marcelo Rodrigues (Marcelinho):** Não, mas o comprovante de residência

**Gustavo Bertolino:** recusar o que a gente faria aqui do nosso lado, pra gente não fazer isso do nosso lado, entendeu?

**Renan Santos:** Para a política, ela define isenção de comprovante de residência. Ela pode aprovar mesmo sem alguns dados, porque ela tem uma regra interna dela.

  
  

### **00:53:17**

  

**Gustavo Bertolino:** Ah\!

**Renan Santos:** Só que a gente tem esses dados como obrigatórios em outras etapas. para no customer.

**Vinicius Rodrigues:** Угу.

**Renan Santos:** No customer pode passar sem alguns dados também lá no contrato que é obrigatório ter tudo, ter o dado completo, porque é o que a gente passa pro Detran. A hora de passar pro Detan eu preciso ter todos os dados.

**Gustavo Bertolino:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Mas hoje tudo greayone,

**Renan Santos:** Tem mais preço.

**Marcelo Rodrigues (Marcelinho):** não é? Hoje tá chumbado tudo greyzone.

**Gustavo Bertolino:** De qual?

**Renan Santos:** Você tá é do skip ou do outro?

**Marcelo Rodrigues (Marcelinho):** O skip, o skip sempre vem rejected,

**Renan Santos:** O skip não,

**Marcelo Rodrigues (Marcelinho):** certo?

**Vinicius Rodrigues:** Não,

**Gustavo Bertolino:** Não.

**Vinicius Rodrigues:** olha a prova

**Renan Santos:** de residência não.

**Marcelo Rodrigues (Marcelinho):** Ou não? Ah, não, ele processa.

**Renan Santos:** Não,

**Marcelo Rodrigues (Marcelinho):** É verdade,

**Renan Santos:** o que sempre vem GR zone é o de baixo.

**Mateus Alcova:** Sh.

**Marcelo Rodrigues (Marcelinho):** confundi o É.

**Renan Santos:** Acho que você confundiu o que tá no mesmo texto aqui, né?

  
  

### **00:53:51**

  

**Renan Santos:** É o é o da da análise automática lá.

**Vinicius Rodrigues:** é o flex residência, né? Ele funciona bem já.

**Marcelo Rodrigues (Marcelinho):** Ча.

**Vinicius Rodrigues:** Ô Renan, mas esse ponto do CEP, se não viesse CP de acquisition ou for um CP inválido na hora que a gente consultar, a gente deveria barrar lá lá na lá na criação da própria person, né,

**Renan Santos:** Sem acho que sem CEP deveria barrar.

**Vinicius Rodrigues:** cara? Sem CP você não tem nada, você não tem nem tem nem como confirmar que é Brasil.

**Gustavo Bertolino:** Não,

**Renan Santos:** Mas se eu barrar eu faço Se eu barrar eu faço o que com que se lide?

**Gustavo Bertolino:** mas pode ser

**Vinicius Rodrigues:** Ué, não dá para fazer o que a gente faz hoje, que é, pô, não deu para criar.

**Gustavo Bertolino:** descartar.

**Renan Santos:** Não, eu eu não descarto. Eu jogo pra esteira antiga. A esteira antiga descarta quando não tem sep ou ela segue? Esse que é esse que é o ponto. Tipo, pensa no futuro que eu não tenho fall. O lead veio sem o CP.

  
  

### **00:54:36**

  

**Vinicius Rodrigues:** Tá.

**Renan Santos:** Vamos dizer que ele veio sem CP porque sei lá, faleou a consulta de acquisition. É que se falar consulta não tem nada nenhum, né?

**Vinicius Rodrigues:** É,

**Renan Santos:** Mas enfim,

**Vinicius Rodrigues:** não tem.

**Renan Santos:** vamos dizer que veio sem C,

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** sei lá, não sei da onde que não veio esse C. Eh, que que eu faço com esse vídeo? Tipo, eu descarto e e ele não pode retornar ou vai para

**Vinicius Rodrigues:** Ja.

**Renan Santos:** uma, não sei, porque antes a gente tinha o time de processamento, não existe mais esse conceito. O que o que se ele for paraa política de crédito e a política de crédito aprovar ele sem

**Vinicius Rodrigues:** Угу.

**Renan Santos:** endereço, não veja o problema do Libir. Acho que a gente só tem que eh ter tipo um reforço, né? Se veio para algum dado faltante, eu tenho que obrigar ele a completar esses dados. Hoje a gente tá seguindo pelo caminho mais curto, que é eu pedir comprovante que resolve. Caminho melhor seria eu pedir o endereço, pedir para essa pessoa completar o endereço em tela, igual a gente faz a ser antiga,

  
  

### **00:55:27**

  

**Vinicius Rodrigues:** Угу.

**Renan Santos:** que a série antiga tinha, não sei se tem ainda, mas ela tinha uma tela de dados residenciais, dados pessoais, uma coisa assim, que tinha um endereço, quando o endereço não tava completo, aparecia o endereço nessa tela para ele complementar e aí rodava o flex residência depois disso que era ruim lá porque, enfim, ficava bloqueando outras outras tarefas, mas era assim que funcionava ali na antiga. Então eu eu vou eu vou abrir essa dúvida para negócio aqui, então eu vou colocar e deixar como dúvida de negócio, tá? tratar te verificar com a gente.

**Vinicius Rodrigues:** Ah, mas vai, vamos, vamos. Se não tiver CP, avança com lead sem endereço mesmo, tipo, o endereço vai vir vazio e aí a gente aqui encaminha para para análise manual. Ele só vai ter que preencher o endereço completo, né?

**Renan Santos:** É, mas só eu vou pedir para verificar aqui. Então, cadê meu comentário? Pode ser opacional para caridade interessar monstores da monitor para ver de porcaria.

**Vinicius Rodrigues:** A gente só precisa de endereço lá pro que é mesa.

  
  

### **00:56:36**

  

**Vinicius Rodrigues:** É, né? A a única etapa que depende,

**Renan Santos:** O o endereço é pro Detru, cara. A gente passa o endereço completo pro Detru.

**Vinicius Rodrigues:** não. Sim, sim. Como eu falo na nossa esteira que ele obriga você ter um dado de endereço, é só para é só na hora que a gente vai parametrizar aqui o IC.

**Renan Santos:** Hoje QC e contrato. Uma das etapas de contrato foi criado um bloqueio lá, se tiver faltando endereço,

**Vinicius Rodrigues:** Угу.

**Renan Santos:** para não criar o contrato, porque se criar o contrato sem endereço completo tem que fazer o distrato. Aí esse bloqueio foi feito lá pelo time de cont, se eu não me engano. Cara, eu tô falando, mas tô pensando onde que eles teriam feito esse bloqueio, sabe? Tipo, porque hoje o é o L products que faz todo a sincronização ali, né? Então, mas eu lembro disso, tá? Lembro de uma trada, daí vai lhe confirmar. Nor Customer é certeza porque ele sempre cai sem o número. Mas como eu falei, a gente já teve casos que Nor Customer passou sem o endereço completo.

  
  

### **00:57:25**

  

**Renan Santos:** Talvez tinha um número, mas não tinha os outros dados, sabe? E aí, certo? Daí não sei para que que no mercou, mas enfim, tem que pegar casa a casa para ir primeiro. Beleza? Eh, e por último, ah, por último é o backofice que eu já tinha explicado lá, tá? É bloquear a aprovação da tarefa se o endereço não ficar completo, pra gente poder forçar o completar o endereço. E aí vai ficar claro lá quando esver o campo de endereço, tá? Mas reforçando que o complemento é o único opcional. Então, quando eu falo completar endereço, é todos os dados não opcionais. Eh, o complemento, eu acho que para nós não é importante, tá? Não vai barrar em customer se o complemento não bater com birô e Detran não vai ligar pro complemento também, imagina. Então, não, não tem preocupação, tá? É só os dados obrigatórios mesmo. Aí tem uma ressalva sobre reestruturação.

**Mateus Alcova:** Ah.

**Renan Santos:** Só acho que só para vocês saberem, né? A gente não precisa entrar muito em detalhe não.

  
  

### **00:58:22**

  

**Renan Santos:** A gente não vai implementar nada de reestruturação. Já daria para fazer o a a questão do que a gente vai mudar em prodia o mesmo pros dois clubes que ele trouxe aqui. Só que eh qual que era o que mudava?

**Mateus Alcova:** o orquestrador, mas não se encaixa no orquestrador.

**Renan Santos:** Eu não achei o ponto aqui. Você achou aqui ó. Hoje recência análise da prova isenção direta para respiração. Espera a residência refira terminal e saou tempor. Ah, levar aqui, ó. Levar a regra para lá existe criar essa cadeia no workflow de sustração. É isso que falta lá dentro e alinhar com o time deles. Eu acho que o problema de top é que eles nem têm tarefa de residência lá. Eles não têm isso no fluxo porque para eles não era necessário, nunca é necessário comprovante para top. Então, no caso de top ali,

**Vinicius Rodrigues:** M.

**Renan Santos:** eles vão ter que reformular já um fluxo melhor do que o nosso. Essa solução não vale para eles, sabe?

  
  

### **00:59:19**

  

**Renan Santos:** Não, não funcionaria para eles. Só tô com um receio agora dele falar que o Long Product são o mesmo pros dois. Se eu mudar isso aqui no Long Products,

**Vinicius Rodrigues:** A tratativ, a tratativa é a mesma, não da do resultado da da isenção,

**Renan Santos:** é,

**Vinicius Rodrigues:** do resultado do comprovante.

**Renan Santos:** é, então esse é um receio agora, cara.

**Vinicius Rodrigues:** É, mas deixa essa regra de de olhar pro pra completude do endereço só se for first l. A gente já faz isso ao longo da esteira em vários momentos.

**Renan Santos:** M. เ

**Vinicius Rodrigues:** Eh Yeah. Eu tava, olhei aqui, a gente usa o endereço da para fazer o Sim. Quando a gente confirma a titularidade do veículo, a gente pega o endereço para passar pro endereço de licenciamento do veículo. Só que hoje se esse endereço tiver inválido ou tiver incompleto, a gente não dá, não trata como erro. A gente emite um logo de erro, mas deixa, deixa passar. Então efeito colateral aí é que não vai ter o syn do endereço do cliente, tá?

  
  

### **01:00:23**

  

**Vinicius Rodrigues:** O o endere de licenciamento vai vir vazio mesmo se o cliente for o dono do veículo paraa lead B2B, entendeu?

**Renan Santos:** Mas o endereço a gente não faz isso numa etapa mais eh mais para frente ali

**Vinicius Rodrigues:** Não, titularidade é uma das primeiras coisas que a gente faz,

**Renan Santos:** de mais.

**Vinicius Rodrigues:** né?

**Renan Santos:** Sim, a gente valida a titularidade.

**Vinicius Rodrigues:** E aí se e se ele se o cliente for dono do veículo, a gente pega o endereço do do cliente e joga pro endereço de licenciamento.

**Renan Santos:** Ah, é nessa etapa eu achei que a gente fazia tudo lá na de formalização, cara.

**Vinicius Rodrigues:** Não,

**Renan Santos:** Ah,

**Vinicius Rodrigues:** formalização vai vai pode alterar esse endereço se precisar, mas ele ele já vem ele já vem pré-preenchido.

**Renan Santos:** então eu passei uma notícia,

**Marcelo Rodrigues (Marcelinho):** Bit vai tudo Ah.

**Renan Santos:** passei uma notícia falsa para frente aí, cara. Ah, não, eu tô confundindo com F, cara,

**Vinicius Rodrigues:** Não, não é, é não é diferente.

**Renan Santos:** porque tem aquele complemento, mas aquele endereço de licenciamento quando a UEF é divergente, a gente em teoria precisa trocar ele, certo?

  
  

### **01:01:19**

  

**Renan Santos:** Mas então ele não fica vazio, ele tá sempre preenchido quando a gente faz verificação de UEF.

**Vinicius Rodrigues:** Vi, ele tá preenchido. O que vai acontecer é que você tem que trocar aquele endereço,

**Renan Santos:** Ah, tá.

**Vinicius Rodrigues:** mas ele já vem,

**Renan Santos:** Eu achei que ele podia,

**Vinicius Rodrigues:** ele já vem preenchido.

**Renan Santos:** eu achei que ele viria vazio. Eh, putz, isso é um bom ponto, tá? Aí vai dar essa incoerência coisa,

**Marcelo Rodrigues (Marcelinho):** Vai tudo cair paraa formalização, né?

**Renan Santos:** a gente, pior que não, ele pode passar automático, mas vai com essa incoerência pra frente ali, tipo, vai ter o endereço completo na no sei lá,

**Vinicius Rodrigues:** Isso é bom

**Renan Santos:** vai chegar no contrato e e pior que o endereço do contrato acho que é esse licenciamento,

**Vinicius Rodrigues:** ponto.

**Renan Santos:** cara, vai dar ruim mesmo.

**Vinicius Rodrigues:** É bom ponto.

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** É porque a gente só olha,

**Marcelo Rodrigues (Marcelinho):** a gente tem que validar isso.

**Vinicius Rodrigues:** é que a gente hoje a gente só olha pro endereço de licenciamento quando acusa o F divergente.

  
  

### **01:01:59**

  

**Vinicius Rodrigues:** Aí sim eles param para ver o endereço. Mas se Mas se tiver OK, se a UEF do veículo for mesmo UEF do cliente, a gente segue em frente.

**Renan Santos:** Mas aí então, Vini, a gente hoje a gente vai ter que se incar sempre, vai ser é o problema de ter dois endereços, né? Eh, porque mesmo mesmo sem essa entrega aqui, tá? Hoje a gente permite editar endereço. Se editar endereço ali já dá inconsistência hoje,

**Vinicius Rodrigues:** Sim.

**Renan Santos:** né? Porque eu tô itando só na person, não na do asset.

**Vinicius Rodrigues:** Sim.

**Renan Santos:** Eh,

**Vinicius Rodrigues:** Eh,

**Renan Santos:** só que eu não sei se uma sincronização automática é o ideal, porque tem um cenário em que eu quero que o endereço seja diferente, porque eu vou, eu tô afirmando que eu vou trocar o endereço, né?

**Vinicius Rodrigues:** mas é isso, é uma edição manual, né, no backoffice.

**Renan Santos:** Então é isso que eu tô falando, não dá para sincronizar automático. A minha ideia era tipo,

**Vinicius Rodrigues:** Ah,

**Renan Santos:** ah,

**Vinicius Rodrigues:** perfeito.

**Renan Santos:** editou o endereço, sincroniza com o deet.

  
  

### **01:02:48**

  

**Renan Santos:** Eh,

**Vinicius Rodrigues:** Não é, é,

**Renan Santos:** só que nesse caso não dá para fazer.

**Vinicius Rodrigues:** é. Acho que não rola.

**Gustavo Bertolino:** M.

**Renan Santos:** Bom, é um problema fora desses campos aqui, tá? Mas que a gente tem que observar, eu acho que é o problema hoje já tá,

**Vinicius Rodrigues:** Mas aí, Renan, dá para confir, dá para alinhar isso com formalização de que para eh a gente vai ter um novo perfil de cliente que pode vir com endereço vazio e aí esses clientes podem ter o endereço deciamento eh não não presente, né? Vai tá vai tá vazio e a informalização também avaliar isso antes de avançar com lead.

**Renan Santos:** o endereço de de licenciamento nem Ah, tá aparece lá na tarefa de formalização, né?

**Vinicius Rodrigues:** É, mas o problema é se o le foi aprovado na informalização, né,

**Renan Santos:** Ele pode ser prova automática.

**Vinicius Rodrigues:** pela polícia de contrári. É, pronto,

**Renan Santos:** É,

**Vinicius Rodrigues:** tô na cabeça que sempre vai passar para alguém.

**Renan Santos:** aí a gente teria que fazer uma solução como do Marcelinho, tipo se o endereço diverge, eu teria que jogar para formalização, formalização como dia manualmente.

  
  

### **01:03:43**

  

**Renan Santos:** É ruim. É ruim não, né? vai acontecer nos casos que foi necessário ajustar, mas todo o B2B vai cair para formão.

**Marcelo Rodrigues (Marcelinho):** Tem que ter um goleiro, né? Tem que ter um goleiro

**Renan Santos:** To todo B2B vai cair, por exemplo. Não sei se o volume do B2B é muito muito maior, mas cara, é um volume grande que não vai poder passar automático.

**Marcelo Rodrigues (Marcelinho):** que é grande, viu?

**Renan Santos:** Talvez a gente tenha que fazer uma sincronização adicional aí no no próprio na própria tarefa de residência lá, tá?

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** Tem os dois endereços lá para editar.

**Vinicius Rodrigues:** Nossa, eu eu f\*\*\* que essa esse endereço, esse sync do endereço em asset, ele é base, ele só ele só faz o sy se o que se o se ai como é que era o sy automático, porque assim que a gente identifica que o cliente é o dono, a o asset já faz o sim.

**Gustavo Bertolino:** Че?

**Vinicius Rodrigues:** Pô, agora eu tô na dúvida como que é. Ah, lembrei. Desculpa, lembrei.

  
  

### **01:04:39**

  

**Vinicius Rodrigues:** Como que é, como é que funciona o sync? Quando a gente identifica que é o dono, a gente dá um sync noer do asset, porque fala, tá, tá, acabei de confirmar que esse cliente aqui é o dono do veículo. Nesse cinco do ANE, a gente também leva o endereço junto, porque se ele é o dono, então o endereço de licenciamento do veículo é esse. Então, AS, é porque AS a gente naquela época a gente tinha aquela ressalva de que AST só deve se basear no que vem de política, né? Não pode deixar edição aberta.

**Renan Santos:** Sim.

**Vinicius Rodrigues:** Mas tá aberto no fim.

**Mateus Alcova:** Não.

**Vinicius Rodrigues:** Ficou aberto, né? Porque o backoffice tem um pet para essa informação,

**Renan Santos:** Sì.

**Vinicius Rodrigues:** né? No fim uma fonte segura,

**Renan Santos:** é que eles consideram o becoffice a gente, né?

**Vinicius Rodrigues:** né?

**Renan Santos:** Eles é bom porque ass é nossa,

**Vinicius Rodrigues:** É,

**Renan Santos:** né? Tipo, é a gente, né? A gente tá considerando aqui,

**Marcelo Rodrigues (Marcelinho):** É nosso.

**Vinicius Rodrigues:** a gente é, vamos falar a gente.

  
  

### **01:05:21**

  

**Renan Santos:** a gente tá considerando que é seguro.

**Mateus Alcova:** Ne.

**Renan Santos:** Eh,

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** cara,

**Marcelo Rodrigues (Marcelinho):** já chegando posso atrás, né?

**Renan Santos:** acho que a solução seria postergar postergar sing,

**Vinicius Rodrigues:** É.

**Renan Santos:** só que postergar essa sing significa eu criar uma step nova automática, só para fazer essa sincronização.

**Gustavo Bertolino:** M.

**Renan Santos:** Senão a gente teria que embutir de novo. É, é, é f\*\*\* porque a gente já fez isso várias vezes, né? Mas ter que butir mais uma regra lá no formalization análisis que é o já bastante

**Vinicius Rodrigues:** Eh Ja.

**Gustavo Bertolino:** É, e seria um step e seria um step após essa atualização manual,

**Renan Santos:** vocês você para mim é um step

**Gustavo Bertolino:** né, do endereço.

**Renan Santos:** puster entre normer fation analysis talvez de c de dados

**Vinicius Rodrigues:** Угуm.

**Marcelo Rodrigues (Marcelinho):** Mas o lower customer, esses Yeah. Aí são dados de endereço da pessoa, não é?

**Renan Santos:** É, não, o que a gente tá falando aqui é que o o endereço da pessoa vai tá correto,

**Marcelo Rodrigues (Marcelinho):** Não usa no custom.

  
  

### **01:06:05**

  

**Renan Santos:** mas a sincronização com os dados de asset, de endereço, licenciamento não vão tá nor customers é só o da pessoa.

**Marcelo Rodrigues (Marcelinho):** Ah, tá.

**Renan Santos:** Teria que ter tipo uma CNC de asset em algum momento ali.

**Gustavo Bertolino:** Pera aí, como que é o cenário? O endereço da pessoa vai est completo, certinho, mas o asset não vai tá sincronizado.

**Renan Santos:** Isso desenhando o fluxo aqui,

**Vinicius Rodrigues:** Não vai ter o endereço de licenciamento, né?

**Renan Santos:** né? AT nasce com o endereço do necessamento vazio.

**Gustavo Bertolino:** Ah, tá.

**Renan Santos:** Aí o quando a gente verifica que o cliente é dono do veículo, a gente pega o endereço desse cliente e aqui eu tô ignorando o garetidor, qualquer outra coisa.

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** É o cliente que estaria pro principal,

**Gustavo Bertolino:** Угу.

**Renan Santos:** né? e copia esse endereço dele lá para AS. Eh, lá na frente formalização, caso a UFD divergência, é possível alterar esse endereço de licenciamento, eh, que até um problema lá, né? Porque o endereço de licenciamento para alterar não é nem formalização que altera, vai para comercial, para comercial alterar, porque a premissa do endereço de licenciamento era o cliente poder trocar o a informar o endereço do veículo de um estado diferente do dele, que daí não é o endereço dele.

  
  

### **01:07:09**

  

**Renan Santos:** Essa era a premissa. E aí o o pulir automático é porque a maioria carro tá no mesmo endereço, sabe? Então precisa preencher sempre. Eh, talvez isso daí que virar uma etapa mesmo, cara.

**Mateus Alcova:** Eh,

**Renan Santos:** Mas eu eu tô

**Mateus Alcova:** Eh

**Gustavo Bertolino:** Mas eh você tá falando que a sincronização eh no momento que ela ocorre, o endereço não tá completo ainda, por isso que ela vai vazia. É isso.

**Renan Santos:** não, a sincronização vai ocorrer com o endereço que a que tiver disponível. Se o endereço tiver faltando campo,

**Gustavo Bertolino:** Isso.

**Renan Santos:** ela vai sincronizar a falta do campo.

**Gustavo Bertolino:** E isso.

**Renan Santos:** Só que a gente tá jogando para tarefa de residência, para comprovante, que ele pode completar o endereço ali. Se completar o endereço dali, vai est completando o endereço de person, mas o de vai continuar com a sincronia errada com os dados voltantes.

**Gustavo Bertolino:** Entendi. É, eu entendi. O endereço é completado, mas a etapa de sincronização rodou antes, né? É isso, é esse o ponto que eu quero entender,

  
  

### **01:07:58**

  

**Renan Santos:** Isso é isso.

**Vinicius Rodrigues:** Falei besteira.

**Gustavo Bertolino:** tá bom?

**Vinicius Rodrigues:** Falei besteira. Juntei duas coisas em uma. Eh, falei besteira. Quando quando o cliente é o dono do veículo, a gente só sincroniza o do veículo. Então, quando que a gente sincroniza o endereço do veículo, o endereço deciamento depois da política de contrato?

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** Então,

**Marcelo Rodrigues (Marcelinho):** Ah,

**Mateus Alcova:** Depois do quê?

**Renan Santos:** Boa.

**Marcelo Rodrigues (Marcelinho):** boa.

**Vinicius Rodrigues:** já lceira,

**Marcelo Rodrigues (Marcelinho):** Perfeito.

**Mateus Alcova:** Depois do quê,

**Vinicius Rodrigues:** é,

**Mateus Alcova:** Benf?

**Vinicius Rodrigues:** eh, deu, quando quando a política de contrato finaliza, independente se deu approv, grone,

**Mateus Alcova:** Ah\!

**Vinicius Rodrigues:** o que for, a gente pega o endereço do cliente e joga pro endereço de licenciamento depois.

**Mateus Alcova:** Ah\! Então me tá atualizado.

**Marcelo Rodrigues (Marcelinho):** О.

**Vinicius Rodrigues:** Aí beleza.

**Marcelo Rodrigues (Marcelinho):** M.

**Mateus Alcova:** Ah, que bom\!

**Vinicius Rodrigues:** Aí deu grayone vai cair pra mesa. A mesa vai ver que o F divergente, ela vai ter um endereço completo, mas vai ter que alterar caso o cliente eu pite por transferir.

  
  

### **01:08:40**

  

**Vinicius Rodrigues:** É isso, gente. Foi mal. Eh, confundi as duas coisas aqui. Então, felizmente tá certo.

**Renan Santos:** Boa, boa.

**Mateus Alcova:** Que bom,

**Renan Santos:** Menos mal.

**Mateus Alcova:** cara\! Menos mal. Nossa,

**Marcelo Rodrigues (Marcelinho):** Muito bom.

**Vinicius Rodrigues:** Hã,

**Mateus Alcova:** que bom.

**Vinicius Rodrigues:** ó, engraçado que eu mesmo lembrei do problema, eu mesmo enganei e agora voltei para pro lugar certo. Então,

**Renan Santos:** você cria o problema,

**Mateus Alcova:** É mesmo.

**Vinicius Rodrigues:** ó,

**Renan Santos:** você resolve o problema.

**Mateus Alcova:** É isso aí.

**Marcelo Rodrigues (Marcelinho):** É que você tava você tava em modo replay,

**Vinicius Rodrigues:** -1 + 1 zerou.

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** Yeah.

**Marcelo Rodrigues (Marcelinho):** Tá bovendo.

**Mateus Alcova:** é criar seus problemas.

**Vinicius Rodrigues:** Ai, ai.

**Marcelo Rodrigues (Marcelinho):** M replay. Lembrou como é que foi aí volta?

**Vinicius Rodrigues:** Sim.

**Renan Santos:** Eh, vamos escolher as regras para especificar para especificar para transferir regras paraar apenas Boa. É isso aí. Já aceita endereço sem número. Swer address registro e segue com o endereço do don está completo.

  
  

### **01:09:35**

  

**Renan Santos:** Não sei o que é isso, mas tá OK aqui. Tá. E ok para tributo de análise de contrato trata número compcional. Beleza. Atenção. Análise do garantidor exige um número com do endereço do garantidor. Sim.

**Vinicius Rodrigues:** Esse é esse aí,

**Renan Santos:** Esse aqui tá pegando rápido não tem.

**Vinicius Rodrigues:** ó. Esse cinco, esse cinco, esse cinco addressers round aí é a gente acabou de falar.

**Renan Santos:** Boa. Esse é o Aler.

**Vinicius Rodrigues:** Isso é,

**Renan Santos:** Curioso que o nome dele é Alner, né? Tá. Tá. Por isso que a gente tá ficando ali, né?

**Vinicius Rodrigues:** é,

**Renan Santos:** Tá.

**Vinicius Rodrigues:** ficou zo isso que me levou a achar que era quando fazia o ali, né? Aí zoou tudo.

**Renan Santos:** Boa. Aí fechei o refinamento. Reestruturação. Abrimos itens separados para criar cadeia de residênciação. Não faremos nada.

**Marcelo Rodrigues (Marcelinho):** Eu

**Renan Santos:** DMR aquil necessários condição. Ligar. Ah, isso aqui eu deixei essa dúvida aqui que eu fiquei um pouco na questão do log.

  
  

### **01:10:31**

  

**Renan Santos:** Eu acho que ligar f frag não é necessário, mas ele deu uma sugestão de trocar o log de descarte por métrica de lead que entra com o endereço incompleto. Então daria seria basicamente manter o log do descarte, mas é um log de diferente dele, né?

**Mateus Alcova:** Acho legal.

**Renan Santos:** Tipo usuário aprovado sem

**Mateus Alcova:** Acho da hora manter assim,

**Renan Santos:** flag

**Mateus Alcova:** até pra gente ver,

**Renan Santos:** certo.

**Mateus Alcova:** por exemplo, em caso do B2B entrar na esteira, vai vir bastante, né? Pelo que eu vi na trade. É isso, né?

**Renan Santos:** Desculpa, não entendi a dúvida.

**Mateus Alcova:** Ah, em caso de B2B entrando na esteira, eh, clientes que vêm de B2B em parcerias, né, possivelmente tem no endereço, não tá OK, né?

**Renan Santos:** É, todos eles estão vindo sem número.

**Mateus Alcova:** Ah, então boa.

**Renan Santos:** Então vai vai ter essa vai ter esse log para todos os ordem de entrega. As três tarefas precisam ir juntas. Eu não entendi porque que eles sempre acham que tem que juntas, mas em teoria o três é independente, o dois é independente, só o primeiro que precisa que os outros dois sejam feitos, né?

  
  

### **01:11:45**

  

**Renan Santos:** Faz sentido para vocês? Eu preciso colocar a regra no long para se o endereço vierem incompleto ele tomar a ação. Preciso confirmar, garantir que o backofice esteja fazendo esquema lá de completar endereço. Feito isso, Posso liberar isso aqui, né? Isso aqui eu que liberaria. Dois e três são independent independente. Isso independe das duas. Boa. Vou atualizar então o mat o o artefato.

**Mateus Alcova:** Beleza.

**Renan Santos:** Pedir para ele autorizar o épico.

**Mateus Alcova:** Aham.

**Renan Santos:** Depois se eu dar uma revisão final aqui, daí só se tá tudo certinho. Eu pedi para ele criar só o épic. Eu acho que ele não criou os testes daí a partir do que você faz o processo lá para criar as testes daí. Então,

**Mateus Alcova:** Tá bom. Beleza.

**Renan Santos:** depois mandem uma noite, tá? para outra agora. Eh, a gente pro time para pradeir do time de Rome ali. A gente vai conversar com eles lá sobre a mudança. Teoricamente hoje eu já coloco acho que o Léo ali, que é a recomendação do do Ronaldo, tá?

  
  

### **01:13:10**

  

**Renan Santos:** Nos nossos canais e tudo mais. Eh, como amanhã a gente não tem Ah, não, a gente tem dele sim, aqui aqui tem dele, né? É que eu não participo nunca. Aí eu já vou pedir só para vocês darem um apoio para ele, porque é o que o Ronaldo falou, ele já tem algum contexto do que a gente tá fazendo aqui, porque a gente tá implementando isso em home. Então ele sabe da Lap, o arquitetor adquistrador, sabe do Rome Productement para home lá, um pouco do web também ele ele já viu. Eh, isso falando dos dois, tá? Ele independente dos dois que vierem, né? Eh, mas das demandas que a gente tem aqui, eles não mexeram em nada praticamente de alto, tá? E acho que nenhum dos dois tem contexto de alto.

**Gustavo Bertolino:** Ah.

**Renan Santos:** Um deles veio mais de home e o outro tava em autofim já a maior parte do tempo. Então, mais uma ajuda para contextualizar eles ali, tá? Eh, aí qualquer coisa a gente define um um parceiro aí, como é que a gente chamava lá?

  
  

### **01:13:53**

  

**Renan Santos:** Burry, né?

**Mateus Alcova:** B

**Renan Santos:** Define um budry aí. Define um bud ali para dar uma ajuda esses primeiros dias aí, tá?

**Gustavo Bertolino:** O bará, cara,

**Renan Santos:** Pera o quê?

**Gustavo Bertolino:** já foi para rodar ali, ó. Me dá o contexto do No Produx. me d contexto orquestrador

**Renan Santos:** Não é uma ideia, cara. Não é uma ideia, né? Você tem um banner de com do das documentações. Já tem dá para dar com texto de código, documentação, datadog, cara.

**Mateus Alcova:** Sei,

**Gustavo Bertolino:** inclusive sugestão lá pro time de AE/HE e Factory, né?

**Mateus Alcova:** cara. E você sabe o que eu tô fazendo? Eh, as nossas deles, elas é legal que o pós dele, eu falo, é sempre um um uma reunião muito rica, né, de contexto de produto. Aí eu tô fazendo o projeto para mim ganhar mais contexto assim de tudo que é a do resultado das gravações, criando uma base com base nisso. E a ideia é tipo ir aprendendo mesmo.

**Renan Santos:** Boa. Isso é legal, cara.

  
  

### **01:14:48**

  

**Renan Santos:** Eu comecei a fazer e só comecei, cara. Tá parado aqui. É, acho que é o meu chat mais antigo aqui que eu não fechei, cara. que era para fazer algo assim, porque eu tava fazendo muito por reunião. Nosso falou da da Só que isso,

**Mateus Alcova:** Aham.

**Renan Santos:** isso aí é muito bom se você conseguir expandir para tudo, que é o que o pessoal chama de secondar o termo completo,

**Mateus Alcova:** É exato,

**Renan Santos:** que é basicamente se alimentar com base em tudo.

**Mateus Alcova:** exato,

**Renan Santos:** Só que o risco é muita informação, cara, muita informação não relevante. Esse é o problema.

**Mateus Alcova:** exato.

**Renan Santos:** A a o teu filtro tem que ser muito bom ali para não ficar jogando tudo que acontece e no fim você não conseguir, você ter muita informação, não conseguir se organizar igual, sabe? Aí é bom para irá,

**Mateus Alcova:** É para

**Renan Santos:** se você for sempre perguntar para ir alguma coisa. Exato.

**Mateus Alcova:** fazer.

**Renan Santos:** O é pior que é é o conteúdo de dois féos d um cara é é a receita pro Bernal mesmo.

  
  

### **01:15:36**

  

**Mateus Alcova:** Ja.

**Renan Santos:** Mas é f é bom se você quiser perguntar para Ias sobre alguma coisa, ela tem um contexto mais longo, mas se você quiser, você tá inteirado disso, cara, é muita informação para para se librar. Então, enfim, tem que dosar bem isso aí, né? Eu vou lá,

**Mateus Alcova:** É,

**Marcelo Rodrigues (Marcelinho):** Só,

**Renan Santos:** eu vou lá. Falão, vem aqui.

**Marcelo Rodrigues (Marcelinho):** só precisa tomar cuidado porque nas reuniões de negócio a galera fala tudo coisa errada.

**Mateus Alcova:** valeu.

**Marcelo Rodrigues (Marcelinho):** Eles não terem, não nem não conhece nada tecnicamente do que rola debaixo dos planos.

**Mateus Alcova:** É, eu pensei mais o Gemai da das nossas deles que os pós deles noss assim,

**Marcelo Rodrigues (Marcelinho):** Ah,

**Mateus Alcova:** se você notar,

**Marcelo Rodrigues (Marcelinho):** boa.

**Mateus Alcova:** cara, é sempre rico assim de tem muita informação de produto,

**Marcelo Rodrigues (Marcelinho):** Verdade.

**Mateus Alcova:** né?

**Renan Santos:** O Geminis chama Zorro de Zorro. Aqui fala da Zorro lá.

**Marcelo Rodrigues (Marcelinho):** É, zoou.

**Mateus Alcova:** Ó.

**Marcelo Rodrigues (Marcelinho):** Zoou. Muito bom,

**Renan Santos:** Valeu,

**Mateus Alcova:** Caraca.

**Marcelo Rodrigues (Marcelinho):** cara. É.

**Mateus Alcova:** Hallo.

**Marcelo Rodrigues (Marcelinho):** essas transcrição, mas o Cláudio já tá até meio vacinado quanto a isso. Ele consegue identificar alguns falar. Isso aqui acho que é erro de digitação, transcrição. He.

**Mateus Alcova:** О.

**Gustavo Bertolino:** Ó, eu fiz o desenho da solução ajustada aqui, pessoal. Aí eu tô só fazendo um feito conferido aqui com pente fino e pretendo puxar vocês à tarde, só pra gente bater o martelo tá e também ver mais detalhe esse fluxo de a. Então eu vou vou fazer um dip ali, vou tentar me familiarizar um pouco mais para para ver o que precisa também mapear dessa parte, tá?

**Mateus Alcova:** Beleza.

**Gustavo Bertolino:** Bom, eu vou vou sair aqui para focar aqui no desenho.

**Vinicius Rodrigues:** Boa. Valeu.

**Mateus Alcova:** Valeu, galera.

**Vinicius Rodrigues:** Até mais.

**Mateus Alcova:** Bom dia.

**Vinicius Rodrigues:** Bom trabalho.

**Mateus Alcova:** Valeu,

**Vinicius Rodrigues:** Tchau. Tchau.

**Marcelo Rodrigues (Marcelinho):** Valeu, pessoal.

  
  

### **A transcrição foi encerrada após 01:17:20**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr