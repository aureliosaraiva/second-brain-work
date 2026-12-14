# ð Observações  

 26 de mar. de 2026

## Apresentação MR Arquitetura

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com)

Anexos [Apresentação MR Arquitetura](https://www.google.com/calendar/event?eid=NnVnczJybmJuMjNsNHExM28wcHFzdWh2YTYgZWR1YXJkby5tYWNhbkBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.uh2dtzpnnwuw) 

  

### Resumo

A equipe revisou a classificação de componentes para produtos financeiros com uma decisão sobre o status "Parcial" para sincronização de dados e alinhou a estratégia para 6 componentes centrais com ajustes na priorização.  
  
**Classificação de Componentes e Orquestração**  
Foi revisada a classificação de componentes, decidindo que a sincronização de dados (apenas escrita) seria classificada como "Parcial", mesmo que o uso não fosse completo. Auto Fin e Consignado foram mantidos como "Completo" para Persons, facilitando a transição para versões mais recentes.  
  
**Revisão e Adoção de Componentes**  
A análise consolidada mostrou que 6 componentes essenciais (OTP, Oferta, Biometria, Documento de Identidade, Dados Bancários e Assinatura de Contrato) estavam em andamento. O componente Oferta será focado em produtos financeiros, exceto Seguros, devido à necessidade de solução especializada.  
  
**Ajuste na Jornada e Priorização**  
A sequência ideal da jornada foi definida, colocando Dados Bancários antes da assinatura e agrupando as solicitações de documentos após a identidade. Os cartões de Orquestrador e Application foram colocados no topo da lista, e todos os itens parciais foram atualizados para o status "doing".

### Detalhes

  - **Revisão da Classificação de Componentes e Orquestração**: A equipe revisou a classificação de produtos em relação ao uso de componentes, notando que a orquestração é um fator que frequentemente resulta em classificação "Parcial", mesmo quando o componente é usado, pois as soluções existentes não estão no modelo de orquestração mais moderno. Foi decidido que a Auto Fin e a Consignado permaneceriam como "Completo" para "Persons" devido à facilidade de transição para versões mais recentes, apesar de usarem a V1 ([00:00:00](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.pfqspew0t0p3)) ([00:13:12](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.q1iovewagqaa)).
  - **Status de Implementação de Componentes para Consignado e Auto Fin**: Foi confirmado que Consignado utiliza "Persons", "Applications" e "Documents" de forma "Completa". A Asset não se aplica para Consignado, pois salário não é considerado um ativo ou bem. Para Auto City, a "Persons" foi classificada como "Parcial" porque o sistema apenas sincroniza dados (escreve), mas não realiza leitura completa ([00:01:37](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.mjrhoa9wge7y)).
  - **Definição de "Parcial" vs. "Não Utiliza" para Sincronização de Dados**: Houve um debate sobre classificar a sincronização de dados (apenas escrita) como "Parcial" ou "Não Utiliza". Por simplicidade, a equipe decidiu manter como "Parcial" para "Persons" em Auto City e Loan Application, indicando que o sistema apenas sincroniza dados e não utiliza a funcionalidade completa ([00:03:12](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.h19b5ricagbk)). Foi notado que Home Equity era "Parcial" para "Assets" e "Applications" pela mesma lógica (só escreve, não lê) ([00:04:14](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.m9953bnnl3bz)).
  - **Análise do Uso de Documentos e Versões de Componentes em Home Fin e Auto Fin**: Foi constatado que Home Equity deveria usar "Documents", mas não usa. Para Auto Fin, "Persons" e "Documents" estão como "Completo", mas "Assets" e "Applications" estão "Parcial" porque usam a V0 e a migração para a V1 é necessária. A Home Fin não utiliza componentes da esteira de crédito, utilizando um sistema próprio, o Casas ([00:04:14](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.m9953bnnl3bz)) ([00:18:38](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.araxg9er1jt6)).
  - **Discussão sobre a Aplicação de Orquestrador e Documentos em Produtos**: O uso do Orquestrador e de "Documents" em Home Fin e Seguros foi discutido. Foi levantada a preocupação de que "Não Aplicável" para Orquestrador em Seguros causaria polêmica ([00:06:07](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.cs9v3qhwjhzb)). Em Home Fin, foi confirmado que o sistema tem envio de documentos de identificação, residência e renda ([00:07:54](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.kj0n4794hd8n)).
  - **Status de Componentes em Seguros (Orquestrador, Oferta e Application)**: Concluiu-se que o Orquestrador em Seguros não seria utilizado no momento por ser considerado \*over-engineering\* ([00:07:54](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.kj0n4794hd8n)) ([00:20:50](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.w5b4x8ob6e7l)). Para Oferta em Seguros, notou-se que a solução seria mais especializada (usando IA), indicando que o componente genérico não seria usado ([00:10:48](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.lzozzn2bb209)). O componente "Application" em Seguros não é utilizado, com a funcionalidade distribuída entre o sistema AGM e operadores ([00:16:24](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.pd8vb7mts5dv)).
  - **Revisão Consolidada do Status de Componentes (Person, Asset, Application, Documents)**: Foi realizada uma revisão de status por linha: "Person" é "Parcial" em Auto Equity e Home Equity (escreve, não lê), "Completo" em Auto Fin (transição fácil) e Consignado, e Seguros utiliza de forma parcial ([00:13:12](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.q1iovewagqaa)). "Asset" é "Parcial" em Auto Equity e Home Equity, "Antigo" em Auto Fin (precisa migrar para V1, mais trabalhoso que Persons) e não utilizado em Home Fin e Seguros ([00:14:53](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.aa79pbl1bx58)). "Application" é "Parcial" em Auto Equity e Home Equity (escreve, não lê), "Antigo" em Auto Fin (maior trabalho de adaptação) e não utilizado em Home Fin e Seguros ([00:16:24](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.pd8vb7mts5dv)). "Documents" é "Parcial" em Auto Equity e Seguros (escreve, não lê) e "Completo" em Auto Fin e Consignado ([00:17:36](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.n5buhwibs5on)).
  - **Análise da Implementação de Autenticação (OT) e Biometria**: Ninguém utiliza o componente de Autenticação (OT), exceto Consignado, mas a previsão é que todos deveriam ter. Para o novo Auto Equity, a Autenticação (OT) já foi redesenhada ([00:22:17](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.ku5eyxpnl91p)). A documentoscopia (Documento de Identidade) e Biometria são consideradas "Parciais" em todas as jornadas que as utilizam, pois não estão integradas à orquestração ([00:23:40](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.fktvs2t9c2l1)) ([00:27:22](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.qy6uc31q5bhe)).
  - **Estratégia de Status para Futuros Componentes (Renda, Residência, Bancários, Vistoria e Contrato)**: Comprovante de Renda e Residência são componentes novos, ainda não existentes e não aplicáveis para Seguros. Biometria está parcial para todos os produtos que a utilizam ([00:30:21](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.451fj5aynqck)). Dados Bancários já existe para Consignado e valida a coleta ([00:33:26](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.g65z7m3ujxzx)). Vistoria é um novo componente que faria sentido para Auto Equity, Auto Fin e Home Equity, mas é realizado pelo banco (Home Fin) ou seguradora (Seguros) ([00:36:03](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.ay3l9mij1m78)) ([00:38:13](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.2wyjht5s9nlu)). Contrato é "Parcial" em Auto Equity, utilizado apenas pelo perfil Ouro, e Consignado é o único que usava esse componente anteriormente ([00:42:36](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.xfjmy6pxodoj)).
  - **Definição de Cores e Status para Visão de Futuro e Priorização**: Foi sugerido um ajuste nas cores e nomenclaturas para refletir o \*status\* do desenvolvimento, usando "Andamento" para o que está em curso e "Previsto" para itens futuros ([00:43:54](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.oi1ycly5pbn3)). A equipe considerou a possibilidade de que reuniões grandes de PI Planning possam não agregar valor para todos os desenvolvedores, sugerindo deixá-los em aviso ([00:47:20](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.tdg486qpkcf4)).
  - **Revisão Final de Oferta e Fechamento da Tabela**: O componente Oferta está em criação e faria sentido para todos, exceto Seguros, devido à necessidade de uma solução mais personalizada ([00:38:13](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.2wyjht5s9nlu)). Foi concluído que o componente Oferta será focado em produtos financeiros e será compartilhado entre os três produtos financeiros (Auto Equity, Auto Fin, Consignado) ([00:39:39](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.1838vf8rrhzw)). O cálculo de porcentagem de adoção seria baseado no número de "Completos" sobre o número de células não "Não Aplicável" ([00:41:18](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.i890wi1zghdo)).
  - **Discussão e Ajustes de Autenticação e Biometria**: A equipe trabalhou na autenticação e biometria, notando que o campo OTP (One-Time Password) estava sendo interpretado como autenticação. Foi decidido que a biometria seria incluída no novo fluxo de identidade e auto. Eles também ajustaram o texto de "dados bancários" e notaram que a vistoria ainda não estava sendo tratada ([00:57:54](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.o9yaiheumzfu)).
  - **Edição e Formatação de Elementos Visuais**: Houve dificuldades na edição de elementos visuais, especialmente na cor do texto e fundo usando o Google Sheets. Foi sugerido usar "Control C, Control V" ou tentar um "Control Z" para facilitar a mudança, embora o trabalho tenha sido considerado "horrível" para selecionar os elementos. Eduardo Maçan conseguiu fazer o ajuste, mas notou a falta de agrupamento dos elementos ([00:59:29](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.t2qy8kwzooev)).
  - **Revisão da Sequência da Jornada e Remarcação de Status**: A sequência da jornada precisava ser verificada, especialmente a ordem da vistoria e do comprovante de endereço. O status de alguns componentes foi revisado, como a assinatura do contrato para R1, e houve um desalinhamento de conceitos entre aplicação e auto, resultando na remoção de "desembolso" e "gravame bloqueado" por gerarem ruído ([01:00:39](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.8e69uh16l345)). Foi acordado que todos os itens marcados como parciais seriam atualizados para o status "doing" ([01:02:01](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.3bnxjwqx3axs)).
  - **Otimização do Fluxo da Jornada**: Foi discutida a ordem ideal da jornada, com Ronaldo Dias sugerindo mover "dados bancários" para logo antes da assinatura e agrupar as solicitações de documentos ([01:10:57](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.orf1tg27vn4p)). Eles definiram uma etapa de documentos após a identidade, incluindo comprovante de endereço e de renda, e a vistoria viria depois ([01:12:33](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.r7hnmd411cma)). A jornada mínima para a primeira entrega de AutoT (Auto) incluiria OTP, oferta, biometria, documento de identidade, dados bancários e assinatura do contrato ([01:16:18](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.rnvieanxjmqy)).
  - **Status e Próximos Passos de Componentes**: Os componentes em andamento foram revisados, incluindo OTP, oferta, biometria, documento de identidade, dados bancários e assinatura de contrato ([01:19:05](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.4edd6whxz57k)) ([01:21:49](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.iiujk35clc6q)). Para o componente de autenticação, a validação de e-mail e telefone já está desenvolvida, mas precisa ser ligada ao novo fluxo, com o próximo passo sendo o desacoplamento do fluxo de login ([01:17:51](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.h5xo5s6sb6fv)). Os próximos passos para o componente de oferta são pós-V1 reestruturação e suporte a demais produtos ([01:20:30](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.vb5zljlyegny)).
  - **Discussão sobre o Uso do Google Cloud e Ferramentas**: Houve frustração com a lentidão e dificuldade de edição no Google Sheets para esse tipo de trabalho, que Eduardo Maçan atribuiu ao uso da integração com o Chrome ([01:10:57](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.orf1tg27vn4p)) ([01:20:30](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.vb5zljlyegny)). Eduardo Maçan mencionou que prefere o ambiente Google, mas não gosta da ferramenta de edição atual, enquanto Ronaldo Dias expressou preferência pelo pacote Office, mas preferiu o Gmail e Google Meet em vez do Outlook e Teams ([01:04:05](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.fzdjtxwup69f)).
  - **Estrutura dos Cards e Orquestrador Temporal**: Foi decidido manter seis cards na tela para os tópicos em andamento (OTP, oferta, biometria, documento de identidade, dados bancários e assinatura de contrato), com a remoção do card de desembolso ([01:23:04](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.i35sfd41hi50)) ([01:27:54](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.a40csdqwiqmv)). O orquestrador temporal foi considerado importante, com a sugestão de colocar orquestrador e "Application" no topo da lista ([01:23:04](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.i35sfd41hi50)) ([01:43:46](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.i3ebaj9zztys)). Foi criado um card para "Application" para cobrir a sincronização de dados e melhorias de performance ([01:32:23](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.jjag8ziohek3)).
  - **Ajustes Manuais de Cores e Formatação**: Após o sistema de automação falhar em aplicar as cores, a equipe procedeu com os ajustes manuais usando as cores sugeridas para o status "previsto" (fundo claro e texto azul ardósia) e o status "doing" (fundo claro e texto em 9C9C9C) ([01:38:32](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.mpibm0sfm5a3)) ([01:46:25](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.um3hu1yb4khs)). As regras de formatação condicional foram usadas para aplicar as cores de maneira mais eficiente ([01:42:08](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.7cyih99y0vyo)). A ordem dos cartões foi ajustada, colocando Orquestrador e "Application" no topo ([01:43:46](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.i3ebaj9zztys)).
  - **Discussão sobre o Status de Desenvolvimento**: Eduardo Maçan iniciou uma discussão sobre se o desenvolvimento estava pronto ou se necessitava de adaptações mínimas, como atualizações de versão. Ronaldo Dias concordou que o status era parcial, indicando que, embora o desenvolvimento seja aplicado, ainda há um desenvolvimento significativo a ser concluído. Eles concordaram que há necessidade de algum ajuste pequeno e parcial ([01:50:35](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.b0eawnvzis8l)).
  - **Interrupção e Encerramento da Chamada**: Ronaldo Dias precisou se ausentar para atender à sua esposa, que relatou o fim do gás, e Eduardo Maçan deu a permissão para eles resgatarem a esposa. Eduardo Maçan informou que terminaria o que estava fazendo e, em seguida, também faria uma pausa para almoçar antes de participar do início do PI Plan e levar o pai. Eles agradeceram um ao outro e encerraram a conversa ([01:50:35](https://docs.google.com/document/d/16Hkp0cara3nia_90l2_Y7eJZNG_bAUHwropDm6XmfVE/edit?ouid=108913238464406425154#heading=h.b0eawnvzis8l)).

### Próximas etapas sugeridas

  - Ronaldo Dias will perguntar a alguém da Auto sobre o uso da documentoscopia digital e o que é o 'manager' relacionado à biometria e documentoscopia.
  - Eduardo Maçan will pedir para o Cloud atualizar o slide com a versão atualizada da planilha e atualizar o Santo Cloud.
  - Eduardo Maçan irá ajustar as cores e a legenda do slide, movendo 'assinatura de contrato' para o gap e deixando o orquestrador embaixo.
  - Eduardo Maçan irá tirar o 'desembolso gravar blocket' da legenda para evitar ruído.
  - Eduardo Maçan irá colocar uma frase no slide anterior que declara o status atual do todo, como 'esperamos entregar t tal de'.
  - Ronaldo Dias irá gerar uma cópia do arquivo atual, pois o processo de edição está lento.
  - Ronaldo Dias irá resgatar a esposa que acabou de gritar que acabou o gás e trocar o gás.
  - Eduardo Maçan irá almoçar e depois participar do começo do PI Plan e sair para levar o pai.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=I7DC-T4cVqQNgVRzij_tDxIUOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 26 de mar. de 2026

## Apresentação MR Arquitetura - Transcrição

### 00:00:00

   
**Eduardo Maçan:** porque usa esse componente, só que não tá integrado à jornada, usa através do make, por exemplo, e deixar os asteriscos, talvez pra gente falar ali se for questionado e não necessariamente no texto, senão vai ser um livro, né?  
**Ronaldo Dias:** É, mas vamos pensar o que tá ruim na na no caso do de Homecut é a orquestração dele, mas se for ver os outros dois aqui também não estão no no que seria o mais moderno de orquestração.  
**Aurelio Saraiva:** É,  
**Ronaldo Dias:** Tá melhor,  
**Aurelio Saraiva:** é, então para mim os dois é,  
**Ronaldo Dias:** mas não tá.  
**Aurelio Saraiva:** para mim os dois ainda estariam parcial também. Aí não teria ninguém, ninguém seria teria estaria completo,  
**Ronaldo Dias:** completo, porque a orquestração desses pontos não tá não tá correta.  
**Aurelio Saraiva:** né?  
**Ronaldo Dias:** Autofim já usa  
**Aurelio Saraiva:** Usa person V1,  
**Ronaldo Dias:** person,  
**Aurelio Saraiva:** mas é a forma como eles usam lá é é relaxamento tranquilo para mudar para V2, né?  
**Ronaldo Dias:** tá? Então não precisaria como parcial,  
**Aurelio Saraiva:** Então eu deixaria completo porque é irrelevante ali para esse cenário.  
**Ronaldo Dias:** né? Tá.  
**Eduardo Maçan:** So  
**Ronaldo Dias:** Deixa eu ver se tem mais algum outro aqui que possa ser um cenário  
   
 

### 00:01:37

   
**Eduardo Maçan:** Eu vou fazer o seguinte,  
**Ronaldo Dias:** parecido.  
**Eduardo Maçan:** eu vou copiar essa tabela do lado aqui em uma outra de justificativas e  
**Ronaldo Dias:** Em ecossignado, emocignado a gente prevê o orquestrador também.  
**Aurelio Saraiva:** Eh,  
**Eduardo Maçan:** vouos.  
**Ronaldo Dias:** Eu não conheço o produto.  
**Aurelio Saraiva:** tem que colocar o surgiu depois que o consignado foi criado, né?  
**Ronaldo Dias:** Aham.  
**Aurelio Saraiva:** precisa precisa ir lá e modificar os fluxos para isso. E tem bastante.  
**Eduardo Maçan:** Então é consignado eh persons, applications e documents. Tá tão completo. Asset não não se aplica mesmo.  
**Aurelio Saraiva:** consignado,  
**Eduardo Maçan:** É,  
**Aurelio Saraiva:** não? Eh,  
**Eduardo Maçan:** não só  
**Aurelio Saraiva:** que salário salário não é um asset, né?  
**Eduardo Maçan:** garantia.  
**Aurelio Saraiva:** Não é um bem.  
**Ronaldo Dias:** M.  
**Aurelio Saraiva:** Ele não é considerado um ativo, né?  
**Eduardo Maçan:** Tá, tô colocando ali uma cópia dele. Ah, nem vou pôr justificativa. Deixa eu chamar isso de observações. Em autoecity Persons é parcial porque na verdade só sincroniza para lá, né?  
   
 

### 00:03:12

   
**Ronaldo Dias:** A gente só escreve e não lê, não integralmente, né?  
**Aurelio Saraiva:** Eh, eu já queria já dizer que eu botaria que não usa, né? Porque se eu só mando dada para lá, não uso nada,  
**Ronaldo Dias:** usa na hora de integrar com algumas plataformas,  
**Aurelio Saraiva:** é a mesma coisa que nada.  
**Ronaldo Dias:** né? Aí você precisa atualizar, aí precisa ter um sincronismo  
**Aurelio Saraiva:** É,  
**Eduardo Maçan:** Por por simplicidade,  
**Aurelio Saraiva:** então não não é,  
**Eduardo Maçan:** eu vou eu vou dizer que apenas sincroniza, a gente deixa parcial mesmo.  
**Ronaldo Dias:** eventual,  
**Aurelio Saraiva:** eu deixaria passear assim, mas assim no meu conceito hoje eu diria que não,  
**Eduardo Maçan:** Tá?  
**Aurelio Saraiva:** porque assim para para mim é é a mesma coisa que nada que o que que tá sendo usado, né?  
**Eduardo Maçan:** E isso vale também para Luan Application,  
**Aurelio Saraiva:** E document todos,  
**Eduardo Maçan:** né?  
**Aurelio Saraiva:** não é verdade?  
**Ronaldo Dias:** todos né?  
**Aurelio Saraiva:** Inclusive para home, né?  
**Ronaldo Dias:** O mesmo cenário com exceção de documents que não usa documents.  
**Aurelio Saraiva:** Nossa, a a Tribe que mais usa documento não usa document.  
**Eduardo Maçan:** Vamos.  
   
 

### 00:04:14

   
**Aurelio Saraiva:** Fantástico.  
**Eduardo Maçan:** Então, home equity é parcial para assets applications. Por essa mesma lógica, só escreve, mas não lê. E documents é um que deveria usar, mas não  
**Ronaldo Dias:** Não, moço, aqui é zero mesmo.  
**Eduardo Maçan:** usa.  
**Ronaldo Dias:** Ja.  
**Eduardo Maçan:** Ah, auto fim persons e persons e documents tá completo completo mesmo, né? A gente acabou de de falar. E assets e applications eh, por que que é parcial lá? Ele também só  
**Aurelio Saraiva:** Porque uso a V0.  
**Eduardo Maçan:** hum usam a a versão de  
**Aurelio Saraiva:** usar V0 que migrar para V1 de ambos  
**Eduardo Maçan:** ambos.  
**Aurelio Saraiva:** assim.  
**Ronaldo Dias:** Opa, caí aqui, gente.  
**Eduardo Maçan:** Eu tava olhando, eu tava olhando paraa sua tela aqui com e e paraa minha pra sua, seu compartilhamento, né?  
**Ronaldo Dias:** Voltei.  
**Eduardo Maçan:** Tá. É, Home Fin simplesmente não usa, né? Romefim tem tem o sistema todo próprio,  
**Ronaldo Dias:** Não,  
**Eduardo Maçan:** não é? É o que é feito em PHP  
**Ronaldo Dias:** exatamente.  
**Eduardo Maçan:** lá.  
**Ronaldo Dias:** O Lucas acabou de me passar que eles têm autenticação e aí ele me passou um fluxo para eu ver aqui o que que quais etapas que ele tem que eles têm lá.  
   
 

### 00:06:07

   
**Ronaldo Dias:** Aí eu vou ver se tem algum processo de coleta de documento, coisa assim, que eu ia perguntar para ele, mas ele já passou a doc, tentar ver por ela.  
**Eduardo Maçan:** Esse que era o Casas.  
**Ronaldo Dias:** Esse era o casos.  
**Eduardo Maçan:** E aí a gente tá falando de, deixa eu ver aqui, versions, assets, applications e documents. Vou aproveitar para fazer tudo que dá para fazer em bloco aqui. Eu vou dar um jeito de destacar a importância maior do orquestrador e de e de application. Talvez eu desloque para deixar os dois juntos e aumente o tamanho deles. Falar isso daqui é o tronco de todo o trabalho. Fazer com que todo mundo use. O que que é esse daí?  
**Ronaldo Dias:** Essa aqui é a jornada de home fim, pelo menos deveria ser. Eu tô tentando me localizar no Miro, mas aparentemente tem envio de de documento. Eu só tô tentando descobrir quais são os documentos.  
**Eduardo Maçan:** Tem, mas fica tudo dentro do dentro deles,  
**Ronaldo Dias:** É,  
**Eduardo Maçan:** né?  
**Ronaldo Dias:** então se é só para ver se é um é um não aplicável,  
**Eduardo Maçan:** É.  
**Ronaldo Dias:** mas eu acho que é um deveríamos ter, sabe?  
**Eduardo Maçan:** seguros. Orquestrador não aplicável vai gerar polêmica.  
   
 

### 00:07:54

   
**Eduardo Maçan:** Eu acho que vou botar um asterisco nele que assim.  
**Aurelio Saraiva:** Não aplicável, eu colocaria que eh não tem porque tem que  
**Ronaldo Dias:** Não Hein?  
**Aurelio Saraiva:** ter. E tá, o ponto é que nesse momento, no modelo atual, se eu colocar ali é um over um over absurdo, mas não significa que assim que a gente evoluiu os fluxos não tem que eh não tenha que ter, tá?  
**Eduardo Maçan:** Porque esse eu sei que vai que o Sérgio vai pegar no pé. Deixa eu colocar aqui na minha aba de observações. Orquestrador seguros. Eu odeio isso. Formato wpping. Rap.  
**Ronaldo Dias:** Tem tem envio dos documentos de identificação, de comprovando de residência e de renda. Então, faria sentido T5 e fim. dados bancários e oferta.  
**Eduardo Maçan:** vistoria em home e fim.  
**Ronaldo Dias:** A vistoria é feita pelo banco, né?  
**Eduardo Maçan:** Então eu seria um  
**Ronaldo Dias:** É, acho que nesse caso é  
**Eduardo Maçan:** na  
**Ronaldo Dias:** mesmo banco.  
**Eduardo Maçan:** Chegou alguma conclusão aí?  
**Ronaldo Dias:** Só tô vendo se tem contrato,  
**Eduardo Maçan:** Essa  
**Ronaldo Dias:** alguma coisa assim, mas eu acho que não.  
   
 

### 00:10:48

   
**Ronaldo Dias:** Deve ser pelo banco também.  
**Eduardo Maçan:** OK. Fin,  
**Ronaldo Dias:** É.  
**Eduardo Maçan:** né?  
**Ronaldo Dias:** Não acabou confirmação de valores.  
**Eduardo Maçan:** Ah. Oferta. a gente deveria usar,  
**Ronaldo Dias:** Sim, porque tem,  
**Eduardo Maçan:** enfim.  
**Ronaldo Dias:** ele pega um compilado, é bem semelhante até o seguros, né? Ele cota em vários lugares e compila preços, né, condições. Então é um pouco diferente porque não é um cálculo de política interno que nem nos outros casos, né, nos outros produtos é externo, mas tem um conceito parecido, né?  
**Eduardo Maçan:** Acho que tem um, ia falar que tem um outro, um outro status aqui, né? Não aplicável, por exemplo, oferta inseguros. em seguros. Eh, parte da visão de seguros é trabalhar com no componente de oferta deles, mais assertivo, usando IA, fazendo um monte de coisa. Então, eu não acho que ele vai usar um componente de oferta que a eh  
**Ronaldo Dias:** muito cross, né? Ele vai querer ter algo mais sob medida, né?  
**Eduardo Maçan:** então aí eu não sei se fica entre o não aplicável ou se ele tem um ele tem alguma coisa tipo solução própria, porque aí home fim, né?  
   
 

### 00:13:12

   
**Eduardo Maçan:** Eh, não usa person não tudo bem, mas aí é aí é realmente não não tem orquestrador home  
**Aurelio Saraiva:** M.  
**Eduardo Maçan:** finim não se aplica. Se se aplica se aplica para seguros, por que que não se aplicaria para Rome Fim?  
**Ronaldo Dias:** É, eu acho que aqui se aplicando semelhante também, viu?  
**Eduardo Maçan:** É, é hoje orquestra em Romifim.  
**Ronaldo Dias:** acho que  
**Eduardo Maçan:** que a extração é feita  
**Ronaldo Dias:** é,  
**Eduardo Maçan:** internamente.  
**Ronaldo Dias:** acho que todos deveriam ter orquestração nesse cenário.  
**Eduardo Maçan:** ir consignado será atualizado no eh será atualizada no futuro.  
**Aurelio Saraiva:** Угу.  
**Eduardo Maçan:** Bom, vou tentar dar uma passada em cada uma das células. A gente tá, a gente tá indo meio que indo e  
**Ronaldo Dias:** É,  
**Eduardo Maçan:** voltando.  
**Ronaldo Dias:** vamos por linhas. Quer dizer,  
**Eduardo Maçan:** Vamos  
**Ronaldo Dias:** então, person a gente combinou,  
**Eduardo Maçan:** lá.  
**Ronaldo Dias:** né, parcial autoecut, porque a gente escreve mais um D. Eh, completa em auto fim, apesar da gente usar uma versão mais antiga de person, a transição seria fácil. Homect, o mesmo cenário de autoect. Homef não utiliza seguros, eh, escreve mais um lei, tá?  
   
 

### 00:14:53

   
**Ronaldo Dias:** seguros antigo, né? E é consignado, já tá na versão completa. Então esse é o cenário perso. Asset escreve mais um lem auto equity.  
**Eduardo Maçan:** Pera a gente voltar escrevendo.  
**Ronaldo Dias:** Eh,  
**Eduardo Maçan:** Beleza?  
**Ronaldo Dias:** é autofim. Eh, tá na versão antiga de asset.  
**Eduardo Maçan:** E precisa migrar para V1.  
**Ronaldo Dias:** Esse teria que migar para V1.  
**Eduardo Maçan:** Só que eh essa é a diferença que aqui é é mais trabalhoso do que na em persons.  
**Ronaldo Dias:** Pelo que o Aurel descreveu, sim.  
**Eduardo Maçan:** Precisa atualizar para ver umas  
**Aurelio Saraiva:** Isso que muda contrato,  
**Eduardo Maçan:** atualização  
**Aurelio Saraiva:** muda contrato, muda monta estrutura.  
**Ronaldo Dias:** em e  
**Eduardo Maçan:** em persons.  
**Aurelio Saraiva:** Não. A  
**Eduardo Maçan:** Tá,  
**Ronaldo Dias:** asset  
**Aurelio Saraiva:** application.  
**Eduardo Maçan:** mas a atualização é simples, é em pelo menos em versos, tá? Notei  
**Ronaldo Dias:** aí home equity parcial também porque escreve mais um lê e home  
**Eduardo Maçan:** aqui.  
**Ronaldo Dias:** fin seguros não utilizam mas deveriam e e é consignado não faz sentido, né?  
**Eduardo Maçan:** Salá.  
**Ronaldo Dias:** application eh application eh, auto equity escreve mais um lê autofim tá numa versão mais antiga e aí tem um trabalho maior de adaptação para usar nova.  
   
 

### 00:16:24

   
**Ronaldo Dias:** Comect. Escreve mais um. Lê como fim. Não utiliza seguros não utiliza. E é consignado. Utiliza. Tá  
**Eduardo Maçan:** Pera aí.  
**Ronaldo Dias:** completo.  
**Eduardo Maçan:** Seguros não utiliza. Qual que a gente tá agora? Aplication.  
**Ronaldo Dias:** Aplication.  
**Eduardo Maçan:** seguros não utiliza. Tenho não usam sistema próprio. É o AGM que faz isso, na verdade não,  
**Ronaldo Dias:** Hum.  
**Eduardo Maçan:** né?  
**Ronaldo Dias:** Tá pulverizado em o AGM.  
**Aurelio Saraiva:** Sim.  
**Ronaldo Dias:** É mais backofice ali, né? tá pulverizado em não é o quar  
**Aurelio Saraiva:** Não,  
**Eduardo Maçan:** Então,  
**Aurelio Saraiva:** OGM OGM não, ele é um corrozão gigante ali, além de backofice,  
**Ronaldo Dias:** Ah.  
**Aurelio Saraiva:** tá?  
**Eduardo Maçan:** então porque às vezes é o AGM, às vezes é um operador que faz a coisa andar, né?  
**Aurelio Saraiva:** Sim, depende da situação, depende do bug no no momento. Так.  
**Eduardo Maçan:** E o E assets não, assets tá como? Tá, tá. Não usa,  
   
 

### 00:17:36

   
**Ronaldo Dias:** Não  
**Eduardo Maçan:** porque eu acho que eles eles eles fazem alguma exportação de veículos  
**Ronaldo Dias:** uso.  
**Eduardo Maçan:** para para assets não  
**Ronaldo Dias:** Aqui eu vou fazer aí naquela apresentação anterior.  
**Aurelio Saraiva:** Quem? Seguros não.  
**Ronaldo Dias:** É,  
**Aurelio Saraiva:** Seguros não faz nada não.  
**Eduardo Maçan:** tá.  
**Aurelio Saraiva:** Tá.  
**Ronaldo Dias:** novo tem, tá? Agora que até o que vai pro MDM e tudo mais, mas o antigo eu me passei na apresentação anterior não tinha.  
**Eduardo Maçan:** Tá. E a gente tá em qual agora? Desculpa que eu me perdi aqui, que eu tava eh não,  
**Ronaldo Dias:** documents.  
**Eduardo Maçan:** eu tô olhando aqui ainda.  
**Ronaldo Dias:** Ah, tá.  
**Eduardo Maçan:** A application consignado  
**Ronaldo Dias:** tá no nas colunas completo.  
**Eduardo Maçan:** completo,  
**Ronaldo Dias:** É que acho que eu fui passando muito  
**Eduardo Maçan:** não é?  
**Ronaldo Dias:** rápido  
**Eduardo Maçan:** que como eu tô escrevendo e às vezes vamos lá, a gente tá em documents.  
**Ronaldo Dias:** isso.  
**Eduardo Maçan:** Beleza,  
**Ronaldo Dias:** Documents autoequity parcial, porque a gente escreve,  
**Eduardo Maçan:** também escreve mais um  
**Ronaldo Dias:** mas não lê e escreve parcial até onde eu sei.  
**Eduardo Maçan:** Lu.  
   
 

### 00:18:38

   
**Ronaldo Dias:** Não são todos os documentos que vão para documents até onde eu sei, tá?  
**Eduardo Maçan:** Sincronizadas são parciais. Beleza. Alto fim.  
**Ronaldo Dias:** Autofim é completo aqui.  
**Eduardo Maçan:** Tem alguma migração que precisa ser  
**Ronaldo Dias:** Não,  
**Eduardo Maçan:** feita?  
**Ronaldo Dias:** porque acho que não tem mudança de versão de de documents,  
**Aurelio Saraiva:** Não,  
**Ronaldo Dias:** né?  
**Aurelio Saraiva:** não, não  
**Eduardo Maçan:** Beleza.  
**Ronaldo Dias:** Eh,  
**Aurelio Saraiva:** tem.  
**Eduardo Maçan:** Moment.  
**Ronaldo Dias:** deveria, mas não utiliza. Home fim deveria, mas não utiliza.  
**Eduardo Maçan:** Porque usa o próprio sistema casas.  
**Ronaldo Dias:** É, usa casas e e no em homect usa o comicore, né? E seguros é parcial.  
**Eduardo Maçan:** Porque também só só  
**Ronaldo Dias:** Ele só é só  
**Eduardo Maçan:** sincroniza,  
**Ronaldo Dias:** sincroniza.  
**Eduardo Maçan:** a gente pede do eh documentos inseguros.  
**Aurelio Saraiva:** Não é enviado a póli de seguro.  
**Ronaldo Dias:** Exato. É a  
**Aurelio Saraiva:** Pera aí.  
**Eduardo Maçan:** Ah, tá.  
**Ronaldo Dias:** pollice.  
**Eduardo Maçan:** A gente só não é documento pessoal, então a depois que a gente gera uma pollice, a gente salva isso em  
   
 

### 00:19:48

   
**Aurelio Saraiva:** Isso, isso.  
**Eduardo Maçan:** documents.  
**Aurelio Saraiva:** Document, documents é um poderia até se chamar de fest em vez de só document,  
**Eduardo Maçan:** É, é,  
**Aurelio Saraiva:** não é documento do pessoal, né?  
**Eduardo Maçan:** é S3,  
**Aurelio Saraiva:** É documento físico, né? Ou digital.  
**Eduardo Maçan:** tá?  
**Ronaldo Dias:** Existe um componente de pós-originação que chama acho que file system ou file é file  
**Eduardo Maçan:** Eh  
**Ronaldo Dias:** systemine.  
**Aurelio Saraiva:** Eh, o Valentine Sim.  
**Ronaldo Dias:** Isso.  
**Aurelio Saraiva:** Gera arquivos de  
**Ronaldo Dias:** Eu eu vi alguma coisa do tipo quando a gente tava se integrando com  
**Aurelio Saraiva:** Knab.  
**Ronaldo Dias:** controls.  
**Eduardo Maçan:** assim, quando você entra, você deve você tem acesso à sua própria pollice lá no a  
**Ronaldo Dias:** Tem. Deixa eu ver. Foi no pró no Fox que entrei.  
**Aurelio Saraiva:** No aplicativo, no aplicativo. Eh, consulta já, ele já baixa direto e document.  
**Eduardo Maçan:** E eu acho que aqui no que tava o Ronaldo é é segurado pela pela Creditas. Aí a gente tava vendo o que tinha no na área logada dele ali, porque eu até fiquei na dúvida, será que essa área logada de alguma maneira tá integrada com a nossa autenticação?  
   
 

### 00:20:50

   
**Eduardo Maçan:** E acho que não. Tá vendo? Ah, tem uma ver documento. Deve bater de de de documents.  
**Ronaldo Dias:** Ver documento. Eu não vi. Tem ver para  
**Eduardo Maçan:** Eh,  
**Ronaldo Dias:** direito.  
**Eduardo Maçan:** Ja.  
**Ronaldo Dias:** Tá no cartão. Informações de perfil. Ah, tem o Verapolis. Achei. Achei. Deixa eu ver se que minha senha. Será que é o CPF? Deixa eu ver. E não é, ele fala aqui, sabe Deus qual que é minha senha.  
**Eduardo Maçan:** Bom, tá bom.  
**Ronaldo Dias:** Bom, enfim,  
**Eduardo Maçan:** Eu vou depois marca essa pra gente tentar descobrir o que que tá acontecendo aí.  
**Ronaldo Dias:** enfim,  
**Eduardo Maçan:** Vamos voltar aqui pro que a gente precisa fazer.  
**Ronaldo Dias:** boa.  
**Eduardo Maçan:** e é consignado documentos  
**Ronaldo Dias:** Tá integrado  
**Eduardo Maçan:** completo.  
**Ronaldo Dias:** completo.  
**Eduardo Maçan:** Beleza. Tá aí o orquestrador ninguém?  
**Ronaldo Dias:** Ninguém ainda porque recente,  
**Aurelio Saraiva:** C.  
**Ronaldo Dias:** né?  
**Eduardo Maçan:** Eh, e todo mundo deveria.  
**Ronaldo Dias:** Todo mundo deveria, talvez não no primeiro momento a gente conversou de seguras, né?  
**Eduardo Maçan:** É, foi o que a gente falou, não usa no momento a orquestração agora seria overineering spí para ir consignado, a orquestração vai ser atualizada no no futuro.  
   
 

### 00:22:17

   
**Aurelio Saraiva:** Угуm.  
**Eduardo Maçan:** Não uso ainda, mas e tá pronta para receber essa ou tá mais pronta para receber essa  
**Ronaldo Dias:** É,  
**Eduardo Maçan:** atualização.  
**Ronaldo Dias:** será que a gente não deveria mudar o novo seguros aqui de na para tracinho aqui  
**Eduardo Maçan:** Tá bom?  
**Ronaldo Dias:** que vai faz mais sentido, né? Eh, visão de futuro deveria ter,  
**Eduardo Maçan:** É,  
**Ronaldo Dias:** né?  
**Eduardo Maçan:** então pode pôr sim ali na visão de futuro.  
**Ronaldo Dias:** Isso.  
**Eduardo Maçan:** Aí eu peço para ele depois no final eu peço para ele regerar o slide a partir dessa versão atualizada da planilha e e  
**Ronaldo Dias:** Boa.  
**Eduardo Maçan:** atualizo lá Santo Cloud nessa hora.  
**Ronaldo Dias:** Boa.  
**Eduardo Maçan:** Vamos lá.  
**Ronaldo Dias:** OT. Eh,  
**Eduardo Maçan:** OP.  
**Ronaldo Dias:** ninguém até onde eu se utiliza, exceto e consignado, mas teoria todo mundo tem autenticação. Deveria ter.  
**Eduardo Maçan:** E esse é um dos que a gente tá trabalhando, né, para separar, para tirar da do  
**Ronaldo Dias:** Isso.  
**Eduardo Maçan:** login,  
**Ronaldo Dias:** Ele já pro pro novo Auto ele já tá já foi redesenhado, tá feito, na verdade já isso daí.  
**Eduardo Maçan:** tá? Tá, então esse é fácil, ninguém tá usando ainda.  
   
 

### 00:23:40

   
**Eduardo Maçan:** E aí a no autoecit novo ele já tá contemplado. Eh,  
**Ronaldo Dias:** Isso  
**Eduardo Maçan:** seguros deveria, mas também não tá priorizado ainda. Documento de identidade. Isso é o que é o a validação,  
**Ronaldo Dias:** é documentoscopia. É que aqui eu destrinchei mais componentes porque eh tem peculiaridades de cada um,  
**Eduardo Maçan:** tá?  
**Ronaldo Dias:** né?  
**Aurelio Saraiva:** É, a gente deve criar o ID separado para  
**Ronaldo Dias:** É. Então,  
**Aurelio Saraiva:** isso.  
**Ronaldo Dias:** documento de identidade, a  
**Eduardo Maçan:** Hoje nenhuma nenhuma.  
**Ronaldo Dias:** gente,  
**Eduardo Maçan:** Ah, tá. Eh, não, pera aí. E da hoje nenhuma jornada usa documentoscopia.  
**Ronaldo Dias:** na verdade usa um ponto,  
**Eduardo Maçan:** É, pois é.  
**Aurelio Saraiva:** Não, consegnado usa tá  
**Eduardo Maçan:** Não, mas  
**Ronaldo Dias:** mas autoecut usa já tem documentoscopia em autoecity,  
**Aurelio Saraiva:** ali.  
**Ronaldo Dias:** não tem?  
**Eduardo Maçan:** é  
**Aurelio Saraiva:** Ah, não sei. Não sei se eles estão usado.  
**Ronaldo Dias:** Agora fiquei na dúvida no antigo. Eh, autofim, auto e Romect não usam. Certeza não.  
   
 

### 00:24:42

   
**Ronaldo Dias:** Romecut certeza que não  
**Eduardo Maçan:** tanto é,  
**Ronaldo Dias:** usa.  
**Eduardo Maçan:** tanto é que a gente fez a, o que que a gente acabou de fazer da atualização do, do Sera, não é justamente essa parte da, da biometria.  
**Ronaldo Dias:** Eh,  
**Eduardo Maçan:** Ah, não,  
**Ronaldo Dias:** é biometria e documento também.  
**Eduardo Maçan:** biometria igual,  
**Ronaldo Dias:** Eh, acho que posso só um minutinho, gente. Agora meu cachorro realmente. Pera aí.  
**Eduardo Maçan:** tá? que a gente acabou de atualizar era a parte de biometria. Então essa que tá usada parcial para todo mundo, porque eu eu até no no BPM comuniquei lá que ah, que a gente tinha eh atualizado 100% para auto equity no começo da semana e acho que no meio da semana passada a gente fez para home e para Ah.  
**Ronaldo Dias:** M. Opa, voltei, pessoal. Eh, o documento identidade, eu posso perguntar pro para alguém de alto aqui pra gente ter certeza, mas eu acho que a gente usa documentoscopinha alto sim hoje, viu?  
**Eduardo Maçan:** É, eu tava falando pro pro Aurélio que no BPM dessa semana Eh, eu tinha comunicado, eu tava até procurando aqui o o documento. Quer  
**Ronaldo Dias:** É que o ganho que teve ali que você citou era de biometria.  
   
 

### 00:27:22

   
**Eduardo Maçan:** ver?  
**Ronaldo Dias:** A gente começou, mas subiu a atualização do de documentoscopia também agora e também foi positivo.  
**Aurelio Saraiva:** Ah. É, eu lembro, eu lembro, acho que o Edu comentou, acho que tava utilizando, mas não usa, não usava parte de análise do documento, só fazia o upload e aí eles coletavam, né, que eles usavam o parcial, né?  
**Eduardo Maçan:** Bom, então vamos para parcel.  
**Ronaldo Dias:** Parcel.  
**Aurelio Saraiva:** É mesmo meso mesmo se tivesse usando completo aqui, a gente seria parcial ainda,  
**Ronaldo Dias:** É, não tá orquestrado,  
**Aurelio Saraiva:** né?  
**Ronaldo Dias:** né?  
**Aurelio Saraiva:** Ah.  
**Eduardo Maçan:** É, mas acho que acho que pro legado é muito mais dizer o que que já a gente usa de componentes,  
**Ronaldo Dias:** É.  
**Eduardo Maçan:** não nessa nova realidade, mas falar a gente já tem esses clientes aqui para cada um dos componentes. Acho que isso até a minha proposta original era a gente dizer componente de person quem usa. Quer dizer, no final das contas é o que a gente tá fazendo aqui numa tabela, né?  
**Ronaldo Dias:** É porque acho que eu perguntei pro Henrique  
**Eduardo Maçan:** Mas quero dizer, quem usa não necessariamente da maneira  
**Ronaldo Dias:** só acho que eu perguntei só de  
**Eduardo Maçan:** correta.  
   
 

### 00:28:35

   
**Ronaldo Dias:** biometria para ele. Ah, não. Eu perguntei acho que não até não foi nem por mensagem. Ah, não. Tá aqui, ó. Ó. Eh, biometria, quem usa autoecity, autofim, home equity, benefícios, documentoscopia digital benefícios, manager, autoec equity, autofim e integração. Foi que me explicou.  
**Eduardo Maçan:** que é manager  
**Ronaldo Dias:** É,  
**Aurelio Saraiva:** F.  
**Ronaldo Dias:** eu não sei, eu não perguntei. Aí eu acho que eu considerei só benefício porque o digital para mim parece que é mais a parte eh do componente de de experiência. Será que esse manager não é tipo um backofice, um só política,  
**Aurelio Saraiva:** Ele não tem  
**Ronaldo Dias:** só uma política, alguma coisa do  
**Aurelio Saraiva:** backf.  
**Ronaldo Dias:** tipo?  
**Aurelio Saraiva:** Eu não faço ideia.  
**Eduardo Maçan:** Essa é essas são as pegadinhas que a gente pode cair nas perguntas do Sérgio. Eu tenho mais receio quando ele fala: "Ah, e tal, não tá usando porque me falaram que não sei o quê, fez integração não sei que lá. É fogo, cara.  
**Ronaldo Dias:** Perguntei aqui. Vamos ver. Por enquanto eu vou deixar assim porque a gente não tem certeza, né?  
   
 

### 00:30:21

   
**Eduardo Maçan:** Deixa eu aproveitar aqui colocar o o P. Todo mundo aqui como não usa deveria.  
**Aurelio Saraiva:** Gente, eu vou ali fazer um café.  
**Eduardo Maçan:** Lá  
**Aurelio Saraiva:** Já volto aí.  
**Ronaldo Dias:** Beleza.  
**Eduardo Maçan:** lá  
**Ronaldo Dias:** Eh, os demais aqui certeza que não tem, né? Então, esses estão mais fáceis,  
**Eduardo Maçan:** comprovante de renda e residência são novos.  
**Ronaldo Dias:** são novos, não existem ainda.  
**Eduardo Maçan:** inseguros não fazem sentido.  
**Ronaldo Dias:** A gente não pede documento, né?  
**Eduardo Maçan:** E é consignado, acho que isso já vem, né,  
**Ronaldo Dias:** É,  
**Eduardo Maçan:** do externo  
**Ronaldo Dias:** na verdade seria um um na faz sentido  
**Eduardo Maçan:** na  
**Ronaldo Dias:** também.  
**Eduardo Maçan:** eh depois comprovante de residência, a mesma coisa. Eh, são componentes novos, né?  
**Ronaldo Dias:** Isso.  
**Eduardo Maçan:** Biometria, a gente já verificou que todo mundo usa só parcialmente, né, no sentido de só eh só usar o o chamar o componente, mas não tá integrado com uma orquestração  
**Ronaldo Dias:** Exato.  
**Eduardo Maçan:** ainda.  
**Ronaldo Dias:** Não tô orquestrado é consignado. A gente botou completo mesmo num t orquestrado,  
**Eduardo Maçan:** Eh  
**Ronaldo Dias:** né? único que a gente quebrou um pouco esse conceito, mas se fosse assim, todos estariam parcial também aqui.  
   
 

### 00:32:00

   
**Ronaldo Dias:** Não sei se  
**Eduardo Maçan:** pera aí. Comprovante de renda, comprovante de residência, biometria. Eu acabei apagando aqui sem querer e não sei porque o control Z não funcionou. Ah, então biometria, qual que qual que foi a observação que você fez que a gente fez a a gente colocou parcial porque não é orquestrado, né?  
**Ronaldo Dias:** Mas em consignado também não é. a gente colocou completo.  
**Eduardo Maçan:** Talvez não seria não deveria ser completo nesse caso.  
**Ronaldo Dias:** Esses outros aqui,  
**Eduardo Maçan:** É porque eles usam toda a funcionalidade que tá disponível,  
**Ronaldo Dias:** eles eles voltam da formalidade do do componente,  
**Eduardo Maçan:** né?  
**Ronaldo Dias:** mas vai a gente até mudou, tava completo, aí a gente virou para pra parcial por conta da orquestração.  
**Eduardo Maçan:** É porque se a gente for colocar a orquestra, eu acho que orquestração a gente deveria colocar junto do LAP, eh, e aí assim, porque senão se a gente for colocar orquestração mais componente, todo mundo tá tá incompleto, né?  
**Ronaldo Dias:** É porque não tá usando o orquestrador, né?  
**Eduardo Maçan:** Home Fin não precisa de biometria, é o banco que vai cuidar disso.  
**Ronaldo Dias:** Isso.  
**Eduardo Maçan:** Eh, no, no,  
   
 

### 00:33:26

   
**Ronaldo Dias:** Em seguros é a própria seguradora também que garante autenticidade.  
**Eduardo Maçan:** eh  
**Ronaldo Dias:** A gente meio que só passa o lead, digamos assim, um pouco mais estruturada.  
**Eduardo Maçan:** consigue já tá completa.  
**Ronaldo Dias:** Isso.  
**Eduardo Maçan:** Dados bancários. Esse não é um componente novo ou ou já existe?  
**Ronaldo Dias:** Ele já existe para consignado, só que acho que os outros produtos não usam ainda.  
**Eduardo Maçan:** Então,  
**Ronaldo Dias:** E ele existe para PX só, né?  
**Eduardo Maçan:** beleza.  
**Ronaldo Dias:** Eh, aqui a ideia é que ele seja até mais generalista para poder lidar com outros tipos de dados bancários, né? Não só a chave Pix.  
**Eduardo Maçan:** Esse é o componente de coleta, né? Apenas, né? Bom, é todos eles valida,  
**Ronaldo Dias:** Ele valida também. Ele valida.  
**Eduardo Maçan:** coleta e validação.  
**Ronaldo Dias:** Vai ser validação.  
**Eduardo Maçan:** Aí é feito através daquela empresa, né, Trin?  
**Ronaldo Dias:** Isso. Exatamente.  
**Eduardo Maçan:** É.  
**Ronaldo Dias:** É uma que a gente tem que pensar em redundância também porque pelo visto o fornecedor não é tão bom. Eu não sei o quantos tem no mercado aí, mas passado do sufoco, aí a gente tem que talvez pensar num num segundo no fall.  
   
 

### 00:35:00

   
**Eduardo Maçan:** Como é que ele faz? validação. Ele manda um Pix de 1 centavo pra  
**Ronaldo Dias:** Exatamente. Exatamente. Ele confirma que a pessoa recebeu agora  
**Eduardo Maçan:** pessoa.  
**Ronaldo Dias:** dados bancários. Eu não sei como que seria o se ele faz tipo de serviço, né? Se tem essa validação, mas acho que poderia ser semelhante ali, né? faz uma transferência. Confirmou?  
**Eduardo Maçan:** E quanto que ele cobra para fazer essa validação? É comidado interessante,  
**Ronaldo Dias:** Não tem,  
**Eduardo Maçan:** curioso.  
**Ronaldo Dias:** não tenho nem ideia.  
**Eduardo Maçan:** Basta, né?  
**Ronaldo Dias:** É um centavo, ele no mínimo ele gasta. Então ele tem que ter um pouco mais de lucro aí.  
**Eduardo Maçan:** Tá aí um uma coisa boa. Pelo menos a pessoa que tá sendo verificada recebe um alguma coisinha nesse  
**Ronaldo Dias:** É, ó, mas pior que tinha gerava ruído.  
**Eduardo Maçan:** processo.  
**Ronaldo Dias:** Teve que a gente explica na interface que que é vai receber um Pix de para outra empresa e tudo mais e que é só uma checagem. O pessoal ficar com pente de fraude dava uma assustada na galera. Historia não existe ainda,  
**Eduardo Maçan:** Vistoria.  
   
 

### 00:36:03

   
**Ronaldo Dias:** mas faria sentido em todos os produtos onde a gente tem essa etapa sendo realizada mais internamente, né? Então, autoecut, autofim ect. O home fim, quem faz a vistoria é o banco e seguros quem faz a vistoria é a seguradora. E não consegui nada, não tem vistoria porque é salário,  
**Eduardo Maçan:** Então é feita pela seguradora,  
**Ronaldo Dias:** né?  
**Eduardo Maçan:** entre aspas, né? Porque a gente acaba tendo que orquestrar isso. Eh, existia um grupo lá de eh da eh depois da é depois ou antes da transmissão,  
**Ronaldo Dias:** Ja.  
**Eduardo Maçan:** acho que é depois. E aí fica um pessoal lá que fica eh checando se o usuário fez a vistoria. Ele fala: "Ó, você quer que eu ajudo você a marcar? vai lá e marca vistoria paraa pessoa. Aí a a Mas a vistoria em si,  
**Ronaldo Dias:** Hum.  
**Eduardo Maçan:** eu não sei. Acho que aí é é cada seguradora que que faz o seu próprio processo. É  
**Ronaldo Dias:** É, pelo que o Rafa me explicou, é isso.  
**Aurelio Saraiva:** É isso.  
**Eduardo Maçan:** isso.  
**Ronaldo Dias:** Tem umas que são paraadora,  
**Aurelio Saraiva:** Cada uma pode ter uma empresa diferente,  
   
 

### 00:37:08

   
**Ronaldo Dias:** tem umas que tem uma tem uma terceirizada,  
**Aurelio Saraiva:** tá?  
**Ronaldo Dias:** alguma coisa assim.  
**Aurelio Saraiva:** É, cada uma pode ter uma empresa diferente fazendo e é tudo o processo aqui é todo manual, tá? Não é uma integração, né? Se fosse uma integração que a gente pudesse eh orientar a pessoa, baixar um aplicativo, agendar automaticamente por ele, né? Não, né? O processo de agendamento hoje é manual, né? Inclusive do nosso lado, quando o nosso time vai ajudar, né? o cliente a marcar, eles que ligam pra seguradora para marcar, né,  
**Eduardo Maçan:** É,  
**Aurelio Saraiva:** com com as pessoas, né, não é um processo, tipo, olha uma agenda e marca automaticamente,  
**Eduardo Maçan:** é,  
**Aurelio Saraiva:** né?  
**Eduardo Maçan:** esse foi uma das que eu já eh eu defendi que a gente fizesse uma nova arquitetura, que a gente começasse a a refazer a jornada de seguros pensando eh assim, vislumbrando uma automação to end, mesmo que ela não fosse possível hoje e a gente fosse tentando resolver essas coisas que lá com com RPA, com agentes de eh talvez a gente consiga em pouco tempo ter uns agentes mais espertinhos para clicar nas coisas e fazer tarefas, né?  
   
 

### 00:38:13

   
**Eduardo Maçan:** Então acho que eu ainda tem um tem um caminho para paraa automação, mas não agora, né? ecossignado não se aplica historia  
**Ronaldo Dias:** É isso.  
**Eduardo Maçan:** de  
**Ronaldo Dias:** Salário. Eh, oferta, oferta a gente tá criando agora,  
**Eduardo Maçan:** historia.  
**Ronaldo Dias:** então na prática ninguém tem ele ainda, mas faria sentido para todo mundo, né? Todo mundo mostra em algum nível alguma condição. Aí esse foi o ponto que a gente tava falando da parte de seguros aqui. E talvez acho que a Home Fin deve ficar bem no cenário parecido, talvez, né? que eles têm características meio que semelhantes de agregar vários várias condições, né, de vários fornecedores,  
**Eduardo Maçan:** É,  
**Ronaldo Dias:** diferente dos  
**Eduardo Maçan:** eu não  
**Ronaldo Dias:** outros.  
**Eduardo Maçan:** eh esse esse eu acho que é um delicado, porque inseguros a gente tá fazendo tanto em em autoecity, a gente tá fazendo uma coisa que que eu acho que tem potencial de ser de ser usado por outras. Eu não sei. E oferta é uma coisa que é compartilhável entre produto, será?  
**Aurelio Saraiva:** Não, oferta aqui é exclusivamente para produtos financeiros, tá? O que tá sendo  
**Ronaldo Dias:** É,  
**Aurelio Saraiva:** feito  
   
 

### 00:39:39

   
**Eduardo Maçan:** É, então eu acho  
**Ronaldo Dias:** mas seria sinergia entre os três aqui, talvez,  
**Eduardo Maçan:** Ja.  
**Ronaldo Dias:** né? O que a gente tá fazendo e é seguro,  
**Aurelio Saraiva:** isso? Até na verdade poderia dizer que até é eu diria que exceto seguros,  
**Ronaldo Dias:** segura muito  
**Aurelio Saraiva:** tá? O resto deveria ter sinergia mesmo. Mesmo home fin que é eh que quem faz é os bancos, né? Eh, a gente poderia fazer isso por eles, né?  
**Eduardo Maçan:** Aí eu não sei se Então acho que esse oferta, então a gente deveria botar um asterisco ali também e delimitar isso, né, para produtos financeiras,  
**Aurelio Saraiva:** É o o que pode existir,  
**Eduardo Maçan:** porque o escopo  
**Aurelio Saraiva:** o que pode existir no futuro é ter um time de oferta que centraliza oferta de seguros e oferta de é financeira, né? Mas hoje hoje é bem difícil esse cenário, né?  
**Eduardo Maçan:** que aí não se aplica pro para consignado, nem para seguros, nem para home fim.  
**Ronaldo Dias:** Coloc somente.  
**Eduardo Maçan:** E aí assim, se alguém quiser uma porcentagem, a porcentagem é o número de completos em eh em cada linha sobre o número de de células que não são nota aplicable, né?  
   
 

### 00:41:18

   
**Ronaldo Dias:** Sim.  
**Eduardo Maçan:** Se alguém quiser uma porcentagem, eu acho que eu vou deixar até essas porcentagens calculadas assim para para se alguém comentar sobre um índice. E o documento de identidade tá com interrogação? Porque você tá vendo ainda o  
**Ronaldo Dias:** É, em teoria parcial,  
**Eduardo Maçan:** o qual que é a  
**Ronaldo Dias:** mas eu vou ver o que que aquele que que é aquele manager.  
**Eduardo Maçan:** justiva do do do parcial  
**Ronaldo Dias:** É  
**Eduardo Maçan:** ali?  
**Ronaldo Dias:** boa. Então oferta, eu botei na um dos seguros antigos no seguro novo, porque a gente delimitou o copo do componente.  
**Eduardo Maçan:** E conseguir nada também, né?  
**Ronaldo Dias:** Não consegui nada, consegue utilizar o mesmo, né?  
**Eduardo Maçan:** de oferta,  
**Aurelio Saraiva:** Sì.  
**Ronaldo Dias:** Sim,  
**Eduardo Maçan:** porque a gente tem diferentes possibilidades de de ah, sei lá, número de parcelas, esse tipo de coisa,  
**Ronaldo Dias:** exato.  
**Eduardo Maçan:** né?  
**Ronaldo Dias:** Você pode variar prazo, né?  
**Eduardo Maçan:** Tá, é verdade. Bom, beleza. Acho que isso fecha essa questão aqui. Deixa eu pedir pro Claud atualizar o  
**Ronaldo Dias:** Ah, faltou só o contrato que a gente não passou.  
**Eduardo Maçan:** Ah, boa.  
   
 

### 00:42:36

   
**Ronaldo Dias:** Contrato eh parcial em autoe equity, né este antiga, porque ele tá com ele tá para um perfil específico,  
**Eduardo Maçan:** O que que eles fazem lá?  
**Ronaldo Dias:** que é o perfil ouro, né? Então é é uma fati específica. O restante passa pela estrutura padrão, tá?  
**Eduardo Maçan:** utilizado apenas pelo perfil  
**Ronaldo Dias:** Isso.  
**Eduardo Maçan:** ouro.  
**Ronaldo Dias:** Eh, os outros produtos têm contrato, mas a gente eh não  
**Eduardo Maçan:** Não usa alto fim também não  
**Ronaldo Dias:** usa também. Ah, esse também não. Esse componente era só consignado que usava.  
**Eduardo Maçan:** uso.  
**Ronaldo Dias:** Ele tava bem específico para conseguimento. O auto que puxou a o fio para retomar o uso dele ali no mais produtos.  
**Eduardo Maçan:** É curioso isso também, né? Porque a gente tá fazendo isso do perfil ouro, tal, mas isso não deveria ser um é uma melhoria de produto que a gente não deveria estar trabalhando esse ano.  
**Ronaldo Dias:** Mas esse aqui foi do ano passado.  
**Eduardo Maçan:** Foi do ano passado.  
**Ronaldo Dias:** Foi do ano  
**Eduardo Maçan:** É que é que eu vejo o pessoal falando de perfil ouro.  
**Ronaldo Dias:** passado.  
**Eduardo Maçan:** Ah, estamos lançando perfil ouro ainda. Eu achei que ainda tivesse  
**Ronaldo Dias:** Ah, não. É porque teve rolou um pouco durante esse ano,  
   
 

### 00:43:54

   
**Eduardo Maçan:** rolando  
**Ronaldo Dias:** tá? Eh, e foi belê,  
**Eduardo Maçan:** lá. Vai  
**Ronaldo Dias:** mas era um passo necessário porque o componente precisava evoluir para atender minimamente o  
**Eduardo Maçan:** lá.  
**Ronaldo Dias:** perfil ouro de alto, porque tava muito específico para seguros, pra gente poder usar na esteira nova. Então, meio que fazia sentido eh a BU continuar atacando esse tema para para poder usar na esteira antiga, porque a estrutura que foi feita pro componente vai servir para este nova, né? Senão a gente teria esse trabalho.  
**Eduardo Maçan:** E aí, olhando para olhando pra visão de futuro da Autoeit nova,  
**Ronaldo Dias:** Agora  
**Eduardo Maçan:** a coluna inteira não deveria estar ali, porque o comprovante de renda e residência não  
**Ronaldo Dias:** deveria estar aqui, porque é o que a gente vai ter no futuro, né? É que é estranho falar de completo porque a gente não tá nem esses aqui a gente não tá trabalhando ainda, né? Mas a gente vai ter no futuro.  
**Eduardo Maçan:** Então a gente pode pôr o que tá previsto e o que tá em progress.  
**Ronaldo Dias:** É por isso que eu talvez eu pensei aqui como a gente vê as cores, né?  
**Eduardo Maçan:** É.  
**Ronaldo Dias:** Tá em português, né? progresso.  
**Eduardo Maçan:** Andamento.  
**Ronaldo Dias:** Andament  
   
 

### 00:45:22

   
**Eduardo Maçan:** A gente tá trabalhando em todos esses aí hoje,  
**Ronaldo Dias:** alguns a gente já finalizou o desenvolvimento, né? Mas não tá em produção, né? Rodando o uso, né?  
**Eduardo Maçan:** então. E aí agora? E aí os que não estão em andamento aí, mas fazem sentido, a gente coloca como  
**Ronaldo Dias:** É, acho que alguns aqui a gente poderia colocar completo já. Es  
**Eduardo Maçan:** previsto.  
**Ronaldo Dias:** aqui. Não, sem progresso.  
**Eduardo Maçan:** Ja.  
**Ronaldo Dias:** É, não sei se ficar com cara de de road map aqui. Talvez eu botaria andamento em tudo que a gente tá colocando a esteira no ar, né? Não sei.  
**Eduardo Maçan:** é que tá working progress no na coluna, né, lá em cima no título.  
**Ronaldo Dias:** É  
**Eduardo Maçan:** Então acho que dá deve dar para colocar então desenvolvimento completo ou alguma coisa ou desenvolvido em vez de  
**Ronaldo Dias:** isso.  
**Eduardo Maçan:** completo. E aí bota uma legendinha  
**Ronaldo Dias:** Aí você tinha sugerido uma palavra pro que tava pro  
**Eduardo Maçan:** previsto.  
**Ronaldo Dias:** futuro previsto?  
**Eduardo Maçan:** A gente muda só o código de cores ali.  
**Ronaldo Dias:** Boa. Eh, colocar um azulzinho pro  
**Eduardo Maçan:** Aham.  
   
 

### 00:47:20

   
**Eduardo Maçan:** Eu tinha pensado em azul também.  
**Ronaldo Dias:** previsto.  
**Eduardo Maçan:** Eu eu me penitencio muito por usar as cores de semáforo.  
**Ronaldo Dias:** Que que traz uma carga? Muito escuro, né?  
**Eduardo Maçan:** É,  
**Ronaldo Dias:** Eu não sei qual que é. Deixa eu ver qual que é esse tom de verde que a gente tá usando aqui. Acho que é  
**Eduardo Maçan:** eu vou, quer ver, eu vou falar pro, pro cloud sugerir um esquema de cores aqui pra gente.  
**Ronaldo Dias:** boa.  
**Eduardo Maçan:** Qual que é o nome dessa mesmo? É nível adução componentes, né?  
**Ronaldo Dias:** Isso. Gostei mais do ciano. ano Nossa, tô no flow aqui.  
**Eduardo Maçan:** Так.  
**Ronaldo Dias:** Eu esqueci como Mas eu acho que eu não tinha nenhuma outra que eu tinha aceitado. A da Priar de manhã, tem só uma hora com o Rodolfo. E maçã, eu tô pensando, não sei o que você acha, à tarde a gente tem aquela PI Planning, que é um bloco grande de agenda e tá todo mundo,  
**Eduardo Maçan:** Eu  
**Ronaldo Dias:** incluindo os devs. Tô pensando, eu não sei o quanto pros devs de fato é agrega tá nessa nessa reunião aí a tarde toda,  
**Eduardo Maçan:** eu sugeriria para deixar os devs em sobre aviso e você chama.  
   
 

### 00:50:11

   
**Eduardo Maçan:** Eh,  
**Ronaldo Dias:** tá?  
**Eduardo Maçan:** eu eu não eu vou ter que sair no meio e e voltar. Eh, mas aí eu vou vou pedir sua ajuda para me cobrir ali. Seja se precisar tomar alguma decisão,  
**Ronaldo Dias:** Boa.  
**Eduardo Maçan:** pode tomar. Ou se você quiser, eu vou estar com o meu celular pessoal que eu esqueci o celular da empresa no em São Paulo.  
**Ronaldo Dias:** Eu acho que eu tenho, eu acho que eu tenho pessoal,  
**Eduardo Maçan:** Aí você pode eh eu tenho  
**Ronaldo Dias:** você me mandou eu já.  
**Eduardo Maçan:** porque eu eu deixo com poucas pessoas que eu sei que vão saber usar. Então, se você precisar de qualquer coisa,  
**Ronaldo Dias:** Boa.  
**Eduardo Maçan:** pode, enquanto eu tiver ausente lá, pode mandar para mim por lá.  
**Ronaldo Dias:** p\*\*\*\*. E eu acho que não acho que eu  
**Eduardo Maçan:** Antigamente, antigamente eu tinha até pensado em separar,  
**Ronaldo Dias:** tenho  
**Eduardo Maçan:** deixar o o Telegram para questões só pessoais e família, mas a adoção foi muito baixa das outras pessoas.  
**Ronaldo Dias:** a difícil mudar mudar essa cultura do WhatsApp,  
**Eduardo Maçan:** Então,  
**Ronaldo Dias:** né?  
**Eduardo Maçan:** é,  
**Ronaldo Dias:** Par que eu acho que eu tenho só o seu creditas, viu?  
   
 

### 00:51:21

   
**Eduardo Maçan:** eu tinha, deixa eu ver se ele tá aqui. Eu esqueci, ele tá parado aqui. Esqueci de carregar ele. Deixa  
**Ronaldo Dias:** Qualquer coisa me manda. Mas eu acho que não vai precisar, tá? Mas essas reuniões eu acho que é mais o pra gente mapear a dependência,  
**Eduardo Maçan:** tá.  
**Ronaldo Dias:** pô, vamos precisar de, sei lá, de data, vamos precisar de CRM, é mais esse tipo de coisa, né? O nosso trabalho,  
**Eduardo Maçan:** Mais ou  
**Ronaldo Dias:** querendo ou não, tá mais autocido.  
**Eduardo Maçan:** menos,  
**Ronaldo Dias:** Eu acho. A gente tem, tirando essas áreas que eu falei que são externas ali,  
**Eduardo Maçan:** mais ou menos, porque tem uma sessão no final,  
**Ronaldo Dias:** né?  
**Eduardo Maçan:** a última tem vão ter três blocos de sessão e a última é de repriorização.  
**Ronaldo Dias:** Hum.  
**Eduardo Maçan:** É, então tá. Então vamos passar agora no enquanto enquanto o Cloud trabalha aqui. Ó, ele deu aqui uma uma sugestão de paleta. Eu vou copiar e colar aqui na nosso, caramba, já é quase 11 horrí.  
   
 

### 00:53:26

   
**Eduardo Maçan:** Ah, ficou ficou horrível isso. Eu vou eu vou eu eu mandei com texto para você ter. Eu vou mandar uma imagenzinha. Eh, Eh Eh Eh  
**Ronaldo Dias:** Então, desenvolvido, ele sugeriu esse exadecimal aqui. Ah, custom colors. Consigo usar um ex aqui?  
**Eduardo Maçan:** Posso tentar pedir para ele alterar? Vamos ver se  
**Ronaldo Dias:** Pode ser também. Qualquer coisa,  
**Eduardo Maçan:** rola.  
**Ronaldo Dias:** na hora de portar a imagem, já pedi para ele gerar apresentação com esse padrão de cor, porque eu acho que no sheets do Google não tem  
**Eduardo Maçan:** É.  
**Ronaldo Dias:** como colocar exadecimal, pelos eu não tô achando.  
**Eduardo Maçan:** Vou ver se ele vai, porque eu tentei fazer ele fazer coisas na direto no drive. Ah, como é XLSX? Eu acho que ele vai conseguir, porque eu eu tentei fazer ele fazer coisas direto no no Google Sheets. Aí ele tava tentando criar milhões de programas no no sabe aquele painel de JavaScript de do Google Sheets do do Google.  
**Ronaldo Dias:** Aham.  
**Eduardo Maçan:** você consegue criar automações. Ele tava tentando, tipo, eu falar, cria uma planilha no Google Sheets fazendo isso daqui.  
   
 

### 00:55:02

   
**Ronaldo Dias:** Sim.  
**Eduardo Maçan:** Aí ele tentou criar um programa dentro daqueles JavaScript de automação do Google para criar a planilha e com os dados que eu queria que ele inserisse dentro do do programa,  
**Ronaldo Dias:** Caraca,  
**Eduardo Maçan:** sabe?  
**Ronaldo Dias:** é tipo as é tipo a macro do do Google Sheets ali,  
**Eduardo Maçan:** Eh, é,  
**Ronaldo Dias:** né?  
**Eduardo Maçan:** então ele tentou criar uma macro para criar aquela planilha. É, é como ele funciona na verdade, né? Ele não é que o pessoal quer substituir obsessivamente os programadores  
**Ronaldo Dias:** Sim,  
**Eduardo Maçan:** por essas ferramentas. É que lá ele mudando ou é você?  
**Ronaldo Dias:** sou eu, sou eu. Encontrei como fazer, então,  
**Eduardo Maçan:** Achei que f que ele tá usando aqui o tá pensando  
**Ronaldo Dias:** pera aí.  
**Eduardo Maçan:** pensando pensando usando o clouding chrome.  
**Ronaldo Dias:** Aí ver menta. Claro em andamento. Ah, não, pera aí. Eu me perdi na tabela aqui. Eu peguei o desenvolvido. Ele sugeriu duas cores. Acho que foi isso.  
**Eduardo Maçan:** É uma para texto, outra para fundo.  
**Ronaldo Dias:** Ah, tá,  
**Eduardo Maçan:** A mais escura acho que para fundo e a mais clara para,  
   
 

### 00:56:19

   
**Ronaldo Dias:** entendi.  
**Eduardo Maçan:** aliás, é mais escura para texto e a mais clara para fundo.  
**Ronaldo Dias:** Tá. Então, primeiro, o primeiro é o  
**Eduardo Maçan:** vendo eleando aqui.  
**Ronaldo Dias:** fundo.  
**Eduardo Maçan:** Enquanto a gente a gente deixa vamos tentar eh ver se ele consegue resolver sozinho isso. Enquanto isso,  
**Ronaldo Dias:** Aham.  
**Eduardo Maçan:** dá um um pega os outros os outros slides e vamos conferir.  
**Ronaldo Dias:** Boa. Vamos lá.  
**Eduardo Maçan:** É esse. Esse primeiro  
**Ronaldo Dias:** Pera aqui. Ai, tá travando um pouco aqui.  
**Eduardo Maçan:** é esse primeiro é o que a gente tá fazendo, esse daí,  
**Ronaldo Dias:** É o que a gente tá fazendo.  
**Eduardo Maçan:** né? Eh,  
**Ronaldo Dias:** Isso.  
**Eduardo Maçan:** a gente tem pré-qualificação, a gente vai tem alguma coisa? Eu não sei se por que ele sur botou um pré-qualificação  
**Ronaldo Dias:** Eh, hoje pra esteira de alta a gente tá usando a pré-qualificação antiga da estrutura antiga,  
**Eduardo Maçan:** ali.  
**Ronaldo Dias:** porque a gente tá sorteando depois, mas em algum momento a gente não pensou muito bem a respeito ainda, mas talvez tem alguma coisa aqui que vira um componente talvez de pré-qualificação, porque existem vários produtos, né?  
   
 

### 00:57:54

   
**Ronaldo Dias:** Tem que pensar melhor aqui no nesse ponto ainda, tá?  
**Eduardo Maçan:** Autenticação do inim. Eh, a gente tá trabalhando na autenticação  
**Ronaldo Dias:** Não,  
**Eduardo Maçan:** hoje.  
**Ronaldo Dias:** acho que só que ele entendeu o OTP. Eu acho que ele entendeu que isso aqui,  
**Eduardo Maçan:** Como é que é?  
**Ronaldo Dias:** acho que ele entendeu que essa autenticação é o OTP.  
**Eduardo Maçan:** Então, eu vou trocar  
**Ronaldo Dias:** Ele pode ver que não tem, é, pode ver que não tem OTP  
**Eduardo Maçan:** por  
**Ronaldo Dias:** aqui.  
**Eduardo Maçan:** oferta. A gente também tá trabalhando  
**Ronaldo Dias:** Tá trabalhando. Faltou só o P.  
**Eduardo Maçan:** biometria.  
**Ronaldo Dias:** Pera aí. Biometria a gente também tá colocando no na esteira nova de alto, né?  
**Eduardo Maçan:** Aham. É isso que eu quero dizer.  
**Ronaldo Dias:** Com uma identidade também.  
**Eduardo Maçan:** Nova isso aqui também tá.  
**Ronaldo Dias:** Isso. Dados bancários também. Vistoria ainda não.  
**Eduardo Maçan:** Então esse daqui te  
**Ronaldo Dias:** Tudo.  
**Eduardo Maçan:** Caramba.  
**Ronaldo Dias:** Op. Agora apareceu seu P. Acho que eu tinha colocado sem carregar aqui.  
**Eduardo Maçan:** Cara, que horrível esse negócio. Eu editei ali, ele ferrou toda.  
   
 

### 00:59:29

   
**Ronaldo Dias:** Será que não dá para dar um conttrol C, conttrl V de um outro do do lado?  
**Eduardo Maçan:** É, é, é o que eu vou fazer. Acho que ele tem duas coisas aqui, um o de texto e o de  
**Ronaldo Dias:** Ah, ele não colocou uma caixinha com texto no meio.  
**Eduardo Maçan:** baixo.  
**Ronaldo Dias:** Deve ter colocado um uma caixinha e um text box.  
**Eduardo Maçan:** É por isso que que eu não conseguia mexer na no fundo e no só copiando aí. É que ódio, cara. É  
**Ronaldo Dias:** Ah, acho que tem tem um jeito mais fácil, hein, maçã.  
**Eduardo Maçan:** o  
**Ronaldo Dias:** Você quer tentar dar um contrtrol Z? Talvez seja mais fácil a gente mudar a paleta de cor. Ah, você conseguiu.  
**Eduardo Maçan:** consegui. Depois eu acerto a cor desse desse cara para Ai que ódio. Eu falar, vou mexer, mas ele não tá agrupado.  
**Ronaldo Dias:** Ele mexe o É.  
**Eduardo Maçan:** E aí? E é horrível selecionar no nessa porcaria. Pronto. Tá bom.  
**Ronaldo Dias:** Aí,  
**Eduardo Maçan:** E aí depois eu mudo a cor também desse cara aqui.  
   
 

### 01:00:39

   
**Eduardo Maçan:** A, deixa eu mudar agora para  
**Ronaldo Dias:** acho que só um ponto.  
**Eduardo Maçan:** não,  
**Ronaldo Dias:** Eu não sei se exatamente essa é a sequência da jornada, tá?  
**Eduardo Maçan:** tá? A gente confere isso depois.  
**Ronaldo Dias:** É.  
**Eduardo Maçan:** É vist do endereço é comprovante, né, de endereço.  
**Ronaldo Dias:** Isso  
**Eduardo Maçan:** Vou editar isso aqui. Esse a gente não tá mexendo ainda.  
**Ronaldo Dias:** ainda não. Eh, pós R1,  
**Eduardo Maçan:** Comprovante de renda.  
**Ronaldo Dias:** mesma coisa. É pós R1.  
**Eduardo Maçan:** assinatura de  
**Ronaldo Dias:** Eh,  
**Eduardo Maçan:** contrato.  
**Ronaldo Dias:** esse a gente já tá vendo pro para R1.  
**Eduardo Maçan:** Então ele tá e eu não entendi porque ele colocou parcial  
**Ronaldo Dias:** Duim, eu acho que ele misturou a doção com as outras.  
**Eduardo Maçan:** ali.  
**Ronaldo Dias:** Aqui a gente tá falando de autoeptit, né?  
**Eduardo Maçan:** É,  
**Ronaldo Dias:** Acho que ele misturou o conceito de aplicação em  
**Eduardo Maçan:** tô aqui do  
**Ronaldo Dias:** outros aí.  
**Eduardo Maçan:** ã  
**Ronaldo Dias:** Por que que ele colocou desembolso e gravame bloqueado?  
**Eduardo Maçan:** esse.  
**Ronaldo Dias:** Não entendi.  
**Eduardo Maçan:** Então, o Aurélio colocou isso numa numa outra.  
   
 

### 01:02:01

   
**Eduardo Maçan:** Acho que eu vou tirar esse desembolso gravar blocket  
**Ronaldo Dias:** É, eu acho que isso aqui  
**Eduardo Maçan:** daqui.  
**Ronaldo Dias:** gera mais ruído, eu acho. aqui embaixo também.  
**Eduardo Maçan:** Bom, teria que e agora em termos de e aqui do in, né?  
**Ronaldo Dias:** É, todos são dues que tão  
**Eduardo Maçan:** Depois depois eu ajusto as coisas  
**Ronaldo Dias:** amarelinho.  
**Eduardo Maçan:** aqui, porque ele tinha o parcial e doimin, né? É, tem que fazer a agora  
**Ronaldo Dias:** Todos que estavam parciais viram do  
**Eduardo Maçan:** e aí tem que o duro é selecionar certinho aqui o cara para fazer a esse daqui é o  
**Ronaldo Dias:** pera aí, deixa eu ver qual que é o qual que é a cor que ele tá usando aqui.  
**Eduardo Maçan:** Ah, funciona bonitinho aqui. pegar aqui e aplicar aqui, aí ele pega o texto. Ai, meu Deus. É muito ruim isso. É, eu matei o blocked daqui da da legenda. Eu vou fazer o, eu vou encurtar isso daqui e vou colocar mais pro centro.  
**Ronaldo Dias:** Ai, não, eu não cheguei certo ainda. Não peguei o tom de cor certo. Deixa eu pegar aqui.  
   
 

### 01:04:05

   
**Ronaldo Dias:** Mas acho que eu peguei um truque.  
**Eduardo Maçan:** Ele fez lá ou não?  
**Ronaldo Dias:** Eu tô dando um sent back para ele aqui no texto. Aí eu consigo  
**Eduardo Maçan:** Ele tá até agora pensando como fazer isso  
**Ronaldo Dias:** V.  
**Eduardo Maçan:** No. Ai meu Deus, como é ruim. Eu trabalharia em uma empresa que não usa o Google com muita dor. Talvez eu trabalhasse, mas eu agora eu gosto disso daqui.  
**Ronaldo Dias:** Eu  
**Eduardo Maçan:** Não, eu não gosto disso.  
**Ronaldo Dias:** gosto do pacote Office, mas eu gosto do Gmail. O, como é que chama aquele lá? Oldlook na é para mim não. E eu gosto mais do Google Meet do que do, como é que chama lá? O Teins. O mundo dela é uma mistura.  
**Eduardo Maçan:** Acho que peguei o jeito aqui.  
**Ronaldo Dias:** Aí só tirar os parciais daqui. aqui.  
**Eduardo Maçan:** Так.  
**Ronaldo Dias:** Coisa.  
**Eduardo Maçan:** Aí a ordem das coisas,  
**Ronaldo Dias:** Nossa.  
**Eduardo Maçan:** tipo vistoria, comprovante de endereço, comprovante de renda, ela elas não estão muito bem na ordem da jornada, né?  
**Ronaldo Dias:** Não é, eu acho que tá no h errado. Deixa eu só avisar o Rodolfo aqui.  
   
 

### 01:06:56

   
**Ronaldo Dias:** com  
**Eduardo Maçan:** Yeah.  
**Ronaldo Dias:** Não, não. Grupei esse. Grupei que agora dá para mover sem. Opa.  
**Eduardo Maçan:** Ja.  
**Ronaldo Dias:** Pronto.  
**Eduardo Maçan:** Так.  
**Ronaldo Dias:** Acho que a Ren tinha me perguntado exatamente isso. Eu tinha liberado os stffs, mas eu não sabia que os devs estavam. Eu  
**Eduardo Maçan:** seja liberado os  
**Ronaldo Dias:** eu tinha liberado os STFs.  
**Eduardo Maçan:** steps.  
**Ronaldo Dias:** Eu eu achei que tava só tipo camada mais liderança mesmo. Não sabia que os deves estavam.  
**Eduardo Maçan:** É, eles falaram que os debes todos estão. Então eu falei: "Pois também não precisa parar a empresa, né?  
**Ronaldo Dias:** É, não é muita  
**Eduardo Maçan:** Eh, se se alguém reclamar,  
**Ronaldo Dias:** gente.  
**Eduardo Maçan:** chama. Se precisar chama.  
**Ronaldo Dias:** Eu vi que você mandou ali no no meu lebership. Deixa eu  
**Eduardo Maçan:** Ó, eu tenho um canal de PI Planning. Você tá nele?  
**Ronaldo Dias:** tô.  
**Eduardo Maçan:** Tá, tem o pessoal tá falando ali algumas. É, tem 268 pessoas,  
**Ronaldo Dias:** Nossa, não é,  
**Eduardo Maçan:** né?  
   
 

### 01:10:57

   
**Ronaldo Dias:** acho que nem flui como um grupo de trabalho tão grande discutir coisas. Vai ficar cinco pessoas falando e 50 pessoas ouvindo, mesmo dividindo em grupos ali, não sei se você leu a dinâmica, eles vão dividir em acho que três grupos. Vai ter um grupo só paraa nossa parte de core components, mas botar a tribo toda ali,  
**Eduardo Maçan:** Так.  
**Ronaldo Dias:** os d vão ficar de ouvinte. para a maior parte do tempo, provavelmente.  
**Eduardo Maçan:** Cara, para esse tipo de de trabalho, o Cloud ainda é muito ruim, pelo menos no Google Sheets. Usando o clouding, ele tá usando o clouding chrome para fazer isso. Então tô vendo aqui na minha tela as coisinhas se mexendo, tal, mas é um passinho de tartaruga atrás do outro.  
**Ronaldo Dias:** Nossa,  
**Eduardo Maçan:** Vamos, enquanto ele faz isso.  
**Ronaldo Dias:** tem tem os próximos aqui,  
**Eduardo Maçan:** Eh,  
**Ronaldo Dias:** né? Mas a gente os cards,  
**Eduardo Maçan:** é, então, eh, vamos lá.  
**Ronaldo Dias:** né?  
**Eduardo Maçan:** Tem, tem alguma ordem que melhor reflete uma jornada aqui?  
**Ronaldo Dias:** Ó, aqui é minha leitura, tá?  
**Eduardo Maçan:** Eh,  
**Ronaldo Dias:** a gente não chegou discutindo o detalhe como seria, mas eh o ponto que eu mudaria seria eh dados bancários logo antes da assinatura, eh juntaria os o as solicitações de documento,  
   
 

### 01:12:33

   
**Eduardo Maçan:** logo antes da final. Ah,  
**Ronaldo Dias:** é lá no final é o penúltimo,  
**Eduardo Maçan:** tá lá no final.  
**Ronaldo Dias:** eu colocaria como penúltimo da jornada.  
**Eduardo Maçan:** Tá.  
**Ronaldo Dias:** Porque agora provavelmente isso aqui deve será que dá para agrupar eles antes de mover para ficar mais  
**Eduardo Maçan:** É, eu consegui clicando em todo mundo,  
**Ronaldo Dias:** fácil.  
**Eduardo Maçan:** tá? É menos o foi todo mundo menos o menos o highlight do texto aqui. Pronto. Tá. Eu joguei dados bancários para lá. E aí, o que que a gente teria que mover?  
**Ronaldo Dias:** Aí eu colocaria depois depois do documento de identidade,  
**Eduardo Maçan:** entraria.  
**Ronaldo Dias:** eu colocaria comprovante de endereço e comprovante de renda. Aí fica meio que uma jornada de documentos ali, né? Etapa de documentos.  
**Eduardo Maçan:** É a que eu vou ter que tirar a  
**Ronaldo Dias:** Tem que tomar um outro antes.  
**Eduardo Maçan:** vistoria.  
**Ronaldo Dias:** É. Eu ia pegar.  
**Eduardo Maçan:** E aí, dados bancários vai para Não, pera aí. É comprov  
**Ronaldo Dias:** Eh, isso, desloca os dois comprovantes para perto do documento de identidade.  
   
 

### 01:14:21

   
**Eduardo Maçan:** endereço.  
**Ronaldo Dias:** Aí a gente vai colocando na ordem que eu que eu acho que faz sentido, tá? Esse já tava com ordem. Não vou nem mexer muito porque senão os dois mexem, às vezes dá ruim.  
**Eduardo Maçan:** aqui.  
**Ronaldo Dias:** Isso.  
**Eduardo Maçan:** E aí bota esses caras aqui para catang.  
**Ronaldo Dias:** Aí, aí vai vir,  
**Eduardo Maçan:** Aham.  
**Ronaldo Dias:** na minha opinião, vistoria.  
**Eduardo Maçan:** Deixa só uma coisa que tá me incomodando aqui que essa tá desamento. Pronto. Aí vem vistoria.  
**Ronaldo Dias:** Isso.  
**Eduardo Maçan:** que viria para cá.  
**Ronaldo Dias:** Exato.  
**Eduardo Maçan:** Beleza?  
**Ronaldo Dias:** E aí,  
**Eduardo Maçan:** E aí juntaria os bancários vem antes da assinatura de  
**Ronaldo Dias:** dados bancários. Dados bancários.  
**Eduardo Maçan:** contrato  
**Ronaldo Dias:** Exato.  
**Eduardo Maçan:** assim.  
**Ronaldo Dias:** Isso.  
**Eduardo Maçan:** E aí isso dá uma ideia de onde a gente tá trabalhando, né?  
**Ronaldo Dias:** Exatamente.  
**Eduardo Maçan:** Só  
**Ronaldo Dias:** que a gente focou mais no meio e no final que era é o caminho crítico pra gente poder ter um premio  
**Eduardo Maçan:** esse.  
**Ronaldo Dias:** integrável.  
**Eduardo Maçan:** Ai, caramba, tudo tem que ser precisamente clicado ou não funciona.  
   
 

### 01:16:18

   
**Eduardo Maçan:** Ai, todo mundo com o mesmo backgroundzinho. E aí, se a gente tiver eh OTP, oferta, biometria, documento de identidade, não temos comprovante, endereço, renda, vistoria, isso aqui é o perfil ouro, dispensa, né? Aí a gente pede dados bancários,  
**Ronaldo Dias:** Exatamente.  
**Eduardo Maçan:** assinatura do contrato. Isso daqui seria a jornada mínima para pra gente fazer a a entrega,  
**Ronaldo Dias:** Exato. A primeira entrega de AutoT.  
**Eduardo Maçan:** né?  
**Ronaldo Dias:** A gente ter um contrato mais simples possível de autoepit.  
**Eduardo Maçan:** Tá? E aí aqui a gente tem os status de detalhados por componentes.  
**Ronaldo Dias:** Eh, o próximo slide você tá falando, né, com os cards.  
**Eduardo Maçan:** É  
**Ronaldo Dias:** Isso eu comecei a mudar já porque o primeiro tava autenticação que a gente nomeu para OTP,  
**Eduardo Maçan:** exato.  
**Ronaldo Dias:** né?  
**Eduardo Maçan:** Aham. E aqui tá o TP ou  
**Ronaldo Dias:** Isso não, já é, não foi isso que eu troquei já.  
**Eduardo Maçan:** você  
**Ronaldo Dias:** Só que ele tá falando as coisas que não é bem isso, né? Eh,  
**Eduardo Maçan:** Então,  
**Ronaldo Dias:** recuperação de conta.  
**Eduardo Maçan:** eh eu vamos dar eh vamos usar isso como exemplo e vamos dar um tweet onde a gente tá em cada um deles.  
   
 

### 01:17:51

   
**Ronaldo Dias:** Boa,  
**Eduardo Maçan:** É isso que é a  
**Ronaldo Dias:** boa.  
**Eduardo Maçan:** ideia.  
**Ronaldo Dias:** Eh, aqui na verdade o componente já existia, né? A gente tá desenvolveu a validação de email e telefone. Eu acho que já só não tá ligado na esteira nova  
**Eduardo Maçan:** já desenvolveues.  
**Ronaldo Dias:** ainda eh em produção, mas tá desenvolvido tá feito.  
**Eduardo Maçan:** Validação de telefone desenvolvido. A recuperação de conta do isso aqui faz sentido?  
**Ronaldo Dias:** Cadê recuperação de conta? Eu eu apaguei um aí, não sei se demorou para aparecer para você.  
**Eduardo Maçan:** Ah, não, para mim não aparece. É bom. Vou fazer o seguinte, eu vou olhar paraa sua tela e e você faz,  
**Ronaldo Dias:** Boa. Eu edito daqui. Pode ser.  
**Eduardo Maçan:** porque aí você tem mais clareza do que tá em cada.  
**Ronaldo Dias:** Ah, boa.  
**Eduardo Maçan:** Deixa eu só voltar aqui.  
**Ronaldo Dias:** Apareceu um desenvolvido do nada aqui para mim.  
**Eduardo Maçan:** Então,  
**Ronaldo Dias:** Ele tem um atrasado por Ah,  
**Eduardo Maçan:** foi tinha sido o que eu tinha editado,  
**Ronaldo Dias:** tá.  
**Eduardo Maçan:** eu troquei por desenvolvido. A gente tava usando esse essa nomenclatura lá e o o que que tem de próximo para ele?  
   
 

### 01:19:05

   
**Ronaldo Dias:** O próximo para ele é mudar uma chamada de API que a gente tá consultando o Clain do processo de autenticação, mas é tipo, é muito tecniqueis, eu não sei se é quase um débito técnico isso aí. Eu não sei se a gente detalha  
**Eduardo Maçan:** Mas depois depois disso,  
**Ronaldo Dias:** aqui.  
**Eduardo Maçan:** o que que ele precisa para ser integrado na na jornada?  
**Ronaldo Dias:** Ah, não, isso já de orquestração, tá? Isso aí já tem. É o que tem de ajuste mesmo.  
**Eduardo Maçan:** Então,  
**Ronaldo Dias:** o ajuste interno dele ali de não não consumir um recurso de de do fluxo de  
**Eduardo Maçan:** já  
**Ronaldo Dias:** login.  
**Eduardo Maçan:** então pode colocar aí próximo eh desacoplar do fluxo de login.  
**Ronaldo Dias:** О.  
**Eduardo Maçan:** E aí tudo aí colocar um status para cada um desses componentes que a gente marcou como como in progress seria OTP,  
**Ronaldo Dias:** Boa.  
**Eduardo Maçan:** oferta, biometria,  
**Ronaldo Dias:** Então,  
**Eduardo Maçan:** doc, dados bancários e assinatura de contrato. O resto a gente tira.  
**Ronaldo Dias:** boa. Eh, então vamos lá. Oferta Doem, política de aprovação de crédito, a gente tá fazendo e a seleção do da oferta também estamos fazendo próximos passos aí. Aqui já não é mais pro para V1, né?  
   
 

### 01:20:30

   
**Ronaldo Dias:** aqui já seria suportar a reestruturação e os demais produtos. é uma evolução do  
**Eduardo Maçan:** Tá, você pode então aí eh próximos passos  
**Ronaldo Dias:** componente.  
**Eduardo Maçan:** assim é pós V1 reestrutura Ação. E enquanto isso, o Clou ainda tá brigando para para tentar trocar uma cor.  
**Ronaldo Dias:** Nossa, do céu, eles são muito bons para algumas coisas,  
**Eduardo Maçan:** Cara,  
**Ronaldo Dias:** para outras eles ainda têm evolução ainda. Será que é do Será que é do próprio Ah,  
**Eduardo Maçan:** def.  
**Ronaldo Dias:** do próprio Sheets aqui? No demin no Integra, não consegue fazer pra gente?  
**Eduardo Maçan:** Não, ele para ele tem duas maneiras de fazer, uma integrando com o Chrome, que é o que ele tá usando aqui, e a outra é por APIs. Só que por APIs ele só consegue, ele não consegue fazer uma edição dinâmica, né? Ele consegue criar um documento,  
**Ronaldo Dias:** Ага.  
**Eduardo Maçan:** alterar um documento, mas aí ele tem que fazer um programa para isso. E ele tá aqui penando do tipo, ah, deixa eu clicar em tal coisa. Hum, não tá funcionando. Ah, deixa eu fazer tal coisa. E tô queimando, tô aqui jogando a água do mundo fora aqui.  
   
 

### 01:21:49

   
**Eduardo Maçan:** Mas enfim, todo todos aqueles que eu falei tão marcados aí, tão amarelinhos, o OTP, oferta, biometria, doc de identidade, dados bancários e assinatura de contrato.  
**Ronaldo Dias:** Deixa eu ver.  
**Eduardo Maçan:** Eles têm cards para isso tudo.  
**Ronaldo Dias:** OTP, oferta, biometria, documento de entidade, dados bancado,  
**Eduardo Maçan:** Dados bancários.  
**Ronaldo Dias:** vistoria, assinatura. Não, não tá faltando. Será que tá no próximo? Não tá faltando.  
**Eduardo Maçan:** É próximos passos. O  
**Ronaldo Dias:** Eh,  
**Eduardo Maçan:** próximo.  
**Ronaldo Dias:** não tem o os do, né?  
**Eduardo Maçan:** O que que não tem tido? Ah, não,  
**Ronaldo Dias:** É,  
**Eduardo Maçan:** não. Deixa só,  
**Ronaldo Dias:** é só os que estão em execução,  
**Eduardo Maçan:** deixa só os,  
**Ronaldo Dias:** tá?  
**Eduardo Maçan:** é,  
**Ronaldo Dias:** Não vai faz sentido.  
**Eduardo Maçan:** nessa rouw para cada um, só dos que estão em execução.  
**Ronaldo Dias:** Так.  
**Eduardo Maçan:** E aí no final a gente, naquele slide anterior, a gente coloca uma frase, alguma coisa que declara o status atual ali da do todo, sabe? Ah, esperamos entregar t tal de É isso. No no slide anterior, nesse a gente coloca um detalhezinho extra para cada um dos dos tópicos em andamento.  
   
 

### 01:23:04

   
**Eduardo Maçan:** Então, tipo, a gente tem que ter 1 2 3 4 5 seis cards nessa nessa tela.  
**Ronaldo Dias:** Então a gente tem que O desembolso a gente tem que tirar.  
**Eduardo Maçan:** Ah, B tem o orquestrador temporal que também acho que é legal. Ele tá tá  
**Ronaldo Dias:** É,  
**Eduardo Maçan:** mencionando  
**Ronaldo Dias:** pera aí que eu vou facilitar a vida aqui porque  
**Eduardo Maçan:** cara. foca mais no conteúdo, né,  
**Ronaldo Dias:** tá depois a gente ajusta isso aí.  
**Eduardo Maçan:** do que no tem  
**Ronaldo Dias:** Então, biometria, na  
**Eduardo Maçan:** cards.  
**Ronaldo Dias:** verdade,  
**Eduardo Maçan:** Vamos editar os seis cards que correspondem a essas coisas que estão em andamento. O ATP a gente já fez, oferta a gente já fez, certo?  
**Ronaldo Dias:** exato.  
**Eduardo Maçan:** Agora biometria.  
**Ronaldo Dias:** Biometria, o componente tá feito. Eh, ele trouxe aqui com risco, acho que é próximos passos, na verdade, né? Próximo seria a gente eh portar ele para nova estrutura de componentes.  
**Eduardo Maçan:** Isso é muito  
**Ronaldo Dias:** Não,  
**Eduardo Maçan:** difícil.  
**Ronaldo Dias:** mas é porque ele ainda tá na na base ainda do do da estrutura antiga, né? Eh, o documento identidade semelhante, né?  
   
 

### 01:25:02

   
**Eduardo Maçan:** Porque eu não pretendo ler cada um desses, eu pretendo deixar ele esse daí mais pro como material de consulta.  
**Ronaldo Dias:** consulta, né?  
**Eduardo Maçan:** E se alguém perguntar alguma coisa eh nessa hora, esses tweets vão me ajudar a responder também.  
**Ronaldo Dias:** Tá? Eh, talvez, talvez ao invés de falar isso, refluxo também, né? Então, um dos temas que a gente vai tratar depois, eu acho que é  
**Eduardo Maçan:** Tá bom.  
**Ronaldo Dias:** mesmo.  
**Eduardo Maçan:** De repente é um uma bom tópico para colocar. Agora ele tá falando aqui que a o tamanho da tela mudou.  
**Ronaldo Dias:** Eh  
**Eduardo Maçan:** Que doido. Ainda ainda tá aqui brigando que era para mudar as cores que eu pedi. Deixa eu ver como é que ele tá andando lá.  
**Ronaldo Dias:** já cito dados bancários multicanal que a gente trouxe esse aspecto, né,  
**Eduardo Maçan:** Угуm.  
**Ronaldo Dias:** dele poder funcionário. Acho que sim. É importante esse a gente quer separar ele para a coleta da política para poder ter multicanal. Acho que é algo relevante. Eh, vistoria tudo em tudo. Deixamos validação manual.  
**Eduardo Maçan:** Pera aí que eu não tô vendo mais a sua tela.  
   
 

### 01:26:41

   
**Ronaldo Dias:** Eu  
**Eduardo Maçan:** Deixa eu voltar para você aqui. Pera aí. Onde é que você estava  
**Ronaldo Dias:** nem Eu imagino que tem,  
**Eduardo Maçan:** mesmo?  
**Ronaldo Dias:** eu nem sei se tem, tá? Ah,  
**Eduardo Maçan:** O quê?  
**Ronaldo Dias:** para home tem, né? Para home. Mas a gente tá falando vistoria, né?  
**Eduardo Maçan:** Mas vistoria a gente não tá,  
**Ronaldo Dias:** Ah,  
**Eduardo Maçan:** a gente tá em É,  
**Ronaldo Dias:** esse não tá fazendo ainda, realmente.  
**Eduardo Maçan:** é,  
**Ronaldo Dias:** Eu tô tacando coisa que não deveria aqui.  
**Eduardo Maçan:** exato. Eh, vamos repassar ali. Eu pego o slide de novo aqui anterior. A gente estava falando basicamente de eh OTP, oferta biometria, documento de identidade. Já passamos por todos  
**Ronaldo Dias:** Pera aí, deixa eu aí consegui limpar.  
**Eduardo Maçan:** esses  
**Ronaldo Dias:** Eh, OTP, oferta, biometria, documento identidade, documentos bancários e assinatura.  
**Eduardo Maçan:** é que tá dados bancários.  
**Ronaldo Dias:** T, oferta, dados bancários e assinatura. A gente só tem o a mais aqui do orquestrador.  
**Eduardo Maçan:** que é o administrador que eu acho que é importante.  
   
 

### 01:27:54

   
**Ronaldo Dias:** Isso. Então, eu vou tirar esse desembolso  
**Eduardo Maçan:** A gente pode tirar o card todo. Depois eu ajeito.  
**Ronaldo Dias:** aí.  
**Eduardo Maçan:** Sim.  
**Ronaldo Dias:** Aí, assinatura. Token. A gente não tá chamando com token, né? Assinatura em tela.  
**Eduardo Maçan:** Угуm.  
**Ronaldo Dias:** e diferentes perfis, porque o nosso contrato ele tá, você tem que ter um desenho de um HTML de contrato criado lá na plataforma. A gente tá só com um first loan perfil ouro ali, né? Não tem os demais, que é justamente que tá nos próximos passos ali também.  
**Eduardo Maçan:** Putz, eu acabei de lembrar uma coisa, eu acho. Cadê minha agenda? Ah, não. Que bom. Eh, tinha uma reunião de meio-dia aqui, mas não tem mais  
**Ronaldo Dias:** Acho que aqui é isso aí. é mudar os  
**Eduardo Maçan:** os layouts ali a gente,  
**Ronaldo Dias:** eh  
**Eduardo Maçan:** acho que eu vou fazer pegar o assinatura de contrato, levar ele para para aquele gap ali, e deixar o orquestrador embaixoado e tá tá terminado.  
**Ronaldo Dias:** centralizado, né? Eu  
**Eduardo Maçan:** Beleza, mas não precisa fazer isso agora não.  
   
 

### 01:29:59

   
**Eduardo Maçan:** É, vamos pro bom, já que você já fez,  
**Ronaldo Dias:** tava  
**Eduardo Maçan:** pelo menos esse dá para selecionar tudo, né? O ruim quando naquele do slide de trás tinha uma barrinha  
**Ronaldo Dias:** aparentemente.  
**Eduardo Maçan:** por trás que ainda atrapalhava.  
**Ronaldo Dias:** Ó, só porque a gente falou, ele veio quase todo.  
**Eduardo Maçan:** É, é que você  
**Ronaldo Dias:** Ah, não. Ó,  
**Eduardo Maçan:** selecionou.  
**Ronaldo Dias:** tem um ponto que a gente não revisou aqui do orquestrador, né? Assinatura eu revisei. Então,  
**Eduardo Maçan:** Aham.  
**Ronaldo Dias:** base do do orquestrador temporal é o doing, integração temporal doing e contract. Isso aqui não existe. Chave para dizer não. Isso aqui no próximo eh adaptações para para devolução da esteira,  
**Eduardo Maçan:** Eu  
**Ronaldo Dias:** né?  
**Eduardo Maçan:** tô agora dando uma olhadinha na aba que ele tá controlando. Para cada coisa que ele faz, ele tira um screenshot e depois analisa o screenshot.  
**Ronaldo Dias:** screenshot para ver como é que tá ficando. Talvez por isso que fica lento o processo também, né? Nossa, ele inventou aqui um ponto crítico aqui.  
**Eduardo Maçan:** Se bem que tem os próximos passos já  
   
 

### 01:32:23

   
**Ronaldo Dias:** É, tá um pouco redundante assim em alguns pontos.  
**Eduardo Maçan:** no  
**Ronaldo Dias:** É porque como ali não tem todos os componentes, acho que ele tentou colocar isso aqui, mas tem algumas coisas que ficam um pouco redundantes, né?  
**Eduardo Maçan:** SL por exemplo, eh, eh, era uma coisa que deveria ter um, sei lá, se tivesse um, se tivesse um card de L application atrás com o status, o que a gente tá fazendo em próximos passos, já resolveria, né?  
**Ronaldo Dias:** é resolveria, porque aqui ele focou nos nos componentes de jornada,  
**Eduardo Maçan:** Isso aí.  
**Ronaldo Dias:** né? né? Com exção do orquestrador.  
**Eduardo Maçan:** Ah,  
**Ronaldo Dias:** Esses aqui são todos componentes visuais.  
**Eduardo Maçan:** vamos é,  
**Ronaldo Dias:** Daria para colocar aqui,  
**Eduardo Maçan:** vamos criar um O que que falta daí?  
**Ronaldo Dias:** né?  
**Eduardo Maçan:** É só o L application,  
**Ronaldo Dias:** Application.  
**Eduardo Maçan:** né?  
**Ronaldo Dias:** Tá, tá, tá. Tá, ele perde documents e assets e só se a  
**Eduardo Maçan:** Sol application.  
**Ronaldo Dias:** gente eh se a gente juntar eh o application personal documents asset, porque assim,  
**Eduardo Maçan:** Eh,  
**Ronaldo Dias:** tem uma questão de sincronização de dados com com segment e e utilização de performance que vale para todos, porque todos aí são sem um cuid de performance hum tempo.  
   
 

### 01:33:53

   
**Eduardo Maçan:** vamos e vamos duplicar uma duplica um card desses e a gente edita isso nele. Aí em vez de ficar aí ele vai pro ladinho,  
**Ronaldo Dias:** Boa centralizadinho.  
**Eduardo Maçan:** né?  
**Ronaldo Dias:** Ele vai pro ladinho.  
**Eduardo Maçan:** Copia ele,  
**Ronaldo Dias:** Depois eu vejo se ficou.  
**Eduardo Maçan:** duplica.  
**Ronaldo Dias:** Pera aí que eu vou usar já. Eu gostei da sua.  
**Eduardo Maçan:** Mia. Ah.  
**Ronaldo Dias:** Você aqui ou Opa, não foi assim que você fez?  
**Eduardo Maçan:** Era  
**Ronaldo Dias:** Eu não lembro. Ou tava com dois  
**Eduardo Maçan:** app minúsculo,  
**Ronaldo Dias:** peistro.  
**Eduardo Maçan:** é de low application. É, e o o A maiúsculo,  
**Ronaldo Dias:** Ah,  
**Eduardo Maçan:** porque a gente precisa bater o martelo e chamar de application logo,  
**Ronaldo Dias:** esse é mais boa.  
**Eduardo Maçan:** né, cara?  
**Ronaldo Dias:** É, putz. Por isso que eu o L é legado aqui,  
**Eduardo Maçan:** É, é. Ó, deixa ele assim.  
**Ronaldo Dias:** né?  
**Eduardo Maçan:** Vamos começar a falar de application em vez de application.  
**Ronaldo Dias:** Boa. Será que eu vou quebrar o visual? Cacete, acho que não deu.  
   
 

### 01:35:06

   
**Ronaldo Dias:** Faltou alguém  
**Eduardo Maçan:** E aí a gente deleta o último  
**Ronaldo Dias:** document.  
**Eduardo Maçan:** slide. Ja.  
**Ronaldo Dias:** Uhum. Eh, integração com segment.  
**Eduardo Maçan:** Ah.  
**Ronaldo Dias:** Eu acho que é isso. Adaptações para evolução da esteira, né? adicionar algum campo, alguma coisa que possa eventualmente tá faltando. Só que esse aqui é porque a gente mexeu neles, né? Aqui a visão é que  
**Eduardo Maçan:** É, o pessoal tá chorando ali porque eh reforçaram que reforçaram que tem que ser todo  
**Ronaldo Dias:** aí eu não sei o quanto é produtivo isso.  
**Eduardo Maçan:** É, pois é.  
**Ronaldo Dias:** Pronto. Eu coloquei eh mapeamento de campos e steps como don a gente fez agora. Melhorias de performance tá pra gente fazer depois e integração com segment depois. E aí próximos passos e mais adaptações aí para evolução da da esteira. E foi tudo movido para Duing. Ah, não, tudo não. Faltou. Não quer que eu tento no a moda antiga ali não?  
**Eduardo Maçan:** Oi, desculpa,  
**Ronaldo Dias:** Finha.  
**Eduardo Maçan:** eu tava eh dizendo para para eles ali o que fazer. Falei: "Ó, então entra com todo mundo de cara, vamos vendo quem liberar ao longo do do PIP Plan e recolho evidências de impacto nas entregas, Code Climate, etc. Gira.  
   
 

### 01:38:32

   
**Ronaldo Dias:** Boa.  
**Eduardo Maçan:** Desculpa, agora eu voltei para você, Ronaldo.  
**Ronaldo Dias:** Eh, eu ia sugerir, será que não é melhor, como tá lento aí, eu ir alterando na mão,  
**Eduardo Maçan:** Deixa eu vou mandar ele parar  
**Ronaldo Dias:** se acaba antes, acabou.  
**Eduardo Maçan:** aqui.  
**Ronaldo Dias:** Não, se quiser deixar ele rodando, ele tá mexendo nessa mesma versão aqui, não, né? que aqui para mim tá como estava antes.  
**Eduardo Maçan:** Eu acho ele tá mudando coisas devagarinho.  
**Ronaldo Dias:** Ah, não. Ou tá mudando coisas.  
**Eduardo Maçan:** Um screenshot não,  
**Ronaldo Dias:** Eu vou gerar uma cópia. Eu vou gerar uma cópia  
**Eduardo Maçan:** eu vou parar. fala para ele parar,  
**Ronaldo Dias:** dele.  
**Eduardo Maçan:** a gente termina daqui. Eu acho que ele já fez a  
**Ronaldo Dias:** Uma parte boa do trabalho já, né?  
**Eduardo Maçan:** É, eu mandei ele parar aqui. Pronto, tá parado.  
**Ronaldo Dias:** Ó, aparentemente faltou o previsto. em andamento. Ele já mudou para uma  
**Eduardo Maçan:** Neutra. Ele mandou o tudo que que tá em branco,  
**Ronaldo Dias:** cor  
**Eduardo Maçan:** o que era vermelho. É, vamos fazer na mão o que a gente deixou o estagiário lento fazendo a enquanto a gente olhava para lá.  
   
 

### 01:39:39

   
**Eduardo Maçan:** Já jogou.  
**Ronaldo Dias:** você tinha mandado na conversa eu, você e o Aurélio, né?  
**Eduardo Maçan:** Foi,  
**Ronaldo Dias:** Pera aí. Tá,  
**Eduardo Maçan:** ele  
**Ronaldo Dias:** achei. Então,  
**Eduardo Maçan:** sugeriu  
**Ronaldo Dias:** tá faltando previsto. O previsto, o fundo, ele sugeriu esse  
**Eduardo Maçan:** azul, cinza claro,  
**Ronaldo Dias:** aqui.  
**Eduardo Maçan:** ED F2 F7 e o texto azul ardóia 3D 45 AC.  
**Ronaldo Dias:** Corre. Pera aí.  
**Eduardo Maçan:** Ah.  
**Ronaldo Dias:** Agora vamos dar cor de fundo.  
**Eduardo Maçan:** Era um quase branco qualquer, né?  
**Ronaldo Dias:** 3D 4A 5C. É isso mesmo que ele tá dando aqui. Achei tão  
**Eduardo Maçan:** Deixa eu  
**Ronaldo Dias:** escuro.  
**Eduardo Maçan:** ver. Não, o fundo é do previsto, né?  
**Ronaldo Dias:** É.  
**Eduardo Maçan:** 3D 4A 5C é o texto e  
**Ronaldo Dias:** Ah, tá. Ah, então pera aí que eu fiz o  
**Eduardo Maçan:** o ED F2 F7 que é um cara é quase  
**Ronaldo Dias:** contrário.  
**Eduardo Maçan:** branco. É um azulzinho bem quase branco. Ah.  
**Ronaldo Dias:** Fiz o contrário.  
   
 

### 01:42:08

   
**Ronaldo Dias:** D F2 F7, né?  
**Eduardo Maçan:** Så  
**Ronaldo Dias:** Пика.  
**Eduardo Maçan:** Tá, parece. Tá, não é esse aí não, que tá no fundo. Não tá conseg, não tá aplicando.  
**Ronaldo Dias:** Não, ele continua com um verdinho.  
**Eduardo Maçan:** Eu acho que ele deve ter uma, ele deve ter colocado uma eh regra de clica na  
**Ronaldo Dias:** M.  
**Eduardo Maçan:** na com o botão direito aí nessa e vê se tem regras aí, rules de não sei o quê. Onde é que fica isso mesmo?  
**Ronaldo Dias:** Deixa eu ver uma coisa.  
**Eduardo Maçan:** Uma vez o Aurélio fez isso comigo,  
**Ronaldo Dias:** Será aqui?  
**Eduardo Maçan:** eu demorei para achar onde é que você cria uma regra e daí ele preenche a cor de acordo com que tá na Ah,  
**Ronaldo Dias:** na regra,  
**Eduardo Maçan:** tá vendo, ó? Eh, se você clicar,  
**Ronaldo Dias:** né?  
**Eduardo Maçan:** clica no num previsto desse, não aparece para você do lado um uma abinha custom rules e tal. Quando você clica, seleciona. Não,  
**Ronaldo Dias:** Ele deu um converts,  
**Eduardo Maçan:** não, não, não. Eh,  
**Ronaldo Dias:** né?  
**Eduardo Maçan:** é conditional format rules.  
   
 

### 01:43:46

   
**Eduardo Maçan:** Deixa eu ver onde é que isso fica.  
**Ronaldo Dias:** Achei.  
**Eduardo Maçan:** Achou?  
**Ronaldo Dias:** Tem. Ele tava querendo desse  
**Eduardo Maçan:** É, é no na aba format.  
**Ronaldo Dias:** jeito.  
**Eduardo Maçan:** Você clica em conditional format na na no menu  
**Ronaldo Dias:** É, ó,  
**Eduardo Maçan:** format.  
**Ronaldo Dias:** aqui. Aí é esse aqui. É bom que já vai dar para fazer direto  
**Eduardo Maçan:** Isso.  
**Ronaldo Dias:** aqui.  
**Eduardo Maçan:** Eu aprendi isso com o Aurélio.  
**Ronaldo Dias:** Aqui. A gente copia para cá para ficar igual. E aí eu mudo só o o texto  
**Eduardo Maçan:** E aí outra última edição, colocar o orquestrador e Low Application juntos.  
**Ronaldo Dias:** dele.  
**Eduardo Maçan:** Eu colocaria os dois no topo.  
**Ronaldo Dias:** Acho que já tá certo.  
**Eduardo Maçan:** A primeira linha orquestradora, a segunda linha long depois o o resto. Deixa eu vou ampir no banheiro. Já volto. bastantinho.  
**Ronaldo Dias:** Ah, tem os tracinhos que a gente não fez. Eu movi aqui, tá, maçã? Já coloquei o orquestrador em primeiro, application em segundo e aí o os demais  
**Eduardo Maçan:** os tracinhos.  
   
 

### 01:46:25

   
**Eduardo Maçan:** Ele também sugeriu uma um código de cores.  
**Ronaldo Dias:** sugeriu eh F5,  
**Eduardo Maçan:** é fundo claro  
**Ronaldo Dias:** F5, F5, quase branco. E o na ele falou fa. Acho que mais fácil eu fazer em um e sair copiando,  
**Eduardo Maçan:** Да.  
**Ronaldo Dias:** né? Mais fácil que ficar sofrendo. Pera aí. F5. F5. F5. Tá aqui  
**Eduardo Maçan:** О.  
**Ronaldo Dias:** e o fundo.  
**Eduardo Maçan:** O fundo é claro.  
**Ronaldo Dias:** Nossa, é isso mesmo. É isso mesmo. Ah, não,  
**Eduardo Maçan:** É,  
**Ronaldo Dias:** é o contrário.  
**Eduardo Maçan:** o fundo é claro. Texto  
**Ronaldo Dias:** Textos fundo, é claro. É,  
**Eduardo Maçan:** é  
**Ronaldo Dias:** eu tô invertendo. Esse é o fafá. É o F55.  
**Eduardo Maçan:** que quase não quase não vai dar a diferença,  
**Ronaldo Dias:** E o texto é esse.  
**Eduardo Maçan:** cara. Mas enfim.  
**Ronaldo Dias:** É  
**Eduardo Maçan:** Como é que você faz para aplicar eh as cores em selecionar vários e aplicar assim? Ou você tá só dando Ah,  
**Ronaldo Dias:** o contr C, contra V.  
**Eduardo Maçan:** tá.  
   
 

### 01:48:15

   
**Eduardo Maçan:** Não, porque eu também vivo brigando com aquela ferramenta do do pincel, sabe?  
**Ronaldo Dias:** Ah, eu não sempre me perco nela. Eu admiro quem consegue usar. Infelizmente para mim não funciona tão bem. E aí tem o na agora vou fazer certo. Pera aí. 9C 9C é o fundo no texto. Texto. Aí eu fazer certo. Tô fazendo errado de novo. E o fafou. Tã.  
**Eduardo Maçan:** F.  
**Ronaldo Dias:** E aqui, opa, ah, aqui tá com com regra,  
**Eduardo Maçan:** Regra,  
**Ronaldo Dias:** mas assim ele vai trocando. Se for um por um, ele troca. Pronto.  
**Eduardo Maçan:** é só ajustar a legenda,  
**Ronaldo Dias:** E aí  
**Eduardo Maçan:** né?  
**Ronaldo Dias:** é ué, curtiu não. Ah, tá com regra. Ele copiou a regra, mas acho que é esse  
**Eduardo Maçan:** É, mas acho que  
**Ronaldo Dias:** aqui.  
**Eduardo Maçan:** é pode não precisa ser só a cor, não. Pode colocar o textinho inteiro e eu coloco um é se dá um contrtrol  
**Ronaldo Dias:** Pode ser.  
**Eduardo Maçan:** C, conttrol V normal mesmo. Aí no texto na frente a gente coloca uma explicaçãozinha do tipo completo.  
   
 

### 01:50:35

   
**Eduardo Maçan:** é eh pronto ou precisando de adaptações mínimas, porque a gente atualizações mínimas de versão. Eh, parcial, né? Vou dar uma explicaçãozinha. Qual que foi o no final das contas do nosso racional completo? Não tem muita. Ah, bom, a gente falou,  
**Ronaldo Dias:** Eh É,  
**Eduardo Maçan:** ele é completo ou tem uma atualização mínima de versão?  
**Ronaldo Dias:** pequena, né?  
**Eduardo Maçan:** É parcial.  
**Ronaldo Dias:** Algum ajuste pequeno parcial. É porque de fato a gente tem um desenvolvimento, ele tá, ele é aplicado, mas ele tem um desenvolvimento significativo ali ainda ser  
**Eduardo Maçan:** Tá.  
**Ronaldo Dias:** feito.  
**Eduardo Maçan:** Deixa eu, deixa eu entrar nessa. Vamos lá.  
**Ronaldo Dias:** Mas eu só preciso resgatar minha esposa que ela acabou de gritar que acabou o gás.  
**Eduardo Maçan:** Resgata, resgata que eu termino. Não, resgata que eu termino aqui. Valeu. Daqui a pouquinho também. Tranquilo. Daqui vou terminar também. Daqui a pouco eu vou almoçar para poder eh participar do começo do PI Plan e depois sair levar meu pai lá. Muito obrigado, cara. Ah. Ah. Ah. Так. Ah. M. Ah. Quando eu terminar, eu vou M. Ah. M. Ah.  
   
 

### A transcrição foi encerrada após 02:03:49

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr