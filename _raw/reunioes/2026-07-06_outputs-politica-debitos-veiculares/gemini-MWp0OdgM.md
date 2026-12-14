# **ð Observações**  

 jul. 6, 2026

## **Outputs política débitos veiculares**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Filipe Zonatto Gusson](mailto:filipe.gusson@creditas.com) [Felipe Lopes Cuore](mailto:felipe.cuore@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Dalton Concencio](mailto:dalton.concencio@creditas.com.br)

Anexos [Outputs política débitos veiculares](https://calendar.google.com/calendar/event?eid=NWpjYTBvMDRndjBvYnRqanVxZzkyMmNkMHYgdGF0aWFuYS5ub2d1ZWlyYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1an1F0YLHmaIO05FdYVqTQcQtR4esfnW82FqMWp0OdgM/edit?usp=drive_web&tab=t.oh5mhz9blw6f) 

  
  

### **Resumo**

A reunião alinhou a arquitetura técnica de débitos, definiu novas integrações e estabeleceu prioridades operacionais emergenciais.  
  
**Arquitetura e fontes dados**  
A integração consumirá dados diretamente de Assets para evitar retrabalho. Esta mudança elimina a dependência anterior de outros sistemas para o armazenamento.  
  
**Decisão sobre portal operacional**  
Foi decidido criar uma aba de débitos no portal de operações para evitar dependência de sistemas legados. Esta solução paliativa permite a gestão imediata enquanto a automação segue.  
  
**Regras estaduais e escopo**  
As regras de estados restritivos abrangem apenas Rio Grande do Norte e Mato Grosso do Sul. A definição técnica dependerá de exemplos reais para estruturar os 89 atributos necessários.

  
  

### **Próximas etapas**

  - \[Renan Santos\] Criar aba de débitos: Desenvolver nova interface no portal de operações para exibição detalhada de débitos. Implementar a estrutura necessária para permitir a gestão dos registros pelo time de formalização.
  - \[Fernando Guimaraes De Andrade Ferreira Dos Santos\] Enviar exemplo de output: Disponibilizar um exemplo real da saída da política Crivol em formato PDF ou similar. Facilitar o mapeamento dos campos para a nova funcionalidade do portal.
  - \[Tatiana Nogueira\] Alinhar com Erica: Validar a proposta da estrutura da aba de débitos com a colaboradora Erica. Confirmar se esta é a solução mais eficiente para o fluxo operacional.
  - \[Fernando Guimaraes De Andrade Ferreira Dos Santos\] Documentar Outputs: Escrever e enviar o nome de cada output dos 89 campos pendentes ainda hoje.
  - \[Tatiana Nogueira\] Alinhar Escopo: Agendar uma reunião com o Aurélio, Renan, Tatiana e Filipe Zonatto para definir a estrutura de dados e o escopo da automação de débitos.
  - \[Dalton Concencio\] Compartilhar Exemplo: Fornecer um exemplo de mensagem de tempo que o time utiliza para auxiliar na definição da estrutura de armazenamento em notas.
  - \[Tatiana Nogueira\] Definir Prioridades: Alinhar e definir a prioridade das demandas de vistoria, renda e residência com o Fernando.
  - \[Dalton Concencio\] Obter Exemplo: Solicitar ao time um exemplo de retorno recente da política para validação.

  
  

### **Detalhes**

  - **Contexto da reunião e alinhamento da política de débitos**: Tatiana Nogueira, Renan Santos, Dalton Concencio, Filipe Zonatto Gusson e outros participantes reuniram-se para alinhar a estruturação da política de débitos. Filipe Lopes Cuore confirmou que a configuração das regras específicas nos estados do Rio Grande do Norte e Mato Grosso do Sul está correta e não apresenta problemas técnicos, permitindo o prosseguimento do fluxo ([00:00:16](https://docs.google.com/document/d/1an1F0YLHmaIO05FdYVqTQcQtR4esfnW82FqMWp0OdgM/edit?ouid=108913238464406425154#heading=h.jpim25bsl86j)) ([00:04:23](https://docs.google.com/document/d/1an1F0YLHmaIO05FdYVqTQcQtR4esfnW82FqMWp0OdgM/edit?ouid=108913238464406425154#heading=h.ph8v1ldy3gy0)).
  - **Arquitetura técnica e fontes de dados**: Aurelio Saraiva esclareceu que o serviço de Assets é o responsável pelo armazenamento detalhado das dívidas vinculadas aos veículos, e não a LAP. Ficou definido que a política consumirá dados diretamente de Assets, integrando a lógica de conversão de outputs para essa estrutura, o que elimina a preocupação anterior com o trabalho duplicado ([00:05:34](https://docs.google.com/document/d/1an1F0YLHmaIO05FdYVqTQcQtR4esfnW82FqMWp0OdgM/edit?ouid=108913238464406425154#heading=h.8677w32rea1a)).
  - **Desafios com a estrutura de dados de retorno**: Discussão sobre o risco de débito técnico ao retornar dados em formato plano, com estimativa de até 89 atributos por débito. Aurelio Saraiva e Filipe Zonatto Gusson expressaram preocupação com a eficiência e a manutenção desse processo, já que qualquer alteração na política poderia comprometer a integração e causar incidentes em produção ([00:09:41](https://docs.google.com/document/d/1an1F0YLHmaIO05FdYVqTQcQtR4esfnW82FqMWp0OdgM/edit?ouid=108913238464406425154#heading=h.mqwbpjyx0imo)).
  - **Evitando dependência com o sistema "Banquinho"**: A equipe discutiu o risco de criar uma dependência crítica com o "Banquinho". Para evitar que o fluxo de pagamento de débitos ficasse atrelado a um sistema legado e para facilitar a operacionalização, decidiu-se não incluir a lista de débitos diretamente no "Banquinho", optando pela criação de uma aba de débitos no portal de operações ([00:12:21](https://docs.google.com/document/d/1an1F0YLHmaIO05FdYVqTQcQtR4esfnW82FqMWp0OdgM/edit?ouid=108913238464406425154#heading=h.8cfb3jaexua9)) ([00:14:11](https://docs.google.com/document/d/1an1F0YLHmaIO05FdYVqTQcQtR4esfnW82FqMWp0OdgM/edit?ouid=108913238464406425154#heading=h.6eggf0g4kbed)).
  - **Solução paliativa para o portal de operações**: Tatiana Nogueira e Renan Santos alinharam uma solução temporária para atender aos prazos: uma nova aba no portal de operações permitirá que o time de formalização realize a gestão dos débitos. Essa solução paliativa substituirá a necessidade de automatização imediata no "Banquinho", enquanto o time de orquestração assume a priorização do desenvolvimento ([00:19:21](https://docs.google.com/document/d/1an1F0YLHmaIO05FdYVqTQcQtR4esfnW82FqMWp0OdgM/edit?ouid=108913238464406425154#heading=h.b5wl39b1e3n3)) ([00:27:20](https://docs.google.com/document/d/1an1F0YLHmaIO05FdYVqTQcQtR4esfnW82FqMWp0OdgM/edit?ouid=108913238464406425154#heading=h.tcgzxi87n77i)).
  - **Necessidade de exemplos e definição de escopo**: Renan Santos e Aurelio Saraiva solicitaram exemplos reais dos outputs da política para compreenderem os cenários (como campos vazios ou opcionais). Fernando Guimaraes De Andrade Ferreira Dos Santos comprometeu-se a fornecer esses exemplos de retorno, incluindo a nomenclatura e estrutura dos atributos, para que a equipe possa desenhar a solução técnica correta ([00:34:11](https://docs.google.com/document/d/1an1F0YLHmaIO05FdYVqTQcQtR4esfnW82FqMWp0OdgM/edit?ouid=108913238464406425154#heading=h.8mrj3b639qgu)) ([00:42:27](https://docs.google.com/document/d/1an1F0YLHmaIO05FdYVqTQcQtR4esfnW82FqMWp0OdgM/edit?ouid=108913238464406425154#heading=h.j6dzaoyyqr83)).
  - **Regras de estados restritivos**: Dalton Concencio pontuou que, atualmente, as regras de estados restritivos aplicam-se exclusivamente ao Rio Grande do Norte e ao Mato Grosso do Sul. Minas Gerais foi excluído das restrições devido a problemas na qualidade dos dados retornados pelas APIs, embora a situação possa ser revista no futuro ([00:42:27](https://docs.google.com/document/d/1an1F0YLHmaIO05FdYVqTQcQtR4esfnW82FqMWp0OdgM/edit?ouid=108913238464406425154#heading=h.j6dzaoyyqr83)).
  - **Alinhamento de prioridades e próximos passos**: Tatiana Nogueira definiu que, para o momento, a prioridade é liberar funcionalidades relacionadas a vistoria, renda e residência. A equipe agendou uma reunião para a tarde, com a participação de Aurelio Saraiva, Renan Santos, Filipe Zonatto Gusson e Eduardo, para finalizar o escopo técnico da solução de débitos, mantendo o desenvolvimento da automação em paralelo ([00:35:24](https://docs.google.com/document/d/1an1F0YLHmaIO05FdYVqTQcQtR4esfnW82FqMWp0OdgM/edit?ouid=108913238464406425154#heading=h.l8o29m6e82hc)) ([00:38:50](https://docs.google.com/document/d/1an1F0YLHmaIO05FdYVqTQcQtR4esfnW82FqMWp0OdgM/edit?ouid=108913238464406425154#heading=h.1i1k1ljv7pt)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=HF7EIPy9sCBPC5br-FLHDxIQOAIIigIgABgDCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 6, 2026

## **Outputs política débitos veiculares - Transcrição**

### **00:00:16**

  

**Tatiana Nogueira:** Eh, mas a pergunta ela realmente responde.

**Filipe Zonatto Gusson:** Ла.

**Tatiana Nogueira:** Bom dia.

**Dalton Concencio:** Bom dia.

**Tatiana Nogueira:** Tudo bem?

**Dalton Concencio:** Tudo bem por

**Tatiana Nogueira:** Tudo

**Dalton Concencio:** aí?

**Tatiana Nogueira:** bem.

**Renan Santos:** Bom dia.

**Tatiana Nogueira:** Bom dia,

**Dalton Concencio:** Bom dia, Ja.

**Tatiana Nogueira:** Ja. Vou dar só mais um tempinho, tá, pessoal? Ou todo mundo já entrou? Deixa eu ver. Já entrou todo mundo, né?

**Aurelio Saraiva:** E aí,

**Tatiana Nogueira:** até o Aurélio. Graças a Deus,

**Aurelio Saraiva:** pessoal?

**Tatiana Nogueira:** Aurélio, né? Vamos lá. Eh, acho que só para dar um update para todo mundo, deixa eu até pegar o slide aqui. A gente teve já algumas conversas sobre esse tema.

**Aurelio Saraiva:** Угуm.

**Tatiana Nogueira:** Eh, e a gente chegou no desenho final de como a gente vai tratar, eh, vai tratar isso. Eu falei com Aurélio e aí, Aurélio, só tem algumas questões técnicas que daí talvez vale a pena a gente até falar com o Zonato aqui de, ah, puxa. E eu pux trouxe o Renan também, porque eu entendo que débitos é um contexto de user and assets e estruturação e reestruturação tá cobrindo aqui, né?

  
  

### **00:03:11**

  

**Aurelio Saraiva:** Sì.

**Tatiana Nogueira:** Eh, e então acho que só acertar essa parte técnica aqui, pode ser até pro final para que não tem independência aqui do cor e do Dalton. Eh, mas eh Ah, o Fernando nem entrou, né? Precisa do Fernando aqui? Não, aqui não precisa do Fernando não, né? É a parte técnica mesmo.

**Dalton Concencio:** Fernando invite, né, na Ja.

**Tatiana Nogueira:** É, não, mas eu acho que não precisa, né, gente? Aqui é mais a gente Tudo bem que é output das políticas, né? Eh, mas aí o que eu queria alinhar com vocês é para como que vai ser aquela questão das especificidades, né? Porque daí a gente aí até me ajudem aqui, vocês tiveram um alinhamento com eles para estarem esses outputs na política, certo? E aí teve algum problema?

**Dalton Concencio:** Con

**Tatiana Nogueira:** Isso só isso que eu preciso me atualizar.

**Dalton Concencio:** Fernand

**Tatiana Nogueira:** Deu certo ali o alinhamento com ele?

**Dalton Concencio:** is eu não sei direito porque o cor que tocou. Oh.

**Tatiana Nogueira:** Tá bom. Vamos esperar. Vamos ver se ele consegue falar. Bom, acho que ele não tá aqui.

  
  

### **00:04:23**

  

**Tatiana Nogueira:** Eu precisava saber disso porque daí qual que é o ponto se a gente vai tratar isso dentro ou fora da política? Porque daí eu tava considerando tratar dentro da política, mas eu não sei o que que aconteceu na conversa com vocês ali e com com políticas.

**Felipe Lopes Cuore:** Tá bom, gente. Tava pegando nada.

**Tatiana Nogueira:** apareceu. Tem

**Felipe Lopes Cuore:** Vamos lá.

**Tatiana Nogueira:** problema?

**Felipe Lopes Cuore:** Eh, exatamente qual o problema na política, Tati?

**Tatiana Nogueira:** Não, a gente tinha fechado que a política ia fazer a consulta daquelas regras específicas de Rio Grande do Norte, Mato Grosso do Sul. Mas daí você voltou com ele, eh, com o Fernando e deu algum problema ou não? Tá tranquilo.

**Felipe Lopes Cuore:** Não, ele só precisa configurar a regra de forma certa, mas não deu,

**Tatiana Nogueira:** Ah, então tá bom.

**Felipe Lopes Cuore:** não deu problema não.

**Tatiana Nogueira:** Bom, então beleza. Deixa eu compartilhar a tela aqui. Achei que tinha dado algum problema. Então é só a gente discutir a parte técnica mesmo, tá pessoal? E aí o Dalton e o Core ficam aqui mais como suporte. Então que que a gente decidiu, né? Hoje o time de formalização tem o papel aqui de fazer a consulta dessas políticas eh dessa eh da política NASA, dos débitos e falar na linha do tempo.

  
  

### **00:05:34**

  

**Tatiana Nogueira:** A gente vai tirar disso, deixar a política eh trazendo quais são esses débitos,

**Aurelio Saraiva:** Угу.

**Tatiana Nogueira:** inclusive fazendo as consultas específicas. E aí tem o trabalho da gente eh discriminar não, mas colocar linha a linha dos débitos ali no banquinho. Eh, e aí eh, ô Aurélio, eu queria entender aqui dessa parte técnica que você falou: "Não, não é na LAP, né, que eu coloquei aqui, consumir dados da Láp". Você falou, tem que ser em outra estrutura. Então, já queria discutir esse ponto.

**Aurelio Saraiva:** Tá, na verdade é o serviço de asset, tá? É o que guarda a garantia, é ele que teria as dívidas detalhadas de de cada que tem que ser paga, tá? A LAPA, ela tem um consolidado, mas quem tem a dívida,

**Tatiana Nogueira:** Tá.

**Aurelio Saraiva:** a dívida pertence ao veículo, né? Não necessariamente uma

**Tatiana Nogueira:** E aí, Zonato,

**Aurelio Saraiva:** proposta

**Tatiana Nogueira:** como que você tava construindo? Você tava fazendo nesse formato? Não.

**Aurelio Saraiva:** mais um ponto só.

**Filipe Zonatto Gusson:** É, a gente não ia dizer que o que a gente tá

  
  

### **00:06:31**

  

**Aurelio Saraiva:** Não pode lá terminar.

**Filipe Zonatto Gusson:** fazendo basicamente eh é fazer com que Aets preencha os débitos, né? Chamar um point que o Edu acabou fazendo, que assets busca na análise e preenche os débitos, né, completos, mas os mesmos débitos seriam replicados na Lap, né? Mas quem teria primeiro esses dados seria um assets, né?

**Tatiana Nogueira:** Então já tá certinho,

**Aurelio Saraiva:** Sì.

**Tatiana Nogueira:** né?

**Filipe Zonatto Gusson:** É, eh, tem que fazer a parte da do de assets ainda, né?

**Tatiana Nogueira:** Ah, tá bom. Mas aí você consegue fazer

**Filipe Zonatto Gusson:** A gente não tinha ainda uma definição,

**Tatiana Nogueira:** iso.

**Filipe Zonatto Gusson:** a gente ainda não tinha uma definição completa dos outputs, né?

**Tatiana Nogueira:** Então aí vai, vamos entrar no tecnic case aqui, eh, que eu não entendo, mas vocês me ajudam, tá? Eh, esses da Isonato, talvez você tenha mais conhecimento. O que o time de políticas de motores está fazendo é colocando esses esses dados detalhados dos débitos no incien, certo?

**Filipe Zonatto Gusson:** Uhum. Isso nos outputs que a gente consegue pegar de lá.

**Tatiana Nogueira:** Então aí de lá a gente consegue pegar para pôr direto em user em user.

  
  

### **00:07:53**

  

**Filipe Zonatto Gusson:** se a gente consegue pegar de lá e botar

**Tatiana Nogueira:** Ah, você te desculpa.

**Aurelio Saraiva:** É, então eu acho que eu acho que a gente tem trabalho dobrado aqui, tá? Porque o que acontece, o serviço de AIS, ele consulta diretamente a IPASI, ele não consulta uma política, né? Aí a gente tem a política consultando, eh, fazendo as consultas na API, fazendo um monte de coisa e a gente quer replicar os dados da política para para sendo que quem faz a consulta diretamente os débitos é assets, né? Ou seja, ele não passa por uma política. Eh,

**Filipe Zonatto Gusson:** Ah, mas eu acho que eu acho que eu acho que está

**Aurelio Saraiva:** eu fiquei ficou confuso só esse esse ponto aí.

**Filipe Zonatto Gusson:** pegando da política também. Aurélio, o fez um uma alteração, um fluxo para isso, né?

**Aurelio Saraiva:** Ah, o o do alterou lá,

**Filipe Zonatto Gusson:** buscar isso só falta só

**Aurelio Saraiva:** então, já para pegar direto da política

**Filipe Zonatto Gusson:** falta a gente eh adicionar a lógica em si,

**Aurelio Saraiva:** já.

**Filipe Zonatto Gusson:** né, eh de conversão dos outputs da política pro paraa estrutura de assets.

  
  

### **00:08:56**

  

**Aurelio Saraiva:** OK. Tá. Ah, não. Beleza. Aí eu acho que a gente não tem trabalho duplicado.

**Tatiana Nogueira:** Funciona.

**Aurelio Saraiva:** Aí, aí eu retiro o que eu falei.

**Tatiana Nogueira:** Tá, mas aí funciona. Tá certinho. Então tá.

**Aurelio Saraiva:** Isso precisa ser implementado ainda,

**Tatiana Nogueira:** Então isso aí,

**Aurelio Saraiva:** né? P que

**Tatiana Nogueira:** Zonato, em relação a isso, tá tranquilo. Você então já tem clareza do que precisa ser feito, eh,

**Aurelio Saraiva:** entendi.

**Filipe Zonatto Gusson:** É, eu precisaria de um exemplo de motores,

**Tatiana Nogueira:** já tá em andamento.

**Filipe Zonatto Gusson:** né,

**Tatiana Nogueira:** Precisa do

**Filipe Zonatto Gusson:** para ficar mais fácil.

**Tatiana Nogueira:** quê?

**Filipe Zonatto Gusson:** Preciso de um exemplo de motores, para ficar mais fácil.

**Tatiana Nogueira:** Ah, tá bom. Só que daí isso dep eles não conseguem passar um exemplo pra gente antes de tá implantado lá de tá pronto.

**Filipe Zonatto Gusson:** Acho que não, né? um exemplo real

**Tatiana Nogueira:** Tá.

  
  

### **00:09:41**

  

**Tatiana Nogueira:** Tem alguma outra forma, Auréliia,

**Filipe Zonatto Gusson:** não.

**Tatiana Nogueira:** da gente testar

**Renan Santos:** Deveriam, deveriam conseguir, né, o contrato.

**Tatiana Nogueira:** isso?

**Renan Santos:** É só falar, tipo, output vai ser esse nome, esse nome, tipo, não deveria ter esperar eles implementar para conseguir ter,

**Filipe Zonatto Gusson:** Tá,

**Renan Santos:** né?

**Filipe Zonatto Gusson:** mas tem que eu preciso na estrutura para ver exato como vai tá na estrutura,

**Tatiana Nogueira:** Eu

**Filipe Zonatto Gusson:** né? Não, não é uma questão de nomenclatura, de output, é onde na estrutura eles vão tá, né?

**Tatiana Nogueira:** chamo Fernando.

**Aurelio Saraiva:** É, a precisa pelo menos de um exemplo.

**Tatiana Nogueira:** Tá.

**Aurelio Saraiva:** de de retorno aí assim, nem que seja acordados aí, sabe? Eh, é que eu ainda tenho dúvida ainda para mim a política retornar uma lista de débitos, sabe? Geralmente a gente retorna dados, né? Mas a gente tá falando de uma lista, né? O a gente sabe que o retorno da crio é é sempre flat, né?

**Filipe Zonatto Gusson:** É,

**Aurelio Saraiva:** E aí, se eu tenho E aí,

  
  

### **00:10:30**

  

**Filipe Zonatto Gusson:** e vai ser esse retorno flash.

**Aurelio Saraiva:** se eu tenho 20 débitos de veículo, eu vou ter eu vou ter 300 campos retornando na política.

**Filipe Zonatto Gusson:** Hum.

**Aurelio Saraiva:** Para mim é parece bastante ineficiente esse processo, né? Então eu tenho essa dúvida de de desse contrato, como é que a gente vai gerenciar isso,

**Filipe Zonatto Gusson:** É, vai ser exatamente assim,

**Aurelio Saraiva:** né?

**Filipe Zonatto Gusson:** né? Eh, vai ser justamente o um, posso dizer, se justamente basicamente três campos para cada tipo de de débito, né? Três campos de output. Eu acho que eles mapearam 89 atributos de de output, né?

**Aurelio Saraiva:** para cada débito.

**Filipe Zonatto Gusson:** Tá cada

**Aurelio Saraiva:** Então aí aí para mim isso para mim não não cabe,

**Filipe Zonatto Gusson:** débito.

**Aurelio Saraiva:** tá gente? Porque isso para mim, isso gera um débito técnico, gente, gigantesco. Não tem como dar manutenção nisso,

**Filipe Zonatto Gusson:** Eh,

**Aurelio Saraiva:** sabe? Eh, qualquer alteração da política,

  
  

### **00:11:24**

  

**Filipe Zonatto Gusson:** eu era era até era até uma discussão que eu tava

**Aurelio Saraiva:** a gente vai quebrar esse negócio.

**Filipe Zonatto Gusson:** tendo com o Marcelo Onov sobre isso, porque é bem ruim, né? a gente, tipo, eles, a CLO tem que retornar um campo, sei lá, ele tem que adicionar um campo que nem pode, que pode ser que nem tenha valor, né? Que nem tenha atributo, porque sei lá, se a gente tem, se um veículo tem 20 multas, ele tem que ter 20 atributos lá, né? Com o valor dessas 20 multas. Se o cara tiver 21 multas, eles têm que a CRO teria que adicionar um atributo a mais, né? Então não não é uma lista exatamente, né?

**Aurelio Saraiva:** Tá? Eh,

**Tatiana Nogueira:** É o problema

**Aurelio Saraiva:** eu acho que vamos a gente puxar um outro papo só sobre isso aí, tá? Eh,

**Tatiana Nogueira:** assim.

**Aurelio Saraiva:** troca, vamos puxar um papo aí com Edu rapidinho aí, pessoal de motores também aí,

**Tatiana Nogueira:** Uhum.

**Aurelio Saraiva:** porque não me parece eh saudável isso,

  
  

### **00:12:21**

  

**Tatiana Nogueira:** Eduardo voltou.

**Aurelio Saraiva:** né? Tu é Costa volta hoje.

**Tatiana Nogueira:** Ele voltou.

**Filipe Zonatto Gusson:** Voltou.

**Tatiana Nogueira:** Ah, que bom.

**Filipe Zonatto Gusson:** Voltou.

**Tatiana Nogueira:** Tá bom.

**Filipe Zonatto Gusson:** Так.

**Tatiana Nogueira:** É porque, desculpa,

**Aurelio Saraiva:** Sim.

**Tatiana Nogueira:** Cor só passar aqui, porque assim, eu não vejo uma o time de do banquinho precisa disso separado, entendeu? E aí eu não vejo uma outra solução

**Aurelio Saraiva:** Então, mas é que tá o time do banquinho, tá? Eu eu conversei lá com a Na, a Nai, eu não lembro o nome completo dela, tá? Eh, assim, ela consulta, ela entra, ela não consulta nada do banquinho, tá? Ela simplesmente ela entra na nas API, bota o CPF, a placa do carro, lista os débitos, ela marca esse sim, esse sim, esse sim e clica em pagar. Sabe o que que ela geralmente o que acontece? Existe uns pontos de dúvidas no fluxo que é eh alguns casos, por exemplo, Rio Grande do Norte ou coisas assim, que aí ele precisa só de uma marcação, que aí ela olha na linha do tempo o que que precisa, o que que não precisa,

  
  

### **00:13:21**

  

**Tatiana Nogueira:** É que daí a gente tá incluindo na

**Aurelio Saraiva:** sabe? Isso assim.

**Tatiana Nogueira:** política.

**Aurelio Saraiva:** Então, eh, a gente tá falando de informações muito simples aí assim para para ela assim, não tem nada num banquinho, sabe? O banquinho não tem nada.

**Tatiana Nogueira:** Não precisaria.

**Aurelio Saraiva:** A única coisa que vale no banquinho,

**Tatiana Nogueira:** Ну, ter.

**Aurelio Saraiva:** não é? A única coisa que vale no banquinho, que é o que já tem, é ela pega o valor da dívida, paga o total e imputa no banquinho para falar: "Olha, eh, você tinha, você ia receber 10.000, o valor da dívida que eu paguei é 1500, então você só vai receber eh 8,5." Então,

**Tatiana Nogueira:** Isso. E ela quita, né, essas dívidas. quita, né, essas dívidas.

**Aurelio Saraiva:** isso.

**Tatiana Nogueira:** E aí por isso que eles precisam cada uma, porque quem falava cada dívida ali, cada débito, é o time de formalização, entendeu? Então a política precisa detalhar isso, já que o time de formalização não vai est lá mais para isso,

  
  

### **00:14:11**

  

**Aurelio Saraiva:** Tá.

**Tatiana Nogueira:** entendeu?

**Aurelio Saraiva:** É, só que eu acho que a gente pode pensar em outra forma aqui,

**Tatiana Nogueira:** não resolve.

**Aurelio Saraiva:** porque eh essa questão da política tá me me preocupa, tá? Porque qualquer mudança na política, gente, a gente vai quebrar o fluxo aqui. Qualquer, sabe? qualquer no retorno a gente tem o risco bem alto de de eh rolar BOP porque a o fluxo parou, não conseguimos pagar débito por causa que eh mudou algum alguma alguma informação.

**Felipe Lopes Cuore:** É o grande. E o assim são dois pontos. O banquinho tem que olhar quais débitos que a gente mencionou, porque pode ter débitos que não venceram, eles não vão incluir, porque ela puxa uma AP externa, mas ela vai ter débitos que não venceram. Então ela precisa saber se foi incluído na operação ou não. E dessa, dos 20 outputs que vocês estavam falando, eh, tem casos que não vão entrar. Aí ele vai precisar ler a política, ele vai precisar separar o que que tá vencido, o que que não tá, o que que a gente pode deixar de incluir ou não. Isso que é importante a gente ter, pode ter dado que a gente não vai utilizar, mas a gente precisa que esteja configurado conforme a regra dentro de motores que ele vai sinalizar o vencimento do débito.

  
  

### **00:15:21**

  

**Felipe Lopes Cuore:** A gente precisa saber ler essa informação, senão a gente vai incluir tudo que não tem necessidade.

**Renan Santos:** O problema que a gente tá falando de política é a política que AET vai consumir, né, que é o que o Zonato tava falando ali. AT vai bater numa política ao invés de consultar Zap direto. Esse output da política AC teria que guardar. E aí essa informação de AET que no fim das contas vai pro banquinho lá, né? No final das contas. É, por que que a gente precisa que seja uma política nesse caso aqui?

**Filipe Zonatto Gusson:** Yeah.

**Renan Santos:** Mostrando que AS já bate em em algum fornecedor, não lembro qual a lá direto, por exemplo, por que que tem que passar por uma política nesse caso da dos débitos?

**Aurelio Saraiva:** A a política, ô Renan, assim, eh, não seramente precisaria de uma política, tá? O ponto aqui é que existe algumas regras diferentes, como por exemplo, eh, por exemplo, se alguma coisa vai vencer daqui a daqui a dois dias, três dias, ou, por exemplo, até 9 dias, né, eu tenho que incluir essa dívida, mesmo que ela não seja vencida, tá? Aí tem outro cenário que é, por exemplo, Rio Grande do Norte, que leva muito mais tempo para poder fazer o processo.

  
  

### **00:16:28**

  

**Aurelio Saraiva:** Aí tem uma regra diferente ali para saber se eu encobro.

**Renan Santos:** Então a a política entendi, a política vai bater na nas AP lá, buscar os débits, mas ela não vai retornar tudo que ela pegar,

**Aurelio Saraiva:** Isso. Isso.

**Renan Santos:** ela já vai fazer alguma aplicação,

**Aurelio Saraiva:** A P retorna tudo. Só que aí eu tenho que fazer um filtro dentro dessa P.

**Renan Santos:** tá?

**Aurelio Saraiva:** O que que eu o que que eu vou aceitar ou não.

**Renan Santos:** Isso que a política vai fazer pra gente ali.

**Aurelio Saraiva:** É isso

**Renan Santos:** E aí por isso que a gente tem esse problema que pode vir X campos,

**Aurelio Saraiva:** aí.

**Renan Santos:** pode vir Y campos, dependendo de quando de como vier, porque vai depender de quantos débitos vêm. Essa que é a dificuldade ali de arrumar a estrutura, né? Tá?

**Aurelio Saraiva:** Isso. Mas eu assim, eu só um um outro ponto aqui,

**Filipe Zonatto Gusson:** Так. Yeah.

**Aurelio Saraiva:** tá? Assim, gente, o banquinho ainda não precisa da lista de débitos, tá? Então isso é assim,

  
  

### **00:17:09**

  

**Tatiana Nogueira:** Então, mas é como é que eles vão quitar?

**Aurelio Saraiva:** o banquinho não é que eles acessam diretamente as API,

**Tatiana Nogueira:** Entendi.

**Aurelio Saraiva:** tá?

**Felipe Lopes Cuore:** Mas como eles vão saber o que tá vencido ou não?

**Aurelio Saraiva:** Hã?

**Felipe Lopes Cuore:** Não tem como eles vão saber o que foi incluso na na

**Aurelio Saraiva:** Não, não, não, não. Beleza,

**Felipe Lopes Cuore:** operação?

**Aurelio Saraiva:** mas é que assim, é que são coisas diferentes, tá? Hoje na operação, tá? Eh, é é imputado na na linha do tempo qual que é os débitos que tem que ser informado.

**Tatiana Nogueira:** Isso.

**Felipe Lopes Cuore:** Isso.

**Aurelio Saraiva:** Isso não vale no banquinho quando chega isso não.

**Tatiana Nogueira:** Então, aí a gente vai tirar isso.

**Felipe Lopes Cuore:** Mas ela tem que entrar e ver isso aí.

**Aurelio Saraiva:** Ela tem que entrar e ver em algum local, ela vai ter que entrar.

**Felipe Lopes Cuore:** Então aí é isso que a que a T tá falando.

**Aurelio Saraiva:** Então, mas eu acho que Mas isso tem que tá fora.

**Felipe Lopes Cuore:** A gente precisa mandar essa lista.

**Aurelio Saraiva:** Mas isso tem que tá fora.

  
  

### **00:17:48**

  

**Aurelio Saraiva:** Isso não pode estar no banquinho.

**Felipe Lopes Cuore:** Mas onde que ela vai consultar se a gente não vai mandar informação?

**Tatiana Nogueira:** Esse é o problema, entendeu?

**Aurelio Saraiva:** Isso,

**Tatiana Nogueira:** M.

**Aurelio Saraiva:** isso deveria estar no backofice. A gente deveria construir uma tela no backoffice que lê as dívidas de assets ou o de lap, uma tela ali assim para poder consultar as dívidas. Olha, essa foi marcada, essa foi marcada. Assim, gente, a gente não pode criar dependência com banquinho aqui, tá? Se amanhã eu quiser tirar o banquinho assim,

**Tatiana Nogueira:** Então, Tak. Yeah.

**Aurelio Saraiva:** cara, gente, o banquinho é CD. A hora que eu colocar home, home bate no banquinho, sabe? Aí eu tô colocando o fluxo de débito que tá amarrado ao banquinho, que assim que não deveria existir. Assim, a gente tem a end, tá? que é outra banco que a gente comprou, eh, que simplesmente a gente pode simplesmente amanhã, olha só, eu não quero mais scd, eu quero a bank, onde eu vou ter que reconstruir tudo que tá no banquinho.

  
  

### **00:18:36**

  

**Aurelio Saraiva:** Então, acho que é um ponto importante aqui, a gente não deveria criar dependência com o

**Tatiana Nogueira:** Tá. Por que que a gente foi nesse caminho,

**Aurelio Saraiva:** banquinho.

**Tatiana Nogueira:** Aurélio? Porque teria o esforço de desenvolvimento no portal de operações de uma aba de débitos pro time de formalização continuar fazendo isso e não daria tempo aqui.

**Aurelio Saraiva:** Não, mas é é menor do que é menor do que construir no banquinho,

**Tatiana Nogueira:** Eh,

**Aurelio Saraiva:** Tati. assim, assim,

**Tatiana Nogueira:** é

**Aurelio Saraiva:** dentro do portal de operações, a gente tá,

**Tatiana Nogueira:** melhor.

**Aurelio Saraiva:** a gente tem o nosso backofice todo estruturado ali assim como Iá consegue criar uma tela saí em um dia.

**Tatiana Nogueira:** Ah,

**Aurelio Saraiva:** Enquanto o banquinho a gente tá numa estrutura legada,

**Tatiana Nogueira:** tudo bem.

**Aurelio Saraiva:** uma aplicação que é de crítica, porque assim ela roda outras estruturas relacionadas a a Kad 30 40 é muito regulada,

**Tatiana Nogueira:** Tá.

**Aurelio Saraiva:** sabe?

**Tatiana Nogueira:** É, né?

**Aurelio Saraiva:** A capacidade pra gente criar uma tela ali é muito é muito crítica pra gente.

**Tatiana Nogueira:** A gente tava tentando fugir disso.

  
  

### **00:19:21**

  

**Tatiana Nogueira:** A gente tava tentando fugir desse esforço de desenvolvimento de criar eh duas coisas em paralelo, né? de criar no portal de operações essa estrutura pro time de formalização fazer e também tirar um trabalho manual do time de formalização. Eh, mas eh e aí a solução seria tipo colocar esses débitos direto no banquinho, se não faz sentido, porque daí a gente não teve nenhuma definição técnica disso antes, tá? Estamos tendo agora, beleza? Eh, e aí a gente tava falando, putz, eh, o prazo era hoje, vamos estender pra semana que vem. Eh, mas já tá paraa semana que vem para para questão de top como um todo, incluindo os débitos. Então, assim, acho que a questão é a gente voltar atrás, não ter essa integração com o banquinho que a gente vinha falando e o time de formalização continua fazendo eh essa validação das das regras dos débitos. Então, a gente cria no portal de operações eh uma aba de débitos.

**Renan Santos:** Tá,

**Aurelio Saraiva:** Mhm.

**Tatiana Nogueira:** Eh, daí a gente pode falar rapidinho com a Eca ali se é essa a melhor

**Renan Santos:** mas Tati, só um ponto aí,

**Tatiana Nogueira:** solução.

**Renan Santos:** tá? Eh, não vai, não precisa ter atuação de formalização.

  
  

### **00:20:23**

  

**Renan Santos:** O que,

**Tatiana Nogueira:** Tá bom. Só fica lá a informação,

**Renan Santos:** o que teria seria o e ele vai sub isso substituiria o que hoje vai na linha do tempo,

**Tatiana Nogueira:** a gente consegue p automático. Tá bom.

**Renan Santos:** que é a lista já certa do que que tem que ser pago ou não.

**Tatiana Nogueira:** Tá.

**Renan Santos:** Então, a gente só

**Tatiana Nogueira:** E aí falando do aí falando do Fernando aqui, né, Fernando, obrigada por ter entrado. Então, a política continua do jeito que tá, que eles estão fazendo, fazendo eh fazendo as consultas específicas também. A questão é que a gente vai consumir de assets para pôr no portal de operações ali quais são esses débitos e aí o time de BSP continua consumindo de lá para fazer os pagamentos. É isso, né? Não, não mexe nada na política.

**Aurelio Saraiva:** e tal, mais ou menos, tá?

**Tatiana Nogueira:** M.

**Aurelio Saraiva:** Eh, assim, para mim tem um risco muito grande da gente que tá usando a política para consumir dados em asset ali de uma estrutura flat, tá? assim, a gente vai criar um negócio que vai quebrar logo logo em produção. Então assim, para mim isão funciona porque assim, política, política foi feita para tomar decisão, decisões e não para consultar dados.

  
  

### **00:21:24**

  

**Aurelio Saraiva:** A gente tá usando ela para consultar dados, para fazer enriquecimento, sabe? Uma coisa é a gente consultar decisões, né? Eh, e outra coisa é a gente consultar dados, né? Então, assim, eu acho que a gente tá misturando algumas coisas aqui para mim. né? Eu acho que talvez a gente tenha que fazer um misto de de alguma de algumas soluções. Se a política tem que tomar alguma decisão e que ela retorna, talvez, por exemplo, qual que é o ID dos do dívidas, no máximo o ID das dívidas que que deveria ser paga e asset ele vai bater nas API e vai só vincular o que precisa. Por quê? Porque senão a política vai ter que retornar 1 milhão de campos ali, gente. Toda vez que eu precisar colocar um campo a mais, isso vai quebrar qualquer integração que a gente fizer, sabe? E aí é vai rolar um incidente e a gente não vai saber onde é que tá até descobrir que foi alguém lá em Motores mudou algum parâmetro na política que

**Renan Santos:** Pô, eu ia sugerir algo parecido, mas eu tinha uma dúvida em relação a isso.

**Aurelio Saraiva:** quebrou.

  
  

### **00:22:18**

  

**Renan Santos:** Tipo, eh, a concordo que a política deveria tomar sua decisão. Eh, na minha cabeça, talvez AIT poderia asset mesmo buscar, né, o os dados e a política consumir de só para tomar decisão do que que vai, o que que não vai.

**Aurelio Saraiva:** Mhm.

**Renan Santos:** Mas o do jeito que você falou teria as duas coisas, né? Eh, política bateria e asset bateria. Nesse caso a gente teria cash, né? Não teria um custo,

**Aurelio Saraiva:** Угуm.

**Renan Santos:** até a dúvida do do Felipe ali, não teria um custo adicional, né? Eu estaria batendo na mesma mesma requisição ali, que acho que daí funcionaria da política bate lá, faz a consulta na ZAPI. Eh, só que ao invés de trazer o retorno detalhado para asset consumista como ticut guardar, ele só traz o retorno do que é necessário. Eh, ID que você falou, né? Acho que vai ter o ID, um ID por dívida lá, por exemplo, e asset só a o Asset só usaria esse ID, né, para poder buscar e armazenar. Acho que é um caminho melhor, porque daí a política toma decisão. Só fico na dúvida se a política ainda bateria nas AP ou se ela consumiria isso de no futuro, sabe?

  
  

### **00:23:22**

  

**Renan Santos:** Para agora,

**Aurelio Saraiva:** Aham.

**Renan Santos:** para agora eu tô falando no futuro porque para agora teria que ser um driver,

**Aurelio Saraiva:** Sei.

**Renan Santos:** não, não vai dar tempo. Não vai ter como fazer isso a tempo, né? Mas se no futuro não seria o ideal, sabe?

**Aurelio Saraiva:** Eh, podemos podemos pensar aí. Mas a a e aí vê como é que como é que a gente pode desenhar esse esse fluxo, setup, mas a questão do cash, tá, para para Zap é que assim, a gente não precisa bater na criar o Zapay, a gente consegue bater na Zap diretamente.

**Renan Santos:** Só teria o filtro, né? A gente talvez guardaria guardaria transformações sem o filtro da da regra,

**Aurelio Saraiva:** É porque assim porque sim,

**Renan Santos:** né?

**Aurelio Saraiva:** porque se eu bater se eu bater na se eu bater na ZPI diretamente via crio, eu eu tenho o mesmo problema da política. Ele vai me retornar os dados flat, sabe? Não retornar os dados estruturados.

**Renan Santos:** Mas se for os dados flat, desculpa, Felipe,

**Felipe Lopes Cuore:** M.

**Renan Santos:** só um ponto. Se for os dados flat só com os ids, não é não é tão problemático.

  
  

### **00:24:19**

  

**Renan Santos:** Eu não preciso ter um campo placado, né?

**Aurelio Saraiva:** Isso é, então o o que a gente pode reduzir o impacto da da dos problemas é retornar o ID só agora e não os dados completos, né? Por quê? Porque aí é a política me retorna o ID, né? E e asset, né? Consulta as AP diretamente VIPI, né? E fazete só com os ID que retornando da política,

**Renan Santos:** Tá? É,

**Aurelio Saraiva:** entendeu?

**Renan Santos:** o único ponto é como que ele vai retornar de se ele consegue retornar esses num campo só, se a gente consegue fazer um um flat ali de, sei lá, tipo um campo de Jonado, sabe? Eh, ou se teria que ser um para cada. For para casa, a gente ainda tem parcialmente o mesmo problema, que eu posso ter um ou 20, por exemplo.

**Aurelio Saraiva:** Sim. É, dá pra gente ver como é que retorna isso aí. Aí o time do motor pode ajudar, gente.

**Felipe Lopes Cuore:** Tati, eh, por que que você não cria uma tarefa,

**Aurelio Saraiva:** Flip.

**Felipe Lopes Cuore:** duas tarefas do crio, crio cliente, crio garantia?

  
  

### **00:25:17**

  

**Felipe Lopes Cuore:** Aí quando eu vou retornar aos débitos, é, é, é como se fosse um cliente que não é isento, um cliente de renda, que precisa analisar. O time de formalização vai abrir o crio e vai colocar a informação que precisa, que já tá no arquivo, ele vai colocar no portal de operações. E aí você não precisa de desenvolvimento, que eu acho que assim,

**Tatiana Nogueira:** É, mais

**Felipe Lopes Cuore:** é só uma tarefa em que o analista vai pegar o que ele tá vendo na tela e vai colocar no portal. Eh, e aí lá na frente a gente pensa em automatizar, porque eu acho que quando vocês chegarem também para no portal de operações paraas outras áreas, você vai precisar ter uma análise do crio para cliente e uma análise do crio para pra casa do cliente, né? Acho que para Rumo,

**Tatiana Nogueira:** É,

**Felipe Lopes Cuore:** por exemplo.

**Tatiana Nogueira:** eu só não tô querendo misturar as coisas, sabe? Mas eu eu ia fazer uma provocação parecida com ele. Eh, porque daí, Auréli, acho que a gente tem que sair daqui nos últimos 4 minutos com uma clareza. Assim, o Fernando tá trabalhando nessa política já algumas vezes, né, mexendo algumas coisas.

  
  

### **00:26:11**

  

**Tatiana Nogueira:** Então, acho que é importante a gente ter uma definição do que que vai fazer com a política. E o zonato também, coitado, né? a gente nesse vai, vem, eh, fica mudando como que vai ser a solução. E aí eu não sei se é mais, eu entendo que tem essa solução de automação ali, eh, pra gente já colocar mexer na política, ter no portal de operações já trazendo esses débitos e tal, mas eu não sei se pelo tempo e falta de indefinição, se não seria mais simples a gente ir num caminho agora do que o Couro falou, já que vai ter que criar mesmo portal de operações de débitos, a gente cria ali a o ambiente para eh saber quais são os débitos específicos e cria uma tarefa também pro time de formalização. falar quais são esses débitos. E aí na política é só a política que já está pronta ali, no meu ponto de vista, sem ter as consultas específicas. E aí em paralelo, a gente fecha aqui com você, Aurélio, esse escopo eh ideal e talvez não seria nem o time de estruturação fazendo aqui. Daí eu já combino com o Renan de priorizar pelo time de orquestração,

**Aurelio Saraiva:** M.

**Tatiana Nogueira:** né, a evolução disso, essa automação, que daí vai ter que ter mais alguma mexida na política e também nessa nessas conexões.

  
  

### **00:27:20**

  

**Tatiana Nogueira:** Faz sentido para vocês? Só paraa gente sair do lugar.

**Aurelio Saraiva:** Uhum.

**Tatiana Nogueira:** Yeah.

**Aurelio Saraiva:** É, eu eu ia sugerir um negócio talvez um pouco mais simples pra gente sair aqui, eh, pelo menos colocar no ar essa parte deito, né, enquanto a gente pensa que eu acho que a gente tem muita dúvida com solução aqui ainda, tá? Acho que a gente vai resolver nessa nessa reunião aqui. Eh, assim, a política já tá feita, né? Ou seja, ela retorna o as informações. O que que eu tiraria nesse momento aqui? Asset da jogada, tá? Eh, eu traria alguma solução paliativa que é aí o Renan não vai gostar. Eu nem eu vou eu gostaria desse dessa solução, que é a gente consumir os dados da política e escrever na linha do tempo do da solução ali, como acontece hoje, já sabe os débitos ali, só confirmando ali, eh,

**Tatiana Nogueira:** Isso. A gente pega da política,

**Aurelio Saraiva:** porque

**Tatiana Nogueira:** coloca no portal de operações que é a política compi e aí o time de formalização vai lá da o da Bot com as regras específicas em incremento que precisar.

  
  

### **00:28:21**

  

**Tatiana Nogueira:** M.

**Aurelio Saraiva:** é essa seria uma solução, tá? E por que isso? Tá? É que me preocupa a gente conectar, fazer uma política, tá? Que vai retornar todos os débitos e eu vou consultar isso lá em assets e eu tenho que mapear um monte de campo flat para poder fazer o processo.

**Tatiana Nogueira:** Não.

**Aurelio Saraiva:** Aí eu tenho outra solução que aí é eh OK, aí a política retorna só os ID, aí a gente vai ter que reescrever novamente a ID, a a política, porque ela não vai ela ter que mudar a política novamente e aí vai ter que mudar a implementação em cito também. Então, eh, eh, eu não sei como é que tá o tempo aí, se o quanto que a gente quer colocar rápido esse esse processo aí, tá? Vai lá, Renan, xinga

**Renan Santos:** Eh,

**Aurelio Saraiva:** aí.

**Renan Santos:** você tá indo por um caminho automático ainda, né? A política ainda vai tomar as decisões ali. Eh, se for esse o caso, eu já focaria numa tela mesmo, tá? tela para listar débitos ali, porque essa as as informações não vão mudar muito. É uma tabela basicamente uma tabela,

  
  

### **00:29:11**

  

**Aurelio Saraiva:** Угуm.

**Renan Santos:** cada linha é um débito, as colunas são, sei lá, os campos que a gente tem ali, não sei quantos campos são por débito, se for possível mensurar campos eh repetidos ali, né, já daria para criar uma telinha mesmo, ao invés de colocar na linha do tempo, tá? Porque além do tempo que a gente tem aquele notas, ele é bem menos estruturado do que a linha do tempo do MDO. ele é menor, ele tem um ele é, enfim, eh, não sei como ele vai pegar a formatação ali, se dá para fazer bem feitinho, então vai dificultar um pouco para ter algo mais estruturado, tá? Ele foi feito para coisas mais curtas, então ah, eu já focaria numa tela, poderia puxar uma tela. O trabalho vai ser quase o mesmo, eh, porque eu vou ter que mapear o o output de qualquer forma para poder colocar, estruturar para mudar na linha do tempo. Eu já faço isso numa tela já com uma tabelinha um pouquinho mais organizado, tá? Mas dá para fazer assim. Aí eu só ia comentar que eh questão de prazo daí, tá? Principalmente se a gente for puxar aqui, puxar aqui em orchestration, eh beleza, é simples, tá?

  
  

### **00:30:16**

  

**Renan Santos:** Mas vai tomar aí uns dois, três dias que a gente não vai focar em alguma outra demanda que a gente ficaria. Então é só para cuidar

**Aurelio Saraiva:** É cal que você vai focar em dois,

**Renan Santos:** disso.

**Aurelio Saraiva:** três dias e a gente volta pra política. Talvez fazer a política corretamente e salvar diretamente asset e fazer a tela já, né? Claro, é um pouco

**Renan Santos:** É porque, mas é que a mesma dificuldade que o Zonat vai ter ali de entender quais são os outputs,

**Aurelio Saraiva:** maior.

**Renan Santos:** a gente vai continuar tendo, porque eu preciso uma peça esses outputs para colocar na tela.

**Aurelio Saraiva:** Sim.

**Renan Santos:** Eh, então o trabalho vai ser o mesmo. Acho que a vantagem, por mais que eu gaste o mesmo tempo, é que eu não vou eh estruturar asset de uma forma que depois eu tenho que mudar, que asset é pior eu fazer alteração do que só no backs.

**Aurelio Saraiva:** Uhum.

**Renan Santos:** Então ainda ainda vejo a vantagem de fazer algo parcial, tá?

**Aurelio Saraiva:** Tá, entendi.

**Renan Santos:** Mostrando que já vai ser automático,

**Aurelio Saraiva:** Não,

**Renan Santos:** tal.

**Tatiana Nogueira:** Eu também

**Aurelio Saraiva:** não, faz sentido, tá?

  
  

### **00:30:56**

  

**Aurelio Saraiva:** Faz sentido.

**Tatiana Nogueira:** concordo.

**Aurelio Saraiva:** R. Eh, bom, se, se conseguir encaixar isso aí para mim,

**Tatiana Nogueira:** É,

**Aurelio Saraiva:** OK também,

**Tatiana Nogueira:** a única coisa que é assim,

**Aurelio Saraiva:** tá?

**Tatiana Nogueira:** eu tinha cogitado já, Renata, a gente fazer pelo time de orquestração, tirar isso do time de estruturação, porque a gente tá cobrindo aqui um, ia pedir uma ajuda, ajuda não, né? sei lá, ia colocar no lugar certo. Eh, mas assim, o Zonato, acho que você tá dedicado para isso só agora, né, Zanato, para essa parte de débitos ou você tá tocando alguma outra coisa?

**Filipe Zonatto Gusson:** Não,

**Tatiana Nogueira:** Porque a gente poderia ver inerção,

**Filipe Zonatto Gusson:** algumas coisas de não de ser

**Tatiana Nogueira:** eh, acquisition lá, né? Ah,

**Filipe Zonatto Gusson:** mãe e uma juração,

**Tatiana Nogueira:** CCB mãe ficou para você,

**Filipe Zonatto Gusson:** né?

**Tatiana Nogueira:** tá? Então vamos se organizar para fazer esse paliativo, Renan, com o time de orquestração, porque, por exemplo, o Gustavo, ele tá liberando da parte de vistoria, ele pegou super rápido o contexto do portal de operações, de repente a gente pede uma força para ele.

  
  

### **00:31:50**

  

**Tatiana Nogueira:** Eh, eu já junto aqui com a Érica, cria esse e aí junto com Dalton e com Ori, só para mostrar a proposta ali do que vai ser bem basiquinho, tá Dalton? Pensei tipo uma aba de débitos e lá com campo para vocês poderem detalhar.

**Dalton Concencio:** Se for uma tela já similar ao que vem no crio,

**Tatiana Nogueira:** Eh,

**Dalton Concencio:** é tranquilo,

**Tatiana Nogueira:** pois

**Dalton Concencio:** até porque aqui do nosso lado a gente tem analistas que olham para algumas

**Tatiana Nogueira:** é.

**Dalton Concencio:** automações da tela, por Java, por Python,

**Tatiana Nogueira:** Uhum.

**Dalton Concencio:** exatamente para evitar esse processo mais manual. Então, meio que sendo uma tela clean,

**Tatiana Nogueira:** Tá bom.

**Dalton Concencio:** a gente já conseguiria também ajustar isso do nosso lado para evitar

**Tatiana Nogueira:** Tá. E aí, eh, só ia perguntar uma coisa, Renan, a gente ainda precisa do exemplo lá de débito do Fernando para da política para conseguir testar, certo?

**Renan Santos:** precisa. Seria bom também, Delta,

**Tatiana Nogueira:** Tá.

**Renan Santos:** se tiver um exemplo desse output,

**Aurelio Saraiva:** Sim,

**Tatiana Nogueira:** Ah,

**Renan Santos:** puder mandar um PDF ali desse output de da Crivol pra gente ver o que a comentou da tabela que vem da

  
  

### **00:32:40**

  

**Tatiana Nogueira:** é sim. É, eu tô com uma coisa na cabeça, mas é melhor você mandar mesmo.

**Renan Santos:** cria.

**Tatiana Nogueira:** Vai, que eu tô com uma coisa diferente.

**Aurelio Saraiva:** gente, eu preciso ir para outra,

**Tatiana Nogueira:** Eu tô Vai lá,

**Aurelio Saraiva:** tá?

**Tatiana Nogueira:** vai lá.

**Aurelio Saraiva:** Valeu,

**Tatiana Nogueira:** Obrigada,

**Aurelio Saraiva:** gente.

**Tatiana Nogueira:** Aurélio.

**Aurelio Saraiva:** Tchau.

**Tatiana Nogueira:** A gente vai se falando aí.

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Ô,

**Tatiana Nogueira:** Então, você consegue Uhum.

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** consigo ficar aí?

**Tatiana Nogueira:** você consegue dar um exemplo pra gente? Eh,

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Consigo.

**Tatiana Nogueira:** dá

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Deixa eu só ver se eu entendi aqui o o que ficou comado.

**Tatiana Nogueira:** para

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Eh, a gente vai pelo menos paliativamente seguir com o que a gente tinha acordado antes, certo?

**Tatiana Nogueira:** isso.

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Perfetto.

**Tatiana Nogueira:** Eh, a gente vai, só que daí assim, a gente ainda não vai automatizar isso, entendeu?

  
  

### **00:33:12**

  

**Tatiana Nogueira:** Então ainda a gente a gente vai criar estrutura no portal de operações pro time de formalização olhar lá o que a política falou que precisa ser quitado. E aí eles só vão dar um double check ali na nas consultas eh específicas ali para acrescentar por escrito, ó. Então quita esse, esse, esse, né, que é o que eles fazem hoje. Mas a gente já vai andar em paralelo paraa evolução disso, que é tipo como é que eu automatizo, eu tenho que estar ems, como que vai consumir a política. Aí se o Aurélio vai ajudar a gente a desenhar melhor e aí eu te envolvo, porque o que você já criou hoje já funciona pra gente. A gente só precisa de um exemplo ali para validar, digamos assim, digamos assim, não, só precisa validar. E aí esses incrementos que você tá fazendo,

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Tá.

**Tatiana Nogueira:** a gente vai fazer na sequência, mas eh vamos alinhar primeiro com Aurélio o

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Tá bom.

**Tatiana Nogueira:** formato é com

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Esse exemplo que vocês precisam é com débitos, indébitos.

**Tatiana Nogueira:** débetas.

**Dalton Concencio:** comb.

**Renan Santos:** O exemplo,

**Dalton Concencio:** Mas aí então Fernando manda,

  
  

### **00:34:11**

  

**Renan Santos:** o exemplo é do desculpa,

**Dalton Concencio:** eu não preciso mandar, né?

**Renan Santos:** tô falando por cima.

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** SL

**Dalton Concencio:** É a mesma coisa, né?

**Renan Santos:** Pode,

**Dalton Concencio:** Porque o arquivo que eu vou gerar aqui seria o mesmo que o Fernando

**Tatiana Nogueira:** Ah, a mesma coisa.

**Dalton Concencio:** lá.

**Tatiana Nogueira:** Mas

**Renan Santos:** é diferente porque o o Fernando vai filtrar lá teoricamente, né? Eh, mas ainda assim a nomenclatura pode ser que mude, pode ser que você receba com o nome de Fernando de outro.

**Tatiana Nogueira:** é melhor.

**Renan Santos:** É mais para por isso que tem que ser exatamente o que ele vai retornar lá.

**Dalton Concencio:** Beleza,

**Tatiana Nogueira:** É.

**Renan Santos:** A gente tem que receber.

**Dalton Concencio:** eu vou pedir o time para pegar um um recente aí. M.

**Renan Santos:** Boa aí, Fernando. É, cara, contratinho de retorno ali, que que vai ser retornado da política. E eu tô entendendo que varia bastante.

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Tá.

**Renan Santos:** Tem que entender os cenários, cara. Tipo, ah, qual que é o pior cenário? Sei lá, vou ter, vocês falaram de 89 campos, você sempre 89,

  
  

### **00:34:51**

  

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Ah,

**Renan Santos:** qual campo é opcional, não é? Mas esse tipo de coisa,

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** tá

**Renan Santos:** se pode ter mais, pode ter menos. se output pode vir com mais ou menos,

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** bom.

**Renan Santos:** por exemplo, campus em algum momento ou se ele sempre vai vir com todos, só que vazio. Mas tem essa

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Tá. Ainda hoje eu te mando. Pode ser?

**Renan Santos:** visão.

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** que eu ainda preciso escrever o nome de cada output. Dos quatro eu já tenho somalizado, só que os outros 89 ainda não

**Tatiana Nogueira:** Tá,

**Renan Santos:** Boa.

**Tatiana Nogueira:** eu vou,

**Renan Santos:** Aí a gente tem outro papo.

**Tatiana Nogueira:** eu mando no

**Renan Santos:** A gente tem outro papo. 10:30, Fernando.

**Tatiana Nogueira:** canal.

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** tenho.

**Renan Santos:** Aí a Tati é bom que ela participe porque tem a gente tem essa questão aí que é para semana que vem da dos campos.

  
  

### **00:35:24**

  

**Renan Santos:** Eita. Talvez a gente possa se organizar para fazer ao longo da semana, mas tem aquele outro ponto que a gente tava conversando na trad lá,

**Tatiana Nogueira:** Uhum.

**Renan Santos:** Fernando, que talvez a gente tenha que priorizar da de first low ainda para poder liberar o aqueles campos de restrição de isenção.

**Tatiana Nogueira:** É isso que daí isso. São os outros perfis de vistoria,

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Uhum.

**Tatiana Nogueira:** renda, residência. Mas daí a gente fala na outra agenda e aí a gente organiza a prioridade aqui, tá, Fernando? Eh,

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Tá bom.

**Tatiana Nogueira:** e aí, Zonato, vou deixar você falar, mas então eh, sai do do escopo de estruturação e reestruturação, ter que evoluir essa parte de débitos. Eu só preciso alinhar com você e o Renan o que que foi feito, se tem alguma coisa mais para pra gente não deixar nenhuma perninha voando.

**Filipe Zonatto Gusson:** É isso que eu ia questionar. O que que vai acontecer com o que foi feito, né? Tecnicamente não tá em produção isso,

**Tatiana Nogueira:** Acho que não

**Filipe Zonatto Gusson:** né?

  
  

### **00:36:11**

  

**Filipe Zonatto Gusson:** Ainda tá, ainda tá em revisão, mas a Valéria tava conduzindo essa parte que basicamente eh receber eh fazer um processamento da

**Tatiana Nogueira:** perde.

**Filipe Zonatto Gusson:** política e consultar de assets, né? quer dizer, fazer assets, processar os débitos da política, né, e inserir o retorno na Lap. A gente precisa saber o que vai acontecer com isso,

**Renan Santos:** Boa.

**Filipe Zonatto Gusson:** né?

**Renan Santos:** Minha minha sugestão para desculpa.

**Filipe Zonatto Gusson:** Eu acho que a gente vai ter que dar uma força. Eh, é, a gente acho que vai ter que dar uma força de qualquer jeito pro time que for fazer, porque a primeiro a gente, a nossa esteira é não é a mesma de forow, né? É uma esteira diferente e tem que definir bem os comportamentos ali,

**Tatiana Nogueira:** B

**Filipe Zonatto Gusson:** né?

**Renan Santos:** É isso que eu ia comentar, tá? A questão de colocar os débitos ali no no É que essa parte de cara, minha sugestão é a gente dar um passo atrás e puxar uma discussion lá de novo do que tem que ser a estrutura de dados, eh, e forçar o Aurélio e o cara a participar.

  
  

### **00:37:06**

  

**Renan Santos:** Porque é a visão dele no fim das contas que vai vai seguir ali. Por mais que a gente seja time aqui, cara, como a gente tá com muito escopo agora, é lá person, vários, talvez a gente demore para eh interagir lá, tá, na discussão sobre, mas entendo que o Aurélio tem que participar e bater e dar a definição dele ali do que que é do que que vai ser essa estrutura

**Tatiana Nogueira:** Perfeito.

**Renan Santos:** de Eh, mas isso fica para depois.

**Tatiana Nogueira:** É isso.

**Renan Santos:** A gente mantém essa discussão em paralelo, mas ele fica para depois.

**Tatiana Nogueira:** Então a gente vai seguir dois caminhos, né? essa parte de no portal de operação estruturar que a gente já vai fazer pelo time de orquestração,

**Renan Santos:** Eh,

**Filipe Zonatto Gusson:** Ah.

**Tatiana Nogueira:** mas tem essa questão da automação e aí tem esse ponto que o Zonato falou que tipo o top a gente que tem o domínio em estruturação, reestruturação, então talvez a gente sentar juntos mesmo,

**Renan Santos:** mas, mas a minha a minha visão a gente muda ali,

**Tatiana Nogueira:** mas antes

**Filipe Zonatto Gusson:** Угу.

**Renan Santos:** Tati, a gente vai criar uma assim, vai criar a atuação deles ainda,

**Tatiana Nogueira:** é

**Renan Santos:** tá? Mas qual que é a minha minha percepção?

  
  

### **00:37:53**

  

**Renan Santos:** a gente vai criar um step novo, por exemplo. Eu não sei se é o que vocês fariam lá para top,

**Tatiana Nogueira:** Uhum.

**Renan Santos:** né, com uma step nova, mas a gente pode criar uma step nova que seja mesma nomenclatura para Top La Low. Eh, e essa step vai, a gente mesmo gerencia aqui pelo Alpest Lain lá que já gerenciou o restante,

**Filipe Zonatto Gusson:** Sì.

**Renan Santos:** para ele acionar política. Ele aciona política. E a questão do backoffice é que tem um problema nessa estrutura que a gente não pensou ainda, que o Aurélio falou, porque eu não tenho onde que guardar. O backofice tem que ter essa informação guardada em algum lugar.

**Filipe Zonatto Gusson:** na lápis,

**Renan Santos:** Então, se eu colocar na lápou, colocar em asset errado,

**Filipe Zonatto Gusson:** Sì.

**Renan Santos:** tem o mesmo problema, porque eu vou vou vou modificar uma uma estrutura que depois eu tenho que que refazer. Eu vou eu vou ver com ele assim que ele que que ele sugere,

**Tatiana Nogueira:** É isso que eu sugeria, Renel. Vamos tentar eu, você e o Aurélio fechar esse escopo ali.

**Renan Santos:** porque

**Tatiana Nogueira:** Daí a gente eh por enquanto na aqui, Zonata, a gente deixou um hold essa essa tesca com o time e aí à tarde a gente já traz alguma solução.

  
  

### **00:38:50**

  

**Tatiana Nogueira:** Vamos falar ali às 2as da tarde, de repente, Renan, que vagou a nossa agenda, a gente chama o Aurélio e tenta fechar esse escopo aí.

**Renan Santos:** pode ser Dalton.

**Tatiana Nogueira:** Você quer que você quer que te coloque,

**Filipe Zonatto Gusson:** Se se vocês eram,

**Tatiana Nogueira:** Zonato ou você prefere que a gente chegue no escopo?

**Filipe Zonatto Gusson:** eu acho Não acho que pode me incluir, porque daí eu tenho a noção do que a gente já fez,

**Tatiana Nogueira:** Tá,

**Filipe Zonatto Gusson:** porque a gente já fez em Alcut Lons a questão do débito de inqu, né, para pro que tá ativo.

**Tatiana Nogueira:** tá, eu vou colocar o Eduardo também,

**Filipe Zonatto Gusson:** tava incrementando.

**Tatiana Nogueira:** já que ele voltou.

**Renan Santos:** Boa. Eu ia pedir, Dalton,

**Filipe Zonatto Gusson:** О.

**Renan Santos:** um exemplo de mensagem da do tempo também, cara, o que vocês colocam lá, porque era a ideia original do Aurorélio vai ter que ser, tá? a gente não tem de guardar o restante dos dados para criar uma estrutura fixa. Então a gente vai ter que guardar na nota porque ele fica armazenado num lugar específico.

**Tatiana Nogueira:** Tá

**Renan Santos:** Vai ser uma nota igual igual lendo do tempo.

  
  

### **00:39:36**

  

**Dalton Concencio:** Beleza.

**Tatiana Nogueira:** bom.

**Renan Santos:** Vai ser uma nota lá naquele aba aba notas que acho que você já já viu ali. e com essa estrutura de dados, eh, qualquer coisa a gente adapta para ela poder caber,

**Dalton Concencio:** Sim,

**Renan Santos:** porque imagino que vai ser um pouco maior, né, a mensagem do que as que a gente tem lá hoje, que é só uma linha e duas

**Dalton Concencio:** é,

**Tatiana Nogueira:** fechado.

**Dalton Concencio:** provavelmente.

**Renan Santos:** linha.

**Dalton Concencio:** Beleza, combinado.

**Filipe Zonatto Gusson:** Mas, ô, mas ô Rena, só, só mais um ponto. Em algum momento o débito veicular, os débitos veiculares, mesmo que sumarizados, eles vão ter que aparecer na LAP, né? Porque é da lá que eh contracts extrai esses dados e preenche pro b envia pro banquinho depois,

**Renan Santos:** As as duas formas são possíveis, cara. A gente normalmente coloca um identificador,

**Filipe Zonatto Gusson:** né?

**Renan Santos:** né? Assim como a gente não coloca dados de asset, dados de pricing, eu não precisaria colocar os dados do débito. Eu precisaria ter um identificador que contra que possa buscar lá em asset daí com esse identificador esses débitos.

  
  

### **00:40:28**

  

**Renan Santos:** ter que ter essa estrutura para lá, mas pelo que eu entendi do Aurélio que ele falou que dá para ter uma parte resumida na lap e aí o detalhe fica em no futuro, né? Mas acho que a princípio se a gente colocar

**Filipe Zonatto Gusson:** na lap pode ser a sumarização completa,

**Renan Santos:** nas É,

**Filipe Zonatto Gusson:** né?

**Renan Santos:** então, mas como como a ideia de banquinho consumir essa informação, o Aurélio barrou, não tem muito porque tá na lápis, ninguém vai consumir essa informação da Lápsa agora, pelo menos.

**Filipe Zonatto Gusson:** Não, mas aqui o banquinho precisa saber um valor, né? O banquinho precisa de um valor. Ele precisa saber que existe valor de débito extra, que é o que o banquinho conhece como débito extra, né? Que são os débitos eh veiculares. Ah, isso alto já faz, consignado já faz. H, home,

**Renan Santos:** de mandar para eles lá,

**Filipe Zonatto Gusson:** não,

**Renan Santos:** mandar pro banquinho.

**Filipe Zonatto Gusson:** mas de mandar pro banquinho dizendo: "Ó, esse contrato aqui tem débitos extras". Que é justamente o que a Tát tava falando, que aparece o card lá pro pessoal da formalização da BSP dizendo,

  
  

### **00:41:26**

  

**Renan Santos:** Tá

**Filipe Zonatto Gusson:** "Ó, vocês precisam ir na ZAPI eh, pagar esses eh esses débitos, né?" O banqu,

**Renan Santos:** boa. Nesse

**Filipe Zonatto Gusson:** isso isso já tem no banquinho, né? Portanto, o Aurélio comentou sobre isso,

**Renan Santos:** caso,

**Filipe Zonatto Gusson:** mas o banquinho precisa saber que tem débito débito veicular, não necessariamente débito veicular, né, mas débitos extras, né, pro banquinho é débitos extras. É um campo só sumarizado com valor somado, né?

**Renan Santos:** boa. É, acho que vale então a gente se alinhar certinho ali, porque a dá para colocar na AP mesmo assim, do jeito que a gente fez ele, sem passar por Russs, que é se tiver um campo, por exemplo, com o resumo, com esse valor que você falou, valor sumarizado ali, a gente pode usar esse campo e guardar na lápis e um campo da lápis também pode estar no scopo, só que tem que tá claro que isso precisa ser feito só pra gente quando a gente for puxar aqui dentro que tipo, ah, beleza, tal informação, tal, tais campos ali do output, a gente vai colocar numa nota na linha do tempo, porque é onde a pessoa vai ler lá depois para pagar tal informação, tem que tá na Lap enviar para enfim para conta poder enviar para lá.

  
  

### **00:42:27**

  

**Renan Santos:** Mas assim, cara, podia não estar na Lap, podia estar em asset, só que a asset teria que ter essa estrutura para contra te buscar lá a partir de um ID, sabe? Hoje acho que caminho mais fácil daí é pela LP, porque daí a gente não modifica o AC agora. Foi mal, FR.

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Deixa tirar uma dúvida que eu lembrei aqui só para ver se ainda se mantém esse ponto. Ô, Tati, aquele output além desses, de todos esses os quadros somarizados, lembra daquelas regrinhas que eu ia te falar? Se era, deixa eu abrir o card aqui, se era dos estados restritivos ou se era de débitos vencidos. Isso se mantém ainda?

**Tatiana Nogueira:** vai se manter, mas acho que não para solução paliativa de agora, porque daí o time de formalização que vai fazer essa consulta, tipo, não para essa semana, mas paraa próxima, provavelmente, sabe? Eh, eh, eu posso te dar essa resposta à tarde, porque daí eu vou falar com Aurélio e aí pode ser que a gente chegue numa solução que a gente vai falar:

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Entendi.

  
  

### **00:43:25**

  

**Tatiana Nogueira:** "Putz, não, vamos direto pra solução consumindo da política". Então, eh, eu prefiro alinhar com tecnicamente hoje à tarde e te responder,

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Pode ser.

**Tatiana Nogueira:** tá bom? E aí vai ter essa outro papo agora de manhã que é um item prioritário.

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Tranquilo.

**Tatiana Nogueira:** Então, tipo, eh, provavelmente você vai dar uma segurada mesmo nessa parte de débitos e para liberar a vistoria, renda e residência.

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Tá bom.

**Tatiana Nogueira:** Vai lá,

**Dalton Concencio:** Eu só ia complementar que os estados retritivos agora é só Rio Grande do Norte

**Tatiana Nogueira:** Renos.

**Dalton Concencio:** e Mato Grosso do Sul.

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Minas Gerais cai

**Dalton Concencio:** Então um pouco mais é que é que na verdade Minas Gerais ele não vem nada,

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** fora.

**Dalton Concencio:** então tipo a gente não trata como restritivo porque na verdade é um problema de de dado das API, né? Pode ser que em algum momento ele volte, mas a gente pode falar mais o detalhe.

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Tá bom,

**Dalton Concencio:** Qualquer dúvida você me fala,

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** fechou.

**Dalton Concencio:** tá bom?

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Agora sim eu vou

**Tatiana Nogueira:** Boa também.

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** sair.

**Tatiana Nogueira:** A gente vai se falando hoje ao longo do dia,

**Dalton Concencio:** Beleza,

**Tatiana Nogueira:** eu mando lá no canal pra gente se atualizar também. Obrigada,

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Beleza.

**Dalton Concencio:** combinado?

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Valeu,

**Tatiana Nogueira:** gente.

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** pessoal.

**Dalton Concencio:** Pronto.

  
  

### **A transcrição foi encerrada após 00:44:37**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr