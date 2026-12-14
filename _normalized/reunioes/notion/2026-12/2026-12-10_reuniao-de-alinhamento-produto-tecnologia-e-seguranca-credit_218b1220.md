---
title: "Reunião de Alinhamento – Produto, Tecnologia e Segurança (Creditas)"
date: 2026-12-10
datetime_madrid: "2026-12-10 12:09"
datetime_brt: "2026-12-10 08:09"
source: notion-meeting-notes
notion_page_id: 432ed3be185b8015ba9bcae6218b1220
notion_url: "https://app.notion.com/p/432ed3be185b8015ba9bcae6218b1220"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 17415
raw: _raw/reunioes/2026-12-10_reuniao-de-alinhamento-produto-tecnologia-e-seguranca-credit/notion-218b1220.md
raw_id: reu-2026-12-10-reuniao-de-alinhamento-produto-tecnologi
---

# Reunião de Alinhamento – Produto, Tecnologia e Segurança (Creditas)

## Resumo

### Tarefas

- [ ] Concluir modernização de Auto Equity e Seguros até março
- [ ] Iniciar primeiras operações de Straight Processing em Auto Equity até meados de janeiro (via time da Maria/Ivacof)
- [ ] Integrar API de matrícula na esteira de Home Equity no início do ano
- [ ] Retomar conversa com José sobre possibilidade de quebra de captcha de prefeituras (IPTU)
- [ ] Avaliar uso do Firecrawler para crawling de sites de prefeituras e passar para Maria
- [ ] Colocar portfólio de extensão de prazo no ar antes do Natal
- [ ] Reforçar treinamento de segurança para os times
- [ ] Montar convenção de armazenamento e deduplicação de arquivos no repositório do World Model
- [ ] Expandir World Model para outros comitês e reuniões das áreas
- [ ] Fazer análise comparativa de ferramentas de transcrição (Google Meet vs. Granola e outras) e definir padrão
- [ ] Habilitar monitoramento de uso de licenças Claude via nova feature do DataDog
- [ ] Definir estratégia de backup e redução de dependência do fornecedor Crivo (não aumentar dependência; desenvolver ferramenta interna gradualmente)
- [ ] Decidir nível de risco aceitável para reativar desembolso em tempo real (vs. modelo com delay de 2h)

### Progresso

<b>Modernização de Plataforma</b>

- Modernização de Auto Equity \~100% concluída até março
- Decisão de <b>não</b> iniciar modernização de Home Equity agora — foco em repensar a jornada de ponta a ponta antes de investir
- Arquitetura modular definida: componentes de plataforma + agentes de back-office + plataformas externas + agentes conversacionais no front, orquestrados centralmente
- Distinção importante estabelecida: <b>modernização de tecnologia</b> (orquestração, componentes) ≠ <b>automações</b> (robôs de busca de documentos) — ambas necessárias, mas tratadas separadamente
- Identificada necessidade de centralização de componentes comuns (contrato, assinatura, estado civil, etc.)

<b>AI Factory / Agentes</b>

- AutoFin com 85% de Straight Processing quase atingido
- Auto Equity: 3 agentes criados (2 em shadow mode, 1 em produção); meta de Straight Processing para jan
- Esteira 100% conversacional para Auto Equity próxima de ser viabilizada (aquisição → vendas → back-office)
- Seguros: pace deliberadamente atrasado para aguardar maturidade da modernização
- Times de BP (Builders) gerando automações de alto impacto com baixo custo, especialmente em Home Equity

<b>Segurança / Cyber</b>

- \~3 ataques por dia nas últimas semanas; foco dos atacantes é transferência de valores (desembolso), não dados
- Red Button ativado: desembolso offline desde semana passada como medida de proteção
- Plataforma CIRA de resposta a incidentes mencionada como diferencial de defesa
- Discussão sobre dois riscos: (1) curto prazo — ataques via IA explorando vulnerabilidades; (2) médio/longo prazo — necessidade de migrar para criptografia pós-quântica
- Componentes internos tiveram 10x mais falhas do que o fornecedor Crivo no ano — fornecedores externos podem oferecer vantagens de robustez

<b>World Model</b>

- Base de informações inclui: ontologias, BPMs, 1 ano de notas de review e transcrições
- Comitê de Produto & Tecnologia já integrado ao fluxo com sanitização via Cloudflare Worker + Wikidon
- Canal Slack PodTech Leadership também integrado
- Grupo beta com 5 pessoas testando o plugin no Claude

<b>Claude / Ferramentas de IA</b>

- Compartilhamento de artefatos entre organizações já testado e habilitado
- Skills corporativas podem ser promovidas via portal do desenvolvedor Anthropic
- Limite de conta Claude em \~\$300–400; governança atual: pessoa abre ticket ao estourar cota

### Bloqueios

- <b>Home Equity — precificação</b>: motor leva 4 minutos para retornar preço — problema de concepção, não tecnologia; impede testes ágeis de nova jornada
- <b>Home Equity — jornada indefinida</b>: múltiplas dúvidas em aberto (dar crédito antes ou depois? focar em conversão ou relacionamento?) impedem início de projetos de modernização
- <b>Falta de alinhamento histórico</b>: em Home Equity, times chegaram a montar equipes de modernização sem alinhamento com liderança — trabalho jogado fora
- <b>Dependência do Crivo</b>: fornecedor único no motor de crédito — se cai, para a originação da empresa inteira
- <b>Dados em hard code</b>: troca de fornecedor de crédito hoje não resolveria o problema pois dados que chegam ao motor são incorretos/incompletos
- <b>Matrícula via CPF sem API</b>: consulta no ONL ainda não disponível via API — dificulta automação completa da busca de imóvel
- <b>IPTU</b>: impossível automatizar 100% dado volume de prefeituras; restrição de Infosec para captcha ainda em discussão
- <b>Transcrição em reuniões presenciais</b>: ferramentas atuais (Google Meet) têm qualidade ruim em ambientes presenciais — padrão ainda não definido
- <b>Desembolso offline</b>: definir quando e como reativar com segurança é urgente — cliente não pode esperar 2h
- <b>Criptografia pós-quântica</b>: migração urgente necessária; prazo estimado de \~6 meses–1 ano antes do risco se tornar real

## Transcrição

<line speaker="A">
Obrigado. Não, a coisa que você vai ter que falar com a turma não. Abrei o World Model.
</line>

<line speaker="B">
Ah, talvez eu vou atualizar no World Model depois?
</line>

<line speaker="A">
Pode ser, tá? A gente se prepara para isso, como a gente é um programa de table, mas... Então, a gente, acho que queria aproveitar isso para fazer a reflexão sobre como a gente quer trabalhar e como a gente não quer trabalhar. E o Homem é muito importante porque está, como vocês bem conhecem, acho que somos um dos principais players do mercado, mas também um dos primeiros players que se moveram na tecnologia.
</line>

<line speaker="A">
Então, uma tecnologia que vem de faz, a primeira que a gente recebeu, o primeiro, E é muita coisa do legado, muito puxadinho lá dentro, isso condiciona muito a nossa capacidade de entregar uma experiência bacana para o cliente. E ainda fiz um projeto de modernização de auto-equity, e então aí a gente, que está entregando agora, até março, acho que a gente já completa 100% da modernização, quando foi de modernização.
</line>

<line speaker="A">
Então a gente queria pegar e lançar o reto de modernização de home também para fazer o equivalente. Só que aqui neste caso eu fiquei um pouco atrás, um pouco para o time para falar: "Pô, vamos parar um pouco para garantir que a gente pensa antes de entrar em modo de execução". Essa paixão que a gente tem, essa ansiedade que a gente começava a ter e conversava muito, nos levou muitas vezes a acabar iniciando projetos que
</line>

<line speaker="A">
Ainda não está bem definido o escopo, o que realmente se quer fazer dessa proposta de valor. Então, a minha amiga Rebeca, a gente vai falar com a Olivia e com a Gabi, e então a Sandra vai falar com a Rebeca. Então, a gente não era só esses, só... Só vou dar um exemplo aí. Seis pessoas, quatro áreas envolvidas, então, uma conversa que eu mesmo quis convocar essa conversa, aquele negócio que você entrou na conversa, que você mesmo convocou, o nome que você colocou na reunião é Modernização de Comerciality, e eu, a minha primeira parte, não quero falar sobre isso.
</line>

<line speaker="A">
Então, o que eu falo fica um pouco confusão. de manejo clássico, vocês me conhecem demais. Claro, o mundo se move, a gente vai evoluindo nas conversas, nas coisas que pensamos, como pensamos, etc. E na verdade eu estava muito com vontade de entender o que tem na nossa tecnologia hoje, quais são os condicionamentos que ela cria nessa experiência do cliente, fazer isso para ganhar contexto e depois parar essa conversa e a gente focar na experiência que a gente quer que o cliente
</line>

<line speaker="A">
Eu acho que tem que começar desde zero, porque eu estava meio que tentando fazer um time de produto, era meio que ir pegando coisa por coisa, ir lançando provas de conceito e ir lançando melhorias naquela plataforma. Só que em cada comércio, como falava ontem, o lance de serviço não é uma cara, se pega uma plataforma como a da Comércio, que tem 10 anos de histórico, Tem Chiang Kai-Fai, tem Camunda.
</line>

<line speaker="A">
Originalmente tinha Camunda, migramos para Chiang Kai-Fai, agora voltamos para Camunda. Eu tenho um monte de bagunça lá dentro, um monte de coisas que estão passadas em uma forma de pensamento. Essa forma de pensamento, esse jeito de pensar, de entender o mundo, está mudando. Está mudando algo espírita. A gente está falando muito sobre jornada de discórdia, agentes fazendo um tipo de jornada, agentes depois fazendo...
</line>

<line speaker="A">
Isso muda um pouco o projeto. Então, sobre um pouco a reflexão que eu acabei tomando no time foi: paremos o esforço e realmente façamos um esforço de mergulhar e repensar jornada de ponta a ponta. E tem muitas dúvidas, porque a Rebeca tem uma opinião e eu tenho outra que é quase a contrária. É sempre dela. Dá antes ou dá depois? É firme ou não é firme? É uma jornada que estamos querendo fazer para maciçar a conversão ou para criar o relacionamento?
</line>

<line speaker="A">
Tudo isso tem várias dúvidas que a gente está tendo nos times, então eu estou carregando de medo de ter conversas que não tenham clareza sobre para onde é que a gente caminha e ao mesmo tempo estar querendo lançar projetos relativamente grandes que, claro, poderiam ser sanos e eu não sabia esperar. Então isso a minha atenção, mas você tem a chance de retirar.
</line>

<line speaker="C">
O ponto aqui é exatamente o mesmo ponto, essa falta de alinhamento que a gente teve lá nos últimos meses. A gente no caso de Home Ecot tinha alinhado já o start de uma modulização, que já estava até o time montado, e eu acho que faltou alinhamento com o Sérgio, e aí de repente tudo parou. Então como a gente garante que os times não estão trabalhando em paralelo ou com coisas que não estão alinhadas, por isso até a necessidade de levar a Gabi e a Olen na mesma sala e ter o Ricardo e você pra gente garantir que a gente trabalha na mesma direção,
</line>

<line speaker="C">
Sem jogar trabalho fora. Eu acho que muitas pessoas tinham se demorado, a gente estava pensando em construir uma jornada de uma arquitetura nova, a Aziz, que realmente, para mim tinha sido meio top-down, mas para mim tinha chegado como um top-down, e tínhamos só vamos fazer o que tem, e no final não era isso. Como agora, com essa história, a gente realmente repensa, mas também estamos alinhados, eu e você, desses 180 divisões, como a gente vai testando, né?
</line>

<line speaker="C">
Porque eu acho que agora a oportunidade que a gente tem é testar. Como testar sem recursos de tecnologia? Eu estou aqui entendendo do jeito que o antigo referente é, mas como a gente chega lá?
</line>

<line speaker="A">
O problema que a gente tem, não é tanto como a gente chega, mas qualquer mudança que a gente tiver a fazer, é isso, dois meses. Deixa eu testar aqui, se completar o link, ao invés de mostrar... A Michelle não está aqui, né? Eu sou totalmente favor de trazer, tá? Pode trazer. Isso é para que vocês entendam, a gente gosta de ter aqui pessoas que, somando todas elas, conseguimos falar sobre a empresa inteira.
</line>

<line speaker="A">
E, então, no caso desse Google, não temos ninguém aqui. Enfim, a experiência que a gente teve, afinal, é que se você quer mudar, E não sei quando vocês vão ver, mas vou dar aqui o exemplo de lá. Só um dar aí de horizontal, me quero mostrar uma coisa, outra coisa, meu, o projeto de dois meses. Porque está tudo super acoplado, como sempre, o jeito que está. E a gente o que quer praticamente é que não importa tanto o engine, não importa testar um comportamento de cliente, como ele adere a uma nova proposta de valor.
</line>

<line speaker="A">
E pode ser... Ao invés de pedir um monte de documentos, passar um preço e ver se o cara vai para frente, entender sensibilidade, sei lá, coisas muito mais simples. Aliás, o modelo de precificação de Home Equity, que demora, o engenho e o modelo de precificação demoram 4 minutos para reclamar se sim ou se não e qual é o preço. Preço, não? Aí eu sei. Sim, preço. Só falas se sim ou se não. Eu não sei quem é responsável desse negócio, mas enfim.
</line>

<line speaker="A">
Tentar pegar isso para testar uma nova jornada quando demora 4 minutos é uma loucura. Eu sou o trabalho e já se põe em 4 minutos. Já é algo que já sabemos que não faz sentido e que isso tem que retirar de lá e correr outra coisa completamente diferente. E se retirar a coisa completamente diferente não é um projeto de tecnologia. É que tenho que melhorar aqui o negócio que demora 4 minutos. Quando algo demora 4 minutos não é que é um problema de tecnologia.
</line>

<line speaker="A">
É que é um problema de concepção do mundo. Ainda está fazendo uma loucura lá dentro. Claro que acontece, que os outros players que foram chegando, eles chegaram depois, como qualquer cara que chega depois, que é uma plataforma melhor que a plataforma anterior. Se depois chegou o C6, depois chegou não sei quem, não sei quantos, todo mundo, vai melhorando a experiência existente. Você vai ficando para trás.
</line>

<line speaker="A">
Aí o jeito de atacar esse problema, não pode ser que seja eu vou pegar cada um dos componentes e eu vou dar uma melhorada. Porque isso não vai... Eu acho que isso é um problema da atração. E a desafio, portanto... Como uso a plataforma atual ou não uso a plataforma atual para poder fazer um teste de temas específicos. A provocação acaba sendo: "Certeza que tenho que mexer na plataforma atual?" Como o Paulo precisava de um time de três pessoas durante dois meses para fazer uma estupidez.
</line>

<line speaker="A">
Ou me criou uma bifurcação lá desde o comecinho, me criou um mini-lífo, me criou aí qualquer coisa para a gente poder prestar aí no nosso sujeito.
</line>

<line speaker="C">
E essa ideia, realmente continuar fazendo testes aqui com automações, com automake, muito NM2N, através do time de Business Transformers, que é um time que realmente, eu acho que, home, eu não tenho tanto visibilidade do resto das áreas, mas home a gente está fazendo bastante milagre de automações, até de vez em quando, com a gente comercial. Então, o time está bastante builder, estamos conseguindo testar coisas, automatizar, mas o lado de home foi...
</line>

<line speaker="C">
Realmente, depois de setembro e outubro, a gente conseguiu ter um volume alto e a gente começou a trabalhar várias fases do funil. E isso me preocupa, se eu não tenho a visão de quando a gente vai começar a melhorar minha estrutura, se eu não conseguir chegar no que a gente gostaria de chegar em 2007.
</line>

<line speaker="A">
Então, mas está claro, mas o papel do ativo é necessariamente 30%, não? Era um mito de 40, o último que eu vi era um mito de 30, em 2011.
</line>

<line speaker="D">
Então, para aumentar 30, para aumentar a originação, tem que pular...
</line>

<line speaker="A">
Eu assumia que não tinha nada de melhoria de produtos, de limites. Isso é uma premissa boa para um produto de Home Office que eu sei que é reinventar a experiência. Claro, hoje você vai ter que ir ajudando para fazer o negócio de vocês. Mas isso não vai mudar a experiência de forma inerente. Vai automatizar... A contratação é evitar que você tenha filas, porque ele vai votar aí as gentes. Mas melhoria, eu assumiria, zero.
</line>

<line speaker="A">
E aí, evitaria que os times dedicassem tempo a fazer melhorias pontuais, não? Porque estão fazendo uma maravilha. Quantas pessoas são? Sete, vamos atirar. Se sete, pegamos para alguém que quer usar.
</line>

<line speaker="C">
Mas que time você está falando? Que não façam isso. Mas se não consigo operar, tenho o que eu tenho de 400 contratos. Se não consigo operar o que temos hoje, está claro. Se não vou ter que contratar pessoas, não assinei esteira.
</line>

<line speaker="A">
Não, porque a gente tem uma DECA para isso, a gente tem uma iniciativa para isso. Mas o DECA é comercial, eu tenho 25 pessoas. A Maria, a faculdade, o que faz é que temos iniciativas centralizadas, que a gente tem que pedir que a gente definha o DECA, que é o Comprimento Tributário, seis, e o homem vive. Não fazemos nada de seis. Não fazemos mais esforço. Não é que tenha uma ideia para fazer, isso é ótimo.
</line>

<line speaker="A">
Mas se essa pessoa, temos uma pessoa com recurso, temos quatro, temos três que temos um. Então aquele um que temos, vamos pensar em uma nova plataforma, resolver um negócio direitinho. Então, reconhecemos a 2016, temos novas experiências, dizemos que são as missões que a gente indica, então é que tem, ou deixa, isso já está alugado, falemos com a Maria para ver se ela nos pode dedicar recursos, para ela tocar isso de uma forma centralizada, com os aprendizados que ela já teve,
</line>

<line speaker="A">
... Se o Home Equity produz menos em 2027 do que a gente gostaria, se não faltasse mais a metodologia de iniciação, o resultado contábil vai ser melhor, o caixa um pouco pior, porque agora vamos vender com ágio, mas, por um lado, podemos viver com isso. O que não faz sentido é estar perdendo tempo em coisas que não me vão escalar e não me vão conseguir fazer com que a empresa melhore. Então, acho que isso seria um pouco a reflexão que eu faria com isso.
</line>

<line speaker="A">
Tá bom? Ok. Faz sentido para todo mundo?
</line>

<line speaker="B">
Ok, deixa eu fazer um comentário aqui até uma... Fala aqui com o Ricardo, porque ele não vai conseguir falar, então vou trazer alguns pontos que eu estava pensando e que ele trouxe aqui também. Acho que um ponto é, na esteira de auto-equities, a gente em breve vai conseguir, eu estava falando com o Vinícius hoje de manhã, vai ter uma esteira de 100% com a gente. A gente traz o lead com o agente de aquisição, que hoje está no chat e vai para o WhatsApp.
</line>

<line speaker="B">
Na sequência ele passa isso para o agente de vendas que está com o Decker. Isso passa para a gente de back office no final que fecha a operação Claro que ainda não será perfeito assim E no fundo a gente vai ter uma experiência diferente do que temos hoje Que pode ser uma experiência 100% conversacional que não tem nem interface Então, acho que só para contribuir com um ponto Outro ponto que a gente está fazendo é como...
</line>

<line speaker="A">
Você fala, a melhor que eu vou colocar da gente é uma esteira Neste caso, por exemplo, a esteira de 6 Que se aplicou na autoregulidade, que vamos estar aplicando também em... Como eu estou colocando uma agência, eu vou conseguir mudar a experiência de uma forma ou de outra. E vai ser mais flexível. Exato, e aí é uma experiência conversacional. E parcialmente certo, porque lembra que a experiência não é o que falo com o cliente.
</line>

<line speaker="A">
A experiência é o que falo com o cliente em função da minha estela de contratação. Tem um monte de trabalho lá dentro e que tem refluxos, que tem... não sei se é aqui ou não, mas o conceito...
</line>

<line speaker="B">
Direcionalmente, é esse o conteúdo. E outro ponto que está falando com o Ricardo aqui é que a gente no Agent Lab, a gente tem colocado um conceito de teste rápido, e o Lab está montado para isso. E aí esse movimento de ter personal agents que agora vão capturar Eu queria perguntar, nessa parte de backoffice também, esse negócio está pronto para escalar para outras áreas?
</line>

<line speaker="A">
Obrigado.
</line>

<line speaker="E">
A primeira jornada que a gente construiu lá em Lecoffice, que foi AutoFin, a gente até por uma velocidade de aprendizado, a gente acabou fazendo ela um pouco mais integrada ao produto. Agora em AutoEquity, a gente já está usando o Decision Hub, a gente já está usando todas as plataformas e construindo um mecanismo que qualquer alteração ali, qualquer outro produto pode se integrar aos agentes que a gente está criando e mudando
</line>

<line speaker="E">
parâmetros das políticas e afins. Tem um certo nível de adaptação, mas seria uns 80% de aproveitamento. Mas aí nasce agora com a criação que a gente está fazendo em auto-market. Na semana que vem tem um primeiro agente em produção, começando de fato ali, na verdade acho que hoje que ele começa, já tomando decisão automatizada e os outros estão em shadow mode ainda, mas em breve devem começar a escalar.
</line>

<line speaker="A">
A gente tem gargalos, Sérgio, hoje.
</line>

<line speaker="C">
Menos crédito, que está bem mais automatizado já toda a sua parte de aprovação. Obviamente ainda tem 50% que passa na mesa pós-valdo. O resto a gente tem muito gargalo até por esses refluxos e análises manuais.
</line>

<line speaker="A">
Já, Raquel, Raquel, vem aqui, vem aqui. Raquel, fala, Raquel. Raquel, por favor, fala tudo, tudo, tudo.
</line>

<line speaker="B">
Raquel, você tem que ter passado a noite com todos os PNs que saíram, entendi.
</line>

<line speaker="D">
A gente tem uma área que chama inteligência operacional, que busca todos esses documentos para o cliente, porque quando ele entra, ele só fala, olha, essa é a garantia nesse endereço. Ele não passa absolutamente nada e a gente tenta buscar ali o que é. Hoje a gente busca matrícula e capa de PTU para fazer a avaliação. No caso de apartamento não precisa da capa de PTU, mas precisa da matrícula para ver a minha metragem e precificar aquilo ali.
</line>

<line speaker="D">
Então a gente tem uma dificuldade inicial que é buscar a matrícula pelo CPF do cliente, porque existe essa consulta no ONL, mas não via API. Então é uma discussão antiga ali com eles, hoje a gente sente que a matrícula já tem API. Não está na esteira, mas a gente também vai fazer isso para o início do ano, porque se esteja de 30%, pelo menos, a gente tem a matrícula. Então já dá para fazer a solicitação automática.
</line>

<line speaker="D">
E a gente ainda continua tentando essa API para buscar pelo CPF, que é assim, fala esse CPF, qual o imóvel que ele tem, e busca todo o histórico dele, e a partir dali a gente consegue dar essa sequência. IPTU, a gente não tem como automatizar 100%, porque a gente está falando de diversas prefeituras do país e cártel. A gente já teve um primeiro parecer, acho que a gente pode voltar a conversar com o José, dessa questão de quebra de cártel.
</line>

<line speaker="D">
Lá atrás, não era o Matheus, não era o Matheus, não? Se não, a gente mata isso, tá?
</line>

<line speaker="F">
A gente pode quebrar o chat. A gente tem alguns estados que vão aparecer ali, a gente volta a discutir.
</line>

<line speaker="D">
Então, acho que é o que a gente vai olhar aqui, para ver se conseguimos fazer isso, a gente tem essa primeira fase inicial, que é o topo de fundo e o manto. Seguindo ali, a gente tem...
</line>

<line speaker="A">
Carcha da Prefeitura, que alguém em Infosec, em algum momento da gestão anterior, decidiu que a gente não podia quebrar Carcha de Inveset.
</line>

<line speaker="E">
Eu uso uma plataforma nova que se chama Firecrawler, que é botar em diálogo para fazer crawler de uma maneira muito mais inteligente.
</line>

<line speaker="G">
Eles conseguem fazer... Tem que passar para Maria, Maria.
</line>

<line speaker="A">
É, mas aí eu queria alegar, como está a relação com a Maria? Qual é o projeto que tem a Ivaco e a Maria?
</line>

<line speaker="F">
O plano é que estamos precisando do trabalho de autofinance. O objetivo era atingir os 85% do stress processing da COFIS autofinance. Estamos já perto disso. Estamos terminando o trabalho para autofinance. Em paralelo, já começamos com Auto Equity, já temos três agentes criados, dois em saldo módulo e um produzado. A ideia é que para a metade de janeiro deveríamos ter as primeiras operações de Street Processing em Auto Equity.
</line>

<line speaker="F">
Depois, vamos continuar um tempo, trabalhará novamente em janeiro, fevereiro. Em Auto Equity, em tal caso, com Home Equity, poderíamos começar provavelmente em março ou assim.
</line>

<line speaker="A">
Obrigado. Obrigado. Ricardo, nos escutas? Escuto, escuto. Perfeito. Eu queria perguntar, em seguros, aqueles scrapings que estão fazendo das aceleradoras? Foi feita pela Maria, foi feita pelo...
</line>

<line speaker="B">
Não, foi feita pelo Breno. O time de BP, o Victor usando o RPA e o Glock Moth, ele usou os dois. Ah, é.
</line>

<line speaker="G">
Não é BP o time, mas tudo bem.
</line>

<line speaker="B">
É o time do Breno. O time do Breno ali. Os builders.
</line>

<line speaker="C">
Foi o builder.
</line>

<line speaker="B">
Eu não sei o que é, mas é o que mora na Maria.
</line>

<line speaker="G">
Eu tenho uma pergunta para o Rebeca a respeito do crédito. Porque, assim, eu acho que um dos problemas que a gente tem em home... Cuidado, cuidado, Jota.
</line>

<line speaker="A">
O primeiro para a gente entender é que parcerias não é o canal prioritário para a fome, a gente não desenvolve tecnologia para parcerias, como o canal forte, porque são fases de voto, a gente é simplesmente um tema de evolução de taxa, e a gente eventualmente fará, mas que não é como o Chiu propõe, a gente quer desenvolver tecnologia para o mundo simples. A gente tem uma conversão de 0,4. Aí é onde a gente tem um pouco que a sobre-emocionalização que a nossa precificação se respeita no final não vai acontecer.
</line>

<line speaker="A">
Isso não é a nossa estratégia. Por quê? A gente faz essa estratégia por ter que atrasar o processo de precificação para coletar toda a informação necessária. E eu quero fazer exatamente o contrário. Eu quero reduzir a quantidade de informação que a gente tem no cliente ...faxas de preço, não entregar uma precificação que esteja fechada. Essa vai ser nossa estratégia. E eu entendo que isso a gente pode sofrer em outros canais, mas é um bem comum.
</line>

<line speaker="A">
A gente criar uma competência competitiva num canal digital onde queremos que a gente entenda que os clientes convertem 0,4% no momento em que eles vendem. Isso não nos importa. O problema é que esse cliente vai continuar vindo e ao final acabar convertendo 4%, 10 vezes mais, se a gente entrega uma boa experiência. Se a gente tem uma experiência chata, que o único que faz é tentar converter, ainda não converter aquele cliente.
</line>

<line speaker="G">
Então, as coisas são um pouco diferentes e não acho que o problema esteja aí. Mas acho que o filho aqui está entendido. Mas é online.
</line>

<line speaker="E">
Mas deixa eu falar que está aqui na parte de online.
</line>

<line speaker="G">
Em online, hoje, a experiência do cliente, hoje, para chegar no preço, é completamente manual. Totalmente. Ah, tá bom, tá bom, vai ganhar. É que vai lá, é o preço, não vai. Então, não é só para a parceria, é para a online e para a parceria.
</line>

<line speaker="A">
E por isso a gente tem que focar em inventar uma plataforma nova que seja completamente diferente da plataforma que temos hoje.
</line>

<line speaker="C">
Mas em 2028. A ver, tem? Mas em 2027 e final de 2028, eu acho que é isso.
</line>

<line speaker="H">
Não, a gente tem que mudar isso.
</line>

<line speaker="C">
Porque a gente tem que mudar a tecnologia. Mas eu acho que é esse alinhamento que a gente precisa ter.
</line>

<line speaker="A">
O ponto é, o importante do processo de descobrimento que a gente tem que fazer é a gente entender onde estão realmente os problemas. Porque quando a gente fala sobre esse tipo de coisas que tem um documento, que tem alguma coisa, isso não tem nada a ver com tecnologia. Nada, zero. Isso tem que ver com pequenos robôs que vão pegar o documento e vão atrás dele. Isso não tem nada a ver com o que estamos falando de modernização de tecnologia.
</line>

<line speaker="A">
A modernização de tecnologia é a orquestração, é a indenificação, é quando acontecem as coisas, quais são as dependências. Mas eu tenho 43 tarefas e cada uma daquelas 43 tarefas consiste em ir a algum lugar, fazer três cambalhotas e pegar um documento e trazer. Isso não tem nada a ver com o que estamos falando aqui. Isso é parte das iniciativas estratégicas de Pag. of Automation, não de nada como adicionar tecnologia.
</line>

<line speaker="G">
É idêntico ao final do preenchimento do contrato que foi feito na ONU ou aquilo que você tem recolhido?
</line>

<line speaker="A">
Bom, mas espera aí, isso também é outra questão que a gente começou ontem. Hoje em dia, cada produto tem o seu próprio processo de criação e minuto. Cada produto tem o seu próprio processo de assinatura. Isso está errado. A gente tem que... Por favor, a tecnologia de componentes que identifiquem quais são as necessidades de todos os produtos e que criamos um projeto de centralização da criação de documentos.
</line>

<line speaker="A">
Porque se não é com uma vacuna, é tipo aí... Não, eu tenho problema automatizar, eu vou tocar na DMP para me automatizar o negócio. Porque se não, não vai calar. Porque estão para hoje e fome para amanhã. Não rola isso. Então, centralização de componentes é importante. Para identificar essas coisas que são... ... domínios comuns. Um contrato é uma domínio comum, uma assinatura é uma domínio comum, um ente é uma domínio comum.
</line>

<line speaker="A">
Você ia falar mais alguma coisa?
</line>

<line speaker="D">
Eu tenho mais. Aí a gente tem, acho que, para frente da esteira, a parte de jurídico, que fomos criando algumas automações no sentido de olhar a matrícula e olhar os outros documentos, porque não é só a matrícula que a gente tem que cruzar. Então, é o estado civil da pessoa, vai ver se é a mesma ou não, é a questão do IPTU, se tem a mesma metragem ou não, se a gente vai dividir ou não.
</line>

<line speaker="A">
Tudo isso é tecnologia? O que vai acontecer? Baco, Fis, Automation, que pegam esse negócio. Não, tem mais. Mas tem muito mais. Eu não pedi recursos de modernização, eu pedi alinhamento. Exatamente, Sérgio.
</line>

<line speaker="C">
O meu ponto é que a gente está conseguindo fazer isso com pessoas que custam bem menos que tecnologia, automatizar para que a Raquel não tenha que escalar os times delas e dobrar para a gente conseguir produzir marginalmente mais. Então, essa é a minha defesa dos times de BP, que agora estão conseguindo... trazer muita melhoria, eu acho que a Raquel também pode falar, e são pessoas baratas e que por um curto prazo eu consigo trazer muita melhoria sem tecnologia.
</line>

<line speaker="A">
Esse é meu alinhamento contigo.
</line>

<line speaker="C">
Eu, sinceramente, não sei a diferença do AI Factory do que a gente está conseguindo fazer.
</line>

<line speaker="A">
Se estamos falando que a Autofim já está feita, e agora veremos o que aconteceu com a Autofim, a Autofim já está feita, a AutoEquipe está para janeiro, ou, não sei, por o que nascerá, e esse recurso, renunciamos a eles, levamos para a E-Factory, e a E-Factory que designa o que vai ser feito com eles, é muito mais útil. Por quê? Porque, igual que temos que buscar um documento, como é que temos que buscar um documento também na AutoEquipe, em renta temos que buscar outro documento, e isso é uma turma que simplesmente faz rolosinhos, pegar, escrever e entrar.
</line>

<line speaker="C">
Tem coisas hoje, por exemplo, tem cheques. O time da Raquel tem uma pessoa só fazendo cheque em box. A gente está automatizando esses processos para pelo menos trazer velocidade para a esteira. Mas tem muito processo que é legado ao home, que eu entendo que um AI Factory centralizado não vai conseguir. Então o que a gente quer agora é ter alguns meses para acelerar essas automações e depois sim. Eu acho que aí o AI Factory entra para coisas mais estruturais.
</line>

<line speaker="A">
O negócio de alguma pessoa que faz xx anos está entendido, mas cuidado com o automatizado que vai sumir. Porque aí você está fazendo MTV, é algo que depois você vai querer mudar. Então, é um negócio de ir com cuidado, de pensar em "pô, puta, é que isto é muito ruim e tal, vou dedicar recursos para fazer isto", quando esses recursos aí não estão pensando no que a gente está querendo criar para longo prazo.
</line>

<line speaker="A">
Não estou em contra, mas para esse tipo de conversas, Não precisamos de um monte de gente, de trabalho de vicário, estagiário, que tem que ser feito e tá ok. Mas não envolvamos times estratégicos para fazer isso. E o que sim que temos que fazer é aprofundar nas conversas de descobrido o que queremos montar em plataforma, porque isso sim que... Vamos ter que botar 15 milhões de reais em montar plataforma com o MAPIT e vai acontecer.
</line>

<line speaker="A">
Vai demorar nove meses em fazer plataforma, em desacupar componentes. Isso é custoso. Se paramos aqui, o peixe e o capês, o relevante, aqui para a gente, é o peixe e o capês. Obrigado.
</line>

<line speaker="G">
Nossa, ainda bem que você não foi...
</line>

<line speaker="B">
Vou começar aqui e depois o time me complementa. O que a gente combinou é terminar auto equities e seguros até março e aí obviamente vai ter o decay desses times. Na sequência a gente está discutindo a... É, terminar tudo o que a gente combinou do ponto de vista de auto equities. Uma modernização dele. É fluxo de originação. E aí a gente tem a discussão sobre o que virá na sequência, quais são os temas, tem esse tema bem importante que o Sérgio comentou de modernização dos componentes transversais, dos corpos grandes, esse é um tema que a gente vai focar.
</line>

<line speaker="B">
Tem esse tema de home equity que a gente decidiu não fazer no momento e evoluir a experiência. E outros assuntos que a gente vai dar um "clip dive" um pouco mais profundo para entender como faremos, como por exemplo toda a discussão sobre Funding, servicing, que tem relação aqui com o modelo de plataforma de investimento A gente tem a outra discussão que tem conexão também com gestão de portfólio Que é a modernização do Recupera, do Collections Alguns temas que a gente já tem evoluído, que são novos produtos de negociação Então isso tudo tem conexão com modernização Aí a interface com a Factory é que muito do que...
</line>

<line speaker="B">
Inclusive nos processos que a gente faz de planejamento e priorização A gente vincula os dois times, então uma API a dependências ...introschines, por exemplo, da Maria e a Ivecoffs, a gente mapeia essas dependências entre introschines e muitas vezes os agentes foram, no caso do agente de AutoEco, ele foi construído fora na plataforma legal e depois ele vai sendo conectado na plataforma nova. Inclusive em seguros, a gente decidiu segurar, atrasar o pace de seguros em função da evolução da modernização, para depois poder conectar.
</line>

<line speaker="B">
E aí, fique à vontade.
</line>

<line speaker="I">
Acho que você já comentou, mas esses componentes que a gente está criando na plataforma de uma aluna de originação, eles garantem uma coerência do estado das propostas que estão evoluindo, etc., que beneficia os agentes. A gente consegue fazer com que os agentes trabalhem na proposta e os outros fluxos que a gente tem também mexam nessa proposta e ela não tenha coerência durante o ciclo de vida dela.
</line>

<line speaker="I">
Então existe uma interdependência... E o trabalho que está sendo feito nessa reestruturação de componentes beneficia a AI Vector, e o que hoje acaba sendo "forçada" a fazer em cima de uma plataforma menos eficiente e migrada depois. Se a gente conseguir avançar com essa a coerência dos concorrentes, a gente trabalha muito mais eficiente na AI Factory.
</line>

<line speaker="A">
Tirem os microfones. Ricardo quer falar. Escutem aí? Agora sim. Perfeito.
</line>

<line speaker="F">
Não, só para complementar. Eu acho que como temos que entender a arquitetura que estamos criando, que é uma arquitetura modular, estamos criando módulos que se complementam uns com os outros. Então, no Mac, temos por um lado... Os componentes da plataforma, que eu estava falando, como queremos componentes que resolvem problemas transversais a vários produtos, aparelhos, etc. Se trabalhou de componentes.
</line>

<line speaker="F">
Depois temos agentes de back-office, que ao mesmo tempo, ao invés de ser componentes da plataforma, são agentes que executam tarefas recurrentes, que às vezes podem ser código, às vezes podem ser agentes determinísticos, inclusive agentes com as funcionalidades. E depois temos as plataformas externas de fornecedores tipo Recupera, Gringo, etc. que também tem parte desses componentes. Temos o Novar, que vamos ir trabalhando com o passar do tempo para ir arremessando as cadenas nessa arquitetura de bar.
</line>

<line speaker="F">
E depois no Front temos também agentes conversacionais que também tem que ser componentes, que um agente de venda se possa utilizar para diferentes produtos. o DCEX, por exemplo, já está atendendo as perguntas de clientes de diferentes produtos, o mesmo em cobrança, etc. Os agentes não foram o resto de canais, componentes, agentes de backoffice, plataformas externas, no back, e o que temos é uma orquestração de todos esses componentes para conectar entre eles, dependendo do processo com o cliente em cada momento.
</line>

<line speaker="F">
Importante capturar de no input
</line>

<line speaker="A">
Então, se entendo bem aqui, não sei se Marcelo me ajuda ou Thiago, mas ao final temos dentro do mundo plataforma, o que é extração e componentes. E depois tem outra série de coisas que se chama automatizações, que é outro mundo diferente. Então, as automatizações, Ricardo, não sei se você está concordando aí comigo, mas as automatizações, ele não regret. Se é, no sentido de botar um robô que vai lá, pega um documento e traz aqui para a gente.
</line>

<line speaker="A">
Não regretem isso, isso tem que ser feito. E para isso, temos os times... As iniciativas de Backoff Automation da Maria Isso é inovação descentralizada Descentralizadamente temos times disponíveis Normalmente o time quando vê que a coisa está sendo uma bagunça, ou tal, faz esse negócio e faz ele O jeito de escalar isso direitinho é com Backoff Automation Então o antes possível é legal ir levando coisas para Backoff Automation Os componentes são necessários para que a orquestração funcione
</line>

<line speaker="A">
O que eu tenho, componentes que eu queria dizer, esse cara é Estado Civil, Estado Civil, a pessoa é o que se declara, é o que se comprova, e na data de comprovação, precisa de um certificado de matrimônio, para que a pessoa fale. Certidade de casamento. Certidade de casamento. É preciso ter casamento. Se eu tiver um encaixamento, quer dizer, uma automação, eu vou para um lugar, pego o sistema de encaixamento, volto.
</line>

<line speaker="A">
Dentro da automação, validação do conteúdo do sistema de encaixamento, pegar o sistema de encaixamento e colocar esse já no componente. Está validado, e nesta data, timestamp, check. Isso vira fonte de validade. Isso é plataforma. A automação não é plataforma. Se eu tenho aquele componente de efeito, a orquestração vai ser muito fácil. Se esse componente não estava feito, a orquestração não seria feita.
</line>

<line speaker="A">
Também deve ser feito, porque isso faz sentido para todo mundo. Para diferenciar, portanto, modificação de tecnologia, orquestração de componentes, automações, que não tem nada a ver com isso, liberado para fazer tudo, que a gente consiga, sabendo que queremos tentar centralizar o máximo possível para pegar sinergias na presença de água.
</line>

<line speaker="E">
O Ricardo convidou a gente para falar da interface com back office e modernização. Back office não, é AI Factory e modernização. Então acho que aqui não tem nada a complementar.
</line>

<line speaker="J">
O que o senhor ia complementar, eu acho que a pergunta hoje deve ser de muitas pessoas. Eu imagino o quão confuso às vezes possa ser para quem não é de tecnologia entender a diferença. O que a AI Factory consegue fazer, ou um agente de IA, Por que a gente fala tanto dessa fundação das plataformas que você trouxe essa pergunta? Acho que vale a gente tentar entender que é assim. A IA está naquele conversacional, dialogando com o cliente, etc.
</line>

<line speaker="J">
Mas não é a IA que vai no banco de dados alterar o dado, por exemplo. Quem vai no banco de dados alterar o dado é a plataforma institucional, que não é a IA. Então, a IA está conversando com o cliente e o cliente fala que quer alterar, sei lá, a data de nascimento. A IA por si só não vai no banco de dados, ela acessa uma API que está numa plataforma de dados de pessoa e altera esse dado. E é essa plataforma que também faz toda a validação antes da gente conseguir fazer essa atualização desse dado.
</line>

<line speaker="J">
Da mesma forma que a gente fala, por exemplo, na cobrança, que a gente quer ter melhores produtos, etc., de cobrança de negociação, a IA vai conseguir entender o perfil do cliente e qual o melhor produto a ofertar. Se não tiver uma plataforma que realmente tenha oferta de negociação de acordo com aquele perfil e execute aquilo, reestruture aquele contrato de acordo com aquilo, a IA não vai fazer isso.
</line>

<line speaker="J">
Então, os componentes são isso. Eles são a execução da coisa em si. E a IA tem todo esse diálogo, etc. e comunicação com a Santa Cruz. Obrigado.
</line>

<line speaker="I">
E a orquestração, quando a gente fala do orquestrador, etc., é quem olha, por exemplo, se nesse processo o cliente mudou uma garantia que ele quer, alguma coisa, a gente não invalida todo o processo, a gente pode reaproveitar a parte que o orquestrador é quem olha para aquilo e fala, olha, você vai precisar refazer a sua biometria, mas todo o resto você mantém. Então ele vai lá e mantém essa coerência, sabe?
</line>

<line speaker="I">
Ele diz que a biometria vai ser invocada com o próximo passo. Então, a gente consegue fazer idas e voltas no processo e manter um status daquela situação, daquele pedido de empréstimo centralizado que todo mundo consegue atuar sem conflitos. A orquestração pida dessa parte os componentes e as plataformas como na BUL.
</line>

<line speaker="G">
Eu queria colocar um exemplo de vômito. A orquestração em componentes. A carcitoria e os fornecedores externos. O CRIGO, por exemplo. A gente não quer investir nisso.
</line>

<line speaker="A">
A gente não sabe ainda qual é a missão desse fulano.
</line>

<line speaker="G">
A gente não sabe.
</line>

<line speaker="A">
A gente não quer investir nisso. A gente quer primeiro revisitar a jornada para garantir que estamos entendendo qual é a decisão que estamos tomando em cada momento. Decisões, tem muitas, por exemplo, uma cadeia de um produtor que tem uma jornada de 60 dias. Tem muitas decisões. Eu posso fazer quatro aprovações de crédito diferentes. Cada uma delas tem uma missão diferente. Até a gente não reconhecer a jornada, eu desisto, cara, não quero investir nisso, porque não faz sentido para mim, eu não adeus.
</line>

<line speaker="A">
Em um produto de 60 dias, investir num motor quando não chega na jornada, não faz sentido. Fazer isso em um produto como consignado, que é real time, que tem que dar aprovação e fechar, faz sentido. É necessário, não se pode operar sem isso, mas neste caso não quero investir nisso, realmente não faz sentido.
</line>

<line speaker="G">
Como esteja agora, deixe no toque, não invista.
</line>

<line speaker="A">
Por quê? Porque se não você vai investir em base a algo, uma premissa que eu acho que está errada. A premissa que você está partindo, que o status quo é a jornada atual que a gente tem, eu acredito que está errada. E como a gente tem que ter tempo para poder discutir sobre se essa premissa é válida, se não é válida, Eu não acho que seja bom investir bem em crédito.
</line>

<line speaker="G">
Não, eu não estou fazendo a premissa da jornada, eu estou fazendo o componente.
</line>

<line speaker="A">
O componente vai comprando. Mas o componente tem uma missão. E quando falamos, por exemplo, de aprovar um crédito, no caso de Romeno, eu tenho muitas dúvidas sobre essa aprovação de crédito. Eu vou explicar de novo o porquê. Porque a gente, quando chega ao Lei de Fórmula, a gente faz uma aprovação de crédito, certo? Mas depois, quando tem uma aprovação de renda, a gente faz outra aprovação de crédito, certo?
</line>

<line speaker="A">
Quando tenho o valor do imóvel, sempre faço outra aprovação de crédito. E quando resulta que tem dívidas do IPTU, mudo o valor do contrato e faço outra aprovação de crédito. Então vou estar fazendo cinco momentos diferentes, cada um dispõe ao mesmo componente, são componentes diferentes. Eu hoje não sei. Acho que o ponto é: antes da gente estar investindo em coisas que dá para perceber, que estão dando pau, que dão refluxos, que a gente não está entendendo direito e que nem o cliente precisa saber disso, de todo esse momento.
</line>

<line speaker="A">
Pode ter aprovações mais ou menos, porque são aprovações mais ou menos, e que essa é a realidade. Dado que tem cinco componentes valentes, realmente quero entrar em uma briga, de ter algo extremadamente assertivo com informação, com pouca informação, sendo que vai ser mentira que eu vou estar fazendo a aprovação final lá no final do contrato. Eu não sei qual vai ser isso e até não ter tempo de repensar sobre essa jornada.
</line>

<line speaker="A">
Por isso estou querendo que a gente não faça isso até... Agora, esse é um componente que a gente tem dúvidas. Tem um monte de componentes que a gente não tem dúvidas. O componente de arquivo está claro que tem que ser feito e não está feito. Está feito bem. O componente de agenda está claro que tem que ser feito. Tem uma série de coisas que sabemos não repetir, desenvolver elas. E tem outras que duvidamos.
</line>

<line speaker="A">
É só trabalhar naquela gente, tem certeza.
</line>

<line speaker="J">
Aqui tem um sentimento misto e acho que a gente vai ter uma agenda nesse momento. A gente vai falar mais da questão especificamente do ato. Eu entendo todas as provocações, mas o motor em si, em termos de mecânica, É uma mecânica e uma estrutura relativamente comum. O que diferencia pelos use cases, por exemplo, de home equity é como a gente vai construir as regras ali dentro do motor. Mas o motor em si, o que ele precisa é regras, decisão, acessar dados e afins.
</line>

<line speaker="J">
Isso é difícil de ser muito diferente. Então, eu acho que Tem como a gente chegar ao mesmo número do caminho, que é entender isso que é meio que mutável, independente do cenário, e o que realmente depende do cenário mutável.
</line>

<line speaker="A">
Mas motores, já tem uns sete motores.
</line>

<line speaker="J">
Não. A gente tem um motor. O que a gente tem são muitas políticas.
</line>

<line speaker="A">
Não, mas só fala alto-reco, alto-fim, continuado.
</line>

<line speaker="J">
Tudo isso é o mesmo motor. Então, se temos um motor... Esse motor existe, tem pontos que ele precisa ser evoluído, aí no análogo monográfico a gente vai fazer uma pesquisa.
</line>

<line speaker="A">
É um motor central, então, um motor para todos os produtos.
</line>

<line speaker="J">
Isso, temos um motor central que hoje tem uma questão, por exemplo, de que a gente tem uma dependência de um fornecedor que se ele cai, a gente para a originação da empresa inteira. Crivos.
</line>

<line speaker="D">
Crivos. Crivos. Então se ele cai, a gente para. Se ele cai muito pouco. É, mas é o risco que existe.
</line>

<line speaker="A">
Se a gente põe na pós-originação, pronto. Aí se parou, parou a empresa inteira. E a gente tem esse fio aqui, que parecemos que quando a gente fala que tem um sacrívor, o pessoal olha pra gente com cara estranha.
</line>

<line speaker="K">
Você deu o exemplo do C6. O C6 está bem à frente da gente da experiência. Lá é 100%.
</line>

<line speaker="A">
O problema é que a gente tem que transformar a companhia inteira, os processos, as plataformas para que sejam verdadeiramente AI-first.
</line>

<line speaker="F">
Este tipo de parceiros como o Tarsullion etc., não tem a mesma visão. Estamos indo a velocidades diferentes. ...
</line>

<line speaker="A">
Mas, dito isso, gosto da conversa porque, afinal, tem coisas que estão sujeitas a mudar e tem coisas que não. Então, a gente não vai ter um "engine" Então, a gente tomou esse desafio a fazer uma foto em cego, então o que a gente faria hoje no mundo da IA?
</line>

<line speaker="J">
Obviamente no passado, dois anos atrás, se alguém falasse assim: "Ah, vamos fazer uma agenda inteira", eu ia falar: "Você é maluco, você vai lidar com outras pessoas para fazer esse negócio, é impossível, a gente sabe da nossa estrutura, não é o nosso case principal". Mas a gente se colocou numa proposta de se desafiar para um mundo do dó, com o IA, e boa parte da complexidade dessas engines A questão da conexão com pontes externas, porque essas conexões elas mudam com muita frequência.
</line>

<line speaker="J">
Então você tinha que manter um time relativamente alto para o tempo todo ficar fazendo atualizações dessas conexões. Hoje a gente faz isso com uma IA muito simples, a gente pega a documentação do fornecedor, roda a IA, a gente atualiza nessa integração. Então a gente fez essa porta interna para a gente se desafiar, etc., no case de extensão de prazo, O portfólio que a gente vai colocar no ar ainda esse ano, provavelmente ali um pouquinho antes do Natal.
</line>

<line speaker="J">
A gente só tem regras realmente de negócio nesse momento. E é até um tipo de jornal, uma pessoa ali que vai pilotar um pouco dessa engenharia. Pra gente se ter, pra gente fazer o teste, pra gente entender se funciona ali ou não. No paralelo, a gente tá falando com outros fornecedores no mercado, entendendo o que eles têm, É o quão disruptivo, mais próximo daquilo que a gente entende que faz sentido e etc.
</line>

<line speaker="J">
E aqueles que a gente entende que faz sentido, a gente estava falando de talvez a gente fazer um contrato curto para rodar uma pauta. Porque a gente sabe que fornecedor e comerciante tudo funciona e a gente só consegue ver realmente como as coisas funcionam na hora que a gente coloca no ar. Então é nesse passo que estamos agora.
</line>

<line speaker="A">
É mais claro que a gente está aprendendo de você que a gente tem
</line>

<line speaker="J">
Então, acho que a gente teve uma discussão dessa numa agenda de modernização, mas de fato, o nosso objetivo agora não é assim, já temos uma decisão tomada e vamos nesse sentido. Nosso ponto é, vamos colocar... A estratégia para rodar como um todo, entender na prática como essas coisas vão funcionar e aí a gente ataca, até porque é uma decisão importante, não é para a gente tomar só com base em eu acho, etc.
</line>

<line speaker="J">
Então a nossa estratégia é, vamos rodar meio que algumas coisas em paralelo, testar um pouco dessas coisas, mas o que parece para a gente faz sentido é que realmente, dependência de um único fornecedor, é arriscado, deveríamos ter mais de uma coisa rodando ao mesmo tempo. A gente vai fazer todo o desenvolvimento interno ou vai colocar tudo em fornecedor? A gente vai colocar um pouco dessas coisas e entender um pouco os cases.
</line>

<line speaker="J">
Talvez a gente decida que para algumas coisas mais simples, etc., alguma coisa interna pode ir rodando e é bom passar do tempo. E aquilo que para a gente é mais crítico, talvez crédito, etc., a gente queira ainda deixar no fornecedor externo, que nos traga segurança e tudo mais. Bom, você ia falar alguma coisa que eu...
</line>

<line speaker="K">
Bom, primeiro eu vou concordar 100% com o que o Ricardo falou, a gente tem que concordar com o fornecedor, seja qual for o fornecedor, que vai nos acompanhar na evolução da credita, se definitivamente a gente já entendeu que transunião cria ou não é isso. Mas seja qual for o fornecedor interno ou externo, ele, assim como os agentes, precisa dessa evolução dos componentes e da plataforma para poder tomar as decisões certas.
</line>

<line speaker="K">
Hoje o nosso limitador não é o CRIVO. A gente poderia tirar o CRIVO hoje e colocar a FICO no lugar e ele não vai receber todos os dados, os dados que chegam nem sempre estão corretos, autorizados. Então, seja o que eu quis dizer, qual for o nosso fornecedor, tem uma base que a gente precisa preparar. Tem muita coisa ainda em hard code. Quando a gente fala, vamos tirar a nossa dependência do fornecedor, alguém vai estar pondo alguma coisa em hard code.
</line>

<line speaker="K">
E daqui dois meses a gente quer mudar, vai ter dificuldade. Isso é meio que uma bola de neve. A gente tem que tomar muito cuidado com isso.
</line>

<line speaker="A">
Mas é, só para garantir, tá? Se a gente falou que não queremos ter dependência do fornecedor, isso te obriga a definir uma missão de chegada, que pode ser muito fornecedor, ou pode ser uma solução interna que usa fornecedores para o ano. E tem que ser importante. Se a gente está concordando...
</line>

<line speaker="F">
Para mim, avisado, o processo é o seguinte. Temos hoje essa dependência. O primeiro ponto é não aumentar essa dependência. Não incluir novas funcionalidades, novas formas dentro da equipe. Estamos aumentando o tamanho do correio. Isso é o primeiro ponto. Segundo, estamos desenvolvendo uma ferramenta interna que estamos testando, que vamos ir evoluindo e com isso vamos ir integrando funcionalidades nessa ferramenta interna e sacando, quitando essas funcionalidades do outro cribo.
</line>

<line speaker="F">
O processo vai continuar, vai ser feito nos próximos meses e aí sabe, provavelmente a fim de ano, que vem ou pode ir, o tamanho desse cribo vai ser tão pequeno Vamos poder plantear esse saldo, se retiramos completamente o equilíbrio ou não. Esse é um pouco o caminho. Outra coisa, depois, é como temos um backup disso. E aí, em outra conversa diferente, que aplica a qualquer componente de nossa arquitetura.
</line>

<line speaker="F">
Que tipo de backup queremos ter. Se temos a mesma ferramenta que está em uma região diferente da AWS, com uma residencia diferente, etc. Ou queremos ter um fornecedor O que é isso?
</line>

<line speaker="G">
Fiz uma análise recente, a gente nesse ano teve, tudo bem, tendo lado da dependência com o CRI, mas a gente teve 10 vezes mais problemas em componentes internos para a decisão. Então a gente não quer depender do fornecedor que caiu 10 vezes menos do que as nossas próprias soluções. Então acho que é importante a gente entender que alguns desses fornecedores são robustos, e que talvez tragam para a gente algumas vantagens.
</line>

<line speaker="G">
Acho que essa é uma variável que a gente não deveria deixar de considerar. E aí acho que a gente está super alinhado no...
</line>

<line speaker="F">
... ... ... ... ... ... ... ...
</line>

<line speaker="G">
Concordamos em absoluto com o problema de janeiro, que era um problema de sete de janeiro. Acho que ele faz parte do porquê que a gente quer sair. A gente está super alinhado com o que quer sair. Aí eu acho que o que falta é a gente decidir o futuro, né? Acho que é essa reunião da semana que tem, a gente está melhor alinhado. Do meu ponto de vista, acho que o alinhamento precisa ser... Feijão. Feijão.
</line>

<line speaker="A">
Na próxima, vocês falam. Saiba.
</line>

<line speaker="G">
Onde... Está pegando café para pegar o Fox.
</line>

<line speaker="A">
Mas, no SOS, o passado, a gente dedicou uma hora e meia Hoje não vai ter esse negócio, mas acho que cinco de junho, dado que temos tanta, tanta, tanta coisa nas últimas três semanas, seria bacana que todo mundo mais ou menos conhecesse. Venha aqui, o meu radinho. Salve, vamos, vamos. O guardião de segurança, falta outro, o Janon, que deve estar dormindo, porque ele viu uma mensagem de 3 da manhã. Cada vez que...
</line>

<line speaker="A">
cada vez que está vindo por cá, diz assim, eu não sei, eu já estou dormindo. Eu acordo às 4, então o primeiro que vi foi o mensagem do Janon. Puta que pariu.
</line>

<line speaker="F">
O melhor que vocês podem fazer é dar um bom abraço a mim e a José.
</line>

<line speaker="A">
É serioso, gente. De verdade. Eu tenho muita inveja de muitos de vocês que não estão vendo esse grupo de slides. É um grupo de só um fórum. É um grupo de só um fórum. Vai, vai.
</line>

<line speaker="L">
Muitos louvores, né, Sérgio? Bom dia, pessoal. É difícil até saber por onde começar. Porque as últimas semanas têm sido bem intensas. Acho que alguns de vocês, muitos de vocês têm... Eu ouvi falar, alguns times de vocês tem sido envolvidos em muitas frentes de trabalho aqui. Acho que principalmente os times de negócio, porque a gente tomou a decisão de derrubar o desembolso. E tá fora já desde a semana passada, acho que foi.
</line>

<line speaker="L">
A gente... É, o Red Bull também. É, o Red Bull também, pra garantir que, caso a gente identifique que o ator malicioso conseguiu algum modo de geração da fila de desembolso, A gente consiga atuar mais rapidamente, enfim, a gente tenha tempo hábil para conseguir reverter. O que pensa em vocês? E eu estava falando isso com o time de prevenção afrão.
</line>

<line speaker="A">
Eu acho que seria útil ser específico com a conversa do tema 4 semanas. Eu já falava de muitos incidentes, de um foro de terapia, imagina, né? Sim, sim, sim. Eu acho que aqui nesse fórum, a gente tem muitas confidencialidades, porque, se não tu não vê, que a gente para de ser moço, é por tal, então acho que é importante, eu agradeceria. A boa notícia é que estamos de pé, estamos superando bem, estamos lutando.
</line>

<line speaker="I">
A má notícia é que estamos dormindo no fogo.
</line>

<line speaker="L">
É, mais ou menos isso, Marcelo. Foi mais de quatro semanas desde o último curso.
</line>

<line speaker="C">
Inclusive, já não no mensal.
</line>

<line speaker="L">
É, é. O Zanon está vindo, a gente teve um problema durante essa madrugada, ele foi com a Minuto Seguros.
</line>

<line speaker="A">
Só um comentário, a gente e todas as empresas de tecnologia, está uma pisadice louca, tá? Estão vários propostos, está muito louca.
</line>

<line speaker="L">
Até nesse momento a gente está, dá para considerar que a gente está bem, a gente está vendo vários dos outros empresas, o mercado financeiro como um todo... Não colapsando, mas tendo impactos financeiros muito significativos. A gente ainda não tem. Não tem, entendeu? Olha a maneira, hein? Ó, viu, Henrique? Vai ter bola, não tem caixa? Esse até não tem caixa.
</line>

<line speaker="H">
Aí atacado, não. O que que eu vou fazer?
</line>

<line speaker="A">
Vou tentar aqui atacar o barzinho. O barzinho na esquina? Não acredita. Não vai para o barzinho na esquina. Não vai para o barzinho na esquina.
</line>

<line speaker="B">
Não sabe de uma situação. Como o custo do ataque é zero, ele vai atacar todo mundo, o barzinho da esquina e o barzão.
</line>

<line speaker="H">
Mas ontem a gente teve um papo sobre temas de adicionar de caixa mais específicos também, de vulnerabilidades mais específicas.
</line>

<line speaker="L">
Sim, até no dia que a gente ativou o desembolso, o time do BTG me ligou. Eu não sabia que era o BTG, né? Então eu fiquei, putz, será que é o BTG mesmo? Aí eu fui no Slack, o Marguerite tinha me chamado e disse, cara, eu tô aqui no hospital, não posso falar, mandei o BTG falar comigo. E eles, o BTG, criaram um mecanismo de proteção do lado de lá. E o cara disse assim, cara, as fintechs do Brasil estão...
</line>

<line speaker="L">
Enlouquecendo o negócio aqui, a gente teve que criar por causa dos cyber-ataques. Então assim, é todo mundo. E aí, o caso do desembolso especificamente, e acho que isso é legal falar, Sérgio... O que você quer dizer especificamente? A gente teve três ataques nos últimos três semanas? Isso.
</line>

<line speaker="B">
Três ataques. Assim, até um pouco mais. 3 ataques por dia né, a gente tá falando.
</line>

<line speaker="L">
É, a gente mesmo fez 3 ataques por dia no escritário, porque é uma enxurrada de ataques diferentes, a gente tá tentando conter daqui e dali. A gente tá falando de agentes, então eles não cansam. A gente bloqueia ou faz uma melhoria, correção aqui, o cara só vira pro lado e continua e é incansável. Um hacker já toda vez desistido, um agente não vai desistir. Enfim, o desembolso especificamente, porque a gente tomou a decisão do Red Button, eu vi isso em alguns fóruns, tá certo?
</line>

<line speaker="L">
Ah, mas eu tenho várias camadas de segurança aqui, eu tenho prevenção fraude, eu tenho formalização. Gente, o atacante ele pula tudo isso. Nada que vocês tenham de proteções no front-end, no orto. O Pro Chain é o que o atendente não está batendo na tela da aplicação. Ele não está batendo no Pro Chain, não está clicando no botãozinho avançar, avançar, avançar. Dane-se, isso não importa para ele. Ele consegue bater lá direto no serviço de desembolso.
</line>

<line speaker="L">
Antes da gente dizer assim, o PTG paga o cliente, ele consegue lá alterar a fila, alterar o PIX, alterar a chave. É nesse nível. Ele está fazendo o mesmo caminho que os nossos sistemas fazem. Então a API que o nosso sistema usa para chamar o desembolso, o atacante também consegue fazer essa mesma chamada. Claro que ele não teve êxito, por isso ele não conseguiu levar grana. Mas assim resumidamente, tudo o que ele fez de caminho até aqui foi para chegar na transferência de valores.
</line>

<line speaker="L">
A gente viu, ele teve a oportunidade de acessar milhares ou milhões de dados dos nossos clientes e ele não fez. Ele olhou a... sei lá, na paginação tem 500 páginas. Ele olhou a primeira e a última. Ou seja, eu sei o que tem aqui e eu vou voltar para buscar, mas agora na hora do foco. É isso. A gente consegue perceber certinho que o caminho dele não é dados, não é exposição, ele quer... ...conferência de valores do que é o foco de dinheiro.
</line>

<line speaker="L">
Então, teoria...
</line>

<line speaker="A">
Dá a sensação que o... Dá a sensação que o acesso a dados confidenciais já virou uma comanda e todo mundo... Aí o cara fala, ô, me dá 50 mil dólares, me dá 500 dólares, me dá 50... Me dá três toques para que possa... ...se trocar isso.
</line>

<line speaker="G">
O que eu quero é que esses dados, ele consegue pegar esses dados e fazer o ingresso no acrójão. Sim.
</line>

<line speaker="A">
Acho que vale o recado, Romulo, de que assim, vamos tratar sempre esses casos em formas muito pequenas.
</line>

<line speaker="L">
Porque a gente viu o atacante como muito cirúrgico na nossa mente muitas vezes. Ele conhece todos os nossos processos até melhor que a gente. Ele está tentando fazer originação, ele está criando usuários falsos, ele está tentando bypassar os controles, ele conhece todos os fluxos e ele está tentando fazer com que o... Ele não conseguiu desembolsar, então ele está tentando fazer o fluxo inteiro.
</line>

<line speaker="A">
Eu tenho uma pergunta. Como a gente se descobre quando ainda tem um atacante dentro de casa? Porque a sensação que eu tenho com esse tema é como se eu tivesse alguém que está na minha casa, os meus filhos estão lá e ele está se passeando, estou querendo me visualizar o cara fora, mas ele continua. E é muito louco, porque a gente vê vocês que estão meio que tirando o cara fora, mas tiram por aqui, ele aparece por lá, meio que se vai esconder em um quarto ou no outro.
</line>

<line speaker="L">
Como vocês descobrem que tem de fato um atacante e não é, não sei, um usuário normal? Como vocês descobrem isso? Excelente tua pergunta, Sérgio. Essa é a maior complexidade, definir quando é uma ação maliciosa ou uma ação legítima. O que a gente tem são caminhos de assinatura e behavior, comportamento do atacante. Então, desde o momento que ele bate na cloudflare, que é a nossa tecnologia da ponta, até o movimento dele de entrada aqui, ele tem um caminho, o cliente normal tem um caminho, um caminho normal.
</line>

<line speaker="L">
E tem um caminho anônimo. Nenhum cliente vai lá e bate direto naquele produto, nenhum cliente vai lá e chama aquela API diretamente. Esse tipo de usuário, o server, o nosso cliente, ele não devia estar batendo lá na API de desembolso.
</line>

<line speaker="A">
Ah, mas então você está fazendo uma inferência e falando, oh, tanto que esse comportamento é anômalo, eu flago esse cara como atacante. Mas, na teoria, talvez poderia ter um atacante que tem um comportamento normal, porque se está meio que transvestindo para que ele pense que...
</line>

<line speaker="G">
O tema é que os ataques agora, como acontecem a uma velocidade tremenda, a uma escala tremenda, para vocês terem ideia,
</line>

<line speaker="F">
...que vem criando quase 200 milímetros para cercar. É um incerto de 1,5 milhões de lóminos que nós usamos. Então, esse tipo de comportamento, a tratar em grande escala e com tanta velocidade, é fácil de identificar se você tem uma observabilidade exata dentro de nós. O que eu ia comentar também é que, a parte positiva de todos os ataques, estamos melhorando muitas coisas. Olá! ... e outras não conhecidas.
</line>

<line speaker="F">
Estamos montando elas a uma velocidade muito maior e estamos criando processos de segurança. Um modelo é o de botão, que é básico, é fundamental, é muito grande, é importante governar, etc. E outro é o modelo de desembolso em nível de segurança maior. O que estamos fazendo é o de desembolsar as operações online, em tempo real. Estamos representando as operações durante duas horas, Nós temos os dois modelos extremos, o pedaço normal ou a ente correal, e o pedaço muito devagar, de pressão durante duas horas, etc.
</line>

<line speaker="F">
O desafio que vamos fazer é entender qual é o nível de risco. Agora é o momento para ir mudando de uma pedaça a outra. O cliente não vai estar esperando duas horas para ter o desembolso do novo empresário. Agora é um pouco o que temos que ir decidendo bem nos próximos dias, porque tem todo um risco do momento
</line>

<line speaker="B">
Cabe fazer uma pergunta? Sim. Acho que dois pontos. Sobre você ter uma sensação que isso vai ser normal, né? Os ataques e pelo menos a sensação que eu tenho e ouvindo comentários de especialistas e tudo mais. E aí me remete a anos, sei lá, 99, 2000, com a internet, quando veio os vírus e aí lançaram lá um antivírus. E isso criou uma barreira. Primeiro, se vocês, Ricardo, enxergam isso, uma solução estruturante, porque a impressão que eu tenho é que o mercado todo está meio que tirando água com o baldinho e o atacante vem com um container de água jogando no barco de novo.
</line>

<line speaker="B">
Então, a primeira pergunta é essa. E a segunda, se vocês podem falar um pouco sobre o lance da criptografia no pós-quanto, como que isso... É papel no mercado e como que a gente vai se preparar pra isso? Eu acho que é legal compartilhar com todo mundo esse tema. Bora, o Fabinho vai com uma cara assim, porra, que que é isso? Eu tenho uma última pergunta, mas ficou com uma febreira. O Matheus vai responder.
</line>

<line speaker="B">
O Matheus vai responder em 20 segundos, que eu me paguei muito.
</line>

<line speaker="G">
Tá muito baixo no mercado, né?
</line>

<line speaker="B">
Tá baixo. Ricardo, vai, vai.
</line>

<line speaker="A">
Põe, põe. Fecha aí o...
</line>

<line speaker="F">
Fecha o... Vai, Ricardo. Quando você pensa na segurança de uma arquitetura ou de qualquer companhia, tem dois elementos. Por um lado, tem sistemas que não têm vulnerabilidades, que não têm paques dentro do código. E, por outro lado, tem a capacidade de encriptar acesso a sistemas, comunicação, etc. para que outros atacantes não possam entrar. As vulnerabilidades, por um lado, é assegurar-se a equilibridade ao produto.
</line>

<line speaker="F">
O que está acontecendo hoje? O problema de tudo é a IA. Por um lado, a IA, que habilitou novos modelos como o Arters, que é o modelo mais estendido agora, que permite aos atacantes, nessa parte das vulnerabilidades dos sistemas, todas as arquiteturas têm muitas vulnerabilidades, muitas delas conhecidas, a maioria das companhias têm um backlog de arrumar vulnerabilidades de milhares de vulnerabilidades, mais outras também não conhecidas.
</line>

<line speaker="F">
Então, essas novas ferramentas de lei têm a capacidade de identificar essas vulnerabilidades muito rápido, identificar vulnerabilidades novas e atacar através delas. A consequência disso é positiva no sentido de que todas as companhias estamos acelerando nosso processo de arrumar vulnerabilidades e, portanto, como já avisaram, com o passo do tempo esse tema vai melhorar. Vamos ter uns meses bem difíceis porque o estoque de vulnerabilidades é muito grande em todas as companhias, em todos os serviços públicos, etc.
</line>

<line speaker="F">
E, portanto, vamos ter muitos ataques que vão fazer sucesso nos próximos meses Mas com o passo dos meses e anos, o stock de vulnerabilidades vai se reduzindo, o código vai ser mais seguro e cada vez mais difícil para os atacantes de sucesso nesse tipo de ataques de descobertas de humanidades. Outro tema é nosso sistema bem criptação dos dados, das comunicações, etc. Que aí é um pouco o contrário. O que está acontecendo?
</line>

<line speaker="F">
Que todo esse movimento que a AI está permitindo fazer junto às matemáticas, chegou também à criptografia. A criptografia está na base dessa capacidade de criptação de sistemas e comunicações. Nas últimas semanas, o que aconteceu foi, primeiro, a forma de arrumar isso é emigrar à criptografia pós-humânica. Essa criptografia que estávamos falando antes, A necessidade de melhorar como consequência o desenvolvimento dos ordenadores quânticos, que ainda não estão, mas que a gente pensa que podem estar em dois ou três anos.
</line>

<line speaker="F">
O que aconteceu? Que aí está o desenvolvimento mais rápido do desenvolvimento dos ordenadores quânticos. O primeiro anúncio da Ancelotti e do Pennei foi que eles encontraram uma forma de atacar a criptografia pós-quântica, com um ordenador quântico, essa nova criptografia que deveria nos proteger também poderia ser atacada. Então, isso não é tão importante agora mesmo. Mas há uma indicação do futuro que vai ser bem difícil criar uma nova criptografia que seja resiliente durante muito tempo, mas não problemática.
</line>

<line speaker="F">
Mas o que aconteceu é que umas duas semanas depois eles anunciaram cidades de Thais que também tinham resolvido como desencriptar a criptografia atual em certa medida. Não sabemos exatamente que tipo de curva indica que é o artefacto para encriptar os sistemas, etc. Mas pareceria que eles têm a capacidade de desencriptar, por exemplo, mensagens. Isso pode simplesmente dizer que algo que antes custava milhões de dólares para ser, agora custa milhões de dólares, que provavelmente não se vai estender a todo o mundo,
</line>

<line speaker="F">
Porque essa capacidade de goi aparentemente só tem eles, a antropocritologia. Mas o risco está em que como os modelos open source estão evoluindo muito rápido, como seis meses por ano atrás, os modelos na fronteira, pode ser que a metade do ano que vem essa capacidade de transferir criptas comece a ser pública. Por isso, agora todas as companhias, incluindo nós mesmos, temos que fazer um aceleração, um migração dos nossos sistemas criptográficos
</line>

<line speaker="F">
para sistemas pós-quantum para tratar de protegermos desse risco de que no segundo semestre do ano que vem podamos ter atores maliciosos que tenham acesso a essa capacidade de começar a fazer ataques diretos aos nossos sistemas criptográficos. Em resumo, o problema de curto prazo nos próximos meses são os ataques com NIA para descobrir e atacar vulnerabilidades de assistentes, mas o uso de para acelerar o processo de arrumar essas vulnerabilidades.
</line>

<line speaker="F">
O problema de meio e longo prazo e que a criptografia que temos hoje vai desaparecer de segura dentro de seis meses, um ano, e isso nos força a migrar a um novo sistema de criptografia. Mas que nem sabemos por quanto tempo vai durar, porque provavelmente já sabe que vamos ter que estar continuamente evoluindo Essas capacidades, temos que acostumar-nos a estar migrando a sistemas que vão ter uma vida útil cada vez mais corta.
</line>

<line speaker="L">
Acho que o ponto aqui, Ricardo, que tem, digamos, nos salvado, foi a plataforma que a gente desenvolveu de agentes para a defesa, o CIRA. A nossa plataforma de resposta a incidentes é o CIRA. Vocês têm que fazer um contrato com eles.
</line>

<line speaker="A">
Ela é...
</line>

<line speaker="K">
Tá entendido. Fala aí. Perfeito.
</line>

<line speaker="L">
Essa é uma outra permitida de trabalho. Olhando só para as 85 agentes.
</line>

<line speaker="A">
Não temos tempo de trabalhar nisso aí. A gente está trabalhando nisso. Basicamente, os agentes têm 85 agentes em produção na escala e se o local atacante infiltra e muda o processo, 85 agentes.
</line>

<line speaker="L">
Mas também faz parte do nosso ataque. Vocês já ouviram falar do Artex, né? Acabou o charme, né? É isso.
</line>

<line speaker="K">
Pronto, pergunta.
</line>

<line speaker="M">
A pergunta é relacionada a isso, mas como meu cérebro é pré-côntico, vou tentar conectar com o negócio. Você ainda não fez o upgrade? Não consegui ainda, estou na fila. Será que a gente, pelo nosso modelo de negócio, que a gente não tem os clientes aqui dentro, a gente faz sempre desembolso para fora, pegando o caso de desembolso aqui, mas pode servir para outras coisas. Tem alguma vantagem ou desvantagem versus o do Banking?
</line>

<line speaker="M">
Quando o cliente pega um empréstimo lá, esse empréstimo é depositado na própria conta do Nubank e o cliente já está lá dentro. Tem vantagens e desvantagens, porque a gente sempre tem que mandar o recurso para fora no caso do simbolismo, mas pode ter outras conexões na capa de documentos, no lead, nas parcerias, ou não seja, que a gente pode aprender com esses ataques ou que os atacantes estão tentando fazer e como que a gente tem vantagens e desvantagens desse tipo.
</line>

<line speaker="A">
Uma dupla camada de segurança que eles têm comparado com as emissoras. Eu não vejo nenhuma vantagem em a gente não ter a conta de desembolso, porque a conta força é uma dupla camada, a camada do empréstimo e a camada da conta que você controla as duas. Se você confia em você, é melhor ter a camada de segurança aqui dentro. Se você não confia em você, você está terceirizando o KYC dessa segunda camada de segurança a um terceiro, a IC.
</line>

<line speaker="M">
Bom, talvez não no bank, mas sei lá. No PicPay, o atacante vai lá, cria a conta e consegue, se ele consegue, vai passar o QS também. Claro. É realmente fácil. Cria a conta, faz o processo, recebe os impostos na hora, manda o dinheiro pra fora e faz, né? Tô pensando se... Desculpa. Fala aí, fala aí. É, eu vou arrumar tudo bom.
</line>

<line speaker="H">
O que está sendo inventado com contas, cartão, etc., que o garoto vai ter que inventar?
</line>

<line speaker="F">
Boa!
</line>

<line speaker="L">
Só o pessoal reforçar para os times para fazer treinamento de segurança lá.
</line>

<line speaker="A">
Reforçar para fazer treinamento de segurança.
</line>

<line speaker="L">
Muito bom, gostei. Eu também gostei.
</line>

<line speaker="A">
Sim, gostei. Eu gostei. A adesão dos times estava abaixo. Ah, por favor, o oficial estava aí. Obrigado. Um hormônio, que é um tema favorito da casa.
</line>

<line speaker="B">
Bom, estamos atualizados sobre o World Model, então só retomando 30 segundos do histórico. A gente subiu as ontologias que todos aqui produziram, a gente colocou o arquivo do BPM na repostada de informação, além disso a gente colocou também o histórico de um ano das notas do review, dos arquivos e das transcrições. Então isso é o que está hoje lá no banco de informações. A gente criou um grupo de beta, então tem cinco pessoas testando já, basicamente é um plugin no Cloud que consulta o world model, então ele traz essas informações baseadas nessa ontologia que a gente já subiu.
</line>

<line speaker="B">
Na semana passada a gente expandiu colocando, fazendo um pelo outro, colocando o comitê de produto e tecnologia, então é uma reunião que acontece semanalmente, A transcrição da reunião vai direto para o que a gente construiu junto com o time de DevSec, um fluxo onde ele captura o que foi discutido ali. Ele tem duas camadas de sanitização, uma na Cloudflare, que é um programa, um sistema que se chama Worker, e a outra dentro da nossa ferramenta, que é o Impostor de Informação, que é uma ferramenta que se chama Wikidon.
</line>

<line speaker="B">
Então ele é um agente que sanitiza. A gente testou inclusive isso e ele tira comentários que possam ter havido com a sua pessoa, então ele sanitiza e tira tudo isso. E além disso o canal de Slack, que é o canal de Podtech Leadership, ele também passa esse fluxo, ele captura o resumo desse canal, sanitiza e coloca na base de informação. Então com isso a gente está testando essa expansão dessa base na direção da gente trazer ali as decisões
</line>

<line speaker="B">
que a gente tem nos principais comitês. Então esse é um resumo de aonde estamos. Aí ontem a gente fez uma discussão que tem acho que dois principais todos aqui. O primeiro, a gente vai montar uma convenção sobre como a gente armazena essas informações dentro do nosso repositório de informações, porque na medida que a gente começa a colocar os comitês, os canais de Slack, as reuniões, A gente precisa organizar como que a gente grava essa informação, né?
</line>

<line speaker="B">
Então como é que vai ser a dinâmica? Se a gente cria... Como é que a gente vai criar a conexão entre os arquivos e a ontologia? Como que a gente vai garantir que... Imagina que a gente discute no canal do Slack e aí um time postou o arquivo 1, aí dali a 3 dias ele postou de novo o mesmo arquivo com uma atualização. A gente precisa criar uma forma dessa gravação lá não ter arquivos ali... ...do aplicados, né?
</line>

<line speaker="B">
Então, a deduplicação dos arquivos. Como é que a gente cria o que a gente chamou de Wiki, né? Então, a partir de vários arquivos, que é o mesmo assunto, como é que você vai indexando isso? Então, tem uma série de convenções que a gente quer criar.
</line>

<line speaker="A">
Esse tema do Wiki, eu não... Bom, não pessoal, mas profissional, porque não pessoal não sou tão chato, mas eu tenho um Wiki bem legal, que o que faz é pegar todos os research que eu recebo nos diferentes canais. E eu preciso pegar o brasileiro, tá? Acabo de crédito, bancos... Então tenho um robocinho que coleta tudo isso, armazena em uma convenção interna, por ordem de chegada do negócio, e ele me manda atualizar o WIC.
</line>

<line speaker="A">
Esse WIC tem a definição dos meus empreendimentos no mercado brasileiro, qual é o status, quais são as previsões, então ele me cria um view meu sobre o mercado, super bacana, quando eu tenho que ir a algum lugar, então faço uma revisão do WIC, então tenho todos os meus bem frescos. Super, super, super legal. Ele ao final o que está fazendo é puxando toda a inteligência de todos os research firms, mantendo atualizado ele constantemente e atualizando o que seria como eu penso sobre o mercado de crédito, em base a não só os dados, mas também a visão de todos os analistas.
</line>

<line speaker="A">
Acho fantástico, muito legal.
</line>

<line speaker="B">
Boa, a gente falou sobre esse nome e aí no fundo a gente quer criar uma comunidade de risco parecida com isso dentro do órgão móvel. Feito isso, a gente vai começar a expandir para outros comitês, outras reuniões que as nossas áreas possuem. E aí, na sequência, a gente vai começar a abrir o uso do WordModel para esse grupo aqui. Vai ser o próximo grupo de usuários.
</line>

<line speaker="A">
O uso do WordModel, só para garantir que tudo está a par, é basicamente um plugin que você recebe no blog, você faz o plugin, conecta ele, No começo você tem que falar, usar o Word Model, depois você já aprendeu, já usa normal o Flow e simplesmente o Flow vira mais inteligente.
</line>

<line speaker="B">
Exato, é isso.
</line>

<line speaker="A">
Outra pergunta aí, os nossos Transcripts, não sei se querem falar sobre isso.
</line>

<line speaker="B">
A gente tem feito uma reflexão sobre qual seria a ferramenta ideal de transcrição na CREDITAS e o nosso intuito aqui é padronizar. E aí, o que a gente tem visto é que a própria transcrição do Google Meetings era uma transcrição ruim, mas parece que tem melhorado. Então, a gente gostaria de utilizar o Google Meetings como solução, porque todos nós que temos, né? Então, vamos comparar com outras soluções.
</line>

<line speaker="B">
Algumas pessoas aqui usam Notion, outras usam Ganola. A gente tem visto que o Cloud Meetings está disponível também já na maior parte do mundo. Os usuários que clodem, mas acreditam, não é sempre que acreditam que tem acesso ao clodem, então, direcionalmente, a gente gostaria de usar o Google Meet para ter uma transcrição boa, porque a base da... o principal, a matéria-prima ali de uma reunião é a transcrição, porque a criação do resumo ou dos estudos, a gente pode criar uma skill própria dentro do remodel, cada um de nós aqui cria a skill que preferir.
</line>

<line speaker="B">
Então a gente vai fazer uma análise um pouco mais profunda nas próximas semanas sobre o Lomix, compará-lo com outras transcrições.
</line>

<line speaker="A">
Então isso é... Algum comentário que vocês pararam de descobrir nesse trabalho? Bom, o que falava o senhor primeiro?
</line>

<line speaker="H">
Eu queria falar um pouquinho sobre as diferenças para comparar as transcrições.
</line>

<line speaker="A">
Tá, deixa eu me lembrar o que você falou. Você tem que separar o que é a transcrição do que é o esquema que você faz para fazer o resumo. Então a gente vai tentar atacar a transcrição, que é o dado adulto. O dado bruto, ou teoricamente o dado bruto, deveria ser as plataformas nativas. Se você está usando Google ou Google Play, se você está usando Zoom ou o de Zoom, e se você está usando Teams ou o de Teams.
</line>

<line speaker="A">
Cada um, o normal seria que fosse o dele, porque assim você não tem um chatinho intrusivo que está lá, que está marchando em linha, que tem robotas que são que pensam. Então isso deveria ser um ponto de partida. O que eu acho que a gente tem que trabalhar, e acho que faz sentido, deve ser o único, porque senão, Temos uma sala com 25 pessoas, cada uma das 25 gastando tokens, fazendo transcrição, e não está, porque não faz sentido.
</line>

<line speaker="A">
Uma única transcrição, dado o bruto, mas aí o tratamento dessa transcrição, eu acho que é importante, cara, porque você fala, ah, ela não se faz a sua, então isso a mim não é só uma proposta banal, tá? Eu acho que sim que tem que ter determinadas coisas, onde eu quero ter alguma visualização específica, mas padronizar o jeito em que ela lê a reunião, aí já tem problemas de comunicação entre nós. Se cada um de nós tem a própria resuma da reunião, porque está como um padrão, e me parece que ainda vai piorar a nossa capacidade de, sabe, de se comunicar e de se falar.
</line>

<line speaker="A">
Então, portanto, o importante que vocês definam é o workflow, não é? Eu entro na reunião, se tem um trânsito, o trânsito se armazena em algum lugar que está disponível, se cria um skill, esse skill se animiza a essa informação, faz o que seja, não é? E como a pessoa tem acesso ao trânsito daquela reunião, ao resumo daquela reunião, como se faz isso, e depois como isso vai para o... Essas coisas de armazenamento e compartilhamento são importantes.
</line>

<line speaker="H">
Eu ia comentar rapidinho só sobre as diferentes ferramentas, para até pegar a impressão do porquê. Eu entendo que usar o do Google parece fazer sentido lógico da FITARRI, né, de Joe Smith, Mas eu particularmente uso bastante o Notion por razões de organização. Eu vejo muita gente usando o Granola e a provocação do Granola é que ele resolve um problema que os outros espertos tinham sem aparecer um robozinho dentro.
</line>

<line speaker="H">
Ele consegue saber quem tá falando o quê através de um conector ali que começou a aparecer agora.
</line>

<line speaker="D">
Notion agora também.
</line>

<line speaker="H">
Notion agora também? Não, tô usando ainda. E eu não percebi, então preciso ver. Mas fora isso, alguém me falou que o Granola você também consegue pegar e capturar dela no momento que você fala, sei lá o que é esse log. Para a informação pessoal, depois uso e, enfim, melhor uso da ferramenta, e aí eu estou falando do pessoal, não do remodel, me pareceu muito bom. E aí, provocação, será que não vale a pena a gente não desconsiderar?
</line>

<line speaker="H">
Será que o Granola é melhor como ferramenta institucional do que usar o MITO?
</line>

<line speaker="A">
O programa é dele, mas o mercado. Eu sou o Edu Paraná Bras, são 10 dólares por uma coisa do estilo, vezes mil pessoas, são 10 mil dólares, vezes 12 meses, são 120 mil dólares, então é 300 mil reais. Deve convencer.
</line>

<line speaker="J">
É, deve convencer. Aí ele cabeçou o meu cacho.
</line>

<line speaker="B">
Mas só fazer um comentário que a gente fez ontem. No fundo, a gente construiu uma tabela pegando várias features do nosso sistema de publicação. Você pega o meu nome e notas, eles são muito bons mesmo, e você descontraia outras features ao só usar as suas. Mas no fundo o que acontece é que todas essas ferramentas vão virar commodity na nossa sensação, porque elas estão meio que cat-out umas com as outras.
</line>

<line speaker="B">
Então no final das contas vai ser uma decisão sobre o preço mesmo.
</line>

<line speaker="A">
Sobre o tema da organização pessoal, que esse é outro ponto...
</line>

<line speaker="F">
Estamos falando da capacidade de capturar transcrição. Por exemplo, como usuário de InnoVision, de Granola, você não usa transcrição, você usa o formato de resumo. Mas o resumo vai ser criado no mesmo processo, logo afinal, que o senhor falou. Estamos estandarizando para aproveitar o tempo todo como ferramenta o que precisamos é uma boa transcrição da classe. E isso mostra que o GERMI e todos os tripulantes de graça deveriam ter a capacidade de fazer uma boa transcrição e entrar no workflow para fazer o resumo ou ação com a expressão.
</line>

<line speaker="A">
Então, portanto, deveria ser um problema menos de ferramenta e mais de criação de workflow post-travel, tá? Se você, por exemplo, for organização, se você acha que Notion tem que ser a sua ferramenta de organização, não tem problema, aí você vai criar um robocinho que vai pegar o tráfego que está no repositório central, que é o que estamos tentando buscar, para que tenha só uma fonte da verdade, e você pode pegar o resultado e automaticamente ele cresce, porque isso é o Notion, não tem problema, mas é evitar ter uma multiplicidade de ferramentas que fazem trás, que é o que estamos tentando evitar.
</line>

<line speaker="H">
Perfeito.
</line>

<line speaker="A">
Então, ontem falamos sobre isso, então tem diferentes adesões aí. Uma é o usuário e outra é o World Model. O World Model, a gente provavelmente quer sanitizar as informações porque são disponibilizadas para todo mundo. Agora, a pessoa que estava naquela reunião é justo falar: "Pô, eu tenho acesso ao dado do outro". Nós temos que buscar o box ou o prato 6. Chega aí.
</line>

<line speaker="N">
Na transcrição do Wix hoje, ela aparece lá em cima. Você vê ali, o Gemini está transcrevendo a reunião. E aí, quando você está com externos ou com uma reunião com pessoas que não necessariamente são internas, muitas vezes elas ligam, porque elas sentem que não são fáceis. E também a gente faz reunião em outras plataformas. Outras Zoom ou Teams e etc. E nessas eu não consigo usar essa transcrição.
</line>

<line speaker="G">
Não sei se isso já está compreendido. A gente vai ter que pegar a transcrição do Zoom também, pelo menos.
</line>

<line speaker="B">
Para ter a transcrição bruta do Zoom e do Google Maps.
</line>

<line speaker="A">
A gente tem que falar sobre o plataforma externo. Temps, por exemplo. Temps também é muito externo. Temps é o mais. Então, o que é que acontece? Não temos infuséquia aqui agora, não? Ricardo, infuséquia de porta-barabos, então. Tchau, tchau. Não, não, não. Tem o que? Comportamento oficial e depois comportamento extraoficial. Comportamento oficial seria ideal, porque antes sempre tivemos os trans, que nos deram diferentes coisas, e depois tem comportamento extraoficial, que é cada um livre de fazer o que quiser fazer.
</line>

<line speaker="A">
Mas para o repositório centralizado, acho que aí é melhor ir a caminhar por algum lugar que seja padrão, isto é, toda reunião de créditos é transcrita, toda, absolutamente toda, isso tem que enxergar, tem que enxergar alguma coisa, mas que por default, todo o Google Meet de créditos tem Transcript conectado. Isso não quer dizer que o Transcript é disponibilizado para o World Model, E aí, pega o trânsito, faz o resumo, entrega para a pessoa correspondente e depois sanitiza e envia ou não envia para o almoço, usando uma série de refriñas que tem que estar estruturadas.
</line>

<line speaker="C">
E a ação é de impresso? As reuniões do in person, que a gente não tem ninguém online, então a gente teria sempre que ter um hábito de abrir o Google Meet.
</line>

<line speaker="A">
Eu faço isso hoje em dia no meu Notion.
</line>

<line speaker="C">
Mas eu sou Notion, eu no meu Granola. Mas se a gente quer no Google, a gente vai ter que também excluir.
</line>

<line speaker="A">
Por isso, seria aqui. Você abre o Google Meet e faz o negócio. Você deveria ser o estágio. Se a gente tem que responder a transcrição, a Google Meet, a gente deve sempre ter o Google Meet que todo mundo tem. Se não temos um problema de que eu sou Granola, eu sou Notion, etc. Eu não tenho nenhum problema, assim. Bom, eu sou bem chatinho com o negócio do Google Meet, porque eu odeio o Google Meet. É, não é bom, mas é essencial.
</line>

<line speaker="A">
Mas a minha concessão é que eu vou usar sempre que você queria ser o Orfão. Eu vou entrar com o Orfão, eu vou integrar com as minhas coisas e pronto. Mas o importante é a criação do Orfão.
</line>

<line speaker="G">
Mas já está definido então que é o Google Meet. Não, não está definido.
</line>

<line speaker="B">
Ah, eu não, mas sim. É, diz o Google Meet sim, mas nós podemos fazer mais uma comparação só para ter certeza que a transcrição é minimamente suficiente.
</line>

<line speaker="G">
É, porque eu concordo, é bem ruim o Google Meet.
</line>

<line speaker="E">
Mas melhorou um dos últimos campos, essa é a hipótese. Mas por exemplo, se eu pago no chão...
</line>

<line speaker="A">
Então, é uma boa pergunta, mas direcionalmente, se a gente chega a um grau de maturidade com Google Mix e vemos que a ponência funciona bem e que os portos funcionam, a gente poderia sim, não usar outras ferramentas, usar o tratamento normal, porque nós temos multiplicidade de transcrições, de dados confidenciais que estão sendo rodados, ...
</line>

<line speaker="J">
Quando a gente tiver numa agenda todo presencial, as transcrições que eu peguei até hoje estavam bem falhadas. Eu não sei se vai funcionar muito bem.
</line>

<line speaker="B">
Mas é um ponto bom de testar esses dois casos. Um caso onde está todo mundo online e um caso onde as pessoas estão na sala.
</line>

<line speaker="A">
E você testou isso mesmo em presencial, cinco ou vinte, cinco ou outra ferramenta?
</line>

<line speaker="F">
Granola é muito bom.
</line>

<line speaker="J">
Sim, o Granola e o Lotion vão melhor do que o Lotion.
</line>

<line speaker="B">
Vamos testar isso.
</line>

<line speaker="F">
Sim, mas no ponto do sério que eu concordo, é direcionalmente, temos que ter uma padronização, mas por enquanto, até ter isso bem definido, padronizado, expandido, etc., cada uma das coisas pode continuar usando o novo sistema, não é o que se diz, não tem problema, agora mesmo, mas nos próximos meses vamos padronizar a plataforma de fazer, para ter um modelo justo e não ter duplicidade.
</line>

<line speaker="A">
Obrigado, Ricardo, por deixar a gente usar...
</line>

<line speaker="C">
Eu falei para a organização do meu time, eu falei...
</line>

<line speaker="E">
Eu entendo como pode ser essa turma. Outra palavra. Eu uso o máximo, eu uso toda licença. Sim, mas é uma diferença considerável. É uma ordem de credência.
</line>

<line speaker="A">
Deu uma exagerada, não?
</line>

<line speaker="E">
Não, eu saí do estudo esses dias deles. Eu só pago 200, eu uso ela no fundo. Consigo zerar toda a minha cota mensal e semanal.
</line>

<line speaker="A">
Porque tem bastante gente que deve estar maximizando o dobro sem bloco, não? Quantos maximizam? Quantos chegam a maximizar os 30% e os 200%?
</line>

<line speaker="E">
A gente não consegue ter essa informação ainda porque é uma restrição do próprio... do próprio aponte que a gente tem lá no Andropic. Só que agora o time de foundation habilitou uma feature nova dentro do Data Dog que a gente vai conseguir monitorar e ter esse tipo de informação.
</line>

<line speaker="A">
Mais uma pergunta. Eu falo a licença aqui com o Astrocom, o pessoal ainda não conseguiu fazer a migração do aeroporto e eu faço o O pobre concern de se alguém me controla para me policiar.
</line>

<line speaker="E">
Sim, a gente tem um limite lá no cartão de crédito. E se você... E se você pedir a conta? A gente dá a conta. Acho que está na faixa de... É pouquinho o perplex. Acho que não passa dos 300 dólares, 300, 400, alguma coisa assim. Então, tem limite da conta.
</line>

<line speaker="A">
Mais uma pergunta, as pessoas sabem que elas estão estourando e demais, ou não? Quando elas estouram, qual é a governança de que elas continuem trabalhando?
</line>

<line speaker="E">
Hoje, se a pessoa estoura, ela não consegue, ela para de trabalhar, e aí geralmente, ou se ela está executando alguma coisa muito importante que ela precisa continuar, ela abre um ticket, ou chama algum eu, ou o Eduardo, ou o Jé, muitas vezes o Massu está aí, Pra colocar um pouco mais de crédito. Aí a gente ou muda a licença ou a gente coloca 50 dólares especificamente pra aquela pessoa. Tá bom. Só um ponto.
</line>

<line speaker="E">
Eu acho que essa questão da organization, o principal desafio é trabalhar os artifacts junto pra criação de documento. Entre o tempo que faz mais ou menos um mês, Carlos que me ensina... Segunda-feira no e-mail que a gente agora consegue compartilhar reflexos entre organizações. É só você convidar pelo e-mail, a pessoa acessa. Não sei, a gente trabalha junto. A gente está se dividindo aqui, mas não funciona igual.
</line>

<line speaker="E">
Sim. É, mas aí também é uma decisão que dá pra... Mas também dá pra gente...
</line>

<line speaker="A">
Pode, pede um histórico. Pode passar aí para o Fábio. Fiquem aí. Qual é o jeito de trabalhar, o artefato, como interagem, sua prática, cada vez que você quer falar. É que eu trabalho com pessoas assim, eu não trabalho por ninguém. Eu sempre sou eu comigo mesmo. Então aí, essa negócio de trabalhar de cima e com o outro lado, não, eu quero aprender.
</line>

<line speaker="M">
Eu acho que você vai ser antigo, assim. Basicamente a diferença entre trabalhar sozinho e do jeito que a gente trabalhava até 6 meses atrás no Google Flex, como é que chama? Google Suite. Então quando a gente, até alguns meses atrás, até hoje faz o... nós vamos revir, vamos fazer a apresentação de forma colaborativa. No passado, como vocês trabalham, PTT pra lá e pra cá, é como tá funcionando hoje no cloud basicamente.
</line>

<line speaker="M">
Você faz, aí você manda pra alguém, mas não dá pra mandar uma coisa interativa, que é muito legal o que o Cloud faz. Aí você manda uma versão PDF ou HTML do que você fez. Aí a pessoa comenta, aí você volta. Os artefatos que a gente tá conseguindo compartilhar é muito legal, porque é o que a gente fazia nas apresentações do Google potencializado com a inteligência do Cloud. Então, eu fiz um artefato de Market Share,
</line>

<line speaker="M">
E eu falei: "Carlos, cara, me ajuda aqui com o dado específico dos bancos que você tem." Ele foi lá e comentou o meu próprio artefato, falando: "Claude, resolve isso." E ele não pediu pra mim falar assim: "Eu tenho essa informação." Ele foi lá e fez. A gente não consegue fazer isso em todos os lugares. A gente busca fazer isso em uma só parte.
</line>

<line speaker="A">
Tem uma página que tem um market share, eu falei um pouco mais. Isso aí, eu criei um artefato com base no caso da B3 de market share. Você tem um... Você tem em algum lugar um módulo que vai buscar a data do A3 que está em algum lugar, no drive, ou direto no site, o head sheet. O head sheet, que está todo esse data pronotizado lá por último dia. Você colocou aí um skill que cria uma informação de market share.
</line>

<line speaker="A">
Isso demonstra nada de melhor?
</line>

<line speaker="M">
Nem skill, é literalmente um artefato que mostra a evolução do market share por player. Ok, beleza. E aí? E aí eu compartilhei e o cara disse: "Nossa, que legal, eu queria ver também com essa visão". Antes que ele fazia, ele falava assim: "Cara, você cria essa visão?" Eu queria a visão por estado também, não só por player. Agora ele consegue ir lá e falar assim: "Cloide, cria essa mesma visão que o Fabio criou por player, cria por estado".
</line>

<line speaker="M">
Ele vai e faz. Ele quem? O Cloe. O Cloe é tão caro assim. É porque eu criei, mas ele consegue trabalhar junto.
</line>

<line speaker="A">
Só que em alguns lugares esse negócio funciona e na maioria dos outros não funciona. E daí a diferença do negócio, efetivamente, do negócio comparado com... O Google antes de pilotado vai estar sempre atualizado. Isso, por que não? É o Google... Você cria um treinamento que a cada X período, ele vai lá e atualiza. Se quer diário, se quer semanal... Ou você faz uma pergunta. Então, é o Google Slides que a gente tinha que colocar lá.
</line>

<line speaker="A">
Potencializado... Mais ou menos, porque se vocês tivessem um Google Slides no Drive, conjunto dos dois, né? E esse Vodafone está feito em base a umas instruções que estão feitas em cloud. Ele pode também fazer as instruções em cloud que mudem diretamente a apresentação. E você pode fazer o mesmo. Os dois interagem com a mesma apresentação.
</line>

<line speaker="M">
É, mas o Google é limitado nisso. É um tempo de apresentação, é um tempo. Você filtra e você, o mais legal, você faz pergunta. Ele não faz pergunta, ele vai atrás e faz pergunta. Você faz pergunta. Você pode fazer perguntas a qualquer coisa que você quiser.
</line>

<line speaker="K">
Ou pode ser um HTML, ou pode ser um PPT, ou pode ser qualquer coisa. Eu não vejo aí o motivo... É que é mais fácil, no próximo, na sessão específica do Dash, foi um comentário, nesse ponto eu não entendi. Pegue dados externos fora o hashit e tem que explicar o que está variando nesse volume.
</line>

<line speaker="B">
Mas isso já está funcionando já. É muito mais interativo, certo? Muito mais fácil.
</line>

<line speaker="H">
Eu tenho o cloud cooperativo para mim em casa, em outro projeto é meu pessoal e eu compartilho com duas outras pessoas. E aí eu tenho a impressão que é possível fazer isso, porque o que eles estão falando é compartilhar um artefato não só como leitora, mas também como editora. Então acho que isso a gente consegue fazer dentro de uma única organização. Não, não, a gente já está fazendo isso, já.
</line>

<line speaker="A">
Não, não, mas não é isso.
</line>

<line speaker="H">
Então, se eu quiser colocar alguém compartilhando com o meu editor o mesmo artefato, que não é da mesma organização, não estou fazendo isso. É possível colocar pessoas de outra organização também trabalhando no mesmo artefato, assim é o ponto.
</line>

<line speaker="B">
A gente já faz isso hoje, já.
</line>

<line speaker="H">
A gente aqui tem várias organizações. Pensa que ao invés de ser organizações dentro da Acreditas, pensa assim, com a Acreditas e outras três empresas. Tanto faz, é organização anyway. Para a Clodier, cada uma é uma empresa, certo? A gente não testou isso.
</line>

<line speaker="E">
A presença de estar, né? Mas eu imagino que sim, porque é algo que vai no e-mail, só que a pessoa precisa ter uma conta no cloud.
</line>

<line speaker="H">
É isso. Então, desde que a pessoa tenha conta no cloud, independente dela estar em outra organização, eu acho que o que você quer, que é poder colocar essa outra pessoa como editor do seu artefato, é possível. Mas a gente tem que ver se, por segurança, está permitido assim.
</line>

<line speaker="I">
Isso já está habilitado, a gente está testando isso em semana. A única restrição até é o que?
</line>

<line speaker="M">
E aí tem o outro, esse é dos artefatos, tem o outro que agora que ele entra nas reuniões, que é super legal. O que acontece, quando tem duas organizações, você bota dois, duas pessoas colocam, aí ele não faz mais. Ele fala assim, eu não posso responder porque tem pessoas, a gente colocou outra organização. Aí ele... Fora que não falava um dia pro outro, ele não tem uma piada. Mas o ponto é, são dois exemplos, deve ter 25.
</line>

<line speaker="M">
Os skills pra mim é o mais grande. Que é o problema, a raiz são as organizações. Que eu já li.
</line>

<line speaker="F">
É uma questão de custo.
</line>

<line speaker="E">
Aí acho que tem alguns pontos assim, eu acho que compartilhamento de skills. Eu acho que tem uma frente que dá pra gente trabalhar que é a promoção de skills de maneira corporativa. Eu acho que até a gente já fez alguns casos desse, que o pessoal, essa skill é uma skill que a gente quer distribuir para todo mundo. Aí a gente pode acionar o time do Jeff, né?
</line>

<line speaker="G">
Tem no portal do desenvolvedor, já tem uma possibilidade de compartilhar a skill.
</line>

<line speaker="E">
Isso, compartilhar a skill e essa skill até instalar também, né?
</line>

<line speaker="K">
Tem...
</line>

<line speaker="E">
É um mecanismo que dá pra promover também, assistiu pra todas as organizações. O Tio já fez isso, então daria pra criar algum mecanismo nesse sentido.
</line>

<line speaker="C">
Temos que ir procurar os hackers então.
</line>

<line speaker="E">
É, tem que procurar aí algum hacker. E em relação à troca de organization de pessoas, o ponto contra é que você perde a sua memória. Tem um prompt que eles mesmo fizeram lá, se você for ver, que é importar a sua memória. Então ele cria um prompt para pegar toda a informação que ele conhece sobre você, o próprio código, e tentar mandar para a sua outra organização, e assim procurar aquela memória. Lógico que não vai ser o perfeito 100%, mas resolve uns 80%.
</line>

<line speaker="A">
Ainda é algo muito urgente, por favor, algum minuto.
</line>

<line speaker="C">
As mãos de Jovem Rio de Janeiro?
</line>

<line speaker="A">
Não, já é. .
</line>

<line speaker="C">
. . . . . . . . . . . . . . . . . . . . . . . . . . .
</line>

<line speaker="A">
. .
</line>

<line speaker="C">
. .
</line>

<line speaker="A">
.
</line>

<line speaker="C">
. . . . . . . . . . . .
</line>

<line speaker="A">
. . . . . . . . .
</line>

<line speaker="C">
.
</line>

<line speaker="A">
.
</line>

<line speaker="C">
. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
</line>

<line speaker="A">
. . . . . . . .
</line>

<line speaker="C">
. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
</line>

<line speaker="A">
... O time de analistas toca.
</line>

<line speaker="C">
É que eu volto da Espanha, vou estar no Flamengo. Da última semana de férias, não tem todas as reuniões, foi na semana pós-eleição, na última semana de férias.
</line>

<line speaker="A">
O que mais? Alguém mais? Vamos lá.
</line>
