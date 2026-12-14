# **ð Observações**  

 nov. 9, 2026

## **\[Orchestration\] Refinamento Técnico**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari](mailto:mariana.sampaio@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Luiz Morais](mailto:luiz.morais@creditas.com) [~~Mateus Alcova~~](mailto:mateus.alcova@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Erika Miwa Takahama~~](mailto:erika.takahama@creditas.com) [~~Naionara Ramos De Maceda~~](mailto:naionara.maceda@creditas.com)

Anexos [\[Orchestration\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=ZzA4dTdpb3Y2dWU5NWJpZTZzM29idWRkMGRfMjAyNjExMDlUMTgwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1ziu2JFmptlURHSWqu5feea5wBdRETnPmwo7GRhfOYS0/edit?usp=drive_web&tab=t.byhojv3takyq) 

  
  

### **Resumo**

Avaliação de migração e sobrecarga de trabalho com foco em testes  
  
**Migração e constraint**  
Alteração de constraint avaliada como rápida. Simulação em stage sugerida.  
  
**Sobrecarga e encerramento**  
Volume alto de revisões motivou pular refinamento. Reunião encerrada antecipadamente.

  
  

### **Detalhes**

**Avaliação de Constraint e Migração do Banco de Dados**: Vinicius Rodrigues e Marcelo Rodrigues (Marcelinho) discutiram o receio da equipe em relação ao impacto de subir alterações para a migração. Foi avaliado que a operação tratava-se de uma alteração de constraint, sendo rápida por não alterar o tamanho de dados já gravados, ao contrário de uma operação de redução que exigiria a validação item por item. Vinicius Rodrigues sugeriu simular as mudanças em ambiente de stage para verificar o plano de execução do banco de dados para a nova constraint. Durante a conversa, Marcelo Rodrigues (Marcelinho) apontou um salto de erros na aplicação e na fila DLQ, momento em que Vinicius Rodrigues informou ter realizado um redrive para verificar o comportamento de outros casos.

-----

**Sobrecarga de Trabalho e Encerramento da Reunião**: Devido ao grande volume de assuntos paralelos, dúvidas sobre fontes e ao alto volume de revisões de repositórios relatado por Luiz Morais, Marcelo Rodrigues (Marcelinho) propôs pular o refinamento da pauta para que a equipe pudesse concentrar os esforços nos testes e demandas já em andamento. A sugestão de focar nas tarefas atuais foi apoiada por Vinicius Rodrigues, e, com o consenso das pessoas participantes, a reunião foi encerrada antecipadamente.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=1kWt-W-aE1rXfuqfLMz0DxISOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 9, 2026

## **\[Orchestration\] Refinamento Técnico - Transcrição**

### **00:03:34**

  

**Luiz Morais:** Opa, Vinho, boa tarde.

**Vinicius Rodrigues:** Op.

**Luiz Morais:** Beleza.

**Vinicius Rodrigues:** Tudo bem por aí?

**Luiz Morais:** Beleza.

**Marcelo Rodrigues (Marcelinho):** pessoal.

**Luiz Morais:** Opa.

**Vinicius Rodrigues:** Boa tarde, Aquela ideia que tu deu lá, uma celinration condicional, acho que é aplicável, funciona.

**Marcelo Rodrigues (Marcelinho):** Ah,

**Vinicius Rodrigues:** Eh,

**Marcelo Rodrigues (Marcelinho):** boa.

**Vinicius Rodrigues:** é, acho que vai funcionar.

**Marcelo Rodrigues (Marcelinho):** Vai ser mais fácil, né?

**Vinicius Rodrigues:** É,

**Marcelo Rodrigues (Marcelinho):** Aí, é, eu não entendi porque o pessoal subiu lá, né? Acho que tava com receio da da de impactar, né? Subir pro migration.

**Vinicius Rodrigues:** né? É, eu acho que teria o mesmo efeito, né? Se para para pensar.

**Marcelo Rodrigues (Marcelinho):** É porque,

**Vinicius Rodrigues:** É.

**Marcelo Rodrigues (Marcelinho):** é porque assim, algumas operações são realmente muito custosas pro banco,

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** só que essa daí é uma constraint, sabe? Você não tá alterando um dado que precisa aumentar, que nem um dado gravado já tá com esse,

**Vinicius Rodrigues:** Isso,

**Marcelo Rodrigues (Marcelinho):** tá com tamanho maior, né?

**Vinicius Rodrigues:** isso.

**Marcelo Rodrigues (Marcelinho):** Então ele é basicamente a construente que ele altera.

  
  

### **00:05:08**

  

**Marcelo Rodrigues (Marcelinho):** Então ele é super rápido.

**Vinicius Rodrigues:** Exatamente.

**Marcelo Rodrigues (Marcelinho):** Agora, se fosse uma operação de redução, aí é um problema, porque aí você ia ter que validar item a item.

**Vinicius Rodrigues:** Sim, sim. Não, exato. É de fato, acho que uma forma de ver isso era só simular o em stage para ver o plano de o plano que que que o banco executar, né, para poder fazer a a nova constraint. Aí pular da areia para ver que era bem bem tranquilo. Fica de aprendizado aí pros próximos pras próximas mudanças, né?

**Marcelo Rodrigues (Marcelinho):** Exato. Deu um salto de erros, né, no no application proposal.

**Vinicius Rodrigues:** agora.

**Marcelo Rodrigues (Marcelinho):** É, se parou agora.

**Vinicius Rodrigues:** Ah, pera aí que acabei de acabei de executar de fazer o redrive. Hum. Deixa eu ver aqui. Pera aí.

**Marcelo Rodrigues (Marcelinho):** É um salto na DLQ,

**Vinicius Rodrigues:** Peguei isso.

**Marcelo Rodrigues (Marcelinho):** na verdade, né? Aquela, aquela

**Vinicius Rodrigues:** É engraçado que o caso que eu peguei deu bom. Deixa eu ver se outros falharam.

**Marcelo Rodrigues (Marcelinho):** gente tem um tópico para esse daqui. A gente vai falar de qual?

**Vinicius Rodrigues:** Não sei.

**Marcelo Rodrigues (Marcelinho):** Eu tô achando que

**Vinicius Rodrigues:** He.

**Marcelo Rodrigues (Marcelinho):** a gente vai pular esse refinamento, então que a gente vai ter que focar nessas testes que a gente já tá tocando, né?

**Luiz Morais:** Tá tudo né?

**Marcelo Rodrigues (Marcelinho):** É muita coisa. Eu não consegui parar ainda para tocar, para continuar lá. Tem muito assunto paralelo rodando. É muito time fazendo a Sorce, dúvida e tudo. Nossa.

**Luiz Morais:** de review do dos dos repositórios tá grande também.

**Marcelo Rodrigues (Marcelinho):** review. Então tá pesado, né? Muito assunto ao mesmo tempo.

**Vinicius Rodrigues:** Boa. Então vamos dar bypass, né,

**Marcelo Rodrigues (Marcelinho):** Sim, acho que aqui dá para encerrar.

**Vinicius Rodrigues:** pô. Beleza. Então é isso, pessoal. M.

  
  

### **A transcrição foi encerrada após 00:07:34**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr