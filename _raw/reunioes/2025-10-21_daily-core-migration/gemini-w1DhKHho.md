# ð Anotações  

 21 de out. de 2025

## \[Daily\] Core Migration

Convidados [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [André Nery](mailto:andre.nery@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Marcelo Rodrigues](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com)

Anexos [\[Daily\] Core Migration](https://www.google.com/calendar/event?eid=YzhxMzhjOWhjY29qaWI5cDZwaGpnYjlrNmdyM2NiOW9jOHFtNGI5ajZjcGo0ZTFwNjFnbWNkOWhja18yMDI1MTAyMVQxMzAwMDBaIHJvbmFsZG8uZGlhc0BjcmVkaXRhcy5jb20uYnI) 

Registros da reunião [Gravação](https://drive.google.com/file/d/191AWHKi097iA7h8iyJ7whrMu9EXdPZu6/view?usp=drive_web) 

  

### Resumo

Vinicius Rodrigues apresentou uma solução para integrar o sistema com a plataforma Presson usando um decorator para o repositório Hanami, utilizando \`method\_missing\` e \`respond\_to\_missing\` para criar um proxy dinâmico, e explicou como lidar com a injeção de dependências em métodos de classe. Marcelo Rodrigues (Marcelinho) e Gustavo Bertolino clarificaram o funcionamento do \`method\_missing\`, e André Nery validou a solução, confirmando a adequação para o contexto do Hanami.

### Detalhes

  - **Integração com Presson via Decorator** Vinicius Rodrigues apresentou a abordagem de integrar o sistema com a plataforma Presson diretamente nas operações de escrita e leitura do repositório Hanami. Eles discutiram as limitações de injetar dependências diretamente na classe Hanami e propuseram a criação de um decorator para o repositório, que encapsularia a orquestração e as dependências. Para evitar a necessidade de reescrever todos os apontamentos para o repositório, o repositório original seria renomeado e a classe Hanami assumiria o papel de decorator, mantendo o mesmo nome.
  - **Funcionamento do Proxy Dinâmico com \`method\_missing\`** Vinicius Rodrigues explicou como a abordagem funciona com o uso dos métodos \`method\_missing\` e \`respond\_to\_missing\` do Ruby, que permitem criar um proxy dinâmico. Quando um método não existe na classe do decorator, a chamada é redirecionada para o \`method\_missing\`, que então delega a chamada para o repositório original encapsulado, verificando se ele responde ao método. Marcelo Rodrigues (Marcelinho) e Gustavo Bertolino clarificaram que essa é uma feature do Ruby que lida com métodos não encontrados, permitindo o tratamento antes que um erro seja levantado.
  - **Lidando com Métodos de Classe e Injeção de Dependências** Vinicius Rodrigues abordou o desafio de injetar dependências em métodos de classe (estáticos) como \`create\`, \`find\` e \`update\`, que não dependem de uma instância para funcionar. A solução implementada envolve a criação de um método de classe que instancia a própria classe do decorator e chama um método de instância correspondente, que por sua vez tem acesso às dependências injetadas. Para testes, Vinicius Rodrigues explicou que é possível passar overrides para os mocks, garantindo a autonomia para definir as injeções sem comprometer o funcionamento em produção, onde o método de classe é chamado com overrides vazios.
  - **Extensibilidade e Limpeza da Solução** Vinicius Rodrigues destacou que a criação de uma classe base para o decorator, que contém a lógica do \`method\_missing\`, torna a solução mais limpa e fácil de estender para outros repositórios. Eles reforçaram que o foco principal foi contornar a necessidade de métodos de instância para acesso a dependências, mesmo quando os métodos são de classe, alcançando o "melhor dos dois mundos". André Nery validou a solução, afirmando que a explicação sobre o uso do \`self\` tirou suas dúvidas e que a abordagem é adequada para o contexto do Hanami.

### Próximas etapas sugeridas

*Não foram encontradas próximas etapas sugeridas para esta reunião.*

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=GlJRlqyJoyLdqtAIuI-jDxIXOAIIigIgABgFCA&detailid=unspecifi