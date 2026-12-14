# ð Observações  

 9 de abr. de 2026

## \[Orchestrator/Arq. AE/HE\] Daily

Convidados [Core Components - Arquitetura Auto/Home & Implantação - Devs](mailto:arquitetura-auto-he-devs@creditas.com) [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br)

Anexos [\[Orchestrator/Arq. AE/HE\] Daily](https://www.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjA0MTBUMTMwMDAwWiByZW5hbi5zYW50b3MyQGNyZWRpdGFzLmNvbQ) [\[Orchestrator/Arq. AE/HE\] Daily - 2026/04/09 17:07 GMT-03:00 - Recording 2](https://drive.google.com/file/d/1C0p3WXajoIquuPWGm8nBFHmRiAfqmiMM/view?usp=drive_web) [\[Orchestrator/Arq. AE/HE\] Daily - 2026/04/09 17:07 GMT-03:00 - Recording](https://drive.google.com/file/d/1cbCt9pFdA2NhnH6lMzzVBljLwgr9oz8N/view?usp=drive_web) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit) 

Registros da reunião [Gravação](https://drive.google.com/file/d/1cbCt9pFdA2NhnH6lMzzVBljLwgr9oz8N/view?usp=drive_web) [Gravando 2](https://drive.google.com/file/d/1C0p3WXajoIquuPWGm8nBFHmRiAfqmiMM/view?usp=drive_web) 

  

### Resumo

Configuração inicial de dados via ferramenta geradora encontrou problemas de sessão, levando a um teste de CPF que revelou uma falha de redirecionamento no frontend para a tela de escolha de proposta.  
  
**Configuração Inicial de Dados**  
A equipe encontrou problemas de sessão “bagunçada” ao usar a ferramenta de geração de dados, decidindo limpar o local storage e tentar ajustar a URL para acessar o dashboard. Eles resolveram o problema de cache e configuraram o ambiente para os testes necessários.  
  
**Geração e Teste de CPF**  
Um CPF foi gerado para simular um cliente acima de 50 anos com um carro e sem dívidas para facilitar o processo de Aprovação de Empréstimo com Garantia de Veículo (Alap). A busca do status do Alap com o novo CPF resultou em proposal choice, indicando sucesso na geração de dados.  
  
**Falha de Redirecionamento Front-end**  
Embora o backend tenha concluído as aprovações com sucesso, foi identificada uma falha no redirecionamento do front-end para a tela de proposal choice. O problema foi diagnosticado como o BFF que não estava reconhecendo proposal choice como o step atual, e assistência foi solicitada para corrigir o erro.

### Detalhes

  - **Geração de Dados e Configuração Inicial**: Marcelo Rodrigues (Marcelinho) e Ronaldo Dias tentaram utilizar uma ferramenta de geração de dados, mas encontraram problemas com a sessão logada, que estava "bagunçada". Eles discutiram a necessidade de limpar o \*local storage\* ou \*cookie\* e consideraram abrir uma janela anônima para resolver o problema de \*cache\* ou dados de sessão. Eles optaram por tentar apagar o restante da URL, exceto "/app.Creditas," para serem redirecionados ao \*dashboard\* e fazer \*logout\*.
  - **Execução do Teste de Geração de CPF**: Após a configuração, eles prosseguiram com a geração de um CPF para simular um cliente com mais de 50 anos e que possuísse um carro e não tivesse dívidas, o que visava facilitar o processo. Ronaldo Dias sugeriu que o CPF gerado fosse usado para buscar o \*status\* do \*Alap\* (Aprovação de Empréstimo com Garantia de Veículo).
  - **Análise do Comportamento da Ferramenta de Simulação**: Ao buscar o \*status\* do \*Alap\* com o CPF gerado, o processo resultou em \*proposal choice\*. Marcelo Rodrigues (Marcelinho) observou que, embora o processo de \*backend\* (o "fet" e as aprovações) tivesse sido concluído com sucesso, o sistema não estava redirecionando corretamente para a próxima etapa.
  - **Identificação da Falha de Redirecionamento**: A aprovação do processo estava funcionando ("Ele já provou tudo"), mas o erro parecia estar no \*redirect\* do \*front-end\* para a tela de \*proposal choice\*. Marcelo Rodrigues (Marcelinho) levantou a hipótese de que o \*BFF\* (Backend for Frontend) não estava reconhecendo que o \*proposal choice\* era o \*step\* atual, e eles planejaram pedir ajuda ao Mateus para resolver o problema do \*redirect\*.

### Próximas etapas sugeridas

  - \[Ronaldo Dias\] Solicitar Ajuda: Pedir ajuda para Mateus sobre erro. Verificar falha de redirecionamento para proposal choice na aplicação.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=F9AYRKIuTEisQkdyGROpDxIWOAIIigIgABgFCA&detailid=standa