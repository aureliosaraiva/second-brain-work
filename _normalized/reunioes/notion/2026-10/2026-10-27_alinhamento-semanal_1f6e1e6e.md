---
title: Alinhamento Semanal
date: 2026-10-27
datetime_madrid: "2026-10-27 14:02"
datetime_brt: "2026-10-27 10:02"
source: notion-meeting-notes
notion_page_id: 406ed3be185b81408dcaf55f1f6e1e6e
notion_url: "https://app.notion.com/p/406ed3be185b81408dcaf55f1f6e1e6e"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: false
transcript_words: 0
raw: _raw/reunioes/2026-10-27_alinhamento-semanal/notion-1f6e1e6e.md
raw_id: reu-2026-10-27-alinhamento-semanal-2
---

# Alinhamento Semanal

## Resumo

<p>
### Tarefas

- [ ] Confirmar com Edu se o fluxo de desconto simples (emissão de novo boleto com valor reduzido) pode ser executado via política, sem geração de novo contrato
- [ ] Alinhar alçadas e regras para desconto direto em parcelas, evitando quitação indevida de contratos
- [ ] Evoluir o módulo de Proposal/Pricing para suportar cenários de desconto mais complexos
- [ ] Definir o que será reescrito no backoffice (Admin) para suportar a nova jornada de contratação fora do Dexter

### Progresso

- <b>Acelerador:</b> melhorias em andamento
- <b>ECD:</b> relatório técnico enviado; injeção direta no Dex em andamento (CECPOL)
- <b>Opção B — Nova jornada de contratação:</b>
  - Admin <b>não</b> seguirá no Dexter na Opção B
  - Nova jornada será totalmente no orquestrador (person, asset etc.), sem dependência do Dexter
  - Admin será reescrito no backoffice (Portal de Operações)
  - Portal de RH permanece no Dexter e <b>não será mexido</b> na Opção B
- <b>Contratos:</b> reestruturação já usa caminho alternativo de fluxo; projeção de utilizar o <i>contract</i> como fonte principal

### Bloqueios

- <b>Desconto em parcelas:</b> risco de quitação indevida de contratos caso não haja alçadas bem definidas
- <b>Dois tipos de desconto</b> precisam ser diferenciados e tratados separadamente:
  - Desconto simples em boleto/parcela (baixa complexidade — emissão de novo boleto)
  - Desconto sobre saldo devedor com novo plano de parcelas (renegociação complexa — passa pelo LAP)
- <b>Proposal/Pricing:</b> precisa evoluir para cobrir cenários de desconto mais complexos; tópico ficou incompleto ao final da reunião
- Problemas técnicos de câmera/microfone interromperam parte da discussão
</p>

<p>
<p />

<p />
</p>

<p>
<p />

Olha, o acelerador tá ficando melhor.

Ah, o da ECD não, tranquilo, eu só mandei o relatório de como é que tava a ECD em si, né? Bastante coisa técnica, então.

Não, porque eu vou injetar direto no Dex, né, então eu admiro o CECPOL. Isso.

Uhum, sim.

Volta para os lados interiores rapidinho só.

É, pessoal, bê, salário tá...

É, essa aí tá, nova jornada fora do Dexter, né, deixa eu ver, Admin não segue mais no Dexter, tá. Por exemplo, quando eu tô falando de opção B aí, tá, eu já não tenho mais Dexter e não tenho mais Admin.

Isso, isso. Nesse caso aí a gente está falando que a gente vai reescrever o admin, tá? A gente vai reescrever no backoffice o que precisa lá, tá? Tipo, eu não consigo fazer, hoje tá, é inviável praticamente eu fazer uma nova jornada de contratação que ela dependa do Dexter, né, sendo que ela vai estar tudo no orquestrador, no person, asset e tudo mais, né. Ela vai estar em uma aplicação, não vai ter nenhuma dependência com o Dexter, né.

É o portal da operações.

Isso, e aí também eu tenho o legado, tá? O porta-viol RH também tá lá.

Eu acho que vale só deixar claro, para mim, parece que o portal de RH segue no Dexter e não mexe agora, ou seja, dá a impressão de que se eu disponibilizar o portal de RH, para quem está no Ataco, vai funcionar, ou seja, mas na opção B eu não tenho portal de RH, eu não mexo nele agora.

Não é que eu não mexo nele, significa que eu não tenho, não é? Tá.

E eu perguntei na parte de contrato, a gente está projetando aqui já utilizar o contract como fonte principal, porque eu sei que essa parte de reestruturação ela usa um caminho alternativo de fluxo.

Tá bom.

Oi, Edu, esse desconto, ele não vai gerar nada de contrato? Simplesmente o time pode falar o seguinte, olha, parcela em 500 reais e eu vou dar um desconto em 200 reais e 200 reais acreditar que eu conquisto? Aí é só.

E aí a gente tem alguma estrutura?

Mas isso a gente tem considerabilidade dentro da loan e do serviço ali, você sabe Edu?

Porque essa camada de desconto diretamente nas parcelas é bem perigoso, de certa forma, porque dependendo da situação do contrato eu dou como quitado em algumas situações. Eu vou baixando ele se a gente não tiver alçadas bem definidas do que fazer nesse ponto.

Acho que dá pra exercitar, tá? Minha visão parece que é só uma coisa diferente, sabe? Dar o desconto de um boleto, de uma parcela, né? É um negócio muito pequeno pra eu aumentar uma complexidade gigante, né? Em cima de um ecossistema. Só pra poder dar o desconto de uma parcela.

Na verdade seria emitir um boleto novo, com um valor, sabe? Beleza. Nada impede de eu executar uma política pra fazer isso. Então, é um negócio simples, sabe? Agora, pra mim, eu acho que existe um outro tipo de desconto, eu não sei se a gente tá pensando aqui, que aí talvez esse ponto aqui eu vou ser próximo, amigo.

desconto em cima de uma renegociação mais complexa, ou seja, meu contrato é de R\$ 2.000,00 completo, tá? E aí eu vou dar um desconto de R\$ 500,00 aqui e eu vou criar um novo plano de parcela, ou seja, eu tô querendo uma restauração e ainda dando desconto no saldo de vendedor do cliente.

pra gente registrar, não sei.

Esse é um cenário, se esse cenário de desconto aí, ou seja, em cima do saldo devedor, tá? Isso, pra mim, passa pelo LAP, porque isso passa aí o novo plano de parcela... Geraria um novo plano de parcela, né? eu acho que eu fiquei sem vídeo é parece que você mudou para o notebook parece é o áudio também

sei lá, o que rolou aqui agora você entendeu, né? do a câmera, do microfone, do tudo é... então, inclusive a gente vai precisar evoluir ali o... Proposal. Pricing.
</p>
