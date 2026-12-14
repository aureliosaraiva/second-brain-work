Here is the result of "fetch" for the Page with URL https://app.notion.com/p/430ed3be185b81d3b895e7c601f1f96a as of 2026-12-08T18:57:46.007Z:
<page url="https://app.notion.com/p/430ed3be185b81d3b895e7c601f1f96a" icon="icons/calendar_gray">
<ancestor-path>
<parent-data-source url="collection://408ed3be-185b-81b6-8363-000b17cb8841" name="Minhas reuniões"/>
<ancestor-2-database url="https://app.notion.com/p/408ed3be185b818ba356d48fd26111e0" title="Minhas reuniões"/>
</ancestor-path>
<properties>
{"Attendees":["user://bf1347d6-aee0-4248-bec6-8ed66d51573c"],"Nome da reunião":"Comitê Engineering Leadership <b><date start=\"2026-12-08\" start-time=\"19:00\" time-zone=\"Europe/Madrid\" /></b>","date:Date:end":"2026-12-08T18:55:00.000Z","date:Date:is_datetime":1,"date:Date:start":"2026-12-08T18:00:00.000Z","url":"https://app.notion.com/p/430ed3be185b81d3b895e7c601f1f96a"}
</properties>
<iconMetadata>{"type":"icon","icon":{"name":"calendar","color":"gray"}}</iconMetadata>
<content>
<meeting-notes attendees="user://bf1347d6-aee0-4248-bec6-8ed66d51573c" view-url="https://app.notion.com/p/430ed3be185b81d3b895e7c601f1f96a">
Comitê Engineering Leadership <b><date start="2026-12-08" start-time="19:00" time-zone="Europe/Madrid" /></b>

<meeting-notes-section-summary>
### Tarefas

- [ ] Realizar análise inicial sobre armazenamento de dados de cartão de crédito em seguros: quais dados são armazenados, por quanto tempo, onde ficam, e explorar se é possível evitar a necessidade de ser PCI compliant — trazer resultado na próxima semana [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b800b8844e049cfd38659][^https://app.notion.com/p/430ed3be185b81d3b895e7c601f1f96a#430ed3be185b808fa860d72ec8373e0e]
- [ ] Matheus: montar o time de trabalho para inventário pós-quantum em dezembro, definindo quais pessoas são necessárias (internas ou externas) [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b807bbfe7fef3725c10c8][^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b80a7bd44e40983e32886]
- [ ] Matheus: completar inventário de sistemas internos e dependências de fornecedores para pós-quantum até fim de janeiro [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b80e2becaf9e370e6c5c9][^https://app.notion.com/p/430ed3be185b81d3b895e7c601f1f96a#430ed3be185b807bbfe7fef3725c10c8]
- [ ] Cada liderança de engenharia indicar representantes/pontos focais para a frente de pós-quantum [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b80dea0b3ffd37c783df0]
- [ ] Entregar primeira versão do motor de antifraude no desembolso (sexta-feira), com regras básicas definidas junto ao time de InfoSec e antifraude [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b80f88e89f11cdc343d16][^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b80e0b0aacfde961cc734]
- [ ] Compartilhar no canal do incidente a proposta de flexibilização do represamento para consignado, assumindo a entrega do motor de antifraude [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b80989671e8b87b92e961]
- [ ] Nalu: socializar números de telefone da escala de sobreaviso de InfoSec com os times [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b8083a9ddcec6d8d47880]
- [ ] Restringir acesso à página do Confluence com escala e telefones do sobreaviso [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b8025aa7cc25d96562548]
- [ ] Validar por que dinheiro ficou dormindo na SCD no caixa (ocorrido ontem) [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b80b48123d558fb62e9f9]

---

### Progresso

<b>Cartão de crédito / Seguros (PCI Compliance)</b>

- Único ponto de armazenamento de dados de cartão identificado hoje é no fluxo de seguros (Minuto Seguros) [^https://app.notion.com/p/430ed3be185b81d3b895e7c601f1f96a#430ed3be185b809abd1afce5d9d16bc2]
- Histórico: dados eram armazenados abertamente (incluindo CVV) desde a fundação da Minuto até \~2024/2025; foram purgados e migrados para um vault criptografado separado do banco de dados [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b80bbbe29eea566c5bda2][^https://app.notion.com/p/430ed3be185b81d3b895e7c601f1f96a#430ed3be185b80bcaa39ef09280b5603]
- Hoje: dados de cartão (sem CVV) ficam armazenados por mais de um ano para uso em renovações; a Creditas não processa pagamentos — repassa os dados à seguradora [^https://app.notion.com/p/430ed3be185b81d3b895e7c601f1f96a#430ed3be185b80cbbee8c14a5e7fd369][^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b8036be24eb98c399b1cd]
- Cartão de benefícios e cartão de crédito Creditas não armazenam dados abertos — sem problema nesses produtos [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b80eab88cc34410ea4375]
- Fluxo de cobrança (pagamento de empréstimo com cartão) ainda em estudo, mas nesse caso a Creditas contrataria um fornecedor especializado sem armazenar dados internamente [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b80fe852dc048f2912b7c]

<b>Pós-quantum</b>

- Hipótese: Anthropic e OpenAI conseguiram, por caminhos independentes, quebrar algum tipo de criptografia de curva elíptica usada na internet; risco de que modelos open source repliquem isso em \~6 meses [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b800ba07ae49631319dc3][^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b807293a7ce510bfebc50]
- Big Techs estão adiantando planos de migração para o 1º semestre de 2027 [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b80ea8b24d5dc079d6d31]
- Cloudflare (borda): já usa cifra híbrida pós-quântica para handshakes TLS; certificados pós-quantum em cadeia pública ainda não existem [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b80fcba00deb91e8c451c][^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b8061b06bd69cbf76c00c]
- AWS: ainda não disponibilizou criptografia pós-quântica, mas tem programa previsto para Q1 [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b8049af6be4653c86383d]
- Fragilidades principais estão no ambiente interno (AWS) e nas aplicações — não na criptografia simétrica [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b80b7bd9af95d368b09fb][^https://app.notion.com/p/430ed3be185b81d3b895e7c601f1f96a#430ed3be185b8093921cdb5c90392c5c]
- Comunicação HTTPS entre serviços internos e com fornecedores (ex: Serasa/Crivo) também precisa ser endereçada [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b8034a5a5c816ea40676c][^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b80849cb6ee1bdc6707c8]
- Criptografia em repouso de disco e máquinas não é afetada pelo risco pós-quantum [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b809189aef5a597ca57c9]

<b>Escala de engenharia fora do horário</b>

- Documento com as regras de escala foi compartilhado no canal; alinhado com Luana (People) [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b80b1bd88dc487bbaf76d]
- Jeff está compilando lista de contatos (nomes e telefones) para N1 acionar conforme o tipo de incidente [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b8024bf8fcf3a4ea562eb]
- Escalation é por área/contexto (não um único príncipe geral): diferentes lideranças cobrem diferentes domínios [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b805dbcb3f3582013b27b]
- N1 terá escala formal para sábados e domingos a partir de janeiro [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b809cbc2bfd37f578910b]
- Atendimento fora de horário cobre apenas P0, P1 e P2 — P3 é atendido em horário comercial [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b80ca86b0e0a03c912369][^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b80dc961fee0fd69c30b6]
- Previsão de aumento de incidentes fora de horário à medida que sistemas agentic escalam em vendas, cobrança e back-office [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b80f991dfe9db91cdfeae][^https://app.notion.com/p/430ed3be185b81d3b895e7c601f1f96a#430ed3be185b80f991dfe9db91cdfeae]

<b>Incidente de desembolso / represamento</b>

- Processo de represamento em lotes de 2h está funcionando; \~900 pagamentos/dia retidos, totalizando \~R\$ 4,5M por fechamento [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b803fa966ebfcd4e9c2c1][^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b807794bec40c63e1b99b]
- Processo começou a rodar de forma mais automatizada hoje (desde \~7h da manhã), com sincronização com tesouraria (time da Erika) [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b80a7acecc44be16a4fde]
- Edu (sobrecarregado) foi apoiado por Manu (cedido por Thiago) durante o fim de semana para automatizar o processo [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b801081d3ef2b1f3e1be7][^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b80d7bab0fc7052d9c097]
- Novas validações de segurança no desembolso foram adicionadas e não haverá rollback [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b800eac1bfbce6cca3cfe]
- Atacante ainda ativo (vai e volta); alertas de tentativas no Dexter observados durante a reunião [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b80168b7ce1914934e109]
- Impacto no negócio: fila de CX chegou a 1.000 pessoas ontem (hoje \~300); consignado tem dobro de cancelamentos por demora no desembolso [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b803bb8f5e93341ee8244][^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b8093b845f507808188b1]
- Home equity: janela de 2h é irrelevante para o cliente (jornada mais lenta) [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b80b3ad02dc6f1f807340]
- Antecipação salarial: manter represamento de 2h por ora (arquitetura Dexter mais legada e maior risco) [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b8067b46ac9f95b418dd9][^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b80af9a2ae11500f7f1cb]
- Consignado (novo): avaliar redução para 1h após entrega do motor de antifraude [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b804ab6eac15613b438ff]

<b>InfoSec — sobreaviso 24x7</b>

- Escala de plantão InfoSec já está ativa para dezembro, com uma pessoa por dia acionável [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b80f3a52bd0dada93cbf6]
- Escala está publicada no Confluence; pendente restringir acesso à página [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b806aab03ec640fe0fc26][^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b8025aa7cc25d96562548]

<b>Memória transversal (tema rápido para reunião amanhã com Sérgio)</b>

- Reunião amanhã com Sérgio: foco nos conceitos básicos (o que é memória transversal, como é compartilhada entre agentes, o que está sendo armazenado de histórico) — detalhes técnicos e demonstração ficam para outra oportunidade [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b803d858ac771e8ea7ae5][^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b809881b8fb6730e1262a]

---

### Bloqueios

- <b>PCI Compliance:</b> Decisão sobre o caminho a seguir (evitar armazenamento vs. buscar certificação de escopo) ainda não foi tomada; análise inicial pendente para a próxima semana [^https://app.notion.com/p/430ed3be185b81d3b895e7c601f1f96a#430ed3be185b806faaeadc438c2772db][^https://app.notion.com/p/430ed3be185b81d3b895e7c601f1f96a#430ed3be185b808fa860d72ec8373e0e]
- <b>Pós-quantum:</b> Algumas funcionalidades dependem de vendors (Cloudflare e AWS) que só estarão disponíveis no Q1; certificados pós-quantum em cadeia pública ainda inexistem [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b8049af6be4653c86383d][^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b8094ab71c0a5b0a826cf]
- <b>Desembolso:</b> Sincronização dos lotes com liberação de caixa pela tesouraria ainda é o ponto mais desafiador do processo; houve dinheiro "dormindo" na SCD que precisa ser investigado [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b80b48123d558fb62e9f9]
- <b>Motor de antifraude:</b> Flexibilização do represamento para consignado está condicionada à entrega do motor na sexta e alinhamento com outras áreas [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b809e94aad1e6eada79f4][^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b80d899cceae8c5d8f26d]
- <b>Escopo de seguradoras:</b> Questão em aberto se seguradoras sem integração por API (das 16 ativas) deveriam ser mantidas, dado o risco de exposição de dados de cartão [^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b8058a74ef1a420958e99][^https://app.notion.com/p/430ed3be185b80dbbcd5e16abe87a2e8#430ed3be185b8052ae0dccd2c7d89da1]
</meeting-notes-section-summary>
<meeting-notes-section-notes>
<p />
</meeting-notes-section-notes>
<meeting-notes-section-transcript>
<line speaker="A">
Estou sabendo que 4 vezes por semana a gente tem mais do que tudo no trabalho, né?
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="A">
Se não me empate, você sofreu um acidente de trabalho.
</line>

<line speaker="B">
Obrigada.
</line>

<line speaker="A">
Sim.
</line>

<line speaker="B">
Valeu!
</line>

<line speaker="A">
Então eu vou falar pra ele que eu sou furbulinho, ó.
</line>

<line speaker="C">
Ricardo, você escuta a gente?
</line>

<line speaker="B">
Estou escutando, sim.
</line>

<line speaker="B">
Sim, sim.
</line>

<line speaker="C">
Jefferson, fala aí se você...
</line>

<line speaker="D">
Tá ouvindo, Ricardo?
</line>

<line speaker="B">
Sim, mais ou menos.
</line>

<line speaker="D">
Mais um minuto.
</line>

<line speaker="E">
E agora?
</line>

<line speaker="D">
Deve melhorar.
</line>

<line speaker="B">
Sim, está bom, está bom.
</line>

<line speaker="B">
Eu acho que agora pode escutar bem.
</line>

<line speaker="B">
E aí, como estão? Tudo bem?
</line>

<line speaker="F">
Eu descobri que é bem difícil estar fora de pessoa.
</line>

<line speaker="D">
Ok.
</line>

<line speaker="B">
Particularmente para mim com o meu português.
</line>

<line speaker="A">
Bem... É muito difícil.
</line>

<line speaker="A">
Tchau.
</line>

<line speaker="B">
Tudo bem, tudo bem.
</line>

<line speaker="B">
Boa!
</line>

<line speaker="B">
Vamos abrir a agenda.
</line>

<line speaker="A">
Eu não coloquei nada na pauta, mas eu podia trazer duas atualizações rápidas?
</line>

<line speaker="F">
Sim, sim.
</line>

<line speaker="F">
Sim, na pauta só temos um tema que eu incluí, que era esse plano de trabalho pós-quantum, que agora falamos um pouco sobre isso.
</line>

<line speaker="A">
Aproveitar a potência.
</line>

<line speaker="F">
Eu gostaria também de falar, porque eu fiquei um pouco preocupado depois da conversa que tivemos na reunião de componentes com o tema dos dados de cartão de crédito. É...
</line>

<line speaker="E">
Também.
</line>

<line speaker="F">
Somos soluções, PCI Compra.
</line>

<line speaker="E">
Sobrou. Boa noite.
</line>

<line speaker="C">
Obrigado.
</line>

<line speaker="C">
Obrigado por assistir.
</line>

<line speaker="D">
É?
</line>

<line speaker="C">
O quê?
</line>

<line speaker="C">
Não, não do nosso cartão, tá?
</line>

<line speaker="A">
O nosso cartão ele tá super protegidinho. Quer dizer, vocês que dizem, eu acho que ele tá, né?
</line>

<line speaker="A">
É... porque a gente acredita, sem teoria, nem acessa os dados do cartão, mas...
</line>

<line speaker="A">
Aí o Aurélio e o Márcio podem falar de fluxo de seguros aí.
</line>

<line speaker="C">
A questão é que existe fluxo de contratação de seguros que a pessoa manda os dados do cartão Via chat, né? Cliente, né? Para que o consultor, o nosso processo, coloque na nossa computadora. É.
</line>

<line speaker="G">
A gente precisa verificar isso, porque acho que não é diretamente, pelo que eu me lembro, Tipo, é um link que é enviado em um formulário de seguro, mas assim, uma coisa que sempre me incomodou foi isso de enviar links.
</line>

<line speaker="G">
Porque a validação desse link, como é que acontece?
</line>

<line speaker="G">
E assim...
</line>

<line speaker="F">
Não sei, ó.
</line>

<line speaker="C">
Mas as pessoas mandam, sabe? É isso que eu posso dizer. A pessoa manda...
</line>

<line speaker="A">
Obrigada.
</line>

<line speaker="F">
O tema principal, talvez podemos começar com esse ponto.
</line>

<line speaker="F">
Então temos esse ponto do cartão de crédito dos clientes, o plano de pós-quantum. Você, Nalu, comentou algum outro tema, não?
</line>

<line speaker="A">
Não, é muito rápido, era só para trazer um update aqui de como é que fechou a questão da escala e também da questão dos fornecedores externos.
</line>

<line speaker="B">
Ok, ok.
</line>

<line speaker="B">
Então, temos esses quatro pontos. Algum outro ponto a mais?
</line>

<line speaker="F">
Vamos com cartão de grito.
</line>

<line speaker="F">
Não, eu acho que o tema é o armazenamento...
</line>

<line speaker="F">
armazenamento, armazenamento de cartão de crédito que uma empresa como Creditas tem que ser PCI compliant.
</line>

<line speaker="G">
Obrigado.
</line>

<line speaker="F">
Eu não sei como estamos a nível operacional e a nível legal, né? Mas começando a nível operacional, quem teve um avisado sobre isso?
</line>

<line speaker="G">
E aí E aí Isso.
</line>

<line speaker="G">
Quer falar?
</line>

<line speaker="A">
Não, eu só ia falar. Eu não sei se a gente quer ser PCI compliance.
</line>

<line speaker="A">
Acho que essa é uma dúvida.
</line>

<line speaker="A">
Eu acho que tá tudo bem não sermos PCR compliance desde que a gente não armazene dados dos cartões internamente. Então, por exemplo, O cartão de benefícios e o cartão de crédito acreditas, ela não tem acesso e ela não armazena os dados abertos do cartão.
</line>

<line speaker="B">
Perfeito.
</line>

<line speaker="A">
Então, acho que funciona.
</line>

<line speaker="A">
Acho que o grande ponto aqui é, no fluxo de seguros, o cliente informa um cartão de crédito para debitar o seguro nesse cartão dele.
</line>

<line speaker="A">
E aí esse número do cartão, trafego aberto, Por alguns lugares.
</line>

<line speaker="A">
Eu não sei se a gente precisaria ser PCI Compliance ou se a gente só deveria fazer uma adequação sistêmica para a gente não trafegar os dados abertos desse cartão.
</line>

<line speaker="G">
Deixa eu passar um histórico, porque você tem uma até comigo há uns dois anos já. A gente tinha isso e a gente detectou que existiam esses dados no histórico de conversas dentro do OGM, etc.
</line>

<line speaker="G">
E assim, eu até comentei lá que uma das primeiras coisas que eu priorizei lá com o time foi deletar coisas antigas, porque a gente tinha...
</line>

<line speaker="G">
Desde a fundação da Minuto até 2024, 2025 mais ou menos, quando a gente melhorou isso É dados abertos no banco de dados de cartão de crédito com um código de verificação.
</line>

<line speaker="G">
Com CVB ainda?
</line>

<line speaker="A">
Com CVB.
</line>

<line speaker="G">
E aí o que a gente fez? A mitigação que foi possível naquele momento. Primeiro, a gente apagou todos os dados anteriores a um determinado período que não estavam... passíveis de serem usados para renovação. E esse é o ponto que exigia o armazenamento do cartão de crédito.
</line>

<line speaker="G">
E, hum...
</line>

<line speaker="G">
E o que acontece? A gente não processa o cartão de crédito. A gente informa esse cartão de crédito para a seguradora e a seguradora processa os pagamentos.
</line>

<line speaker="G">
Só que para o fluxo de renovação, que é iniciado pela gente A gente precisava informar esse cartão de crédito de novo ou...
</line>

<line speaker="G">
pedir de novo para o cliente. Então, o que a Minuto fez e a gente acabou levando adiante foi armazenar esses dados do cartão de crédito. O que a gente fez com esses dados que a gente não deletou A gente criou um vault com criptografia, separou isso do banco. Então, no banco de dados existem as referências, mas você não acessa mais o dado do cartão.
</line>

<line speaker="G">
Foi o Jonathas, inclusive, pessoa que implementou. Sim, pode ver no começo que ele entrou.
</line>

<line speaker="G">
Foi uma das primeiras coisas que eu coloquei ali pra resolver lá.
</line>

<line speaker="G">
Então é essa situação. A gente tem ainda dados de cartão criptografados separados do banco de dados a minuto, que e são usados no momento da renovação e quem processa o pagamento É a seguradora, então a gente não tem tanta necessidade de ser PCI compliant porque Teoricamente a gente não processa pagamentos, mas a gente fica como intermediário desses dados, o que é um problema. É.
</line>

<line speaker="F">
Não, mas eu entendo.
</line>

<line speaker="F">
A gente pode armazenar ou não armazenar os dados de cartazes.
</line>

<line speaker="G">
Sim.
</line>

<line speaker="F">
e todos os clientes.
</line>

<line speaker="A">
Obrigado.
</line>

<line speaker="F">
Se alguém armazena, não temos problema.
</line>

<line speaker="F">
Eu, que na Lufa, no caso do cartão de crédito, cartão de benefícios, não há gente que está armazenando esses dados, não tem problema.
</line>

<line speaker="G">
E aí, Sérgio?
</line>

<line speaker="F">
Mas a gente armazena, então, é isso que temos que ser, que se há e com plaga, não é?
</line>

<line speaker="G">
É porque assim, pra gente ser PCI compliant aí, a gente teria que usar os tokens e ter só os tokens desses cartões armazenados.
</line>

<line speaker="H">
Na verdade, se a gente armazena, transmite ou processa dados de titulares de cartão, A gente se enquadra como...
</line>

<line speaker="A">
Tem que ser para o CED. É, só o fato de a bacina já... É.
</line>

<line speaker="F">
Claro, se armazenamos como hoje de fato estamos fazendo, estamos armazenando dados de cartão de crédito de clientes.
</line>

<line speaker="C">
Obrigado.
</line>

<line speaker="F">
armazenamos Eu entendo, vocês me corrigem, eu entendo que temos que ser pisciais e com planos.
</line>

<line speaker="G">
Mas o que eu queria dizer é que como requisito técnico do PCI Compliance seria a gente não armazenar a Erol e usar só os tokens.
</line>

<line speaker="F">
Uma coisa é processar o pagamento e outra coisa é armazenar os dados.
</line>

<line speaker="G">
Só que não é a gente que processa os pagamentos, então isso é dificuldade técnica.
</line>

<line speaker="F">
Aqui estamos falando de armazenar os dados.
</line>

<line speaker="C">
E a gente tem que expor hoje os dados do cartão numa interface de back office aberta para o consultor.
</line>

<line speaker="C">
Porque ele precisa pegar essa informação e replicar para o site da seguradora.
</line>

<line speaker="C">
Então assim, alguns a gente manda de API, mas outros o processo final da etapa é copiar essa informação.
</line>

<line speaker="C">
Pro site da seguradora pra...
</line>

<line speaker="A">
Mas a gente não tem comunicação por API com a seguradora?
</line>

<line speaker="H">
Nem todas e nem tudo. Um operador vai... Uma pessoa... Equipo, tá.
</line>

<line speaker="C">
O ponto é que, pelo que eu sei, tá? A gente pode dar uma olhada agora depois com o Jonathan, mas a gente não pega o CVV, tá? Pra seguradora não...
</line>

<line speaker="I">
É isso.
</line>

<line speaker="C">
A gente não precisa do CVV pra seguradora, tá? Só o número e as datas de vencimento é o suficiente lá, né? Só que, assim, o histórico, Mas hoje a gente não precisa mais de CVV. Então só para a gente reduzir um pouco só o impacto.
</line>

<line speaker="I">
Acho que tem uma discussão importante aí se a gente deveria ou não ser psico-pac, tem que repensar isso um todo. Não sei opinar profundamente aqui. Mas no mínimo a gente deveria expurgar dados antigos. Isso a gente já experimentou. Tá.
</line>

<line speaker="G">
E o que a gente armazena temporariamente tem criptografia. É um dos pontos, inclusive, quando a gente estava falando de pós-quantum, etc., foi uma das coisas que eu levantei lá, que a gente teria que...
</line>

<line speaker="I">
Mas deve ser que tudo é simétrico.
</line>

<line speaker="G">
É simétrico. É verdade.
</line>

<line speaker="C">
Só que mesmo assim, a gente armazena dados do cartão por mais de um ano no pressor. Por quê? Porque a gente armazena esse dado para a próxima renovação daqui a um ano.
</line>

<line speaker="G">
Então, esse é o meu ponto. Eu acho que a gente não deveria armazenar.
</line>

<line speaker="C">
Ou a gente não armazena, Primeiramente, pede devolvimento para o cliente.
</line>

<line speaker="G">
E a gente armazena por uma questão de conveniência e alinhamento com o negócio ali.
</line>

<line speaker="G">
Eu acho que é uma coisa que a gente deveria verificar.
</line>

<line speaker="B">
Basta!
</line>

<line speaker="C">
Eu pensei que você ia repensar.
</line>

<line speaker="G">
Eu acho que a gente não precisaria...
</line>

<line speaker="F">
Mais que um trader, não?
</line>

<line speaker="F">
Que um trader blá, porque a gente pode querer armazenar esses dados para fazer uso deles em qualquer momento, não? Eu que falávamos na conversa prévia, quando falámos de persons como componente...
</line>

<line speaker="F">
Temos um apartado que é meios de pagamento, e um desses meios de pagamento é o cartão de crédito.
</line>

<line speaker="F">
Claro, desde o ponto de vista do negócio, e idealmente queríamos armazenar, porque um meio de pagamento mais que gostaríamos de ter.
</line>

<line speaker="I">
Sim.
</line>

<line speaker="G">
Podemos?
</line>

<line speaker="H">
E a certificação dá muitos benefícios, né?
</line>

<line speaker="B">
Mas...
</line>

<line speaker="H">
De qualquer maneira...
</line>

<line speaker="H">
A certificação é benéfica para...
</line>

<line speaker="H">
Para a companhia, para a IPO, para nos resguardar de qualquer multa, enfim, né? E também porque a gente vai correr atrás de muito controle de segurança que talvez a gente hoje não tenha.
</line>

<line speaker="I">
Mas assim, a média da minuta, se a PCE é compliance, eu acho que a gente está falando de bastante distância. Stay here.
</line>

<line speaker="A">
Bastante, eu sei.
</line>

<line speaker="A">
Eu queria sugerir uma alternativa. Mas a gente pode certificar um escopo.
</line>

<line speaker="A">
Mas eu acho que a gente está escolhendo o escopo mais difícil. Sim, sim. Pra certificar.
</line>

<line speaker="H">
Por exemplo, o produto cartão de crédito pode ser para o Second Blind.
</line>

<line speaker="I">
Que não precisa, né? Foi desenhado para não precisar ser. Exato.
</line>

<line speaker="A">
Mas seria uma alternativa, eu não sei, só para a gente brainstorm, né?
</line>

<line speaker="A">
A gente não poderia ter um fornecedor contratado e uma tela lá no fluxo de insurance que a pessoa cadastra ali o cartão dela Mas que a gente tem um fornecedor, que é um fornecedor PCI, etc., que faz o armazenamento e o processamento desse pagamento. O processo não é um pagamento não, porque é a seguradora.
</line>

<line speaker="G">
Esse é o ponto. É verdade.
</line>

<line speaker="C">
O que eu ia sugerir...
</line>

<line speaker="F">
O tema, se esse é o único caso, se esse é o único caso em que temos esses dados do cliente.
</line>

<line speaker="G">
Em seguros...
</line>

<line speaker="F">
Temos certeza disso.
</line>

<line speaker="B">
Não, não.
</line>

<line speaker="C">
É somente para replicar.
</line>

<line speaker="B">
Tem que acreditar com tudo.
</line>

<line speaker="C">
Acredito, como todo, tá?
</line>

<line speaker="C">
A gente não usa cartão hoje pra mais nada, não acredito.
</line>

<line speaker="A">
Mas tem um fluxo que o pessoal ali de cobrança tá estudando.
</line>

<line speaker="A">
O que eu acho um pouco loucura...
</line>

<line speaker="A">
que é pagamento Do empréstimo, de uma dívida, fazer parte da negociação é a pessoa pagar com cartão de crédito.
</line>

<line speaker="A">
Eu acho muito difícil.
</line>

<line speaker="C">
Beleza, mas aí eu posso usar um meio de pagamento que na verdade a gente não vai ser o que sair, a gente só vai contratar um meio de pagamento.
</line>

<line speaker="A">
Isso, o que eu acho só que eu precisaria dar um check é porque assim, isso é uma questão de duas empresas, essa funcionalidade. Eu recupero com uma empresa que ela é especialista nisso, fazer cobrança em cartão.
</line>

<line speaker="A">
Eu só preciso garantir que realmente a gente não teria nenhum armazenamento desse cartão aqui.
</line>

<line speaker="A">
Apesar de achar que inclusive a pessoa paga o empréstimo dela com cartão de crédito.
</line>

<line speaker="F">
Então, por fechar este ponto e continuar, Podemos dizer que no dia de hoje o único ponto onde temos armazenamento de dados de cartão de crédito é em seguros.
</line>

<line speaker="H">
É, eu acho que vai a outra discussão mesmo. É, também acho.
</line>

<line speaker="A">
Tchau.
</line>

<line speaker="F">
Então, vamos focar nesse caso Vamos analisar se temos algum jeito de gerenciar essa necessidade do cartão de crédito sem ter que ser PCI compliant.
</line>

<line speaker="F">
Não sei exatamente qual é o caminho, mas vamos explorar esse caminho que seria o mais fácil.
</line>

<line speaker="F">
É...
</line>

<line speaker="F">
Se de repente não pode ser, então temos que ver. Entendo que esse seria o melhor cenário.
</line>

<line speaker="F">
Quem pode tomar a responsabilidade disso, de fazer esse análise?
</line>

<line speaker="G">
Eu sei que eu vou...
</line>

<line speaker="G">
Eu acho que eu me escutei...
</line>

<line speaker="G">
E é uma coisa que eu já tinha preocupação há um bom tempo.
</line>

<line speaker="F">
Perfeito, então, traemos na próxima semana, no próximo comitê, um primeiro análise, não tem que ser definitivo, mas um primeiro entendimento de que dados são, como estamos armazenando hoje, por quanto tempo, onde ficam, etc.
</line>

<line speaker="G">
Obrigado.
</line>

<line speaker="F">
que qual seria... O que está claro é que hoje não estamos fazendo bem. Isso está claro também.
</line>

<line speaker="F">
Está claro que hoje não estamos fazendo bem, está claro que se podemos evitar ser PCI compliant, melhor.
</line>

<line speaker="F">
Entre esses dois extremos, vamos analisar se encontramos um caminho que possa funcionar.
</line>

<line speaker="F">
Não sabe funcionar.
</line>

<line speaker="I">
Vamos ver como outras corretoras de seguros resolvem isso.
</line>

<line speaker="I">
Sim. Imagino que o problema não deve ser só porque acredita, sabe?
</line>

<line speaker="G">
É que a gente não tem muitas corretoras online, né? Acho que o Abinuto era a pioneira e a maior, né? A gente tem que achar um...
</line>

<line speaker="G">
identificar alguns bons benchmarks que a gente poderia talvez abordar.
</line>

<line speaker="C">
Quando você contrata uma corretora de barro, você passa o cartão para a corretora de barro e ela repita de mesma forma que você acha que está junto.
</line>

<line speaker="I">
Sim, não, é justamente, estou pensando, se não tem algum benchmark que a gente poderia...
</line>

<line speaker="A">
Uma outra hipótese, eu não sei hoje o volume, né? Eu lembro que eram o que, umas 18 seguradoras?
</line>

<line speaker="G">
16 agora.
</line>

<line speaker="A">
16? Eu sempre achei um número muito alto esse volume de seguradoras.
</line>

<line speaker="A">
Talvez valha se, tipo, não sei, se na nossa análise.
</line>

<line speaker="A">
A maior parte ou as maiores trabalharem com API, seria o caso da gente questionar se a gente deveria manter as outras seguradoras?
</line>

<line speaker="A">
A gente não tem um fluxo seguro para trabalhar com eles.
</line>

<line speaker="A">
Não sei.
</line>

<line speaker="C">
A decisão de estratégia.
</line>

<line speaker="F">
E aí E aí E aí O problema é, se no momento que pedimos esses dados ao cliente, diretamente a gente pede esses dados ao cliente, já temos o problema na casa.
</line>

<line speaker="A">
É, impacta na decisão, na estratégia de negócio também.
</line>

<line speaker="G">
Eu acho que a cauda longa, os menores, a gente até...
</line>

<line speaker="G">
Na nova arquitetura a gente despilharizou e tirou acho duas, se não me engano.
</line>

<line speaker="G">
Mas eu acho que tem algumas dessas atendem a...
</line>

<line speaker="G">
Segmentos específicos. São nichos.
</line>

<line speaker="G">
São importantes naqueles nichos que a gente atende.
</line>

<line speaker="H">
Que não é processo, é transação, tá?
</line>

<line speaker="H">
É processo de dados de titular de cartão. Então a gente tem que estar totalmente isento do fluxo.
</line>

<line speaker="H">
Tecnologicamente não pode passar nada aqui.
</line>

<line speaker="G">
É então, por isso que é o meu questionamento, que para ser PCI compliant, eu acho que a gente nem deveria armazenar.
</line>

<line speaker="G">
Eu não estou atualizado com os processos do PCI, tá? Mas eu acho que a... É... É...
</line>

<line speaker="G">
É.
</line>

<line speaker="G">
Sim, sim, sim.
</line>

<line speaker="C">
Eu ia sugerir para a gente aproposar esse tema e trazer no próximo. A gente não vai discutir nada, não vai chegar em uma decisão aqui.
</line>

<line speaker="F">
Sim, por isso.
</line>

<line speaker="F">
Vamos analisar aqui.
</line>

<line speaker="F">
Vamos fazer esse primeiro análise, mas comentamos na próxima semana.
</line>

<line speaker="F">
Ok, sobre o plano de trabalho pós-quantum, que, de novo, para ficar todos a paz, não? Tudo...
</line>

<line speaker="F">
Tudo tem muita incerteza, não sabemos exatamente o que aconteceu, etc. Mas eu acho que as hipóteses hoje são... que Anthropic e OpenAI por caminhos paralelos conseguiram resolver com força brota de modelos de IA algum tipo de encriptação que está na base da internet.
</line>

<line speaker="F">
Não sabemos exatamente qual, pareceria ser algum tipo de curva elíptica, etc.
</line>

<line speaker="F">
Então, isso potencialmente é um risco, sem saber se é P256 ou P256, potencialmente é um risco.
</line>

<line speaker="F">
Mas a dia de hoje está só, aparentemente, nas mãos de Anthropic e OpenAI, um grupo muito reduzido.
</line>

<line speaker="F">
Mas a segunda hipótese é...
</line>

<line speaker="F">
que os modelos open source Vão atrás dos modelos da fronteira de Anthropique e OpenAI, uns seis meses atrás.
</line>

<line speaker="F">
Então, poderia ser que dentro de seis meses...
</line>

<line speaker="F">
E...
</line>

<line speaker="F">
com modelos open source fosse possível atingiram o mesmo que eles conseguiram no mês passado.
</line>

<line speaker="F">
Com o que o risco disso acontecer dentro de seis meses está aí.
</line>

<line speaker="F">
Por tanto, o que estou vendo é que a maioria das companhias do mundo Big Tech...
</line>

<line speaker="F">
O que é um feito?
</line>

<line speaker="F">
Foi adiantar os planos de migração pós-quantum, que na maioria dos casos eram planos para vários anos, 2027, 2028, inclusive 2029, adiantar para tratar de fazer... tudo o que é crítico, ao menos, no primeiro semestre de 2027.
</line>

<line speaker="F">
Claro, eu acho que no nosso caso deveríamos tratar de fazer o mesmo, entendendo que é um tema bem complexo, difícil, provavelmente não tão complexo como em outras companhias.
</line>

<line speaker="F">
Será um pouco o que eu pedi para...
</line>

<line speaker="F">
Mateus Anón, tratar de fazer um primeiro plano de trabalho com esse objetivo na cabeça, tratar de executar o plano de migração daqui a metade do ano que vem.
</line>

<line speaker="F">
Partindo daí, não sei se Mateus, Agambozes querem comentar um pouco sobre o plano que trabalham.
</line>

<line speaker="C">
Boa noite.
</line>

<line speaker="C">
Bom, Ricardo, a gente estava conversando até dentro do tempinho que sobrou do incidente, né?
</line>

<line speaker="H">
conversando sobre o que a gente já tem Aquele plano ali tem uma análise super...
</line>

<line speaker="H">
Um beijo especial.
</line>

<line speaker="H">
Do que...
</line>

<line speaker="H">
Seria um inventário de tudo o que a gente tem para fazer.
</line>

<line speaker="H">
É...
</line>

<line speaker="H">
A gente já consegue ver que tudo que está na borda, Cloudflare, etc. Já em boa parte está utilizando...
</line>

<line speaker="H">
Cifras pós-clânticas.
</line>

<line speaker="H">
Ahm...
</line>

<line speaker="H">
para o que bate ali na ideia que a gente está fazendo aí.
</line>

<line speaker="H">
Mas a maior parte das fragilidades está no ambiente interno, naquilo que é a AWS. Tchau.
</line>

<line speaker="H">
Disforça e fica a chupa da natureza.
</line>

<line speaker="H">
Da parte de aplicações e engenharia aqui para a gente ajustar.
</line>

<line speaker="H">
Esse inventário ainda está longe de estar extensivo com tudo que a gente precisa ver.
</line>

<line speaker="H">
Ainda precisamos montar um time, né Ricardo? Acho que o ponto é esse, um meio de trabalho, não um time.
</line>

<line speaker="H">
Vamos dar um chapter, sei lá como a gente vai chamar.
</line>

<line speaker="H">
Mas é um time de trabalho pra gente mapear, ter esse inventário de tudo que precisa ser corrigido e feito, esquecer o ponto zero aqui, o mais rápido possível.
</line>

<line speaker="H">
E dado esse inventário, aí sim a gente conseguiu elencar Todo o plano de ação que a gente precisa...
</line>

<line speaker="H">
Na expectativa do Ricardo em seis meses. Hoje de tudo.
</line>

<line speaker="I">
Acho que só um comentário rápido também. Em alguns pontos a gente vai depender de vendors.
</line>

<line speaker="I">
Obrigado.
</line>

<line speaker="I">
Tem alguns vídeos que estão saindo para frente, por exemplo, a Cloudflare, que é a nossa borda com a internet, que é onde a gente está mais exposto.
</line>

<line speaker="I">
A gente já usa criptografia pós-colêntica para fechar os handshakes, então é um modelo É uma cifra híbrida que junta curva elíptica com...
</line>

<line speaker="I">
MLK, então é... já é pós-quântum?
</line>

<line speaker="I">
Isso pra fechar as conexões, fechar o handshake, troca de chaves. O que ainda não é possível, certificado, porque não existe.
</line>

<line speaker="I">
Não existe certificado pós-quantum ainda em cadeia pública. Isso a gente tem que esperar as RFCs avançarem, enfim, estar disponível. Dependendo da funcionalidade da AWS, ainda não está disponível a criptografia pós-conta. Eles também publicaram um programa de trabalho em que eles vão lançar nos próximos meses as funcionalidades. Está previsto para Q1, né? Exato. A Cloudflare vai terminar no Q1 e a AWS também.
</line>

<line speaker="I">
Tem algumas funcionalidades que a gente está meio bloqueado ainda pelos vendors.
</line>

<line speaker="B">
E aí E aí E aí E aí E aí Obrigado.
</line>

<line speaker="I">
Isso sem olhar as menores.
</line>

<line speaker="F">
Perfeito, obrigado.
</line>

<line speaker="C">
Tchau, tchau.
</line>

<line speaker="C">
Obrigado.
</line>

<line speaker="F">
Mas o que eu acho que deveríamos fazer no curto prazo é, primeiro, já em dezembro, criar esse time de trabalho.
</line>

<line speaker="F">
e aí podemos falar que pessoas precisamos, temos, não temos, etc., fazer um planejamento de curto prazo Em janeiro, e tratar de completar esse inventário para ter um bom diagnóstico do trabalho interno e também parte do diagnóstico pode ser essa dependência de fornecedores externos e um primeiro entendimento de onde eles estão, que planos eles têm, etc. O objetivo para mim seria, a fim de janeiro, Com todo esse mapeamento interno de fornecedores, poderia fazer um verdadeiro plano de trabalho para a partir de fevereiro, março ou abril, ver em que medida é possível ou não é possível completar essa migração até a metade do ano ou não.
</line>

<line speaker="B">
Mas o primeiro é ter esse inventário, não?
</line>

<line speaker="J">
Desculpa só, mas aquilo que os fornecedores Se pegar o caso da AWS, que eles já disponibilizaram muito mais uma questão de opt-in nossa, a gente poderia já começar.
</line>

<line speaker="J">
Sinceramente, ter que esperar essas definições dos fornecedores. Eu acho que partindo do mapeamento que tu trouxe inicial, a gente vê o que já está disponível no fornecedor e depende de ação nossa, essa a gente já começa.
</line>

<line speaker="H">
E já está preparado para quando lançar.
</line>

<line speaker="J">
É, daí começa a encadear o que depende dos fornecedores. A gente encadeia o restante do trabalho.
</line>

<line speaker="I">
Acho que só um comentário também para deixar todo mundo na mesma página sobre o que a gente está falando.
</line>

<line speaker="I">
É...
</line>

<line speaker="I">
Não tem nenhum indicativo de que a gente tenha problemas em criptografia simétrica.
</line>

<line speaker="I">
Fotografia assimétrica, ou seja, aquilo que envolve troca de chaves, envolve autenticação ou assinaturas. Então, a maior superfície de exposição aqui é conexão TLS, é coisas em trânsito.
</line>

<line speaker="F">
E aí Obrigado.
</line>

<line speaker="I">
Então é tanto nós com o cliente quanto comunicação interna.
</line>

<line speaker="I">
Tem o cliente se comunicando com a gente, tem a gente se comunicando com fornecedores ou internamente também. Nesse lado, a gente provavelmente vai ter que fazer uma iniciativa grande para atualizar aplicações.
</line>

<line speaker="H">
Certificados de origem...
</line>

<line speaker="I">
Sim, tem isso, mas eu estou falando de HTTPS mesmo. Por exemplo, eu tenho um back-end meu que E na luta do meu lado, eu comunico com a Crivo.
</line>

<line speaker="I">
É, quase uma...
</line>

<line speaker="I">
É, é...
</line>

<line speaker="I">
Para que essa comunicação com o Acrivo seja Quantum Safe, Acrivo precisa ser e o nosso client também.
</line>

<line speaker="A">
Inclusive, só para pegar o gancho, eu falei isso ontem com eles na agenda executiva, tá Ricardo? O quanto que eles estão de olho no mercado. E eu acho que essa é uma conversa que a gente tem que puxar com todos os nossos fornecedores.
</line>

<line speaker="A">
Porque assim, é isso, é uma exposição por várias outras fronteiras que a gente tem.
</line>

<line speaker="F">
Sim, sim, tem que ser uma conversa sistêmica, não?
</line>

<line speaker="J">
Muito obrigado.
</line>

<line speaker="F">
Mas também dentro disso, fazendo esse inventário de sistemas internos e de dependência de fornecedores, vamos ter que fazer tiés de criticidade.
</line>

<line speaker="F">
Porque uma coisa é uma comunicação de um cliente com alguém que envolve um processo de origem ou que tem um desembolso de um pagamento, por exemplo, isso é alta criticidade.
</line>

<line speaker="F">
Outra coisa diferente, uma comunicação com o crivo, importante, mas não tem um desembolso de caixa.
</line>

<line speaker="J">
Sim.
</line>

<line speaker="F">
informar sobre o que alguém está usando para as regras de crédito, etc.
</line>

<line speaker="F">
Então, o tamanho do esforço provavelmente vai ser bem grande, como falo, vamos ter que atualizar aplicações, etc., Por isso eu acho que o primeiro de ter esse inventário é fazer tiers de criticidade.
</line>

<line speaker="F">
Talvez para a metade do ano não temos tudo, mas temos tier 1 de criticidade para ficar mais tranquilos com esses temas que têm movimento de caixa ou que têm conexão direta com cliente, etc.
</line>

<line speaker="C">
O que eu ia perguntar é se a gente está considerando ou se tem algum risco as nossas máquinas.
</line>

<line speaker="C">
As nossas máquinas não deveriam estar criptografadas também com pós-quântica? Não sei, tá? Porque assim, uma máquina vazada é pior do que pegar uma...
</line>

<line speaker="I">
A sua máquina se aplicaria, por exemplo, com a versão do Chrome?
</line>

<line speaker="I">
Esse tipo de coisa.
</line>

<line speaker="C">
Não, mas a criptografia do HD pode vir na máquina.
</line>

<line speaker="I">
Não se aplica, não.
</line>

<line speaker="C">
Não se aplica, então não precisa se preocupar com esse cenário.
</line>

<line speaker="J">
É, a minha dúvida era no banco também, coisas do tipo, analítico, alguma coisa. Para banco se aplica, por exemplo, versão do TDS quando você se comunica com o cliente com o banco. Aí tem que ver se isso é suportado, enfim, TDS 1.3, etc. Aí vai depender de versão do post. do banco e tu enquanto cliente. É, exato. Mas não a criptografia em repouso do disco. Isso não.
</line>

<line speaker="F">
Ok, mais talvez fechando aqui, porque é um tema que poderíamos continuar mais.
</line>

<line speaker="F">
Eu acho que eu pedi, Matheus, para você, para essa primeira fase de fazer o inventário com o objetivo de ter feito para o fim de janeiro, que time precisamos para poder fazer isso? Vamos entender isso se temos a capacidade de criar ou não.
</line>

<line speaker="F">
Precisamos de alguma pessoa nova de fora ou movimentar pessoas de dentro, de um lugar para outro. Vamos fazer essa conversa nos próximos dias para poder ativar esse time o antes possível, não?
</line>

<line speaker="H">
A participação de foundation também é importantíssima, né, Ricardo?
</line>

<line speaker="B">
Sim, sim, certo.
</line>

<line speaker="I">
E uma coisa que...
</line>

<line speaker="I">
Mais pra frente, mais uma conversa que a gente vai ter que ter também é com relação a suporte a devices de cliente. Então, por exemplo, pode ser que a gente tenha que fazer um cut-off, por exemplo, Android versão antes de tal não dá suporte, então a gente vai deixar de suportar, coisa do tipo.
</line>

<line speaker="F">
Ok, ok.
</line>

<line speaker="F">
porque provavelmente vamos ter mais informações com o tempo, então iremos um pouco orientando o trabalho dependendo da nova informação que a gente puder ter. Mas agora mesmo, eu acho que a responsabilidade que temos é fazer esse primeiro inventário o mais rápido possível, e, a partir daí, ter um plano de trabalho.
</line>

<line speaker="H">
Ricardo, acho que cada um pode indicar nos seus times quem vai ser o representante dessa frente também depois e aí a gente tem um grupo de trabalho é cada engenharia pode indicar pessoas no seu para para serem pontos focais.
</line>

<line speaker="B">
Como?
</line>

<line speaker="B">
Ah. Sim, mais de novo. Agora para especificamente o que a Criaçao desinventário, antes de entrar em mudanças nos aplicativos, etc.
</line>

<line speaker="B">
Sim, mas o que você expressa nesse sentido, sim.
</line>

<line speaker="A">
Isso, perfeito.
</line>

<line speaker="B">
Ok.
</line>

<line speaker="F">
Então talvez na próxima semana podemos ter uma pequena atualização disso também. Vamos falando nos próximos dias sobre o time.
</line>

<line speaker="F">
Ok, Nalu.
</line>

<line speaker="A">
É bem rápido, eu mandei lá aquele documento no nosso canal fechando o processo de como é que vai funcionar.
</line>

<line speaker="A">
Não é que criamos um grande processo, etc, mas acho que deixamos o...
</line>

<line speaker="A">
O combinado explícito. Continua sendo um pouco improvisado o nosso processo de escala de engenharia fora do horário segunda a sexta, 9 às 18h.
</line>

<line speaker="A">
Mas a gente deixa explícito quais são as regras.
</line>

<line speaker="A">
Então o documento está lá, está alinhado já com a Luana também de Pipo.
</line>

<line speaker="A">
Ela ia pegar esse material e inclusive colocar... Não é diretrizes, eu sempre esqueço o nome do material que oficializa, o Lying People. Política.
</line>

<line speaker="A">
Não era política também que ela falou. Enfim, mas ela vai colocar lá e aí o Jeff também já começou a puxar os nomes, o telefone das pessoas, o escalation e como é que isso vai funcionar. Pode ser que não seja o suficiente, sei lá, a gente tentou os príncipes. e os príncipes também não conseguiram resolver porque tem alguma coisa que é muito específica de um sistema e tal pode acontecer mas minha sugestão é vamos deixar rodando não são tantos problemas que acontecem ea gente vai aprendendo um pouco o que está acontecendo antes de sair movimentando muita gente sabe a gente vai ter um processo de passagem de contexto ou eu estava refletindo sobre isso na que É...
</line>

<line speaker="K">
Tudo bem, tem... sei lá...
</line>

<line speaker="K">
Deu um... Temos um incidente em um serviço lá de cobrança. Aí a gente consegue um contato com o Rafa.
</line>

<line speaker="K">
Ou com o Felipe ou com qualquer outro príncipe que tenha um contexto mais distante disso, pra ele tentar atuar lá.
</line>

<line speaker="K">
Talvez vai faltar contexto pra ele conseguir resolver alguma coisa. Óbvio que se for um problema complexo, vai faltar contexto de qualquer maneira. Mas se mesmo a gente tivesse uma passagem de conhecimento, uma visão geral, alguma coisa do tipo... Eu acho bem difícil alguém conseguir ganhar o contexto da empresa inteira para atuar em qualquer coisa. Eu acho humanamente impossível hoje de ter minha visão.
</line>

<line speaker="C">
É por isso que a liderança do processo meio que está separada por algumas áreas. Por exemplo, se for esse tipo de P.U., vai me acionar.
</line>

<line speaker="C">
Se for esse daqui, vai sonar o Zanon. Se for esse aqui, é o Felipe. Se for esse aqui, é o Jonathan. E aí tem o Edu também. Então...
</line>

<line speaker="C">
Meio que a gente vai aí, aí depois a gente vai escalando conforme a necessidade de precisar trazer mais contexto. Mas não vai ser geral para todo mundo.
</line>

<line speaker="K">
Não vai ter uma escalation. Eu estou parado na discussão anterior que era, tipo, teria um príncipe por final de semana?
</line>

<line speaker="A">
Não, não vai ter uma escalation. Só voltando, o que vai ter? N1 vai ter o telefone de todos os príncipes, distinguishes, managers, heads e diretores. É isso. E aí, conforme der o problema, eles vão tentar acionar as pessoas dentro dessa camada para resolver. Acho válido a sugestão da Aurélio e a gente pode já colocar ali na listinha do Jeff. Ah, problema em cobrança.
</line>

<line speaker="C">
Já dá.
</line>

<line speaker="A">
Começa por ali, por uma pessoa XY que tem mais probabilidade de ter o contexto para resolver. É, tanto que eu até, como eu tenho vários contextos, não tenho um princípio Eu até tinha colocado "Eles" e "Steffes" lá, mas eu já corrigi lá. Eu tinha pulado essa parte dela.
</line>

<line speaker="A">
Mas assim, de novo, a minha sensação é de que Não acontece tanta coisa, não acontece sempre. As coisas que eu venho pegando, a resolução não é complexa. A gente não está falando de resolução em causa raiz, obviamente. Mas as coisas que tem acontecido, um restart funciona, é um pod que caiu, põe de volta, etc. E durante a semana a gente vai estar tratando a causa raiz. É só contenção.
</line>

<line speaker="A">
E a gente vai sentindo, tá bom?
</line>

<line speaker="F">
Também é certo que nos próximos meses, conforme a gente escale os sistemas aínticos em vendas, em cheques, em coleções, em back-office, etc., Cada vez vamos ter mais dependência dos sistemas.
</line>

<line speaker="H">
Acho que era isso.
</line>

<line speaker="F">
Então, claramente, o número de incidentes fora de horário vai aumentar.
</line>

<line speaker="C">
Estou com um...
</line>

<line speaker="F">
É...
</line>

<line speaker="F">
porque vamos ter atendimento 24 por 7, por exemplo, no processo de urinação, não?
</line>

<line speaker="K">
Esse é um ponto, Ricardo, bom...
</line>

<line speaker="F">
Obrigado. E aí Não, mas eu fiz o comentário em Alu porque você falou que temos poucos incidentes Acho que é certo, mas que na medida que com os sistemas alínticos em vendas, em cobrança, etc., escalando, Vamos fazer muitas operações fora de horário com muita dependência dos sistemas, porque agora tem muita dependência dos consultores antes dos sistemas.
</line>

<line speaker="K">
Bom de trazer, sim, porque eu estava discutindo com as Factors essa semana alguns pontos sobre isso, né?
</line>

<line speaker="K">
Por exemplo, O back office lá tem bastante acionamento no final de semana, porque acaba trabalhando...
</line>

<line speaker="K">
Às vezes tem algumas melhorias lá para o time fazer.
</line>

<line speaker="K">
Então, de alguma maneira, acho que...
</line>

<line speaker="K">
Vai ser um processo que a gente vai ter que revisar depois mesmo, por causa...
</line>

<line speaker="K">
do processo de atendimento que está expandindo fora do horário.
</line>

<line speaker="A">
Mas tem uma outra coisa que a gente falou hoje no alinhamento que eu fiz com o meu time, o Aurélio participou, que eu acho que é importante.
</line>

<line speaker="A">
E a gente vai amadurecendo. Lá no documento que eu compartilhei no nosso canal, eu explicitei que a gente atende fora de horário final de semana P0, P1, P2.
</line>

<line speaker="A">
E a gente também tem que disciplinar um pouco as áreas, etc.
</line>

<line speaker="A">
Que não é porque a gente tem o telefone das pessoas para escalar que a gente vai acionar as pessoas para atender um P3 no sábado 3 da tarde.
</line>

<line speaker="A">
O P3 vai ser atendido em dia e horário múltiplo. Então, um consultor específico está com problema só na máquina dele. É ruim, é ruim. Mas isso não classifica um P0, P1 ou P2.
</line>

<line speaker="A">
Um cliente em específico está com um problema. Menos que a gente esteja falando de um ticket de 5 milhões em home market, que já aconteceu, por isso que eu dei esse exemplo. Então assim, era um cliente, mas era 5 milhões em home market. A menos que seja um caso de um ticket muito alto, a gente vai trabalhar sobre isso em data de hoje. Então acho que também tem um pouco disso, você falou um pouco da galera trabalhando, mas...
</line>

<line speaker="K">
Mas a classificação tá... Mas lá é o que para esse tiro mesmo.
</line>

<line speaker="C">
É nenhum que faz a classificação, não é o time, né?
</line>

<line speaker="A">
É nenhum, mas às vezes a galera dá uma forçadinha ali.
</line>

<line speaker="K">
É tipo o pessoal coloca assim, ó, tem 100... Meu time inteiro tá sendo... Tem 200 pessoas partindo. Meu time inteiro tá sendo impactado.
</line>

<line speaker="A">
Aí você faz uma conversa...
</line>

<line speaker="C">
Aí eu não questiono. Exatamente, exatamente.
</line>

<line speaker="C">
Acho que é o VTL que eu estou entendendo.
</line>

<line speaker="F">
É provável que nos próximos meses o número de incidentes vai aumentar. Até mais.
</line>

<line speaker="F">
que está aí monitorando isso.
</line>

<line speaker="A">
Obrigado.
</line>

<line speaker="F">
Mas tudo bem.
</line>

<line speaker="A">
Obrigada.
</line>

<line speaker="C">
Queria comentar que a gente também deve aumentar a quantidade de depósito.
</line>

<line speaker="F">
Acho que podemos começar assim, com essa estratégia e vamos vendo como tudo evolui nos próximos meses.
</line>

<line speaker="C">
Fora do horário comercial.
</line>

<line speaker="C">
A medida que não só o usador, mas outros ferramentas começam a colocar, isso vai aumentar a qualidade do deploy, sem supervisão humana.
</line>

<line speaker="C">
E a gente não está muito longe desse tipo de situação.
</line>

<line speaker="C">
Então, é claro, a gente vai separar o que é aplicação TI-0, TI-1, que são críticas, mas as outras TI-2 para baixo, você vai ter deploy 24 horas por sete.
</line>

<line speaker="C">
Então isso é importante a gente considerar.
</line>

<line speaker="K">
É, eu acho que tem aquele ponto que a gente está discutindo com a Pri, né? Ela rodou aí todo mundo para perguntar a questão de bater ponto e tudo mais, para a gente criar uma escala.
</line>

<line speaker="K">
Particularmente, acho que a gente, se for colocar na ponta do lápis, A gente deve ter um prejuízo em alguns aspectos na revisão, mas a separação, tudo bem, é temporária, mas a separação do KTLO, criar um time que está mais focado nesse processo de atendimento um pouco mais técnico, também...
</line>

<line speaker="K">
Poderia simplificar um pouco, porque a gente colocaria essas pessoas em escala, igual meio que acho que...
</line>

<line speaker="K">
Não sei se o Jeff ou o Matheus já está colocando o pessoal na escala.
</line>

<line speaker="L">
N1 vai ter uma escala a partir de janeiro para sábado e domingo, que é essa formalização e aí vai fazer esse acionamento aqui.
</line>

<line speaker="A">
Eu acho a questão do catéleo mais difícil. Eu acho o catéleo mais difícil, porque falando de cargo, ali a gente tem um cargo diferente, ali a gente tem um cargo diferente. Aí a gente coloca engenheiros e que essas pessoas podem transitar entre times.
</line>

<line speaker="A">
Ele pode hoje estar num catéleo, amanhã estar num time de um projeto. E uma pessoa que está num projeto, amanhã pode ir para um catéleo.
</line>

<line speaker="A">
Aí ficar esse mix de formato de contrato eu acho complicado.
</line>

<line speaker="B">
E aí E aí E aí E aí Tchau.
</line>

<line speaker="A">
Bom, é isso.
</line>

<line speaker="K">
É isso, né? É o que a gente quer melhor.
</line>

<line speaker="B">
Bom...
</line>

<line speaker="A">
Bom, é isso.
</line>

<line speaker="F">
Exato, vamos vendo.
</line>

<line speaker="A">
A gente começa assim, a gente sabe que existe uma chance disso não se segurar por muito tempo e a gente vai revisitando.
</line>

<line speaker="F">
Ok, mais temas?
</line>

<line speaker="A">
Não, só dos...
</line>

<line speaker="H">
Não, só dentro do...
</line>

<line speaker="B">
É o último, não é, Lu?
</line>

<line speaker="B">
Vai cessar, como você...
</line>

<line speaker="A">
Não, é que o Matheus falou aqui...
</line>

<line speaker="B">
Amém.
</line>

<line speaker="H">
Não, só para fechar o tema sobre aviso, Ricardo, e socializar com todos, a gente já está com o sobreaviso 24 por 7 de InfoSec, dado todos os acontecimentos que vocês já sabem, a gente precisou correr na frente para garantir que tivesse uma pessoa em plantão, então a gente tem ali já uma escala, pessoas que estão todos os dias ali podem ser acionadas, caso vocês detectem dentro dos times de vocês, A gente já tem ali a escala certinha do plantão de dezembro, quem são as pessoas de cada dia, então...
</line>

<line speaker="H">
Enfim, depois eu posso socializar os números de telefone, etc. Acho que é legal.
</line>

<line speaker="H">
Nós não temos um telefone único de sobreaviso, então são os telefones das pessoas, né? Talvez seja até outro ponto para a gente falar.
</line>

<line speaker="H">
em algum momento, não tem um único número, né, e sim os telefones pessoais.
</line>

<line speaker="H">
Mas é isso, qualquer problema relacionado à InfoSec a gente tá...
</line>

<line speaker="F">
Ok, já que falamos do incidente, Matheus, só uma pergunta.
</line>

<line speaker="J">
Mas eu acho que tendo uma página no Confluence já com a escala publicada e o telefone da pessoa pra acionar já...
</line>

<line speaker="H">
É, isso tem.
</line>

<line speaker="A">
Acho que o único ponto é que essa página tem que ser restrita. Ela não pode estar aberta. A gente não pode ter os dados e os telefones das pessoas abertos pra qualquer pessoa na Creditos, né?
</line>

<line speaker="L">
Mas a página da Confluence dá pra restringir. É, mas é só isso. Eu acho que só a página tem que estar restrita o acesso. Mas é só isso. O telefone é pouco, né? É.
</line>

<line speaker="A">
Tá forçado, né?
</line>

<line speaker="F">
O processo de represamento...
</line>

<line speaker="F">
dos desembolsos em lotes durante duas horas, revisado em profundidade, etc. Está funcionando bem.
</line>

<line speaker="F">
Porque continuamos fechando os desembolsos durante a noite e durante o fim de semana, então quando fechamos quanto temos repressado normalmente.
</line>

<line speaker="A">
Eu preciso pegar os números, Ricardo, de cabeça, eu não vou ter.
</line>

<line speaker="A">
O que eu vou fazer é, final de semana o Edu e aí o Thiago me ajudou cedendo o Manu aqui por uns três dias, porque ele tem bastante contexto ali da parte do desembolso.
</line>

<line speaker="A">
Eles trabalharam bastante no final de semana para tentar automatizar o máximo possível desse processo.
</line>

<line speaker="A">
Porque o que estava acontecendo é que estava sobrecarregando bastante o Edu Ele tava...
</line>

<line speaker="A">
Tendo que separar os lotes, processar e ainda trabalhar na automatização, porque cada hora a gente fala: "é importante a gente validar isso também".
</line>

<line speaker="A">
E validar aquilo e ele tava ficando sobrecarregado.
</line>

<line speaker="A">
Eles fizeram um trabalho muito bom durante todo o final de semana, evoluíram bastante. O processo começou hoje a rodar sozinho, entre aspas, né? Então, sete e pouco da manhã ele começa a tentar, mas a gente está muito sincronizado com uma pessoa do time da Erika, de tesouraria, que é a pessoa que vai liberando o dinheiro do caixa. Então o direcionamento da Erika pra essa pessoa, que é o Ricardo...
</line>

<line speaker="A">
É, não é para deixar dinheiro lá no nosso caixa.
</line>

<line speaker="A">
Vai soltando conforme os desembolsos vão demandando esse dinheiro. Eu acho que nesse momento que está mais desafiador é isso. É a gente sincar direitinho os lotes e esse dinheiro. Eu estava vendo aqui até que ela me mandou mensagem que ontem dormiu um dinheiro lá na SCD no nosso caixa e não deveria ter dormido. Eu preciso validar o que aconteceu.
</line>

<line speaker="A">
Mas a gente está conseguindo evoluir e a gente também vai evoluir naquela questão que eu comentei com você, que é da gente tentar colocar um motor de antifraude. Com certeza essa semana não vai ser melhor solução do universo, nem nada.
</line>

<line speaker="A">
Mas a gente começar a colocar alguma coisa e pensar para o futuro o que seria um motor de antifraude para o momento do desembolso.
</line>

<line speaker="F">
Hum.
</line>

<line speaker="A">
Aí.
</line>

<line speaker="F">
Ok.
</line>

<line speaker="F">
Não, a minha preocupação é que eu acho que agora temos esse processo de represamento que uma boa só usou.
</line>

<line speaker="L">
Uhum.
</line>

<line speaker="F">
Obrigado.
</line>

<line speaker="F">
para ter maior...
</line>

<line speaker="F">
segurança com os desembolsos que estamos fazendo, mas não tenho claro que impacto isso está tendo ou não tendo, e desde o ponto de vista da experiência do cliente, o negócio, etc.
</line>

<line speaker="F">
Porque em um extremo, se não tiver impacto...
</line>

<line speaker="F">
poderíamos, pouco a pouco, transformar esse processo em um novo processo.
</line>

<line speaker="F">
para garantir que tenhamos uma maior segurança pelo menos nos próximos meses.
</line>

<line speaker="F">
Mas, se sim que está tendo impacto na experiência do cliente, o negócio e o fígado do negócio é que é um processo que é seguro, mas que é um pouco ruim.
</line>

<line speaker="F">
Então, deveríamos ver até quando temos esse processo ativo, quando desativamos, etc.
</line>

<line speaker="F">
Não sei se alguém tem visibilidade de como...
</line>

<line speaker="F">
Os times de negócio estão vendo o impacto disso.
</line>

<line speaker="A">
Tá ruim pra eles.
</line>

<line speaker="A">
O time de CX está passando bastante dificuldade porque o volume de atendimento em CX subiu.
</line>

<line speaker="A">
Ontem eles chegaram a ficar com uma fila de mil pessoas tentando contato com eles.
</line>

<line speaker="A">
Hoje essa fila acho que caiu para uns 300.
</line>

<line speaker="A">
E não é só isso, obviamente, mas o fato do desembolso estar demorando...
</line>

<line speaker="A">
Impactou também a fila de CX que já estava alta por outros motivos. Então, ali já está meio ruim, piorou um pouco. É...
</line>

<line speaker="A">
Do lado de consignado, a gente já sabe...
</line>

<line speaker="A">
Pelo produto...
</line>

<line speaker="A">
que o lead time do desembolso é muito importante.
</line>

<line speaker="A">
O cliente, mesmo com o contrato assinado com a gente, como ele participou de um leilão e ele recebe várias ofertas, ele desiste muito rápido porque o dinheiro não caiu na conta dele e ele vai para o concorrente.
</line>

<line speaker="F">
Tá.
</line>

<line speaker="A">
Então a gente viu já assim que dobrou o volume de pedidos de cancelamento em decorrência do desembolso que não caiu. Então acho que para consignado, como a questão do lead time é um processo que o cliente às vezes em 15 minutos faz toda a contratação, é o que está finalizando mais.
</line>

<line speaker="F">
É.
</line>

<line speaker="F">
Sim, esse é o tema mais crítico, que ao mesmo tempo é o tema menos importante, porque o tique é o menor.
</line>

<line speaker="F">
Então...
</line>

<line speaker="A">
Amém.
</line>

<line speaker="F">
Não sei, como vocês veem, Mateus, esse tema?
</line>

<line speaker="H">
Faz sentido esse dado que a Raul está comentando, Ricardo?
</line>

<line speaker="H">
É, porque a média de pagamentos que tem ficado no dia tá na casa dos 900. Todos os dias, em torno de 900 pagamentos.
</line>

<line speaker="H">
Na casa de 4,5 milhões de reais retidos no fechamento.
</line>

<line speaker="F">
Tchau.
</line>

<line speaker="H">
Os dias que a gente ficou fazendo esse fechamento de lotes.
</line>

<line speaker="H">
Então, o que eu falei com o Edu Especialmente, Ricardo, É que tem uma série de validações hoje que a gente aplicou, validações do desembolso que não existiam.
</line>

<line speaker="H">
E que a gente entende que talvez Não vamos ter um rollback disso.
</line>

<line speaker="H">
A gente vai continuar tendo validações de segurança na hora do desembolso, que até então a gente não tinha. Então, melhorias.
</line>

<line speaker="H">
Mas isso também não tem a ver com fazer em watts de duas horas, então acho que a gente pode começar a pensar em talvez flexibilizar um pouco mais Esse timing de duas horas, considerando que a gente está aplicando uma série de validações de segurança antes do desembolso.
</line>

<line speaker="H">
Enfim, né? Mas o...
</line>

<line speaker="F">
E aí E e E a Porque, de novo, depende do produto.
</line>

<line speaker="H">
E aí Mas com esse malto é que eu te...
</line>

<line speaker="F">
Eu acho que essas duas horas para home equity é irrelevante. O cliente não vai ter problema por duas horas em home equity, provavelmente.
</line>

<line speaker="B">
que é que somos Ok, ok, certo, certo.
</line>

<line speaker="B">
Muito obrigado, Tim.
</line>

<line speaker="A">
É uma jornada mais lenta.
</line>

<line speaker="A">
A gente ainda está migrando para o autosserviço.
</line>

<line speaker="A">
Eu acho que as maiores questões são consignado e antecipação salarial.
</line>

<line speaker="A">
É...
</line>

<line speaker="A">
De todos, eu não mexeria ainda na antecipação salarial.
</line>

<line speaker="A">
A inspeção salarial deixaria ainda com duas horas.
</line>

<line speaker="A">
O antecipo ainda está no Dexter e a gente sabe que é uma arquitetura mais legada e que tem mais probabilidade de falha do que um novo consignado.
</line>

<line speaker="F">
E aí E aí E aí E aí E aí E aí E aí Mas essa primeira versão do motor de antifraude no desembolso, você falou que vai estar na sexta.
</line>

<line speaker="A">
No novo consignado, eu acho que a gente podia ver se a gente conseguia reduzir o tempo.
</line>

<line speaker="A">
para uma hora.
</line>

<line speaker="C">
Não dá para deixar praticamente que é o time, isso é consignado ainda. É assim, a gente, beleza, colocar um teto ali, a pessoa está tentando pegar mais de 10 mil reais e beleza, isso é represso.
</line>

<line speaker="C">
Mas assim, porque de certa forma a gente tem um baseline ali, assim, de algumas comarcas.
</line>

<line speaker="A">
Mas essa é a conversa que a gente vai ter hoje, na minha visão, hoje de sexta, naquela questão do motor de antifraude.
</line>

<line speaker="A">
Com, inclusive, aqui o time de Infosec e o time de Andfraura. Acho que a gente tem que definir as regras por alguns produtos e colocar essas regras em algum motor, mesmo que seja improvisado agora.
</line>

<line speaker="A">
para dar um mínimo de segurança a gente para tentar restabelecer um pouco o volume dos desembolsos. Eu não colocaria agora nada numa velocidade maior, por pior que seja o cenário para o negócio, Sem a gente ter essa questão... A volumetria está normal, ou então o valor está normal, ou esse mesmo CPF já passou algumas vezes e já está com vários pedidos. Algumas regrinhas, sabe? Eu acho que a gente...
</line>

<line speaker="A">
É essa a minha proposta, mas a gente depende também da conversa com outras áreas, outras pessoas, pra gente conseguir fazer isso até sexta-feira.
</line>

<line speaker="F">
Eu concordo com isso, porque não podemos ter o processo travado por muitas semanas, também porque entendo que o comportamento do atacante não está sendo tão ativo nos últimos dias, ou sim?
</line>

<line speaker="I">
Está, na verdade.
</line>

<line speaker="B">
Ok.
</line>

<line speaker="I">
Ele vai e volta. Agora mesmo eu estava vendo alguns alertas relacionados ao tentativo no Dexter, por isso que eu estava um pouco distraído aqui.
</line>

<line speaker="B">
Ok, ok.
</line>

<line speaker="I">
É isso.
</line>

<line speaker="I">
Mais, mais.
</line>

<line speaker="B">
Não, mas, de novo, Sim.
</line>

<line speaker="I">
Só não tem novos sucessos, tá? Ou seja, que só...
</line>

<line speaker="F">
Talvez o plano poderia ser esse, combinar com o resto dos times para tratar de ter esse novo motor antifraude no desembolso na sexta.
</line>

<line speaker="F">
a primeira versão básica com algumas regras.
</line>

<line speaker="F">
Com isso, ver se poderíamos na próxima semana flexibilizar no caso de consignado.
</line>

<line speaker="F">
onde temos um maior volume de transações que ficam travadas e onde o tempo de resposta é importante.
</line>

<line speaker="H">
80% é considerável.
</line>

<line speaker="F">
Então...
</line>

<line speaker="F">
Talvez vocês possam pensar como compartilhar no canal do incidente como seria essa proposta de flexibilização assumindo que não aceitávamos fazer esse motor antifraude no desembolso.
</line>

<line speaker="A">
Tá bom.
</line>

<line speaker="K">
Ô Ricardo, eu tenho uma pauta, mas é sobre material pra discussão com o Sérgio amanhã sobre memória transversal. Acho que não é mais validar com você porque ficou 30 minutinhos só. É...
</line>

<line speaker="K">
Mas amanhã a gente tem uma discussão com o Sérgio sobre memória transversal e a gente, como tinha uma hora, a gente ia passar um pouco mais no detalhe. Nessa discussão, tentar definir com clareza o que é a memória transversal e afins, e para uma... falar sobre a proposta de arquitetura e para uma demonstração, mas acho que não vai dar tempo.
</line>

<line speaker="F">
Não, eu iria aos conceitos básicos.
</line>

<line speaker="F">
O que queremos dizer quando falamos de memória transversal? Como essa memória é compartilhada entre agentes que ficam em diferentes sistemas?
</line>

<line speaker="F">
Em que medida estamos armazenando histórico de tudo isso?
</line>

<line speaker="F">
E aí, os conceitos básicos para alinhar a visão conceptual sobre o tema. E os detalhes técnicos, a mostração podemos deixar para outro momento.
</line>

<line speaker="K">
Desconselho.
</line>

<line speaker="K">
Beleza.
</line>

<line speaker="K">
Eu acho que então, umas etapas lá que mostram para onde vai cada coisa pode ajudar a trazer claridade sobre isso. Beleza, até amanhã.
</line>

<line speaker="B">
Ok.
</line>

<line speaker="B">
Perfeito. Fechamos o sentado, não?
</line>

<line speaker="B">
Ok.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="H">
Obrigado, tchau, tchau.
</line>

<line speaker="B">
Tchau, tchau.
</line>

<line speaker="C">
Eu acho que o Thiago...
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