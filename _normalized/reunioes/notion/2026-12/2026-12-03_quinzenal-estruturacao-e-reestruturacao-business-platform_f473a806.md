---
title: Quinzenal Estruturação e Reestruturação <> Business Platform ‣
date: 2026-12-03
datetime_madrid: "2026-12-03 18:30"
datetime_brt: "2026-12-03 14:30"
source: notion-meeting-notes
notion_page_id: 42bed3be185b81c18444faeff473a806
notion_url: "https://app.notion.com/p/42bed3be185b81c18444faeff473a806"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 4081
raw: _raw/reunioes/2026-12-03_quinzenal-estruturacao-e-reestruturacao-business-platform/notion-f473a806.md
raw_id: reu-2026-12-03-quinzenal-estruturacao-e-reestruturacao-
---

# Quinzenal Estruturação e Reestruturação <> Business Platform ‣

## Resumo

### Tarefas

- [ ] Alinhar com formalização e comercial: quando subir caso com cliente tendo CCB mãe, avisar que o endereço será mantido (não haverá transferência de veículo)
- [ ] Revisitar fluxo de CCB mãe para definir tratamento do cenário de cliente que quer transferir o veículo
- [ ] Matheus puxar tema de "tendenciar comprovação de endereço quando vier sem número no endereço" (3 alterações: LAP, loan products e débito técnico de completude de endereço)
- [ ] Acionar equipe de B2B para priorizar correção do repasse do número de endereço (B2B → acquisition → Business Platform)
- [ ] Alinhar com Gui e Henrique sobre o impacto da análise automática de comprovante de endereço (trustee) quando ela passar a rodar de forma automática
- [ ] Avisar Henrique (Motores) sobre desligamento da regra com problema, que será corrigida na semana seguinte
- [ ] Investigar queda no volume de captação (de \~150 para menos de 100 leads/dia donos do veículo) — verificar se incidente de bloqueio de user-agent (Chrome) foi o causador

### Progresso

<b>Top Up / NR</b>

- O único vínculo do NR com o restante é o Top Up, que está sendo paralelizado com outra iniciativa
- Flag de licenciamento será subida em breve; não há problema de restrição — o fluxo criado para first launch funciona para Top Up também
- Próxima priorização: funcionalidade de "adicional" para permitir quitar múltiplos contratos de um mesmo cliente (hoje é 1 para 1)
- Na sequência: priorização de B2B e garantidor

<b>CCB Mãe — Transferência de Veículo</b>

- Cliente com CCB mãe não consegue transferir o veículo, pois o contrato está vinculado; dar baixa na CCB mãe e criar novo contrato é arriscado
- Decisão para primeiro momento: não oferecer opção de transferência; comercial avisa o cliente que o endereço será mantido
- Cenário de mudança de estado foi identificado como corner case
- Questão de pós-originação (cliente que já tem CCB mãe e quer transferir depois) fica em aberto

<b>Comprovação de Endereço — B2B</b>

- Problema identificado: API de B2B recebe o número do endereço do parceiro, mas não repassa para acquisition; acquisition também não repassa para a Business Platform — dois pontos de falha
- A correção é simples (mapeamento de campo), mas depende de priorização pela equipe de B2B/acquisition
- Paliativo atual (pedir comprovante de endereço diretamente) continua funcional, mas onera o usuário
- Solução da Business Platform (tendenciar comprovação) <b>não resolve</b> para o produto Papo/Top Up, que não tem esse step no workflow

<b>Volume de Leads / Captação</b>

- Queda observada: de \~150 leads/dia (donos do veículo, First Law) para menos de 100 nos últimos dias
- Dados recentes: quarta = 84 leads / 3 assinaturas; terça = 99 leads / 4 assinaturas; segunda = 94 leads / 5 assinaturas
- Hipótese levantada: bloqueio de user-agent (versão recente do Chrome) que foi revertido, mas pode ter ficado ativo por um período após o incidente
- B2B foi descartado como grande causa da queda (estimativa de \~1% de 50% dos leads B2B)
- Sugestão de acionar Marcello e verificar dashboard do Mixpanel para acompanhamento diário

### Bloqueios

- Sem fluxo implementado para dar baixa na CCB mãe e criar novo contrato — impede tratamento adequado do cliente que quer transferir o veículo
- Correção do repasse de número de endereço em B2B e acquisition depende de priorização de outras equipes (não está na mão da Business Platform)
- Solução de comprovação de endereço não cobre produto Papo/Top Up — NR precisa ajustar os fluxos próprios para resolver esses casos
- Análise automática de comprovante (trustee) ainda dá sempre "grey zone" — quando passar a rodar automático, precisa lidar com completude de endereço, mas isso não é prioridade de curto prazo
- Responsável pelo tema de acquisition em B2B não foi identificado claramente na reunião (Shiba pode estar afastada)

## Transcrição

<line speaker="A">
♪ Oxi, está sozinho?
</line>

<line speaker="B">
Pode entrar e ficar aqui esperando.
</line>

<line speaker="B">
Tem uma chique aqui, a gente tem que ser capaz de falar nada, foi o que eu olhei pra ele.
</line>

<line speaker="A">
Não foi, mas vai ser, né?
</line>

<line speaker="A">
Só está você confirmando a Tati e a Giovana.
</line>

<line speaker="B">
E que é essa, meu irmão?
</line>

<line speaker="A">
...
</line>

<line speaker="A">
É, tá, espere aí.
</line>

<line speaker="C">
Ah, não...
</line>

<line speaker="C">
Acho que o Vini está...
</line>

<line speaker="C">
a maioria do pessoal de clima lá pessoal de É, eu nem sei se tem pauta, acho que em comum a gente...
</line>

<line speaker="C">
Subiu o top up. Estava vendo até agora, a minha traseira, que eu estava vendo um negócio de UF divergente.
</line>

<line speaker="C">
Para a Topap, acho que é diferente.
</line>

<line speaker="D">
Esse tema é gostosinho de trabalhar, né? Fazer um chato do caramba louco.
</line>

<line speaker="C">
É.
</line>

<line speaker="E">
Essa aí foi dor de cabeça, hein? Meu Deus.
</line>

<line speaker="C">
É, não, só pra vocês saberem, tipo, quando o...
</line>

<line speaker="C">
o cliente tem CCB mãe, ele não vai conseguir transferir o veículo porque está com a gente.
</line>

<line speaker="C">
E aí, tipo, se ele falar, ah, eu quero transferir, eu tenho que dar baixa na CCB mãe e fazer um novo contrato.
</line>

<line speaker="C">
Só que, tipo, pra mim é arriscado fazer isso, entendeu? Então eu vou precisar... Eu vou alinhar de descartar o cliente que fala que quer...
</line>

<line speaker="C">
Quer mudar? Que eu acho que deve ser corner case. Mas... E se ele falar que quer...
</line>

<line speaker="C">
Trocada e... O pitch não deveria ser outro? Será que o pitch deveria ser outro? O crédito foi negado, não vou falar pra ele que foi por causa disso. É...
</line>

<line speaker="E">
não dar opção, comunicar que vai ser.
</line>

<line speaker="C">
Ah, então, é que a Fábio não dá opção, né?
</line>

<line speaker="E">
Mas no fim você não está dando.
</line>

<line speaker="C">
É porque assim, vai subir a tarefa pra ele falar com o comercial, entendeu?
</line>

<line speaker="E">
Não, não. Só que o comercial avisa pro cliente que vai ser nesse ponto. Se não for, o cliente não segue.
</line>

<line speaker="E">
Porque às vezes ele pode falar, eu quero mudar, eu quero mudar, e aí a gente vai lá e derruba o lead, aí às vezes ele fala assim, pô, eu preferia não mudar então.
</line>

<line speaker="C">
Mas achei esquisito ter esse cenário, porque assim, a gente vai fazer a consulta na política. Tipo, ah, está divergente?
</line>

<line speaker="C">
Mas como é que vai estar divergente? Se ele tem CCB mãe e ele não consegue mexer?
</line>

<line speaker="E">
Ele mudou de casa.
</line>

<line speaker="C">
Mas como é que ele vai mudar? Ah, mudou de casa.
</line>

<line speaker="C">
Hum, beleza.
</line>

<line speaker="E">
Ele mudou o carro? Não, ele mudou.
</line>

<line speaker="C">
Uhum.
</line>

<line speaker="C">
Bom ponto.
</line>

<line speaker="C">
Pô, mas vai ter que mudar de estado, né?
</line>

<line speaker="E">
Acontece, né?
</line>

<line speaker="C">
Acontece. Deve ser muito corner case.
</line>

<line speaker="C">
É...
</line>

<line speaker="E">
Nem tá na divisa nem tanto, né?
</line>

<line speaker="C">
Aham É, eu... É, daí eu sinto a questão...
</line>

<line speaker="C">
eu posso alinhar com formalização e comercial de tipo, ó, quando subir esse caso e o cliente tiver CCB mãe, avisa ele que vai manter, não, fala que a gente precisa do endereço dele, né?
</line>

<line speaker="E">
Era o endereço...
</line>

<line speaker="C">
Mas sabe o que eu achei muito esquisito? O cliente, ele pode querer transferir, ele tem que ser CB mãe. Aí ele vai falar, ah, eu quero, me mudei, quero transferir.
</line>

<line speaker="C">
Aí ele vai tentar transferir provavelmente, vai quebrar a cara, vai falar, só acredita se consegue fazer isso. Aí ele vai chegar para a gente, não quero fazer papapo, só quero transferir. E o que a gente faz?
</line>

<line speaker="E">
Não sei, aí o pessoal... Mas é pós-originação já esses problemas, né?
</line>

<line speaker="C">
Mas assim, CCB mãe é meio novidade, digamos assim. Não, CCB mãe é novidade, entendeu? Mas isso é uma característica da CCB mãe, não é? É verdade, não, não.
</line>

<line speaker="F">
Achei que a CCB mãe, inclusive, resolvia esse problema, né?
</line>

<line speaker="F">
Só precisava mudar a filhote e tal.
</line>

<line speaker="C">
Ah...
</line>

<line speaker="C">
É um bom ponto.
</line>

<line speaker="C">
Mas, enfim, eu tenho que revisitar isso pra ver o que eu faço, mas tá pronto pra gente subir, sabe? Então, a minha ideia é subir...
</line>

<line speaker="C">
É...
</line>

<line speaker="C">
alinhando isso, tipo, ó, amigão, não vai mudar não.
</line>

<line speaker="C">
Porque eu não tenho fluxo pra dar baixa na CCB mãe e criar uma nova, entendeu?
</line>

<line speaker="E">
Eu acho que pra um primeiro momento talvez eu tenha que ser desse jeito.
</line>

<line speaker="C">
Sim. Ah, tá com muita dor no teu esforço.
</line>

<line speaker="E">
É...
</line>

<line speaker="C">
Vocês têm algum tema?
</line>

<line speaker="E">
Não tem nada a ver com o NR, mas eu vi que...
</line>

<line speaker="C">
Tá bom, só deixa eu falar rapidinho de NR. Posso só falar dois segundos ou você?
</line>

<line speaker="E">
Pode, pode. A reunião é de NR, eu que estou tentando surfar o assunto aqui.
</line>

<line speaker="C">
Tá, rapidinho. Só para dar update para vocês. O único vínculo que a gente tem aqui é o Top Up, né? Então, Top Up a gente está paralelizando com a outra iniciativa para subir o que falta, né? Então, a questão do F de licenciamento vai subir agora. Eu achei que tivesse problema com restrição, mas não tem. O que foi criado para fluxo de restrição para first launch funciona para Top Up também, tá? A gente vai priorizar o negócio do adicional, para, se o cliente tiver mais de um contrato, a gente poder quitar eles, porque hoje está meio que um para um.
</line>

<line speaker="C">
E aí depois na sequência a gente prioriza B2B e garante dor, tá? Então...
</line>

<line speaker="C">
Pode ser que a gente precise de alguma consulta em relação a garantidor ou B2B.
</line>

<line speaker="C">
É isso.
</line>

<line speaker="E">
Boa.
</line>

<line speaker="E">
E...
</line>

<line speaker="E">
O meu são dois pontos, tá, gente?
</line>

<line speaker="E">
Um é sobre captação sabem se a gente reduziu a captação?
</line>

<line speaker="G">
Não estou sabendo não.
</line>

<line speaker="E">
É...
</line>

<line speaker="E">
Por exemplo, hoje até agora entrou Deixa eu ver...
</line>

<line speaker="H">
O que é?
</line>

<line speaker="E">
Nem o Lead Top Up...
</line>

<line speaker="F">
Especificamente Topac e Ronaldo, geralmente? Não, o First Luno também está menos.
</line>

<line speaker="F">
Você disse na Estrela Nova ou você está vendo de entrada?
</line>

<line speaker="E">
Eu só sei Via Nova.
</line>

<line speaker="C">
A tua papilha de forma entrou, tá? Mas acho que dois casos só desde ontem. Achei pouco.
</line>

<line speaker="F">
É, para saber se teve alteração de volume geral é antes, né? O nosso acho que não teve mudança na flag lá, tá? Se eu saiba.
</line>

<line speaker="E">
Então, vocês sabem ver como é que está a captação?
</line>

<line speaker="E">
Geraldo, eu...
</line>

<line speaker="C">
Eu chamaria o... Marcello, sabe?
</line>

<line speaker="E">
Tá.
</line>

<line speaker="F">
Deve ter algum dashboard. Acho que dava bastante amplitude. Eu não sei se o Mixpanel tem algum dashboard muito chave lá. Imagino que sim também, tá?
</line>

<line speaker="F">
Eles usavam os de fronte mesmo.
</line>

<line speaker="F">
Mas o MixPay não é para ter algum dash de conversão, de bitfarm? Vamos ver se eu acho alguma coisa aqui.
</line>

<line speaker="F">
Só que deu a hora de perguntar. O Léo saiu de lá, né? Não sei quem que é lá agora aqui.
</line>

<line speaker="F">
O que tem lá é a Shiba, né?
</line>

<line speaker="E">
É a chipa?
</line>

<line speaker="I">
Acquisição é a Shiba. Acquisição é a Shiba.
</line>

<line speaker="C">
Mas eu acho que ela está off, está afastada, não sei.
</line>

<line speaker="F">
Ah, estava, estava até já com 4, mas daí é o chinão. Isso, chinão.
</line>

<line speaker="E">
Eu ia perguntar até para dentro da B1 mesmo, porque pode ser PQ, pode ser outra coisa. Eu não sei se diminuíram a captação por conta do incidente ou sazonalidade, mas tem menos de chegando.
</line>

<line speaker="F">
Pode ter redução de lead?
</line>

<line speaker="F">
Obrigado.
</line>

<line speaker="F">
Por conta da incidência. Porque tem bloqueio de... não especificamente de pênis, tem outros bloqueios lá que podem acabar impactando os lados que não precisavam...
</line>

<line speaker="F">
Eu vou ler o impacto.
</line>

<line speaker="F">
Sim.
</line>

<line speaker="F">
Mas seria meia-língua pontual.
</line>

<line speaker="F">
Deu bom?
</line>

<line speaker="F">
Eu falo porque rolou um caso lá.
</line>

<line speaker="F">
de um agente que é comum, que é uma versão atualizada do agente que eu falo aqui de navegador. User-agent mesmo. É, user-agent.
</line>

<line speaker="F">
Ele foi bloqueado, mas perceberam que a versão mais recente do Chrome que se bloqueava, trava outros usuários.
</line>

<line speaker="F">
Mas eu não tenho contexto se foi um mid-form da vida ou se foi um contexto mais específico.
</line>

<line speaker="H">
Geral.
</line>

<line speaker="F">
Esse é o meu cafeteria, se estiver ligado aqui...
</line>

<line speaker="H">
Acho que o pessoal já reverteu isso, tá?
</line>

<line speaker="F">
É...
</line>

<line speaker="F">
Isso, mas aqui, quanto tempo ficou ligado, senhora?
</line>

<line speaker="H">
Depois do problema.
</line>

<line speaker="F">
Aí.
</line>

<line speaker="F">
Poderia ter um impacto.
</line>

<line speaker="H">
Alguém discutindo aí.
</line>

<line speaker="G">
Vocês ouviram?
</line>

<line speaker="G">
Ela está falando para deixar o homem trabalhar.
</line>

<line speaker="G">
Deixou de trabalhar.
</line>

<line speaker="C">
Tem muito terreno aqui no condomínio ainda. Então, não é obra eterna, sabe? Cada hora é um terreno novo fazendo obra.
</line>

<line speaker="E">
Boa. E aí, gente, o outro tema, aproveitar que acho que o Renan está com mais contexto, é B2B.
</line>

<line speaker="E">
O que eu consegui capturar por cima ali É que...
</line>

<line speaker="E">
A API de B2B Ela recebe o número do endereço Só que ela não está repassando isso para a acquisition. Em nenhum caso.
</line>

<line speaker="C">
Então, você viu que eu encaminhei para o Renan a thread, Ronaldo. Eu entendi que a gente recebe do parceiro, a gente só não está salvando. Somos nós, é acquisition.
</line>

<line speaker="E">
Eu acho que é B2B.
</line>

<line speaker="F">
B2B recebe do parceiro, passa para acquisition, acquisition passa para nós. Aí tem dois problemas. B2B recebe e não passa. Se o YouTube passar, que existe o Recebe também não passa.
</line>

<line speaker="F">
Então tem que corrigir os dois para começar a chegar para a gente.
</line>

<line speaker="E">
Porque eu achei que o canal de entrada era o mesmo nesse caso.
</line>

<line speaker="F">
Eu não entendi por que não passa, Sander.
</line>

<line speaker="F">
Eu não entendi a parte da acquisition ser bloqueada, porque o lead farm já tem. Eu não sei se o hit point é esse deles lá que talvez tenha que modificar. Eu acho que a modificação não deve ser muito complexa, É...
</line>

<line speaker="F">
porque é campo, mapear campo e repassar campo, não tem validação, não tem nada.
</line>

<line speaker="F">
E é só a priorização deles lá que tem que realizar.
</line>

<line speaker="F">
Não é... Já faz tempo, tá? Eu lembro, inclusive, foi esse o reforço. Vocês falam do cara que você marcou lá, que me respondeu?
</line>

<line speaker="F">
Mas o reforço que ele trouxe ali é um reforço que a gente passou lá atrás para eles. De que, ó, quando a gente colocou o campo número lá no Uniforme, percebeu que parceria poderia ter problema. A gente reforçou com eles que ia ser importante para ter uma validação melhor do... Flexibilidade de residência, né?
</line>

<line speaker="F">
E eles repassaram isso para os parceiros, os parceiros ajustaram e a gente não achou muito.
</line>

<line speaker="F">
É o falta esse ajuste deles, tá? Aí tá, a gente não tem nada nosso. Se eles ajustarem e passarem pra nós, não muda nada pra gente. O nosso paliativo segue aqui funcional, só que onera o usuário. O usuário fica obrigado a...
</line>

<line speaker="C">
É, porque o que eu ia sugerir é que se tivesse na nossa mão... priorizaria isso, entendeu? Tipo, a gente usar o dado e, enfim, não ter que...
</line>

<line speaker="C">
penalizar o cliente, mas se não está na nossa mão, aí a gente tem que priorizar com eles. Aí é o Chinon também? É o Chinon. É, né?
</line>

<line speaker="C">
Você já passou por eles?
</line>

<line speaker="F">
B2B, eu não sei quem é o responsável, mas o Shinobi Acquisition. Ele tá na trash, tá?
</line>

<line speaker="C">
Eu acho que ele tá em B2B também, né?
</line>

<line speaker="F">
Ele tá também em B2B.
</line>

<line speaker="C">
É, então ele tá na trash. Eu acho que é a Shiba também.
</line>

<line speaker="E">
Tati, eu não priorizei, acho que esse é o ponto, mas eu acho que um não elimina o outro, tá?
</line>

<line speaker="C">
Sim, é, não. Mas daí a gente só vai conseguir mexer no percentual quando o Renan entregar o ajuste do fluxo para a pendenciar a vistoria. É. É, distoria não. Comprovação de endereço.
</line>

<line speaker="E">
Comprovação de endereço. Então, acho que a gente pode fazer esse, porque vai ter um percentual que eles já declararam que não vai vir preenchido mesmo, só que deveria ser pequeno. Se a gente mudar só do nosso lado, o que vai acontecer? Todo parceiro vai ter que comprovar a residência. Esse é o efeito. E aí não é o ideal. Eu não sei se isso já acontece na esteira antiga.
</line>

<line speaker="C">
É.
</line>

<line speaker="C">
Acho que eles devem dar a mesma fonte de serem isentos.
</line>

<line speaker="C">
Mas se eles não têm o dado também, né?
</line>

<line speaker="F">
Lá é diferente, tá? Lá na antiga tem uma solução um pouco melhor que a nossa, pelo menos até onde eu me lembro, vocês mudaram.
</line>

<line speaker="F">
Usuário...
</line>

<line speaker="F">
completa os dados. Então, tem uma tela lá, tipo, os nossos dados adicionais que a gente tem, tem uma tela dessa lá, que se verifica, essa tela verifica se o campo de endereço tem campos faltantes e oferece esses campos para a pessoa ou alterar ou completar.
</line>

<line speaker="F">
Aí o problema da tela de xiga é que o Flex Residência só roda depois dessa tela.
</line>

<line speaker="F">
e tem aquele problema do documento ficar bloqueado Porque enquanto no Rodo Flexis Deus, eu não sei se eu posso pedir comprovante. Tinha aquele problema de tela. Pode ser que ele já tenha resolvido de outra forma, tá? Mas então lá passavam esses vídeos. Eles seguem sem merecimento. É mais ou menos a solução que a gente tá fazendo aqui, tá?
</line>

<line speaker="F">
A diferença é que a gente não vai dar essa opção de complementar.
</line>

<line speaker="F">
a gente já vai pedir o comprovante direto porque é o caminho curto para o trabalho de clientes.
</line>

<line speaker="E">
Então, duas frentes. E aqui eu entendi do nosso lado ali que essa parte do...
</line>

<line speaker="E">
do...
</line>

<line speaker="E">
Tendenciar quando vim sem o número no endereço A gente já olharia na sequência Tipo, o primeiro que ficar livre aqui do time Já puxaria esse tema, certo?
</line>

<line speaker="C">
É, pra gente conseguir testar bitumina. O Matheus já vai puxar. Ele já tá atualizando, ele puxa, a gente já refinou no pós dele, um refinho pós dele, que ficou até as 11, já refinamos, já tem um época, ele já ficou de puxar esse tema, tá?
</line>

<line speaker="F">
São três testes ali, então não é algo que a gente fecha agora essa semana ainda, mas provavelmente para o início da próxima já deve ter. É alteração na LAP, que não é tão complexa, alteração em long products ali, né, para...
</line>

<line speaker="F">
forçar o comprovante. E aí uma alteração que era um débito técnico já, que a gente aproveitou para puxar.
</line>

<line speaker="F">
que era, no momento de completar o endereço, ser obrigado a completar para seguir a sua tarefa.
</line>

<line speaker="F">
para não cumprir uma tarefa sem endereço da completa.
</line>

<line speaker="F">
Aí tem algumas dessas aulas que a gente levantou em relação à trustee.
</line>

<line speaker="F">
Eu não sei como o Caia colocou, se ela colocou no app, mas depois a gente tem que alinhar com o Gui e o Henrique.
</line>

<line speaker="F">
que a...
</line>

<line speaker="F">
A análise automática hoje, ela sempre dá grey zone.
</line>

<line speaker="F">
Em algum momento ela pode começar a rodar automático. Não sei qual que é o plano lá para ela começar a provar ou reprovar, por exemplo.
</line>

<line speaker="F">
Se ela aprovar automático o endereço que falta dados, ou ela aprovar um comprovante que tem os dados, mas não complementar o endereço, a gente tem um problema. Então essa etapa automática tem que lidar com essa completude de endereço também. Essa é a ressalva, mas isso é só pra quando eles estiverem lá, tá?
</line>

<line speaker="E">
Dá pra gente alinhar com eles, não tá nada pro curtíssimo prazo disso, tá? Fora isso, são testes relativamente simples ali, então...
</line>

<line speaker="F">
É mais o tempo mesmo para desenvolver.
</line>

<line speaker="E">
Boa.
</line>

<line speaker="E">
Aí aqui então eu iria...
</line>

<line speaker="E">
já puxar o pessoal de B2B para priorizar esse ponto do lado deles.
</line>

<line speaker="E">
Que na verdade é melhor pra todo mundo, né?
</line>

<line speaker="E">
Até a página antiga vai se beneficiar disso.
</line>

<line speaker="F">
Sim.
</line>

<line speaker="F">
melhor pra todos. Tem um link aqui do Mixpanel que eu achei, tá? Não sei se é oficial deles lá, mas tá com caras que sim. Aê acompanhamento diário, tá?
</line>

<line speaker="F">
Tem um efeito comum ao longo da semana, que eu me lembro de entrada de índice que na segunda é bastante e vai reduzir ao longo da semana.
</line>

<line speaker="F">
Eu ouvi.
</line>

<line speaker="F">
É normal, sei lá, comparando uma quinta com uma segunda ou terça, Segundo terça ter bem mais risco É, não, mas o nosso não é... É, não foi hoje.
</line>

<line speaker="E">
Que reduziu, tá?
</line>

<line speaker="F">
Ah, boa. Então, o B2B deve ter um efeito nisso?
</line>

<line speaker="F">
porque é ali de que é descartado no início, mas conta, eu acho que é o nome. É, pode ser.
</line>

<line speaker="F">
E é... Tá ligado, né? Mas aí você vai dar 5% no speech-to-read, né? Dá pra falar ou não.
</line>

<line speaker="E">
1% de 50% dos leads B2B.
</line>

<line speaker="F">
É, não deveria ser o 2B o grande efeito. Tem que ocular, né? Não tem, estou chutando aqui, mas parece pouco.
</line>

<line speaker="E">
Ó, porque trazendo...
</line>

<line speaker="E">
Ontem, quantos leads entraram de first law na esteira?
</line>

<line speaker="E">
A gente teve 84 leads É...
</line>

<line speaker="E">
que foram...
</line>

<line speaker="E">
que eram donos do veículo.
</line>

<line speaker="E">
Lhe deseje viz.
</line>

<line speaker="E">
Aí desses a gente assinou três.
</line>

<line speaker="E">
O volume de assinatura está baixo, mas o volume de lead está baixo também. É...
</line>

<line speaker="E">
Pegar o G.
</line>

<line speaker="J">
Terça-feira.
</line>

<line speaker="E">
Entraram 99 leads.
</line>

<line speaker="E">
A gente assinou quatro.
</line>

<line speaker="E">
Segunda, 94 leads, a gente assinou 5.
</line>

<line speaker="E">
Eu não vou ter no log aqui, mas...
</line>

<line speaker="E">
Tem trava mais linda que isso.
</line>

<line speaker="J">
E a dia único.
</line>

<line speaker="E">
Olá para o meio de novembro A gente tava...
</line>

<line speaker="E">
Resto 4.
</line>

<line speaker="E">
First Law não, quero só First Law.
</line>

<line speaker="J">
Aproveitando aqui o tema de Iné, que está aqui.
</line>

<line speaker="F">
É...
</line>

<line speaker="F">
Nessa pegada ali do número ainda.
</line>

<line speaker="F">
A solução que a gente está fazendo não resolve para topar.
</line>

<line speaker="F">
Inicialmente, né?
</line>

<line speaker="F">
Você não corrigiu ou não? É que você estava bem quietinha.
</line>

<line speaker="C">
Eu estou digitando aqui. Não, eu dormi. É que eu estava no mudo, eu estava falando, eu estava assim. Tchau.
</line>

<line speaker="F">
O dito papo não resolve com a alteração que a gente está fazendo. Então, aqueles casos que parem no customer, continua até que a NR ajuste os fluxos de vocês também.
</line>

<line speaker="C">
Você disse para tendenciar a comprovação de endereço? Isso, o Produto Papo não tem comprovante de endereço hoje. Não existe as steps do workflow lá, sabe? Então, essa solução não resolve. Tá bom. E a mesma coisa seria digitar endereço, né?
</line>

<line speaker="C">
Se ele editar endereço... Editar endereço é uma coisa mais simples para fazer. É, mas a gente tirou, né?
</line>

<line speaker="F">
Sim, o botão não está lá, mas se vocês ajustarem o workflow...
</line>

<line speaker="F">
para, enfim, tomar a decisão que tem que tomar.
</line>

<line speaker="F">
Ah, não, não, de vocês é mais simples porque não teria validação de interesse, né?
</line>

<line speaker="F">
É que eu não sei como vocês vão fazer, na verdade.
</line>

<line speaker="G">
É, também não sei.
</line>

<line speaker="F">
Porque tem que comprovar, né? Se a pessoa vai trocar o endereço, ela troca isso. Tchau. Talvez tem que implementar todo o fluxo de validação de endereço, igual vocês fizeram com renda recente.
</line>

<line speaker="F">
Mas o ideal, de novo, para top-up, eu focaria na causa raiz. Para mim não faz o menor sentido o listop-up entrar sem número, sem endereço.
</line>

<line speaker="F">
O LID já tem o número de endereços do LID antigo, a não ser que ele seja muito antigo e existir uma época em que não era obrigatório.
</line>

<line speaker="F">
Mas, fora isso, não deveria nunca ser cadastrado sem número nenhum.
</line>

<line speaker="E">
E aí Galera, até semana passada entrava mais ou menos 150 leads que eram donos do veículo.
</line>

<line speaker="E">
Nos últimos dias, a gente está com menos de 100.
</line>

<line speaker="C">
Tchau, Trandu.
</line>

<line speaker="C">
Menos...
</line>

<line speaker="J">
Não, não. 150. 140, 150.
</line>

<line speaker="F">
Tem um efeito que pode acontecer, se bater com a data.
</line>

<line speaker="C">
Mais 1%? Será que impactou tudo isso?
</line>

<line speaker="C">
Quer que eu peça para desligar? Já que não está funcionando.
</line>

<line speaker="F">
Pode desligar, porque essa semana a gente não vai subir a pressão.
</line>

<line speaker="K">
É... Eu vou ter que fazer bem.
</line>

<line speaker="K">
Pode um beijo.
</line>

<line speaker="K">
É verdade, eu te odeio.
</line>

<line speaker="K">
Está com problema e só vamos corrigir semana que vem.
</line>

<line speaker="K">
Pode ser isso, né? Não sei. Ele não percentual, né? Ele rouba share, porque ele conta nos 18%, só que dá fallback.
</line>

<line speaker="E">
logo de cara, porque não tenho o dado necessário. Para quem você está avisando?
</line>

<line speaker="F">
Dependendo, já dá para avisar aquele ponto, já dá para explicar o ponto de contabilidade. Para quem você está avisando sobre desligar?
</line>

<line speaker="L">
Oi, Henrique.
</line>

<line speaker="C">
Henrique de Motores Ah, que tá em motores.
</line>

<line speaker="M">
É que era uma pequena essa regra. É, tá certo. Achei que era pra uma área de negócio que você tava dizendo que a gente vai explicar.
</line>

<line speaker="F">
É isso aí.
</line>

<line speaker="F">
É, eu vou pra mim mesmo, vou colar e já coloquei o estômago dele.
</line>

<line speaker="F">
priorizações específicas.
</line>

<line speaker="F">
É isso? É isso.
</line>

<line speaker="L">
Você vai estar aqui, né? Ele vai ajustar.
</line>

<line speaker="L">
Tá bom, tô de bom, gente.
</line>

<line speaker="L">
Fechou?
</line>

<line speaker="J">
Tchau.
</line>

<line speaker="K">
Falou, gente.
</line>

<line speaker="H">
Tchau.
</line>

<line speaker="K">
Obrigada. Falou.
</line>
