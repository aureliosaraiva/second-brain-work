Here is the result of "fetch" for the Page with URL https://app.notion.com/p/430ed3be185b8164a813c174426cc594 as of 2026-12-08T16:23:28.866Z:
<page url="https://app.notion.com/p/430ed3be185b8164a813c174426cc594" icon="icons/calendar_gray">
<ancestor-path>
<parent-data-source url="collection://408ed3be-185b-81b6-8363-000b17cb8841" name="Minhas reuniões"/>
<ancestor-2-database url="https://app.notion.com/p/408ed3be185b818ba356d48fd26111e0" title="Minhas reuniões"/>
</ancestor-path>
<properties>
{"Attendees":["user://bf1347d6-aee0-4248-bec6-8ed66d51573c"],"Nome da reunião":"Componentes estruturais arquitetura Creditas <b><date start=\"2026-12-08\" start-time=\"12:30\" time-zone=\"America/Sao_Paulo\" /></b>","date:Date:end":"2026-12-08T16:55:00.000Z","date:Date:is_datetime":1,"date:Date:start":"2026-12-08T15:30:00.000Z","url":"https://app.notion.com/p/430ed3be185b8164a813c174426cc594"}
</properties>
<iconMetadata>{"type":"icon","icon":{"name":"calendar","color":"gray"}}</iconMetadata>
<content>
<meeting-notes attendees="user://bf1347d6-aee0-4248-bec6-8ed66d51573c" view-url="https://app.notion.com/p/430ed3be185b8164a813c174426cc594">
Componentes estruturais arquitetura Creditas <b><date start="2026-12-08" start-time="12:30" time-zone="America/Sao_Paulo" /></b>

<meeting-notes-section-summary>
### Tarefas

- [ ] Marcar reunião dedicada (monográfica) para discutir o tema de <b>Renda</b> com as partes envolvidas (crédito, comercial, formalização etc.) — Ricardo tinha insistido nessa pauta [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b804caf21c1327dd380bf]
- [ ] Adaptar o modelo de assinatura para Home Equity no <b>Signature Manager</b> [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b80a0a799d52796830207]
- [ ] Migrar o componente de assinatura da infraestrutura da SCD para a infraestrutura da FinTech (trabalho já em andamento) [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b8029ac5bfddfb2953c7d]
- [ ] Evoluir o componente <b>Person</b> para suportar Pessoa Jurídica (PJ) de forma completa — hoje só o mínimo está modelado [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b8086999bcc70f4e4db08][^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b80e98e2fd2b6491ddf27]
- [ ] Migrar produtos que ainda usam Person V1 para a versão V2 [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b805c8023e3d171e879b5]
- [ ] Definir e modelar as <b>relações entre Persons</b> (vínculo familiar e vínculo empregatório PF-PJ/CNPJ) com validação adequada [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b80c4b557cb5ae283ea9d][^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b80e1b8dcc565e9c09f45]
- [ ] Resolver a duplicidade de Person para PJ que é <b>empregadora</b> vs. PJ que é <b>parceira</b> (hoje tratadas separadamente, gerando confusão) [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b80798551f2feea34e1f4]
- [ ] Revisar e ajustar o mapa de componentes para incluir perspectiva de <b>pós-originação</b> (Loan/portfólio), não apenas originação [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b80bab97ffd76f8e840ef][^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b802893a0c70bcf7f303c]

---

### Progresso

<b>Motivação da reunião</b>

- O grupo trouxe um overview dos componentes existentes, em construção e ausentes, motivado pelas necessidades de Home Equity e pelos gaps identificados [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b8046ae0ffdaa0ecbac8a][^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b8008a11fed097f1c651e][^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b80d895bed55cc526b044]
- Há uma posição deliberada de <b>não iniciar outro projeto de modernização de plataforma</b> antes de consolidar a fundação de componentes — o argumento é que criar uma nova arquitetura sobre um produto ainda mal definido gera retrabalho [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b804dab1ed6ccb78aeb26][^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b80b6acccddf76cba052b]

<b>Estratégia de entrada na plataforma de originação</b>

- Para Seguros, a preferência é <b>postergar ao máximo a entrada na plataforma</b>, ganhando flexibilidade para entender o funil (conversão de \~3%) antes de se comprometer [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b80a9b563e5d1abfe3880][^https://app.notion.com/p/430ed3be185b80518537d6d2c4c3b697#430ed3be185b8040867decc3061c7432]
- A decisão de quando entrar na plataforma (início, meio ou fim da jornada) deve partir do <b>entendimento do negócio</b>, não da tecnologia [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b801198fee9283312e96e]
- O domínio de <b>pré-PQ (etapa de consideração/aquisição)</b> não foi trabalhado este ano por impactar diretamente marketing e conversão; é uma lacuna reconhecida [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b80e0a4a3fb62b2c4ed4d]

<b>Componentes de Jornada</b>

- Jornadas mapeadas: <b>Aquisição</b> (etapa inicial do cliente) e <b>Loan Application</b> (representação da originação — agrega dados de person, asset etc.) [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b8033bcc2c15d1bf0b70c][^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b802aa515e4d504bfd0bd]
- Alinhamento: Loan Application e Orquestração trabalham juntos — a Orquestração gerencia as transições de status, a Loan Application guarda o estado da proposta [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b80629687dc16d56e6aab][^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b80cf8b84c650e52e03c8]
- Decisão: <b>Loan não é uma jornada</b> em si, mas um resultado; as jornadas são Aquisição e Application [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b800c809bcd7f4cf6286d][^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b809a939ff0cfcf154552]
- O mapa apresentado está focado em originação e <b>não cobriu pós-originação</b> adequadamente — ajuste reconhecido [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b80bab97ffd76f8e840ef]
- Gestão de Portfólio é diferente da gestão de originação: é uma plataforma parametrizada, não uma jornada de orquestração [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b8022a14dd416f46a3b64][^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b8053b396ec9e6b133893]

<b>Componente Person</b>

- Duas versões em produção: <b>V1</b> (sem garantia de confiabilidade de dados — cada produto faz cópia local) e <b>V2</b> (dados confiáveis e unificados — alteração reflete em todos os produtos) [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b8034b687fe945e6cfd53][^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b804ca194fedaafdee4da]
- V1 aderido por: AutoFin, C2C, Seguros e outros produtos principais [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b800d879def0f7231c00c]
- V2 aderido por: AutoEC, Consignado, pós-originação, cartão de benefício e cartão de crédito [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b808e9ae8cc9959a26933]
- Home Equity ainda <b>não tem 100% de adesão</b> (suporte a PF sim, PJ não completamente) [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b80079c83f27f92722d11]
- Chave de identificação é <b>número de identificação fiscal</b> (não CPF especificamente) — suporta CPF, CNPJ e documentos internacionais (ex: RFC, DNI) [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b80ed8181d4f359e3ec4b][^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b8045bdc5db7009d9b26c]
- Campo mínimo obrigatório: apenas o número de identificação fiscal; e-mail não é obrigatório [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b80309be2f19680e72d41][^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b80f5b751fc64dd184ed4]
- Leads incompletos (apenas e-mail, sem CPF) existem no MLA e na SAG [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b801886a2dfcade703768]

<b>Componente Renda</b>

- <b>Não existe nenhum componente de Renda</b> na plataforma hoje [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b80da9012cc6e1ce716bf]
- Consenso: Renda deve ser um <b>componente separado</b>, integrado com Person, mas com lógica própria [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b803ca789f2efa1d58af0]
- Complexidade varia muito por produto: Consignado usa apenas margem; Home Equity tem composição complexa (salário, dividendos, aluguel, investimentos etc.) [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b80cfbc8ed82ba179e809][^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b803ca789f2efa1d58af0]
- Renda tem três dimensões: <b>informada, inferida e comprovada</b> [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b80759984f9f928ce65e0]
- Problema adicional: renda fica <b>defasada</b> com o tempo e precisa de mecanismo de inferência [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b809a9ff7ff7ec0332ebe]
- Dificuldade de governança: definir quem tem autoridade para alterar a renda de um cliente envolve múltiplas áreas (crédito, comercial, formalização) [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b8022881de2d0996602a5]

<b>Relações entre Persons</b>

- Já existe suporte básico de relacionamento (ex: familiar), mas <b>sem validação</b> do tipo de relação declarada [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b802e9423f0246ded4f66][^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b80e1b8dcc565e9c09f45]
- Home Equity usa essa informação (ex: prova de casamento para assinatura de contrato) [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b809a800fee562e2e28be]
- Necessidade identificada: adicionar <b>informação verificada</b> além da identificada [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b8060b605ef1063987281][^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b803b912ff329762ce072]
- Vínculo empregatício (PF → PJ/CNPJ) também não está modelado fora do Consignado [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b80c4b557cb5ae283ea9d][^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b8079b455faa564daa121][^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b80ccb04bd958aa097814]

---

### Bloqueios

- <b>Renda sem componente</b>: não há conceito de renda na plataforma; definição de escopo, fontes e governança é complexa e requer alinhamento amplo entre áreas [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b80da9012cc6e1ce716bf][^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b8022881de2d0996602a5]
- <b>Person V1 ainda em uso</b>: produtos com V1 não têm confiabilidade de dados, gerando cópias locais em cada produto; migração para V2 ainda incompleta [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b8034b687fe945e6cfd53][^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b805c8023e3d171e879b5]
- <b>Modelagem de PJ incompleta</b>: capacidade de PJ foi adicionada ao Person de forma mínima para Seguros; não cobre todos os dados necessários para Home Equity [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b8086999bcc70f4e4db08]
- <b>CNPJ de empregadores/parceiros não está no Person</b>: CNPJs de empresas parceiras e empregadores não estão centralizados, gerando duplicidade de registros [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b800ba4d8e70f3976ca5e][^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b80798551f2feea34e1f4]
- <b>Fronteira da plataforma indefinida</b>: falta um processo formal de design de solução para decidir o que entra na plataforma de originação e o que fica fora [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b8095a94ccea3c3376c58]
- <b>Domínio pré-PQ não discutido</b>: etapa de consideração (antes da PQ) não foi trabalhada e é uma lacuna reconhecida na arquitetura [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b80e0a4a3fb62b2c4ed4d]
- <b>Validação de relações entre Persons</b>: relações são campos abertos sem validação de veracidade, o que é uma carência para casos como Home Equity [^https://app.notion.com/p/430ed3be185b8164a813c174426cc594#430ed3be185b80e1b8dcc565e9c09f45]
</meeting-notes-section-summary>
<meeting-notes-section-notes>
<p />
</meeting-notes-section-notes>
<meeting-notes-section-transcript>
<line speaker="A">
Vamos!
</line>

<line speaker="B">
Vamos!
</line>

<line speaker="C">
Vamos.
</line>

<line speaker="D">
Obrigado.
</line>

<line speaker="A">
Obrigado.
</line>

<line speaker="C">
Não.
</line>

<line speaker="B">
Não.
</line>

<line speaker="A">
Boa noite.
</line>

<line speaker="B">
Não.
</line>

<line speaker="D">
Compartilha, falei.
</line>

<line speaker="B">
Não, não vem deixar.
</line>

<line speaker="A">
Salmo.
</line>

<line speaker="A">
Eu comentei o anterior, onde foi?
</line>

<line speaker="B">
E o momento anterior, né?
</line>

<line speaker="A">
Obrigado.
</line>

<line speaker="E">
Obrigado.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="A">
Muito louco.
</line>

<line speaker="A">
É bastante louco o documento que a gente já usou outra vez. Não tem a própria descrição.
</line>

<line speaker="D">
Obrigado.
</line>

<line speaker="F">
de um harness e então te mando a Tá, mas eu mando beber o que a gente tá aqui.
</line>

<line speaker="B">
E aí, vamos lá, né?
</line>

<line speaker="D">
Obrigado.
</line>

<line speaker="B">
...
</line>

<line speaker="A">
Tá, tá bom.
</line>

<line speaker="A">
Então, eu vou aqui...
</line>

<line speaker="G">
Bom, vamos lá?
</line>

<line speaker="B">
Quem começou a dizer?
</line>

<line speaker="A">
Tô nem achando mesmo o livro.
</line>

<line speaker="G">
Que bom ver sua vida.
</line>

<line speaker="B">
A nossa é a 100 mil.
</line>

<line speaker="A">
A lastração é a mesma.
</line>

<line speaker="A">
Tá.
</line>

<line speaker="B">
-Olá, senhor.
</line>

<line speaker="B">
-Olá, senhor.
</line>

<line speaker="G">
Até mais.
</line>

<line speaker="B">
Quem conversa na sala? Sou eu mesmo.
</line>

<line speaker="D">
Obrigado.
</line>

<line speaker="G">
Só a gente vê o negócio.
</line>

<line speaker="D">
...
</line>

<line speaker="H">
Orelha pode acontecer, então.
</line>

<line speaker="A">
Mas espero que a gente faça.
</line>

<line speaker="B">
Mas o que você está dizendo de praia?
</line>

<line speaker="D">
Beleza.
</line>

<line speaker="G">
Obrigado.
</line>

<line speaker="D">
É...
</line>

<line speaker="G">
É...
</line>

<line speaker="D">
Hoje, a gente trouxe aqui um...
</line>

<line speaker="G">
Olha, a gente trouxe aqui um batizão.
</line>

<line speaker="D">
Ah, não.
</line>

<line speaker="A">
Fato wax.
</line>

<line speaker="A">
Preciso dar aqui uma checada na pilastra.
</line>

<line speaker="I">
Aurelio, você pode estar um pouco mais perto do micro?
</line>

<line speaker="D">
Amém.
</line>

<line speaker="D">
Espera aí...
</line>

<line speaker="A">
Obrigado.
</line>

<line speaker="F">
O microfone está aqui.
</line>

<line speaker="B">
E aí Obrigado.
</line>

<line speaker="F">
Não vai passar as coisas.
</line>

<line speaker="B">
Tchau.
</line>

<line speaker="H">
Tchau, pessoal.
</line>

<line speaker="G">
Tá me tocando?
</line>

<line speaker="D">
Você está me escutando?
</line>

<line speaker="G">
Obrigado.
</line>

<line speaker="B">
Não falei disso mesmo.
</line>

<line speaker="G">
Não tinha medo de estar aí com o Tiago?
</line>

<line speaker="D">
Obrigado.
</line>

<line speaker="D">
Obrigado.
</line>

<line speaker="J">
Bom, cara...
</line>

<line speaker="B">
É, então, já tem...
</line>

<line speaker="G">
É, aquela cara que vai ficar louca, né?
</line>

<line speaker="D">
Não, não é assim.
</line>

<line speaker="A">
Um abraço, né?
</line>

<line speaker="D">
Não, não é assim.
</line>

<line speaker="D">
Tá me escutando melhor, Ricardo?
</line>

<line speaker="A">
Um abraço.
</line>

<line speaker="I">
Melhor, melhor, obrigado.
</line>

<line speaker="A">
Beleza, vamos lá.
</line>

<line speaker="B">
Beleza.
</line>

<line speaker="B">
A gente nasceu, eu sou um cristão federal, mas com uma crença de que a gente está nascendo muito ainda a partir da cidade de Hong Kong.
</line>

<line speaker="K">
A gente trouxe uma visão geral dos nossos componentes, acho que a discussão nasceu muito ali a partir das necessidades de home, de gaps, etc., E aí a gente vai passar um overview e ir direcionando a conversa À medida que as dúvidas foram surgindo aqui, os componentes específicos de necessidades de evolução que a gente tem.
</line>

<line speaker="B">
Até.
</line>

<line speaker="B">
E aí Obrigado.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
Estou com a letra D. Obrigado.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
E aí Obrigado.
</line>

<line speaker="K">
O Aurelio me perguntou sobre as minhas petaxias.
</line>

<line speaker="K">
Eu acho um pouco que...
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="F">
O objetivo para mim era...
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
Nesse caso, é o primeiro.
</line>

<line speaker="F">
Eu não queria começar de novo aqui com outro projeto de modernização.
</line>

<line speaker="F">
Neste caso, eu vou me equilibrar.
</line>

<line speaker="B">
Por dois motivos.
</line>

<line speaker="F">
por dois motivos.
</line>

<line speaker="B">
É.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
Tchau.
</line>

<line speaker="B">
E por sair da casa de casa.
</line>

<line speaker="F">
Primeiro porque tem algumas coisas de jornada, de configuração de produto, de proposta de valor, etc., que gostaria de revisitar.
</line>

<line speaker="F">
Como se me sabeu.
</line>

<line speaker="B">
E aí E aí Os cinco que se acham em sério, criam uma parte do passado, um outro que se reconhece.
</line>

<line speaker="F">
Então sinto que se a gente cria uma nova arquitetura, baseado no produto que a gente conhece, não necessariamente isso vai estar otimizado para o caminho que a gente quer adotar. Esse é o primeiro motivo. E depois tem um segundo motivo que não gostaria de entrar dentro de outro projeto de modernização de uma plataforma.
</line>

<line speaker="B">
Não é necessário que o próximo seja organizado ao lado do caminho que a gente quer alcançar. Isso não tem gravação. E depois tem um assunto que eu não gostaria de entrar, que é o problema de remuneração de uma plataforma.
</line>

<line speaker="F">
antes de garantir que tenha os grandes domínios de queridas que estejam bem assentados, bem estruturados, uma fundação sólida nos domínios principais.
</line>

<line speaker="B">
Antes de dizer tempo.
</line>

<line speaker="B">
Os grandes homens, a gente acredita, já vêm na... ...
</line>

<line speaker="B">
O que você acha?
</line>

<line speaker="F">
Eu falo dos seus domínios principais, componentes principais, aqueles setores do ace, do personagem, toda uma série de coisas que são bastante comuns e que sempre sentimos que não estão separados.
</line>

<line speaker="B">
Eu falo assim, eu não entendi nada.
</line>

<line speaker="B">
...
</line>

<line speaker="B">
E aí Tem por sempre.
</line>

<line speaker="F">
Também não são monolitos e tal, mas sempre tem código chumbado lá dentro e que ninguém se preocupa. Então, claro, a pergunta que ficava um pouco no meio, juntando as duas coisas, era primeiro, como fazer uma revisão quais são esses componentes que já estão 100%, aqueles que estão a 50%, aqueles que estão a 0%, Primeiro para diagnosticar, entender onde estamos, qual é o ponto de partida.
</line>

<line speaker="B">
Aqueles que estão...
</line>

<line speaker="B">
...
</line>

<line speaker="F">
Aí, segundo, fazer essa provocação de será melhor que a gente dedicasse recursos desse time de modernização.
</line>

<line speaker="B">
...
</line>

<line speaker="F">
ou essas pessoas que estão envolvidas em modernização, que estão acabando auto e estão acabando os seguros e tal, em vez de pular para outra plataforma nova, que tentemos assentar um pouco melhor essa parte de componentes antes de ir para essa nova plataforma e com isso damos tempo para a gente poder trabalhar.
</line>

<line speaker="B">
...
</line>

<line speaker="B">
Muito obrigado.
</line>

<line speaker="F">
Tô tentando que os agentes trabalhem por mim, mas não estou conseguindo.
</line>

<line speaker="F">
Eu sempre vou se planejando.
</line>

<line speaker="D">
Com certeza.
</line>

<line speaker="G">
Com certeza.
</line>

<line speaker="G">
Faz sentido? Faz sentido.
</line>

<line speaker="D">
Faz sentido, até porque quando a gente estava direcionando a estratégia de home equity ali, ela estava indo muito numa linha que A gente tinha algumas deficiências, ou seja, a gente sabia que ela ia ser replicada quase que multissimilar manualmente.
</line>

<line speaker="G">
Quando a gente está olhando isso como estratégia de conectividade, Ela está aprendendo muito uma linha que A gente tinha algumas deficiências, ou seja, a gente sabia que ela ia ser replicada quase que muito similar, normalmente.
</line>

<line speaker="D">
A gente não ia ter uma grande otimização da modernização com autosserviços, porque está faltando um monte de coisa ainda em termos de capacidade de plataforma.
</line>

<line speaker="G">
A gente não ia ter uma grande otimização da automatização, né? Ao serviço, óbvio, tá faltando um monte de coisa aí, né?
</line>

<line speaker="G">
em termos de capacidade de plataforma.
</line>

<line speaker="D">
A gente não tem um conceito claro de renda, ainda dentro da Credita, principalmente dentro da Credita de Home, que eu tenho muitos participantes também de uma família, A gente não tem validação de laudo, verificação de inspeção de imóvel, essas coisas assim, é tudo muito manual.
</line>

<line speaker="G">
A gente não tem um centro de renda, ainda que acredite, principalmente de bolo, que eu tenho inúteis participantes na minha companhia, a gente não tem validação de renda.
</line>

<line speaker="G">
Que lá é uma modificação de...
</line>

<line speaker="G">
expressão de golpe, essa coisa assim, é tudo muito manual.
</line>

<line speaker="D">
E inclusive a parte de contratos, que hoje A nossa plataforma Acreditas não suporta a home em nenhum momento, porque é outro modelo de assinatura que é diferente, é um outro clixac.
</line>

<line speaker="G">
E inclusive a parte de contratos, que hoje...
</line>

<line speaker="G">
A nossa plataforma da crédito não suporta a Roling em nenhum momento.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
Eu comprei.
</line>

<line speaker="B">
Eu sou um componente de visão encontrada. Eu sou um componente de visão natural encontrada. Eu posso ter um componente de...
</line>

<line speaker="B">
E me recordo que você era um pouco quebrado de vida, se eu não dava.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="G">
Porque é o único modelo de assinatura que é diferente. Como você acredita?
</line>

<line speaker="F">
Mas é algo de novo, não é? Para mim isso é um componente. É um componente de emissão de contrato e um componente de assinatura de contrato. Eu posso ter um componente de emissão de contrato, que é comum, porque o contrato se emite. E o contrato...
</line>

<line speaker="F">
Então você tem um contrato, e o contrato tem componentes, e o contrato tem assinantes, e o contrato tem...
</line>

<line speaker="B">
Sim, sim.
</line>

<line speaker="F">
todas as coisas óbvias de engenharia de código que você pensa no que está fazendo. Então cria componentes comuns e tem um componente que é a assinatura, que pode ser que seja uma assinatura interna, feita aqui com um código interno, ou pode ser com uma solução externa, como o QlikSign, o QlikSign, o que seja, ou pode ser que seja com cartório. Os três são jeitos de fazer. É tanto que o trabalho de que a gente estava mapeando para a Home App, é justamente nesse componente de assinaturas, de contratos, para suportar uma nova maneira de assinar que usa certificados ao invés da assinatura em tela, que é uma coisa que a gente se prendeu para o resto da E-Preditas agora, sem o Token.
</line>

<line speaker="B">
...
</line>

<line speaker="L">
Então, o trabalho de assinatura de informática para a mulher que tem perigo de ser rejeitada.
</line>

<line speaker="B">
...
</line>

<line speaker="B">
Passa o botão.
</line>

<line speaker="B">
E aí Obrigada.
</line>

<line speaker="L">
Obrigada.
</line>

<line speaker="B">
Obrigada.
</line>

<line speaker="L">
A gente sempre fala para o mundo que a gente não vai ter o balcão.
</line>

<line speaker="L">
Obrigada.
</line>

<line speaker="L">
Obrigada.
</line>

<line speaker="M">
Mas a gente já tem essa segregação do contrato e da assinatura. A gente sempre fala pelo nome mais global, que é Contrats, mas Contrats chama um componente chamado Signature, A partir das assinaturas, elas traçam o time.
</line>

<line speaker="D">
É ali que a gente vai fazer o balanceamento de fornecedores, CRI-Sign, DOC-Sign.
</line>

<line speaker="G">
A gente tem que fazer balançamento de fornecedores. Saiam, saiam.
</line>

<line speaker="D">
A gente suportaria, né?
</line>

<line speaker="F">
Quando a gente diz que a gente não está pronto, é isso.
</line>

<line speaker="D">
Mas a gente deveria desenvolver também a nossa forma também.
</line>

<line speaker="D">
O cartório.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="L">
Obrigada.
</line>

<line speaker="L">
Obrigado.
</line>

<line speaker="L">
E aí Tchau, tchau.
</line>

<line speaker="M">
Tem um modelo de assinatura para home que a gente precisa adaptar no Signature Manager e também tem uma questão só que aí a gente fez errado mesmo.
</line>

<line speaker="M">
que a gente colocou o componente na época do consignado, na correria, a gente criou esse componente naquela época e a gente colocou dentro da infraestrutura da SCD.
</line>

<line speaker="L">
Obrigada.
</line>

<line speaker="L">
Obrigada.
</line>

<line speaker="L">
Obrigado.
</line>

<line speaker="L">
Obrigada.
</line>

<line speaker="L">
Já está fazendo a migração.
</line>

<line speaker="B">
E aí...
</line>

<line speaker="B">
E aí Obrigado.
</line>

<line speaker="B">
...
</line>

<line speaker="B">
E aí E aí Boa noite, tchau, Deus te abençoe.
</line>

<line speaker="M">
Não faz sentido. Tem que estar na infraestrutura da FinTech e o time que está hoje com a maçã já está fazendo esse trabalho de tirar isso de lá.
</line>

<line speaker="F">
Mas isso são coisas que impactam no final do funil e tal, mas a mim, o que mais me preocupa, que vou para a minha história, a mim me preocupa muito com o começo do funil. Então, o exemplo de coisas que já a gente está vendo, Seguros é que de fato estou meio que querendo tirar a plataforma para o mais tarde possível.
</line>

<line speaker="B">
E aí E aí, galera.
</line>

<line speaker="F">
Quanto mais tarde esteja a plataforma, para mim é melhor.
</line>

<line speaker="B">
E aí, galera.
</line>

<line speaker="B">
Obrigada.
</line>

<line speaker="B">
...
</line>

<line speaker="B">
...
</line>

<line speaker="B">
Vem.
</line>

<line speaker="F">
Por quê? Porque então ganho flexibilidade. Se eu estou fora da plataforma, ganho flexibilidade. E o que acontece é que tem aí, como tem uma conversão de 3% de ponta a ponta, tem um monte de bagunça lá dentro. Então, conseguimos garantir que estamos entendendo bem o que é que faço, o que é que não faço, etc. Qual era o paradigma anterior? Tem um cliente, pega o CPF, bate o motor de cálculo.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="F">
Aí entra na plataforma, já foi.
</line>

<line speaker="F">
Então essa discussão é o que tem mais relevância aí.
</line>

<line speaker="B">
...
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="F">
A gente tem que querer entrar muito rápido dentro da plataforma de originação.
</line>

<line speaker="F">
antes de saber o que está acontecendo lá dentro, não necessariamente a melhor decisão.
</line>

<line speaker="B">
...
</line>

<line speaker="B">
E isso é o que eu vou ser despegado.
</line>

<line speaker="F">
E só depois você descobrirá.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="F">
Mas o que precisamos é garantir que, desde o ponto de vista do negócio, se fala pouco.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="F">
A gente tem que fazer isso. Então, sabendo que negócio quer fazer, aí a gente toma a decisão de se entra na plataforma no começo, no meio ou só no final.
</line>

<line speaker="B">
Então, a pergunta que eu tenho é se você vai fazer a minha lenda ou vai desistir?
</line>

<line speaker="B">
Se você está com a palavra, eu vou fazer a minha lenda ou vou fazer a minha lenda?
</line>

<line speaker="D">
Sim, a gente pode postergar a entrada na jornada com os componentes, né?
</line>

<line speaker="B">
Eu sei que é uma pergunta muito mais, mas eu acho que é uma pergunta muito boa, porque eu sei que hoje em dia, no começo, acontece muito a ver, eu não entendo a sala, eu não entendo a sala.
</line>

<line speaker="B">
Com o seu fraco.
</line>

<line speaker="B">
Eu tenho essa sensação de que se paramos para defender o propósito da monocromia de Cristo,...
</line>

<line speaker="F">
Pode entrar, botar um pecinho dentro da plataforma, porque você quer ter o person, mas não precisa entrar em tudo de coisas e rodar a PQ desde o começo, porque é assim como está feito. Uma plataforma de originação é uma plataforma de originação. Acontece com uma PQ, isso é óbvio. Mas é que tem coisas, Está na plataforma de originação, a gente tem que misturar tudo em um lugar.
</line>

<line speaker="D">
Essa parte aí é algo que a gente está...
</line>

<line speaker="F">
Então, eu tenho aí essa sensação de que se paramos um pouco para garantir que atendemos a proposta de valor para o cliente, que se unham para o cliente, etc., acabamos criando o melhor produto.
</line>

<line speaker="G">
Essa parte aí é algo que a gente está...
</line>

<line speaker="D">
A gente não tem muita definição do que acontece antes de APQ.
</line>

<line speaker="G">
A gente não tem muita definição, que é o que acontece antes da PQ. Por exemplo, essa definição da proposta do cliente, antes de entrar na jornada, e só ela.
</line>

<line speaker="G">
Mas a gente está fazendo, implicitamente, em seguro, está sendo feito o teste.
</line>

<line speaker="D">
Por exemplo, essa definição da proposta do cliente antes de entrar na jornada, isso está em acquisition, esse ponto. E...
</line>

<line speaker="D">
E é uma frente, um domínio que a gente Não tem explorado em discussão de como é que a gente melhora essa camada. A gente optou por isso esse ano, não tocar ali, porque isso envolve, impacta muito diretamente marketing, as ações e qualquer mudança ali, tem impacto alto de conversão. A gente preferiu atacar depois da PQ, mas é um domínio que a gente não tem discutido.
</line>

<line speaker="F">
...
</line>

<line speaker="B">
E aí Obrigado.
</line>

<line speaker="B">
E aí Quebrou a menina.
</line>

<line speaker="B">
...
</line>

<line speaker="B">
E aí, vídeo.
</line>

<line speaker="B">
De novo.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
E aí E aí Obrigado.
</line>

<line speaker="F">
Legenda por Sônia Ruberti E o cliente deixa de estar.
</line>

<line speaker="F">
E aí tem que estar falando "ô, abre meu print", que é exatamente o contrário.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
Boa noite.
</line>

<line speaker="B">
Tchau.
</line>

<line speaker="B">
...
</line>

<line speaker="B">
E eu acho que...
</line>

<line speaker="B">
-Entendemos que sim, o que é indicado por uma claração de origem é salva.
</line>

<line speaker="F">
Eu falo na placa do carro, eu falo aqui qual vai ser o preço. Sem entrar em... Então a gente viu que o do isso, está já acontecendo. Isso está meio que na plataforma. E eu acho que está sendo erradamente dentro da plataforma. Tchau.
</line>

<line speaker="F">
Porque se eu defino que a plataforma é uma plataforma de originação, isso não deveria estar dentro, deveria estar fora.
</line>

<line speaker="B">
Isso não é salvação.
</line>

<line speaker="B">
E aí Mas parece que o fato é que você está aqui para fazer o que?
</line>

<line speaker="B">
...
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="F">
Não me importa isso, a gente faz os testes e tal, mas me parece que nos faltou esse processo de design da solução de cliente para tomar a decisão de onde botar nossa fronteira. O que é isso e o que está fora. Mas conforme conseguir, parece que não se perdeu.
</line>

<line speaker="N">
Aí o que eu estou entendendo aqui, se eu não me conheço errado, é antes de transformar ele mesmo em um aluno na application, tem toda uma etapa antes que é empacotar tudo o que a gente precisa e entender que o cliente está ainda no processo de...
</line>

<line speaker="O">
Ainda não.
</line>

<line speaker="O">
O que você quer, rapaz?
</line>

<line speaker="O">
E aí...
</line>

<line speaker="O">
de...
</line>

<line speaker="N">
de prospecção, impressão do lead e aí só depois dessa etapa, de fato, entrar dentro da plataforma.
</line>

<line speaker="O">
E aí só depois dessa fala, que eu já estou me entrando...
</line>

<line speaker="O">
Obrigado.
</line>

<line speaker="O">
E essa é a questão.
</line>

<line speaker="O">
Obrigado.
</line>

<line speaker="B">
Não seria assim.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
E aí Tchau.
</line>

<line speaker="N">
Seria essa visão.
</line>

<line speaker="F">
Pode ser que seja uma... Se a plataforma é um tomador de pedidos, aí a resposta é não. Não seria assim. Senão que diretamente você tira o pedido e dá uma empréstimo que seja assim, assim e assado. Aí a plataforma pega, entrega, acabou. Isso é uma plataforma de originação. Sem precisar de estipo.
</line>

<line speaker="D">
É que me parece que a gente está voltando no tema da etapa de consideração que a gente tinha comentado, que a gente não avançou e meio que largou de...
</line>

<line speaker="F">
Está para consideração.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
Mais um pouco de...
</line>

<line speaker="B">
O que é isso?
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="L">
A gente não se movimenta com o cara.
</line>

<line speaker="L">
... e concorda que se ganha.
</line>

<line speaker="L">
Obrigada.
</line>

<line speaker="M">
A gente trouxe uma visão geral de componentes que a gente tem nesse momento.
</line>

<line speaker="M">
o que está sendo construído e o que a gente já detectou que faz sentido ter, mas não existe.
</line>

<line speaker="L">
Obrigada.
</line>

<line speaker="L">
Obrigada.
</line>

<line speaker="B">
Tchau.
</line>

<line speaker="F">
Não quero ficar aqui pertinho, não sei se você quer falar mais.
</line>

<line speaker="B">
E aí E aí Aí, assim...
</line>

<line speaker="F">
Eu falo porque você vai ter mais pertinho a negócio, senão vai ser difícil que...
</line>

<line speaker="G">
Tchau.
</line>

<line speaker="A">
E aí?
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="M">
Então a gente trouxe basicamente tudo o que a gente tem hoje já estruturado E aí a gente tem ali, né, Aurélia, uma questão...
</line>

<line speaker="L">
E aí Obrigada.
</line>

<line speaker="L">
Sim, pode acertar.
</line>

<line speaker="L">
...
</line>

<line speaker="L">
Obrigada.
</line>

<line speaker="L">
Obrigada.
</line>

<line speaker="L">
Obrigado.
</line>

<line speaker="L">
E aí Obrigada.
</line>

<line speaker="M">
Sim, coisas que estão em construção, coisas que já são uma dor e que a gente precisa resolver, mas que a gente hoje não definiu ainda. E alguns produtos e plataformas que a gente tem para suporte.
</line>

<line speaker="M">
E a gestão de portfólio, que a gente falou, que a gente já tem agora em andamento na primeira intérprete.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
Isso é de fato?
</line>

<line speaker="B">
Ups, é igual a um ciclo de burro.
</line>

<line speaker="B">
Eu...
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
De mais em mais.
</line>

<line speaker="F">
Onde está a plataforma? Onde está o portfólio? Ah, perfeito. Então, você está falando, a ver se se interrompe, as coisas que chamamos produtos, isto de fato aparece em um, dois, três, quatro, cinco produtos, tem outro que chama 30, tem vários de seguros que não estão aqui dentro. Tem uma série de coisinhas, se tu só lembraria disso.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="M">
Produtos pequenos nem todos, só o tomate grátis.
</line>

<line speaker="B">
Sinto-se...
</line>

<line speaker="B">
Sinto-se em um teu refém.
</line>

<line speaker="B">
E aí Sim.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="F">
Tu coloca no moders, em preço,Você está definindo o que seja, para que está por fora, não é que seja...
</line>

<line speaker="M">
-É menor.
</line>

<line speaker="F">
-É um pouco de inútil pensar que tem uma série de produtos de negócio e depois tem uma série de produtos que estão por fora. -Sim. -Não deve estar aqui.
</line>

<line speaker="L">
Não, é muito triste de contar.
</line>

<line speaker="M">
Não, é que a gente só quis demonstrar que a gestão de portfólio é uma coisa diferente dos produtos que eles têm ali a sua própria jornada, que utiliza por baixo todas as mesmas componentes e ativos.
</line>

<line speaker="L">
A sessão foi fora da reunião.
</line>

<line speaker="L">
Obrigada.
</line>

<line speaker="L">
Obrigada.
</line>

<line speaker="L">
Obrigada.
</line>

<line speaker="L">
Obrigada.
</line>

<line speaker="L">
E aí E aí E aí É...
</line>

<line speaker="M">
Na gestão do portfólio é um pouquinho diferente. Na gestão do portfólio a gente tem a gestão do portfólio como um todo.
</line>

<line speaker="M">
que usa, a gente está construindo para usar esses componentes, mas tem muito mais uma cara de que é uma grande plataforma parametrizada para atender o produto XYZ do que o que acontece mais na originação.
</line>

<line speaker="L">
Obrigada.
</line>

<line speaker="L">
O que você quer que eu faça com a sua boca?
</line>

<line speaker="L">
Obrigado.
</line>

<line speaker="B">
E aí E aí Obrigado.
</line>

<line speaker="F">
Acho que o ponto para mim é uma... Eu estou buscando aqui na plataforma que seja coerência. Então, o primeiro é o produto e depois o que vai ser a plataforma é a anticoerência. Mas depois, continuando, essa mesma luta...
</line>

<line speaker="B">
...
</line>

<line speaker="O">
Então, me dá certo?
</line>

<line speaker="F">
Então, me dá a sensação que vocês deveriam falar: "Eu vou ter uma gestão do portfólio, mas uma gestão da originação".
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
E aí...
</line>

<line speaker="B">
E aí Obrigado.
</line>

<line speaker="B">
...
</line>

<line speaker="B">
Faltou.
</line>

<line speaker="F">
Então, essa gestão da originação, hoje em dia, são três jornadas de orquestração, de invento, e a gestão do portfólio ainda não tem nada para orquestrar a vacio. Mas tentemos medir. Se essa é a visão, acho que é importante que a gente caminhe para isso.
</line>

<line speaker="M">
Acho que dá para a gente ajustar.
</line>

<line speaker="B">
E aí Beleza?
</line>

<line speaker="M">
E... Não, eu ia falar isso mesmo. Eu ia falar isso mesmo.
</line>

<line speaker="F">
Tá?
</line>

<line speaker="F">
Beleza? Então, aí, jornadas de manifestação, só daí.
</line>

<line speaker="M">
O que é que está lá agora?
</line>

<line speaker="L">
Já está lá?
</line>

<line speaker="D">
Não, o que a gente tem de jornalização são os componentes basicamente principais nessa camada de jornada. A gente tem a aquisição, que é Tem toda essa etapa inicial do cliente, quando ele encontra a Credito pela primeira vez e ele começa a prospectar ali.
</line>

<line speaker="G">
Não, o que a gente tem de jornal na locação são os componentes basicamente principais nessa camada de jornal. A gente tem a aquisição, que é toda essa etapa inicial do cliente, quando ele compra aquele tipo de atendimento e ele começa a prospectar ali, né?
</line>

<line speaker="G">
colocar dados, colocar o valor que ele quer, o form, o obligation, que é a representação da organização, É, ou seja, uma vez que eu faço a autoparca no PostLog, é a primeira porta ligada que agrupa todos os dados de...
</line>

<line speaker="D">
Colocando dados, colocando valores que ele quer, o application que é a representação da originação, ou seja, no momento que eu faço o top up, o first loan é a primeira porta de entrada que agrupa todos os dados de personal asset.
</line>

<line speaker="D">
Essa é a parte de formalização completa da proposta.
</line>

<line speaker="M">
E também a gente faz o passo de negociações, né?
</line>

<line speaker="G">
É, essa é a parte de formalização completa da autoparca. Mas Loan Application não parece que seja algo...
</line>

<line speaker="F">
que esteja na geração concreta, parece que é uma preparação porque é application, não é?
</line>

<line speaker="B">
Isso, é...
</line>

<line speaker="D">
da operação.
</line>

<line speaker="L">
Qual que é a proposta?
</line>

<line speaker="F">
É tudo do processo.
</line>

<line speaker="M">
É ali que eu gravo a indicação X no dia tal, então o acento, a gente deu tal proposta.
</line>

<line speaker="F">
Mas se for assim, porque se eu me sigo um pouco com a lógica da jornada, A orquestração parece outra coisa, tá? Mas se eu penso na jornada, eu teria a decisão, o mundo do línforo, Eu teria load application, mundo originação, e eu teria load, que seria o resultado do final.
</line>

<line speaker="B">
Sim, aí logo você fica louco.
</line>

<line speaker="D">
É que a gente acabou trazendo aqui uma visão muito de ordinação e não trouxe foco na plasiorização.
</line>

<line speaker="D">
Tanto que a gente notou...
</line>

<line speaker="F">
Então, por que o load está em outro mundo diferente do mundo da load application? Por que acontece isso?
</line>

<line speaker="G">
A gente acabou trazendo aqui uma visão muito de hoje em casa, mas hoje em dia não posso falar sobre uma pós-applicação.
</line>

<line speaker="G">
Tanto é que a gente não falou sempre de coisas, por exemplo, funk, não falou se Billy.
</line>

<line speaker="D">
...
</line>

<line speaker="D">
O design está muito focado para a originação, não para a proposta. Por isso que está com essa...
</line>

<line speaker="G">
O desenho está muito focado para a imaginação, não para a proposta. Por isso que dá para essa...
</line>

<line speaker="D">
Essa falha aí, é que o outro ali é o final do filme.
</line>

<line speaker="G">
Essa fase, tá?
</line>

<line speaker="D">
Mas é, concordo com o...
</line>

<line speaker="B">
E aí E aí Tchau.
</line>

<line speaker="G">
Eu vou fazer outra, a gente se vê no final do vídeo.
</line>

<line speaker="F">
Tá bom, legal.
</line>

<line speaker="G">
Mas eu vou falar com a...
</line>

<line speaker="F">
Mas, por outro lado, vocês estão certos em que Loan não é uma jornada.
</line>

<line speaker="M">
Não, é uma jornada de referências.
</line>

<line speaker="F">
E a jornada é a jornada de aquisição e a jornada é a application.
</line>

<line speaker="M">
É, inclusive, é isso. Bom, a gente também já levou o valor à application. para as renegociações. Então, a gente vai fazer a extensão de prazo Vamos ao serviço.
</line>

<line speaker="M">
Então a gente vai usar a representação para encontrar essa operação, assim como a gente faz em First Loan no Copa.
</line>

<line speaker="L">
Obrigado.
</line>

<line speaker="L">
Obrigado.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
E aí E aí Obrigado.
</line>

<line speaker="B">
Eu estava...
</line>

<line speaker="B">
E aí Obrigado.
</line>

<line speaker="F">
Legal, vamos passar aí, não tenho mais dúvidas, mas se não, não...
</line>

<line speaker="P">
A orquestração e a long application são coisas que acontecem muito juntas, porque é justamente a orquestração que cuida das mudanças que acontecem.
</line>

<line speaker="Q">
Long application é o status, o status da proposta nesse momento. Que orquestra todo processo.
</line>

<line speaker="P">
Então eles trabalham muito juntos.
</line>

<line speaker="L">
É, eles estão me chamando. Beleza. E aí?
</line>

<line speaker="B">
Isso.
</line>

<line speaker="D">
Aí a gente tem os componentes básicos daquele dia, que são os fundamentais. A gente tem a IPF, a SunAsset, né? Docs, que são para armazenar documento.
</line>

<line speaker="D">
É, a gente tem peça, tá?
</line>

<line speaker="B">
Isso.
</line>

<line speaker="G">
Estamos muito em barrasco.
</line>

<line speaker="F">
E aí estamos juntos em plataforma e componentes.
</line>

<line speaker="G">
Aí temos componentes básicos e são os que contam a memória. O Inversal, o Asset, o Document, para fazer a formação.
</line>

<line speaker="F">
Vamos mais devagar, um por um?
</line>

<line speaker="G">
Sim, o Inversal está. O Inversal em produção é estável? Isso.
</line>

<line speaker="D">
Ele é uma plataforma que está estável, ele funciona e ele é...
</line>

<line speaker="D">
Ele aprende a nossa necessidade hoje, tá, Daniel?
</line>

<line speaker="B">
Não, não tem certo para fazer o que está dizendo.
</line>

<line speaker="D">
É que se for pensar de sinalização, nenhum...
</line>

<line speaker="D">
Obrigado.
</line>

<line speaker="B">
Sim, ok.
</line>

<line speaker="B">
...
</line>

<line speaker="G">
Ele é uma plataforma que está estável, ele funciona e ele atende a nossa necessidade hoje.
</line>

<line speaker="F">
Mas hoje tem 100% de adesão? Não tem 100% de adesão. Não poderia...
</line>

<line speaker="G">
Ok. É que...
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
...
</line>

<line speaker="D">
Não, o que eu quero dizer é...
</line>

<line speaker="D">
Não, é que em rendas não existe nenhum componente, nenhum conceito de rendas ainda.
</line>

<line speaker="F">
É que É avisado do backlog de coisas pendentes em cada um dos componentes.
</line>

<line speaker="Q">
Persona está produzida, está sendo utilizada, mas tem um backlog de trabalho pendente.
</line>

<line speaker="G">
Obrigado. Estou com medo.
</line>

<line speaker="D">
Toma ele.
</line>

<line speaker="D">
Obrigado.
</line>

<line speaker="G">
É, mas só se for a foto mágica de hoje.
</line>

<line speaker="D">
...
</line>

<line speaker="B">
Sim.
</line>

<line speaker="D">
Não, concordo. Esse caso é, por exemplo, o Asset. O Asset funciona muito bem hoje. Ele está estável, muito bem para alta, mas ele não está sempre sendo estável para alta.
</line>

<line speaker="G">
A mágica de hoje eu posso.
</line>

<line speaker="F">
Eu posso ter componentes que estão super bem desenhados, maravilhosos, ótimos, isso é um objetivo, uma dimensão, e outra vez, se esse componente que é maravilhoso, que é ótimo, está dando serviço ao resto. Um componente que é perfeito para um produto, mas é imperfeito para outro produto, porque outro produto tem uma nuance. E aí já não serve o person para cobrir aquele outro produto.
</line>

<line speaker="G">
No caso, por exemplo, o Acer. O Acer funciona muito bem hoje. Ele está estável e muito bem para a hora. Mas ele não está 100% estável para a hora. Pegando os votos principais, o PERSON, como você definiria essa dupla dimensão?
</line>

<line speaker="B">
...
</line>

<line speaker="B">
Quinta...
</line>

<line speaker="B">
Sim.
</line>

<line speaker="D">
Assim, é...
</line>

<line speaker="G">
Grau de desenvolvimento do PERSON e depois grau de adopção. Resumo a meio. Adopção primeiro. Quem tem o PERSON 100% implementado?
</line>

<line speaker="D">
A Aerson hoje tem duas versões de perto, tá?
</line>

<line speaker="D">
Reperça o P1, repersa o P2.
</line>

<line speaker="G">
É... É essa ou hoje, é claro. A gente tem duas versões para essa, tá? A gente vai ficar essa ou a outra. Essa ou a outra hoje.
</line>

<line speaker="D">
peço hoje a adotar o 514.
</line>

<line speaker="G">
Peço hoje a votar 100% de tudo.
</line>

<line speaker="D">
100%: Autofin, C2C, todos eles estão usando, inclusive o seguro também está usando.
</line>

<line speaker="G">
CQC, AutoFin, CQC, todos eles estão usando, inclusive o CQC também está usando.
</line>

<line speaker="D">
Peça o V2.
</line>

<line speaker="D">
AutoEC está usando, consignado e toda a parte de pós-originação está utilizando também, inclusive cartão de benefício e cartão de crédito.
</line>

<line speaker="D">
1 e 2 é a confiabilidade dos dados a V2 a gente fez uma série de portões de segurança de validação de dados onde a informação que está impresso eu posso usar ela para me confiar.
</line>

<line speaker="G">
O PS1 e o PS2. O AutoX está usando, o CQC e toda a parte de pós-autorização está utilizando também. Inclusive cartões de... cartão de prejuízo e cartão de crédito.
</line>

<line speaker="F">
Qual a diferença entre o I2?
</line>

<line speaker="G">
O I2 e a confiabilidade dos dados. A V2 a gente fez uma série de segurança de validação de dados. onde a informação está imersa e eu posso usar ela para me confiar.
</line>

<line speaker="G">
Então, o que você está falando é que a última versão está só em uma série de produtos.
</line>

<line speaker="D">
Já na peça B1, a gente não tem confiabilidade nos dados e isso fez com que cada produto criasse uma cópia do dado dentro do seu produto.
</line>

<line speaker="D">
Essa V2 é o mesmo dado, ou seja, você altera o nome de um cliente, ele reflete em todos os produtos ao mesmo tempo e todo mundo se beneficia daquela informação.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
É isso aí.
</line>

<line speaker="G">
E tem alguns produtos que ainda não se aderiram à última versão. E na agenda de home equity que a gente estava levantando, da Glória, tem uma evolução em persons, por exemplo, porque em home equity existe a figura da pessoa jurídica, e a gente tem que evoluir em persons para não só ser pessoas físicas, mas pessoas jurídicas também.
</line>

<line speaker="B">
Existe a figura da pessoa.
</line>

<line speaker="B">
É isso.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="O">
Obrigado.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
Tchau, tchau.
</line>

<line speaker="B">
E se está...
</line>

<line speaker="B">
...
</line>

<line speaker="B">
Amém.
</line>

<line speaker="F">
O próximo salão está aderido para a Home Equity.
</line>

<line speaker="B">
A sua perna.
</line>

<line speaker="F">
Mas só para a PIF, mas está para a PJ.
</line>

<line speaker="F">
Então não tenho 100% de ação dentro de Home Equity.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
Sim.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
...
</line>

<line speaker="B">
Qual é a sua intenção?
</line>

<line speaker="B">
E aí E aí Então, está focalizado cada um.
</line>

<line speaker="F">
Tenho que criar alguma coisa, uma mudança no Person que afeta a outra dimensão. Quando o Person está desenvolvido, não está perfeito ou não. Então, agora pegamos a outra dimensão, desenvolvimento do Person. Qual é o grau de completude do Person? Qual é a grandeza inicial do Person? Porque o Person, a gente lembra que a gente falou no passado que podia ser muito grande, médio ou pequeno. E se não estou errado,...
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="D">
Deixar.
</line>

<line speaker="F">
Deis campos ou...
</line>

<line speaker="D">
Não, deve ter, não sei agora de cabeça, mas a gente está falando de uns 30, 40 campos aí.
</line>

<line speaker="F">
Trinta...
</line>

<line speaker="G">
Eu tenho a opção de ter tudo isso, mas não todos os clientes, todos os produtos vão ter que entrar no guarda-cabeça.
</line>

<line speaker="D">
A gente tem todos dados da pessoa, nacionalidade, dados de nascimento. O social, o endereço, tudo bem.
</line>

<line speaker="B">
Não, ele vai usar o que faz sentido para aquele produto. Obrigado.
</line>

<line speaker="D">
Minimum ACPF, só.
</line>

<line speaker="D">
Só se...
</line>

<line speaker="D">
Nem me ouve a obrigada.
</line>

<line speaker="F">
Está modelado e pode usar uma parte ou outra. Vai ter um requerimento mínimo. Só CPF.
</line>

<line speaker="G">
nem e-mail nem e-mail é obrigatório CPF é sim eu queria fazer o login a conta mas ele não é obrigatório é a que eu peço porque isso acontece em cenários de economia às vezes eu estou recolhendo uma pessoa que é uma ela participa como propriedade daquele imóvel Mas eu tenho usuários com e-mails em CPF, isso existe.
</line>

<line speaker="D">
No final...
</line>

<line speaker="D">
É, acaba sendo, mas ele não é obrigatório de diversos, né? Porque isso acontece com cenários de home, né? Às vezes, home, eu estou ligando uma pessoa que é proponível, ela participa como proprietária daquele imóvel, Ela só tem os dados básicos dela, mas eu não entrei em contato com ela.
</line>

<line speaker="D">
É por isso que ela não tem como obrigatório.
</line>

<line speaker="B">
Isso é estarão.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="F">
Isso quer dizer que eles não estão em uma pessoa, estão em algum outro lugar.
</line>

<line speaker="B">
Os vários...
</line>

<line speaker="F">
Eu tenho usuários que têm e-mail, mas não têm CPF.
</line>

<line speaker="D">
Hoje, na Creditas, Depende, o usuário está tendo autenticação?
</line>

<line speaker="G">
Hoje naquele título, você...
</line>

<line speaker="G">
Dependendo, o usuário, a identificação, Obrigado.
</line>

<line speaker="D">
-Ozul.
</line>

<line speaker="O">
É ouro.
</line>

<line speaker="F">
O cara que vem e me fala: "Olá, este é o meu e-mail", tá bom?
</line>

<line speaker="B">
Beleza, não está impresso. Não está impresso.
</line>

<line speaker="D">
Sérgio, Sérgio.
</line>

<line speaker="D">
Se a pessoa preencher um formulário lá só para receber notícias de acreditação, se manter atualizado, por exemplo, essa pessoa não vai ter pressa.
</line>

<line speaker="F">
Isso se armazena em algum lugar, concorda? Nós também.
</line>

<line speaker="M">
Isso é difícil, né?
</line>

<line speaker="R">
Provavelmente cada um tem que ir para uma etapa.
</line>

<line speaker="G">
Então eles são formulados só para receber notícias, para que se mantenham avisados, por exemplo? Essa pessoa não vai dar a resposta.
</line>

<line speaker="D">
Só tem a partir do momento que a pessoa for nesse CPF dela. Obrigado.
</line>

<line speaker="O">
...
</line>

<line speaker="O">
Obrigado.
</line>

<line speaker="O">
E é o limite que pode atingir, mas eu só vou te cuidar.
</line>

<line speaker="O">
Tem lá.
</line>

<line speaker="O">
A gente não escreveu o que a gente fez com essa produção.
</line>

<line speaker="O">
Obrigado.
</line>

<line speaker="D">
Ok. Tchau.
</line>

<line speaker="G">
Parece que o órgão é... É da taxa de tráfego. Daquela relação. Tem a partir do momento que a pessoa for receber a data.
</line>

<line speaker="F">
Então, isso está em alguma base...
</line>

<line speaker="N">
Está no MLA, por exemplo, tem esse caso. E está na SAG, a gente também tem esse tipo de informação. É o lead incompleto, que a gente chama. É o salão de um tipo de dado. Tem lá. E aqui existe uma surpresa se ele tem mesmo essa informação também. Pelo menos na SAG. Beleza.
</line>

<line speaker="B">
E a pessoa quando...
</line>

<line speaker="B">
Alô, Rafa.
</line>

<line speaker="B">
De...
</line>

<line speaker="B">
Como mínimo.
</line>

<line speaker="B">
É.
</line>

<line speaker="F">
Ok, então tem o person, portanto tem dados cadastrais, com um mínimo CPF.
</line>

<line speaker="F">
e é está aderido ou os outros principais na última versão e está aderido por todos os produtos na versão anterior aí tá falando que fala deles os outros produtos se eu quero ver se não fosse uma carência que tem uma dentro do verso 2 o mas não falou que falta algo como evolução de partir de pf para pj Tchau.
</line>

<line speaker="B">
Sim, sim.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
E... É...
</line>

<line speaker="B">
Boa noite.
</line>

<line speaker="B">
E aí Outros.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
Obrigado. Fala.
</line>

<line speaker="B">
...de partir de uma...
</line>

<line speaker="B">
-Você quer?
</line>

<line speaker="B">
-Sim.
</line>

<line speaker="F">
Isso é algo que falta ou podemos querer a pessoa me acompanhar.
</line>

<line speaker="B">
Tchau.
</line>

<line speaker="D">
Isso, a gente adicionou essa capacidade de PJ em person para atender os cenários seguros, é restringente.
</line>

<line speaker="F">
Temos que assistir esse assunto.
</line>

<line speaker="D">
Está suportado ali, só que a gente não modelou corretamente todos os dados de uma pessoa jurídica. Ele colocou só o mínimo necessário para se ver se conseguia seguir.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
...entendem?
</line>

<line speaker="D">
Isso, ele lá usa o efeito...
</line>

<line speaker="G">
A gente solou essa capacidade O que é o PHP? Tchau.
</line>

<line speaker="D">
O...
</line>

<line speaker="G">
É RFC, que é o documento que está usando também.
</line>

<line speaker="O">
É, é, sim.
</line>

<line speaker="D">
Acho que era esse aí.
</line>

<line speaker="D">
É o nome do documento que não recuei. Está usando também, não é? Está usando o documento.
</line>

<line speaker="B">
Bom dia, presidente.
</line>

<line speaker="F">
Com a União de CPF colocando o documento de pesca.
</line>

<line speaker="D">
Volta que a gente tem um identificador lá chamado número de documento principal da pessoa.
</line>

<line speaker="D">
Então, hoje a gente suporta três documentos.
</line>

<line speaker="G">
A gente tem um aplicativo lá chamado Mundo de Documentos Principal do Rio de Janeiro. Então, a gente tem um documento, a gente suporta o documento do México, suporta o CPF e suporta o CPJ.
</line>

<line speaker="D">
A gente suporta o documento doméstico, suporta o CPF e suporta o CVPJ. Então, por exemplo, eu poderia ter um TNI aí que está passando documento espanhol também.
</line>

<line speaker="G">
Então, por exemplo, poderia ter um DNI ali, supondo que eu vou ver todo o esforço também.
</line>

<line speaker="D">
Então peço a votar escalado para ter esse tipo de situação.
</line>

<line speaker="B">
O nome de discussão.
</line>

<line speaker="D">
A questão de se apresentar no dia a dia, que é bastante interessante.
</line>

<line speaker="B">
Não é CPET. Acho que ele está CPET.
</line>

<line speaker="D">
Então o número de identificação é o único, ele é validado, ele tem regra de validação, não é inventado um número ali para cada país.
</line>

<line speaker="B">
Muito obrigado.
</line>

<line speaker="B">
Você me ligar?
</line>

<line speaker="G">
Tá bom. Então, o peço está escalado para... Perfeito.
</line>

<line speaker="F">
Então, o peço, portanto, a chave não é CPF, se não é número de identificação fiscal.
</line>

<line speaker="G">
Ou número de identificação fiscal.
</line>

<line speaker="F">
Perfeito.
</line>

<line speaker="G">
E aí, o campo é o caso? É o que a gente, no dia a dia, faz. Tá bom.
</line>

<line speaker="F">
Mas o campo não é CPF.
</line>

<line speaker="G">
Não é CPF.
</line>

<line speaker="F">
O campo está travado há nove dias.
</line>

<line speaker="G">
Ele é o único, ele é validado, ele tem regras de identificação.
</line>

<line speaker="F">
Perfeito. Então, está lá bem. O gráfico está controlado e está aderido também a ele. Legal.
</line>

<line speaker="B">
Aí, quebraste.
</line>

<line speaker="F">
Aí, o que mais nos falta do Persson?
</line>

<line speaker="F">
A gente tinha falado algumas coisas que nos estão aqui, uma delas, por exemplo, era UEF, unidade familiar, o link entre dois férsons.
</line>

<line speaker="B">
Obrigado, João.
</line>

<line speaker="B">
E a...
</line>

<line speaker="B">
Só o chapéu.
</line>

<line speaker="B">
E aí...
</line>

<line speaker="B">
...
</line>

<line speaker="D">
A gente tem hoje, desde o começo, há muitos anos já, que é o relacionamento.
</line>

<line speaker="F">
Esse era um, e o outro é o link entre um empregado e um empregador, de um CPF a um CNPJ, que é o link de emprego. Então, são duas relações que se ocorrem entre férsons.
</line>

<line speaker="D">
Posso vir bolar quem é minha mãe, quem é meu irmão, quem é meu vizinho, dá para ter esse relacionamento de perto. A gente usa essa informação hoje, o homem é o que mais usa bem feita essa informação. Obrigado.
</line>

<line speaker="B">
...
</line>

<line speaker="G">
A gente tem hoje dentro do person muitos anos já, que é o relacionamento. Posso manipular quem é irmão, quem é irmão, quem é filho, que dá para ser esse relacionamento que tem person. A gente usa essa informação hoje, o único que mais usa é o beijo que ele está sendo.
</line>

<line speaker="F">
Mas dá para ter, é como falaram, eu te deixo aqui um campo que você pode colocar bolso e toda a seta que você coloque bolso. Isso não quer dizer que está modelado. e uma verificação, tal, tal, tal... É isso mesmo?
</line>

<line speaker="B">
E o que eu não quero é que a sala não tenha nada.
</line>

<line speaker="B">
E a ilha não tem nada.
</line>

<line speaker="D">
É um campo aberto que permite eu vincular outra person Então assim, eu não consigo inventar um dado ali, eu preciso ter uma peça cadastrada para poder vim colar uma outra peça.
</line>

<line speaker="D">
Agora, não existe hoje, acredita, nenhuma validação que a pessoa é realmente mãe ou é marido.
</line>

<line speaker="D">
Não, não. Não, depende.
</line>

<line speaker="D">
Dentro de perto não existe hoje nenhuma qualificação que faz isso.
</line>

<line speaker="G">
É um campo aberto que permite a gente colar outra peça. Não sei, não consigo evitar algum dado de se ter uma peça cadastrada para poder vir colar outra peça. Agora, não existe hoje nenhuma validação que a pessoa realmente existirá. Existe. Não existe em todo o caso. Eu acho que isso é uma carência.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
A gente vai ter que ir ver.
</line>

<line speaker="B">
Ah, valeu.
</line>

<line speaker="B">
Já sabe, o que é a pessoa A, a pessoa B,...
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="F">
O que é o liquidificador? Isso existe em formalização. Essa formalização, ele vai pegar e para poder assinar o contrato, vai ter que garantir que tem a prova de casamento entre a pessoa A e a pessoa B, porque eles são necessários para fazer a assinatura do contrato de home equity, senão não se pode validar.
</line>

<line speaker="O">
Você queria colocar uma etapa de verificação.
</line>

<line speaker="D">
É, é que hoje a gente tem validação, isso. Teria que ter verificado. Porque hoje é um campo aberto, né? E aí tem outro ponto que chama.
</line>

<line speaker="O">
Obrigado.
</line>

<line speaker="O">
A gente sabe que aquilo é...
</line>

<line speaker="N">
Sim.
</line>

<line speaker="N">
Ah!
</line>

<line speaker="O">
E a gente vai ter a informação identificada.
</line>

<line speaker="N">
E a gente vai ter informação verificada.
</line>

<line speaker="O">
Não importa o que a gente não intervente.
</line>

<line speaker="O">
...
</line>

<line speaker="O">
É...
</line>

<line speaker="O">
Obrigado.
</line>

<line speaker="B">
Então, vamos lá.
</line>

<line speaker="D">
É, ele disse que tinha uma coisa que era uma atitude do homem, O que é o salário da pessoa?
</line>

<line speaker="N">
Tem uma outra coisa que a gente não tem também, que é uma informação inferida. A gente vai encontrar essas relações. Que aí você já deu um modelo ou alguma coisa do tipo que você acredita. Perfeito. Pegar nossa base como um todo e entender qual é a relação.
</line>

<line speaker="F">
Mas esse tipo de modelagem, eu entendo que existe em todo, de alguma forma, em metodologia. Isso acontece em renda. Renda informada, renda inferida, renda comprovada. A agenda obviamente é um componente bem relevante para a gente, isso onde está modelado.
</line>

<line speaker="G">
Qual é a renda dela, né?
</line>

<line speaker="D">
E qual é a empresa, as fontes de dados que...
</line>

<line speaker="D">
... que venha a Sargento de Si.
</line>

<line speaker="D">
Hoje é essa informação que está sendo usada, que a gente manda para motores, que a gente manda para as políticas, 20% hoje dessa informação. Uma informação cadastral e depois é usada para política. Perfeito.
</line>

<line speaker="G">
E qual é a imprensa que ela... ou as fontes, os dados, a grafite que vem essa renda em cima, tá? Certo. Hoje, essa informação que é a segunda aula, a gente manda para os autores, a gente manda para as políticas, eles peçam hoje essa informação. Uma informação que é a da escola e depois é usada...
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
...
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
E faz pra mim.
</line>

<line speaker="F">
Perfeito. Então, aí eu gosto de trazer um ponto, que essa agenda é simples o suficiente quanto para que seja um campo colocado lá no person normal ou tem vida própria, voltado à complexidade. Normalmente acaba sendo isso, ser muito complexo, tu tá querendo um componente separado e faz aí, não?
</line>

<line speaker="B">
E aí Tchau.
</line>

<line speaker="F">
E aí esse negócio é diferente em cada reúno.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="F">
Cada reúno tem que falar uma coisa diferente. Consignado tem que falar que não querem saber.
</line>

<line speaker="B">
É...
</line>

<line speaker="F">
em um extremo, porque no final isso é a margem de consignação que é relevante e o Homemade vai falar tudo o contrário, que a agenda é bem complexa porque tem muito pequeno empresário, que tem dinheiro que ele retira da empresa, tem dinheiro que ele pega de dividendos da empresa, tem outro negócio que renda os imóveis que tem alocados, tem uma série de coisas que são investimentos, tem um monte de vacunça lá dentro.
</line>

<line speaker="B">
E aí Obrigado.
</line>

<line speaker="B">
...
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
E aí E aí Cada um deles entra em uma linha, a renda do aluguel, a renda da empresa, a renda do salário, e aí tem uma composição que se dependerá dos motores.
</line>

<line speaker="B">
A ideia é que a gente está com a mão.
</line>

<line speaker="B">
A gente está de boa.
</line>

<line speaker="G">
Por que isso é relevante para mim?
</line>

<line speaker="F">
Porque quando pegamos e vemos aí transversal diferentes produtos, a gente tem a sensação de que os chineses estão tratando mal a gente.
</line>

<line speaker="F">
Exatamente, uma visão muito do lead, application, e a solicitação, quanto a renda que é presa para fazer isso, comprovou, acabou.
</line>

<line speaker="O">
Obrigado.
</line>

<line speaker="B">
E aí Jô, linda, calma.
</line>

<line speaker="B">
Quando a gente prepara o serviço como boca, a gente já pergunta: Nisseia, é o que eu perguntei.
</line>

<line speaker="F">
nem faz pergunta, nem se preocupa se tem outra fonte de renda e nada do estilo.
</line>

<line speaker="B">
E nada mais.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="F">
Então dá a sensação o que é a superfície de um componente separado que se já foi orquestrado entre os diferentes produtos.
</line>

<line speaker="B">
Ok.
</line>

<line speaker="B">
O que você está... O que você está...
</line>

<line speaker="B">
E aí E aí E aí E aí Obrigado.
</line>

<line speaker="F">
E que um cara não possa unilateralmente mudar a agenda que está daquele cliente, e uma renda que é de composta.
</line>

<line speaker="B">
E aí E aí E aí, ó.
</line>

<line speaker="B">
Tchau.
</line>

<line speaker="B">
E aí Obrigado.
</line>

<line speaker="B">
E aí, você vê, tem uma pegada na frente do alvo e ele fica assim.
</line>

<line speaker="B">
E tal.
</line>

<line speaker="F">
E para cada produto pode ser que a renda seja diferente, a que você aceita. Em um home equity você vai pegar renda familiar, conjunta, em um consignado vai pegar a renda CLT individual, só do salário, em um auto equity não vai pegar a renda conjunta, mas vai pegar outros tipos de renda diferentes, vai pegar a renda dele, como CLT, e vai pegar a renda do aluguel que ele recebe. Então, a mim me parece que a resposta ao ponto que você está discutindo é que a renda tem que ser um componente separado e que pode estar obviamente integrado com uma pessoa, mas que tem que ser pensada.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
...de pagar, como eu já falei, um mínimo de caráter, um mínimo de caráter, mas é bem exato.
</line>

<line speaker="B">
Tchau.
</line>

<line speaker="B">
Fala, Rui.
</line>

<line speaker="D">
Sim, sim. Dá para a gente marcar uma reunião monográfica só para a gente discutir sobre renda. A gente não marcou ainda, a gente tem que marcar. O Ricardo tinha insistido para a gente fazer isso.
</line>

<line speaker="D">
Porque assim, a gente tem hoje o preço com a renda individual da pessoa, sabe?
</line>

<line speaker="F">
E a gente deveria falar sobre isso em algum momento.
</line>

<line speaker="G">
O Lepisco não faz, né?
</line>

<line speaker="G">
Eu tenho uma dúvida.
</line>

<line speaker="D">
Mas quando eu estou falando de home, eu tenho uma composição de rendas ali e eu não sei como é que é. Eu tenho que ficar vinculando essas situações, né?
</line>

<line speaker="D">
E a gente precisa definir alguma forma melhor de organizar essa destrutura. E hoje não está claro, a gente não sabe exatamente qual é a resposta.
</line>

<line speaker="B">
E aí Obrigado.
</line>

<line speaker="D">
E sim, o outro grande problema é que a renda fica defasada com o tempo.
</line>

<line speaker="F">
Eu tenho uma dúvida nessa questão, justamente pelo que a gente está falando.
</line>

<line speaker="D">
A renda muda. A renda hoje não é a mesma que o mês que vem. E ela precisa criar um algoritmo, algum mecanismo para você inferir essa informação.
</line>

<line speaker="B">
Sim.
</line>

<line speaker="B">
E aí E aí E aí E aí E aí E aí Obrigado.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
E se eu não for esse nosso novo aluno...
</line>

<line speaker="S">
Eu sinto essa dificuldade A gente deu uma unificação das visões sobre a questão da rede, etc. Para a gente fazer esse monográfico, aquele que a gente fala que o monográfico foi feito e que as pessoas estão me perguntando quem deveria ter ouvido a lenda?
</line>

<line speaker="F">
A lenda, a gente, porque estamos aqui agora para poder falar sobre a agenda. É muito difícil. Então, esses são os desafios que a gente tem. Ricardo vai me ajudar aqui a responder isso. O problema é que o serviço financeiro é que é muito difícil ter um contexto completo. Então, por isso, o mundo está difícil. Porque se você pergunta ao Ricardo, se o Carlos Torres, que era o CEO do banco quando ele estava lá, se ele sabia que era arrendado, o cara não tinha puta ideia de onde ia para a renda.
</line>

<line speaker="B">
Tchau.
</line>

<line speaker="B">
E aí Obrigado.
</line>

<line speaker="B">
E aí Boa noite.
</line>

<line speaker="B">
Aonde está a lei do pai?
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="D">
E aí A gente chama algumas pessoas e decide para elas.
</line>

<line speaker="F">
Então, está muito desperdício isso. E então, não é fácil. Ele teria que chamar o Rômulo, o André, da parte de crédito, aí os caras de repomente, o comercial, mas também tem o cara de formação, porque tem que realizar a renda. Você tem que ter uma turma, que bota 40 pessoas na reunião. Isso é difícil pra caralho. É difícil.
</line>

<line speaker="G">
A gente chama algumas pessoas e o indeciso para outro.
</line>

<line speaker="F">
Então, acho que a minha resposta é: não sei qual é a minha forma de trabalho.
</line>

<line speaker="B">
E aí Boa noite.
</line>

<line speaker="B">
Boa noite.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
.
</line>

<line speaker="B">
... Depois de volta, você desce e volta.
</line>

<line speaker="F">
Provavelmente a solução é um maravilhoso agente que automatiza tudo.
</line>

<line speaker="G">
Vai ser adequado.
</line>

<line speaker="F">
Provavelmente que orquestre esse tipo de interações, provavelmente vai ser adequado. Mas provavelmente é importante ter aquele W, forma de trabalho, né? Ter uma missão um pouco de alto nível, onde provavelmente eu, o Ricardo, esse tipo de turma, ajudam. Depois se desce, depois se volta a subir, depois se desce. Parece que não tem um truque.
</line>

<line speaker="B">
Não é...
</line>

<line speaker="B">
parece que é...
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="Q">
Sim, é que no final o que acontece, mesmo que sejam temas mais de negócio, na verdade o que sempre acontece é que o time de engenharia, particularmente o time de arquitetura, é o melhor time para fazer esse levantamento. Porque é essa visibilidade transversal, identificar com que pessoas falar, capturar o ímpeto de todas essas pessoas, integrar, tentar criar essa visão consolidada.
</line>

<line speaker="F">
No mundo dos builders, o engenheiro está deixando de ser o cara que está puxando o cônico porque isso já delegou em outro cara e o cara que tem que entender de como funciona a agenda.
</line>

<line speaker="B">
O que é a tecnologia?
</line>

<line speaker="B">
A gente vai fazer um trabalho que não foi feito por isso já, porque eles vão ficar errados, e eu vou fazer o mesmo, e eu vou fazer o mesmo, e a gente vai fazer o mesmo, e a gente vai fazer o mesmo.
</line>

<line speaker="F">
Ele também tem que entender.
</line>

<line speaker="B">
E aí E aí...
</line>

<line speaker="F">
Não é que vai estar só assim, eu não como, mas temos que sentir que todos estamos envolvidos nisso.
</line>

<line speaker="T">
Esse é um tema que a gente está discutindo hoje, inclusive no time de arquitetura, porque essas pessoas estão tendo que aprender, Patrícia, a extrair essa informação.
</line>

<line speaker="B">
...
</line>

<line speaker="T">
Qualquer coisa que a gente tem que rescindir das pessoas que nunca vão aprender. É o que está acontecendo.
</line>

<line speaker="B">
E aí Obrigado.
</line>

<line speaker="F">
A principal é só de participar.
</line>

<line speaker="D">
A princípio, a situação de PESPAC é linda, que a gente não tem preparo, a gente tem a parte de PJ, eu diria que uma outra também é o vínculo de empresas. Isso, a violação é isso, que a gente precisa de votação.
</line>

<line speaker="D">
É a marcação, sabia?
</line>

<line speaker="G">
A renda que a gente participou, a gente tem na parte do PJ. Eu diria que uma outra parte é relações, relações que a gente falou, relações entre pessoas.
</line>

<line speaker="F">
E relações modeladas, validadas. O usuário disso, ao final, acaba sendo, por exemplo, o Homecrete. ...
</line>

<line speaker="B">
E aí E aí Um goshe.
</line>

<line speaker="F">
em um "gorge", vai estar em algum lugar, antes desse negócio.
</line>

<line speaker="B">
A relação do império.
</line>

<line speaker="F">
Você tem que puxar essa turma para entender como funciona e modelar direito. A relação de emprego...
</line>

<line speaker="B">
É isso.
</line>

<line speaker="F">
Tem uma PF e tem uma PJ.
</line>

<line speaker="B">
Boa noite.
</line>

<line speaker="F">
Na teoria, toda empresa com que a gente trabalha tem um CNPJ. Esse CNPJ deveria estar no Perso. Hoje está ou não está.
</line>

<line speaker="B">
Hoje, não.
</line>

<line speaker="F">
Os empregadores, né? Os empregadores. Os empregadores...
</line>

<line speaker="B">
As empresas parceiras, elas não estão dentro de peças. Peças são somente... Empregadores é...
</line>

<line speaker="G">
-Não, a gente não está em lugar nenhum.
</line>

<line speaker="D">
Teoricamente, a gente não está em lugar nenhum. A gente não tem CNPJ no Rio de Janeiro.
</line>

<line speaker="D">
Isso, consignado.
</line>

<line speaker="D">
Não tá modelado.
</line>

<line speaker="D">
Está dentro do conceito.
</line>

<line speaker="B">
-Olá, Bebê. -Olá.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="G">
-A gente tem que estar separado.
</line>

<line speaker="F">
-Está dentro do consignado. -Teoricamente, a gente tem que pegar esse CNPJ, que é uma empresa, E teria que levar o Ropers.
</line>

<line speaker="D">
E aí Ou seja, a gente poderia, até então a gente não tinha esse conceito de governo.
</line>

<line speaker="G">
Sim, pode ser.
</line>

<line speaker="B">
Hoje está dito.
</line>

<line speaker="B">
O que é que você acha?
</line>

<line speaker="G">
Então, discutir com você.
</line>

<line speaker="F">
Quando eu vou botar no Person, aí tem os dados cadastrais, básicos, e depois tem umas coisas que estão fora dos dados cadastrais. Igual que a agenda, hoje também está fora dos dados cadastrais, não, está dentro. O que acontece? Aí onde vai, não? Onde se coloca a fronteira do Person, pessoas de coche, que estão em volta do Person. No caso da PF, dado o nosso cliente, a gente fala que o cliente está casado com outro, isso é um traço entre pessoas.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
E aí Obrigado.
</line>

<line speaker="F">
que o cliente tem uma agenda, hoje em dia é uma persona, potencialmente pode ser um componente periférico, porque a agenda sempre é de uma pessoa, e essa pessoa, essa PF, tem um ativo Isso está modelado fora.
</line>

<line speaker="B">
E aí E aí E a...
</line>

<line speaker="B">
...
</line>

<line speaker="B">
-Samuel? -Olá.
</line>

<line speaker="B">
Ah, senti.
</line>

<line speaker="F">
Não, não há.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
E a...
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
Deixar o meu celular aqui.
</line>

<line speaker="F">
Porque pela relevância a gente decidiu modelar fora disso. E se essa pessoa tem um contrato, um dono, isso é modelado fora, pela relevância desse efeito. Então, essa mesma lógica...
</line>

<line speaker="B">
...
</line>

<line speaker="D">
Eu tenho um verso do PJ que tem uns dados cadastrais e tem uns dados acessórios. É uma empresa em um país...
</line>

<line speaker="G">
Obrigado.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
A receita, o número de funcionários, as cidades, os banais, os remandantes, a receita de um banco de crédito, etc.
</line>

<line speaker="F">
Essa PJ, que ela tem, igual que uma renda, ela tem provavelmente receita, número de funcionários, uma série de parâmetros que são relevantes para fazer coisas como, por exemplo, a aprovação de crédito, para a estratégia de marketing ou o que seja.
</line>

<line speaker="B">
...
</line>

<line speaker="B">
É.
</line>

<line speaker="B">
Exato.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
Obrigado. ...
</line>

<line speaker="F">
Também, isso se tem que pensar, extrair o consumidor privado e levar para aqui dentro, o pessoal que se consome desde lá. Claro, essa PJ e essa PF se relacionam. Tem um A, Por cada solicitação de cozinhar, nós mesmos devemos criar uma peça e uma pessoa.
</line>

<line speaker="B">
O caso...
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="F">
ou tenho que ver se está criado e criar esse link esse link em um momento específico do tema teoricamente eu faço todo mês contra a data prévia e se revalida que aquele link empregatício continua existindo uma PF pode ter dois empregos Poderia existir, mas não parece que eu vou ser emprego.
</line>

<line speaker="B">
E que a...
</line>

<line speaker="B">
É isso aí.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
Bom mês, bom trabalho, até a próxima.
</line>

<line speaker="O">
Uma beija.
</line>

<line speaker="B">
Olha aí, olha lá.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
É, separei.
</line>

<line speaker="F">
se valida sempre esse negócio.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
E aí Obrigado.
</line>

<line speaker="F">
Às vezes, uma PF, além de ter alguém emprego, tem outra coisa que não é emprego, surgirá outra fonte de renda. Esse tipo de coisa me parece que é importante que a gente tenha que vai extraindo de contextos que estão perdidos.
</line>

<line speaker="B">
...
</line>

<line speaker="B">
Porque se o momento que vamos agir, vamos fazer o trabalho. Tchau.
</line>

<line speaker="D">
E tem uma discussão que a gente ainda está...
</line>

<line speaker="D">
Não sabe exatamente como resolver, porque tem dois tipos de PJ dentro da crise.
</line>

<line speaker="D">
que é PJ, que é parceiro.
</line>

<line speaker="D">
Tá.
</line>

<line speaker="D">
E isso é da modelagem.
</line>

<line speaker="D">
Walter?
</line>

<line speaker="D">
Está lá dentro, não é uma perna.
</line>

<line speaker="F">
Porque se não, me leva a criar umas coisas que acabam sendo um pouco caras.
</line>

<line speaker="F">
Um parceiro é uma pessoa.
</line>

<line speaker="B">
Boa noite.
</line>

<line speaker="B">
Tá conseguindo?
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
...
</line>

<line speaker="B">
E aí por isso que a gente não quer resolver esse problema.
</line>

<line speaker="B">
E...
</line>

<line speaker="B">
E aí Eu vou ver.
</line>

<line speaker="B">
Hoje dessa forma está duplicado.
</line>

<line speaker="F">
É o primeiro. É uma pessoa. A outra coisa é que tem uma série de coisas que são acessórias que queremos usar em outro lugar diferente, mas seria uma pessoa. Esse parceiro tem funcionários, e os funcionários têm clientes com a gente. Se não, o que vai acontecer? Eu vou ter um person empregador que tem funcionários com consignado e tem outro person parceiro com quem tenho relação. Um me está pagando, outro não me está pagando. Tem uma confusão da nada porque tem dois persons diferentes.
</line>

<line speaker="F">
...em pé.
</line>

<line speaker="G">
Isso, hoje eu tô na frente dessa porta.
</line>

<line speaker="G">
É, você já está se preparado?
</line>

<line speaker="D">
com o CLPJ separado.
</line>

<line speaker="D">
São parceiros.
</line>

<line speaker="B">
ECO?
</line>

<line speaker="G">
Se preparado? É só fazer isso. Isso, isso, isso, isso.
</line>

<line speaker="D">
É só vir?
</line>

<line speaker="T">
Já não sei...
</line>

<line speaker="N">
Agora.
</line>

<line speaker="O">
Tô ouvindo.
</line>

<line speaker="O">
Tô ouvindo.
</line>

<line speaker="D">
É...
</line>

<line speaker="D">
E aí, a gente...
</line>

<line speaker="T">
E aí
</line>

<line speaker="B">
E o anfitrião encerrou? Ele encerrou? Sim.
</line>

<line speaker="B">
Tempo para morder o seu bicho.
</line>
</meeting-notes-section-transcript>
</meeting-notes>
</content>
</page>

<parent-data-source-schema url="collection://408ed3be-185b-81b6-8363-000b17cb8841">
The SQLite table definition for this page's parent data source. Use these column names and option values to set this page's properties, create sibling pages, or query the data source.
Rows mode can also query it: it takes structured filters and sorts, returns up to 100 rows, and keeps mentions, links, and formatting in property values.
<sqlite-table>
CREATE TABLE IF NOT EXISTS "collection://408ed3be-185b-81b6-8363-000b17cb8841" (
	url TEXT UNIQUE,
	createdTime TEXT, -- ISO-8601 datetime string, automatically set. This is the canonical time for when the page was created.
	"Nome da reunião" TEXT,
	"Attendees" TEXT, -- JSON array of zero or more user URLs
	"date:Date:start" TEXT, -- ISO-8601 date or datetime string. Use the expanded property (date:<column_name>:start) to set this value.
	"date:Date:end" TEXT, -- ISO-8601 date or datetime string, can be empty. Must be NULL if the date is a single date, and must be present if the date is a range. Use the expanded property (date:<column_name>:end) to set this value.
	"date:Date:is_datetime" INTEGER -- 1 if the date is a datetime, 0 if it is a date, NULL defaults to 0. Use the expanded property (date:<column_name>:is_datetime) to set this value.
)
</sqlite-table>
</parent-data-source-schema>