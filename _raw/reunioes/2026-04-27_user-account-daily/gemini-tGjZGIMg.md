# ð Observações  

 abr. 27, 2026

## \[User Account\] Daily

convidado [User Account Squad](mailto:user-account-squad@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Lucas Souza](mailto:lucas.souza2@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [David Alves Pereira](mailto:david.pereira@creditas.com)

Anexos [\[User Account\] Daily](https://calendar.google.com/calendar/event?eid=b3VxYm5xajkyMTIzaW1xa2t0ZzRsdHJhOWNfMjAyNjA0MjdUMTMzMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ) [Notes - \[User Account\] Daily](https://docs.google.com/document/d/1CKmKn-vhMbC1KEI5zNZjOKisASj-3RWJvwI1_pEA2lc/edit)

  
  

### Resumo

Reunião de alinhamento técnico definiu prioridades para spikes de autenticação e validações no cache de veículos.  
  
**Alinhamento do board técnico**  
Equipe priorizou investigações sobre inspection e iframe. Decisão de consolidar requisitos técnicos para aprovação externa via thread foi estabelecida.  
  
**Modificações no cache Alexandria**  
Discussão abordou validações de cache para dados de veículos acima de 1 ano. Alterações foram confirmadas como independentes das entregas da esteira atual.  
  
**Gestão de dependências autenticação**  
Implementação de autenticação será adiada para evitar impacto no lançamento do Auto Equity. Pendências externas foram resolvidas com sucesso.

  
  

### Próximas etapas

  - \[Thiago Kido, David Alves Pereira\] Validar Pontos: Enviar todos os pontos definidos numa thread para Aurélio validar.
  - \[Thiago Kido\] Confirmar Alteração: Perguntar na thread se a alteração de validação de estado é necessária para primeira versão da esteira.
  - \[Lucas Souza\] Mapear Alterações: Buscar e documentar alterações realizadas (como remoção de autenticação e mudança de e-mail) no canal ProdTech.
  - \[Lucas Souza\] Alinhar ATP: Validar com Aurélio via Slack alterações de endpoints e fluxo de chamada no APP para implementação.

  
  

### Detalhes

  - **Assuntos Pessoais e Celebrações**: Andre Da Silva Cardoso e Erika Miwa Takahama iniciaram a reunião cumprimentando um ao outro e mencionando o aniversário da Rafa, com Andre Da Silva Cardoso expressando o desejo de parabenizá-la na reunião de produto. Andre Da Silva Cardoso também compartilhou detalhes sobre a festa de aniversário de sua filha, que teve o tema K-pop Demon Hunters, incluindo a contratação de personagens vivas e a empolgação da criança. Eles conversaram sobre o tema da festa, que envolvia cantoras de K-pop que são caçadoras de demônios e um grupo masculino (boy band) que seriam demônios disfarçados.
  - **Status da Semana e Definições de Trabalho**: Lucas Souza relatou que a semana foi mais "soft" em termos de movimentação, pois a equipe está finalizando as definições antes de iniciar o desenvolvimento, garantindo que todos os detalhes estejam estabelecidos. Andre Da Silva Cardoso concordou que o trabalho tem ficado travado devido a dúvidas e à falta de orientação clara, mas expressou confiança de que isso será resolvido em breve.
  - **Board, Tarefas de Investigação (Spikes) e Alinhamento com o Aurélio**: Thiago Kido descreveu as tarefas no \*board\*, mencionando que eles e David Alves Pereira ficaram responsáveis por investigar as questões de \*inspection\* e \*iframe\*, que eram pontos de interrogação da reunião anterior. Eles concordaram que é crucial consolidar todos os pontos definidos e enviá-los para o Aurélio por meio de um \*thread\* para obter a aprovação antes de desenvolver qualquer coisa.
  - **Modificação na Aplicação de Veículo e Cache do Alexandria**: Thiago Kido trouxe à tona uma discussão no canal de Prodtech sobre uma modificação na aplicação de veículo, referente ao Alexandria e a coleta de dados de enfocar. A mudança se relaciona ao cache: se o dado for mais antigo que um ano, o veículo fará uma nova chamada ao Alexandria para não usar o cache e garantir o estado, especialmente porque a \*esteira\* de outra equipe para se o estado estiver ausente. Eles discutiram a possibilidade de adicionar uma validação para buscar a informação mesmo que esteja no cache, caso o estado esteja faltando.
  - **Dúvidas sobre V0, V1 e Identificadores de Veículos**: Surgiram dúvidas sobre como a transição para a V1 afetaria as consultas e o cache, já que os IDs dos veículos podem ser diferentes na V1, e se a consulta que usa a placa como identificador pode reutilizar dados consultados na V0. Andre Da Silva Cardoso aproveitou a discussão para esclarecer a diferença entre Enfocar e Molicar, confirmando que se confundiu, sendo Molicar relacionado à FIP.
  - **Impacto da Alteração de Estado no Cronograma da Esteira**: Lucas Souza perguntou se a alteração de estado era um \*blocker\* para a primeira versão da \*esteira\*, e Thiago Kido respondeu que, pelo que entendeu, não era. Erika Miwa Takahama acrescentou que os primeiros clientes seriam novos, resultando sempre na primeira consulta, o que minimizaria o problema. Lucas Souza observou que, se a alteração do \*inspection\* e do \*vehicle\* estivessem na mesma estrutura, seria melhor adiar e fazer tudo junto, mas Thiago Kido confirmou que são coisas separadas.
  - **Autenticação, Resposta de Aristóteles e Fluxo de Validação**: Lucas Souza mencionou que Aristóteles havia respondido a David Alves Pereira sobre o ponto do ATP (Autenticação) e que, teoricamente, eles não têm mais dependência externa para a implementação da verificação. Lucas Souza propôs que a equipe finalize o que está trabalhando e depois defina as alterações, validando-as no Slack com Aurélio, e talvez Edu, antes de iniciar o \*spike\*. Andre Da Silva Cardoso se surpreendeu ao saber que Aristóteles era o nome de uma pessoa.
  - **Gerenciamento do Spike de Autenticação e Lançamento do Auto Equity**: David Alves Pereira aconselhou que o início do desenvolvimento do \*spike\* de autenticação fosse adiado até que o lançamento do Auto Equity estivesse bem estabelecido para evitar misturar as coisas ou causar impacto. Lucas Souza mencionou a necessidade de mapear as mudanças que foram feitas antes da saída de Rudolfo, como a remoção da tela de autenticação por telefone e de certas informações, para não perdê-las, e David Alves Pereira lembrou-se de algumas delas.
  - **Reunião de Core Components e Próximos Passos**: Andre Da Silva Cardoso mencionou que a reunião de \*core components\* da semana anterior correu bem e que essa semana não deveria ocorrer, mas Lucas Souza corrigiu, dizendo que achava que ela seria na quinta-feira. Andre Da Silva Cardoso e Lucas Souza concordaram que é uma reunião importante para tirar dúvidas. Andre Da Silva Cardoso encerrou, lembrando a todos que, por ter estado ausente, caso precisem de algo ou queiram discutir, devem procurá-lo no privado.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=4pRtG6yxG-Wsft2lUlHjDxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis