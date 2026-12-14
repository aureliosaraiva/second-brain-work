# ð Observações  

 abr. 14, 2026

## Novo AE - crédito

convidado [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Francisco Tega (Tega)](mailto:francisco.tega@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Gustavo De Paschoa Nolasco De Castro](mailto:gustavo.castro@creditas.com) [Marcelo Lucio Onofre Nogueira](mailto:marcelo.nogueira@creditas.com) [Fernando Guimaraes De Andrade Ferreira Dos Santos](mailto:fernando.ferreira@creditas.com) [Miriam Komatsu](mailto:miriam.komatsu@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com) [Vitor Ribeiro](mailto:vitor.ribeiro@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Flávio Costa Schechter](mailto:flavio.costa@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) <cintia.soares@creditas.com> [Bruna Iosimura](mailto:bruna.iosimura@creditas.com.br) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Silvio Luiz Gualberto Junior](mailto:silvio.gualberto@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Andre Sanches Baliulevicius](mailto:andre.sanches@creditas.com) [Raquel Freitas](mailto:raquel.freitas@creditas.com) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Lilian Celeguim](mailto:lilian.celeguim@creditas.com) [Caio Quini](mailto:caio.quini@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [~~Gabriela Marques~~](mailto:gabriela.marques1@creditas.com) [~~Luccas Speranzini~~](mailto:luccas.speranzini@creditas.com)

Anexos [Novo AE - crédito](https://calendar.google.com/calendar/event?eid=MWlpZnRndGc3bGRjdWVuc25nMTU1YnFiYmJfMjAyNjA0MTRUMTgwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - Novo AE - crédito](https://docs.google.com/document/d/1vCi3V2Tzf-SRXKClWUslkktJaCF701BuzItfxSMsGlg/edit)

  
  

### Resumo

Discussão inicial focada em taxas e competição via C6, seguida pela verificação do status da primeira entrega e, principalmente, problemas com drivers da TransUnion, e debates sobre a validação de limitadores de renda na tela de oferta.  
  
**Pressão de Taxas e Competição**  
Foi discutida a pressão sobre as taxas devido à concorrência, citando o C6 com taxa zero, e a dificuldade de aumentar taxas devido a limitações de mercado e legislação. O teste integrado foi realizado, mas com um problema no driver de 'Renditas' e falhas de permissão nos drivers de 'Colaterals' e 'Pricing', impedindo a entrega no prazo.  
  
**Drivers e Impasse da TransUnion**  
Problemas críticos foram identificados em 3 drivers, incluindo uma URL incorreta e falhas de permissão, exigindo ajustes internos que levariam 3 dias, mas poderiam ser acelerados. A principal preocupação reside na ausência de um prazo claro da TransUnion para resolver os problemas de configuração de URL e permissões necessárias para o avanço.  
  
**Validação de Limitadores de Renda**  
Debate sobre o endpoint 'Simple Result' que não valida limitadores de renda, permitindo a exibição de parcelas que excedem o CR do cliente. Foi decidido que a equipe seguirá com a premissa de limitador baseado no valor total financiado, enquanto a validação de CR continuará caindo na mesa de crédito para avaliação manual.

  
  

### Próximas etapas

  - \[O grupo\] Configurar Rota: Configurar rota pública interna adicional para Transunion. Expor rota conforme requisito para driver Pricing.
  - \[O grupo\] Atualizar URL: Criar nova URL para o driver Renditas. Compartilhar nova URL com Transunion para ajustes e testes.
  - \[Gustavo De Paschoa Nolasco De Castro\] Confirmar Fluxo: Confirmar aprovações automáticas perfil ouro para alto comprometimento de renda. Verificar validação do processo de formalização atual.
  - \[Gustavo De Paschoa Nolasco De Castro\] Buscar Exemplo: Procurar exemplo de teste retornando apenas 60x. Validar cenário com Marcelo Lucio Onofre Nogueira.
  - \[Gustavo De Paschoa Nolasco De Castro\] Configurar Isenção: Configurar isenção de renda pela manhã seguinte. Condicionar configuração ao funcionamento correto de todos os drivers.

  
  

### Detalhes

  - **Discussão Inicial sobre Pressão e Taxas:**:  Gustavo De Paschoa Nolasco De Castro iniciou a discussão sobre a redução de pressão, mencionando que isso diminuiria tanto a entrada quanto a parcela, e que uma entrada mínima já inclui o valor do "pressionista". Eles observaram problemas com a concorrência, citando o C6 como exemplo de taxa de ataque zero, e questionaram como competir se as taxas tivessem que aumentar.
  - **Verificação de Áudio e Presença:**:  Marcelo Rodrigues (Marcelinho) confirmou que estava ouvindo e que o som estava bom. Gustavo De Paschoa Nolasco De Castro demonstrou surpresa com a ausência de Marcelo Rodrigues (Marcelinho) no local e descobriram que eles iriam visitar apenas a cada três meses, pois residem no Piauí.
  - **Limitações de Taxa e Legislação:**:  Gustavo De Paschoa Nolasco De Castro mencionou que a definição de taxas é opcional, mas existem limitações de concorrência e legislação; por exemplo, para cartões, a taxa não pode ser superior à taxa máxima.
  - **Status da Primeira Entrega e Teste Integrado:**:  O teste integrado foi realizado, com poucas alterações necessárias, e a equipe estaria pronta para subir amanhã de manhã. No entanto, um problema foi identificado em um dos \*drivers\*, relacionado a uma URL incorreta e a questões de permissão, o que impediria o cumprimento do prazo inicial.
  - **Pendências da TransUnion e Esforços de Resolução:**:  Foi relatado que a URL passada para um dos \*drivers\* não era a correta e havia outros dois problemas relacionados a permissões. Embora o Eduardo tenha sugerido que a solução seria simples, a equipe precisaria de mais tempo, cerca de três dias, para realizar os ajustes internos, mas poderiam acelerar a entrega para o final do dia seguinte.
  - **Alternativas e Preocupações com Prazos:**:  Gustavo De Paschoa Nolasco De Castro questionou se o envio dos \*inputs\* (entradas) faria diferença no prazo, concluindo que isso não alteraria significativamente o cronograma, pois as regras e definições já estão construídas. A preocupação principal é a ausência de um prazo claro por parte da TransUnion para a resolução dos problemas.
  - **Problemas Específicos do Driver: URL e Permissão:**:  Foram identificados três problemas nos \*drivers\*: um de URL no \*driver\* de "Renditas" e dois problemas de permissão nos \*drivers\* de "Colaterals" e "Pricing". A questão da URL exige uma configuração interna adicional para expor uma rota pública para a TransUnion.
  - **Impacto e Próximos Passos para Drivers:**:  O impedimento da URL se aplica ao \*driver\* de "Renditas", enquanto os outros problemas estão relacionados a permissões. A equipe interna pode testar a política diretamente, mas isso envolveria retrabalho se esperassem pelos \*drivers\*. Eles concordaram que o retrabalho seria desnecessário e iriam aguardar a resolução dos \*drivers\*.
  - **Status dos Drivers de "Renditas," "Colaterals," e "Pricing":**:  O \*driver\* "Bin" já está funcionando corretamente. O problema da URL no \*driver\* "Renditas" requer a criação de uma nova URL, que o Zagueto já possui e que precisa ser alterada no lado da TransUnion. Os outros problemas se concentram nos \*drivers\* de "Colaterals" e "Pricing".
  - **Função dos Drivers de "Colaterals" e "Pricing":**:  O \*driver\* de "Colaterals" é um novo \*driver\* para o produto de cartão, focado na parte de gravação. O \*driver\* de "Pricing" é necessário na política de análise para calcular a parcela, o que será cruzado com a renda do cliente para definir a parcela máxima.
  - **Desafio na Integração do Cálculo de Parcela:**:  Gustavo De Paschoa Nolasco De Castro explicou que o cálculo de parcela é crucial para a análise de crédito, pois a informação da parcela não é fornecida pelo novo \*driver\* de \*low\*. Eles debateram sobre a necessidade de bater no \*pricing\* para obter esse cálculo, comparando com a forma como isso é feito em outros produtos.
  - **Discussão sobre o Endpoint Simple Result e Limitadores:**:  Eles discutiram o \*endpoint\* "Simple Result" usado na tela de oferta, que, segundo informações, não aceita limitadores. A preocupação é que, mesmo com um limitador de parcela máxima definido, o sistema pode ignorá-lo e oferecer uma opção fora do limite, como 60 vezes.
  - **Preocupação com Exceder Limitadores de Renda:**:  Marcelo Rodrigues (Marcelinho) expressou preocupação com a possibilidade de o cliente selecionar uma opção que comprometa excessivamente a renda, pois o "Simple Result" não valida os limitadores. Marcelo Lucio Onofre Nogueira concordou que prosseguir com um cliente que estoura o limitador pode gerar custos adicionais em políticas de crédito mais refinadas.
  - **Cenário Atual de Análise de Crédito e Renda Informal:**:  Gustavo De Paschoa Nolasco De Castro explicou que a justificativa para a falta de trava é que o sistema permite que a proposta caia na mesa para que o cliente comprove uma renda maior. Atualmente, o sistema aceita até 20% de divergência na renda informal e até 25% na formal.
  - **Problema de Exibição de Opções Fora do Limite:**:  O principal problema é que a calculadora pode continuar exibindo opções de parcela que o cliente não pode pagar, mesmo que o time já saiba que ele não deve contratar essa opção, devido à falta de validação do Comprometimento de Renda (CR) na tela. Essa situação poderia levar o cliente a selecionar uma oferta inválida.
  - **Necessidade de Validação Automática na Esteira:**:  Eles debateram a necessidade de uma validação automática na esteira, possivelmente uma segunda validação, para evitar que o cliente avance com uma oferta que exceda seu limite de renda. O cenário atual permite que o caso caia na mesa de crédito para avaliação.
  - **Comportamento do MDO versus Simple Result:**:  Marcelo Rodrigues (Marcelinho) observou que o MDO (Sistema de Formalização) tem regras fixas e usa um \*endpoint\* individualizado, o que faz com que as ofertas fora do limite fiquem vermelhas. Foi confirmado que os \*endpoints\* "Assertive," "Adjuster," e "Max" se baseiam nos limitadores, ao contrário do "Simple Result".
  - **Confirmação sobre a Aplicação de Limitadores no Motor:**:  Marcelo Lucio Onofre Nogueira confirmou que o \*Pricing\* usa os limitadores se eles retornarem do motor, e essa premissa é agnóstica ao produto. No entanto, o "Simple Result" e o "Interest Rate" não validam, mas retornam um detalhe sobre o risco.
  - **Dúvida sobre o Tipo de Valor para o Limitador:**:  Gustavo De Paschoa Nolasco De Castro levantou uma dúvida crucial sobre se o limitador se baseia no valor total financiado (incluindo IOF, custos, e encargos) ou no valor líquido/solicitado pelo cliente, pois isso gera uma diferença significativa. Atualmente, o \*Pricing\* considera o valor total, incluindo encargos.
  - **Recomendação para Seguir com o Modelo Atual e Melhorias Futuras:**:  A equipe concordou em seguir com a premissa atual (limitador considerando valor total financiado) para manter a segurança do processo, mas reconheceu a oportunidade de melhoria para flexibilizar isso no futuro.
  - **Preocupação com Falta de Filtro na Tela de Ofertas:**:  Marcelo Rodrigues (Marcelinho) reiterou a preocupação de que o "Simple Result" não filtra as parcelas inválidas, mesmo sabendo que o cliente não pode contratá-las, o que exige um "goleiro" no fluxo, como uma política de contrato, para descartar o \*lead\* se uma opção inválida for selecionada.
  - **Próximos Passos: Foco na Liberação dos Drivers e Teste em Produção:**:  O foco principal deve ser a liberação dos \*drivers\*, pois a falta de filtro na tela de ofertas já ocorre no fluxo atual. A equipe concordou em esperar pela TransUnion até amanhã de manhã, e se tudo estivesse resolvido, eles fariam um teste em produção à tarde.
  - **Discussão sobre Opções de Contingência e Gravação de Dados:**:  Em caso de o \*driver\* de "Pricing" não funcionar, a equipe discutiu a possibilidade de gravar o valor da parcela no \*Low Application\* (LAP), mas concluíram que o input manual seria a única opção de contingência viável, pois a criação de um novo campo no LAP exige mapeamento pela TransUnion.
  - **Risco de Teste em Produção (PR) e Histórico de Eventos:**:  Eles discutiram os riscos de testar um \*lead\* em produção, lembrando de incidentes anteriores, como o teste de carência, que gerou problemas operacionais em 5 minutos. O consenso é que o teste em produção deve ser feito de forma controlada, pois, embora o \*lead\* não vá para a operação (MDO), ainda há riscos de auditoria.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=b36n4a4h8t1_fBQ6i8FEDxIWOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis