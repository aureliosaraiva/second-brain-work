# ð Observações  

 abr. 16, 2026

## \[User Account\] Daily

convidado [User Account Squad](mailto:user-account-squad@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Lucas Souza](mailto:lucas.souza2@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [David Alves Pereira](mailto:david.pereira@creditas.com)

Anexos [\[User Account\] Daily](https://calendar.google.com/calendar/event?eid=b3VxYm5xajkyMTIzaW1xa2t0ZzRsdHJhOWNfMjAyNjA0MTZUMTMzMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ) [Notes - \[User Account\] Daily](https://docs.google.com/document/d/1CKmKn-vhMbC1KEI5zNZjOKisASj-3RWJvwI1_pEA2lc/edit)

  
  

### Resumo

Reunião abordou métodos HTTP, problemas de integração entre Person V1 e V2, e priorização de backlog.  
  
**Ajustes de Método e Integração**  
A equipe decidiu substituir o método Patch por Put na PR de dados adicionais para garantir consistência. Discussões sobre a escrita da Person V1 e V2 destacaram dependências críticas.  
  
**Soluções Técnicas e Pendências**  
Decidiu-se desativar a tela de mudança de e-mail na V1 via variável de ambiente. A equipe concordou em documentar decisões pendentes para priorização eficaz do backlog da V2.  
  
**Foco no Próximo Roadmap**  
O foco será direcionado para a vistoria, mantendo ajustes urgentes sem despriorizar o tema. Tarefas de similaridade de asset e correção de bug no Renavan foram concluídas com sucesso.

  
  

### Próximas etapas

  - \[Rudolfo Borges Oliveira\] Entender Mudança: Falar com Renato sobre mudança de método PATCH para PUT na PR de dados adicionais. Trazer a explicação para a equipe.
  - \[Rudolfo Borges Oliveira\] Ajustar Método: Alterar método de PATCH para PUT na PR de dados adicionais.
  - \[Rudolfo Borges Oliveira\] Compartilhar Decisões V2: Resgatar links de mensagens sobre decisões de testes para o roadmap V2. Compartilhar essas informações com a equipe.
  - \[Lucas Souza\] Verificar Documentação: Perguntar a Ronaldo ou Renan se estão documentando decisões tomadas durante os testes.
  - \[Rudolfo Borges Oliveira\] Implementar Desativação: Criar variável de ambiente no widget para gerar o bundle sem a tela de mudança de e-mail. Subir a alteração para V1.
  - \[O grupo\] Mapear Pendências: Listar todos os ajustes futuros (ATP, dados adicionais, débito técnico) no refinamento da tarde. Definir priorização junto com Lucas e André.
  - \[Rudolfo Borges Oliveira\] Demonstrar PR: Mostrar a David Alves Pereira como foi feita a implementação da PR de desativação da tela de e-mail na V1.
  - \[O grupo\] Alinhar Customização Tela: Alinhar com Acova e Aurélio a possibilidade de parametrizar a tela de mudança de e-mail por BU.

  
  

### Detalhes

  - **Discussão sobre Feedback do Teste e Alteração de Método HTTP**: Rudolfo Borges Oliveira compartilhou um feedback de Renato sobre um teste matinal, mencionando a necessidade de trocar um método \*Patch\* por \*Put\* na \*PR\* de dados adicionais. Eles concordaram que, como o comportamento da \*PR\* envolve pegar o registro completo, alterar uma informação e enviar tudo novamente, ele se assemelha mais ao \*Put\*. Rudolfo Borges Oliveira se comprometeu a realizar a alteração e buscar mais contexto com Renato sobre a decisão.
  - **Solicitação de Envolvimento de Thiago Kido e David Alves Pereira nas Threads**: Rudolfo Borges Oliveira pediu que Thiago Kido e David Alves Pereira fossem adicionados às \*threads\* de discussão, pois eles sairiam em breve e era importante que eles acompanhassem o trabalho. Lucas Souza concordou, reconhecendo que agora eles seriam os pontos de contato para esses assuntos.
  - **Contextualização sobre o Problema de Escrita na Person (V1 vs. V2)**: Rudolfo Borges Oliveira explicou a David Alves Pereira que o problema de escrita na \*Person\* se deve ao \*Lead Form\* escrever na V1, enquanto a autenticação escreve na V2. Isso resulta em uma versão sem dados válidos após a consulta da V1. A solução discutida foi retornar dados validados para que o orquestrador fizesse a escrita correta na \*Person\*.
  - **Discussão sobre Desativação da Mudança de E-mail no Fluxo OTP**: Devido à não devolução de informações validadas pelo OTP, Renato sugeriu desativar a mudança de e-mail no fluxo para garantir que o e-mail validado fosse o mesmo inserido no \*Lead Form\*. Rudolfo Borges Oliveira sugeriu que, embora a desativação fosse uma solução temporária, o ideal seria retornar os dados validados pelo OTP para facilitar a futura reabilitação da funcionalidade pelo orquestrador.
  - **Uso da V1 vs. V2 da Person e Requisitos de Token**: David Alves Pereira perguntou por que a V1 da \*Person\* ainda estava sendo usada, ao que Rudolfo Borges Oliveira respondeu que a V2 exige um \*token\* de cliente que não está disponível no momento do \*Lead Form\*. O uso da V2 só será possível quando a autenticação for implementada no início do processo.
  - **Implicações da Atualização de Dados Adicionais na LAP**: Rudolfo Borges Oliveira confirmou que a atualização de dados adicionais exige a escrita tanto na \*Person\* quanto na \*LAAP\*, um requisito estabelecido por uma decisão anterior que bloqueou o uso direto da \*LAAP\* no fluxo. David Alves Pereira sugeriu que o componente devolvesse o \*Person ID\* e a última versão atualizada da \*Person\* ao \*web hook\*, permitindo que o orquestrador fizesse a vinculação com a \*LAAP\*, uma proposta considerada interessante por Rudolfo Borges Oliveira.
  - **Decisão sobre a Desativação da Tela de Mudança de E-mail para V1**: Foi confirmado que a desativação da tela de mudança de e-mail é uma tarefa para a V1, enquanto o retorno de dados no \*complete\* é para a V2. Rudolfo Borges Oliveira sugeriu uma solução rápida para a V1, implementando uma variável de ambiente no \*widget\* que desativaria o bloco de texto e o botão de alteração, gerando o \*bundle\* sem essa funcionalidade.
  - **Análise da Dependência de Componentes na LAAP**: Lucas Souza questionou se a tela de dados adicionais dependia da \*LAAP\*. Rudolfo Borges Oliveira confirmou que dados adicionais e Pix sempre dependeram da \*LAAP\* para consultar e escrever na \*Person\*, e que só o OTP não depende dela por conta de uma decisão anterior de segurança.
  - **Necessidade de Documentar Decisões e Priorizar o Backlog da V2**: Lucas Souza expressou preocupação com o número crescente de decisões não documentadas nos testes, o que estaria inchando o \*roadmap\* da V2 de forma descontrolada. Eles concordaram em documentar todas as pendências, incluindo os ajustes do ATP e dados adicionais, para que Lucas Souza e André pudessem priorizar junto com eles.
  - **Próximos Passos e Priorização do Tema Vistoria**: Lucas Souza informou que o próximo tema a ser trabalhado é a vistoria e que eles estão em fase de definição de produto para minimizar o retrabalho. Thiago Kido e David Alves Pereira estavam focados em entender a documentação da vistoria existente. Foi acordado que os ajustes urgentes seriam feitos (como a desativação da tela de e-mail), mas o tema vistoria não seria despriorizado.
  - **Ajustes na Funcionalidade de Similaridade e Correção de Bug**: Thiago Kido relatou que duas tarefas foram concluídas, uma relacionada à similaridade de \*asset\* que exigiu muitas atualizações e outra corrigindo um \*bug\* que ele encontrou durante os testes, onde faltava a validação de um \*Renavan\* existente .

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=X1rjbnEWDOrk4lS_nUr6DxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis