# **ð Observações**  

 set. 29, 2026

## **Novo AE - crédito e risco**

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Gustavo De Paschoa Nolasco De Castro](mailto:gustavo.castro@creditas.com) [Fernando Guimaraes De Andrade Ferreira Dos Santos](mailto:fernando.ferreira@creditas.com) [Miriam Komatsu](mailto:miriam.komatsu@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com) [Vitor Ribeiro](mailto:vitor.ribeiro@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Flávio Costa Schechter](mailto:flavio.costa@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) <cintia.soares@creditas.com> [Bruna Iosimura](mailto:bruna.iosimura@creditas.com.br) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Raquel Freitas](mailto:raquel.freitas@creditas.com) [Lilian Celeguim](mailto:lilian.celeguim@creditas.com) [Caio Quini](mailto:caio.quini@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Leticia De Alencar](mailto:leticia.alencar@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Felipe Lopes Cuore](mailto:felipe.cuore@creditas.com) [Guilherme Mello Santos](mailto:guilherme.santos@creditas.com) [Eduardo Mallet](mailto:eduardo.mallet@creditas.com) [Carolina Panissa](mailto:carolina.panissa@creditas.com) [Vilka Beckler](mailto:vilka.beckler@creditas.com) [Julia Santos](mailto:julia.santos@creditas.com) [Natasha Barros](mailto:natasha.barros@creditas.com) [Vinny Albuquerque](mailto:marcos.albuquerque@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Francisco Tega (Tega)~~](mailto:francisco.tega@creditas.com) [~~Marcelo Lucio Onofre Nogueira~~](mailto:marcelo.nogueira@creditas.com) [~~Vinicius Rodrigues~~](mailto:vinicius.souza1@creditas.com) [~~Silvio Luiz Gualberto Junior~~](mailto:silvio.gualberto@creditas.com) [~~Eduardo Costa~~](mailto:jose.costa@creditas.com) [~~Andre Sanches Baliulevicius~~](mailto:andre.sanches@creditas.com) [~~Luccas Speranzini~~](mailto:luccas.speranzini@creditas.com) [~~Leonardo Sciola~~](mailto:leonardo.sciola@creditas.com) [~~Eduardo Maçan~~](mailto:eduardo.macan@creditas.com) [~~Luiz Miguel Marques~~](mailto:luiz.marques@creditas.com) [~~Dalton Concencio~~](mailto:dalton.concencio@creditas.com)

Anexos [Novo AE - crédito e risco](https://calendar.google.com/calendar/event?eid=MWlpZnRndGc3bGRjdWVuc25nMTU1YnFiYmJfMjAyNjA5MjlUMTgwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - Novo AE - crédito](https://docs.google.com/document/d/1vCi3V2Tzf-SRXKClWUslkktJaCF701BuzItfxSMsGlg/edit)

  
  

### **Resumo**

Revisão de políticas de crédito e arquitetura de sistemas para otimização de fluxos de top-up.  
  
**Ajuste na Política de Crédito**  
Correção do limitador min ticket na política de crédito para restabelecer o valor mínimo para 5000.  
  
**Arquitetura e Análise Manual**  
Avaliação das opções técnicas para viabilizar a análise manual de crédito no portal de operações.  
  
**Priorização do Quarto Trimestre**  
Foco na equalização das esteiras de atendimento e desenvolvimento de estrutura de descarte robusta.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Definição técnica da análise manual de Grey Zone** A escolha entre as opções arquiteturais (Opção A, Opção B ou modelo híbrido) para a implementação da análise manual de crédito no portal de operações foi adiada para um desenho técnico detalhado.
  - **Diretrizes de priorização e foco para o Q4** A definição do foco do Q4 na equalização das esteiras e na priorização do tratamento de Grezonia, com cronograma dependente da conversão da nova arquitetura e com proposta final pendente de fechamento em agenda subsequente.

  

## **Alinhada**

  - **Ajuste do valor mínimo da política de crédito** A equipe alinhou ajustar o limitador de ticket mínimo da política de crédito para 5.000 na nova esteira.
  - **Restrição do fluxo de top-up a CCB mãe** Os participantes confirmaram que o fluxo de top-up na nova arquitetura funcionará exclusivamente com CCB mãe, excluindo o uso de aditivos.

  
  

### **Próximas etapas**

  - \[Fernando Guimaraes De Andrade Ferreira Dos Santos\] Ajustar Ticket Mínimo: Corrigir o valor do ticket mínimo na política de crédito para 5000.
  - \[Flávio Costa Schechter\] Compartilhar Requisitos: Compartilhar o material bruto contendo os requisitos para a análise de Grey Zone com o time para validação posterior.
  - \[Renan Santos\] Definir Escopo: Formalizar o escopo da funcionalidade de análise manual de crédito no portal de operações e coordenar a implementação com os times de orquestração e estruturação.
  - \[Fernando Guimaraes De Andrade Ferreira Dos Santos\] Avaliar Impacto Motor: Identificar as alterações necessárias nos motores da política para permitir inputs manuais de campos como PEP e limitadores de Grey Zone.
  - \[Renan Santos\] Atualizar artefato: Alterar o documento com as decisões discutidas na reunião de hoje.
  - \[Renan Santos\] Desenhar fluxos: Criar representações visuais para cada cenário de solução abordado.
  - \[Lilian Celeguim\] Cobrar atualização: Acionar G para verificar o andamento do driver de atualização do contrato.
  - \[Lilian Celeguim\] Agendar demonstração: Incluir a equipe na agenda para apresentar registros das telas discutidas.
  - \[Tatiana Nogueira\] Apresentar planejamento: Organizar e expor o cronograma estruturado do roadmap para o quarto trimestre e primeiro trimestre.
  - \[O grupo\] Finalizar proposta: Realizar uma reunião de alinhamento para consolidar e decidir a proposta técnica final.

  
  

### **Detalhes**

  - **Investigação de Lead com Valor Aprovado Abaixo do Mínimo**: Marcelo Rodrigues (Marcelinho) e Renan Santos discutiram um caso em que uma pessoa solicitou 5.000 no site pelo Leform, mas a proposta final apresentou um valor aprovado de 1.304, abaixo do limite mínimo aceitável. Julia Santos explicou que a renda informada era de 3.100 e a renda mínima calculada era de 3.099, estando o valor limitado pelo CR BCEN. Renan Santos apontou que a tela de oferta e o proposal plan não trataram valores menores que 5.000, permitindo que a proposta seguisse com o valor reduzido. O grupo concluiu que a falha ocorreu porque a política retornou um enquadramento abaixo do padrão do produto.
  - **Correção do Limitador Min Ticket na Política de Crédito**: Fernando Guimaraes De Andrade Ferreira Dos Santos, Lilian Celeguim e Renan Santos analisaram a origem do erro no valor mínimo do ticket, identificando que o limitador "min ticket" na nova política de crédito estava configurado incorretamente em 500 em vez de 5.000. Lilian Celeguim confirmou que o valor anterior na política antiga era de 5.000, enquanto Flávio Costa Schechter ponderou sobre os históricos de top-up. A decisão tomada foi que Fernando Guimaraes De Andrade Ferreira Dos Santos realizaria o ajuste imediato na política de crédito para restabelecer o valor mínimo para 5.000.
  - **Necessidade de Estruturação de Portal para Análise de Gray Zone**: Tatiana Nogueira alertou sobre a urgência de criar uma estrutura no portal de operações para o time de crédito analisar casos de Gray Zone, viabilizando o lançamento do top-up na nova esteira à medida que o tráfego escala e atinge 6% de conversão. Flávio Costa Schechter apoiou a necessidade de evitar perdas de originação, ressaltando o impacto de não ter fallbacks em top-up. A decisão foi priorizar o desenvolvimento dessa frente operacional para destravar a originação de top-up sem comprometer os riscos.
  - **Risco Operacional e Histórico de Alçadas na Análise de Crédito**: Flávio Costa Schechter levantou preocupações históricas e de risco operacional ligadas à ausência de travas e alçadas formalizadas em sistemas, citando relatórios públicos da SCD. Lilian Celeguim detalhou que o objetivo ideal de Gray Zone envolve apenas PEP e casos fora de alçada até 100.000, buscando evitar gambiarras passadas. O consenso foi o de equilibrar uma solução de curto prazo para destravar as operações com a necessidade de governança e controles de alçada em médio prazo.
  - **Escopo Inicial e Alternativas Técnicas para Análise Manual**: Renan Santos apresentou o escopo para viabilizar a análise manual de crédito no portal de operações, abrangendo dados de operação (LTV, CR BCEN, CR operação, limites máximo e mínimo), score de risco, relatório da política e cadastro de dívidas para cálculo de comprometimento de renda. Renan Santos destacou que a esteira separará a política de crédito da etapa de proposta, exigindo campos editáveis para que analistas possam sobrescrever limitadores quando necessário.
  - **Avaliação das Opções Técnicas A e B para Persistência e Fontes de Verdade**: Renan Santos detalhou duas opções técnicas para implementar a análise manual: a Opção A, onde os dados são gravados na LAP, tornando-a a nova fonte da verdade com maior custo de implementação, e a Opção B, onde os dados modificados servem como input para rodar a política novamente, mantendo a política como única fonte da verdade com menor custo de engenharia. Vinny Albuquerque e Renan Santos avaliaram que a Opção B apresenta melhor custo-benefício para a engenharia.
  - **Alinhamento sobre Fluxo Exclusivo de CCB Mãe no Top-up**: Felipe Lopes Cuore questionou se a nova arquitetura atenderia a outros públicos ou fluxos de aditivos legados. Tatiana Nogueira e Ronaldo Dias esclareceram que os aditivos na nova arquitetura serão restritos exclusivamente a faturas de cartão não pagas, e que todo o restante do fluxo de top-up funcionará estritamente sob o modelo de CCB mãe. O alinhamento confirmou que nenhum outro tipo de top-up sem CCB mãe será suportado inicialmente.
  - **Aderibilidade da Solução para Outros Produtos e Tratamento de Dívidas**: Flávio Costa Schechter questionou se a Opção B prejudicaria a expansão futura do portal para outros produtos como home equity ou autofinanciamento. Renan Santos e Ronaldo Dias concordaram que, embora os produtos possuam garantias e parâmetros distintos (como carências ou descontos), a estrutura base de LTV e CR permanece idêntica. No entanto, Ronaldo Dias apontou que dívidas condicionadas no home equity exigem detalhamento individual para quitação na liberação, diferindo de dívidas não condicionadas.
  - **Preocupações com Rastreabilidade e Abordagem Híbrida**: Ronaldo Dias e Renan Santos discutiram a importância de manter a rastreabilidade das decisões manuais e simulações, ponderando se a falta de persistência de listas de dívidas na Opção B poderia gerar dificuldades em auditorias futuras. Renan Santos ponderou que, caso a persistência completa seja obrigatória, seria necessário migrar para um modelo híbrido ou adotar a Opção A integralmente. A decisão foi aprofundar a análise técnica em uma agenda dedicada.
  - **Status do Driver de Contrato Anterior e Shadow Mode**: Fernando Guimaraes De Andrade Ferreira Dos Santos questionou o andamento da atualização do driver para obtenção de informações de contrato anterior na LAP. Vinny Albuquerque e Tatiana Nogueira confirmaram que o prazo de cinco dias úteis ainda está em vigor e que Rodrigo está acompanhando o chamado. Fernando Guimaraes De Andrade Ferreira Dos Santos informou que o shadow mode está pronto para subida e que, assim que a variável do driver estiver disponível, a validação de performance será iniciada para posterior publicação.
  - **Cálculo de Pricing via Driver e Próximos Passos de Desenho Técnico**: Marcelo Rodrigues (Marcelinho) e Fernando Guimaraes De Andrade Ferreira Dos Santos abordaram o cálculo de pricing integrado ao crédito por meio de driver, com Lilian Celeguim apontando alinhamentos em andamento com Miriam e G. Renan Santos concluiu que, independentemente de o pricing estar embutido no motor ou tratado externamente, os fluxos de input exigem refinamento. Ficou acordado que Renan Santos atualizará o artefato técnico com as discussões e convocará uma sessão de desenho técnico para definir os cenários viáveis.
  - **Solicitação de Capturas de Tela**: Lilian Celeguim solicitou que Renan Santos incluísse a equipe para registrar capturas de tela com as informações compartilhadas na sessão, com o objetivo de registrar o que é exibido para a mesa.
  - **Cronograma e Metas para a Nova Arquitetura**: Felipe Lopes Cuore questionou a existência de um cronograma fechado com datas para a ativação de perfis e aumento de percentuais, considerando que as melhorias ocorrem na nova arquitetura com foco em aprovação automática e execução de políticas para o planejamento do quarto trimestre e do primeiro trimestre. Tatiana Nogueira esclareceu que não há um cronograma com datas definidas, pois o avanço depende de atingir as metas de desempenho de crédito ("credit window"), sendo que a meta de migrar todo o auto equity para a nova arquitetura até o final do ano só ocorrerá se a originação apresentar bom desempenho.
  - **Priorização de Perfis e Foco do Quarto Trimestre**: Tatiana Nogueira detalhou que a prioridade do perfil de garantidor foi trocada para focar no tratamento de Grezonia, enquanto uma funcionalidade de negócios entre empresas (B2B) e as ofertas de cartão de crédito permanecem desativadas devido a taxas de conversão insatisfatórias. O quarto trimestre será centrado em equalizar as duas esteiras de atendimento, implementar o fluxo de distrato e desenvolver uma estrutura de descarte mais robusta.
  - **Contratos de Parcerias e Próximos Passos**: Felipe Lopes Cuore perguntou sobre o andamento dos contratos para habilitar parcerias de cartão de crédito. Tatiana Nogueira expressou incerteza sobre o status atual, confirmando que o recurso foi mantido desligado, e propôs verificar a situação diretamente com Nalu ou com a pessoa responsável. Por fim, Tatiana Nogueira orientou Renan Santos a redigir uma nova proposta com base nos pontos debatidos, sugerindo uma reunião no dia seguinte para consolidação, e comprometeu-se a apresentar um planejamento mais estruturado em uma próxima agenda.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=5bmSmg-RFLc0vyWIh8WkDxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis