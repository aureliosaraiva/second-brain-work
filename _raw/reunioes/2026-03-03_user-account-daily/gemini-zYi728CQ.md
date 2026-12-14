# ð Observações  

 3 de mar. de 2026

## \[User Account\] Daily

Convidados [User Account Squad](mailto:user-account-squad@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Lucas Souza](mailto:lucas.souza2@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [David Alves Pereira](mailto:david.pereira@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[User Account\] Daily](https://www.google.com/calendar/event?eid=b3VxYm5xajkyMTIzaW1xa2t0ZzRsdHJhOWNfMjAyNjAzMDNUMTMzMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ) [Notes - \[User Account\] Daily](https://docs.google.com/document/d/1CKmKn-vhMbC1KEI5zNZjOKisASj-3RWJvwI1_pEA2lc/edit) 

  

### Resumo

Rudolfo Borges Oliveira iniciou a criação de uma estrutura base de layout, sugerida por Mateus e Duda, a ser usada em componentes e no fluxo de recuperação de conta, mas levantou dúvidas sobre as versões desktop e a universalidade do layout. Foram criadas tarefas de OTP por Rudolfo Borges Oliveira, mas a complexidade do fluxo de alteração de *claim*, conforme thread de Aurélio e preocupações de Lucas Souza sobre adicionar complexidade, indicou a necessidade de fechar a experiência do usuário com a equipe antes de criar as tarefas de tela. David Alves Pereira relatou que a migração de 25.000 clientes Lora foi finalizada e 40% da migração consignada foi concluída, e Rudolfo Borges Oliveira e David Alves Pereira consideraram o prazo de finalização do OTP para a próxima semana viável se o fluxo for definido rapidamente e o código existente for aproveitado, com Lucas Souza se comprometendo a ajudar na definição do fluxo.

### Detalhes

  - **Estrutura Base de Layout e Recuperação de Conta**: Rudolfo Borges Oliveira puxou a criação de uma estrutura base de layout para componentes após sugestão de Mateus e Duda, que será utilizada também no fluxo de recuperação de conta. Esta estrutura é necessária para adaptar os componentes para reutilização. Estão pendentes dúvidas sobre o layout em relação à versão desktop, já que o Figma só apresenta a versão mobile, e sobre a necessidade de um layout base universal para todos os componentes, devido a variações como a posição do botão de menu na tela de oferta.
  - **Progresso e Definição de Fluxo de OTP**: Rudolfo Borges Oliveira criou as tarefas relacionadas a OTP, incluindo a geração de clientes, estruturas de BFF e PACJUI, e a geração do microfront. O principal ponto a ser resolvido é o detalhe do fluxo de mudança de "claim", que não está totalmente claro no Figma. A experiência descrita por Aurélio na thread indica a necessidade de uma tela para alterar dados (endereço, telefone, e-mail) antes da verificação, caso a conta não esteja verificada.
  - **Complexidade e Definição da Experiência do Usuário**: O fluxo de alteração de dados e a necessidade de repetição do processo de OTP caso o usuário esteja logado e mude o "claim" foram considerados complexos e inconsistentes com o Figma. Rudolfo Borges Oliveira indicou a necessidade de fechar a experiência com base na thread do Aurélio antes de criar as tarefas de tela, e marcou a equipe para discutir juntos o assunto. Lucas Souza expressou que voltar para a tela de alteração de dados pode adicionar complexidade desnecessária para o usuário.
  - **Progresso da Migração de Clientes**: David Alves Pereira conseguiu finalizar a migração de 25.000 clientes Lora e está progredindo com a migração do consignado, estimando que 40% da migração total foi concluída. A migração atual está correndo melhor do que no dia anterior, quando ocorreram problemas de produção, e a previsão é finalizar a migração de clientes hoje e começar a mudar as "toggles" no Invócio e SGM amanhã, se tudo correr bem. O tempo para aprovação de Aurélio afetou o início dos trabalhos no dia anterior.
  - **Viabilidade do Prazo de Finalização do OTP**: Lucas Souza questionou a viabilidade de finalizar o projeto OTP na próxima semana, conforme prazo de Aurélio. Rudolfo Borges Oliveira e David Alves Pereira consideram o prazo viável se conseguirem fechar a experiência de fluxo (se vai e volta a telas) e aproveitarem o código já existente. A maior parte do trabalho será a adaptação do fluxo, visto que o código de front-end já está em grande parte pronto e pode ser aproveitado. Lucas Souza se comprometeu a entender a thread e ajudar a fechar a definição do fluxo o mais rápido possível.

### Próximas etapas sugeridas

  - Rudolfo Borges Oliveira irá conversar com a Erica depois da daily para fechar o ponto sobre o base layout.
  - Rudolfo Borges Oliveira irá marcar Andre Da Silva Cardoso e Lucas Souza na thread de tradurlio para discutirem o fluxo de mudança de claim no OTP.
  - David Alves Pereira irá focar na mudança das toggles do Invócio e do SGM após finalizar a migração de clientes.
  - Lucas Souza irá entender a thread de tradurlio e ajudar a fechar a experiência de alteração de dados no OTP o máximo até o começo do dia de amanhã.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=PeOcurI4mF3Sdz-jWnIhDxITOAIIigIgABgFCA&detailid=standa