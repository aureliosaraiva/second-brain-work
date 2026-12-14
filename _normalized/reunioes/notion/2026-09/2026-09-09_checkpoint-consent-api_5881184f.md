---
title: Checkpoint - Consent API
date: 2026-09-09
datetime_madrid: "2026-09-09 15:00"
datetime_brt: "2026-09-09 10:00"
source: notion-meeting-notes
notion_page_id: 3d6ed3be185b8124bc4cf5515881184f
notion_url: "https://app.notion.com/p/3d6ed3be185b8124bc4cf5515881184f"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 944
raw: _raw/reunioes/2026-09-09_checkpoint-consent-api/notion-5881184f.md
raw_id: reu-2026-09-09-checkpoint-consent-api
---

# Checkpoint - Consent API

## Resumo

### Tarefas
- [ ] Revisar cláusulas de contratos B2B envolvendo Sérgio e Iligo para garantir que a estrutura jurídica suporte o ecossistema integrado
- [ ] Definir solução clara de separação entre comunicações transacionais e relacionais na Braze
- [ ] Descontinuar [Customer.io](http://Customer.io) e migrar 100% para Braze
- [ ] Mapear e categorizar campanhas no catálogo identificando claramente produto e tipo de comunicação (transacional vs relacional)
### Progresso
- **Migração de plataformas de comunicação**: Discussão sobre descontinuar [Customer.io](http://Customer.io) e consolidar operações na Braze tanto para comunicações transacionais quanto relacionais
- **Separação de canais**: Identificada necessidade de separar comunicações transacionais e relacionais por diferentes JPEs (jornadas), com configurações em locais diferentes na plataforma
- [**Customer.io**](http://Customer.io)** atual**: Ferramenta está com campanhas misturadas (relacional e transacional), dificultando organização
### Bloqueios
- **Zona cinzenta nas regras de opt-in para parceiros**: Clientes que chegam via parceiro (ex: AutoFim) mas contratam outros produtos da Creditas diretamente (ex: consignado) criam situação complexa - não está claro quando regras do parceiro devem ser desligadas e cliente pode receber comunicações de outros produtos
- **Regras de comunicação não são preto no branco**: Mesmo clientes de parceiros precisam receber comunicações sobre produtos contratados (ex: consignado), criando necessidade de ter divisão clara entre comunicações de diferentes produtos
- **Complexidade jurídica**: Nuances das regras de comunicação com clientes de parceiros vs clientes diretos precisam ser bem definidas juridicamente
- **Amarração jurídica pendente**: Pontas soltas em jurídica impedem que soluções de engenharia sejam efetivas - contratos B2B precisam ser revisados para suportar ecossistema conectado
- **Restrição além de comunicação**: Complexidade se estende para restrições de jornada, não apenas opt-in/opt-out

## Transcrição

E aí, já ficou tudo bom?
Tudo ótimo. Até aqui vai. Já estou na Espanha já.
Cara, por enquanto sim, daqui a pouco começa de novo.
Desculpa, só estou a apanhar.
Mas assim, se é transnacional ou se é relacional, a gente deveria estar saindo por um JPE diferente, teoricamente, não deveria estar sendo exatamente a mesma plataforma. Claro, a Brazy é uma delas que vai ser usada tanto para relacional quanto para relacional, mas assim, o modelo de configuração são...
locais diferentes, né? Um eu configuro por direcional, outro por transracional. Deveria já ter essa separação clara hoje, pelo menos, na plataforma. Claro, o custom AI tá uma bagunça lá mesmo, né? Porque o pessoal tá misturando campanhas de relacional com transracional, né?
Mas eu entendo que esse negócio, essa separação na Breeze deveria tá bem clara, né?
Não, voltei. Eu tinha travado aqui rapidinho. Mas, tecnicamente, o cachimaiô deveria ser descontinuado e passar a usar 100% a breezer, tanto para nacional quanto para nacional. Então, eu não sei, eu tô pensando que talvez a gente possa mirar, por exemplo, no esforço. Que assim, é complexo categorizar aquela ferramenta, mas a gente pode talvez mirar na solução qual que é essa solução na braze, como é que a gente separa isso já, de forma clara lá, né?
E aí depois a gente faz o processo de descontinuar o customer.io, né? E aí sim, recadastro tudo da maneira correta já, né? É isso que eu tô olhando, talvez não valha a pena, talvez, olhar o passado, não sei.
Inclusive o ATP, né?
Muito obrigado.
Então, eu acho que esse foi o ponto do Matéria que eu levantei sobre esse tema, que mesmo um cliente de parceiro estava recebendo uma regra de opt-in, não é uma regra preto no branco, porque assim, ele chegou pelo canal de auto. Mas assim, ele pode pegar um consignado, e esse consignado precisa receber comunicação depois. Tipo, eu ignoro todas as regras de que o cliente assine o contrato com o parceiro, porque precisa receber comunicação do consignado, aí depois eu tenho campanha de relacionamento para tentar trazer esse cliente novamente, aí a partir desse cliente eu posso voltar para a home, por exemplo, eu não estou mexendo em alto, mas é assim.
Só que os outros produtos da Creditas, eu acabo tendo que ter relacionamento novamente com o cliente, porque esse cliente veio pela via do site, né? Só pra trazer aqui que não é uma regra tão preta no branco e isso precisa estar muito bem desenhado, né?
Inclusive as comunicações tem que estar claras. Isso é uma comunicação de autoact, isso é uma comunicação de autofim, sabe? Porque a gente precisa ter essa divisão clara, né?
Mas isso tem que ser levado em consideração, porque no catálogo que tem que ser feito ali, transnacional ou assim, é que isso influencia no mapeamento também, sabe? Porque se eu tenho que mapear relacional e transnacional, eu ainda tenho que classificar exatamente qual é o produto exato na campanha, porque eu preciso ter claro essa divisão de fluxo.
Então, mas mais ou menos, mais ou menos, aí que tem uma zona cinzenta, sabe? Porque assim, a pessoa entrou pro alto fim, tá, veio o parceiro. Teoricamente, eu não posso comunicar outros produtos, vender outros produtos naquele cliente, tá? Só que aí o cliente, ele veio via...
consignada. Ou ele entrou no site do Acreditas, ou ele entrou via CTPS, tá, contratou um consignado. Agora ele é cliente do Acredita porque ele entrou por conta própria. A partir desse momento eu deveria poder vender a AutoHovem pra ele. Sabe, esse que é o ponto, a gente tem umas outras dizendas aqui, entendeu? Saúde!
Então, é isso que eu estou dizendo, só que chega um determinado ponto que, a partir do momento que o cliente contrata um outro produto da Creditas por conta própria, independente do parceiro, eu deveria desligar a regra do parceiro. A regra de não comunicar os outros produtos, porque poderia comunicar home, aqui, poderia comunicar home, enfim, porque a pessoa contratou um consignado.
Sabe, eu posso não comunicar alto, porque a REC tá no parceiro, mas a partir do momento que ele contratou o consignado, ele é um cliente que acredita, acho que comum que eu deveria poder comunicar alto com os parceiros. Por isso que é complexo esse aqui e tem que ser bem amarrado.
Não é tão simples. Tem uma zona cinzenta aqui, né, e até jurídica, né, pra entender a nuance.
Parece que a Jéssica tá aqui.
É, complica, porque aí a gente tá falando de ir além de comunicação, né, que aí é restrição de jornada.
Por enquanto, mas a gente tem o caminho, o caminho é amarrar as pontas aí, né?
Em autoact, e isso não tem opt-in, nem opt-out do passeio.
Eu acho que vale até outro trabalho paralelo aí, Jota, que talvez eu tenha que envolver o Sérgio e o Iligo aí também, porque eu acho que a gente tem que revisar as cláusulas de B2B aí, todas, para garantir que a gente não fique amarrado aí, porque a gente quer fazer o ecossistema inteiro aqui, uma coisa conectada com a outra.
E se novos contratos de B2B estão sendo assinados, se revisar essas clausas estão gerando esse tipo de dúvida, não está claro, talvez tenha que haver uma discussão um pouco mais ampla aí de como é que a gente se estrutura juridicamente. Porque não adianta a gente aqui em engenharia pensar na solução, sabe?
E a gente tem um monte de ponta solta em jurídica que não serve de nada em engenharia aqui, se jurídica não está amarrada.
