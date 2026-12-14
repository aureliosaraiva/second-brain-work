# **ð Observações**  

 set. 22, 2026

## **Novo AE - crédito e risco**

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Francisco Tega (Tega)](mailto:francisco.tega@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Gustavo De Paschoa Nolasco De Castro](mailto:gustavo.castro@creditas.com) [Fernando Guimaraes De Andrade Ferreira Dos Santos](mailto:fernando.ferreira@creditas.com) [Miriam Komatsu](mailto:miriam.komatsu@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Flávio Costa Schechter](mailto:flavio.costa@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) <cintia.soares@creditas.com> [Bruna Iosimura](mailto:bruna.iosimura@creditas.com.br) [Eduardo Costa](mailto:jose.costa@creditas.com) [Luccas Speranzini](mailto:luccas.speranzini@creditas.com) [Raquel Freitas](mailto:raquel.freitas@creditas.com) [Lilian Celeguim](mailto:lilian.celeguim@creditas.com) [Caio Quini](mailto:caio.quini@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Leticia De Alencar](mailto:leticia.alencar@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Felipe Lopes Cuore](mailto:felipe.cuore@creditas.com) [Eduardo Mallet](mailto:eduardo.mallet@creditas.com) [Carolina Panissa](mailto:carolina.panissa@creditas.com) [Vilka Beckler](mailto:vilka.beckler@creditas.com) [Julia Santos](mailto:julia.santos@creditas.com) [Natasha Barros](mailto:natasha.barros@creditas.com) [Vinny Albuquerque](mailto:marcos.albuquerque@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Marcelo Lucio Onofre Nogueira~~](mailto:marcelo.nogueira@creditas.com) [~~Vitor Ribeiro~~](mailto:vitor.ribeiro@creditas.com.br) [~~Gustavo Bertolino~~](mailto:gustavo.bertolino@creditas.com) [~~Vinicius Rodrigues~~](mailto:vinicius.souza1@creditas.com) [~~Silvio Luiz Gualberto Junior~~](mailto:silvio.gualberto@creditas.com) [~~Andre Sanches Baliulevicius~~](mailto:andre.sanches@creditas.com) [~~Leonardo Sciola~~](mailto:leonardo.sciola@creditas.com) [~~Guilherme Malinski~~](mailto:guilherme.malinski@creditas.com) [~~Luiz Miguel Marques~~](mailto:luiz.marques@creditas.com) [~~Guilherme Mello Santos~~](mailto:guilherme.santos@creditas.com) [~~Dalton Concencio~~](mailto:dalton.concencio@creditas.com)

Anexos [Novo AE - crédito e risco](https://calendar.google.com/calendar/event?eid=MWlpZnRndGc3bGRjdWVuc25nMTU1YnFiYmJfMjAyNjA5MjJUMTgwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - Novo AE - crédito](https://docs.google.com/document/d/1vCi3V2Tzf-SRXKClWUslkktJaCF701BuzItfxSMsGlg/edit)

  
  

### **Resumo**

Reunião abordou métricas de dados e testes de top-up com alçadas de crédito.  
  
**Métricas e dados**  
Volume de leads cresceu exigindo migração para Data Bricks e consolidação via Kafka.  
  
**Testes de top-up**  
Testes revelaram falhas de validação e necessidade de verificação em três pontos cruciais.  
  
**Regras de alçada**  
Necessidade de limitar valores em 150.000 e integrar com pricing para validar limites.

  
  

### **Decisões**

## **Alinhada**

  - **Padrão de aprovação e validação para top-ups** Os contratos de top-up na nova arquitetura adotam aprovação automática condicionados a uma trava sistêmica de verificação de formalização até que o ID da lap anterior seja integrado aos motores.

  
  

### **Próximas etapas**

  - \[Lilian Celeguim, Vilka Beckler, Bruna Iosimura\] Levantamento de métricas: Levantar os dados necessários para o acompanhamento da esteira de crédito, formalização e renda e encaminhá-los ao time de dados antes da reunião da próxima quinta-feira.
  - \[Renan Santos, Tatiana Nogueira\] Priorizar análise manual: Desenvolver a funcionalidade de análise manual de crédito na orquestração para tratar casos que resultam em Greyzone.
  - \[Time de Topup\] Alinhar marcação de crossell: Realizar o alinhamento com a nova estrutura de dados para garantir a marcação correta de leads de venda cruzada na ficha de topup.
  - \[Felipe Lopes Cuore\] Enviar identificador de aplicação: Enviar para o Renan o identificador da aplicação que apresentou erro na documentoscopia para que o time de tecnologia possa analisar o problema.
  - \[Tatiana Nogueira\] Notificar Amarração LEP: Comunicar a equipe sobre a disponibilidade do LEP ID para a conclusão da amarração final.
  - \[Vinny Albuquerque\] Priorizar LEP ID: Verificar com Valéria e Rafa a priorização do foco para o desenvolvimento do LEP ID.
  - \[Fernando Guimaraes De Andrade Ferreira Dos Santos\] Adaptar Motor: Ajustar o motor para decidir entre aprovação automática ou Grayzone conforme a disponibilidade da informação do LEP ID.
  - \[Tatiana Nogueira\] Alinhar Testes: Realizar alinhamento com Gustavo De Paschoa Nolasco De Castro sobre as indefinições observadas nos testes.
  - \[O grupo\] Revisar Regras Aprovação: Mapear as regras consideradas para aprovação automática na nova esteira e confirmar a origem das informações.
  - \[O grupo\] Discutir Arquitetura: Realizar conversa com o time de motores para entender o status geral da nova arquitetura.
  - \[O grupo\] Subir Tag Identificação: Implementar a tag de identificação de corsel no sistema.

  
  

### **Detalhes**

  - **Métricas e Acompanhamento de Dados na Nova Arquitetura**: Vilka Beckler relatou que o volume de leads que chegam à mesa tem crescido bastante, mas o acompanhamento ainda é feito por planilhas manuais preenchidas pelos analistas, gerando trabalho extra e margem de erro. Vilka Beckler solicitou dados e métricas oficiais do portal novo para integrar aos controles e avaliação dos analistas. Tatiana Nogueira confirmou que todas as áreas precisarão de dados, e Ronaldo Dias apontou que atualmente o sistema de decisão assistida gera o evento de criação, mas não registra conclusões, motivos de rejeição ou aprovação em dados analíticos. Marcelo Rodrigues (Marcelinho) e Ronaldo Dias discutiram a migração para o uso de Data Bricks com emissão de eventos via Kafka para consolidação, permitindo que cada área trate os dados conforme suas necessidades. Renan Santos mencionou que já existe uma agenda com o time de dados para criar um produto específico para essa finalidade. Tatiana Nogueira estabeleceu que os times devem fechar suas necessidades de dados para levar uma proposta consolidada na reunião agendada.
  - **Testes e Aprovação Automática de Top-up com CCB Mãe**: Tatiana Nogueira apresentou atualizações sobre os top-ups na nova arquitetura, informando que os casos com CCB mãe ainda não obtiveram leads para testes em produção, exceto por um lead interno que caiu em \*grey zone\* de crédito, levantando o questionamento se seria possível forçar uma aprovação para testar o restante da esteira. Felipe Lopes Cuore e Bruna Iosimura identificaram que testes recentes chegaram até a assinatura (BSP), mas houve divergências na documentoscopia e falhas de validação que permitiram o avanço da política com erro. Bruna Iosimura explicou que, para viabilizar a entrada de top-up na nova arquitetura, foi aplicado um \*bypass\* temporário na documentoscopia, mas o ideal é que a esteira exija a verificação de três pontos cruciais (documentoscopia da lead anterior, e-mail/telefone e residência) para garantir a conformidade antes da emissão do contrato. Fernando Guimaraes De Andrade Ferreira Dos Santos realizou ajustes anteriores nos motores para permitir aprovações automáticas, mas Tatiana Nogueira e Bruna Iosimura alinharam que o sistema precisa evoluir para consultar o ID da lead anterior e tomar decisões automáticas ou direcionar para \*grey zone\* de forma correta.
  - **Regras de Alçada e Limites de Aprovação para Top-up**: Vilka Beckler apontou que a área de crédito não foi consultada sobre as regras de alçada de aprovação automática e renda aplicadas aos top-ups na plataforma nova, gerando casos inesperados de \*grey zone\*. Lilian Celeguim complementou que o time identificou a necessidade de limitar valores (como o teto de 150.000) e aguarda o retorno da área de \*pricing\* para ajustar os limitadores de alçada de aprovação automática via motores. Gustavo De Paschoa Nolasco De Castro sugeriu criar um mecanismo em que o motor se comunique diretamente com a plataforma de \*pricing\* (atuando como um birô) para validar limites, taxas e diretrizes de alçada durante a análise de crédito, reduzindo o tempo de resposta e garantindo maior controle normativo e de \*guard rails\*. Fernando Guimaraes De Andrade Ferreira Dos Santos e Renan Santos discutiram a viabilidade técnica dessa integração com \*pricing\* dentro dos motores para simplificar as etapas futuras na nova arquitetura.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=jDKTiYgWc7QwDSpqVXXGDxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis