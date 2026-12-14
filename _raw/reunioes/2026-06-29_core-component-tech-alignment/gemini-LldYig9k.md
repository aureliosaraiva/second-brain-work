# **ð Observações**  

 jun. 29, 2026

## **core-component- tech alignment**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [~~Marcelo Rodrigues (Marcelinho)~~](mailto:marcelo.rodrigues@creditas.com.br)

Anexos [core-component- tech alignment](https://calendar.google.com/calendar/event?eid=OWNnNWl0ZWIxNG83ZXBsNHRwbnFlamRjdTZfMjAyNjA2MjlUMTIxNTAwWiByZW5hdG8uZmlsaXBwZWxsaUBjcmVkaXRhcy5jb20) [Notas - core-component- tech alignment](https://docs.google.com/document/d/1vMIZNeBU6T3Zw2NpQIpaoHX6CYEIPGnSglEtV0NQMAg/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1lp-B_UiikXf4EjO3NzNxSUTdQ829m9bIaVrLldYig9k/edit?usp=drive_web&tab=t.5hrxkxil2xtv) 

  
  

### **Resumo**

Definição do escopo das operações assistidas e aprovação da estratégia para reutilização de componentes de dados.  
  
**Escopo das Operações Assistidas**  
O módulo foca na verificação manual de comprovantes de renda e residência por analistas. Não há automatização completa do processo no momento.  
  
**Reutilização de Componentes**  
A estratégia aprovada consiste em reutilizar o componente de dados pessoais em uma nova aba. Alterações devem refletir apenas na proposta de empréstimo específica.  
  
**Abstração e Implementação Técnica**  
Implementação prioriza a abstração da lógica de consulta de documentos dentro do domínio de confiança. Consultas do Graph Query Language devem ser isoladas para evitar impacto sistêmico.

  
  

### **Próximas etapas**

  - \[Mateus Alcova\] Analisar componente Person: Avaliar a estrutura do componente Person para integrar a funcionalidade de edicao de dados na aba de operacoes assistidas.
  - \[Mateus Alcova\] Participar da reuniao: Participar da reuniao com Gui e Luiz para discutir a estrategia de edicao de dados e o reuso do componente de pessoas.

  
  

### **Detalhes**

  - **Escopo das Operações Assistidas**: Mateus Alcova confirmou que o módulo de Operações Assistidas atualmente cobre a verificação de comprovantes de residência e renda, embora a inclusão de documentoscopia e biometria ainda não esteja clara, apesar de visível no Figma. Renato Filippelli esclareceu que o objetivo central da ferramenta é permitir que o analista aprove ou rejeite a análise, com a capacidade de corrigir manualmente o endereço ou a renda do cliente com base nos documentos enviados, sem automação completa do processo no momento ([00:00:38](https://docs.google.com/document/d/1lp-B_UiikXf4EjO3NzNxSUTdQ829m9bIaVrLldYig9k/edit?ouid=108913238464406425154#heading=h.6uysz1cfczju)).
  - **Estratégia de Edição de Dados**: Para evitar a duplicação de código e o desenvolvimento de novas interfaces de edição, Renato Filippelli sugeriu, com base em uma conversa anterior com Aurélio, a reutilização do componente de dados pessoais já existente na base de clientes. Mateus Alcova concordou com a abordagem, propondo a criação de uma aba específica dentro de Operações Assistidas que incorpore esse componente de pessoa para permitir as edições necessárias ([00:05:59](https://docs.google.com/document/d/1lp-B_UiikXf4EjO3NzNxSUTdQ829m9bIaVrLldYig9k/edit?ouid=108913238464406425154#heading=h.jw4rjhvcfp8z)).
  - **Integração do Componente de Pessoa**: Renato Filippelli ressaltou a necessidade de garantir que, ao editar os dados, o sistema carregue a versão da pessoa vinculada à proposta de empréstimo (Loan Application) específica, e não a versão geral da pessoa na base de clientes. Isso é essencial para assegurar que o analista esteja alterando as informações corretas pertinentes àquela aplicação específica, um ponto técnico que precisa de atenção durante a implementação ([00:08:12](https://docs.google.com/document/d/1lp-B_UiikXf4EjO3NzNxSUTdQ829m9bIaVrLldYig9k/edit?ouid=108913238464406425154#heading=h.9t2wo9ae9pzp)).
  - **Abstração e Implementação Técnica**: Mateus Alcova explicou que implementou manualmente a funcionalidade de consulta de documentos via Widget e orquestrador, buscando abstrair essa lógica dentro do domínio de Trust. Mateus Alcova expressou cautela quanto ao uso das mesmas consultas (queries) do GraphQL em múltiplos locais, preferindo criar consultas específicas ou duplicadas para evitar que alterações de parâmetros quebrem outras partes do sistema onde a mesma consulta é utilizada ([00:09:23](https://docs.google.com/document/d/1lp-B_UiikXf4EjO3NzNxSUTdQ829m9bIaVrLldYig9k/edit?ouid=108913238464406425154#heading=h.afb54kwwt5xr)).
  - **Próximos Passos e Alinhamento**: Renato Filippelli e Mateus Alcova discutiram a importância de alinhar a estratégia de reutilização de componentes com o restante da equipe. Mateus Alcova confirmou a intenção de participar de uma reunião agendada para as 9:30 com Gui e Luiz, onde pretendem apresentar e validar essa direção técnica para as Operações Assistidas ([00:06:53](https://docs.google.com/document/d/1lp-B_UiikXf4EjO3NzNxSUTdQ829m9bIaVrLldYig9k/edit?ouid=108913238464406425154#heading=h.1bz35lgc8pog)) ([00:10:15](https://docs.google.com/document/d/1lp-B_UiikXf4EjO3NzNxSUTdQ829m9bIaVrLldYig9k/edit?ouid=108913238464406425154#heading=h.rrtiae1fkn5x)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=sZgnY6iRwGlO8nlrtMmhDxIPOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jun. 29, 2026

## **core-component- tech alignment - Transcrição**

### **00:00:38**

  

**Renato Filippelli:** Ja.

**Mateus Alcova:** Fala aí, Renato. Beleza.

**Renato Filippelli:** Beleza. E você, mano?

**Mateus Alcova:** Beleza. Talvez seja só a gente. Marcelinho tá de férias. Olha ali também.

**Renato Filippelli:** Cara, não sei se tá de férias, eu tava online.

**Mateus Alcova:** Pode crer.

**Renato Filippelli:** Vamos ver. Espera mais um pouco. Acho que vai ser só nós mesmo,

**Mateus Alcova:** Beleza.

**Renato Filippelli:** mano. Você tá, vamos aproveitar então. Você tá ali com pessoal de trust, né?

**Mateus Alcova:** Isso, isso mesmo.

**Renato Filippelli:** Aí vocês estão montando ali o a operações assistidas de qual

**Mateus Alcova:** Ah,

**Renato Filippelli:** categoria?

**Mateus Alcova:** de de comprovante de residência e vai entrar renda também. Aí eu não tenho informação do documentoscopia e biometria, tá?

**Renato Filippelli:** Boa.

**Mateus Alcova:** Eu não sei se Mas eu vi no Figma essas duas possibilidades também, tá bom? Eh, acho que iria entrar

**Renato Filippelli:** Boa.

**Mateus Alcova:** também.

**Renato Filippelli:** O que a gente precisa ter em mente, Mate, é que eh o operações assistidas ali, ele pode de fato aprovar ou rejeitar a análise, né?

  
  

### **00:04:57**

  

**Renato Filippelli:** esse é o escopo inicial dele. Mas eh a gente tá entendendo que,

**Mateus Alcova:** Isso,

**Renato Filippelli:** por exemplo, comprovante de endereço, é isso que você falou, né?

**Mateus Alcova:** isso. Residência ali. Isso

**Renato Filippelli:** Comprovante de residência ou renda. Eh,

**Mateus Alcova:** mesmo.

**Renato Filippelli:** vai, a gente vai possibilitar que o analista informe o que ele observou no documento. Então, por enquanto não tem nada automatizado o CR, né, essas coisas, mas, por exemplo, vai ter um anexo ali que ele vai abrir e ele pode corrigir o endereço da pessoa ou a

**Mateus Alcova:** Isso.

**Renato Filippelli:** renda.

**Mateus Alcova:** Hum. Ele pode subir um doc, então

**Renato Filippelli:** Não subi um doc,

**Mateus Alcova:** referente

**Renato Filippelli:** ele vai pegar o que o cliente subiu e possivelmente escrever.

**Mateus Alcova:** tá,

**Renato Filippelli:** o endereço daquele comprovante ou a renda com cálculo do da

**Mateus Alcova:** tá? Posso compartilhar aqui o que eu já fiz em dev?

**Renato Filippelli:** renda.

**Mateus Alcova:** Já tá funcional já o Mas cara não tem desenhado uma possibilidade de edição de dados. Tá bom saber disso.

  
  

### **00:05:59**

  

**Renato Filippelli:** A gente tava conversando na sexta,

**Mateus Alcova:** Eh,

**Renato Filippelli:** tá, com o Gui, o Então eu não sei se ele vai trazer algum ponto ou não,

**Mateus Alcova:** tá.

**Renato Filippelli:** mas a gente conversou isso na sexta. Aí, qual que é a ideia? Pra gente não ficar toda hora abrindo alguma coisa de edição de dados. A sugestão que o Aurélio trouxe é nessas abas que você tava clicando.

**Mateus Alcova:** Mhm.

**Renato Filippelli:** Dependente dependendo do cenário da task que o analista tá rodando, se for, vamos pensar que é eh residência mesmo, aí teria uma aba de eh dados de endereço,

**Mateus Alcova:** Aham. Dados de endereço aqui, né?

**Renato Filippelli:** teria uma E aí ele pegaria de person já o componente que tá pronto

**Mateus Alcova:** Certo.

**Renato Filippelli:** lá em person de dados do cliente, sabe? pra gente

**Mateus Alcova:** Pô, legal, cara. Entendi. Pode ser.

**Renato Filippelli:** reutilizar.

**Mateus Alcova:** Eh, daria para incluir aqui sim uma Teb. Você pode me mostrar o qual que é? Deixa eu ver o de person aqui.

  
  

### **00:06:53**

  

**Mateus Alcova:** Putz, mas eu não tenho a pers dele. Se bem que eu tenho sim. Pera aí. Ah, será que vai carregar? Eu tô em dev aqui, cara.

**Renato Filippelli:** Não sei.

**Mateus Alcova:** Deixa eu ir lá para stagem. Ã, base de clientes.

**Renato Filippelli:** Base de clientes. Tentei jogar o parço.

**Mateus Alcova:** Será que a LAP vai?

**Renato Filippelli:** Não, lá tem não.

**Mateus Alcova:** Não vai, né? Eu vou deixa eu pegar aqui no post, mano. Pera aí. Eh, Glop, peguei o parçand aqui. Pera aí. Cara, mas eu acho que eles vão ter uma reunião agora 9:30, tá? Com Gui, com o Luiz lá. Acho que eles vão trazer esse ponto, talvez, sabe?

**Renato Filippelli:** Sim, é mais o que a gente conversou de próximos passos mesmo, sabe? Porque acho que eh qual que é a intenção aqui?

**Mateus Alcova:** Uhum.

**Renato Filippelli:** Não é ter código duplicado. Hoje na base de clientes, de pessoa, aí já é possível fazer alteração de alguns dados,

  
  

### **00:08:12**

  

**Mateus Alcova:** Угуm.

**Renato Filippelli:** mas nesse, se você colocar o CPF, ele vai trazer a person verificada e não a person da LAP. Então, lá no tesques lá de operações assistidas, eh, dentro da low application vai ter a versão de person. A gente tem que pegar exatamente a versão de person para disponibilizar a informação que tá naquela proposta para ele conseguir editar.

**Mateus Alcova:** Entendi. Eh,

**Renato Filippelli:** Põe qualquer CF aí, põe o

**Mateus Alcova:** não, eu queria pegar o CPF exato ali do do cara que eu criei.

**Renato Filippelli:** 357.

**Mateus Alcova:** Ó, ele não tem, cara. Por que não? What the hell?

**Renato Filippelli:** É,

**Mateus Alcova:** Eu eu criei,

**Renato Filippelli:** não sei dizer.

**Mateus Alcova:** cara, o o lead lá em Acquisition com o nome John do que é o end to end que ele cria. Mas beleza.

**Renato Filippelli:** Boa.

**Mateus Alcova:** Então você tá falando que seria ideal trazer esse componente aqui para

**Renato Filippelli:** Isso.

**Mateus Alcova:** lá,

**Renato Filippelli:** Isso.

**Mateus Alcova:** tipo isso.

**Renato Filippelli:** Exato.

**Mateus Alcova:** Posso fazer ele se moldar

**Renato Filippelli:** Pelo que o Ali comentou, isso já é estendível.

  
  

### **00:09:23**

  

**Renato Filippelli:** Não sei dizer se na prática é,

**Mateus Alcova:** Ма

**Renato Filippelli:** mas a ideia dele é a gente eh toda vez que for montar alguma coisa de person só pegar essa o bloquinho que se que precisa, sabe? Então se for documentos, é uma aba lá no operações assistidas. Se for eh, qual que é outro? Endereço também a mesma coisa. renda, eu não sei se tem renda exatamente separado, mas seria acho que dados pessoais, se eu não me

**Mateus Alcova:** Ah, o que que você falou que seria uma aba separada?

**Renato Filippelli:** engano,

**Mateus Alcova:** Desculpa. Se for consegue repetir? É a parte de de doc assim.

**Renato Filippelli:** é de de alterar dados do usuário, por exemplo, esse de residência,

**Mateus Alcova:** Ah, tá.

**Renato Filippelli:** ele teria uma aba que seria exatamente o que a gente clicou ali de de das pessoas,

**Mateus Alcova:** Endereço. Perfeito,

**Renato Filippelli:** sabe?

**Mateus Alcova:** cara. Bem legal. Eh, aqui esse essa funcionalidade mesmo de clicar e abrir com endereço do S3. Tá vendo aqui? Isso e decalação de residência foi o doc que eu subi na experiência mesmo,

  
  

### **00:10:15**

  

**Renato Filippelli:** Ага.

**Mateus Alcova:** tá ligado? Eh, o Vini me ensinou lá como abrir o Widget com orquestrador e tal. Eh, fiz de forma manual mesmo, na mão, injetei os steps como pend e tal e deu certo. Eh, e aí essa função funcionalidade eu copiei ali, de certa forma, me basei no que Aurélio já fez na aba eh documentos, né, que ele já tinha feito. Só que uma coisa interessante é eu abstrair isso aqui tudo dentro de trush, tá ligado? Eh, usando tem uma uma carry aqui do graphicel, por exemplo, que a gente vai bater em documents lá. Aqui, por exemplo, ó, o Aurélio fez isso aqui também, só que Aurélio ele usa outros outros parâmetros. Eu uso um parâmetro específico que é eh eh consultar pro proof residên, tá ligado?

**Renato Filippelli:** M.

**Mateus Alcova:** Eh, nesse caso aqui seria ideal separar os domínios mesmo, porque como é seleção de carries, eu só seleciono o que eu quero. Então, crio uma duplicata de uma carry mesmo, que seria o ideal, porque senão você pode, eu já tive, já passei por problemas que, tipo, você usa a mesma carry, aí você adiciona parâmetros aqui e quebra vários locais porque você não testou ou algo do tipo, tá ligado?

**Renato Filippelli:** Mhm.

**Mateus Alcova:** Eh, mas nesse caso aqui tá OK. Eh, deixa eu ver que mais. Mas acho que é isso, cara. Tá bem de boa. É, mas inter quando entrar a aba aqui, eu vejo lá então como que tá em person, tá? Pode

**Renato Filippelli:** Boa.

**Mateus Alcova:** deixar.

**Renato Filippelli:** Mas eh é bom ir pensando dessa forma porque acho que a estratégia que de fato a gente vai seguir, tá?

**Mateus Alcova:** Aham.

**Renato Filippelli:** Então, se vocês,

**Mateus Alcova:** Eh.

**Renato Filippelli:** não sei se vai, se você vai entrar nessa agenda deles,

**Mateus Alcova:** Uhum.

**Renato Filippelli:** mas seria legal você passar lá e e ajudar

**Mateus Alcova:** Eu sim,

**Renato Filippelli:** alguém.

**Mateus Alcova:** eu acho que eu vou entrar sim, cara. Seria importante eu tá tá por lá. Beleza. Se tiver mais nada,

**Renato Filippelli:** Fechou. Ah, é isso.

**Mateus Alcova:** fechou.

**Renato Filippelli:** Boa coisa também.

**Mateus Alcova:** Beleza, mano.

**Renato Filippelli:** fal.

**Mateus Alcova:** Falou. Valeu,

  
  

### **A transcrição foi encerrada após 00:12:45**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr