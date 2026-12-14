# ð Observações  

 jun. 5, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA2MDVUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1NPBFJhHy-nCRdVoFodHqfphNCngqfm3TskSmmpHSpcs/edit?usp=drive_web&tab=t.47ey9flqvylx) 

  
  

### Resumo

Revisão técnica abordou bloqueios de desenvolvimento no SDK, estratégia do App Shell e status da tela Renda.  
  
**Bloqueios Técnicos e SDK**  
Restrições do SDK impedem testes locais devido a chamadas bloqueadas de host local. A solução envolve criar um App Shell para atuar como servidor web e viabilizar testes.  
  
**Status da Integração Lead**  
Testes de integração enfrentam dificuldades em ambiente de staging com recusas de empréstimo. Alternativa via instalação do aplicativo está sendo configurada para permitir a continuidade do fluxo.  
  
**Desenvolvimento do Componente Renda**  
Adaptação do componente de residência para renda está em andamento, lidando com complexidade de renda variável e anexos. Testes com usuários serão realizados na próxima semana.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Luiz Morais\] Finalizar testes: Concluir os testes locais e disponibilizar o link do formulário para a equipe testar.
  - \[Erika Miwa Takahama\] Testar componente renda: Realizar testes do componente de renda na plataforma Person na próxima semana.

  
  

### Detalhes

  - **Bloqueio nos testes locais**: Luiz Morais reporta um bloqueio nos testes locais do "edit", causado por restrições do SDK que impedem chamadas de "local host" ao se comunicar com o fornecedor, impossibilitando a visualização do SDK completo ([00:00:00](https://docs.google.com/document/d/1NPBFJhHy-nCRdVoFodHqfphNCngqfm3TskSmmpHSpcs/edit?ouid=108913238464406425154#heading=h.svgz1drqg291)).
  - **Testes de integração com Lead Form**: Luiz Morais está testando a integração com o "lead form", mas encontra dificuldades em ambiente de "staging" devido a recusas de empréstimo, possivelmente ligadas a dados como CPF. A pessoa informou que Mateus sugeriu uma alternativa por meio da instalação do aplicativo, e Luiz Morais está configurando esse caminho para dar continuidade ao teste ([00:02:59](https://docs.google.com/document/d/1NPBFJhHy-nCRdVoFodHqfphNCngqfm3TskSmmpHSpcs/edit?ouid=108913238464406425154#heading=h.olpyrlirhuqb)).
  - **Estratégia de App Shell**: Atualmente, não é possível realizar testes de biometria via link no aplicativo por falta de um servidor web ([00:02:59](https://docs.google.com/document/d/1NPBFJhHy-nCRdVoFodHqfphNCngqfm3TskSmmpHSpcs/edit?ouid=108913238464406425154#heading=h.olpyrlirhuqb)). Luiz Morais planeja criar um "app shell" que servirá como servidor web e integrará as rotas de biometria, resolvendo a limitação para ambos os casos de uso. A previsão de Luiz Morais é concluir este segundo teste integrado ao "lead form" até a próxima terça-feira ([00:04:23](https://docs.google.com/document/d/1NPBFJhHy-nCRdVoFodHqfphNCngqfm3TskSmmpHSpcs/edit?ouid=108913238464406425154#heading=h.mxr44oxjrw7d)).
  - **Atualizações de PRs e componente de Renda**: Luiz Morais enviou seis novos "pull requests" (PRs) e revisou quatro PRs da equipe. Erika Miwa Takahama relata que o trabalho atual está focado no componente de renda, finalizando detalhes e planejando testes com usuários em "person". Luiz Morais sugere que, ao receber o componente, poderão ser necessários ajustes de responsividade na parte inferior da tela ([00:05:38](https://docs.google.com/document/d/1NPBFJhHy-nCRdVoFodHqfphNCngqfm3TskSmmpHSpcs/edit?ouid=108913238464406425154#heading=h.xdpm9jn0mnaw)).
  - **Resumo de progresso para Henrique Luiz Sousa**: Após Henrique Luiz Sousa ingressar na reunião, Luiz Morais resume o progresso recente, mencionando a conclusão de quatro revisões, o envio de seis PRs e a documentação do item 27, restando apenas um item do "ID do Medal Web". Luiz Morais reitera o bloqueio técnico relacionado ao SDK e a necessidade do "app shell" para viabilizar os testes ([00:06:54](https://docs.google.com/document/d/1NPBFJhHy-nCRdVoFodHqfphNCngqfm3TskSmmpHSpcs/edit?ouid=108913238464406425154#heading=h.dn3nmr8i442h)).
  - **Desenvolvimento da tela de Renda**: Henrique Luiz Sousa questiona o status da tela de renda, e Erika Miwa Takahama esclarece que o desenvolvimento não está encerrado. A equipe está adaptando o componente de residência para a funcionalidade de renda, adaptando-se à complexidade de renda fixa e variável, além da capacidade de anexar múltiplos arquivos. Erika Miwa Takahama planeja realizar testes em "person" na próxima semana, com o objetivo de encaminhar a funcionalidade para refinamento na semana seguinte ([00:08:11](https://docs.google.com/document/d/1NPBFJhHy-nCRdVoFodHqfphNCngqfm3TskSmmpHSpcs/edit?ouid=108913238464406425154#heading=h.v5hrhdlniduo)) ([00:10:50](https://docs.google.com/document/d/1NPBFJhHy-nCRdVoFodHqfphNCngqfm3TskSmmpHSpcs/edit?ouid=108913238464406425154#heading=h.wynhshf30s4u)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=wJi40LzjabpAicmq12wmDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 5 de jun. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Luiz Morais:** M.  
**Erika Miwa Takahama:** Bom dia.  
**Luiz Morais:** Bom dia, Érica. Tudo  
**Erika Miwa Takahama:** Bom,  
**Luiz Morais:** bem?  
**Erika Miwa Takahama:** tem dúvida se ia rolar dele ou não? Não sei se hoje o pessoal tá trabalhando.  
**Luiz Morais:** Eu também fiquei. Eu sab emenda? Ah, não sabia que o Henrique ia emendar.  
**Erika Miwa Takahama:** Ah,  
**Luiz Morais:** Sei, não falou. Ontem a gente tava falando só de Akira, só que ele tá off. Thago também tá off.  
**Erika Miwa Takahama:** tá aqui também.  
**Luiz Morais:** Só o Gui perguntar aqui se o Gui vai  
**Erika Miwa Takahama:** É verdade.  
**Luiz Morais:** entrar.  
**Erika Miwa Takahama:** Ah, o Henrique também vai tirar, vai emendar. Não lembrava.  
**Luiz Morais:** Ah, ele falou foi  
**Erika Miwa Takahama:** Acho que ele mencionou em alguma dele, eu acho. Ка.  
**Luiz Morais:** tá seguindo. entrar. Mas antecipando aqui, eh, eu passei, eu dei por encerrado os testes do local do edit, só que ele tem um bloqueio que não dá para ver todas as telas, porque o SDK quando vai se comunicar com o fornecedor, ele não deixa a gente fazer chamadas de local host, então não poôde ver o SDK completo.  
   
 

### 00:02:59

   
**Luiz Morais:** Ainda passei pro teste agora integrado ao lead form. Eh, e aí esse teste deve fazer o a volta completa, só que é cheio de tem dois caminhos, né? Um para fazer o lead, gerar o lead preenchendo os formulários. Só que os formulários eu preenchi vários e deu negava o empréstimo. Acho que é tem alguns segredos em stage, né? Aquelas coisas tipo de CPF, etc. O Mateus passou outro caminho que é instalando um aplicativo para gerar lead, etc. Estou fazendo essa configuração desse aplicativo agora para dar continuidade nesse teste no leador e resumo todo esse  
**Erika Miwa Takahama:** Eu consigo testar em  
**Luiz Morais:** passo.  
**Erika Miwa Takahama:** stagem.  
**Luiz Morais:** Nesse momento ninguém consegue ainda porque direto no aplicativo não é possível porque ele não tem um servidor web, ele implanta no artifactory e viram ali. Nós vamos, não sei se na última deles você entrou, a gente discutimos sobre criar um appshell para ele poder ter um servidor web e a gente poder usar a biometria via link, mas é isso daí será depois, depois que terminar essa parte aqui.  
**Erika Miwa Takahama:** Tá.  
**Luiz Morais:** Então só dá para testar localmente. Ah, você vai conseguir testar pelo lead form.  
   
 

### 00:04:23

   
**Luiz Morais:** Assim que eu fazer o M, tô fazendo teste local primeiro para ver se eu seja de algum ajuste. Aí quando eu fizer o Mé, aí você vai conseguir fazer aquele lead form. Imagine que vai ser bem mais tranquilo do que o meu, porque aí eu consigo gerar o link por esse aplicativo, já passo a URL direto para vocês e vocês podem entrar e já fazer tudo passo a passo.  
**Erika Miwa Takahama:** Entendi. Então, a o caminho pelo leador dá para testar em staging e o caminho pro link não tem como ainda.  
**Luiz Morais:** Isso não tem como. Só quando a gente fizer esse outro apput que vai ficar escutando o servidor web,  
**Erika Miwa Takahama:** É isso. Eh, biometria os  
**Luiz Morais:** vai servir pros dois e vai criar um app que e vai escutar todas as rotas nossas e tá pensando  
**Erika Miwa Takahama:** dois.  
**Luiz Morais:** hoje o legado é trust apps e só que não combina tipo trust apps, h shell ou root para combinar com a nomenclatura do vai servir pros dois já eu tive Segunda-feira, se tiver algum impedimento,  
**Erika Miwa Takahama:** Да.  
**Luiz Morais:** talvez terça-feira já tenha terminado esse segundo teste também e aí já vai poder testar pelo L for.  
**Erika Miwa Takahama:** Да.  
**Luiz Morais:** Eu passo já o lead para vocês com a lá.  
   
 

### 00:05:38

   
**Luiz Morais:** Pass aqui daquele que ele tá em outra agenda aqui, tá em outro.  
**Erika Miwa Takahama:** Ah, é verdade. Tem GT  
**Luiz Morais:** Então ele não vai entrar, mas em resumo o que eu ia trazer para dele era essa parte aí para todo ficarem cientes.  
**Erika Miwa Takahama:** estratégico.  
**Luiz Morais:** Fora isso, viu mais seis seis novos PRs e revisei quatro pessoal dele.  
**Erika Miwa Takahama:** É,  
**Luiz Morais:** Isso.  
**Erika Miwa Takahama:** do meu lado não tenho nada, nenhum ponto extra. A gente tá mexendo mais no componente de renda agora. Então, a gente vai tá fechando os últimos detalhes e vai testar também com alguns usuários no  
**Luiz Morais:** Boa. Eu acho que quando eu te passar,  
**Erika Miwa Takahama:** person.  
**Luiz Morais:** talvez você vai querer fazer alguns ajustes de responsividade mesmo. Quando a gente carrega ele, a parte de baixo não aparece, mas tem um espaço em branco que poderia aparecer. Mas esses pequeno bem  
**Erika Miwa Takahama:** Tá bom. Oi,  
**Luiz Morais:** rum  
**Henrique Luiz Sousa:** E aí, gente, bom dia.  
**Erika Miwa Takahama:** bom dia. Pensei que você ia imendar hoje.  
**Henrique Luiz Sousa:** Não, eu  
   
 

### 00:06:54

   
**Erika Miwa Takahama:** Ai, eu ouvi em alguma dele,  
**Henrique Luiz Sousa:** não.  
**Erika Miwa Takahama:** eu até falei pro Luiz, falei: "Ah, acho que ele vai emendar".  
**Henrique Luiz Sousa:** Não, eu eu abri pro para todos os times a possibilidade, né, de de emendar quem quem quisesse, mas eu eu não já emendei um esse ano, já tá bom demais.  
**Luiz Morais:** Pronto, eu tava falando paraa Érica, eu vou voltar um pouco fazer mais resumido em eh em resumo,  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** desde a última dele, fiz quatro revisões, mandei mais seis PR e documento.  
**Henrique Luiz Sousa:** Угуm.  
**Luiz Morais:** 27. Só falta um último do do ID do Medal Web do do de documentos. Eh, dei por isso já errado já os testes locais. Mas lembrando que a gente não consegue rodar o Mino por causa do bloqueio do SDK, nem testar o standalone esteja ainda porque ele tá só no artifactor. a gente vai precisar criar aquele shell, aquele carinha lá que a gente conversou na última dele passei pros testes.  
**Henrique Luiz Sousa:** Uhum. Boa. E o Luiz travou ou foi o meu? Fui eu.  
**Erika Miwa Takahama:** Acho que ele travou.  
   
 

### 00:08:11

   
**Henrique Luiz Sousa:** Ele, né? Ah, então tá bom.  
**Erika Miwa Takahama:** Ih, coitado, travou feio o negócio. Aí o energia.  
**Henrique Luiz Sousa:** Deve ter caído. Да. É, agora foi mesmo. E é, deixa eu aproveitar, eh,  
**Erika Miwa Takahama:** Foi.  
**Henrique Luiz Sousa:** a gente tá fazendo já as telas de do de residência, né? Ou de renda já tá já tá todo fechado ou ainda tem  
**Erika Miwa Takahama:** Não tá fechado.  
**Henrique Luiz Sousa:** pendência?  
**Erika Miwa Takahama:** a gente precisou adaptar algumas coisas porque o a gente quer seguir o mesmo padrão de residência, só que o de renda é um pouco complicado porque tem a renda fixa e variável,  
**Henrique Luiz Sousa:** Uhum.  
**Erika Miwa Takahama:** né? Então,  
**Henrique Luiz Sousa:** Ah,  
**Erika Miwa Takahama:** a gente tá fechando alguns detalhes de texto mesmo,  
**Henrique Luiz Sousa:** tá.  
**Erika Miwa Takahama:** eh, revendo um pouco o componente que a gente, eh, alguns cards,  
**Henrique Luiz Sousa:** Угуm.  
**Erika Miwa Takahama:** né, do componente. Eh, e aí eh eu vou tentar testar na semana que vem no purson, aquela barraquinha de teste, só pra gente ter certeza que vai est certo o entendimento dessa tela.  
   
 

### 00:09:53

   
**Erika Miwa Takahama:** Eh,  
**Henrique Luiz Sousa:** Ah,  
**Erika Miwa Takahama:** e aí eu acho que depois disso a gente já consegue fechar,  
**Henrique Luiz Sousa:** legal legal.  
**Erika Miwa Takahama:** mas eu acho que sei lá, umas não na semana que vem, na outra acho que já estaria pronto para para refinar, para puxar pro refinamento,  
**Henrique Luiz Sousa:** Tá. Uhum.  
**Erika Miwa Takahama:** né?  
**Henrique Luiz Sousa:** Tá bom. É, talvez ela vai passar então, né? Dependendo do tamanho do desenvolvimento. Não, nessa semana, na outra de  
**Erika Miwa Takahama:** passado tempo que a gente falou que ia entregar.  
**Henrique Luiz Sousa:** Q2. É porque,  
**Erika Miwa Takahama:** É.  
**Henrique Luiz Sousa:** ó, é, eh, vamos tentar liberar o quanto antes que aí a gente já desloca o Luís para trabalhar nela,  
**Erika Miwa Takahama:** Aham. Eh, é que o a o o a estrutura dela não  
**Henrique Luiz Sousa:** tá?  
**Erika Miwa Takahama:** deve ser muito diferente da residência, né? Então,  
**Henrique Luiz Sousa:** Uhum.  
**Erika Miwa Takahama:** acho que já tem meio caminho andado ali da dessa coisa.  
**Henrique Luiz Sousa:** Hum. Tá, tá. É o mesmo componente, né?  
   
 

### 00:10:50

   
**Henrique Luiz Sousa:** É verdade.  
**Erika Miwa Takahama:** É exato.  
**Henrique Luiz Sousa:** Tá.  
**Erika Miwa Takahama:** Só tem algumas diferenças, porque renda, por exemplo, pode anexar mais de um arquivo, então não tem esse essa limitação,  
**Henrique Luiz Sousa:** Uhum. Ah,  
**Erika Miwa Takahama:** né?  
**Henrique Luiz Sousa:** vai ser algumas adaptações na experiência, então. Ah,  
**Erika Miwa Takahama:** Exato.  
**Henrique Luiz Sousa:** tá. É, é, já diminuiu bem na minha cabeça. Verdade. Tinha esquecido desse  
**Erika Miwa Takahama:** Eh, eh, e aí a forma de anexar também é igual de residência.  
**Henrique Luiz Sousa:** detalhe.  
**Erika Miwa Takahama:** A maior parte de adaptação mesmo é o quantos eles podem selecionar para anexar os documentos eh eh o conteúdo que tá na  
**Henrique Luiz Sousa:** Uhum.  
**Erika Miwa Takahama:** página.  
**Henrique Luiz Sousa:** Tá. Ah, não. Beleza. Acho que fica um pouco mais tranquilo,  
**Erika Miwa Takahama:** É,  
**Henrique Luiz Sousa:** então.  
**Erika Miwa Takahama:** é isso.  
**Henrique Luiz Sousa:** Boa. Ah, eu acho que a gente pode já encerrando aí. Não sei se o Luís vai conseguir voltar,  
**Erika Miwa Takahama:** É,  
**Henrique Luiz Sousa:** né? Ele não não conseguiu avisar nada também.  
**Erika Miwa Takahama:** acho que deve ter sido energia mesmo,  
**Henrique Luiz Sousa:** É provável.  
**Erika Miwa Takahama:** hein?  
**Henrique Luiz Sousa:** Então, tá bom. Então, bom dia para você. Bom,  
**Erika Miwa Takahama:** Bom dia.  
**Henrique Luiz Sousa:** e até até no imperson.  
**Erika Miwa Takahama:** É isso, até semana que vem. Boa. Tchau.  
   
 

### A transcrição foi encerrada após 00:12:02

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr