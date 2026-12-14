# ð Observações  

 jun. 22, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA2MjJUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1pWThnqIafy0m4Bu8E7VY7qXMaZ1B3VTiVJLBvO4QUz4/edit?usp=drive_web&tab=t.pkbhazc6y0p9) 

  
  

### Resumo

Discussão abordou validações de residência e priorização estratégica do projeto de renda para o trimestre.  
  
**Validação em ambiente staging**  
Identificaram-se erros de permissão de documentos em dispositivos móveis e coordenou-se a validação em staging. A documentação da solução de comprovante de residência avança enquanto aguarda definições sobre a jornada.  
  
**Ajustes de interface visual**  
Finalizou-se a correção de rodapés abrangendo biometria e documentoscopia. O fluxo de introdução está em fase de conclusão para alinhar a experiência do usuário.  
  
**Priorização estratégica de renda**  
Decidiu-se priorizar o projeto de renda para garantir a entrega trimestral. A estratégia foca na liberação incremental da experiência de renda fixa, utilizando dados da API de pessoa para consistência.

  
  

### Próximas etapas

  - \[Guilherme Malinski\] Contato Vinicius: Enviar o arroba do Vinicius no Slack para a equipe.
  - \[Gustavo Akira Uekita\] Testar Residência: Realizar testes do fluxo de comprovante de residência em staging com o Vinicius.
  - \[Gustavo Akira Uekita\] Publicar Documentação: Disponibilizar o link da documentação do comprovante de residência para consulta da equipe.
  - \[Thiago Lobo Da Silva\] Criar Tela: Desenvolver a tela de sucesso do fluxo.
  - \[Thiago Lobo Da Silva\] Apoiar Residência: Trabalhar no fluxo de comprovante de residência assim que as tarefas atuais forem finalizadas.
  - \[Guilherme Malinski\] Compartilhar Spike: Enviar o link com detalhes da spike de renda no canal do Slack.
  - \[Henrique Luiz Sousa\] Fornecer Épico: Disponibilizar o épico de renda para o Gustavo.
  - \[Gustavo Akira Uekita\] Executar Spike: Realizar o estudo de spike de renda baseando-se na versão da V2.
  - \[Gustavo Akira Uekita\] Criar Tarefa: Criar uma tarefa de spike de renda após o recebimento do épico.

  
  

### Detalhes

  - **Comprovante de Residência - Erro de Permissão**: Gustavo Akira Uekita identificou um caso de borda envolvendo strings de erro de permissão para documentos de residência, que ocorre quando usuários negam permissões de câmera ou upload em dispositivos iOS ou Android, impactando aproximadamente 0,0001% da base de usuários. Gustavo Akira Uekita está finalizando o guia de integração de componentes, concentrando-se nos widgets enquanto esclarece a abordagem para componentes web personalizados ([00:01:40](https://docs.google.com/document/d/1pWThnqIafy0m4Bu8E7VY7qXMaZ1B3VTiVJLBvO4QUz4/edit?ouid=108913238464406425154#heading=h.m7iaz7o1sk3x)).
  - **Testes em Staging de Residência**: Guilherme Malinski contatou a equipe de orquestração e coordenou com Vinícius para testar o componente de residência no ambiente de staging, que será criado pela referida equipe. Gustavo Akira Uekita pretende finalizar essa etapa e trabalhar com Vinícius para a validação em staging, ressaltando que a responsabilidade da validação permanecerá com a equipe de orquestração ([00:03:11](https://docs.google.com/document/d/1pWThnqIafy0m4Bu8E7VY7qXMaZ1B3VTiVJLBvO4QUz4/edit?ouid=108913238464406425154#heading=h.2jkcgrdwymdt)).
  - **Fluxo de Introdução e Testes**: Thiago Lobo Da Silva está trabalhando no fluxo de introdução, com o objetivo de concluí-lo entre hoje e amanhã, seguindo instruções deixadas por Luiz. Thiago Lobo Da Silva abriu um pull request para a correção do footer e revisou o fluxo de permissão negada enviado por Gustavo Akira Uekita ([00:06:55](https://docs.google.com/document/d/1pWThnqIafy0m4Bu8E7VY7qXMaZ1B3VTiVJLBvO4QUz4/edit?ouid=108913238464406425154#heading=h.qg720xx82nsl)).
  - **Validações em Staging e Funcionalidades**: Gustavo Akira Uekita observou que Luiz concluiu a documentação de staging e um pull request para um novo endpoint, visando permitir a troca de provedores em testes de staging e produção ([00:06:55](https://docs.google.com/document/d/1pWThnqIafy0m4Bu8E7VY7qXMaZ1B3VTiVJLBvO4QUz4/edit?ouid=108913238464406425154#heading=h.qg720xx82nsl)). Gustavo Akira Uekita também submeteu um pull request relacionado à permissão negada de upload de arquivo, esclarecendo com Erika Miwa Takahama que usuários de desktop raramente enfrentam esse problema em comparação a cenários móveis específicos ([00:08:20](https://docs.google.com/document/d/1pWThnqIafy0m4Bu8E7VY7qXMaZ1B3VTiVJLBvO4QUz4/edit?ouid=108913238464406425154#heading=h.yfiobxojmjoz)).
  - **Documentação da Solução de Residência**: Gustavo Akira Uekita está concluindo a documentação da solução de comprovante de residência, mas aguarda definições sobre a jornada do cliente, especificamente sobre como passar a propriedade do ID ([00:09:27](https://docs.google.com/document/d/1pWThnqIafy0m4Bu8E7VY7qXMaZ1B3VTiVJLBvO4QUz4/edit?ouid=108913238464406425154#heading=h.iv03rc57u022)). Gustavo Akira Uekita pretende publicar a página com status de "bloqueado" para revisão da equipe, notando que outros pontos, como a criação de intenção, já estão finalizados ([00:11:40](https://docs.google.com/document/d/1pWThnqIafy0m4Bu8E7VY7qXMaZ1B3VTiVJLBvO4QUz4/edit?ouid=108913238464406425154#heading=h.8qycn5w8ncx)).
  - **Correções no Footer**: Erika Miwa Takahama questionou se a correção do footer aplicada por Thiago Lobo Da Silva destinava-se apenas ao componente de biometria ou se incluía a documentoscopia. Thiago Lobo Da Silva confirmou que a correção abrange ambos os casos e mencionou planos de implementar a tela de sucesso ([00:10:33](https://docs.google.com/document/d/1pWThnqIafy0m4Bu8E7VY7qXMaZ1B3VTiVJLBvO4QUz4/edit?ouid=108913238464406425154#heading=h.3a8cp0k5e705)).
  - **Priorização do Projeto de Renda**: Henrique Luiz Sousa expressou preocupação com o prazo de entrega do projeto para o final do trimestre e solicitou que a equipe priorize o projeto de "renda". Foi decidido que Gustavo Akira Uekita prestará suporte a Vinícius para a validação de residência em staging, enquanto mantém o foco na priorização de "renda", e Thiago Lobo Da Silva passará a atuar no projeto de "renda" assim que encerrar as tarefas atuais ([00:11:40](https://docs.google.com/document/d/1pWThnqIafy0m4Bu8E7VY7qXMaZ1B3VTiVJLBvO4QUz4/edit?ouid=108913238464406425154#heading=h.8qycn5w8ncx)) ([00:13:43](https://docs.google.com/document/d/1pWThnqIafy0m4Bu8E7VY7qXMaZ1B3VTiVJLBvO4QUz4/edit?ouid=108913238464406425154#heading=h.bzvs0wf9pil)).
  - **Estratégia de Entrega da Experiência de Renda**: Guilherme Malinski detalhou o plano de entrega, citando uma data alvo para o dia 26. A estratégia envolve liberar a experiência de "renda fixa" (CLT) primeiro, seguida por outros perfis como funcionários públicos e aposentados, permitindo que a equipe de orquestração configure seu funil de leads para a nova arquitetura de forma incremental ([00:16:09](https://docs.google.com/document/d/1pWThnqIafy0m4Bu8E7VY7qXMaZ1B3VTiVJLBvO4QUz4/edit?ouid=108913238464406425154#heading=h.u5h3wjg37w3j)).
  - **Consulta de Informações de Renda**: Gustavo Akira Uekita confirmou com Marcelinho que as informações de renda serão obtidas de "person" (V2) em vez de dados de "trabalho". Henrique Luiz Sousa explicou que a equipe deve utilizar o endpoint de histórico na API de "person" para listar os dados por versão, garantindo a consistência das informações ([00:17:59](https://docs.google.com/document/d/1pWThnqIafy0m4Bu8E7VY7qXMaZ1B3VTiVJLBvO4QUz4/edit?ouid=108913238464406425154#heading=h.gcg3apjhthkz)). Gustavo Akira Uekita criará uma tarefa de Spike baseada nesta definição ([00:19:05](https://docs.google.com/document/d/1pWThnqIafy0m4Bu8E7VY7qXMaZ1B3VTiVJLBvO4QUz4/edit?ouid=108913238464406425154#heading=h.29841zxq1s8i)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=9qnE32pT05QV3DbpcCUcDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 22, 2026

## \[Trust\] Daily - Transcrição

### 00:01:40

  

**Gustavo Akira Uekita:** Fala. Bom dia.

**Thiago Lobo Da Silva:** Bom dia.

**Gustavo Akira Uekita:** Tchau. Beleza,

**Thiago Lobo Da Silva:** Beleza.

**Gustavo Akira Uekita:** cara. Abri um pé lá do lá do permission de error string para documento e para comprom de

**Thiago Lobo Da Silva:** Molda.

**Gustavo Akira Uekita:** residência. Ele é uma tela que existe, mas assim, eu percebi que ela só vai funcionar em casos muito específicos. É tipo assim, quando o usuário no iOS ou no ou no Android tiver numa web viw e na web viw ele não permitiu o uso da câmera dentro do aplicativo da do upload dentro do

**Thiago Lobo Da Silva:** M.

**Gustavo Akira Uekita:** aplicativo, aí sim a gente vai ter aquele negócio. Mas até até ali é tipo 0.0001% da nossa C eBay,

**Thiago Lobo Da Silva:** Não,

**Gustavo Akira Uekita:** da nossa base de usuários, mas

**Thiago Lobo Da Silva:** vamos bora.

**Gustavo Akira Uekita:** feita. Eu também já tô terminando o guia de integração já de componentes, só que como não ficou muito claro na minha cabeça como a gente vai fazendo na parte lá de custom web, eu só fiz do widget por enquanto.

  
  

### 00:03:11

  

**Thiago Lobo Da Silva:** Boa.

**Guilherme Malinski:** E aí,

**Gustavo Akira Uekita:** Vai aqui.

**Thiago Lobo Da Silva:** Ja.

**Gustavo Akira Uekita:** Bom

**Guilherme Malinski:** galera? Ô,

**Gustavo Akira Uekita:** dia,

**Guilherme Malinski:** o eu falei com o pessoal de orquestração na sexta, dá para chamar o Vini já para poder testar. o componente de residência em stagem, tá? Eles conseguem criar um ambiente lá só pra gente testar, tá? Eu vou te mandar o arroba dele ali.

**Gustavo Akira Uekita:** aí foca aí já a gente já testa em stagem. Então,

**Guilherme Malinski:** Aí finaliza esse logo. Se precisar de algum ajuste, a gente já faz.

**Gustavo Akira Uekita:** hum,

**Guilherme Malinski:** Já finaliza aí.

**Gustavo Akira Uekita:** apesar de que eu acho bem difícil precisar de um

**Guilherme Malinski:** Ah, eu também acho. Você testou em local ali já.

**Gustavo Akira Uekita:** ajuste.

**Guilherme Malinski:** É, é no mais é a jornada e mandar para validação na certa, né? Deve ter muita

**Gustavo Akira Uekita:** Se Ah,

**Guilherme Malinski:** coisa.

**Gustavo Akira Uekita:** na verdade nem mandar paraa validação, a validação vai ficar do lado deles.

  
  

### 00:04:09

  

**Gustavo Akira Uekita:** É que, tipo assim, eles vão chamar depois como eles fazem documentoscopeira.

**Guilherme Malinski:** Ah, sim.

**Gustavo Akira Uekita:** Eu não outra documentoscopia. Então, tipo, o nosso essa parte é só mandar o documento.

**Guilherme Malinski:** Угуm.

**Gustavo Akira Uekita:** É só mesmo para ver se não vai ter nenhum bug visual com a jornada, etc., Mas acho que não.

**Erika Miwa Takahama:** Bom dia,

**Guilherme Malinski:** É, bom dia. Ja.

**Gustavo Akira Uekita:** Jo. Mandar mensagem pro Henrique para ver se ele vem, senão a gente já começa a dele. Onde

**Henrique Luiz Sousa:** E aí, gente? Bom

**Gustavo Akira Uekita:** Henrique é?

**Erika Miwa Takahama:** Bom dia,

**Thiago Lobo Da Silva:** Bom

**Guilherme Malinski:** B

**Henrique Luiz Sousa:** dia,

**Gustavo Akira Uekita:** Como o D falou que vai iniciar um pouco mais tarde hoje compensando no

**Thiago Lobo Da Silva:** dia,

**Gustavo Akira Uekita:** final. Então vamos já iniciar daí compartilhar minha tela aqui. Tá vendo minha tela? Vou começar pelo Thiago.

**Thiago Lobo Da Silva:** boa. Essa de testes, o Luiz já me passou uma instrução hoje de manhã antes dele ficar ausente nesse período, né?

  
  

### 00:06:55

  

**Thiago Lobo Da Silva:** Aí vou seguir os testes aqui. Acho que entre hoje e amanhã, no máximo, a gente deve completar esse fluxo da introdução. E a tela ali embaixo, né, que é a de introdução, né, fixar o fut ali já tá pronto também. Tô abrindo o pé agora. Aí já manda para cor de review e já dei um review também agora de manhã no no fluxo de denide ali que o Aquira subiu. Ã, e é isso, sem impedimentos e tudo certo.

**Gustavo Akira Uekita:** Boa.

**Thiago Lobo Da Silva:** Так.

**Gustavo Akira Uekita:** O Luiz, ele falou que ele já tava terminando a parte de dos testes em stage, né? Ele já terminou a parte stage doc. Eu vi esse, eu aprovei esse PR aqui que ele adicionou um end point novo para colocar para fazer as trocas de provider tanto em stage quanto em prodis os testes. Essa validação este, eu acho que ele tava em progress já também. Da minha parte, eu já o Gu falou que a gente pode já pode testar lá com Vinícius. Eu vou falar com o Vinícius pra gente poder testar essa o ação enging stage do fluxo de comprovante de residência.

  
  

### 00:08:20

  

**Gustavo Akira Uekita:** Eu também subi um PR hoje, o Thiago já viu que é a parte de denonde quando o cliente não dá permissão pra gente ter fazer o upload do arquivo. Ã, eu percebi que na maioria das casos no web, no browser ele ele vai ele vai permitir ã quando você tá no computador, etc. Quando você tá no Android, no iOS, tem esses casos específicos que você realmente pode dar um denide na permissão. Eh, e eu também já tô fazendo a

**Erika Miwa Takahama:** Perdão, quer quer falar esse ponto?

**Gustavo Akira Uekita:** docum,

**Erika Miwa Takahama:** Só ia falar do comentar do outro que você comentou do desktop, mas desktop também tem como recusar, né?

**Gustavo Akira Uekita:** mas é bem específico, sabe? Tipo, é quase você tem que ir lá nas permissões direto. Você tem

**Erika Miwa Takahama:** Não, mas eh para mim,

**Gustavo Akira Uekita:** que

**Erika Miwa Takahama:** pelo menos quando eu faço, ele aparece para mim, tipo, permitir câmera, acesso à câmera na lateral, aí eu posso aceitar ou negar.

**Gustavo Akira Uekita:** Ah, não, sim, da câmera. Sim, é que eu tô eu tô falando especificamente do upload.

**Erika Miwa Takahama:** Ah, não tem câmera.

  
  

### 00:09:27

  

**Erika Miwa Takahama:** Ah, é verdade, verdade. Esqueci. tava confindo com

**Gustavo Akira Uekita:** do upload é bem específico.

**Erika Miwa Takahama:** câmera.

**Gustavo Akira Uekita:** Você teria que eh tirar a permissão do seu browser, acessar seu arquivos dentro do seu computador.

**Erika Miwa Takahama:** É verdade. Faz sentido. Na verdade.

**Gustavo Akira Uekita:** Então, no para casos de desktops, eh, provavelmente nunca vamos ter esse caso, mas para casos específicos de Android e iOS, a gente vai ter essa permissão. Em relação à solução, documentar solução, eu já tô terminando a página.

**Thiago Lobo Da Silva:** He.

**Gustavo Akira Uekita:** Ã, tô esperando algumas definições de customer jour, né, que a gente conversou na sexta-feira. Tô vendo se eles vão colocar lá se vai ser uma props ou se vai ser alguma coisa diferente. Mas tendo essa confirmação, eu já publico a a página, deixo para vocês verem. Beleza?

**Thiago Lobo Da Silva:** Beleza.

**Gustavo Akira Uekita:** Eh, da minha parte é isso. Eu vou continuar os testes, eu vou começar os testes em stage, então com V essa hoje. E é isso, pessoal.

  
  

### 00:10:33

  

**Gustavo Akira Uekita:** Mais algum ponto de pós

**Erika Miwa Takahama:** Eh, só tirar uma dúvida,

**Gustavo Akira Uekita:** dele?

**Erika Miwa Takahama:** ti. A a tesca que você fez de fixar o botão lá embaixo no footer, ele é só pro componente de biometria ou ele já tá com eh contemplando documentoscopia também?

**Thiago Lobo Da Silva:** Eu acho que é só biometria.

**Erika Miwa Takahama:** Tá? Só para eu saber para Ah,

**Thiago Lobo Da Silva:** Ah, mas tem um bloque também. Eu vou pegar nele lá.

**Erika Miwa Takahama:** tem.

**Thiago Lobo Da Silva:** Tem, tá os dois ali no reto.

**Erika Miwa Takahama:** Ah, tá beleza. Só para saber se precisava pedir para criar uma outra separada.

**Thiago Lobo Da Silva:** Tranquilo. Não,

**Erika Miwa Takahama:** Obrigada,

**Thiago Lobo Da Silva:** tá beleza.

**Henrique Luiz Sousa:** Eu

**Thiago Lobo Da Silva:** Aí já pego a tela de sucesso hoje também. Nem tinha combinado lá no na trade da sexta-feira.

**Gustavo Akira Uekita:** Boa. Mais algum ponto, pessoal?

**Henrique Luiz Sousa:** a, eu tenho um eh rapidão, tá? Você tá fazendo a documentação aqui, né, da de residência.

  
  

### 00:11:40

  

**Henrique Luiz Sousa:** Quando que você acha que fecha ela pra gente já?

**Gustavo Akira Uekita:** Ah, pra gente já ir

**Henrique Luiz Sousa:** Ah, não, pera aí que eu acho que eu tô me confundindo um pouquinho. Pera aí.

**Gustavo Akira Uekita:** Bravo\!

**Guilherme Malinski:** Acho que é isso mesmo,

**Henrique Luiz Sousa:** A gente tem a spike é,

**Guilherme Malinski:** né? Acho que é isso mesmo.

**Henrique Luiz Sousa:** a gente tem que puxar as de renda também, né? Tá, eu tô preocupado, na verdade, com e a gente iniciar logo com foco, né,

**Guilherme Malinski:** Isso.

**Henrique Luiz Sousa:** de renda para tentar fechar ainda dentro do quarter,

**Gustavo Akira Uekita:** Uhum.

**Henrique Luiz Sousa:** tá

**Gustavo Akira Uekita:** Ah, da da documentação da solução de comprovante de residência.

**Henrique Luiz Sousa:** aí,

**Gustavo Akira Uekita:** Na verdade, já tá pronto. Eu já tô,

**Henrique Luiz Sousa:** tá?

**Gustavo Akira Uekita:** eu só tô esperando definições. Então, vou colocar em blocked para, se vocês quiserem ir já lendo, na verdade eu vou publicar, vou colocar o link já para vocês irem lendo, mas para ter ciência não vai estar completo por causa das definições lá de customer jour e web para ver como eles vão passar a prop de doy id, tá?

  
  

### 00:12:40

  

**Gustavo Akira Uekita:** Sem ser uma página lá dentro.

**Henrique Luiz Sousa:** Mm.

**Gustavo Akira Uekita:** H, mas de resto já tá pronto. Eu já coloquei todos os outros pontos de trush, como criar intenção, etc. Específico pro comprovante de residência.

**Henrique Luiz Sousa:** Tá

**Gustavo Akira Uekita:** Eu já eh mas eu também ia começar hoje as validação do teste do

**Henrique Luiz Sousa:** bom.

**Gustavo Akira Uekita:** do staging com o Vin. Ou eu vou falar ou eu posso falar para testar também e ia falar qualquer coisa se

**Henrique Luiz Sousa:** Hum.

**Gustavo Akira Uekita:** tivesse algum problema.

**Henrique Luiz Sousa:** Tá. E o de renda a

**Gustavo Akira Uekita:** O de renda seria após essas validações em stage.

**Henrique Luiz Sousa:** após isso, né?

**Gustavo Akira Uekita:** Ou a gente pode mudar a ordem também. A gente, eu converso o spike de renda e a gente fala com o Vini para ele testar e se tiver algum problema a

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** gente pode, ele aciona a gente e a gente dá um, a gente dá suporte.

**Henrique Luiz Sousa:** Tá? Olha só, a gente tem essa semana e mais dois dias da semana que vem,

**Gustavo Akira Uekita:** Угу.

  
  

### 00:13:43

  

**Henrique Luiz Sousa:** né? Eu sei que já tá apertado o prazo, mas eu queria chegar o máximo possível perto de pronto. Então, para isso, a gente precisa ter uma pessoa focada nesse comprovante, né? Tipo, dedicada ali sem sem dar atenção pros outros assuntos. Eh, que que vocês acham que é melhor a gente fazer nesse nesse cenário para ter alguém

**Gustavo Akira Uekita:** Eu

**Henrique Luiz Sousa:** focado?

**Gustavo Akira Uekita:** acredito que a gente pode deixar o o pessoal testando comprovante de renda, né, de residência, ã, em stage, sem problemas, eles vão no ritmos deles para eles poderem ir testando, vendo se tem algum problema, eles podem nos reportar, ã, e a gente poder começar a focar no de renda pra gente fazer a spa. que fazer a parte de de alterações também e já poder já puxar o plano de ação pra gente poder executar isso em paralelo. Pelo menos se alguém se liberar, a gente já faz duas, trê, duas pessoas já puxando comprovante de renda.

**Henrique Luiz Sousa:** Tá bom. Ã, tá. Eu eu iria sugerir pro Thago entrar já junto com você no comprovante. Eh, você tem algumas atividades que estão em andamento, né, Thago, aqui, mas não puxa outras novas, não.

  
  

### 00:15:04

  

**Henrique Luiz Sousa:** Já já vem para para esse de comprovante também. Vamos tentar aí o Akira eh tenta já pôr como foco a eh desbloquear o o de renda. Eh, sei que você tem que dar um apoio também pro pro Vinícius para testar, mas tem, por favor, coloca como como prioridade da semana o o de renda. O Thaago, assim que fechar as as tesques que estão com ele, entra também no comprovante. Vamos tentar paralelizar, ver o máximo que a gente consegue. Ã, essas de biometria e documentoscopia, se elas não entrarem agora no na até semana que vem, não tem tanto problema. Mas eh para nós é um pouco ruim a a tela do do de renda não

**Thiago Lobo Da Silva:** Ja.

**Henrique Luiz Sousa:** entrar, né? Então vamos seguir com esse foco. Aqui já prioriza o o de renda e o Thiago prioriza encerrar o que ele tá tocando aí para já entrar também.

**Thiago Lobo Da Silva:** Beleza,

**Henrique Luiz Sousa:** Beleza?

**Gustavo Akira Uekita:** Beleza.

**Henrique Luiz Sousa:** Fala aí, Gui.

**Thiago Lobo Da Silva:** vai falar em conjunto aqui.

**Guilherme Malinski:** É,

**Thiago Lobo Da Silva:** M.

**Guilherme Malinski:** era um pouco disso que eu ia comentar também,

  
  

### 00:16:09

  

**Henrique Luiz Sousa:** Boa.

**Guilherme Malinski:** porque a galera tá marcou uma data de entrega lá na semana passada, na sexta-feira, na agenda. Acho que era dia, agenda que eu vou lembrar.

**Henrique Luiz Sousa:** É dia 26,

**Guilherme Malinski:** Acho que era.

**Henrique Luiz Sousa:** não é? Eles queriam que a gente entregasse mais ou menos o fim dessa semana para eles começarem a testar a semana que vem,

**Guilherme Malinski:** É isso.

**Henrique Luiz Sousa:** né?

**Guilherme Malinski:** E aí estourando dia 6 eles lançaram o segundo maiostão, se eu não me engano, né? E aí como a gente tava prevendo começar as telas de residência só no início do próximo mês, não ia dar pra gente fazer as tela de renda, né? pra gente começar a fazer isso.

**Gustavo Akira Uekita:** Угу.

**Guilherme Malinski:** Então, se a gente conseguir, pelo menos, eu tô detalhando lá na Spike agora para uma coisa que eu não tinha detalhado, que é qual experiência a gente deve começar para já ir liberando, sabe? Que daí seria de renda fixa. Uma vez que a gente faz a do asselareado CLT, eles conseguem configurar lá o funil de leads paraa nova arquitetura. Toda vez que for a profissão de CLT, libera a experiência, eles conseguem seguir lá, sabe?

  
  

### 00:17:05

  

**Guilherme Malinski:** Então, só pra gente ir entregando aos poucos, como lá tem quatro telas hoje, é uma paraa variável como um todo de todas as profissões da variável lá a de CLT tem mais três que der telinhas separadas.

**Gustavo Akira Uekita:** M.

**Guilherme Malinski:** A gente liberar uma do renda fixa ali, que é o CLT, por exemplo, a gente já pode pedir para eles irem testando. Liberou o funcionário público, já dá para liberar também. Aposentado, libera também. Aí eles vão liberando aos poucos lá porque a variável lá eles falaram que estão alinhando alguma coisa com o time de crédito ainda lá para poder Mas não é nem do nosso lado, é mais em outro funil, mas não ia atender, né? Eu detalhei isso lá também, tá? Eu mando ali no Slack depois no nosso canal o link do web,

**Gustavo Akira Uekita:** Hum.

**Guilherme Malinski:** tá?

**Gustavo Akira Uekita:** Já tem a tarefa de spike aqui para eu puxar aqui.

**Guilherme Malinski:** Não,

**Gustavo Akira Uekita:** Então,

**Guilherme Malinski:** a Spike não tem um épico criado só.

**Gustavo Akira Uekita:** beleza. Então, eu quando você passar o époco, eu crio uma tarefa de spike lá dentro para eu já puxar.

  
  

### 00:17:59

  

**Guilherme Malinski:** Tá bom.

**Gustavo Akira Uekita:** Hum. Ah, e eu confirmei com o Marcelinho, a gente não vai puxar a informação de trabalho, tá? De lance. A gente vai ter que puxar de perston mesmo.

**Guilherme Malinski:** Isso é pior ou é melhor?

**Gustavo Akira Uekita:** Eh, o Henrique que entende mais de persona, ele pode falar pra

**Henrique Luiz Sousa:** A gente tem que bater na V2, tá?

**Gustavo Akira Uekita:** gente.

**Henrique Luiz Sousa:** Se a gente vai pegar de person, a informação tem que tá direto lá na V2, né? O ideal é a gente não olhar para por paraas versões, né? Então,

**Gustavo Akira Uekita:** O Marcelin, na verdade, me falou que eu tenho que ver a dispersa específica que eles passarem pra gente,

**Henrique Luiz Sousa:** é, não, beleza, né?

**Gustavo Akira Uekita:** por causa que é por causa que ele falou que pode ter

**Henrique Luiz Sousa:** Desculpa, pode falar

**Gustavo Akira Uekita:** inconsistência. Então, quando a gente eles passarem a Person pra gente com a versão,

**Henrique Luiz Sousa:** aqui.

**Gustavo Akira Uekita:** tecnicamente aquela versão é a fonte da verdade pra gente naquele momento. Então, se houver alterações futuras no como se fala?

  
  

### 00:19:05

  

**Gustavo Akira Uekita:** na profissão dele, né? Se ele mudar no meio do caminho, que eu acho que é difícil também, né? Mas se ele mudar e a gente ele teria que fazer outra outra ingestão e fazer outros

**Henrique Luiz Sousa:** Uhum. Tá, tá bom. Tá bom. Então, a gente vai bater pela versão.

**Gustavo Akira Uekita:** pontos.

**Henrique Luiz Sousa:** Tem um end point lá na na person de histórico, né, que é onde que é onde a gente lista por versão. Então a gente pega

**Gustavo Akira Uekita:** Boa. Aí eu já vou fazer o spike baseado nisso.

**Henrique Luiz Sousa:** nele.

**Gustavo Akira Uekita:** Vai ter que fazer algumas alterações no backend por causa das questões de do tipo de renda principal e renda adicional, né? Mas é isso. Mais algum ponto, pessoal? Então é isso, pessoal. Fechou.

**Henrique Luiz Sousa:** Não.

**Gustavo Akira Uekita:** Um bom dia, um bom trabalho, um bom almoço e uma boa semana para vocês.

**Henrique Luiz Sousa:** Valeu, gente.

**Thiago Lobo Da Silva:** Boa semana,

**Henrique Luiz Sousa:** Boa semana para todos.

**Thiago Lobo Da Silva:** pessoal.

**Erika Miwa Takahama:** Ol pessoal

**Guilherme Malinski:** Galera,

**Thiago Lobo Da Silva:** Vamos lá.

**Guilherme Malinski:** vou S.

**Henrique Luiz Sousa:** Falou.

  
  

### A transcrição foi encerrada após 00:20:15

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr