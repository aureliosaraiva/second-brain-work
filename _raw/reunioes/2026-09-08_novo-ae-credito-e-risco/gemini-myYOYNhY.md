# **ð Observações**  

 set. 8, 2026

## **Novo AE - crédito e risco**

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Francisco Tega (Tega)](mailto:francisco.tega@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Gustavo De Paschoa Nolasco De Castro](mailto:gustavo.castro@creditas.com) [Fernando Guimaraes De Andrade Ferreira Dos Santos](mailto:fernando.ferreira@creditas.com) [Miriam Komatsu](mailto:miriam.komatsu@creditas.com) [Vitor Ribeiro](mailto:vitor.ribeiro@creditas.com.br) [Flávio Costa Schechter](mailto:flavio.costa@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) <cintia.soares@creditas.com> [Bruna Iosimura](mailto:bruna.iosimura@creditas.com.br) [Eduardo Costa](mailto:jose.costa@creditas.com) [Andre Sanches Baliulevicius](mailto:andre.sanches@creditas.com) [Luccas Speranzini](mailto:luccas.speranzini@creditas.com) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Caio Quini](mailto:caio.quini@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Leticia De Alencar](mailto:leticia.alencar@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Felipe Lopes Cuore](mailto:felipe.cuore@creditas.com) [Guilherme Mello Santos](mailto:guilherme.santos@creditas.com) [Dalton Concencio](mailto:dalton.concencio@creditas.com) [Eduardo Mallet](mailto:eduardo.mallet@creditas.com) [Vilka Beckler](mailto:vilka.beckler@creditas.com) [Julia Santos](mailto:julia.santos@creditas.com) [Vinny Albuquerque](mailto:marcos.albuquerque@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~Marcelo Lucio Onofre Nogueira~~](mailto:marcelo.nogueira@creditas.com) [~~Marcelo Rodrigues (Marcelinho)~~](mailto:marcelo.rodrigues@creditas.com) [~~Ronaldo Dias~~](mailto:ronaldo.dias@creditas.com.br) [~~Gustavo Bertolino~~](mailto:gustavo.bertolino@creditas.com) [~~Vinicius Rodrigues~~](mailto:vinicius.souza1@creditas.com) [~~Silvio Luiz Gualberto Junior~~](mailto:silvio.gualberto@creditas.com) [~~Raquel Freitas~~](mailto:raquel.freitas@creditas.com) [~~Lilian Celeguim~~](mailto:lilian.celeguim@creditas.com) [~~Luiz Miguel Marques~~](mailto:luiz.marques@creditas.com) [~~Carolina Panissa~~](mailto:carolina.panissa@creditas.com) [~~Natasha Barros~~](mailto:natasha.barros@creditas.com)

Anexos [Novo AE - crédito e risco](https://calendar.google.com/calendar/event?eid=MWlpZnRndGc3bGRjdWVuc25nMTU1YnFiYmJfMjAyNjA5MDhUMTgwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - Novo AE - crédito](https://docs.google.com/document/d/1vCi3V2Tzf-SRXKClWUslkktJaCF701BuzItfxSMsGlg/edit)

  
  

### **Resumo**

Lançamento do TopUp com contorno técnico e estratégia faseada de rollout.  
  
**Desafio de Precificação e Rollout**  
Implementação de contorno técnico para o Pricing por 15 dias e rollout faseado de 10 por cento e 100 por cento.  
  
**Mitigação de Riscos Regulatórios**  
Baixo volume de contratos de 168 desde 14 de abril valida o risco aceitável para o lançamento.  
  
**Ajustes de Crédito e Funding**  
Criação de novo limitador de crédito incluindo custas para garantir conformidade regulatória.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Desenvolvimento de novo limitador de financiamento com custas** O time deliberou sobre a criação de um novo limitador de crédito considerando o valor total com custas para respeitar o teto de 150 mil, mas a definição técnica e o fluxo de implementação foram postergados para alinhamento offline.

  

## **Alinhada**

  - **Adoção temporária de cálculo de TC para top-up** O time alinhou utilizar provisoriamente o cálculo de TC para cobranças de top-up com CCB mãe, exibindo a nomenclatura de tag na experiência do cliente até que o sistema de pricing esteja totalmente ajustado.
  - **Estratégia de rollout para lançamento de top-up** Ficou acordado liberar o produto de top-up com CCB mãe para 100% da base e iniciar o top-up sem CCB mãe com um rollout inicial de 10% para monitoramento.
  - **Execução manual temporária do dossiê de garantia** O grupo alinhou que o dossiê de avaliação de garantia será processado de forma manual pela formalização enquanto a automação definitiva não estiver concluída.

  
  

### **Próximas etapas**

  - \[Tatiana Nogueira\] Conversar com Nalu: Discutir a tomada de decisão sobre ativar o Topup. Alinhar os próximos passos com Nalu.
  - \[Time de Flávio Costa Schechter\] Revisar filtro duplicidade: Analisar na prática o impacto da mudança de Tarifa de Cadastro para Tag no processo de expurgo de cobranças duplicadas. Garantir que os casos sejam filtrados corretamente.
  - \[Tatiana Nogueira\] Validar contratos: Verificar como garantir a nomenclatura correta de Tag ou Tarifa de Cadastro nos contratos sistemicamente. Validar se a emissão automática está alinhada.
  - \[Rodrigo Silva De Carvalho\] Definir prazo Pricing: Estabelecer uma data concreta para a conclusão das regras de cálculo de Tag no Pricing. Finalizar o cronograma com o time responsável.
  - \[Andre Sanches Baliulevicius\] Pausar estímulos CRM: Coordenar com o CRM e o time de Tega para interromper o estímulo comercial a clientes que estão no novo fluxo de Topup. Evitar comunicações indevidas durante a fase de transição.
  - \[Tatiana Nogueira\] Refinar dossiê: Ajustar com o time o processo de geração e formalização dos dossiês de avaliação de garantia. Refinar a integração das bases de dados para as consultas.
  - \[Guilherme Mello Santos\] Alinhar dossiê: Discutir com Dalton o melhor formato para a formalização dos dossiês de casos aprovados automaticamente. Definir o fluxo de trabalho entre formalização e outras áreas.
  - \[Renan Santos\] Consultar Bruna e Fernando: Consultar Bruna e Fernando para validar a trade-off entre alteração imediata da regra ou manutenção como débito técnico. Avaliar se o risco de erro justifica a correção agora.
  - \[Flávio Costa Schechter\] Desenhar fluxo: Desenhar um fluxo para endereçar os problemas de processamento de propostas e limitadores financeiros.
  - \[Claudão\] Criar base testes: Criar uma base de testes cobrindo todos os cenários para validar o funcionamento do pricing e dos limitadores.
  - \[Eduardo Costa\] Revisar cobranças: Revisar cenários de cobrança para assegurar que todas as taxas estejam mapeadas no cálculo do valor financiado.
  - \[Tatiana Nogueira\] Discutir limitadores: Agendar uma reunião com Tega, Gustavo e Flávio para discutir a implementação de novos limitadores e garantir a cobertura da política de crédito.

  
  

### **Detalhes**

  - **TopUp no Nova Arquitetura - Desafio de Precificação**: Tatiana Nogueira iniciou a reunião abordando o lançamento do produto "TopUp" na nova arquitetura, destacando um problema técnico onde o Pricing ainda não possui a regra de cálculo para diferenciar a cobrança entre "Tag" e "TC" (Taxa de Cadastro) para clientes com ou sem uma CCB (Cédula de Crédito Bancário) "mãe".
  - **Solução Provisória para Cobrança**: Para permitir o avanço do lançamento, Flávio Costa Schechter e Tatiana Nogueira decidiram implementar um contorno técnico pelos próximos 15 dias: o sistema exibirá a nomenclatura "Tag" na experiência do cliente, mas utilizará o cálculo da "TC" proveniente do Pricing. Flávio Costa Schechter assegurou que o processo mensal de revisão de cobranças indevidas já existente será capaz de identificar e devolver valores caso algum erro ocorra durante este período.
  - **Estratégia de Rollout**: Tatiana Nogueira detalhou o plano de lançamento, estipulando que a ativação será de 100% para clientes com CCB "mãe", condição necessária para a elegibilidade do produto, e de 10% para clientes sem CCB "mãe". Esta abordagem faseada visa mitigar riscos enquanto a equipe monitora a performance e a estabilidade do fluxo.
  - **Consistência em Contratos**: Flávio Costa Schechter levantou preocupações sobre a experiência do cliente caso o contrato exiba "Tag" enquanto o sistema operacional utilize "TC" nos bastidores. Tatiana Nogueira confirmou que a equipe validará sistemicamente a emissão dos contratos para garantir que a nomenclatura e o cálculo estejam alinhados, evitando potenciais reclamações de clientes.
  - **Gestão de Evidências (Dossiê)**: Guilherme Mello Santos e Tatiana Nogueira discutiram a criação do "dossiê" para avaliação de garantias, confirmando que, na ausência de automatização imediata, a equipe realizará a formalização de forma manual para assegurar que as evidências sejam armazenadas corretamente. A equipe planeja refinar esse processo, incorporando consultas da Carbigate e dados do cliente, conforme necessário.
  - **Avaliação de Riscos Regulatórios**: Andre Sanches Baliulevicius expressou receios quanto ao risco de reclamações no BACEN decorrentes de possíveis cobranças indevidas. No entanto, a equipe concordou que o cronograma de 15 dias e o baixo volume esperado de casos tornam o risco aceitável, com a possibilidade de suspender campanhas de estímulo ao TopUp caso seja necessário proteger os clientes.
  - **Testes Finais**: Tatiana Nogueira solicitou e coordenou testes finais com a participação de Mazuk para validar a funcionalidade do TopUp na nova arquitetura antes da liberação geral. A equipe aguarda a confirmação desses testes para prosseguir com a implementação, buscando realizar o lançamento ainda na semana corrente.
  - **Volume Histórico e Viabilidade**: Felipe Lopes Cuore informou que, desde 14 de abril, foram registrados 168 contratos, indicando um volume baixo. Com base nessa métrica, Luccas Speranzini e os demais participantes concluíram que o impacto de possíveis inconsistências será mínimo, reforçando a decisão de seguir com o lançamento.
  - **Diferenciação da Nova Arquitetura**: Luccas Speranzini, Guilherme Mello Santos e Tatiana Nogueira compararam a nova arquitetura com a legada, destacando que a nova plataforma automatiza etapas como biometria, confirmação de dados e recebimento via Pix para cerca de 40% dos casos. A equipe ressaltou a importância de monitorar as taxas de conversão desta nova esteira em comparação com a anterior para avaliar o sucesso do projeto.
  - **Consistência da Política de Crédito**: Flávio Costa Schechter sinalizou uma fragilidade importante na "esteira nove", onde algumas decisões de crédito automatizadas estão desviando da política definida, especificamente na diferenciação entre tickets automáticos e manuais. O grupo reconheceu a necessidade de revisar esse fluxo para evitar que operações indevidas sejam aprovadas automaticamente.
  - **Novos Limitadores de Crédito**: Eduardo Costa propôs a criação de um novo tipo de limitador que considere o valor máximo financiado já incluindo todas as custas. A medida visa resolver o problema do limite de 150 mil, garantindo que o sistema respeite os tetos de financiamento sem deixar valor na mesa ou ultrapassar os limites regulatórios.
  - **Alinhamento de Funding e Análise**: Andre Sanches Baliulevicius e Eduardo Costa enfatizaram que, diferentemente do passado, a nova arquitetura não permite o excesso de financiamento acima dos limites de funding. A solução será integrar o novo limitador de custos na etapa de análise de crédito, permitindo que o sistema ajuste as propostas antes da aprovação final para manter a conformidade.
  - **Encerramento e Próximos Passos**: Tatiana Nogueira reforçou o compromisso estabelecido em reuniões anteriores de não expandir a esteira nova até que ela atinja a eficiência da esteira atual. Ficou decidido que a discussão sobre limitadores será aprofundada em uma reunião futura com a participação de Tega, Flávio e Gustavo para garantir que todos os cenários de risco sejam contemplados.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=g83-DcIuf0kAktguE-RtDxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis