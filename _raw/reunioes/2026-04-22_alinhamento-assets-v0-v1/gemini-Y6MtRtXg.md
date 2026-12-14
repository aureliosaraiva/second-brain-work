# ð Observações  

 abr. 22, 2026

## Alinhamento Assets v0 / v1

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Thiago Kido](mailto:thiago.kido@creditas.com.br) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Natan Rodrigues De Oliveira](mailto:natan.oliveira@creditas.com) [~~David Gomes~~](mailto:david.gomes1@creditas.com)

Anexos [Alinhamento Assets v0 / v1](https://calendar.google.com/calendar/event?eid=MWF2dGdjcnNndDJnOWFoMzcxdGgwMTFmdDUgcmVuYW4uc2FudG9zMkBjcmVkaXRhcy5jb20)

  
  

### Resumo

O encontro focou em alinhar a gestão de versões V0 e V1 de assets com adoção de solução de fallback no endpoint V0 para compatibilidade, com a complexidade de múltiplos produtos afetados pelo esquema dinâmico.  
  
**Discussão de Acesso ao Ambiente**  
Foi discutida a necessidade de acesso ao ambiente de produção ou Stage para testar a exibição correta de novos dados de contrato e pagamento no portal. Ronaldo Dias confirmou o ambiente de produção, mas Aurelio Saraiva não viu isso como uma necessidade imediata para avançar.  
  
**Unificação da Gestão de Versões**  
O desafio central é unificar a busca de dados V0 e V1 de assets, devido à diferença de esquemas, afetando múltiplas aplicações. A decisão principal foi usar um fallback no endpoint V0, traduzindo o esquema V1 para V0, para garantir a retrocompatibilidade dos serviços consumidores.  
  
**Estratégia de Implementação da API**  
A primeira versão da API incluirá apenas a funcionalidade de fallback (V1 traduzido para V0) para desbloquear a produção. Uma segunda atualização será necessária para adicionar metadados indicando a versão, permitindo que os serviços formatem o update corretamente.

  
  

### Próximas etapas

  - \[Ronaldo Dias\] Enviar Link: Mandar o link/informação do caso de teste de asset completo para Aurelio Saraiva.
  - \[Manoel Jose De Freitas Neto\] Alinhar Cenário: Conversar com um passo sobre o cenário de psicoláus. Definir próximas ações e passos.
  - \[David Alves Pereira\] Mapear Campos: Mapear campos que a Asset V1 não retornaria em comparação com a V0. Usar documentação do Creditas Dev para referência.
  - \[Manoel Jose De Freitas Neto\] Verificar Campos: Confirmar se a ausência dos campos da V1 pode quebrar serviços downstream. Analisar APIs para ver se campos nulos causariam problemas.
  - \[Lucas Souza\] Gerar Histórias: Inserir a transcrição da reunião na ferramenta de IA. Gerar histórias e tarefas Gira para a implementação da solução V0/V1.

  
  

### Detalhes

  - **Discussão da Necessidade de Acesso à Produção e Stage**: Ronaldo Dias forneceu um link de visualizador para Aurelio Saraiva, que estava criando recursos no portal, como informações de contrato e pagamento. Ronaldo Dias confirmou que o ambiente era de produção, mas Aurelio Saraiva expressou preferência por stage ou produção para testar a exibição correta dos novos dados. Ronaldo Dias mencionou a dificuldade em encontrar um teste de produção que tivesse chegado ao final, mas Aurelio Saraiva indicou que não era uma necessidade imediata e que poderiam enviar o link mais tarde.
  - **Alinhamento sobre a Gestão de Versões V0 e V1 em Assets**: Renan Santos iniciou a discussão sobre a gestão de dados provenientes das versões V0 e V1 de assets, que são consumidas por diferentes sistemas. O desafio é unificar a forma de buscar os dados para que os consumidores não precisem se preocupar com a versão, ou se seria necessário que cada consumidor escolhesse qual versão buscar. Aurelio Saraiva destacou que o principal desafio é o esquema diferente entre V0 e V1, e a ideia inicial era que a consulta ao asset por ID e versão retornasse um payload que indicaria se era V0 ou V1, permitindo que o produto tomasse uma decisão de fluxo.
  - **Implicações da Gestão de Versões em Aplicações**: Aurelio Saraiva explicou que qualquer solução envolveria mudanças em diversas aplicações, seja o asset informando o fluxo a seguir ou o produto salvando o ID e a versão para determinar o fluxo. O problema mais significativo é para os sistemas finais, que precisariam armazenar a versão junto ao ID do asset, pois a LAP é transitória e não persiste a informação por muito tempo. Manoel Jose De Freitas Neto complementou que a mudança afeta diferentes produtos e partes de produtos, como o Auto Equity, e que seria necessário entender quais contratos precisam usar V1, pois não é possível fazer um "big bang" para mudar tudo para V1.
  - **Proposta de Endpoint Único com Retrocompatibilidade**: Ronaldo Dias sugeriu a criação de um endpoint único (talvez Asset V2) que, ao receber um GET, retornaria a entidade e a versão do dado, mas também consultaria o esquema V1 (ou V0/V1) se não encontrasse na V2, especificando qual esquema está sendo retornado. A ideia era usar o mesmo endpoint com um esquema dinâmico, adaptando o uso com base na versão retornada, o que permitiria aos sistemas existentes bater em uma única API, embora ainda exigisse trabalho para estruturar a recepção do novo esquema. Eduardo Costa expressou que não é fã de esquemas dinâmicos, argumentando que a API, se retrocompatível, deve manter um retorno único e que as diferenças entre os esquemas V0 e V1 são sutis, focando em como os campos estão agrupados.
  - **Análise da Necessidade de Atualização de Dados (Update)**: Eduardo Costa levantou a preocupação de que, enquanto a consulta (GET) poderia ser mantida, a atualização (UPDATE) de dados V0 e V1 mudaria completamente, e questionou Manoel Jose De Freitas Neto se havia algum fluxo de atualização de asset no pós-originação. Manoel Jose De Freitas Neto confirmou que, no contexto de FinOps e Servicing, a operação é apenas de leitura, e Aurelio Saraiva complementou que qualquer edição de dados ocorre no colateral, não no asset, que é apenas transitório para copiar dados. Manoel Jose De Freitas Neto concordou, confirmando que a atualização do gravame, por exemplo, é feita no sistema de colaterais.
  - **Discussão sobre Person e Outros Produtos no Contexto de Versões**: Renan Santos perguntou se o Person teria o mesmo problema de versões, e Manoel Jose De Freitas Neto confirmou que já existe, mas é mitigado, embora haja problemas de perda de dados, como endereço, devido a migrações de versão. Renan Santos também questionou se outros produtos, como Auto Finan, que usa V0, migrariam para o Loan e se isso exigiria uma divisão de produto dentro do Loan, o que Manoel Jose De Freitas Neto confirmou que não era o caso, já que o onboarding era unificado e não havia nenhum produto usando V1 até então. Manoel Jose De Freitas Neto ressaltou que nem todos os Auto Equitys bateriam no V1, complicando a solução.
  - **Adoção do Fallback no Endpoint V0 como Solução de Curto Prazo**: Renan Santos, Ronaldo Dias e Eduardo Costa discutiram a viabilidade de adicionar um comportamento de \*fallback\* no endpoint V0, onde, se a V0 não for encontrada, o serviço tentaria buscar o mesmo ID na V1 e retornaria o contrato no formato V0. Isso seria transparente para os consumidores e evitaria a quebra de integrações, sendo uma solução de curtíssimo prazo, enquanto a estratégia de longo prazo (como centralizar no \*toolkit\*) seria abordada posteriormente. Aurelio Saraiva concordou com a ideia de fazer a tradução do esquema V1 para V0 no serviço Asset para manter a compatibilidade, simplificando o processo.
  - **Discussão da Natureza Temporária da Solução e Complexidade do Escopo**: Renan Santos questionou se a solução de fallback não seria mais temporária, já que o padrão futuro seria o V1, mas Aurelio Saraiva afirmou que a solução não é tão temporária e deve durar pelo menos uns três anos, devido à quantidade de produtos e esteiras rodando. Manoel Jose De Freitas Neto destacou a complexidade, pois cinco serviços com grande volumetria seriam impactados, e a criação de um novo subproduto precisaria ser refletida em toda a esteira de pós-originação. Renan Santos e Aurelio Saraiva concordaram que a documentação da tradução do esquema ficaria melhor no serviço Asset do que no \*toolkit\*, para ser mais transparente.
  - **Revisão da Inclusão de Metadados no Retorno da API**: Foi discutida a necessidade de adicionar um campo de metadado no retorno da API V0 para indicar se o dado veio da V1 ou V0, semelhante ao que é feito com Person. Renan Santos levantou a preocupação de que adicionar um novo campo poderia quebrar aplicações existentes que não ignoram campos extras. A sugestão de programação defensiva foi aceita, propondo uma primeira versão sem metadados para desbloquear a produção, seguida por uma segunda atualização para incluir os metadados.
  - **Definição dos Próximos Passos e Mapeamento de Campos**: Lucas Souza se prontificou a ajudar na implementação rápida do fallback. David Alves Pereira e Eduardo Costa revisaram as diferenças de esquema, notando que V1 é mais simples (menos campos) que V0. Embora os dados principais do veículo (placa, Renavan, chassi) estejam na V1, alguns campos específicos na V0, como cor ou tipo de combustível, não estariam na V1, retornando nulo na operação de fallback. Renan Santos solicitou a David Alves Pereira que mapeasse os campos não retornados para que Manoel Jose De Freitas Neto pudesse confirmar se a falta desses campos causaria quebras nos serviços consumidores.
  - **Estratégia de Update e Uso de Ferramentas de IA para Resumo**: Manoel Jose De Freitas Neto concordou em verificar se suas APIs podem ignorar propriedades desconhecidas e se o retorno nulo de campos ausentes causaria problemas. Foi acordado que a primeira versão traria apenas os dados da V1 (fallback) e, em uma segunda atualização, seria adicionado o metadado para permitir que os serviços soubessem a versão e pudessem formatar o update corretamente. Renan Santos sugeriu usar a transcrição da reunião gerada por IA para resumir os \*to-dos\* e criar histórias no Jira. Lucas Souza confirmou que pediria à IA para criar as histórias com base na transcrição e compartilhar os resultados.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=XmhEXk3G_QVbEh8a-v2VDxIPOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis