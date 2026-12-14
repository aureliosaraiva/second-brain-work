# **ð Observações**  

 out. 13, 2026

## **Novo AE - crédito e risco**

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Francisco Tega (Tega)](mailto:francisco.tega@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Gustavo De Paschoa Nolasco De Castro](mailto:gustavo.castro@creditas.com) [Fernando Guimaraes De Andrade Ferreira Dos Santos](mailto:fernando.ferreira@creditas.com) [Miriam Komatsu](mailto:miriam.komatsu@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Flávio Costa Schechter](mailto:flavio.costa@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) <cintia.soares@creditas.com> [Bruna Iosimura](mailto:bruna.iosimura@creditas.com.br) [Andre Sanches Baliulevicius](mailto:andre.sanches@creditas.com) [Luccas Speranzini](mailto:luccas.speranzini@creditas.com) [Raquel Freitas](mailto:raquel.freitas@creditas.com) [Lilian Celeguim](mailto:lilian.celeguim@creditas.com) [Caio Quini](mailto:caio.quini@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Leticia De Alencar](mailto:leticia.alencar@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Guilherme Mello Santos](mailto:guilherme.santos@creditas.com) [Dalton Concencio](mailto:dalton.concencio@creditas.com) [Eduardo Mallet](mailto:eduardo.mallet@creditas.com) [Carolina Panissa](mailto:carolina.panissa@creditas.com) [Vilka Beckler](mailto:vilka.beckler@creditas.com) [Vinny Albuquerque](mailto:marcos.albuquerque@creditas.com) [Adrielly Pacheco](mailto:adrielly.silva@creditas.com.br) [~~Tatiana Nogueira~~](mailto:tatiana.nogueira@creditas.com) [~~Marcelo Lucio Onofre Nogueira~~](mailto:marcelo.nogueira@creditas.com) [~~Vitor Ribeiro~~](mailto:vitor.ribeiro@creditas.com.br) [~~Gustavo Bertolino~~](mailto:gustavo.bertolino@creditas.com) [~~Vinicius Rodrigues~~](mailto:vinicius.souza1@creditas.com) [~~Silvio Luiz Gualberto Junior~~](mailto:silvio.gualberto@creditas.com) [~~Eduardo Costa~~](mailto:jose.costa@creditas.com) [~~Leonardo Sciola~~](mailto:leonardo.sciola@creditas.com) [~~Erika Miwa Takahama~~](mailto:erika.takahama@creditas.com) [~~Guilherme Malinski~~](mailto:guilherme.malinski@creditas.com) [~~Luiz Miguel Marques~~](mailto:luiz.marques@creditas.com) [~~Felipe Lopes Cuore~~](mailto:felipe.cuore@creditas.com) [~~Julia Santos~~](mailto:julia.santos@creditas.com) [~~Natasha Barros~~](mailto:natasha.barros@creditas.com)

Anexos [Novo AE - crédito e risco](https://calendar.google.com/calendar/event?eid=MWlpZnRndGc3bGRjdWVuc25nMTU1YnFiYmJfMjAyNjEwMTNUMTgwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - Novo AE - crédito](https://docs.google.com/document/d/1vCi3V2Tzf-SRXKClWUslkktJaCF701BuzItfxSMsGlg/edit)

  
  

### **Resumo**

Desenvolvimento do Prodtec e alinhamento de valores com regras de cross-sell e migração  
  
**Tratamento de Crédito e Limites**  
Desenvolvimento da Grezone de crédito no Prodtec iniciou. Operação comercial usará valor líquido enquanto funding exigirá o valor bruto.  
  
**Regras de Carência e Pricing**  
Negociação de carência permanecerá estritamente sob alçada de crédito. Testes com pricing confirmarão a parametrização do Max Total Value de 150000.  
  
**Política de Cross-sell**  
Conceitos da política de cross-sell foram aprovados e priorização junto a motores ocorrerá em breve.

  
  

### **Decisões**

## **Alinhada**

  - **Valor bruto como teto de funding** Ficou alinhado que o valor bruto (Max Total Value) funcionará como um teto de elegibilidade para o funding, mantendo-se o valor líquido para a operação e o comercial.
  - **Vedação de negociação comercial para carência** Ficou definido que a alteração de carência em auto equity não será uma variável de negociação do comercial, devendo ser tratada como um input de crédito e pricing.
  - **Padronização de regras automáticas de cross-sell** O grupo alinhou os conceitos e a implementação das regras automáticas de cross-sell e clientes quitados para integração direta no motor de crédito.

  
  

### **Próximas etapas**

  - \[Renan Santos\] Validar Limitadores Pricing: Realizar testes técnicos para confirmar se o Pricing retorna corretamente os valores configurados para o novo limitador de valor total. Validar se os problemas anteriores de cálculo persistem com a nova configuração.
  - \[O grupo\] Definir Limitadores Crédito: Decidir entre o uso do valor total ou valor do bilhete como limitador padrão na política de crédito automática. Avaliar a viabilidade técnica de utilizar ambos os limitadores para garantir a integridade da operação.
  - \[Renan Santos\] Alinhar Grezone Crédito: Entrar em contato com a Carol para alinhar o status do tratamento de Grezone de crédito. Coordenar os passos do desenvolvimento que deve iniciar nesta semana.
  - \[Renan Santos\] Ajustar Nomenclatura: Envolver os times necessários para implementar a mudança de nomenclatura na política e no recebimento dos dados.
  - \[Lilian Celeguim, Francisco Tega\] Implementar Crossell: Finalizar as regras de crossell e implementar a extração das informações no motor conforme o desenho da política.
  - \[Francisco Tega\] Compartilhar Mapeamento: Enviar o ticket contendo o mapeamento realizado sobre clientes com entrega amigável ou busca e apreensão.
  - \[Renan Santos\] Padronizar Tags: Apoiar a padronização das tags de marcação na planilha compartilhada para garantir a correta integração na plataforma.
  - \[Luccas Speranzini\] Verificar Migração: Consultar a Tati sobre a data de migração para o Topo e possíveis pendências.

  
  

### **Detalhes**

  - **Tratamento da Grezone de Crédito no Prodtec**: Renan Santos informou que o tratamento da Grezone de crédito está em andamento no Prodtec, com início do desenvolvimento programado para a semana corrente e uma primeira versão para testes prevista para a semana seguinte. Vilka Beckler e Renan Santos orientaram que dúvidas podem ser tiradas com Carol ou Júlia, ressaltando que Júlia encontra-se de férias.
  - **Comparação entre os Limitadores Max Ticket e Max Total Value**: Renan Santos explicou que o limitador Max Ticket baseava-se em valor bruto nas telas antigas do MDA, mas gerava erros de cálculo no pricing, o que motivou a criação do Max Total Value, limitador que engloba custos adicionais e taxas (como a taxa do Detran).
  - **Conflito entre Valor Líquido Operacional e Exigências de Funding**: Flávio Costa Schechter detalhou o problema de que a operação sempre priorizou o valor líquido para melhor compreensão da clientela, enquanto o funding exige o saldo devedor bruto preenchido com todas as custas (incluindo IOF, Detran e TC), exigindo bloqueios na raiz para operações que excedam o teto.
  - **Coexistência de Valores Bruto e Líquido na Operação**: Ficou decidido que a operação comercial e as alçadas continuarão utilizando o valor líquido, enquanto o valor bruto atuará como uma regra de elegibilidade e guardrail final para o funding, conforme alinhado entre Flávio Costa Schechter, Vilka Beckler, Lilian Celeguim, Ronaldo Dias e Renan Santos.
  - **Alertas Visuais para Limites Ultrapassados no Sistema**: Carolina Panissa e Vilka Beckler esclareceram que o sistema de cálculo (Middol) já emite alertas visuais em vermelho nas porcentagens (como limites de LTV) e impede aprovações quando os parâmetros preestabelecidos são ultrapassados, o que foi validado como suficiente pela equipe.
  - **Impacto de Alterações de Vencimento e Carência nos Tetos de Crédito**: Francisco Tega introduziu um problema adicional relacionado a solicitações de alteração de data de vencimento e acúmulo de juros que podem estourar o teto máximo. Renan Santos e Francisco Tega discutiram que a nova arquitetura contemplará variações de carência retornadas pelo motor (testadas em faixas de 30 a 92 dias).
  - **Autonomia sobre Condições de Carência**: Luccas Speranzini pontuou que, diferentemente do Home Equity, no Auto Equity a negociação de carência pelo canal comercial nunca foi praticada e não deve ser flexibilizada, devendo permanecer estritamente sob a alçada de crédito e pricing, o que foi apoiado por Ronaldo Dias e Renan Santos.
  - **Proposta de Ajuste na Nomenclatura de Carência**: Flávio Costa Schechter sugeriu alterar o nome da variável "carência" para "dias para o vencimento", argumentando que o conceito técnico de carência difere de parcelas postecipadas padrão de 30 dias. Luccas Speranzini e Renan Santos concordaram sobre a importância de separar conceitualmente a carência da data do primeiro vencimento.
  - **Validação Técnica do Max Total Value no Pricing**: Renan Santos, Fernando Guimaraes De Andrade Ferreira Dos Santos e Gustavo De Paschoa Nolasco De Castro discutiram a necessidade de realizar testes com o pricing para confirmar se o sistema aceitará e parametrizará corretamente o Max Total Value (estipulado em 150 mil) como output.
  - **Desenho da Política de Cross-sell e Repetição**: Vilka Beckler e Lilian Celeguim apresentaram o escopo da política de cross-sell desenvolvida com a equipe de Francisco Tega, estruturando a diferenciação entre clientes com contratos quitados e ativos, além de padronizar nomenclaturas em planilha compartilhada com Renan Santos.
  - **Tratamento de Exceções de Repetição para Casos Especiais**: Lilian Celeguim apontou que dados sensíveis como entrega amigável ou busca e apreensão não são capturados pelo Service, exigindo a criação de uma lista customizada em parceria com o time de Reneg para mapear esse público, com ticket já aberto por Francisco Tega.
  - **Validação e Prazos para Fechamento da Política**: Lilian Celeguim e Francisco Tega confirmaram que os conceitos da política de cross-sell já foram validados e aprovados com André, restando apenas repassar os dados para Gustavo De Paschoa Nolasco De Castro entre o dia atual e o seguinte para priorização junto a motores.
  - **Padronização de Tags e Outputs na LAP**: Renan Santos detalhou as três etapas de implementação técnica (identificação de cross-sell via dados de service, automação de processos manuais e envio de tags de output para a LAP), alinhando com Gustavo De Paschoa Nolasco De Castro a necessidade de prefixos padronizados para distinguir os produtos.
  - **Status da Migração para Top-up (TopAP)**: Luccas Speranzini questionou o cronograma para a migração de TopAP. Renan Santos esclareceu que o andamento depende de Tati (ausente na reunião) e da conclusão da análise manual, ficando combinado que Luccas Speranzini alinhará o tema diretamente com Tati via Slack.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=HHA_NPAmVnH0cQIOR_xNDxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis