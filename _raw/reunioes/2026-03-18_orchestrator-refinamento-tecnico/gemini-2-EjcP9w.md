# ð Observações  

 18 de mar. de 2026

## \[Orchestrator\] Refinamento Técnico

Convidados [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~Raul Sobota~~](mailto:raul.sobota@creditas.com)

Anexos [\[Orchestrator\] Refinamento Técnico](https://www.google.com/calendar/event?eid=NDJkb2NucHNiZ2s0NWZnczdxYTFjb2pmbDBfMjAyNjAzMThUMTcwMDAwWiByZW5hbi5zYW50b3MyQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Gravação](https://drive.google.com/file/d/1Z5B2DhIIsQMvWVX54j_zk-56g8cqEDRZ/view?usp=drive_web) 

  

### Resumo

O debate sobre a desvinculação da experiência de tela da tarefa gerou o consenso de que a BU deve ter autonomia na gravação de dados, com o orquestrador focado no processo e na análise de formalização.  
  
**Experiência da Tela e Autonomia BU**  
Foi concluído que não é possível desvincular totalmente a experiência da tela da tarefa, com a BU exercendo controle na gravação para validação do produto e evitando micro-orquestração. A complexidade crescente com múltiplos participantes exigirá regras de negócio mais específicas da BU, não da plataforma.  
  
**Controle de Dados e API Intermediária**  
O ideal é que a persistência de dados passe por um componente de usuário e um *back-end* centralizado para gerenciar todas as atualizações de dados. A equipe discutiu a necessidade de uma API intermediária de *user assets* para gravar dados, ou se a LAP faria isso diretamente.  
  
**Orquestrador e Regras de Processo**  
O orquestrador deve indicar apenas a próxima etapa macro do processo, não a granularidade da tela, para evitar travar a experiência do usuário. A LAP deve ser concluída (marcada como *finished*) somente após o *onboarding*, e o orquestrador dispara a *Formalization Analysis* para validar a completude dos dados.

### Detalhes

  - **Desvinculação de Experiência e Tarefa**: Marcelo Rodrigues (Marcelinho) acredita que não é possível desvincular totalmente a experiência da tela da tarefa, pois o orquestrador controla o fluxo da tela e o que será solicitado em sequência. A tentativa de separar a experiência pode travar o fluxo e a delegação para o \*front-end\* preencher conjuntos de dados.
  - **Pertinência da LBU e Gravação de Dados**: Marcelo Rodrigues (Marcelinho) argumenta que é mais pertinente manter o controle na LBU, referenciando um ponto anterior de Renato Filippelli de que a gravação deveria passar pela BU para validação do produto. Renan Santos questiona se isso não compromete o conceito de plataforma agnóstica, já que todos os dados teriam que passar pela BU de \*auto equity\* ao implementar para \*home\*.
  - **Regras de Validação e Bloqueio na Gravação de Dados**: A discussão se aprofunda sobre a natureza das regras: se estão na \*Loan Application\* (LAP), aceitar gravação de dados após o contrato gerado precisaria ser bloqueado. Marcelo Rodrigues (Marcelinho) observa que a regra de orquestração se mistura com a experiência e a permissão de dados, gerando um conflito de validação.
  - **Controle da BU Versus Plataforma e Conflito de Regras**: Marcelo Rodrigues (Marcelinho) sugere que a \*Business Unit\* (BU) pode exercer um controle mais efetivo para evitar a gravação indevida de dados. Renan Santos considera que o input de dados é um novo desafio, já que as telas existentes não imputam dados, e levanta a questão sobre quem gravará esses dados, sugerindo que o ideal seria passar por um \*back-end\* da BU ou um componente agnóstico.
  - **Persistência de Dados e Componente de Usuário**: Renato Filippelli sugere que, a médio e longo prazo, é necessário um componente de usuário (\*user\*) para que todos os dados sejam persistidos por ele. Eles identificam que os dados de pessoa estariam centralizados nesse componente, que seria gerenciado por um time de \*user assets\*.
  - **API Intermediária para Gravação de Dados**: Renan Santos questiona a necessidade de uma API intermediária para o \*user assets\* gravar dados, ou se o próprio Person faria isso. Renato Filippelli acredita que um componente externo, como o \*Auto Loan\*, deveria atuar como intermediador para gravar nas plataformas e gerenciar os dados, incluindo regras de negócio.
  - **Complexidade do Produto e Regras de Negócio**: Marcelo Rodrigues (Marcelinho) ressalta que a introdução de múltiplos participantes (como garantidores em \*home\*) aumentará a complexidade e exigirá mais regras de negócio específicas para o produto, o que seria inadequado para a plataforma. Renan Santos discorda, vendo o cadastro e as análises de garantidores como uma responsabilidade da plataforma, mesmo com múltiplos participantes.
  - **Diferença de Back-end e Front-end para Participantes**: Marcelo Rodrigues (Marcelinho) concorda com a visão de \*back-end\* de guardar tudo na LAP, mas questiona o \*front-end\* sobre quais participantes solicitar, entendendo que cada produto tem uma característica e precisaria de uma tela de plataforma configurável. Renan Santos vê isso como parte da previsão da plataforma para múltiplos participantes em um empréstimo.
  - **Orquestrador, Etapas Macro e Granularidade**: Marcelo Rodrigues (Marcelinho) esclarece que o orquestrador deve apenas indicar a próxima etapa macro do processo, não o "micro" da tela, como a coleta de documentos. Eles concordam que a granularidade excessiva do orquestrador pode travar a experiência do usuário, citando a diferença entre componentes de plataforma comuns (como biometria) e customizações da BU.
  - **Autonomia da BU na Gravação e Fluxo**: Marcelo Rodrigues (Marcelinho) defende a autonomia da BU na gravação para evitar a micro-orquestração e o engessamento da solução. Debora Araujo Pereira concorda que o orquestrador deve tratar a solicitação como um dado adicional, e a BU é responsável por decidir o que, onde e como gravar, notificando o orquestrador apenas ao completar o fluxo.
  - **Diferença entre Regras de Negócio e Regras de Processo**: Marcelo Rodrigues (Marcelinho) diferencia regra de negócio (o \*como\* e \*quais dados\*) de regra de processo (\*o que\* fazer agora), destacando que o orquestrador deve se concentrar no processo. Renan Santos argumenta que o conteúdo da tarefa é intrínseco ao negócio, de modo que o orquestrador não pode ignorar completamente as regras de negócio da BU.
  - **Controle de Garantidor e Granularidade da Tarefa**: Renan Santos questiona se o orquestrador não deveria ter uma \*step\* para o garantidor, pois o garantidor é um processo do negócio. A granularidade da etapa \*additional data\* é debatida, sendo esta genérica e parecendo conter telas isoladas, o que sugere que a BU seria responsável por decidir qual tela renderizar dentro de \*additional data\*.
  - **Back-end Centralizado para Atualização de Dados**: Mateus Alcova aponta a importância de um \*back-end\* centralizado para orquestrar as atualizações de dados, facilitando a integração com o \*backoffice\* e outros agentes. Renato Filippelli concorda com a necessidade de um \*entry point\* para todas as chamadas (tela, robô, agente ou \*backoffice\*).
  - **Estratégia de Curto e Longo Prazo para API Intermediária**: Renato Filippelli sugere que, no momento, a API pode ser integrada ao \*auto equity loan\* e que, futuramente, haverá uma unificação em um componente de plataforma mais abrangente que trate mais do que apenas a Person. Renan Santos complementa que o \*Auto Equity\* poderia ter \*endpoints\* específicos para lidar com seus widgets, mantendo a discussão sobre uma API intermediária separada para o futuro.
  - **Validação da Pasta Completa e Formalization Analysis**: Renan Santos questiona quem valida se a "pasta está completa" para a emissão do contrato. Marcelo Rodrigues (Marcelinho) afirma que o orquestrador dispara a \*Formalization Analysis\* (Análise de Formalização), que é o componente que valida se todos os dados necessários foram preenchidos corretamente.
  - **Alinhamento do Additional Data com User Assets**: Renan Santos planeja alinhar com a equipe de \*user assets\* (Rodolfo) a responsabilidade pelo componente \*additional data\*, que estaria sendo desenvolvido por eles. A preocupação é se a equipe de \*user assets\* criaria uma API para a Person ou se a sugestão seria passar pelo \*Loan Application\*.
  - **Geração e Assinatura de Contrato**: Em relação à geração e assinatura do contrato, eles concordam em aguardar a resposta da equipe responsável para ver se eles conseguirão puxar o refinamento do esforço. Marcelo Rodrigues (Marcelinho) sugere que, para contornar, poderiam ser criadas \*steps\* na BU para a geração do contrato, o que simplificaria o processo para o orquestrador.
  - **\*\*Sincronização da LAP e Desembolso (\*Disbursement\*)\*\***: A equipe debate a última tela após a assinatura do contrato e a conclusão do fluxo. Eles concordam que a LAP deve ser concluída (marcada como \*finished\*) somente após o \*onboarding\* (não o desembolso), pois uma falha no \*onboarding\* exigiria a retentativa do processo.
  - **Busca da LAP por Token de Usuário**: Marcelo Rodrigues (Marcelinho) confirma que a \*Loan Application\* fará a busca de qual é a LAP ativa do usuário a partir do seu \*token\*, para garantir que o usuário não acesse uma \*application\* que não é dele. Isso exigiria que não houvesse mais de uma proposta em andamento para o usuário, mas a interface poderia ser vetorizada para o futuro.
  - **Consumidores do Product Name e Impacto em Serviços**: Renan Santos e Marcelo Rodrigues (Marcelinho) identificam a necessidade de mapear os consumidores que usam o \*product name\* (como o serviço de \*Pricing\*) para garantir que o novo \*product name\* seja reconhecido e não gere erros. Renan Santos cria uma tarefa para esse alinhamento.

### Próximas etapas sugeridas

  - Renan Santos irá criar uma tarefa (spike) para verificar os consumidores que utilizam o 'product name'.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=gKDqnoK_HUR_HsOqJkooDxITOAIIigIgABgFCA&detailid=standa