# **✍️ Notas rápidas**  

***avalie a nova guia "Notas rápidas"*** *respondendo a uma* [*pesquisa curta*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=sd80LiVDHTyLIFHw5J5PDxITOAIIigIgABgDCA&entryPoint=footerQuickNotes&isGoogler=False&lang=pt-BR)*.*

  

## **Comitê Engineering Leadership**

  

dez. 8, 2026

[Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Ricardo Forcano Garcia](mailto:ricardo.forcano@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Nubia Basso](mailto:nubia.basso@creditas.com) [Jefferson Schwantes](mailto:jefferson.schwantes@creditas.com) [Matheus Albarello](mailto:matheus.albarello@creditas.com) [CWM Bot](mailto:cwm-bot@creditas.com) [~~Eduardo Maçan~~](mailto:eduardo.macan@creditas.com)

  

Conformidade PCI e criptografia pós-quântica e suporte de engenharia foram debatidos com foco na segurança.

  

## **Conformidade e Armazenamento de Dados de Cartão de Crédito**

  - A Creditas não armazena dados abertos de cartões de benefícios e de crédito próprio.
  - O fluxo de seguros exige informar dados de cartões para repasse às seguradoras parceiras.
  - Dados legados de cartões contendo códigos de verificação foram expurgados dos bancos de dados internos.
  - O enquadramento como PCI compliance exige o uso exclusivo de tokens em vez de dados abertos.

  

## **Migração e Preparação para Criptografia Pós-Quântica**

  - A maioria das big techs antecipou os planos de migração pós-quântica para o 1º semestre de 2027.
  - A borda da Cloudflare já emprega criptografia pós-quântica híbrida para fechamento de handshakes e conexões.
  - A infraestrutura da AWS possui cronograma de lançamento de funcionalidades pós-quânticas previstas para o Q1.
  - A maior superfície de exposição quântica concentra-se em conexões TLS e tráfego de rede interno e externo.

  

## **Processo de Escala de Engenharia e Plantão de Incidentes**

  - O documento com as diretrizes para a escala de engenharia fora do horário comercial foi formalizado com o time de People.
  - O acionamento de plantão fora do horário comercial restringe-se estritamente a ocorrências classificadas como P0, P1 e P2.
  - O atendimento a chamados do tipo P3 deve ocorrer exclusivamente durante os dias e horários úteis de trabalho.

  

## **Gestão de Desembolsos e Validações de Segurança**

  - O processo temporário de retenção de desembolsos em lotes gerou aumento expressivo na fila de atendimento do CX.
  - Cerca de 900 pagamentos diários, totalizando R$ 4,5 milhões, ficaram retidos nos fechamentos em lotes realizados.
  - O atraso nos desembolsos elevou a taxa de cancelamento de contratos no produto de empréstimo consignado.

  

## **Conceitos de Memória Transversal**

  - A discussão conceitual sobre memória transversal abrangerá o compartilhamento de dados entre agentes em diferentes sistemas.
  - O escopo conceitual priorizará a análise do histórico de armazenamento antes de avançar para os detalhes técnicos.

  

## **Próximas etapas**

  - \[Aurelio Saraiva\] Analisar o armazenamento de dados de cartão de crédito: no fluxo de seguros para apresentar na próxima semana no comitê os tipos de dados armazenados e alternativas para evitar a necessidade de conformidade com o padrão PCI.
  - \[Aurelio Saraiva\] Socializar os números de telefone: do plantão de Infosec com os participantes para facilitar o acionamento em caso de incidentes.
  - \[Aurelio Saraiva\] Validar o motivo da retenção de dinheiro na SCD no caixa: referente ao saldo que permaneceu durante a noite de ontem para entender o ocorrido.
  - \[Unassigned\] Montar a equipe de trabalho e o inventário pós-quântico: para mapear todos os itens do ambiente interno que precisam ser corrigidos e ajustados conforme o plano de migração.
  - \[Unassigned\] Disponibilizar a primeira versão do motor de antifraude no desembolso: com regras básicas para alguns produtos em conjunto com as áreas de segurança da informação e fraude até sexta-feira.
  - \[Unassigned\] Compartilhar a proposta de flexibilização do tempo de desembolso no canal do incidente: para alinhar a visibilidade dos times de negócio considerando a implementação do motor de antifraude.
  - \[Matheus Albarello\] Concluir o inventário interno de sistemas: e dependências de fornecedores externos para a preparação quântica até o final de janeiro.
  - \[All\] Indicar representantes de cada engenharia: para atuarem como pontos focais e compor o grupo de trabalho da frente quântica.

  
  
  
  

**Quer ver mais?** [Ver as anotações completas  
](about:blank)Dica: você pode acessar as anotações completas na barra lateral esquerda sempre que quiser.

  
  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações****  
***](https://support.google.com/meet/answer/14754931)

# **ð Notas completas***  
*

 dez. 8, 2026

## **Comitê Engineering Leadership**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Ricardo Forcano Garcia](mailto:ricardo.forcano@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Nubia Basso](mailto:nubia.basso@creditas.com) [Jefferson Schwantes](mailto:jefferson.schwantes@creditas.com) [Matheus Albarello](mailto:matheus.albarello@creditas.com) [CWM Bot](mailto:cwm-bot@creditas.com) [~~Eduardo Maçan~~](mailto:eduardo.macan@creditas.com)

Anexos [Comitê Engineering Leadership](https://calendar.google.com/calendar/event?eid=MTRmYzJnMzZwNzV1aWdsdW1pcDNmdXM1aTFfMjAyNjEyMDhUMTgwMDAwWiByaWNhcmRvLmZvcmNhbm9AY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/11EyPZ4GUrNn9xj03zWZhlcjBg9gLVKMTKPriXJ0LOSA/edit?usp=drive_web&tab=t.y4l8jou7qjpe) 

  
  

### **Resumo**

Conformidade PCI e criptografia pós-quântica e suporte de engenharia foram debatidos com foco na segurança.  
  
**Conformidade PCI e Dados**  
Dados de cartão de crédito exigem conformidade PCI e uso exclusivo de tokens. A equipe analisará alternativas para evitar tal exigência.  
  
**Migração Pós-Quântica**  
Avanços tecnológicos anteciparam planos de migração para 2027. Uma equipe mapeará dependências e inventário para estruturar o plano.  
  
**Desembolsos em Lotes**  
Fechamentos em lotes retêm pagamentos diários e geram impacto negativo no negócio. A equipe avaliará a redução do tempo de lote.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Alternativas para dados de cartão sem PCI** O grupo deliberou por explorar um caminho alternativo para gerenciar os dados de cartão de crédito no fluxo de seguros sem a necessidade de certificação PCI compliance, com uma análise a ser apresentada na próxima semana.
  - **Motor antifraude e flexibilização de desembolsos** A equipe avalia implementar uma versão básica de motor antifraude nos desembolsos para discutir na próxima semana a flexibilização dos prazos operacionais.

  

## **Alinhada**

  - **Criação de grupo para migração pós-quântica** A equipe alinhou a criação de um grupo de trabalho em dezembro para realizar o inventário e estruturar o plano de migração para criptografia pós-quântica.
  - **Diretrizes para acionamento de suporte técnico** Ficou alinhado que o plantão de engenharia fora do horário comercial atenderá exclusivamente incidentes P0, P1 e P2, deixando os chamados P3 para dias e horários úteis.

  
  

### **Próximas etapas**

  - \[Aurelio Saraiva\] Analisar o armazenamento de dados de cartão de crédito: no fluxo de seguros para apresentar na próxima semana no comitê os tipos de dados armazenados e alternativas para evitar a necessidade de conformidade com o padrão PCI.
  - \[Aurelio Saraiva\] Socializar os números de telefone: do plantão de Infosec com os participantes para facilitar o acionamento em caso de incidentes.
  - \[Aurelio Saraiva\] Validar o motivo da retenção de dinheiro na SCD no caixa: referente ao saldo que permaneceu durante a noite de ontem para entender o ocorrido.
  - \[Unassigned\] Montar a equipe de trabalho e o inventário pós-quântico: para mapear todos os itens do ambiente interno que precisam ser corrigidos e ajustados conforme o plano de migração.
  - \[Unassigned\] Disponibilizar a primeira versão do motor de antifraude no desembolso: com regras básicas para alguns produtos em conjunto com as áreas de segurança da informação e fraude até sexta-feira.
  - \[Unassigned\] Compartilhar a proposta de flexibilização do tempo de desembolso no canal do incidente: para alinhar a visibilidade dos times de negócio considerando a implementação do motor de antifraude.
  - \[Matheus Albarello\] Concluir o inventário interno de sistemas: e dependências de fornecedores externos para a preparação quântica até o final de janeiro.
  - \[All\] Indicar representantes de cada engenharia: para atuarem como pontos focais e compor o grupo de trabalho da frente quântica.

  
  

### **Detalhes**

**Armazenamento de Dados de Cartão de Crédito e Conformidade PCI**: Aurelio Saraiva destacou que a Creditas não possui acesso direto nem armazena dados abertos de cartões de benefícios ou de crédito, embora o fluxo de seguros exija que clientes informem o cartão de crédito para débito, gerando tráfego de dados em locais como histórico de conversas do OGM. Aurelio Saraiva explicou que dados históricos anteriores a 2024 e 2025 continham números completos e códigos de verificação, os quais foram parcialmente expurgados, enquanto o restante foi transferido para um cofre criptografado separado do banco de dados para fins de renovação gerenciados pela seguradora ([00:00:06](https://docs.google.com/document/d/11EyPZ4GUrNn9xj03zWZhlcjBg9gLVKMTKPriXJ0LOSA/edit?ouid=108913238464406425154#heading=h.s4yxkdhnotak)) ([00:04:08](https://docs.google.com/document/d/11EyPZ4GUrNn9xj03zWZhlcjBg9gLVKMTKPriXJ0LOSA/edit?ouid=108913238464406425154#heading=h.b8mjc4s2yr3h)). Ricardo Forcano Garcia apontou que o armazenamento de dados de cartão de crédito enquadra a empresa na obrigatoriedade de conformidade PCI, exigindo o uso exclusivo de tokens caso os dados sejam armazenados ([00:06:44](https://docs.google.com/document/d/11EyPZ4GUrNn9xj03zWZhlcjBg9gLVKMTKPriXJ0LOSA/edit?ouid=108913238464406425154#heading=h.82knazpyt8zs)). Aurelio Saraiva observou que a ausência de comunicação por API com algumas seguradoras obriga operadores a copiarem informações manualmente para sites externos, aumentando a exposição ([00:08:54](https://docs.google.com/document/d/11EyPZ4GUrNn9xj03zWZhlcjBg9gLVKMTKPriXJ0LOSA/edit?ouid=108913238464406425154#heading=h.qwwp4j74nlmt)) ([00:15:47](https://docs.google.com/document/d/11EyPZ4GUrNn9xj03zWZhlcjBg9gLVKMTKPriXJ0LOSA/edit?ouid=108913238464406425154#heading=h.9jmg2chu9gfq)). Aurelio Saraiva assumiu a responsabilidade de realizar uma análise inicial sobre os dados armazenados e os fluxos atuais para apresentar no próximo comitê alternativas que evitem a exigência de conformidade PCI ([00:13:25](https://docs.google.com/document/d/11EyPZ4GUrNn9xj03zWZhlcjBg9gLVKMTKPriXJ0LOSA/edit?ouid=108913238464406425154#heading=h.y7wjng64d69a)).

-----

**Plano de Migração para Criptografia Pós-Quântica**: Ricardo Forcano Garcia alertou sobre os riscos potenciais trazidos por avanços de modelos de inteligência artificial de fronteira da Anthropic e OpenAI ou modelos de código aberto, levando grandes empresas de tecnologia a anteciparem seus planos de migração pós-quântica para o primeiro semestre de 2027 ([00:18:22](https://docs.google.com/document/d/11EyPZ4GUrNn9xj03zWZhlcjBg9gLVKMTKPriXJ0LOSA/edit?ouid=108913238464406425154#heading=h.lmhy932bt7pa)). Aurelio Saraiva relatou que a borda com a internet gerenciada pela Cloudflare já utiliza criptografia híbrida pós-quântica para handshakes, mas a infraestrutura interna na AWS e as aplicações exigem esforço significativo de engenharia ([00:19:52](https://docs.google.com/document/d/11EyPZ4GUrNn9xj03zWZhlcjBg9gLVKMTKPriXJ0LOSA/edit?ouid=108913238464406425154#heading=h.61momrfpkjr9)). Aurelio Saraiva mencionou que dependências de fornecedores como AWS e Cloudflare possuem cronogramas de lançamento de funcionalidades previstos para o primeiro trimestre. Ficou acordado que uma equipe de trabalho será criada em dezembro para mapear o inventário e as dependências até o final de janeiro, estabelecendo níveis de criticidade com foco em movimentações de caixa e comunicação direta com clientes antes de estruturar o plano completo de fevereiro em diante ([00:22:26](https://docs.google.com/document/d/11EyPZ4GUrNn9xj03zWZhlcjBg9gLVKMTKPriXJ0LOSA/edit?ouid=108913238464406425154#heading=h.p39z1w6x4jna)) ([00:26:13](https://docs.google.com/document/d/11EyPZ4GUrNn9xj03zWZhlcjBg9gLVKMTKPriXJ0LOSA/edit?ouid=108913238464406425154#heading=h.7fhn0djli6he)).

-----

**Processo de Escalonamento e Suporte de Engenharia Fora do Horário Comercial**: Aurelio Saraiva informou que compartilhou um documento definindo as diretrizes e regras para atendimento de engenharia fora do horário comercial, focado em chamados P0, P1 e P2, enquanto chamados P3 serão tratados em horário útil ([00:31:28](https://docs.google.com/document/d/11EyPZ4GUrNn9xj03zWZhlcjBg9gLVKMTKPriXJ0LOSA/edit?ouid=108913238464406425154#heading=h.z6ftlifpk5nz)) ([00:36:14](https://docs.google.com/document/d/11EyPZ4GUrNn9xj03zWZhlcjBg9gLVKMTKPriXJ0LOSA/edit?ouid=108913238464406425154#heading=h.36o3zs745thn)). Ricardo Forcano Garcia observou que, com a expansão de sistemas em áreas como vendas, CX, cobranças e backoffice, a dependência operacional aumentará o número de incidentes fora do horário ([00:34:54](https://docs.google.com/document/d/11EyPZ4GUrNn9xj03zWZhlcjBg9gLVKMTKPriXJ0LOSA/edit?ouid=108913238464406425154#heading=h.6ynn0np84bi7)) ([00:37:09](https://docs.google.com/document/d/11EyPZ4GUrNn9xj03zWZhlcjBg9gLVKMTKPriXJ0LOSA/edit?ouid=108913238464406425154#heading=h.6mq2fcbbqp5d)). Aurelio Saraiva explicou que o processo inicial contará com telefones de diretores, heads, managers e principles para acionamento em cascata ([00:33:29](https://docs.google.com/document/d/11EyPZ4GUrNn9xj03zWZhlcjBg9gLVKMTKPriXJ0LOSA/edit?ouid=108913238464406425154#heading=h.v8d9qjbvi7z6)). Adicionalmente, Aurelio Saraiva destacou que a equipe de Infossec já possui uma escala de plantão 24 horas por dia, 7 dias por semana publicada em página restrita no Confluence ([00:40:20](https://docs.google.com/document/d/11EyPZ4GUrNn9xj03zWZhlcjBg9gLVKMTKPriXJ0LOSA/edit?ouid=108913238464406425154#heading=h.x9i7bcnm1f9)).

-----

**Processamento de Desembolsos em Lotes e Impacto no Negócio**: Aurelio Saraiva apresentou números indicando que cerca de 900 pagamentos diários, totalizando aproximadamente R$ 4,5 milhões, ficam retidos nos fechamentos em lotes de duas horas aplicados para segurança ([00:42:18](https://docs.google.com/document/d/11EyPZ4GUrNn9xj03zWZhlcjBg9gLVKMTKPriXJ0LOSA/edit?ouid=108913238464406425154#heading=h.99tqjit5n8r5)) ([00:47:11](https://docs.google.com/document/d/11EyPZ4GUrNn9xj03zWZhlcjBg9gLVKMTKPriXJ0LOSA/edit?ouid=108913238464406425154#heading=h.dbazwe7wtbr5)). Aurelio Saraiva ressaltou que a medida sobrecarregou a equipe de CX com filas elevadas de atendimento e duplicou os pedidos de cancelamento em consignado devido ao atraso no lead time de desembolso. Ricardo Forcano Garcia enfatizou que, embora o processo traga segurança, o impacto negativo na experiência do cliente e no negócio do produto consignado exige reavaliação. Aurelio Saraiva propôs avaliar a redução do tempo de lote para uma hora no consignado e discutir na sexta-feira a implementação de uma versão inicial de um motor de antifraude para desembolsos para flexibilizar as regras com maior segurança ([00:44:41](https://docs.google.com/document/d/11EyPZ4GUrNn9xj03zWZhlcjBg9gLVKMTKPriXJ0LOSA/edit?ouid=108913238464406425154#heading=h.hxv192wi5avu)) ([00:48:23](https://docs.google.com/document/d/11EyPZ4GUrNn9xj03zWZhlcjBg9gLVKMTKPriXJ0LOSA/edit?ouid=108913238464406425154#heading=h.ihndboqdnfvb)).

-----

**Preparação para Discussão sobre Memória Transversal**: Aurelio Saraiva comentou sobre a pauta da reunião agendada com Sérgio para o dia seguinte referente à memória transversal e propostas de arquitetura. Ricardo Forcano Garcia orientou que a discussão deve focar nos conceitos básicos, definindo o significado de memória transversal, a forma como é compartilhada entre agentes em diferentes sistemas e o armazenamento histórico, deixando os detalhes técnicos para outro momento. Aurelio Saraiva concordou em utilizar etapas visuais para trazer clareza conceitual durante o alinhamento ([00:51:48](https://docs.google.com/document/d/11EyPZ4GUrNn9xj03zWZhlcjBg9gLVKMTKPriXJ0LOSA/edit?ouid=108913238464406425154#heading=h.jxjl9b8axeov)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=sd80LiVDHTyLIFHw5J5PDxITOAIIigIgABgDCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 dez. 8, 2026

## **Comitê Engineering Leadership - Transcrição**

### **00:00:06**

  

**Aurelio Saraiva:** para ver sofreu um acidente de trabalho. Sim. Então eu vou falar para ele que eu sou Ricardo, você escuta,

**Ricardo Forcano Garcia:** Estoy escutando. Sì, sì,

**Aurelio Saraiva:** Jef, fala aí se você tá tá tá ouvindo, Ricardo.

**Ricardo Forcano Garcia:** sì.

**Aurelio Saraiva:** Mais ou menos. Mais ou menos. Agora deve melhorar. Agora é um pouco melhor.

**Ricardo Forcano Garcia:** Eh, sí, está bonitar ben.

**Aurelio Saraiva:** OK.

**Ricardo Forcano Garcia:** Com estan? Tudo b?

**Aurelio Saraiva:** Bem,

**Ricardo Forcano Garcia:** Descobr que difícil estar no imperson fora imperson e

**Aurelio Saraiva:** é muito difícil.

**Ricardo Forcano Garcia:** particularmente para mim con meu português. Tudo bem, tudo bem. Vamos abrir aí agenda.

**Aurelio Saraiva:** falta. Eu não coloquei nada na valuta, mas eu podia trazer duas atualizações rápidas, aproveitar

**Ricardo Forcano Garcia:** Si, si. Eu si na pauta só temos un tema que eu incluí que era ese plano de traballo postantum, que agora falamos un pouco sobre iso. Eu gostaria tamén de falar porque eu fiquei un pouco preocupado despois da conversa que tivemos na reunión de componentes con tema de os dados de carta de crédito, non?

  
  

### **00:01:41**

  

**Ricardo Forcano Garcia:** Eh,

**Aurelio Saraiva:** também só para

**Ricardo Forcano Garcia:** somos PCI

**Aurelio Saraiva:** WhatsApp quê que levou que não não do nosso cartão, tá? O nosso cartão ele tá super protegidinho. Quer dizer, vocês que dizem, eu acho que ele tá, né? Eh, porque a gente acredita, em teoria nem acesso os dados do cartão. Mas aí o Aurélio e o Mar pode falar de um fluxo de seguros. A questão é que existe fluxo de contratação de seguros que a a pessoa manda os dados de cartão via chat, né, para sim cliente, né, para que ele para que o consultor o nosso processo coloque no na seguradora de dados para poder pagar o seguro. A gente precisa verificar isso porque acho que assim, não é diretamente, pelo que eu me lembro, tipo, é um link que é enviado em um formulário seguro, mas assim, eu uma coisa que sempre me incomodou foi isso de enviar links, né? Porque a validação desse link, como é que acontece se um professor e assim não, mas mas mesmo assim, mas as pessoas mandam, sabe?

  
  

### **00:02:48**

  

**Aurelio Saraiva:** Bom, sempre manda a pessoa manda a conversa deles, né?

**Ricardo Forcano Garcia:** o tema principal do cartito dos clientes, o plano de postantum. Eh, você na Lu comentou algú outro tema, non?

**Aurelio Saraiva:** Não é muito rápido. Era só para trazer um update aqui de como é que fechou a questão da escala e também da questão dos fornecedores externos.

**Ricardo Forcano Garcia:** OK. OK. Então, temos esos quatro puntos. Algum outro punto mais? Não. OK. Então, vamos con cartado de grito, não? Eh, eu acho que o tema é o arma eh armazenamento no armazenamento do cartado de crédito que una empresa como créditas que ser eh eh PCI compli seria objetivo. como estamos a nivel operacional e a nivel legal eno comenzando a nivel operacional un avisado sobre iso

**Aurelio Saraiva:** Eu quer falar? Não, eu só ia falar, eu não sei se a gente quer ser PC e comp. Acho que essa é uma dúvida.

**Ricardo Forcano Garcia:** Não.

**Aurelio Saraiva:** Eu acho que tá tudo bem não sermos PC compliance, desde que a gente não armazene dados dos cartões internamente.

  
  

### **00:04:08**

  

**Aurelio Saraiva:** Então, por exemplo, cartão de benefícios e o cartão de crédito, acreditas, ela não tem acesso e ela não armazena os dados abertos do cartão. Então, acho que funciona. Acho que o grande ponto aqui é no fluxo de seguros, o cliente informa um cartão de crédito para debitar um seguro nesse cartão dele. E aí esse número do cartão para Fega aberto por alguns lugares. Eu não sei se a gente precisaria se pciar e compliance ou se a gente só deveria fazer uma adequação sistêmica pra gente não trafegar os dados abertos desse cartão. Então, deixa eu passar um histórico porque você você tem comigo há uns do anos já. O, a gente tinha isso e assim uma eh a gente detectou que existiam esses dados no histórico de conversas da dentro do OGM, etc. E assim, eu até comentei lá que uma das primeiras coisas que que eu priorizei lá com o time foi deletar coisas antigas, porque a gente tinha desde o do da fundação da Minuto até 2024, 25 mais ou menos, quando a gente melhorou isso, eh, dados abertos no banco de dados de cartão de crédito com código de verificação, dados completos com dado com a camada de leite.

  
  

### **00:05:32**

  

**Aurelio Saraiva:** E aí o que o que a gente fez eh assim eh a a mitigação que foi possível naquele momento. Primeiro, a gente apagou todos os dados anteriores a um determinado período que não tavam eh eh passíveis de serem usados para renovação. E esse é o ponto que exigia armazenamento do cartão de crédito. E a e o que acontece? A gente não processa o cartão de crédito, a gente informa esse cartão de crédito paraa seguradora e a seguradora processa os pagamentos. Só que para o fluxo de renovação que é iniciado pela gente, a gente precisava informar esse cartão de crédito de novo ou pedir de novo pro cliente. Então assim, o que a gente a minuto fez e a gente acabou levando adiante foi armazenar esse dado do cartão de crédito. O que a gente fez para com esses dados que a gente não deletou? A gente criou um volt com criptografia, separou isso do do banco. Então, no banco de dados existem as referências, mas você não acessa mais o dado do cartão. Foi o Jonathan, inclusive pessoa que Sim, do começo que ele entrou.

  
  

### **00:06:44**

  

**Aurelio Saraiva:** É, exato. Foi uma das primeiras coisas que eu botei ele para resolver lá. e de cartão criptografados, separados do banco de dados da minuto, que são usados no momento da renovação e quem processa o pagamento é a seguradora. Então, a gente não tem tanta necessidade de ser PC e compli porque eh teoricamente a gente não processa pagamentos, mas a gente fica como intermediária desses dados,

**Ricardo Forcano Garcia:** No,

**Aurelio Saraiva:** o que é um problema.

**Ricardo Forcano Garcia:** mas eh o que eu entendo é a gente pode querer armazenar ou não

**Aurelio Saraiva:** É.

**Ricardo Forcano Garcia:** armazenar os dados de cartado de crédito dos clientes. Se hai ent no almacena,

**Aurelio Saraiva:** Sim,

**Ricardo Forcano Garcia:** não temos problema, não é?

**Aurelio Saraiva:** problemas.

**Ricardo Forcano Garcia:** É o que lu falou no caso do cartado de crédito cartado de beneficios no aente qu está armazenando esos dados no problema,

**Aurelio Saraiva:** Exato.

**Ricardo Forcano Garcia:** mas a gente arma então que temos que ser paga

**Aurelio Saraiva:** É, é, é. Porque assim, pra gente ser e compliant, aí a gente teria que teria que usar os tokens e ter só os tokens desses cartões armazenados.

  
  

### **00:07:49**

  

**Aurelio Saraiva:** Na verdade, se a gente armazena, transmite ou processa dados de titulares de cartão, a gente se enquadra como tem que ser é só um fato de almacenar já.

**Ricardo Forcano Garcia:** Claro,

**Aurelio Saraiva:** É, é.

**Ricardo Forcano Garcia:** se si armaenamos como o de fato estamosendo, estamos armazenando dados de cart de crédito de cliente. Se armaenamos, eu entendo, vocês me corrigem, eu entendo que temos que ser PC e compara

**Aurelio Saraiva:** Sim, mas é o que eu tô querendo dizer que como requisito técnico do PSI compliant seria a gente não arenar a EOL e usar só os tokens, só que não é a gente que processa os pagamentos. Então isso é a dificuldade técnica.

**Ricardo Forcano Garcia:** procar o pagamento e almacenar os dados estamos falando de armazenar os dados

**Aurelio Saraiva:** É, e a gente e assim a gente tem que expor hoje os dados do cartão numa interface de backups e aberta pro consultor, tá? Porque assim, porque ele precisa pegar essa informação e replicar para o site da da seguradora. Então assim, alguns a gente manda, é, alguns a gente manda virpi, tá?

  
  

### **00:08:54**

  

**Aurelio Saraiva:** Mas outros é o processo final do da etapa é copiar essa informação pro site da seguradora para a gente não tem comunicação por API com as seguradores para fazer isso e nem tudo. Um operador vai uma pessoa tem que imputar. É o ponto é que eh pelo que eu sei, tá, posso dar uma olhada agora na depois com o Jonathan, mas a gente não pega o CVV, tá? Pra seguradora perguntar que seguradora não precisa isso. A gente não precisa do CVV pra seguradora, tá? só o número e as datas de vencimento é o suficiente lá, só que assim no histórico a gente tinha um CV, mas hoje a gente não precisa mais CV, tá? Então só pra gente, tá? Falando de história, reduzir um pouco só um impacto é eu eu assim acho que tem uma discussão importante aí se a gente deveria ou não ser pcopet tem que repensar isso como um todo. Não sei opinar profundamente aqui, mas no mínimo a gente deveria expurgar dados antigos. Isso a gente já perguntou, tá? É, eh, a gente e e o que a gente armaena temporariamente tem criptografia.

  
  

### **00:09:57**

  

**Aurelio Saraiva:** Esse é é um dos pontos, inclusive quando a gente tava falando de pós-quantum, etc. Foi um das coisas que eu levantei lá, que a gente teria que simétrica simétrica aí também. É verdade. Mas é, só que mesmo assim, né, a gente armazena dados do cartão por mais de um ano da pessoa. A, por quê? Porque a gente armazenid pra próxima renovação daquele ano. Então não, esse é o meu ponto. Eu acho que a gente não deveria armazenar ou a gente não armazena e aí simplesmente pede novamente pro e a gente armazena por uma questão de conveniência e alinhamento com o negócio ali. Eu acho que é uma coisa que a gente deveria verificar. Repensado. Eu acho que a gente não precisaria.

**Ricardo Forcano Garcia:** Mas un trade,

**Aurelio Saraiva:** Faço

**Ricardo Forcano Garcia:** non un trade lá porque a gente pode querer armaar esos dados para facer uso deles en calquer momento, non? E é o que falamos na conversa previa quando falamos cuando falamos de persons como componente temos un apartado que medios de pagamento, non?

  
  

### **00:10:51**

  

**Ricardo Forcano Garcia:** uno deos medios de pagamento de cartado de crédito. punto de vista do negocio e idealmente querramos almacenar porque una de pagamento que gostaram de

**Aurelio Saraiva:** podemos A certificação ela tem muitos benefícios,

**Ricardo Forcano Garcia:** Gracias.

**Aurelio Saraiva:** né? De qualquer maneira, a certificação ela é benéfica para pra companhia, para IPO, para nos resguardar de qualquer multa, enfim, né? E também porque a gente vai correr atrás de muito controle de segurança que talvez a gente hoje não tem. É, mas assim, de dar minutos psic compliance, eu acho que a gente falando de bastante distância bastante. Eu sei, eu eu queria sugerir uma alternativa, mas a gente pode certificar o escopo, mas eu acho que a gente tá escolhendo o escopo mais difícil para certificar um produto, por exemplo, produto cartão de crédito pode ser para ser pontuais que que não precisa, né? foi des não precisa ser exato. É, é, mas seria uma alternativa, eu não sei, só pra gente brainstorm, né? a gente não poderia ter um fornecedor contratado e uma tela lá eh na no fluxo de insurance que a pessoa ela cadastra ali o cartão dela, mas que a gente tem um fornecedor que é um fornecedor PC e etc armazenamento e o processamento desse pagamento pagamento não, porque é seguradora.

  
  

### **00:12:23**

  

**Aurelio Saraiva:** Esse é o ponto. É verdade. O que, o que eu ia sugerir

**Ricardo Forcano Garcia:** o tema o único caso es clienteo

**Aurelio Saraiva:** em seguros é somente para para replicar.

**Ricardo Forcano Garcia:** no crédito.

**Aurelio Saraiva:** Acredito. Acredito como todo, tá? A gente não usa cartão hoje para mais nada. Não acredita, tá? Mas tem um fluxo que o pessoal ali de cobrança tá estudando, que eu acho um pouco loucura e é pagamento do empréstimo de uma dívida, fazer parte da negociação e a pessoa pagar com cartão de crédito. Eu acho não. Beleza. Mas aí, mas aí eu posso usar o meio de pagamento que na verdade a gente não vai ser o PSA, a gente só vai contratar um meio de pagamento. Isso. O que eu acho só que eu precisaria dar um cheque é porque assim, isso é uma questão de duas empresas. dessa funcionalidade é o recupera com uma empresa que ela é especialista nisso, fazer cobrança em cartão. Eu só preciso garantir que realmente a gente não teria nenhum armazenamento desse cartão aqui, tá?

  
  

### **00:13:25**

  

**Aurelio Saraiva:** Apesar de achar que inclusive a pessoa pagar o empréstimo dela com cartão de crédito é vai é também

**Ricardo Forcano Garcia:** Então, por por fechar este punto e continuar, podemos dier que no de ho temos armazenamento de dados de cartito en seguros no então vamos a focar caso vamos a analizar siemos algito de gerenciar esa necessidade do cartão de crédito sem ter que ser PCI compliant não sei exactamente qual é o camino, mas vamos explorar esse camino que seria o mais fácil No, eh, se de repente no pode ser, pois ent, non? Mas entendo que ese sería o mellor escenario. Então, quen quen pode tomar a responsabilidade diso de facer ese análisise?

**Aurelio Saraiva:** Se eu eu assumo que é o meu escop e é uma coisa que já tinha preocupação h bom tempo.

**Ricardo Forcano Garcia:** Perfecto. Então trae você na próxima semana, no próximo comité um primeiro análise, não ten que ser definitivo, mas un primeiro entendimento de que dados son, como estamos almacenando ho fican,

**Aurelio Saraiva:** Так.

**Ricardo Forcano Garcia:** etcétera, e qual seria?

  
  

### **00:14:45**

  

**Ricardo Forcano Garcia:** O que está claro é que ho estamos facendo ben, non? O está claro tambén está claro que non estamos facendo está claro que se podemos evitar ser PC complian mor entre esos do extremos eh vamos a analizar se encontramos un camino que funcionar, não possa funcionar.

**Aurelio Saraiva:** você vão ver como outras corretoras de seguros resolvem isso. Sim, que imagino que o problema não deve ser só acreditas esse esse fluxo. É, é que a gente não tem muitas corretoras online, né? A gente acho que o minututo era a pioneira e a maior, né? A gente tem que achar, identificar alguns bons ben marks que a gente poderia talvez abordar, mas é o quando você contrata uma corretor de barro, você passa o cartão para corretória de barita para da mesma forma que tá ficando. Sim. Não, justamente tô pensando se não tem algum bem mais poderia uma outra hipótese, eu não sei hoje em volume, eu lembro que eram o qu Mais 18 seguradoras, 16 agora. 16. Eu sempre achei um número que acho que Bradesco saiu.

  
  

### **00:15:47**

  

**Aurelio Saraiva:** É, eu sempre achei um número muito alto esse volume de seguradoras. Talvez vale a se, tipo, não sei se na nossa análise a maior parte ou as maiores trabalharem com API, seria o caso da gente questionar se a gente deveria manter as outras seguradoras que a gente não tem um fluxo seguro para trabalhar com eles? Não sei que a decisão de é impacta na decisão estratégia de negócio também. É,

**Ricardo Forcano Garcia:** Ah.

**Aurelio Saraiva:** eu acho que o a cauda longa, os menores a gente até na nova arquitetura a gente disperiorizou e tirou acho duas, se eu não me engano, mas acho que tem algumas dessas atendem a segmentos específicos. É, são nichos, são importantes naqueles nichos que a gente atende, que é não é processo a transação, tá? É processo dados de titular de cartão. Uhum. Então a gente tem que tá totalmente isento do fluxo. Tecnologicamente não pode passar nada aqui. É, então daí por isso que o meu questionamento que para ser PCI e compliant a gente eu acho que a gente nem deveria armazenar porque eh eu não não tô atualizado com os processos do PSI, tá?

  
  

### **00:17:01**

  

**Aurelio Saraiva:** Mas eu acho que é eh eh o processo do transmite as coisas.

**Ricardo Forcano Garcia:** O problema é se não sei se no momento que pedimos esos dados ao cliente directamente a gente pede esos dados ao cliente o problema na

**Aurelio Saraiva:** É sim, sim, sim. Eu ia sugerir pra gente aprofundar esse tema e trazer na próxima vez que a gente não vai discutir nada, não vai chegar numa dessas aqui, né?

**Ricardo Forcano Garcia:** S por iso, por iso vamos a deixar aqui eh vamos a fazer ese primeiro análise masán e comentamos na próxima semana. Ok. Ok. sobre o plano de traballo quanto que de novo para ficar todos a paz, não todo todo tem muita incertidumbre não tem muita incerteza, não sabemos exactamente o que aconteceu, etcétera, mas eu acho que as hipóteses hoje son que anthropic é o Pen por caminos paral conseguon resolver con fora brota de modelos de algú tipo de encripta que está na base da internet no sabemos exactamente qual parecer algú tipo de curva elíptica, etcétera. Então iso potencialmente é un risco, non?

  
  

### **00:18:22**

  

**Ricardo Forcano Garcia:** eh sen saber se é P25, o que sea, mas potencialmente un risco. Eh, mas a día de ho está só aparentemente nas mãos de Anthopic e Openi um grupo muito reduzido. Mas a segunda hipótese é que os modelos open source van atrás

**Aurelio Saraiva:** Так.

**Ricardo Forcano Garcia:** dos modelos da frontera de Anthropic Open unos 6 meses por atrás. Podría ser que dentro de 6 meses eh con modelos open source fora posible atingir o mesmo que consegu pasado, no? Con lo cual o risco de iso acontecer eh dentro de 6 meses está aí, non? Eh, poranto que est vendo é que a maioria das compañías do mundo bigtech o que han feito foi eh adiantar os planos de migração a pósquantum, que na maioria dos casos serán planos para varios anos, 2027, 28, inclusive 29 adiantar para tratar de fazer tudo o o que

**Aurelio Saraiva:** อ

**Ricardo Forcano Garcia:** é crítico a menos no primeiro semestre de 2027, não? Eu acho que no caso deberíamos tratar de facer o mesmo, entendendo que é un tema ben complexo, difícil a probamente no tan complexo como enitas outras compañías, non?

  
  

### **00:19:52**

  

**Ricardo Forcano Garcia:** Então iso era un pouco o que eu pedi para eh Mateusón e tratar de fazer un primeiro plano de traballo con ese objetivo na cabeça, non? Tratar de eh executar o plano de Migrao de aquí a eh metade do ano que vem, não?

**Aurelio Saraiva:** compartilhar.

**Ricardo Forcano Garcia:** Partindo deí no se Mateus queren comentar un pouco sobre o plano que traballaron M.

**Aurelio Saraiva:** Boa. Eh, boa, Ricardo. A gente tava conversando até dentre o tempinho que sobrou do incidente, né? Eh, conversando sobre o que a gente já tem aquele plano ali tem uma análise super bem superficial do que seria um inventário de todos os ah que a gente tem para fazer. Eh, a gente já consegue ver que tudo que tá na borda, Cloud Flare, etc., já em boa parte tá utilizando eh cícas pósquânticas para o que bate ali I acredita eu, mas a maior parte das fragilidades tá no ambiente interno, naquilo que a WS, tem esforço significativo, provavelmente da parte de aplicações, de engenharia aqui pra gente ajustar. Eh, esse inventário ainda tá longe de tá extensivo, né, com tudo que a gente precisa ver.

  
  

### **00:21:20**

  

**Aurelio Saraiva:** Ainda precisamos montar um time, né, Ricardo? Acho que o ponto é esse. É uma equipe de trabalho, né? Não, um time não dá um um chapter, sei lá como a gente vai chamar, mas é um time de trabalho pra gente mapear. Tem esse inventário de tudo que precisa ser corrigido, feito, acho que esse é o ponto zero aqui. Uhum. Mais rápido possível. E dado esse inventário, aí sim a gente conseguir elencar todo o plano de ação que a gente precisa eh na expectativa do Ricardo em seis meses. Acho que só pode falar agora. Acho que só um comentário rápido também. Eh, em alguns pontos a gente vai depender de vendors, tá? Eh,

**Ricardo Forcano Garcia:** Não.

**Aurelio Saraiva:** e, né, tem alguns Windows que saíram para frente, por exemplo, a Cloudflare, né, que é a nossa borda com a internet, né, que é onde a gente tá mais exposto. Eh, a gente já usa criptografia pós-quética para fechar os handshakes. Então, é um modelo, é uma uma cifra híbrida, né, em que eh junta elíptica com ML Kem.

  
  

### **00:22:26**

  

**Aurelio Saraiva:** Então, é já é pósquanto eh isso para fechar as conexões, né, para fechar o handshake, troca de chaves, o que ainda não é possível certificado porque não existe, né? Não existe certificado pósqu em cadeia pública. Isso a gente tem que esperar as RFC, Zé Rossar, enfim, estar disponível. Eh, dependendo da funcionalidade da WS, também ainda não está disponível que pós contam. Eles também publicaram um eh um um cronograma de trabalho eh em que eles vão lançar nos próximos meses as funcionalidades. Tá previsto para Q1, né? Exato. Exato. É, a Cloud vai terminar no Q1, a a AWS também. Então tem algumas coisas de função dessa que a gente tá meio bloqueado ainda pelos venders.

**Ricardo Forcano Garcia:** Si,

**Aurelio Saraiva:** Isso sem olhar menores.

**Ricardo Forcano Garcia:** ex, perfecto, perfecto. Mas en eh o que eu acho que deberíamos facer no corto prazo é e primeiro en deembro criar ese time de traballo e aí podemos falar, não? que persoas precisamos, se temos, não temos, etcétera, eh, facer un planeamento de curto prazo e eniro e tratar de completar ese inventario para ter un bagnóstico do traballo interno e tamén parte do diagnóstico pode ser esa dependencia de fornecedores externos e un primeiro entendimento de onde eles está, que planos eles ten, etcétera, non?

  
  

### **00:23:48**

  

**Ricardo Forcano Garcia:** Então o objetivo para m ser a final a fin de con todo ese mapeamento interno de fornecedores, poderia fazer un verdadeiro plano de traballo para a partir de febrero, maro, abril ver en qué medida posible o no posible completar esa migra mitad de no primero ter invert No.

**Aurelio Saraiva:** Mas opa, só mas aquilo que que os fornecedores pegar o caso da WS que eles já disponibilizaram é muito mais uma questão de OP team nossa, a gente podia poderia já começar sinceramente ter que esperar essas definições dos fornecedores. Eu acho que partindo do mapeamento que tu trouxe inicial, a gente vê o que que depnecedor e depende de ação nossa. Essa a gente já começa, já começa. É,

**Ricardo Forcano Garcia:** Угу.

**Aurelio Saraiva:** acho que e já está preparado para quando lançar. É, daí coloca, começa a encadear o que depende dos fornecedores. Depois daí a gente encadeia o restante do trabalho. É, acho que só um comentário também para deixar todo mundo na mesma página sobre o que que a gente tá falando, né? Eh, assim, não tem nenhum indicativo de que a gente tenha problemas em criptografia simétrica, criptografia assimétrica, ou seja, aquilo que envolve troca de chaves, envolve autenticação, né, ou assinaturas.

  
  

### **00:25:07**

  

**Aurelio Saraiva:** Então, a maior superfície de exposição aqui é conexão TLS, é coisas em trânsito. Então, é tanto nós com cliente quanto comunicação interna. Eh, tem o cliente se comunicando com a gente, tem a gente se comunicando com fornecedores ou internamente também. Nesse lado, a gente provavelmente vai ter que fazer uma iniciativa grande para atualizar aplicações, tá? Porque de origem ép. Sim, sim, tem isso. Mas eu tô falando de de HTS mesmo. Por exemplo, eu tenho um backend meu que na luta do meu lado. Eu comunico com a CRIvo lá. É, faço uma requesto.

**Ricardo Forcano Garcia:** Так.

**Aurelio Saraiva:** Para que essa comunicação com a Crio seja quantum safe, a crioo precisa ser e o nosso client também. Inclusive, só para pegar o gancho, eu falei isso ontem com eles na agenda executiva, tá, Ricardo? o quanto que eles estão de olho no mercado. Eu acho que essa é uma conversa que a gente tem que puxar com todos os nossos fornecedores, porque assim, é isso, é uma exposição por várias outras fronteiras que a gente tem.

  
  

### **00:26:13**

  

**Ricardo Forcano Garcia:** Sì,

**Aurelio Saraiva:** Угу.

**Ricardo Forcano Garcia:** sì, que ser una conversa sistémica, no? Eh, mas tamén dentro diso, eh, facendo ese inventario e de sistemas internos e de dependencia de fornecedores, vamos ter que facer ti de criticidade, non? Porque una cosa é una comunicação de un cliente conente que envolve envolve un proceso de originas que tem un desembolso de pagamento, por exemplo, iso é alta criticidade. Outra cosa diferente una comunicação conigo é importante no un desembolso de caixa no informa que eh a gente está usando para regras de crédito,

**Aurelio Saraiva:** Sì.

**Ricardo Forcano Garcia:** etcétera, non? Entón como o tamaño do esforzo probamente va a ser ben grande como falou vamos a ter que actualizar aplicações, etcétera. E por iso que o primeiro ter ese invertiono é facer tier de criticidade, non? E talvez para a metade do ano non temos tudo, mas temos tier one de criticidade para ficar máis tranquilos con esos temas que ten movimento de caixa ou que ten con directa con cliente, etcétera, non?

**Aurelio Saraiva:** Tá. O que eu ia perguntar é se a gente tá considerando nesse ou se tem alguma algum risco ou as nossas máquinas, as nossas máquinas não deveria tá cotografadas também com pós cos, não sei, tá?

  
  

### **00:27:32**

  

**Aurelio Saraiva:** Eh, porque assim, uma máquina vazada é é pior do que pegar muitas vezes que pegar uma uma conexão jeito, né? Questão da simétrica, né? É, então não sei como é que a a sua a sua máquina se aplicaria, por exemplo, com versão do Chrome. Sim. Sabe esse tipo de coisa? Não, mas a a criptografia do HD para na máquina não não é não se aplica não se aplica. Então não precisa se preocupar não precisa se preocupar com esse com esse cenário. É minha era na no banco também coisas do analítico alguma coisa para banco. Você aplica, por exemplo, versão do TDS quando você se comunica com o cliente, com o banco. Uhum. Aí tem que ver se isso é suportado, enfim, TDS 1.3, etc. É, aí vai defender a diversão do post do disc point do banco e tu enquanto clientes conectando. É exato. Mas não a criptografia eh em eh em repouso do disco. Isso não. Uhum.

**Ricardo Forcano Garcia:** OK, mas talvez fechando aqui, não porque é un tema que poderiamos continuar, mas eh eu acho que o pedido eh Mateus não para você é para esa primeira fase de facer o inventario con objetivo de ter feito para fin de xaneiro, que te precisamos, não para poder facer iso?

  
  

### **00:28:47**

  

**Ricardo Forcano Garcia:** Eh, vamos a entender iso e si temos a capacidar o precisamos alguna pessoa nova de fora ou movimentar de dentro de un sitio para vamos a conversa nos próximos para poder activar ese o antes

**Aurelio Saraiva:** Perfeito. Eh, participação de foundation também importantíssima, né?

**Ricardo Forcano Garcia:** Sì, sì, sì. Certo.

**Aurelio Saraiva:** E e uma coisa que mais para frente, mas é uma conversa que a gente vai ter que ter também é com relação a suporte, a devices de cliente. Então, por exemplo, pode ser que a gente tenha que fazer um cutof, por exemplo, Android versão antes de tal não dá suporte, então a gente vai deixar de exportar, coisa do tipo.

**Ricardo Forcano Garcia:** Ok. Ok. Si, eu acho que iremos vendo cono paso das semanas porque como vocêes fal é un tema sistémico que todo o mundo debería ficar preocupado e traballando niso e probamente vamos a ir tendo máis informa iremos un pouco orientando o traballo dependendo da nova información que a gente poa ter, non? Mas agora mesmo euo que a responsabilidade que temos é é facer ese primeiro inventario.

  
  

### **00:29:59**

  

**Ricardo Forcano Garcia:** eh tan pronto como podamos e a partir de lá ter un plano de traballo, non?

**Aurelio Saraiva:** Eh, ô Ricardo, acho que cada um pode indicar nos seus times quem vai ser o representante dessa frente também. Depois a gente pra gente ter um grupo de trabalho,

**Ricardo Forcano Garcia:** Como?

**Aurelio Saraiva:** eh, cada engenharia pode indicar pessoas nos seus para serem pontos focais,

**Ricardo Forcano Garcia:** Ah,

**Aurelio Saraiva:** né?

**Ricardo Forcano Garcia:** sí, mas de novo agora para especificamente o que inventar antes de entrar en mudanças nos aplicativos, etc. Preciso

**Aurelio Saraiva:** Isso. Perfeito.

**Ricardo Forcano Garcia:** okal na próxima semana podemos ter una pequeña actualização deo vamos falando pras sobre o te Eh, Alo.

**Aurelio Saraiva:** É bem rápido. A gente, eu mandei aquele documento no nosso canal fechando o processo de como é que vai funcionar, não é? que criamos um grande processo, etc. Mas acho que deixamos o combinado explícito. Continua sendo um pouco improvisado o nosso processo eh de escala, né, de engenharia fora do horário segunda, a sexta, 91, mas a gente deixa explícito quais são as regras.

  
  

### **00:31:28**

  

**Aurelio Saraiva:** Então, o documento tá lá, tá alinhado já com a Luana também de People. Ela ia pegar esse material, inclusive colocar, não é diretrizes, eu sempre esqueço do material lá que oficializa lá em People. Eh, política, não era política também que ela falou, enfim, mas ela vai colocar lá. E e aí o Jeff também já começou a puxar os nomes, o telefone das pessoas, o escalation e como é que isso vai funcionar. Pode ser que não seja o suficiente, sei lá, a gente tentou os principles e os principles também não conseguiram resolver porque tem alguma coisa que é muito específica de um sistema e tal. Pode acontecer, mas minha sugestão é, vamos deixar rodando, não são tantos problemas que acontecem e a gente vai aprendendo um pouco com o que tá acontecendo antes de sair movimentando muita gente, sabe? Mas só uma dúvida, a gente vai ter algum processo de passagem de contexto? Tipo, eu tava refletindo sobre isso, né? Porque eh tudo bem, tem um, sei lá, deu um, estamos com um incidente em um serviço lá de cobrença.

  
  

### **00:32:35**

  

**Aurelio Saraiva:** Uhum. Aí a gente consegue um contato com o Rafa ou com o Felipe ou com qualquer outro príncipe que tem um contexto mais distante disso. Uhum. Para ele para ele tentar atuar lá. Uhum. Eh, talvez vai faltar contexto. Uhum. para ele conseguir resolver alguma coisa. Óbvio que se for um problema complexo vai faltar contexto de qualquer maneira. passagem de conhecimento, uma visão geral, alguma coisa do tipo. Talvez as pessoas conseguiram atuar. É, eu eu acho bem difícil alguém conseguir ganhar contexto da empresa atuar em qualquer coisa, tá? Eu acho eh humanamente impossível hoje de ter revisão, tá? Eh, por isso que a e a lidira do processo meio que tá separado para alguma alguma algumas áreas, por exemplo, se for esse tipo de PU, né, vai me acionar. Se for esse daqui, vai acionar o Zanão. Se for esse aqui, é o Felipe. Se for esse aqui é o Jonathan. Eh, então e aí tem o Edu também aí, né?

  
  

### **00:33:29**

  

**Aurelio Saraiva:** Então, meio que a gente vai aí, aí depois a gente vai escalando conforme necessidade de precisar trazer mais contexto, né? Mas não vai ser geral, tá? Para todo mundo. Tanto que eu tô num escalation, eu tô parado no na discussão anterior que era tipo, seria um príncip por final de semana, alguma coisa, não vai ter uma escalation. Só voltando. O que que vai ter? N1 vai ter o telefone de todos os principles, distinguishes, managers, heads e diretores. É isso. E aí, conforme der o problema, eles vão tentar acionar as pessoas dentro dessa caver. Acho o vários da sugestão da Auréli, que a gente pode já colocar ali na listinha do Jeff. Ah, problema em cobrança já tá começa por ali, por pela pessoa X Y que tem mais probabilidade de ter o contexto para resolver. É tanto que eu até como tem vários contextos que ontem principal, eu até tinha colocado eles e stes lá, mas eu já corrigi lá o tinha pulado essa parte dela. É, mas assim, de novo, a minha sensação é de que não acontece tanta coisa, não acontece sempre, as coisas que eu venho pegando, a resolução não é complexa, a gente não tá falando de resolução em causa raiz, obviamente, mas as coisas que tem é as coisas que tem acontecido, um restart funciona, é um pódio que caiu, põe de volta, etc.

  
  

### **00:34:54**

  

**Aurelio Saraiva:** E durante a semana a gente vai tá sacando a causa raiz. É, na verdade é é contenção do problema. Ah, e a gente vai sentindo, tá bom?

**Ricardo Forcano Garcia:** Si, tambén tambén é certo que nos próximos meses conforme haente escale sistemas idénticos en vendas, en CX, en collections, en backofice, etcétera, eh cada vez vamos a ter dependencia dos sistemas, non? Entãoente o número de incidentes fora de horario va aumentar porque vamos a ter atendimento 24x7 por exemplo

**Aurelio Saraiva:** Só

**Ricardo Forcano Garcia:** no processo de originação

**Aurelio Saraiva:** É, esse é um ponto, Ricardo, bom, bom de trazer, sim, porque eu tava discutindo com as factors essa semana alguns casos de alguns pontos sobre isso, né? Por exemplo, sei lá, tem bastante acionamento no final de semana porque acaba problemas inteir às vezes, enfim, tem algumas melhorias lá pro time fazer. Eh, então de alguma maneira acho que vai ser um processo que a gente vai ter que revisar depois mesmo por causa do processo de atendimento que tá expandindo no fora do do horário. Mas tem uma outra coisa que a gente falou hoje no alinhamento que eu fiz com o meu time, o Aurélio participou e acho que é importante.

  
  

### **00:36:14**

  

**Aurelio Saraiva:** Eh, e a gente vai amadurecendo. Lá no documento que eu compartilhei no nosso canal, eu explicitei que a gente atende fora de horário final de semana P0, P1, P2 e a gente também tem que disciplinar um pouco as áreas, etc. Que não é porque a gente tem o telefone das pessoas para escalar, que a gente vai acionar as pessoas para atender um P3 no sábado 3 da tarde. O P3 ele vai ser atendido em dia, horário útil, entendeu? Uhum. Então, ah, um consultor específico tá com o programa só na máquina dele. É ruim, é ruim, mas isso não classifica um P0, P1, um P2. Um cliente em específico tá com o problema, cara. Menos que a gente esteja falando de um ticket de 5 milhões em homeet, que já aconteceu, por isso que eu dou esse exemplo. Então, assim, era um cliente, mas era 5 milhões em homeet. Eh, a menos que seja um caso assim de um ticket muito alto, cara, a gente vai trabalhar sobre isso em data dia hoje, né?

  
  

### **00:37:09**

  

**Aurelio Saraiva:** Então acho que também tem um pouco disso, de você falou um pouco da galera trabalhando, mas é não, mas lá é a classificação tá lá é para eso. É, eu não vou fazer a classificação, né? Não é um time, né? Não, mas às vezes a galera dá uma forçadinha ali. É, tipo, o pessoal coloca assim, ó, tem 100, meu time inteiro tá sendo, tem 200 pessoas meu time, meu time inteiro tá sendo impactado.

**Ricardo Forcano Garcia:** Não,

**Aurelio Saraiva:** Questiona aí questionamente. Aí talvez a gente

**Ricardo Forcano Garcia:** mas eu fiz o comentário na Lu porque você falou que temos poucos incidentes e que o que é certo,

**Aurelio Saraiva:** Uhum.

**Ricardo Forcano Garcia:** mas que na medida que conos sistemas ticos, en vendas,

**Aurelio Saraiva:** Угуm.

**Ricardo Forcano Garcia:** en cobrança, etcétera, escalando, eh, vamos a ter moita máis operação fóra de horario, eh, con moita dependencia dos sistemas, porque agora tenita dependencia dos consultores eh antes dos sistemas, No entel que nos próximos meses o número de incidentes va aumentar, non? Temos que estar ahí monitorando iso, non?

  
  

### **00:38:10**

  

**Ricardo Forcano Garcia:** Mas tudo bem,

**Aurelio Saraiva:** Foi consign.

**Ricardo Forcano Garcia:** paso que podemos comenzar así, podemos comenzar así con ese estrategia e vamos vendo como todo evolue nos próximos meses, non?

**Aurelio Saraiva:** É, eu ia comentar é que até eh a gente também deve aumentar o a quantidade

**Thiago Goncalves:** А

**Aurelio Saraiva:** de de deploy fora do horário comercial. Uhum. Tá. a medida que não só os ela e outras ferramentas a gente começa a colocar, eh, isso vai aumentar a quantidade de deploy for comercial sem supervisão humano. Sim. Sabe? Eh, e a gente não tá muito longo desse tipo de de situação, tá? Então, eh, claro, a gente vai separar o que a aplicação eh zero, ti um, que são críticas, mas assim, as outras ti dois para baixo, quatro, você vai ter deploy 24 horas por sete. Então isso é importante a gente considerar, tá? É, eu acho que tem Tem aquele ponto que a gente tá discutindo com a Pri, né? Ela rodou aí todo mundo para perguntar a questão de bater ponto e tudo mais pra gente criar uma escala.

  
  

### **00:39:07**

  

**Aurelio Saraiva:** Particularmente, eu acho que a gente, se for colocar na ponta do lápis, a gente deve ter um prejuízo em alguns aspectos, né, mas a separação, tudo bem, é temporária, né? Mas a separação do Cató, criar um time que tá mais focado nesse processo de atendimento um pouco mais técnico também poderia simplificar um pouco porque a gente colocaria essas pessoas em escala igual meio que acho que não sei se o Jeff o Mateus já tá colocando o pessoal em escala N1 vai ter uma escala a partir de janeiro para sábado e domingo que é essa formalização e aí vai fazer esse acionamento aqui. Eh, é, eu acho a questão do mais difícil no futuro depois, né? Eu acho de capel mais difícil porque falando de cargo, ali a gente tem um cargo diferente, ali a gente tem um cargo diferente, aí a gente colocar engenheiros e que essas pessoas elas podem transitar entre times. Ele pode hoje estar num catalor, amanhã tá num time de um projeto e uma pessoa que tá num projeto, amanhã pode ir para um cateló. Aí ficar esse mix de formato de contrato, eu acho complicado, mas é isso deente que é melhor.

  
  

### **00:40:20**

  

**Aurelio Saraiva:** Bom,

**Ricardo Forcano Garcia:** Bom

**Aurelio Saraiva:** é isso. A gente começa assim, a gente sabe que existe uma chance de isso não se segurar por muito tempo e a gente vai redesando.

**Ricardo Forcano Garcia:** Vamos vendo. OK. Mais temas último

**Aurelio Saraiva:** Só não, só dentro do do tema sobre não é que

**Ricardo Forcano Garcia:** tema para fechar

**Aurelio Saraiva:** o Marcos falou aqui não,

**Ricardo Forcano Garcia:** Ah,

**Aurelio Saraiva:** só para fechar o tema eh sobre aviso, né, Ricardo, e socializar com todos. A gente já tá sobre aí 24x7 de Infossec, dado todos os acontecimentos que vocês já sabem, a gente precisou correr na frente para garantir que tivesse uma pessoa no plantão. Então a gente tem aí já uma escala, pessoas que estão todos os dias ali podem ser acionadas caso vocês detectem dentro dos times de vocês. Eh, a gente já tem ali a escala certinha do plantão de dezembro, quem são as pessoas de cada dia. Então, enfim, depois eu posso socializar os números de telefone, certo? Acho que é legal.

  
  

### **00:41:19**

  

**Aurelio Saraiva:** Eh, nós não temos um telefone único do sobre aviso, então são os telefones das pessoas, né? Eh, talvez seja até outro ponto pra gente falar eh em algum momento. Não tem um um único número, né? Sim, os telefones pessoais, mas é isso. Então, qualquer problema relacionado a Infossec, a gente tá, mas eu acho que tendo uma página confluência já com a escala publicada e o telefone da pessoa acionar já é isso. Tem, acho que o único ponto é que essa página tem que ser restrita. Ela não pode estar aberta. A gente não pode ter os dados dos telefones das pessoas abertas para qualquer pessoa na acredit, né? Mas a a página tá para rest. É, mas é só isso. Eu acho que só a página tem que estar restrito acesso. Uhum. É só isso.

**Ricardo Forcano Garcia:** OK.

**Aurelio Saraiva:** Telefone Éado,

**Ricardo Forcano Garcia:** Já que falamos do incidente, Mateus, eh, só una pregunta, eh,

**Aurelio Saraiva:** né?

**Ricardo Forcano Garcia:** o processo de, não, o proceso de represamento e dos desembolsos en lotes durante 2 horas, revisado en profundidade,

  
  

### **00:42:18**

  

**Aurelio Saraiva:** Eu

**Ricardo Forcano Garcia:** etcétera, está funcionando ben e que que quando porque continuamos fechando os desembolsos durante a noite, durante o fin de semana, tal quando fesamos eh Quanto temos repressado normalmente?

**Aurelio Saraiva:** preciso pegar os números, Ricardo. De cabeça eu não vou ter. O que eu posso trazer é final de semana o Edu Thiago me ajudou cedendo o Manu aqui por uns três dias, porque ele tem bastante contexto ali da parte do desembolso. Eles trabalharam bastante no final de semana para tentar automatizar o máximo possível desse processo, porque o que tava acontecendo é que tava sobrecarregando bastante o Edu tendo que separar os lotes, processar e ainda trabalhar na automatização, porque cada hora a gente fala: "Ah, é importante a gente validar isso também e validar aquilo". e ele tava ficando sobrecarregado. Eles fizeram um trabalho muito bom durante todo o final de semana, evoluíram bastante. O processo começou hoje a rodar sozinho, entre aspas, né? Então, 7 e pouco da manhã ele começa a tentar, mas a gente tá muito sincronizado com uma pessoa do time da Érica de Tesouraria, que é a pessoa que tá liberando o dinheiro do caixa.

  
  

### **00:43:31**

  

**Aurelio Saraiva:** Então, o direcionamento da Érica para essa pessoa, que é o Ricardo, é não é para deixar dinheiro lá na no nosso caixa, vai soltando conforme os desembolsos vão demandando esse dinheiro. Eu acho que nesse momento que tá mais desafiador é isso, é a gente se incar direitinho,

**Ricardo Forcano Garcia:** Ja.

**Aurelio Saraiva:** ó. né? Os lotes e esse dinheiro. Eu tava vendo aqui até que ela me mandou mensagem que ontem dormi um dinheiro lá na SCD no nosso caixo e não deveria ter dormido. Eu preciso validar o que que aconteceu. Mas a gente tá conseguindo evoluir e a gente também vai evoluir naquela questão que eu comentei com você que é da gente tentar colocar o motor de antifraude. Com certeza essa semana não vai ser melhor solução do universo nem nada, mas a gente começar a colocar alguma coisa e pensar pro futuro o que que seria um motor de antifraude pro momento do desembolso, né? Угу.

**Ricardo Forcano Garcia:** OK. Não, a minha preocupação é que eu acho que agora temos ese proceso de represamento, que é uma boa solução, al menos curto prazo para ter maior eh segurança conos desenvolos que estamos facendo, mas não teño claro que impacto iso está tendo ou não tendo desde o punto de vista

  
  

### **00:44:41**

  

**Aurelio Saraiva:** Угуm.

**Ricardo Forcano Garcia:** da experiencia do cliente, o negócio etcera porque en un extremo se tivera impacto poderíamos pouco a pouco converter esse processo no novo

**Aurelio Saraiva:** M.

**Ricardo Forcano Garcia:** processo para que temos una maior seguran al menos próximos meses má si que está tendo impacto na experiencia do cliente

**Aurelio Saraiva:** M.

**Ricardo Forcano Garcia:** en o negócio e o fibo é que é un proceso que é seguro mas que un pouco ruín então deberíamos ver até quando temos esse processo activo quando desativamos etc visibilidade de como os times de negócio están vendo o impacto diso

**Aurelio Saraiva:** Tá ruim para eles. O time de CX tá passando bastante dificuldade porque o volume de atendimento em CX subiu. Eh, ontem eles chegaram a ficar com uma fila de 1000 pessoas tentando contato com eles. Eh, hoje essa fila acho que caiu para uns 300. E não é só isso, obviamente, mas o o fato do desembolso estar demorando impactou também a fila de CX, que já tava alta por outros motivos. Então ali já tá meio ruim,

**Ricardo Forcano Garcia:** Так.

**Aurelio Saraiva:** piorou um pouco.

  
  

### **00:46:01**

  

**Aurelio Saraiva:** Eh, do lado de consignado, a gente já sabe pelo produto que o lead time do desembolso é muito importante. O cliente, mesmo com um contrato assinado com a gente, como ele participou de um leilão e ele recebe várias ofertas, ele desiste muito rápido porque o dinheiro não caiu na conta dele e ele vai pro concorrente.

**Ricardo Forcano Garcia:** Так.

**Aurelio Saraiva:** Então, a gente viu já assim que dobrou o volume de pedidos de cancelamento em decorrência do desembolso que não caiu. Eh, então acho que para consignado, como a questão do lead time e é um processo que o cliente às vezes em 15 minutos faz toda a contratação, é o que tá sinalizando mais,

**Ricardo Forcano Garcia:** Ya,

**Aurelio Saraiva:** tá?

**Ricardo Forcano Garcia:** si é o tema crítico, non? Que ao mesmo tempo é o tema menos importante porque o que é o menor, não?

**Aurelio Saraiva:** Sim. Hum.

**Ricardo Forcano Garcia:** Então, não sei como como ven aí vocês,

**Aurelio Saraiva:** A média faz

**Ricardo Forcano Garcia:** Mateus, esse tema, não?

**Aurelio Saraiva:** sentido esse dado que a Nal tá tá comentando, Ricardo. Eh, porque a média de pagamentos que tem ficado no dia tá na casa dos 900. Uhum.

  
  

### **00:47:11**

  

**Aurelio Saraiva:** Todos os dias, em torno de 900 pagamentos na casa de R 4.5 milhões deais retidos em fechamentos. Uhum.

**Ricardo Forcano Garcia:** Certo. M.

**Aurelio Saraiva:** Foram os os dias que a gente ficou eh fazendo esse fechamento em lotes. Então, o que eu falei com o Edu, eh, especialmente, claro, é que tem uma série de validações hoje que a gente aplicou, né, validações no desembolso que não existiam e que a gente entende que talvez não vamos ter um rollback disso. a gente vai continuar tendo validações de segurança na hora do desenvolve que até então a gente não tinha como melhorias. Eh, mas isso também não tem a ver com fazerem watches de 2 horas, né? Então, acho que a gente pode começar a pensar em talvez flexibilizar um pouco mais e esse timing de 2 horas, considerando que a gente tá aplicando uma série de validações de segurança antes do desenvolvo. Uhum. Então,

**Ricardo Forcano Garcia:** Si,

**Aurelio Saraiva:** enfim, mais o

**Ricardo Forcano Garcia:** porque tambén de novo depende do produto, non? Eu acho que se essas 2 horas para home equity é irrelevante, non?

  
  

### **00:48:23**

  

**Ricardo Forcano Garcia:** No, o cliente não vai ter problema por 2 horas en home equity, non? probablement que

**Aurelio Saraiva:** Mas como eh sai pela Oxi, a gente não a gente não origina na,

**Ricardo Forcano Garcia:** ok certo certo.

**Aurelio Saraiva:** mas mesmo auto é uma jornada mais lenta,

**Ricardo Forcano Garcia:** Sì.

**Aurelio Saraiva:** a gente ainda tá migrando pro alto serviço. Isso eu acho que o os maiores as maiores questões são consignadas e antecipação salarial. Eh, de todos eu não mexeria ainda na antecipação salarial. Antecipação salarial deixaria ainda com 2 horas. O ante esse tipo ainda tá no Dexter, a gente sabe que é uma arquitetura mais legada e que tem mais probabilidade de falha do que o novo

**Ricardo Forcano Garcia:** Ja.

**Aurelio Saraiva:** consignado. Aí o novo consignado, eu acho que a gente podia ver se a gente conseguia reduzir o tempo para uma hora. Não dá para não dá para deixar praticamente o time que is é assignado ainda. É assim e a gente beleza colocar um teto ali de olha só a pessoa tá tentando pegar mais de R$ 10.000 e beleza sorrir preza.

  
  

### **00:49:24**

  

**Aurelio Saraiva:** Mas assim, porque de certa forma a gente tem um bline ali assim de de algumas, mas essa é a conversa que a gente vai ter hoje, na minha visão, hoje sexta na motor de antifraude com inclusive aqui na o time de Infosse e o time de fraude. Acho que a gente tem que definir as regras por alguns produtos e colocar essas regras em algum motor, mesmo que seja improvisado agora, para dar um mínimo de segurança à gente, para tentar restabelecer um pouco o volume dos desembolsos. Eu não colocaria agora nada numa velocidade maior, por pior que seja o cenário pro negócio, sem a gente ter essa questão, eh, a volometria tá normal, eh, ou então o valor tá normal, ou esse mesmo CPF já passou algumas vezes e já tá com vários pedidos, algumas regrinhas, sabe? Aham. Eu acho que a gente

**Ricardo Forcano Garcia:** Mas essa primeira versão do motor de antifraude no desembolso, você falou que vai estar na sexta.

**Aurelio Saraiva:** é essa a minha proposta, mas a gente depende também da conversa com outras áreas, outras pessoas, pra gente conseguir fazer isso até sexta-feira.

  
  

### **00:50:27**

  

**Ricardo Forcano Garcia:** OK. Não, eu concordo con iso, non? porque non podemos ter o proceso trabado durante moitas semanas tambén porque

**Aurelio Saraiva:** Uhum.

**Ricardo Forcano Garcia:** entendo que que o comportamento do atacante non está sendo tan activo, no nos últimos Ok.

**Aurelio Saraiva:** Ah, está. Na verdade, eh, ele vai e volta. Eh, agora mesmo tava vendo alguns alertas relacionados à tentativa no Dexter. Por isso que eu tava um pouco distraído aqui. Eh,

**Ricardo Forcano Garcia:** Ok. Ok.

**Aurelio Saraiva:** isso.

**Ricardo Forcano Garcia:** Não,

**Aurelio Saraiva:** Mas mas Só não tem novos sucessos,

**Ricardo Forcano Garcia:** mas não bom Sì,

**Aurelio Saraiva:** tá? Se

**Ricardo Forcano Garcia:** no tal vez o plano podría ser no combinar con resto do para tratar de ter no motor antifra no desembolso na primera versão básica con algunas reglas e cono si poder na próxima semana flexibilizar no caso de consign que é onde temos un mayor volume de transações que fic travadas e onde o tempo de resposta importante, não?

**Aurelio Saraiva:** Uhum. 80% é con

**Ricardo Forcano Garcia:** Então vocês podem pensar como compartilhar no canal do incidente como seria essa proposta de flexibilização assumendo que nós estáamos a

  
  

### **00:51:48**

  

**Aurelio Saraiva:** Uhum.

**Ricardo Forcano Garcia:** ter ese motor eh antifra no desembolso,

**Aurelio Saraiva:** Tá bom. Ô Ricardo, eu tenho uma pauta, mas é sobre o material para discussão com o Sérgio amanhã sobre memória transversal. Acho que não é mais vai lidar com você porque ficou 30 minutinhos só. Eh, mas amanhã a gente tem uma discussão com o Sérgio sobre memória transversal e a gente, como tinha uma hora, a gente ia passar um pouco mais no detalhe nessa nessa discussão, tentar definir com clareza o que que é a memória transversal e afins. para uma falar sobre a proposta de arquitetura e para uma demonstração, mas acho que não vai dar tempo.

**Ricardo Forcano Garcia:** No, eu iria aos conceitos básicos que fal que queremos dizer quando falamos de memoria transversal, como essa memoria é compartilhada entre aentes que fican em diferentes sistemas en medida estamos almacenando o histórico de Todo iso e aos conceitos básicos para alar conceptual sobre o tema. Logo nos detalles técnicos dear para momento.

**Aurelio Saraiva:** Beleza. Aí eu acho que então umas etapas lá que mostra para onde vai cada coisa pode ajudar a trazer claridade sobre isso. Beleza? Até uma manhã.

**Ricardo Forcano Garcia:** OK, perfeito. Fechamos então. Não.

**Aurelio Saraiva:** Sim.

**Ricardo Forcano Garcia:** OK. Obrigado. Ciao. Ciao.

**Aurelio Saraiva:** Obrigada. Cau\! Alô \!

  
  

### **A transcrição foi encerrada após 00:53:37**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr