---
title: Incidente de Segurança - Vazamento de Dados Creditas ‣
date: 2026-06-06
datetime_madrid: "2026-06-06 23:15"
datetime_brt: "2026-06-06 18:15"
source: notion-meeting-notes
notion_page_id: 377ed3be185b80a0b61ffcf7306f43c7
notion_url: "https://app.notion.com/p/377ed3be185b80a0b61ffcf7306f43c7"
series: Avulsa
type: Incidente
language: PT
topics: [InfoSec, Consignado]
people: []
has_summary: true
has_transcript: true
transcript_words: 824
raw: _raw/reunioes/2026-06-06_incidente-de-seguranca-vazamento-de-dados-creditas/notion-306f43c7.md
raw_id: reu-2026-06-06-incidente-de-seguranca-vazamento-de-dado
---

# Incidente de Segurança - Vazamento de Dados Creditas ‣

## Resumo

### Tarefas
- [ ] Validar IPs identificados para fazer cruzamento com acessos internos
- [ ] Verificar com Zanon qual usuário acessou o endpoint e quais outros endpoints foram acessados nos últimos dias
- [ ] Atualizar a documentação sobre o incidente
- [ ] Verificar nos logs da Cloudflare se os IPs identificados acessaram outras URLs ou paths
- [ ] Reunir com Sérgio para discutir o incidente
### Progresso
- **Notificação do incidente**: Equipe da Exer reportou vazamento de dados da Creditas
- **Identificação da vulnerabilidade**: Descoberta vulnerabilidade IDOR no endpoint [api-creditas.io](http://api-creditas.io)
- **Dimensão do vazamento**: Confirmado acesso a aproximadamente 1 milhão de registros de empréstimos (loans)
- **Dados expostos**: CPF, valor do empréstimo, dados do cliente, informações de autorrefinanciamento
- **Método de extração**: Atacante usou script Python para extrair os dados após validar loan por loan
- **Gravidade da vulnerabilidade**: Endpoint retorna toda a base de dados sem necessidade de parâmetros de entrada ou validação - apenas chamando o endpoint diretamente
- **Investigação em andamento**: Victor e equipe estão validando IPs e cruzando informações
### Bloqueios
- **Extensão desconhecida**: Não se sabe a dimensão completa do que foi vazado - apenas o que está exposto, não o que o atacante de fato possui
- **Endpoints adicionais**: Incerteza sobre quais outros endpoints foram acessados pelo atacante usando o mesmo token
- **Origem do ataque**: Necessidade de identificar mais informações sobre a origem e quem realizou a extração
- **Dados já vazados**: Confirmação de que os dados já foram extraídos

## Transcrição

Oi gente, tudo bom? Opa! E aí, Aurélio? Tudo bom? E aí, Aurélio? Beleza? Tudo bom? Me atualizei com os alunos do Corrida. Ah, é. Fale-me o que você não entendeu agora.
Beleza.
Pelo amor de Deus, obrigado e obrigado a todos.
Não.
O Aurélio, você já tem contexto? O Zanon me deu um pouco de contexto aí, mas se quiser falar não precisa ser repetitivo não. Pode não existir.
Beleza? Bom, desde o começo você quer falar alguma coisa? Ok, Joshua.
Eu tô na rua, Paulo. Pode contextualizar, sim. Beleza. Bom, o pessoal da Exer mandou um e-mail pra gente, né? Eu acho que ligou pro Matheus ou pra Fá. falando que tinha alguns dados vindos da Creditas que foram vazados, né? E a gente foi buscando, né, o Zanon, o Matheus ali, a gente foi buscando.
E aí chegamos numa URL, que é a URL do api-creditas.io, né, e os paths ali do Lua. aí a gente fez alguns testes ali para tentar identificar alguma coisa e a gente conseguiu achar isso. Esse aqui é meu beer talking, então que eu usei o burp Fiz o login ali com o proxy, né, tudo mais, pra conseguir esse token E fiz uma requisição, na verdade esse aqui já tá bem à frente, nesse cara aqui mesmo
Nesse cara aqui mesmo, com o meu Brear Token e a requisição normal aqui nesse cara. E agora tomei um Forbidden porque deve ter expirado meu Token, mas... Ele traz esses dados aqui, de quantidade de... o valor ali que ele pegou do empréstimo, né, nesse caso aqui do autorrefinanciamento, o dado do cliente, o CPF, né, o documento, e aí ele traz tudo. E aqui tá paginado, né, então, tem 40...
dados de Luans de 1 milhão e 88. Então, assim que a gente identificou que o cara fez essa extração de dados aqui da Creditas.
identificar mais informações sobre a origem, de onde veio, quem fez a gente consegue encontrar alguma coisa.
De qualquer forma, se não me entendi, os dados já foram vazados.
Obrigada.
Foi, Paulo? Foi. Você conseguiu validar aqueles IPs lá pra ver se a gente poderia fazer um cross com o... os internos? É, a gente tá fazendo isso agora, o Victor e eu. Também tô atualizando lá a documentação, tá?
Eu vou inclusive para o Zanon aqui ver qual foi o usuário que acessou o endpoint Coletou esses dados ai para a gente tentar identificar quais são Quais outros endpoints ele acessou também? Não vou lembrar, mas qualquer outro endpoint que ele acessou nesses últimos dias aí, né?
Porque para a gente conseguir ter a dimensão de o que mais ele tem, que é uma coisa que a gente sabe uma parte. Aquilo que a gente está exposto, mas não o que ele de fato tem. A gente pegou um cheiro aqui do que pode ter sido também, Taurel. Você tem acesso na Cloudflare, né? Na Cloudflare, sim.
Vou te mandar aqui um link.
E ali dentro já tem os PEFs ali. Na verdade ele pegou essa informação no loans e depois eu acho que ele foi validando loan por loan para ver se realmente batia, né? Passou lá e ele usou um script de Python lá pra pegar tudo. Mas ele não usou o endpoint, o token dele pra navegar em outros endpoints, será?
É, pelo que a gente viu, eu não vi o do terceiro para baixo, você viu aí, Vitor, se ele acessou mais algumas outras coisas?
Bom, a resposta, por enquanto, é não sabemos, está orado, estamos verificando. Você está falando de internos acessando esse domínio? Não, esses IPs que a gente identificou ali, se eles acessaram algumas outras URLs, alguns outros PEFs Eu não vejo um povo que pode dar acesso a muita coisa, né?
É o mais louco desse Endpoint, eu não sei se o pessoal ali te mostrou a execução da E.D.O.R. Mas é que só de chamar o Endpoint ele já traz tipo a tabela inteira Um milhão de registros só de você bater no Endpoint Uma requesta Não tem validação nenhuma de dados de entrada, zero
Se tem alguém, pode ser sim.
eu estava tentando aqui ver se tem alguma outra coisa até para gente a reportar também mas Porque, primeiramente, quando eu e o Zanon testamos, a gente imaginou que o endpoint só retornava quando a gente passava o parâmetro CPF. E aí, beleza, a gente tava fazendo via CPF, tentando identificar como a gente tinha enumerado os outros clientes, né, mas daí tirando o parâmetro e só batendo uma chamada direta.
Aí ele retornava tudo, aí o Paulo fez um teste ali e ele retornou a base toda, só que diferencia ali a quantidade de paginação, né, mas ele traz um milhão de registros. direto, sem necessidade do CPF nem nada. Eu vou precisar sair aqui, vou entrar numa reunião com o Sérgio ali.
Tá bem, cara, beleza, Valeu.
