# **ð Observações**  

 nov. 9, 2026

## **\<AF-SD\> Planning**

convidado [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Aleff Alves Porto](mailto:aleff.porto@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Karoline Benatti](mailto:karoline.benatti@creditas.com) [Mateus Teixeira Castro](mailto:mateus.castro@creditas.com)

Anexos [\<AF-SD\> Planning](https://calendar.google.com/calendar/event?eid=dGhjc3JyY3JwcjduZ3M1MDhrcHFibTk5Z25fMjAyNjExMDlUMTMwMDAwWiBkYW5pZWwuZ29uY2FsdmVzQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1K-Zsxchu7pvpPXtaudzTccSkwzny4RuIjKM41TKRgHY/edit?usp=drive_web&tab=t.1rxgfdj31ixf) 

  
  

### **Resumo**

Fluxo agêntico de discovery e automação de testes com expansão do revisor de código Shi e métricas de adoção do Lemon Pie  
  
**Fluxo agêntico e testes**  
O processo de discovery automatizado gera hipóteses e abre pull requests via Harness. A equipe validou o funcionamento inicial do piloto apesar de um evento inexistente.  
  
**Sistema de design Lemon Pie**  
A adoção do Lemon Pie é medida por repositório com painéis dedicados planejados para o trimestre. O uso de hooks foi sugerido para evitar que a inteligencia artificial crie componentes incorretos.  
  
**Expansão do revisor Shi**  
A adoção do revisor Shi será expandida para repositórios de nível dois usando o modo shadow. A equipe priorizou finalizar melhorias correntes e iniciar o desenho da nova solução.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Consolidação de ferramenta para manutenção do Lemon Pie** A decisão sobre utilizar uma ferramenta dedicada ou integrar a evolução do Lemon Pie ao Harness CMD foi deferida para uma discussão futura na mesma semana.
  - **Local de documentação e métricas do Lemon Pie** A definição sobre enviar as métricas e documentação do Lemon Pie para o monorepo ou para o Confluence ficou pendente de alinhamento em desenho conjunto.

  

## **Alinhada**

  - **Adoção de modo sombra para o Xi** A equipe alinhou desenhar uma solução em modo sombra com métricas de velocidade e qualidade antes de expandir o uso da ferramenta Xi para repositórios Tier 2.
  - **Validação de saúde em staging pelo Datadog** Ficou alinhado que a validação de saúde dos serviços em staging será feita por meio do Datadog em vez de chamadas diretas a endpoints não externalizados.
  - **Integração de componentes visuais no Storybook** Os componentes visuais do Lemon Pie serão integrados ao Storybook e ao catálogo para facilitar a visualização e documentação.

  
  

### **Próximas etapas**

  - \[Carol\] Finalizar Dash Métricas: Organizar painel de métricas do design system para o quarto trimestre.
  - \[Carol\] Investigar Bloqueio Plugin: Desenvolver hook para impedir duplicidade de plugins durante a fase de protótipo.
  - \[Daniel Gonçalves\] Alinhar Eventos: Conversar sobre as propriedades de eventos dos componentes para uniformizar a telemetria.
  - \[Aleff Alves Porto\] Revisar Métricas: Analisar documentos sobre métricas de maturidade e padronização do Lemon Pie.
  - \[Daniel Gonçalves\] Agendar Reunião: Definir estratégia unificada para manutenção e evolução do Lemon Pie.
  - \[O grupo\] Desenhar Shadow Mode: Definir o design do Shadow Mode para repositórios nível 2 baseado em métricas de velocidade e qualidade.
  - \[Mateus\] Finalizar Release Stage: Concluir o release do ambiente de staging conforme o planejamento técnico.
  - \[Mateus\] Configurar Validação Datadog: Alterar o fluxo de validação de ambiente de staging para utilizar logs do Datadog.
  - \[Daniel Gonçalves\] Aprovar Solução: Solicitar a aprovação do desenho da solução junto ao Ari para viabilizar o lançamento do comando de takeover.
  - \[Daniel Gonçalves\] Desenhar Barra: Elaborar o desenho técnico para a funcionalidade de barra.
  - \[O grupo\] Discutir Infraestrutura: Discutir com a equipe de Foundation os próximos passos e prioridades de infraestrutura para o fluxo de aprovação com inteligência artificial.
  - \[Aleff Alves Porto\] Aprovar Integração: Validar o chamado para a integração entre as plataformas Slack e GitHub.

  
  

### **Detalhes**

**Fluxo Agêntico de Discovery e Experimentação**: Daniel Gonçalves introduziu o fluxo agêntico de desenvolvimento e convidou Raul para revisar a etapa de experimentação e \*discovery\* ([00:05:42](https://docs.google.com/document/d/1K-Zsxchu7pvpPXtaudzTccSkwzny4RuIjKM41TKRgHY/edit?ouid=108913238464406425154#heading=h.4akvlio19pnm)). O processo utiliza uma ferramenta automatizada (\*skill\*) que roda no Mixpanel e Datadog para identificar falhas e débitos técnicos, gerando hipóteses para otimizar a experiência do usuário ([00:07:27](https://docs.google.com/document/d/1K-Zsxchu7pvpPXtaudzTccSkwzny4RuIjKM41TKRgHY/edit?ouid=108913238464406425154#heading=h.o8euxr2ziqxh)). A inteligência artificial cria uma ficha de experimento, abre uma \*Pull Request\* por meio do Harness e ativa o teste; caso o resultado seja positivo, o código é mantido, e se for negativo, um fluxo de limpeza é acionado ([00:08:39](https://docs.google.com/document/d/1K-Zsxchu7pvpPXtaudzTccSkwzny4RuIjKM41TKRgHY/edit?ouid=108913238464406425154#heading=h.s5a9fn7ek5cm)). No primeiro teste piloto, ocorreu um problema com um evento inexistente na tela, mas o objetivo principal era validar o funcionamento do fluxo e não a conversão em si ([00:09:44](https://docs.google.com/document/d/1K-Zsxchu7pvpPXtaudzTccSkwzny4RuIjKM41TKRgHY/edit?ouid=108913238464406425154#heading=h.zrrg5eehbx7)).

-----

**Integração do Sistema de Design Lemon Pie**: Daniel Gonçalves discutiu a integração do fluxo com o sistema de design Lemon Pie e a prototipação liderada por Carol ([00:11:00](https://docs.google.com/document/d/1K-Zsxchu7pvpPXtaudzTccSkwzny4RuIjKM41TKRgHY/edit?ouid=108913238464406425154#heading=h.i97633x50ilf)). Carol relatou o lançamento recente da ferramenta na semana anterior e explicou que as métricas de adoção são medidas por repositório utilizando o plugin Lemon Pie ([00:12:08](https://docs.google.com/document/d/1K-Zsxchu7pvpPXtaudzTccSkwzny4RuIjKM41TKRgHY/edit?ouid=108913238464406425154#heading=h.80lzn37n4h89)). Para a versão 2, planejada para o final do quarto trimestre, o escopo inclui finalizar as métricas com um painel dedicados e realizar ajustes em componentes do Figma e do código para diferentes tipos de aplicações ([00:13:11](https://docs.google.com/document/d/1K-Zsxchu7pvpPXtaudzTccSkwzny4RuIjKM41TKRgHY/edit?ouid=108913238464406425154#heading=h.nllwb1o7uzr5)). Além disso, Carol está preparando a infraestrutura para escalar o Lemon Pie para aplicativos móveis no primeiro trimestre, avaliando a compatibilidade de componentes com o CMS ([00:14:16](https://docs.google.com/document/d/1K-Zsxchu7pvpPXtaudzTccSkwzny4RuIjKM41TKRgHY/edit?ouid=108913238464406425154#heading=h.jdryl5dn06au)). Daniel Gonçalves destacou a importância de otimizar a priorização para maximizar a geração de valor, enquanto Carol apontou que alguns componentes ainda necessitam de correções em modais e customizações ([00:15:08](https://docs.google.com/document/d/1K-Zsxchu7pvpPXtaudzTccSkwzny4RuIjKM41TKRgHY/edit?ouid=108913238464406425154#heading=h.dfp941xd4udh)).

-----

**Correções de Instruções em Prosa para Componentes**: Daniel Gonçalves e Carol debateram falhas em que o modelo de inteligência artificial cria novos componentes em vez de utilizar os existentes devido a instruções definidas em prosa. Como solução técnica, Daniel Gonçalves sugeriu implementar um \*hook\* para identificar e bloquear a criação de novos componentes quando o modelo tentar gerá-los de forma incorreta ([00:16:36](https://docs.google.com/document/d/1K-Zsxchu7pvpPXtaudzTccSkwzny4RuIjKM41TKRgHY/edit?ouid=108913238464406425154#heading=h.di70lch4c6vd)).

-----

**Métricas de Sucesso e Configuração de Eventos no Segment**: Daniel Gonçalves e Carol abordaram a necessidade de configurar eventos nativos nos componentes do Lemon Pie por meio do Segment, evitando que a equipe precise adivinhar eventos como cliques em botões (\*CTA\*) ou interações em campos de texto (\*input\*) ([00:17:41](https://docs.google.com/document/d/1K-Zsxchu7pvpPXtaudzTccSkwzny4RuIjKM41TKRgHY/edit?ouid=108913238464406425154#heading=h.fc3y5w3b1s42)). A conversa também tratou de problemas de taxonomia e da criação de tags de gradação de jornada para medir a maturidade do uso do sistema de design em uma escala de nível zero a nível quatro ([00:20:10](https://docs.google.com/document/d/1K-Zsxchu7pvpPXtaudzTccSkwzny4RuIjKM41TKRgHY/edit?ouid=108913238464406425154#heading=h.8t4evvm8b0cj)).

-----

**Revisão do Backlog e Melhorias no Harness**: Daniel Gonçalves revisou o painel de melhorias do Harness no \*board\*, englobando itens como a criação de uma interface de linha de comando para auxiliar na configuração de variáveis de ambiente, um painel no terminal para acompanhar a execução dos agentes e rotinas de limpeza noturna para remover código morto ([00:22:39](https://docs.google.com/document/d/1K-Zsxchu7pvpPXtaudzTccSkwzny4RuIjKM41TKRgHY/edit?ouid=108913238464406425154#heading=h.785bjwci1u23)). O grupo também discutiu a unificação de comandos e a incorporação de feedbacks do time de coleta ([00:27:22](https://docs.google.com/document/d/1K-Zsxchu7pvpPXtaudzTccSkwzny4RuIjKM41TKRgHY/edit?ouid=108913238464406425154#heading=h.kn5e4btx333w)).

-----

**Status dos Testes A/B e Gargalos em Pull Requests**: Raul informou que o fluxo de testes A/B está operando, mas o principal entrave é a aprovação de \*Pull Requests\* por meio de revisões de código humanas, que dependem do repositório correspondente ([00:28:45](https://docs.google.com/document/d/1K-Zsxchu7pvpPXtaudzTccSkwzny4RuIjKM41TKRgHY/edit?ouid=108913238464406425154#heading=h.pjjtwv2pj78j)). Para a semana atual, definiu-se como prioritário implementar o ciclo do K no \*babysitter\* e concluir o plugin de feedback, enquanto a interface de linha de comando para configuração do Harness foi tratada como secundária (\*nice to have\*) ([00:30:55](https://docs.google.com/document/d/1K-Zsxchu7pvpPXtaudzTccSkwzny4RuIjKM41TKRgHY/edit?ouid=108913238464406425154#heading=h.p87i0wzy68x)). Aleff Alves Porto destacou que o robô de limpeza noturna segue executando automaticamente para expurgar códigos inutilizados no Harness ([00:31:54](https://docs.google.com/document/d/1K-Zsxchu7pvpPXtaudzTccSkwzny4RuIjKM41TKRgHY/edit?ouid=108913238464406425154#heading=h.f7zkttphxytk)).

-----

**Expansão do Revisor de Código com Inteligência Artificial Shi**: Daniel Gonçalves e Aleff Alves Porto analisaram dados de adoção, velocidade e qualidade do revisor de código com inteligência artificial, o Shi, com o intuito de expandir sua utilização para repositórios de nível dois (\*tier 2\*) ([00:35:32](https://docs.google.com/document/d/1K-Zsxchu7pvpPXtaudzTccSkwzny4RuIjKM41TKRgHY/edit?ouid=108913238464406425154#heading=h.2r8fthstyv0o)). Atualmente, apenas 21% dos repositórios com três ou mais \*Pull Requests\* nos últimos 90 dias possuem o Shi configurado, embora os repositórios que utilizam a ferramenta alcancem menor tempo de ciclo (\*lead time\*) e maior frequência de implantação (\*deployment frequency\*), apesar de uma taxa de falha de alteração (\*change fail rate\*) levemente superior ([00:36:49](https://docs.google.com/document/d/1K-Zsxchu7pvpPXtaudzTccSkwzny4RuIjKM41TKRgHY/edit?ouid=108913238464406425154#heading=h.u254rop58pu0)). Para validar a eficácia com segurança antes de ampliar o uso, Daniel Gonçalves propôs adotar o modo \*shadow\* (onde o Shi aprova em segundo plano sem que a equipe visualize a aprovação oficial), permitindo comparar as avaliações da inteligência artificial com as de desenvolvedores humanos ([00:39:50](https://docs.google.com/document/d/1K-Zsxchu7pvpPXtaudzTccSkwzny4RuIjKM41TKRgHY/edit?ouid=108913238464406425154#heading=h.bo2jnph0pjg8)). Aleff Alves Porto concordou com a abordagem e lembrou que a ferramenta já possui um modo \*shadow\* embutido que gera métricas sem publicar na \*Pull Request\* ([00:42:03](https://docs.google.com/document/d/1K-Zsxchu7pvpPXtaudzTccSkwzny4RuIjKM41TKRgHY/edit?ouid=108913238464406425154#heading=h.ycbpxdnmtw8y)). Como foco para a semana, a equipe decidiu finalizar as melhorias correntes e iniciar o desenho da solução baseada em métricas de velocidade e qualidade para os repositórios de nível dois ([00:44:35](https://docs.google.com/document/d/1K-Zsxchu7pvpPXtaudzTccSkwzny4RuIjKM41TKRgHY/edit?ouid=108913238464406425154#heading=h.lqo4203nnzid)).

-----

**Validações de Staging e Integração com Datadog**: Daniel Gonçalves e Aleff Alves Porto avaliaram o progresso dos testes de \*staging\*, ressaltando que a verificação de saúde de serviços que não possuem pontos de extremidade (\*endpoints\*) externalizados será realizada através do Datadog em vez de chamadas diretas ([00:46:15](https://docs.google.com/document/d/1K-Zsxchu7pvpPXtaudzTccSkwzny4RuIjKM41TKRgHY/edit?ouid=108913238464406425154#heading=h.kqt0xt8v05mc)) ([00:53:01](https://docs.google.com/document/d/1K-Zsxchu7pvpPXtaudzTccSkwzny4RuIjKM41TKRgHY/edit?ouid=108913238464406425154#heading=h.k708meeaccbd)). A equipe discutiu a elaboração de um documento de design (\*design document\*) em conjunto com o time de fundação (\*Foundation\*) para estipular os critérios de aceite necessários para liberar o comando de substituição (\*takeover\*) e assegurar que a automação seja agnóstica para futuros ambientes de pré-visualização (\*preview\*) ([00:47:59](https://docs.google.com/document/d/1K-Zsxchu7pvpPXtaudzTccSkwzny4RuIjKM41TKRgHY/edit?ouid=108913238464406425154#heading=h.72su8rk9npgi)) ([00:53:01](https://docs.google.com/document/d/1K-Zsxchu7pvpPXtaudzTccSkwzny4RuIjKM41TKRgHY/edit?ouid=108913238464406425154#heading=h.k708meeaccbd)).

-----

**Alinhamento com o Time de Foundation para Infraestrutura**: Daniel Gonçalves relatou a agenda marcada para a tarde com as lideranças de infraestrutura da fundação (\*Foundation\*) para alinhar prioridades referentes ao \*rollback\* automático e à infraestrutura necessária para suportar o volume ampliado de \*Pull Requests\* e aprovações geradas por inteligência artificial ([00:55:48](https://docs.google.com/document/d/1K-Zsxchu7pvpPXtaudzTccSkwzny4RuIjKM41TKRgHY/edit?ouid=108913238464406425154#heading=h.ksx9paot9kfq)). A participação na reunião foi articulada para assegurar que a fábrica de software esteja sincronizada com as entregas de infraestrutura ([00:57:04](https://docs.google.com/document/d/1K-Zsxchu7pvpPXtaudzTccSkwzny4RuIjKM41TKRgHY/edit?ouid=108913238464406425154#heading=h.om8qirhtqugr)).

-----

**Demonstração em Vídeo do Fluxo de Ideias**: Daniel Gonçalves apresentou um vídeo explicativo desenvolvido para orientar a equipe sobre como submeter sugestões de melhoria para o Harness através do canal do Slack ou de formulário no GitHub, detalhando as etapas de votação e triagem ([00:58:23](https://docs.google.com/document/d/1K-Zsxchu7pvpPXtaudzTccSkwzny4RuIjKM41TKRgHY/edit?ouid=108913238464406425154#heading=h.309lcedgw8gn)). Aleff Alves Porto elogiou a iniciativa, ponderando que o formato em vídeo torna o processo mais intuitivo e ágil para a equipe assimilar em comparação a textos extensos ([00:59:35](https://docs.google.com/document/d/1K-Zsxchu7pvpPXtaudzTccSkwzny4RuIjKM41TKRgHY/edit?ouid=108913238464406425154#heading=h.xwpwilnz6bm1)).

-----

**Integração de Componentes do Lemon Pie no Storybook**: Daniel Gonçalves apontou a dificuldade enfrentada no desenvolvimento e em projetos anteriores de pagamentos, onde era necessário rodar o projeto localmente na máquina apenas para conseguir visualizar e identificar qual componente do design system do Creditas deveria ser utilizado. Como solução, Daniel Gonçalves propôs a criação de um plugin para inserir todos os componentes do Lemon Pie em um catálogo e no Storybook, estruturando uma documentação visual nos moldes da documentação da CHN, visto que a versão atual do Storybook ainda não possui uma documentação robusta o suficiente para essa visualização rápida e interativa.

-----

**Ajuste de Logotipo e Encerramento do Planejamento**: Daniel Gonçalves discutiu a necessidade de atualizar o logotipo exibido nos materiais em desenvolvimento, esclarecendo que a versão integrada ao Developer Hub já se encontra correta, enquanto o storyboard inicial enviado para aprovação ainda continha a logomarca antiga. Por fim, Daniel Gonçalves encerrou a reunião de planejamento semanal, contando com a confirmação de Aleff Alves Porto de que as atividades seguiam tranquilas, e o alinhamento de que a equipe continuaria em contato ao longo da semana, com menção à participação de Manu nas despedidas finais.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=fCNN4geU1Reju2jhauXyDxIPOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 9, 2026

## **\<AF-SD\> Planning - Transcrição**

### **00:03:14**

  

**Aleff Alves Porto:** Opa, e aí, Dani?

**Daniel Gonçalves:** Beleza.

**Aleff Alves Porto:** Bom demais. Como é que tá o tempo aí?

**Daniel Gonçalves:** Ruim

**Aleff Alves Porto:** Chuvas e chuvas.

**Daniel Gonçalves:** no momento não tá chovendo, mas tá aquele céu cinza paulista. Não, só vai chover quarta-feira, sabe? que agora eu sou, agora eu tenho um aplicativo que ele é mais ele é maisurado com para

**Aleff Alves Porto:** confiado.

**Daniel Gonçalves:** ver ondas, essas coisas.

**Aleff Alves Porto:** V

**Daniel Gonçalves:** Alf, acho que você vai só me ver porque eu de novo eu esqueci o adaptador USB. Eu tô com adaptador, tá? Ué, acho que você não vai só me ver. O Mateus foi pegar um adaptador. Ja. Posso fazer uma linguagem aqui? Aqui é onde eu vou quase todo dia. p\*\*\*\*, tentou um cachorro. É, é. Ela sufa também. Ela sufa também. Presta atenção aí. Que isso? Ué, já sou melhor que eu. Cachorro não é o cachorro lá da escola.

  
  

### **00:05:42**

  

**Daniel Gonçalves:** É que eu tô fazendo Ah, é pr praia de vida. Faz um mês que eu não venho esse assim. Faz um mês. Nossa Senhora que son sai de São Paulo. Qual que foi agora, galera? Aí, ó. Agora,

**Aleff Alves Porto:** Ó o time aí, ó. Bom dia a todo mundo.

**Daniel Gonçalves:** fala algo de novo aí. Algo de novo aí.

**Aleff Alves Porto:** Hello.

**Daniel Gonçalves:** Eh, bom, pessoal, eh, fazer a plan aqui. Eh, eu convidei hoje o Raul, que ele tá bem à frente ali de uma etapa do fluxo que um fluxo agêntico de desenvolvimento aqui, que é mais da parte de experimentação e passa inclusive pela parte de descobro ali, né? Eh, aí você quer só dar um um review pra galera? Tipo, qual que é o escopo do o que eu sempre tô trabalhando e a parte de rotação? Que eu acho que tem uma parte escura e uma do azúcar, né? Acho que só um a gente tá é, na verdade, a gente tá testando de duas formas diferentes, mas é a mesma coisa.

  
  

### **00:07:27**

  

**Daniel Gonçalves:** Aham. Então, eh, assim, tanto em em hipóteses nossas ou eh vindas de Discovery com o IA, eh dar um passo atrás, então como que como que tá funcionando. A gente tem um um uma skill que ela ela analisa várias várias ferramentas ali que que, né, verifica a experiência nessa forma que signal. Exato. Então ela fica rodando lá no Mixp, né? Eh, data Dog, fica, né, encontrando ali. Ela encontra banks e débitos técnicos, ela leva para uma outra trilha, né, que é de correção lá. Isso é outra história. E quando ela encontra algum site de experiência, então ela interpreta ali, ah, aqui as pessoas estão cliccando demais no lugar errado, então se a gente mudar o COP, eh, pode ser que aumente a conversão. Ela gera uma hipótese. Essa hipótese vai pro fluxo, pro fluxo de experimentação. Então, a própria IA já cria o experimento. Primeiro, né, gera a hipótese, ela cria o que a gente chama de ficha de experimento. Aí passa por uma triagem para ver se é uma hipótese que ela pode ser feita via, então alguma coisa mais simples, né?

  
  

### **00:08:39**

  

**Daniel Gonçalves:** E e aí ela já passa pela por essa esteira. Como que funciona hoje? Pelo menos no meu teste lá, ela abre uma flag no mixtaniel, ela já cria o experimento lá. Aí ela vai abre um PR. Então, né, usando usando harness no harness, né, em talente do código, muda tal texto, quando for B, eh, mostra isso. Aprovado, ele já ativa o experimento e daí fica acompanhando para ver o resultado. Então, se der certo, ele já, né, ele abre o PR lá para para confirmar, para manter aquilo. E se não der também ele abre um de meio que uma limpeza do do código e também ele já finaliza o experimento. E é mais ou menos isso. Esse é o do Discovery até o loop, né? Daí ele ele volta. E qual é a diferença disso pro dessa skill pro que o Mazuk tá fazendo lá? Na verdade é que ele tá testando com o FL Smith e eu tô testando com o Mixpen Mas é a mesma, é a mesma coisa.

  
  

### **00:09:44**

  

**Daniel Gonçalves:** Isso que eu te perguntar se tá pegando só do mixp ou se pega do lugar trás, né? que a gente até tava tentando fazer essa é a parte do discover ele pega de tudo isso, mas a parte de para pegar a conversão, ele pega do do mixpel, porque é baseado em uma métrica do mixpel para para ele para ele verificar ganhou experimentos assim. Tá? Então, na hora de criar o até no piloto, uma das coisas que deu errado foi isso, que ele criou eh achando que tinha um evento na tela e não tinha. Então depois ele teve que criar um evento para, mas é baseado nos eventos que seguem experimentar ou menos isso. Experimentação tem dado, já tem mostrado o resultado. Foi um primeiro teste assim, eh, esse a gente não queria muito, eh, não era tanto o foco validar o a o momento de conversão, era validar se o se o fluxo funcionava, né? Então, por exemplo, nesse não eh foi inconclusivo, mas já tá tava tava em queda a variante, mas não mas não teve uma conclusão e a gente encerrou.

  
  

### **00:11:00**

  

**Daniel Gonçalves:** Mas é é isso, assim, o principal foi validar se funcionava lá, né, toda essa todo esse curso. Eh, qual que é a ideia, né, que eu por isso que eu penso em trazer o Raul aqui, porque se a gente considera essa visão de praia, que é algo que eu tenho trazido lá paraas nossas lideranças de engenharia de produtos, é o Ricardo também tá por dentro, eh, a gente tá trabalhando quase que no fluxo inteiro, se for ver, principal pegar todas as pessoas, né, tipo a o Raul junto com azul, que ele o eh produto design, né? Eh, tem trabalhado desde essa etapa de próprio siglos ainda no local, né? Mas eventualmente a gente vai tornar essa estrutura online de alguma forma. Eh, até a parte de discover que eu entendi, ah, qual repositório que precisa mexer, você já roda esse local também por skills, né? Aí tem a parte de experimentação que você comentou, aí entra na parte da factory em si, que é onde a gente faz governança, a etapa de prototipação, interface building com a Carol, né, ali no com Design System.

  
  

### **00:12:08**

  

**Daniel Gonçalves:** Eh, a gente fez o release semana passada da ferramenta. Eu não sei como é que tá, Carol, você já tá acompanhando o uso da galera. Só aqueles de adoção que são bem simples assim, né? A gente tá pegando a métrica por repositório que tá utilizando ali o Lenon Pie, que já tá apto a usar o plugin. E aí tem as métricas de uso do plugin, mas eu não sei se tá exatamente da forma como a gente quer Sim. quer olhar, né? Então acho que a gente precisava conversar um pouquinho mais. É isso que eu queria ver essa semana se a gente consegue. Acho que tem até um papo de atac. Não sei se é para falar disso, porque pra gente instrumentar métricas de sucesso do design system, pra gente entender até pontos de melhoria, tipo esse fluxo do de melhorias do Harness que a gente tá lançando agora. Eh, eventualmente acho que design, na verdade, para qualquer produto da Factory, acho que pode ser útil esse fluxo de sugestões. É, o foi totalmente esperado no que a Carol já criou.

  
  

### **00:13:11**

  

**Daniel Gonçalves:** Eh, a única questão é que a gente tá usando e e poxa, na verdade até quase idêntico. A única questão é que a gente tá usando iss do que tinha no meio do giro. Uhum. Eh, aí, Carol, além dessa questão das métricas para essa semana, eh, tem alguma evolução planejada, tipo, no roadmap do design system ou da prototipação interface build em si, eh, para encaixar nesse print dessa semana? dessa semana eu tenho uma um planejamento de V2, né? Foi até o final de Q4. E aí e o que eu tô fazendo é pedindo sempre pro Cláudio me dar o que que tá mais que tá pegando ali que precisa ajustar. Então vou priorizando assim. Eh, então não sei dizer tipo exatamente essa semana, né, como que vai ser a priorização, mas o que a gente tem para V2 é finalizar toda essa parte de métricas, então organizar ali um dash pra gente acompanhar essas coisas. tem um monte de ajustinho que precisa fazer tanto em componente do Figma quanto no código que foi surgindo conforme os usos assim até para adaptar em cada tipo de aplicação, né?

  
  

### **00:14:16**

  

**Daniel Gonçalves:** Que a gente viu nos testes que a quando é um eh uma aplicação nova, ele usa de um jeito, quando é um edi ali que já tem todas as configurações, ele tem que usar de outro. Então, precisa fazer esses ajustes. Eu tô fazendo. Eh, e também tô vendo as coisas do app, então já tô preparando o terreno para no em Q1 a gente começar a evoluir para escalar pro app também, porque o design, o Lem Pie atualmente ele não funciona não. Tipo, os tokens ele tem, ele consegue ter eh eh tanto para React quanto para React Nate, né? qualquer linguagem ali ele consegue fazer a tradução, mas os componentes não, porque como eles vão usar também o CMS, a gente precisa usar as mesmas tropas que eles estão usando lá. Você tem que ver direitinho quais são. já fez um levantamento eh de como que a gente vai fazer os componentes, onde que a gente vai deixar, né, quem que vai ser dono de que ainda tá meio em aberto, a gente tem conversado com o Charli e tal, mas é isso.

  
  

### **00:15:08**

  

**Daniel Gonçalves:** Estamos fazendo os preparativos para no Q1 a gente conseguir escalar. Então é meio essa a ideia nesse nesse quáter, né? Foi terminar o plugin, fazer as melhorias dele, acompanhar as métricas e preparar pro para escalar, né? Uhum. Eh, isso aqui eu tinha pegado como base lá no R, que é tornar uma V1 mesmo, né? Uhum. Aí eu peguei a data que tava lá no bord, não sei se é essa data mesmo. Socorro. V do Natal aí. Ah, voltou aí que tá ixei sem nele, eh. Eh, mas beleza. E depois eu não sei se na agenda da tarde, mas aí talvez a gente pode trocar uma ideia, cara, para entender. Sei que tem um planejamento de Pet4, mas talvez a gente consegue ordenar a priorização do que que de fato a gente tá marca para geração de valor. Perfeito. Eh, porque eu imagino que o release semana passada ainda não deve ter um feedback da galera isso aqui tá dando falado. É, algumas coisinhas assim, por exemplo, eh, ele não tava fazendo modal em cima da tela, então eu já fiz os ajustes para agora ele conseguir entender como é que faz o modal, mas tem alguns componentes que ele ainda não entende muito bem, sabe?

  
  

### **00:16:36**

  

**Daniel Gonçalves:** Ele ele pega e faz outro em vez de usar o componente que tem porque ele não entendeu que aquele componente serve para isso ou que ele pode customizar em cima do componente. Então são essas coisinhas que eu tô pegando, mas eu não sei muito bem como metrificar isso também. É, mas isso no R ou no CR ou no des no próprio plugin né? É, provavelmente isso é porque tá em prosa. A, eh, essa instrução deve est em prosa. Você, a gente vai precisar colocar algum hook para isso, para ele, ao invés de criar um novo plugin, ele quando ele tentar criar um novo plugin, ele vai, o Hook identifica que ele tá me criando um novo plugin e aí ele bloqueia. Ah, então tá. Vou colocar isso aqui para investigar. Ah, melhor de novo. F. Uhum. Porque quando tá em prova não tem como a gente garantir que ele que a LLM que o modelo vai de fato seguir aquilo, não sabe? Entendi. É, e pode ser isso mesmo, porque todas as diretrizes elas estão em cada componente ali em mesmo.

  
  

### **00:17:41**

  

**Daniel Gonçalves:** Boa. Morreu. Ah, cuida do kitel, cara. Já pega uns baldes de água aí. Voltou os garão de água aí,

**Aleff Alves Porto:** Pô, velho, acabou minha luz aqui.

**Daniel Gonçalves:** velho. Já voltou,

**Aleff Alves Porto:** P voltou,

**Daniel Gonçalves:** voltou, mas voltou, né?

**Aleff Alves Porto:** voltou. Mas meu Wi-Fi ainda não ligou. Não pode continuar

**Daniel Gonçalves:** Mas beleza. Eu acho que da protesta

**Aleff Alves Porto:** aí. M.

**Daniel Gonçalves:** questão de métricas, né, Carol? Eu acho que paraa semana para depois a gente pensar se a gente expande o perímetro de automações também, porque perfeito. Tem aquelas umas inelupados. Uhum. Pra gente ver se já tá m o suficiente para expandir, para reduzir mais de lupo ou não. Primoral que tem para chegar num baseline de métricas para depois a gente aumentar ele, né? Desculpa, tem outra parada também que é o os eventos eh já nativos ali do componente, né? a gente tem alguma coisa aí por grupo de componentes, mas precisarem entender no no segment de como que isso tá configurado direitinho, que a gente já traz isso no próprio componente e aí não precisa fazer toda aquela treta de ter que tem que adivinhar de qual componente que é o on quando codar ele já nascer com todos os eventos do componente.

  
  

### **00:19:12**

  

**Daniel Gonçalves:** Algumas coisas vai ter que ser da tela mesmo ali da aplicação, né? alguns eventos, mas tem alguns eventos que no próprio componente a gente pode tirar alguma sabe isso interessante, tipo igual CTA toda vez já tem que ter forma de cliente ou na input tem que ter o interacto e já sabe qual que é o primário e aí eu vou precisar de ajuda de só que vai ter algumas propriedades para evento aqui vai ter que ser específica para cada coisa. para cada coisa. É isso. Provavelmente vou precisar docum e vou trocar uma ideia com ele. Ainda não marquei, mas seria ótimo. É, esse é o plan. Já tem alguma coisa ali que eu lembro que quando a gente montou eu já fiz com com esses eventos, mas acho que é pouquinha coisa assim, sabe? Coisa bem básica. Sim. Mas aí precisa, porque é um lá, é mais para entender o que que tem lá no o que que eles montaram lá no segment, porque às vezes eh tem algumas coisas que são, sei lá, que precisa ser direto ali na página, outras coisas que podem ser um componente pra gente não duplicar ou colocar o nome errado, sabe?

  
  

### **00:20:10**

  

**Daniel Gonçalves:** Um fica minúsculo, outro fica maiúsculo. Acontece isso, acontece ficar, ah, vamos botar proposo, ah, não, por pouso já é outra tela qual termo a gente usa nessa tela. Eu tenho muita sção queria equipe. Taxonomia é um problema de todos os que eu tô pensando é do cover porque a gente eh validando um produto deles, né? É isso, porque ele tá bem por dentro ali dessa parte de de eventos ali. Então eu imagino que seja com ele, né? Mas pode ser que não, pode ser que eu tenha outros rodadores pra gente conversar daí. É, se for mais próximo a gente pode ver com eles, mas dependendo se dependendo do que funcionário, a gente pode eh ótimo. Pode ser. Eu não peguei isso ainda, não. super priorizado, né? Acho que é mais a as métricas ter trazer esse eh como que a gente vai aumentando, tirando inelop, né? Métricas não tem como a gente usar a mesma coisa que a gente fez no harness, não? Aqueles timings os timings eles é porque eles lá são de execução, né?

  
  

### **00:21:26**

  

**Daniel Gonçalves:** Eh, dá aí pra gente pensar, né? O design creator não cria um peg. É exato. Exato. Porque se a gente cria um desses aí, meio que é o Ah, é verdade que eu Mas aí a gente pode mandar pro pro próprio monorrapp ou a gente pode fazer um confluência. E hoje o time ele entra no PR, né? Uhum. E aí a gente pode mandar para confluência diferença vai ser pouca ao invés de viver no corpo pern e aí toda vida que sei lá fizer um rindof que é a última etapa do design creator manda concluência confluence da factory, sabe? Uhum. Eu acho que é um um desenho que a gente pode discutir hoje, né? Aham. Eu compartilhei com você aí no Slec a o confluência das métricas do Lemon P, né? Porque aí acho que entra também essa parte do do plugin e a gente consegue entender que a gente quer também trazer tags de graduação de jornada para cada um dos produtos para dizer se é nível um ou nível quatro de uso de padronização ali do design.

  
  

### **00:22:39**

  

**Daniel Gonçalves:** Então nível zero não usa nada. O nível quatro usa o plugin, usa o layout, não usa nenhum componente solto pra gente entender toda essa maturidade também, né? Eh, mas isso também a gente não fez esse desenho ainda, tá só no imaginário, mas eu compartilhei aí com você se você quiser ver depois. Inclusive esses vai ser importante. Você tá chamando PES, tá chamando build, tá chamando R, tá usando é boa. Acho que de do lado do Zist. Eh, aí do development loop, aí eu queria ver com eh Manu também eu vi que tem um monte de coisa que tá em to lá de melhoria do CS que estão no próprio bord já. Eh, e tem uma ruma fez também. Oi. E tem uma ruma no backlock também. É. É. Então aí é mais entender se a gente paralisa esse trabalho desses PS que a gente vai abrir do HES ou a gente precisa ter alguém realmente dedicado ali e tem coisas realmente pegando de melhorias. Então, aquelas melhorias ali foram todas as melhorias que eu criei para coisas mais doadas, né?

  
  

### **00:24:01**

  

**Daniel Gonçalves:** Então, deixa eu pegar aqui só um exemplo, deixa eu entrar lá no nosso board pra gente trocar uma ideia sobre isso. Eh, todas estão do meu nome porque precisa tá no nome de alguém, né? Então, só por conta isso. Eu acho que é essas aqui, né? Configuração do RCMD, Babysit Perqu do Chic. É painel terminal pra gente, limpezas noturnas, não, limpezas noturnas é um é um que vai ficar sempre aí. É aquele lá que eu uso para para limpar o R, sabe? Tem porrada de perra em cima desse daí já. Mas, por exemplo, ah, já tá aí o next, né? Ah, legal. Ó, o configuração do Hal, foi uma ideia que eu tive que é uma que a gente criar uma CLI, eu já até falei pro com para pros pros usuários criar pros usuários usarem essa CLI, sabe? Não é uma não é uma CLI, não vai ser uma CLI nova, já vai ser uma execução do do próprio script que já tem lá no Harness, mas é reutilizar esse script sem precisar do cloud ou até mesmo o cloud usado também, né?

  
  

### **00:25:10**

  

**Daniel Gonçalves:** Mas hoje a gente tem um certo problema dentro do harness que é, poxa, ninguém consegue configurar variável de ambiente. O hardness tem várias variáveis de ambiente. Não, o na hora lá de você instalar o hardness, ele instala várias coisas de e tá tudo certo, mas tem gente que é um usuário avançado, usuário menor, né, e tal. Então, é por isso que essa harna, essa aquiela configuração do Harners é isso, sabe? Essa é pra gente fazer uma uma CL minimamente ali para ajudar na configuração. Bic conheceu o ciclo do Ki, que ia colocar aqueles aprendizados no cel no do baby no ki. Hoje o baby ele ignora ali algumas coisas do Q, né? E ele não fala com o Kind Muito bem. A não terminal 400 PS. Foi o que eu comecei a fazer. Ah, foi você? Oi. Esse era colocar aquela visão de de painel no terminal, né? É que a gente tinha mandi eu mandei até no console mesmo. É, no próprio console abriu o painel ali e conseguir ver eh o que que o agente tá fazendo.

  
  

### **00:26:22**

  

**Daniel Gonçalves:** Eu usei isso para no no stage, né? Então assim, na hora que ele roda ali vai conseguir ver qual que tá o como que tá o andamento do E aí nesse caso, no staging ele pega o ele usa o próprio kit hubo kit hub ali para verificar que faz um fica ali um um pulling ali no kit hub para verificar ali os status do do de stage como é que tá os pots e das coisas. Então talvez seria aí foi onde que a gente teve aquela ideia lá no canal lá de criar isso talvez por RES em si, né? Então a gente consegui ter um painelzinho ali que a gente consegue ver o que que o ar tá produzindo. né? É, inclusive pro design creator, acho que ser legal também seria seria na verdade seria um uma feature de qualquer etapa da refluxo ali, né? Uhum. Quando tiver em execução aí, beleza. O limpezas noturnas é isso que é para limpar limpar as coisas do raras que a gente não usa mais. O fluxo de ideias é o que a gente tá trabalhando.

  
  

### **00:27:22**

  

**Daniel Gonçalves:** Uhum. as métricas, eu acho que é conectado com o plugin, com feedback. E essa entrada única foi aquele comando, foi aquela ideia lá que eu eu tinha falado da gente ter um um único comando, sabe? Mas ele não tá faz que ele tá muito parado mesmo, porque não sei o que fazer com ele. Eu acho que esse negócio da entrada única entra aquela discussão que a Carol iniciou de um R só, né? tipo taxonomia dos comandos, essas coisas que eu acho que a gente iniciou esse debate, só que a gente não concluiu. Não concluiu. Exato. E a gente, isso é só o que tá priorizado, né? A gente tem mais 13 PRs, 13 ali no backpog. E aí são coisas que é do da contribuição, né, do R, continua ali do do Slack como parte únicas. Eh, métricas do Ki, tem uma do zelador e tem as do Hyperc. Uhum. Mas aí, tipo, eh, a gente tá numa agenda hoje, eh, o pessoal de collection, do Zé, eles lá pediram, eles vão dar alguns feedbacks pra gente sobre o Hares e 11. Eh, não sei exatamente qual que é o te falaram pé, não é?

  
  

### **00:28:45**

  

**Daniel Gonçalves:** Feedback. É, mas aí tipo o feedback continua isso mesmo. Tá beleza? Vai lá, mano. Obrigadão. Tá. Eh, Raul, só um eh, desse fluxo de experimentação AB, vocês quer precis alguma coisa de engenharia para seja na signos ali e tal, cara, por hora do jeito que a gente tá testando ele tá rolando. Agora é mais a ganhar maturidade assim mesmo, testar mais vezes, pegar mais problemas, né, para quando a gente for escalar isso daí. O maior problema mesmo agora é aprovar, na real, é aprovar os PS para conseguir botar no ar os outros testes, porque tudo tá sendo a única coisa é, né? Tem que passar pelo code review. Ah, aí a aprovação do BR, ela depende do time que você tá, do time que tá o, né, do repositório lá. Então, por exemplo, esse foi no CJ Web lá, né? Foi lor por aí mesmo, mas é mais isso assim por enquanto. Antes era a decisão do Aurélio, agora é mais uns pessal, tá? Beleza.

  
  

### **00:29:46**

  

**Daniel Gonçalves:** Ele ape pode olhar algumas validações também eh, de times mais próximos também olhar, testar esse p de ponta a ponta com outros times, é? Yeah. que eu quero fazer agora é essa aqui. Eu passei uma mais simples que era só um COP, então já foi projeto PR, mas eu igual eu te falei, dei uma bifurcação para quando for algo mais complexo que envolve a interface já conectar nesse bom é um rival de testar e ver como que ele se comporta ali. Ah, beleza. E depois do depois ele passa pela design, depois ele já aciona o R. É algo para essa semana. A ideia é, não sei se se vai rolar, mas tá na tá na volta. Não, beleza, a gente vai ali. Uhum. Valeu. Valeu. Eh, aí para essa semana, eh, apesar que não que cabe alguma coisa de fundo R, tipo, dado esse conjunto de atividades, tem alguma coisa que vocês veem? Pô, isso aqui acho que essa semana seria importante. Já tá saindo. Eu acho que o é o feedback já tá saindo.

  
  

### **00:30:55**

  

**Daniel Gonçalves:** O babysit conhecer o ciclo do K, eu acho que é importante. Eh, esse painel aí seria um baita ganho também. E e eu entendo que o essa configuração do Harness aí, Scielai, ela não é tão priorizada, não é tão importante assim pra gente fazer agora. Tá falando um nice to have ali, Tony. É um nice to have. Mas esse baby city conheceu o ciclo do ki e o painel acho que é é um nice to have também. Não, não tem muito agora, mas eu acho que hoje eh hoje assim pode ser um kick wi. É, pode ser um kick win. Eu acho que o must have é esse baby sitat conhecer o título do ki e o fluxo de e o plugin de feedback, né, que a gente já tá encerrando. Uhum. Inclusive o cara acabou de me responder aqui no que vai que vai fazer a solicitação lá que eu pedi. Não, o Jonathan para criar criar iso direto no SL. Ah, tá. Eu só tô esperando esse aí.

  
  

### **00:31:54**

  

**Daniel Gonçalves:** Tá pronto para ir soltar. Aquilo ali é o é é legal tá pronto para É, eu tô criando até um já criei até um videozinho aqui já. Ah, boa. Mas o Mas é, eu acho que é isso, esses dois. Eu queria muito não fazer esse o desenho dessa entrada única aí. Eh, eh, eu acho que é só isso, macho. Aham. Daria o esse limpezas é meio que ongoing. Eu acho até que seria legal. Tem até que ver contigo que esse limpezas aí ele vai, ele foge com a nossa métrica, né? Com as nossas métricas, que ele tá ali priorizado para sempre. Não sei como é que você acha que valeria a pena fazer isso daí, porque é um fluxo que eu tenho para limpar o quê? Limpar, limpar o o ar, né? Só Mas aí precisa de um card. precisa porque senão ele fica ele o o robô do o robô do requests, ele zoa o ele não aprova Yeah. P, sabe? Uhum.

  
  

### **00:33:01**

  

**Daniel Gonçalves:** Ah, acho que não tem problema ter uma um card perene, tipo, por quarta e tal, sabe? É, é que assim, ele ele não tá em desenvolvimento, sabe? Ele só tá em tudo. Aí eu confesso que eu não faço ideia do Não, nem afet não. Ah, então isso limpeza motor você tem o quê? Eu tenho um bote no slack, no slack, no dropbot que analisa o que analisa o harness, verifica se ele tem alguma coisa que não é mais utilizada, algum código morto, né? e abre um PR abre um PR removendo. Então, poxa, a gente removeu o código que o Aleff fez do Super Pers do Conservos, a gente removeu coisa que não tava mais sendo utilizada. Então ele faz essa análise aí e limpa e limpa o código, sabe? Aí eu vejo, pá, faz sentido e e aí eu aprovo. Boa. Eh, essa semana eu vou tentar aproveitar o inurs viagem de vocês também para ver se cabe, né? Eh, pra gente andar com essa questão da taxonomia do Arnesismo, né?

  
  

### **00:34:16**

  

**Daniel Gonçalves:** Tipo, Design Braak, AR CMB, que é de engenharia, eventualmente o o como disse também. eh para ver se a gente já começa a remodelar isso para ser uma coisa só e a gente só invoca de fato habilidades aí dentro do como se fosse aquele agente unificado mesmo, né? Se a gente colocar isso em PROD, vai ser um agente com vários estilos. Eh, e tem o eh, eu sempre esqueço o dele, mas ele existe, é o Lemon Pie Harness, que ele é meio que pra parte da manutenção, né? Pra gente conseguir fazer aquele c do filho, né? que já subi. Então, e ele também tá precisando de de limpeza, inclusive tem um monte de coisa que ficou obsoleta, né? É, inclusive vale a gente ver se vale ter um uma ferramenta só para manutenção e evolução do MPI ou ele pode usar, sei lá, próprio Harness CMD ou alguma outra coisa para evoluir, se é se der para usar, se der a mesma coisa, eu não vejo nenhum, acho que até melhor que você falou, né? Tipo, tem muito tempo que a gente não atualiza ali, é meio que um produto novo para manter.

  
  

### **00:35:32**

  

**Daniel Gonçalves:** Eu vou ver uma agenda pra gente falar disso se come essa semana. Eh, aí entra a parte que o áudio tem trabalhado bastante, que é o maiselador. Aí eu queria ver, não sei se cabe esse nome, mas atualmente a gente tá evoluindo XI, eh, e com o fluxo dos lados ali, o X ele é o aprovador, ele conta como aprovador. Yeah. de repositórios três. Aí eu queria trazer uma provocação aqui do tipo o que que a gente precisa fazer para talvez a gente considerar o X como aprovador de repositórios tier 2, né? A gente expandiu o perímetro de aprovação do X. Eu trouxe algumas métricas aqui. Eh, aí eu peguei PRs, eh, repositórios que receberam três ou mais PR dos últimos 90 dias, tia três, pra gente fazer uma compara uma comparação aqui, tanto em métricas de eh adoção, quanto também em métricas de velocidade e qualidade. O que que é o último problema até diz? repositórios X3 normalmente são muito experimentação, então às vezes a gente abre um cria um repositório novo, ele recebeu um um PR, tipo, em janeiro.

  
  

### **00:36:49**

  

**Daniel Gonçalves:** Uhum. Nunca mais recebeu nada. Eh, não quer dizer que ele não esteja em pro de e rodando em alguma coisa, mas é que eu quis fazer um frame do tipo repositórios que estão recebendo trabalhos recentemente, que faz mais sentido pra meta que a gente precisa aqui. Eh, 21% dos repositórios que receberam mais de três Ps nos últimos 90 dias, eh, tem o SHI configurado. Aí aqui eu acho que tem um lado eh das pessoas configurarem o fí no repositório e não sei se a gente precisa também fazer um trabalho de eh de adoção igual a gente tá fazendo pro Hars, por exemplo. Eh, mas eventualmente eu acho que vai a gente olhar para isso. Só que eu acho que não é tanto foco. galera tem que conhecer que existe uma ferramenta de revisão de código eh com IA e passar a utilizar de alguma maneira, porque senão a gente vai começar a ver em outras métricas de lech time, de rework rate, de CFR, que aqueles repositórios ou aqueles times não estão performando como a galera que tá usando e ela tá performando.

  
  

### **00:37:57**

  

**Daniel Gonçalves:** É interessante também para provocar. Só que aí se a gente olha o digit mediano, né, dos PRs, eh, quem os repos que utilizam X, eles são muito mais rápidos, né, 0,73 horas é contra 2 67. O deployment frequency é muito mais alto também. Eh, PR que us, repositório que usa o X, ele é 0,57 deployment frequency que é PS por dia útil enquanto PS que é repositório é 0,17. O change fail rate, que é o percentual reverts callback. Curiosamente, quem usa o Xi, ele tem é um pouco mais alto do que quem não usa. Eh, não é tão distante, né? Tipo 0,62 versus 0,83. Mas talvez aqui tem uma oportunidade tipo como é que a gente melhora a qualidade da aprovação do chip para ter um CFR mais baixo de quem não tem? M. eh rework rate mais baixo do que quem não utiliza. Eh, e o percentual de bugs, né, tipo persug, eh, ele é um pouquinho mais baixo também, comparado com os repositórios que não tem um X com aprovador. Aí, eh, e eu vi também aí, Aleff, eh, porque tem algumas atividades que estão ou andamento ouvi, eh, de evolução do chip, mas eu não sei como que tá, como que a gente pode estruturar a priorização das atividades pro XI, pensando nesse ponto, né, tipo, eh, para expandir o uso do XI para repositório X2, eh, vocês vem alguma coisa do tipo, ah, Porque vos as métricas, ah,

  
  

### **00:39:50**

  

**Daniel Gonçalves:** 21% é um volume expressivo, mas talvez ainda não suficiente pra gente validar completamente que o XI é uma ferramenta excelente para eh revisão de código. Acho que se a gente chega num momento de 50% sepultório, 60, 70, talvez a gente consegue saber ter métricas melhores para ter certeza que o XI é eficiente. Ao mesmo tempo, eu penso se a gente poderia colocar o X como aprovador em shadow moves para repositório do para o Xi também ir aprendendo, né? Tipo, Shadow B seria o quê, né? O XI aprovou, só que aí o Deb não vê que o Xi aprovou e o Dev que de fato ele ia realizar aquele código, ele vai decidir se ela a prova ou não. Aí eh em shadow mode a gente confere, né? os apontamentos que o Ch fez nesse repositório por os mesmos apontamentos que o Dev fez, eh, as aprovações deram certo, não deram, que aí a gente consegue ter uma métrica para ter de ele tá aprovando a mesma coisa que o dev aprovaria, não dá pra gente ativar esse cara ou não.

  
  

### **00:40:59**

  

**Daniel Gonçalves:** Ai, ele tá fazendo findings ou eh colocando coisas ali que nenhum deve tá colocando. Eh, pontos pra gente melhorar como ferramenta, né? Mas esse ponto e você não acha que tipo assim, porque pode ser que o X tá verificando coisas que talvez o Dev não verificou. É, tipo, aí dependendo da essas coisas. É porque eu penso nisso, que às vezes o cara vai ali a prova, mas talvez ele não não viu ali que aquilo ali tá talvez tal mudaria alguma coisa ali no noitória que o apontou. que é uma coisa crítica e a gente consegue também ter essa métrica também. O apontou coisas que dariam problemas aqui nesseório aqui que na hora da aprovação do PR isso. Uhum.

**Aleff Alves Porto:** É,

**Daniel Gonçalves:** É,

**Aleff Alves Porto:** eu concordo.

**Daniel Gonçalves:** eu acho que dá pra gente definir o desenho desse chama nome, né? O que que vai ser válido, o que que não vai. É, mas é que ele já tem Um shadow bog, né? Eu já ten um modo shadow ali.

  
  

### **00:42:03**

  

**Daniel Gonçalves:** Como é que funciona? Eu confesso que eu não sei como é que ele funciona. É.

**Aleff Alves Porto:** É o Shadow,

**Daniel Gonçalves:** E o problema é que pode falar.

**Aleff Alves Porto:** ele meio que ele meio que faz as revisões, mas ele só não publica no PR, mas gera métrica, sabe?

**Daniel Gonçalves:** Hum. É. Então é é feito que nós quer

**Aleff Alves Porto:** Mas assim, eu eu na minha percepção, tá, eu acho que o os revisores em si são mais críticos que os humanos, tipo,

**Daniel Gonçalves:** é tende a ser mesmo,

**Aleff Alves Porto:** acho que Eh

**Daniel Gonçalves:** tipo, até porque tem mais critérios, né? Tipo, às vezes o humano ele tá cansado, ele vai revisar menos coisas do que um agente que nunca cansa ali, vai revisar sempre a mesma coisa. Eh, não é a mesma coisa, né? ele vai tem a mesma energia ali para para revisar. Um problema que eu vejo é que o X ele já tá disponível para ser configurado em repositório X 2. Já tem alguns que tá configurado. Então para ser um 100% shadow mode, teria que remover o X do desses repositórios e rodar em shadow mode para aí a gente pegar essa mé.

  
  

### **00:43:10**

  

**Daniel Gonçalves:** Eh, eu não sei o quão problemático isso poderia ser.

**Aleff Alves Porto:** Ah, eu acho que a partir a gente pode basear a partir da data, né? Pegar as métricas a partir desse dia que a gente entrou com o shadow mode para tier 2. Acho que não é um problema, sabe? Mas acho válido.

**Daniel Gonçalves:** E ah, pode falar

**Aleff Alves Porto:** Não vai falar que eu acho válido assim de de já eu acho que começar a habilitar pro máximo de repo aí tier 2. Eu acho que eu vejo que pelo menos ali a gente tá tendo alguns feedbacks, mas não acho que não é o que tá travando muito a galera não. A gente pode lançar um um comando ali também para pra galera fazer parar o o X ali, tipo um um X stop que eu tava pensando. Acho que não vai ter muita fricção.

**Daniel Gonçalves:** É, o que eu tô pensando aqui é o que que a gente poderia das atividades que estão priorizadas ali, tipo do eh, do Shi, eh elas resolvem problemas do XI, tipo, graves ou são mais nice to have assim?

  
  

### **00:44:35**

  

**Daniel Gonçalves:** Tipo, é baseado no que tá em now e next. Aí que eu peguei o que tá lá no nosso bard.

**Aleff Alves Porto:** Então, ainda a gente tá meio que tentando melhorar o aprendizado dele, né? Eh, a gente ainda vai ter feedbacks dessas melhorias ainda, né?

**Daniel Gonçalves:** Угуm.

**Aleff Alves Porto:** para ver se ele consegue fazer apontamentos melhores, que eu vejo que tem muito apontamento ali que é só descartado, é mais por fricção de muitos comentários mesmo. E aí também eu até eu até criei, tá, no backlog a questão de atualizar o o Chicon, repositório lá do do Alibabá, que eles já andaram muito pra frente.

**Daniel Gonçalves:** Isso é importante. A gente pegar offstam lá da open source. Então, o que que você acha? Eh, eu acho que tem cardus em andamento ali, né? Acho que conclui eles, né, para finalizar o que tá que já foi iniciado. O que que você acha da gente priorizar essa semana? tem essa eh talvez esse update do para ele acabar ali e também a gente eh começar a desenhar essa esse shadow mode pro tier 2. Acho que é melhor a gente desenhar na verdade uma solução com as métricas de sucesso baseada ali na de velocidade e qualidade.

  
  

### **00:46:15**

  

**Daniel Gonçalves:** Daí a gente vai começar a expandir o perímetro do X.

**Aleff Alves Porto:** Não pode ser. Acho que dá para tocar isso aí.

**Daniel Gonçalves:** Beleza. Aí entrando na etapa de staging, aí entra naquele a gente conversou mais cedo ali com tal. E aí você não tava, Aleff, mas a gente trombou com tombou não, fomos em direção ali. É com um boi um gang. com lá, porque a gente queria só cobrar ele e aprovar um PR, só que a gente sai de lá um pouco dando, né? Eh,

**Aleff Alves Porto:** No.

**Daniel Gonçalves:** aí primeiro, né, acho que talvez é concluir essa etapa que você trabalhou, né, Mateus, tem o stageover, que eu acho que ele já gera valor ali para sei lá, algumas automações, mas aí eu acho que talvez a gente precisa desenhar um pouco ou criar um design document ali para aí a gente bate junto com foundation, outras pessoas, lideranças técnicas ali para entender Quais validações eventualmente a gente entende como necessário para ter o aceite de screens? Porque da forma como tá hoje, que aí eu concordo com Zamon, foi o que Al de eh tem um smoke test que o Mateus tá colocando ali para staging, tem algumas validações de API e tal, só que aí a validação, o aceite, ele fica limitado por conta de como tá What?

  
  

### **00:47:59**

  

**Daniel Gonçalves:** segurado do ambiente stage hoje para dependendo da aplicação, essas coisas até uma validação full, digamos assim, stage, a gente precisaria pens remodelar talvez alguns pontos da eh da solução, na verdade, expandir a solução. Eh, aí eu acho que para essa semana seria isso, né? Tipo, acho que tem essa parte de finalizar, fazer o release também desse stage, né? Eh, mas talvez a gente trabalhar em cima desse desenho doido, só que é assim para pra reliz mesmo, só falta a questão lá do do login tá pronto. Então, aí teve aquela questão que a gente olu lá do do a gente conversou com eles da VPN, então o Alex testou comigo na sexta. Você se lembra? Olha aquele aquele fluxo que a gente testou ali do login ali do posto. Eh, então em vez de olhar o o ambiente, né? Em vez de olhar o pont olhar o datadog. Eh, foi até um ponto que usarão de dá para pegar isso no health pelo datadog. Então daria esse em vez ele bater bater mon fonte de health, ele eh valida o health pelo datadog e aí os outros continuam pelo mesmo fluxo.

  
  

### **00:49:15**

  

**Daniel Gonçalves:** E acho que era isso. Então para para finalizar ali de stending ali, é é isso, é é só alterar isso para olhar pro datadog e o login qu tá dependendo ali. Login não é o o SSO ali tá dependendo. Eu só fiquei em dúvida, eh, que a gente saiu daquele papo com eu não sei se depois que a gente conversou ali, se ele entendeu que ele ainda precisa aprovar aquele PR lá, mas na verdade aquele PR era documentação. É, aquele lá era só da proposta. É sua proposta. E aí eu acho que talvez a gente pode insistir com ele também para tipo beleza, a gente vai expandir essa questão do um papo ali sobre o stage, mas para esse release a gente precisa dessa cara. É isso da co não sei se o Al pegou ali qual que foi a ideia. Sim, a gente conversou com ele ali na hora que ficou zanou e aí cor se tiver acompanhando também que era o seguinte, o utilizando isso daí gente vai ter alguns alguns serviços a gente não vai conseguir validar, a gente não vai conseguir testar ele ali realmente conta a conta.

  
  

### **00:50:31**

  

**Daniel Gonçalves:** E aí a ideia ter meio que um serviço, o bote ali é igual o tem o qui e o zelador que aí sim ele vai ficar responsável por testar esses ends internos, esses registes que não estão externalizados ali, a gente conseguir testar isso e aí sim a gente tem uma métrica validar e eh validar realmente o que foi feito ali. E aí, então se nota numa numa Ah,

**Aleff Alves Porto:** M.

**Daniel Gonçalves:** deixa m só não é a gente cria aqueles aquele cenário de teste, é um script de teste. É, tipo, eles gera um script teste ali falando assim, ó, tem que passar por tais fluxos aqui e tal, e aí o o próprio bot conseguir pegar esse fluxo completo, ou seja, vai precisar pegar o negócio de negociation para depois bater em repossession, depois bater em outro fluxo e aí sim esse visto, esse plugin interno, conseguir fazer todo esse workflow sem precisar ficar rodando só dentro do stage, né? faria isso depois ali, seria bem que isso seria depois do do babado, depois p ser feito, né, serado. Так.

  
  

### **00:51:42**

  

**Aleff Alves Porto:** Entendi. No caso, no caso, a gente ia criar um serviço para isso. Acho que esse serviço poderia ser até o aprova, o o cara que libera o merge, né, ou faz também, né? dependendo da configuração do rap.

**Daniel Gonçalves:** É, eventualmente se ele eh se ele der o veredito que a gente confia, ele poderia ser o cara que libera o mestre mesmo, né? Eh, porque se depender só de um humano lá da do aí vai gargal também.

**Aleff Alves Porto:** Ó, legal. Entendi. Acho que fica mais robusto mesmo. E aí a ideia é tipo ficar fazer as validações mais pelo data do Dog, né? tipo por logs e coisas do tipo.

**Daniel Gonçalves:** Ah, o dat dog vai ser só para é vai validar se o ambiente não não quebrou, né? Porque a gente, como a gente valida, a gente bate no end point, só que não são todos serviços que tem esse end point exportado, estão externalizados ali. Então a gente deixaria de bater point para chamar a o datad para verificar se o serviço subiu, OK?

  
  

### **00:53:01**

  

**Daniel Gonçalves:** Se não, tipo, não quebrou nada em vez de usar o o, entendeu? Por isso a gente vai utilizar o dat dog ali.

**Aleff Alves Porto:** Tá, então ele vai fazer cham. Entendi. Bacana.

**Daniel Gonçalves:** Eu só tô um uma dúvida que eu acho que talvez a gente pode ver esse foundation também. Eh, se a gente criar esse todo esse torno em staging, ele vai ser útil também para pro view, porque eventualmente eh foundation não vai querer que a gente que stage seja o fluxo de validação no fit e sim o ambiente preview. Eh, tipo, essa solução ela pode ser agnóstica, independente de qual ambiente que vai testar, se é preview, se el stage, fazendo gnóstica, aí a questão da da como é que tá, mas dá para fazer uma agnóstica e talvez já fazer direto para também, né? Não sei como é que tá o andamento disso. É, eu acho que preview ainda não tem a infra creditos eh pronta para isso, mas se a gente fizer assim, acho que a gente acredita retrabalho, porque a gente teria que fazer isso.

  
  

### **00:54:09**

  

**Daniel Gonçalves:** É tanto que o comando surgiu ali para que a gente ia inicialmente fazer, né? A gente viu que não tinha ali o o a infra configurada ali para isso. Uhum. Beleza. Eh, só que aí para essa semana, eu acho que depois a gente fica próximo ali de f deixa usar nome para para ele provar o desenho da solução ali, né? Talvez comprar o Ari para pra gente conseguir fazer um releas da assim desse comando takeover aqui. E eu acho que a gente poderia aproveitar o person também pra gente já fazer o desenho, fazer esse desenho da questão de barra para Sim. Eu já tô fazendo o desenho do monor, não vou fazer nada nem tal. Só vou Mas é bom a gente já tá na frente, né? Isso já nasceria no momento? Tipo assim, tipo assim, mas primeiro vamos entender como é que vai ser, porque vai ter que ter, né, as mesmas coisas que a gente tava falando, dat dog, gira e os caramba. Então, e tem um último aqui que aí é do Pcare, que é Foundation marcou uma agenda hoje à tarde, eh, que eles, isso aqui a gente depende muito de foundation para questão de infra mesmo, para ter o Roberto automático, essas coisas.

  
  

### **00:55:48**

  

**Daniel Gonçalves:** Aí as lideranças lá de foundation marcaram um papo com a gente hoje, eh, para entender, né, que que eles precisam priorizar para eventualmente a gente conseguir eh liberar esse fluxo, porque isso aqui é fundamental, né? Porque uma vez que a gente abre a porteira ali de PRS com IA, aprovação com IA, eh validações com IA,

**Aleff Alves Porto:** Eu perce

**Daniel Gonçalves:** a gente vai colocar muito mais coisa em pró do que a gente coloca hoje. Aí depender de um ano verificar data do Dog, essas coisas para abrir incidente, dar Hback, essas coisas, aí vai virar um caos no ambiente aí. Só que isso aqui eu só coloquei porque a gente tem esse papo hoje à tarde com eles, eh, para entender o próximo passo, né? Se tem coisa da factor aqui para fazer, se a gente vai fazer algum iners com eles ou eles vão fazer alguma parada e a gente aguarda eh eles entregarem pra gente fazer. Aí, tipo, eh, a gente não decide nada exatamente sobre H, então a gente não tiver esse papo com eles ali para eu tô nessas duas agências quando de colégou No. Ah, se quiser eu te pro se quiser também.

  
  

### **00:57:04**

  

**Daniel Gonçalves:** Ah, não sei como é que eh

**Aleff Alves Porto:** Não, tô pode pôr, pode colocar.

**Daniel Gonçalves:** beleza. Acho que de plan é isso. Eh, é uma semana mais pra gente de de refinamentos e planejamentos mesmo, sabe? Pra gente não ter trabalhos à toa aí. Beleza,

**Aleff Alves Porto:** Beleza.

**Daniel Gonçalves:** acabamos na hora aí, rapaz. A gente tá muito coisado, cara. A gente tá muito no pontual.

**Aleff Alves Porto:** Não, eu gostei, pô.

**Daniel Gonçalves:** Posso mostrar,

**Aleff Alves Porto:** Conta.

**Daniel Gonçalves:** posso mostrar o videozinho que eu fiz aqui para para eles agora? Pode só.

**Aleff Alves Porto:** Manda aí, pô. A galera aqui tá maior videomake, marketing.

**Daniel Gonçalves:** Ah, pô,

**Aleff Alves Porto:** Que isso?

**Daniel Gonçalves:** aqui a galera da que a depois que a Carol deu essas ideias aí, oxe, a galera engaja, pessoal da mídia aqui.

**Aleff Alves Porto:** O videozinho fica bom, viu? No,

**Daniel Gonçalves:** Vou entrar na agenda aí. Aguenta aí, macho. Aguenta aí que eu tô entrando aí.

  
  

### **00:58:23**

  

**Aleff Alves Porto:** vai lá.

**Daniel Gonçalves:** Tu vê também. Tu tá compartilhando tua tela ainda, mas que eu não achei a minha agenda. Tá aí, ó. Foi só legal não.

**Manoel Jose De Freitas Neto's Presentation:** tem uma ideia para deixar o Arness melhor. Agora ela tem caminho. Clique no botão do canal ou abra o formulário no GTHub.

**Daniel Gonçalves:** Aí,

**Manoel Jose De Freitas Neto's Presentation:** Descreva o problema e a sugestão. Pronto, sua ideia pública com a Label Arness Ideia. Nada se perde. Toda segunda às 9 da manhã o bot publica as ideias novas no matreado do canal. Você vota com joinha na resposta da ideia. São 15 dias de votação e cinco votos levam a ideia para triagem. A factor avalia e quando a ideia vira entrega, quem sugeriu e quem votou ficam sabendo. Sugira, vote, acompanhe.

  
  

### **00:59:35**

  

**Manoel Jose De Freitas Neto's Presentation:** A próxima melhoria do Arnés pode ser a sua.

**Daniel Gonçalves:** Português de Brasil. Tem português de Portugal. Não,

**Aleff Alves Porto:** Eh,

**Daniel Gonçalves:** mas eu acho que é fizemos ajustes aí. Acho que ficar muito bom. Vou colocar. Ô, mano, tá ruim para c\*\*\*\*\*\* a voz. Melhor é isso. Então comenta aí, mas ficou muito bom essa ideia desse fluxo também, né, pra galera. É legal porque eu acho que o vídeo fica mais intuitivo da galera clicar ali para ver, porque às vezes manda um textão, o cara fala assim: "Ah, e o vídeo você vê ele rapidinho, 1 minuto ali, ali, 40 segundos, pô, você já entende fluxo ali." O negócio é que tem que ser curto porque ninguém vai ler, ninguém vai ler a questão. O próprio bote que fica colocando as eh as releases aqui do Lemon Pai lá no canal, ele colocava um texto gigantesco assim. Vamos ver. Ninguém vai ler isso aí, meu amigo. Vamos, vamos encurtar.

**Aleff Alves Porto:** Оп.

  
  

### **01:00:43**

  

**Daniel Gonçalves:** É boa demais. Acho que agora tem que ter todos tem que ter todo um videozinho. Pô, já aproveita e aprova aí o chamadinho que eu vou ter que você aprovar aí na equipe aí. Aí, pronto. Aí agora porque falta agora a gente já tá conectado o Slack com GitHub, então falta o GitHub ter acesso ao ao a orgá aí finalmente já está tudo certo. Então, hoje à tarde talvez a gente consegue fazer. Ah, talvez, cara. Talvez, ó. E esse daí é como é do Ei, é do ei plugin. Ó, ele ainda não tem voz ainda. Vou, ele tá, eu acho que ele tá colocando voz agora. Esse, essa documentação aí que a gente podia fazer com pai. Uhum. Dá, pior que dá para fazer, dá para fazer, dá para fazer tipo uma um documentação de porque como é par também tem um figma aí, poxa, eu fico pensando se a gente usa o Figma ou se a gente usa aqui, sabe? Como assim?

  
  

### **01:02:23**

  

**Daniel Gonçalves:** Porque o o dá para toda tudo que tá do tudo que tá dentro do Figma Aham. O você vai ter acesso lá também, né? Aham. O porque tipo, tudo isso daqui é customizado pro Creditas, pro Creditas deve, né? Aí, pô, poderia aqui criar colocar o uma criar um plugin aqui para colocar todos os componentes do Lemon Pie aqui no catálogo. É, para já catálogo de plugins, mostuário de uso do quem quer quer ser aquele é que quer ser aquele, como é que é o nome que é aquele que a gente botou primeiro? O, do caderno no Storebook. Storybook até até no Storebook aí. Pronto. Bem melhor. Então teria tipo componentes visuais ali pra galera conseguir já ver ali. Exato. É igual documentação do CHN, né? Uma documentação desses tem daria dariazinha fácil. Ia ser bem legal porque aí dá para colocar até que hoje eu não tenho isso no no storybook. Eu não deixa ele muito robusto ainda a documentação, mas seria muito legal dar para mexer na propia e ver dos component que eu posso usar esse cara.

  
  

### **01:03:37**

  

**Daniel Gonçalves:** Quando eu tava trabalhando em payments pra gente rodar, eu acho que era do eu vi do app na época eu trabalhava em payments para eu conseguir ver algum componente que tinha ali no design system, pô, eu tinha que rodar o o eu tinha que rodar o projeto na minha máquina para conseguir ver e conseguir realmente ele qual qual o qual componente utilizar tendo assim a visualização assim mais rápida, pô. Isso já Pois é, vai ficar bem legal. Porque tá até com o logo antigo, né? É isso que eu ia falar no vídeo lá. Tá com o logo da antiga. Não, mas no nesse aqui não. Esse aqui eu acho que tá tá certo. Ah, já tá certo. É que esse daqui pegou a a do developer hub, mas aí ajustar também ele. Isso daí ele é que eu primeiro ele me deu o storboard, né? Então é só para eu aprovar. Bom demais. É porque esses bagulho de vídeo também, velho. Eu eu peguei assim uma vez para estudar isso em grande, forte forte forte. Eu, pô, eu talvez sabe esses bagulho de enganar velho no no Kawai? Eu sei fazer, pô. Eu sei fazer, velho. Na moralzinha, eu sei fazer mesmo. Há 1000 anos atrás eu mexia muito no Sony Vegas no aí. Bom, galera, acho que de planin é isso, então, aí algo pegando para essa semana do ano do desmão lá.

**Aleff Alves Porto:** para mim aqui. Tranquilo, só chuva, viu? Meu PC aqui tá meio minha minha luz tá cá off aí vocês não liga não.

**Daniel Gonçalves:** Ah, não, de boa. Beleza. Então, pessoal, vamos nos falando aí ao longo do dia e da semana aí. Já chegou.

**Aleff Alves Porto:** Show. Valeu, Dani. Valeu, Manu. Valeu, valeu, valeu.

  
  

### **A transcrição foi encerrada após 01:05:58**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr