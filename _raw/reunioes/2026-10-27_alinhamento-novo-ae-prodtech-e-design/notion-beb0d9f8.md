Here is the result of "fetch" for the Page with URL https://app.notion.com/p/406ed3be185b81738a37eaabbeb0d9f8 as of 2026-10-27T14:06:59.258Z:
<page url="https://app.notion.com/p/406ed3be185b81738a37eaabbeb0d9f8">
<ancestor-path></ancestor-path>
<properties>
{"title":"Alinhamento Novo AE \\[prodtech e design\\]"}
</properties>
<content>
<p>
### Tarefas

- [ ] Definir quais pessoas têm liberdade de aprovar PRs na Loan Application e alinhar quem são os responsáveis por cada contexto [^https://app.notion.com/p/406ed3be185b8168b363f7b130d290d5#406ed3be185b809daae0cf523f8a5a24]
- [ ] Avaliar separação de pacotes dentro da aplicação para flexibilizar alterações em componentes específicos [^https://app.notion.com/p/406ed3be185b8168b363f7b130d290d5#406ed3be185b80c1a827f1e7ec385c7a]
- [ ] Avaliar migração da dependência do Azure (Zorro) para uma estrutura interna de distribuição de tarefas [^https://app.notion.com/p/406ed3be185b8168b363f7b130d290d5#406ed3be185b80da9792ef84f860941e]
- [ ] Definir fluxo para edição de e-mail de formalização pelo time de formalização (sem envolver OTP/autenticação) [^https://app.notion.com/p/406ed3be185b8168b363f7b130d290d5#406ed3be185b8069bc43de2bebc15747]
- [ ] Replicar estrutura de log de responsáveis (atualmente no Zoho) para a aplicação interna como sub-recurso [^https://app.notion.com/p/406ed3be185b8168b363f7b130d290d5#406ed3be185b801a9d92cc61f02eb24e]

### Progresso

- Discussão sobre governança de PRs na <b>Loan Application</b>: o time está abrindo muitos PRs, mas falta contexto de quem aprova — foi citado o exemplo de aprovação sem contexto [^https://app.notion.com/p/406ed3be185b8168b363f7b130d290d5#406ed3be185b801f8dffc02d53bfeda9]
- Filipe Aielli foi mencionado como alguém que já está dentro do contexto adequado [^https://app.notion.com/p/406ed3be185b8168b363f7b130d290d5#406ed3be185b809daae0cf523f8a5a24]
- Identificado que alterações deveriam fluir por todos os componentes, não ficar concentradas em uma única application [^https://app.notion.com/p/406ed3be185b8168b363f7b130d290d5#406ed3be185b80409446d445d73a3924]
- Hipótese levantada: parte do que está salvo na Loan Application pertenceria a uma camada mais livre (B0), onde há mais liberdade criativa [^https://app.notion.com/p/406ed3be185b8168b363f7b130d290d5#406ed3be185b802c886dc45b2b598614]
- Discussão sobre saída do Azure (referido como "Azul"/"Zorro"): hoje seria técnica e financeiramente viável construir internamente um distribuidor de tarefas [^https://app.notion.com/p/406ed3be185b8168b363f7b130d290d5#406ed3be185b803895eff084705920af][^https://app.notion.com/p/406ed3be185b8168b363f7b130d290d5#406ed3be185b808abcecf27f35c81fa2][^https://app.notion.com/p/406ed3be185b8168b363f7b130d290d5#406ed3be185b80da9792ef84f860941e]
- Tema de e-mail de formalização discutido: separar e-mail de comunicação do e-mail de autenticação; time de formalização poderia editar o e-mail de impressão com marcação de "editado por consultor" [^https://app.notion.com/p/406ed3be185b8168b363f7b130d290d5#406ed3be185b8069bc43de2bebc15747][^https://app.notion.com/p/406ed3be185b8168b363f7b130d290d5#406ed3be185b80fab3bfef023ae639a9]
- Mencionado que o próprio Mobo já possui essa opção de edição [^https://app.notion.com/p/406ed3be185b8168b363f7b130d290d5#406ed3be185b80dbb5a2cff4a746648a]

### Bloqueios

- Falta de clareza sobre o nível de liberdade a ser dado para cada pessoa/time na Loan Application [^https://app.notion.com/p/406ed3be185b8168b363f7b130d290d5#406ed3be185b809daae0cf523f8a5a24]
- Acoplamento excessivo na application dificulta separar responsabilidades por pacote [^https://app.notion.com/p/406ed3be185b8168b363f7b130d290d5#406ed3be185b80c1a827f1e7ec385c7a]
- Decisão sobre saída do Azure em aberto — não há consenso sobre se é o momento certo para agir [^https://app.notion.com/p/406ed3be185b8168b363f7b130d290d5#406ed3be185b80da9792ef84f860941e]
- Amarrar edição de e-mail a OTP aumentaria a complexidade e retiraria o processo do time de formalização [^https://app.notion.com/p/406ed3be185b8168b363f7b130d290d5#406ed3be185b80f395b1ecee20dcccee][^https://app.notion.com/p/406ed3be185b8168b363f7b130d290d5#406ed3be185b80f3860dca36d1eeb1d9]
</p>

<p>
<p />

<p />
</p>

<p>
<p />

É, assim, mais ou menos, eu não acho que tem que ter liberdade assim não, tá? Eu acho que não, tá? Eu acho que algumas pessoas vão estar ali, sabe? muito bem alinhadas com o que a Lone Application tem que estar, sabe? Mas assim, cara, não dá pra, vamos supor, pegar... vou pegar lá... tá aí, lá em home, tá? Cara, vou pegar lá em Lone Application e ela revisando...

e o Kaon aprovou o PEC, faz sentido, zero contexto, então eu acho que temos pessoas aí que deveriam estar aprovando, no caso o time de quem é responsável, e alguns SPECs alinhados com o contexto.

O Filipe Aielli está dentro do contexto, sabe? Mas eu acho que a gente tem que alinhar bem, assim, o que é a liberdade que a gente está dando, sabe? Quem são as pessoas? Não é que eu vou dar a liberdade para o time inteiro.

Não, tranquilo, a gente tem que ver o que a gente... O que que a gente vai fazer, sabe? Não sei, sabe? O ponto é que assim, o amplifiqueiro o pessoal acaba mexendo, mas no final do dia todo mundo tinha que fazer a inerção também em trânsito e tinha que fazer a inerção em outros componentes e mais, sabe? Então, a inerção deveria fluir em todos os componentes, né?

É, e assim, eu acho que ele também tem que levar em consideração que a minha percepção é que o Law Application não deveria evoluir bastante ou assim não, não deveria estar surgindo perto o tempo inteiro no Law Application.

É, cara, não sei, tipo, adquiriu um monte de recursos lá dentro, sabe? O que a gente tá querendo é que ele tá abrindo um monte de PR em uma application aí. Ok, cadastro de Step, entendeu? Ok, nesse pedacinho de Step do Emu poderia deixar o CodeAlder um pouco mais aberto, sabe?

Então a gente tem que entender o que é que a gente tá falando de alterações, sabe? Ou até mesmo separar uns pacotes lá dentro, cara, alteração nesse pacote, solta ele com a component.

Minha hipótese é que eles tenham alguma coisa salva na Lua Application, mas na VZ. Tá? É na B0. Aí, cara, a B0 é só auto-firmulça e é, tipo, liberdade criativa. Faz o que quer lá. Valeu.

Eu acho que a Zoho tem essa informação, mas eu acho que faz sentido a gente replicar isso para um apliqueixo, como um subrecurso. E aí, a cada vez que a gente altera quem é o responsável por ali, a gente tá numa estruturinha de log ali, né, que dá pra saber a trajetória da equipe dente, né.

É, eu acho que eu senti isso ali como subreposto, tá?

Não, é... Não, em algum momento a gente vai sair da Azul, tá? A gente só não quer resolver esse ponto aí, né? É que, assim, é um ponto que... Cara, antes, né, fazer o que a Azul fazia era... Cara, era complexo, sabe? Hoje eu posso ter um agente fazendo inscrição de fila.

sabe, fácil, né? Eu posso fazer um agente para fazer a distribuição automaticamente, né? A gente consegue construir fácil. A gente consegue construir um distribuidor de tarefa, mesmo que seja determinístico, né? Rápido também hoje. Não é difícil fazer o que a Arzur tá fazendo.

É pegando um bucket ali assim, um parâmetro e ordenando e delegando pra filas, né? E aí ele paga uma fortuna pra Zorro, só pra fazer isso. Então sim, no médio ou longo prazo, sim, a gente deveria sair da Zorro. e para uma estrutura interna nossa, tá? Então, ter estrutura, uma hora a gente vai ter que ter. Se a gente acha que a gente precisa nesse momento, a gente coloca. Se não, a gente deixa para depois, tá?

Tchau, tchau.

Então, é que quando a gente colocou os ovos, esse era o pré-requisito, sabe? Era assim, tinha que ter, e aí, de repente, quando começou a implementar, ninguém mais quis colocar. Véio.

Agora é muito fácil fazer o ponto, o ponto é que a gente nunca quis fazer esse processo aqui porque realmente a gente fazia muito bem no mercado, só que hoje em dia ia fazer melhor que ela.

Sim.

E é isso, até a próxima!

É, sim, a gente participou 100% do processo, então a gente consegue, talvez, pelo menos orientar, sabe?

Vai, mas ele não deu pra deixar ele lá pra agitar?

Não, peraí, peraí, peraí, tá, peraí, a gente tá falando de alterar o e-mail da pessoa do Alf, é isso?

Isso, não reflete. Não, mas espera aí, podemos separar esse ponto aqui, tá? Sim, se a pessoa está com problema de acesso, tá? Mas assim, se eu preciso editar algum e-mail de formalização para poder passar, se a pessoa não está tendo problema de autenticação, o time de formalização poderia editar o e-mail de impressão tranquilamente, tá? Fica uma marcação lá de que esse e-mail foi editado por um consultor, né?

É isso mais ou menos.

Na verdade tem, no próprio Mobo tem essa opção.

Tipo, é o e-mail de comunicação e o e-mail de autenticação, né? É, deveria ser um só.

Sim.

Mas eu não amarraria uma coisa caloreta, porque nesse momento a formalização precisa destravar o fechamento da ficha, de certa forma a pessoa está autenticada já, sabe? Então precisa avançar com o fechamento, né? Até porque se a gente for colocar o OTP, a gente aumenta a complexidade, porque teoricamente eu deveria mandar o link para o cliente.

Para ele fazer a substituição de meio, ou seja, não seria nem mais o time de formalização.

É isso.

Isso, ele marca como não validado, mas teoricamente ele está marcado como inserido pelo consultor, ou seja, eu deveria ter um grau de, na hora que eu estou fazendo a comunicação, eu tenho uma classificação de que o e-mail de consultor tem uma preferência pelo e-mail não validado.

É, não vai precisar rolar hotfone, políticas, essas coisas loucas aí que tem...

Vamos lá, gente. Tchau, tchau a vocês.
</p>
</content>
</page>