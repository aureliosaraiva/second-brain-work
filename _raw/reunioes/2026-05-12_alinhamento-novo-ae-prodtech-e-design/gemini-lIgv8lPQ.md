# ð Observações  

 mai. 12, 2026

## Alinhamento Novo AE \[prodtech e design\]

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Rafaela Grochewski](mailto:rafaela.grochewski@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com)

Anexos [Alinhamento Novo AE \[prodtech e design\]](https://calendar.google.com/calendar/event?eid=NnNwNjJwMzQ2Y3NqNGI5aDcxZ2o2YjlrNzBvbTRiYjI2Z3NqOGJiMjZsZ202b2htNzByNjJjYjJjZ18yMDI2MDUxMlQxMzMwMDBaIHJlbmFuLnNhbnRvczJAY3JlZGl0YXMuY29t) [Notes - Alinhamento Novo AE \[prodtech e design\]](https://docs.google.com/document/d/1jHKGX2QiyQ43q8fQeR3cNvQki5Clp-hBNYJItagp1lU/edit)

  
  

### Resumo

Revisão de fluxo de desenvolvimento front-end e a evolução tecnológica de portais e serviços digitais.  
  
**Fluxo de trabalho front-end**  
Discussão abordou dificuldades com scripts e a complexidade na migração de projetos legados para React. O grupo analisou a ineficiência de usar frameworks modernos em páginas estáticas simples.  
  
**Limitações do HTML rústico**  
Desenvolvimento para e-mail marketing exige HTML arcaico devido a limitações de renderização de clientes antigos. Essa técnica manual ressalta desafios de manutenção e falta de otimização automatizada.  
  
**Evolução dos portais digitais**  
Mudanças no consumo de notícias indicam declínio de portais tradicionais em favor de redes sociais. A análise apontou modelos de monetização e a relevância de provedores legados.

  
  

### Próximas etapas

  - \[Renan Santos\] Descobrir Adição: Determinar método para incluir acesso ou script em novo projeto. O processo possui regras complexas.

  
  

### Detalhes

  - **Discussão sobre Entrega de Script e Acessos**: Renan Santos confirmou com Ronaldo Dias que o script não foi enviado, e Ronaldo Dias informou que enviou o arquivo em um canal onde podem abrir uma nova mensagem, se necessário \[i\]. Ronaldo Dias também mencionou que Carol liberou seu acesso, e Raul também o possui \[i\]. Renan Santos compartilhou que está tendo dificuldades para adicionar o script a um novo projeto devido a restrições e expressou satisfação ao trabalhar com arquivos mais básicos, como HTML e CSS, distanciando-se um pouco do React \[i\].
  - **Nostalgia e Evolução do Desenvolvimento Front-end**: Ronaldo Dias expressou sentir falta dos antigos \*template engines\* de PHP, onde o HTML ficava parcialmente no \*back-end\* com um mínimo de lógica, o que tornava o desenvolvimento muito mais simples do que a mecânica do SPA (Single Page Application) \[i, j\]. Renan Santos lembrou que na época era possível pegar um dado do \*back-end\* e colocá-lo no \*front-end\* no mesmo arquivo PHP \[ii\]. Ambos concordaram que o desenvolvimento antigo com PHP, incluindo estilos CSS e JavaScript \*inline\*, era mais difícil de manter, mas Ronaldo Dias destacou que a prática de ter os arquivos \*front-end\* separados com um mínimo de lógica nos \*template engines\* era muito mais simples \[ii, iii\].
  - **Experiência em Projetos Legados e Migração para React**: Renan Santos compartilhou uma experiência em um projeto \*freelance\* onde o \*back-end\* e a base eram totalmente em PHP, com código "cuspido" diretamente para o \*front-end\*, e eles estavam migrando para o React \[ii\]. Eles mencionaram que a falta de documentação e as regras de negócio desconhecidas dificultavam o trabalho, exigindo a análise do código para descobrir as regras \[ii, iii\]. Ronaldo Dias ressaltou que a simplicidade do desenvolvimento em \*template engines\* não incluía a complexidade de estados e outras funcionalidades que o React introduziu, mas resultava em um \*refresh\* da tela a cada troca de URL \[iii\].
  - **Uso Inadequado de Frameworks e Otimização**: Renan Santos e Ronaldo Dias discutiram o uso de React para páginas estáticas, como \*landing pages\*, argumentando que é um exagero que acontece por se estar acostumado com ferramentas que já fazem a parte burocrática e otimizam o código, como minificação e ofuscação \[iv\]. Renan Santos explicou que, para uma \*landing page\* básica, a otimização manual não é estritamente necessária, mas para sites maiores com mais efeitos e scripts, o tamanho do arquivo pode se tornar um problema \[iv, v\]. Ronaldo Dias mencionou ferramentas antigas como Grunt e Gulp, usadas para agrupar e otimizar código, e Renan Santos notou que o uso dessas ferramentas diminuiu com o tempo \[v\].
  - **Desafios na Criação de HTML Puro e Sistemas de Design**: Renan Santos compartilhou que em seu último projeto \*freelance\*, a entrega era apenas HTML e CSS puros, sem minificação, pois o código seria copiado e colado em uma instância do WordPress, focado apenas no sistema de design \[v\]. A decisão de usar HTML puro causou problemas quando componentes precisaram ser ajustados em múltiplas páginas, levando Renan Santos a tentar otimizar com \*handlebars\*, o que consumiu mais tempo do que o esperado \[vi\]. Renan Santos concluiu que, para um projeto contínuo, a dependência do HTML puro é ruim e que preferiria usar o React, que simplificaria a aplicação e seria melhor para uma ferramenta como o Codex, mas o React não geraria o código HTML tão limpo quanto os clientes exigiam \[vi, vii\].
  - **Desenvolvimento de HTML para E-mail Marketing**: Ronaldo Dias comentou que a automação moderna pode levar à perda de habilidades específicas, citando como exemplo o desenvolvimento de e-mail marketing, que exige HTML puro, rústico e, às vezes, "gambiarra" devido às diferentes formas de renderização dos clientes de e-mail \[vii\]. Ronaldo Dias mencionou que não é possível usar \*tags\* HTML modernas, sendo necessário o uso de tabelas, pois clientes de e-mail antigos, como o do BOL, podem não reconhecer as \*tags\* e distorcer o e-mail \[viii\]. Renan Santos compartilhou que já teve essa mesma dificuldade e se surpreendeu ao ver o e-mail do BOL sendo anunciado em uma empresa \[viii\].
  - **Discussão sobre Provedores de E-mail Antigos (BOL e IG)**: Ronaldo Dias e Renan Santos pesquisaram a existência e o estado atual do BOL Mail, descobrindo que ele ainda existe e oferece recursos como grande espaço de armazenamento, mas agora cobra a partir de R$ 13,40 por mês \[ix\]. Ronaldo Dias também relatou sua experiência com o IG Mail, que inicialmente migrou para a infraestrutura do Gmail e depois fez um \*downgrade\* para uma infraestrutura própria de pior qualidade \[ix, x\]. O IG começou a cobrar pelo backup de e-mails, o que fez com que Ronaldo Dias abandonasse o serviço, pois não era possível acessar o servidor MTP sem pagar \[x\].
  - **Modelos de Negócios de E-mail Gratuito e Pagamento**: Renan Santos e Ronaldo Dias refletiram sobre o alto custo de infraestrutura para fornecer serviços de e-mail com grande espaço de armazenamento e tráfego \[x\]. Eles observaram que grandes empresas como Google e Microsoft podem oferecer e-mail gratuitamente porque vendem dados e usam modelos de análise para direcionar publicidade \[xi\]. Ronaldo Dias sugeriu que plataformas menores, como o BOL, não têm a capacidade técnica para usar esse tipo de inteligência e precisam cobrar ou depender de propaganda explícita \[xi\].
  - **Existência Contínua de Portais Antigos (UOL e IG)**: Renan Santos expressou surpresa com a persistência do portal BOL e, por extensão, do IG \[xi, xii\]. Ronaldo Dias e Renan Santos discutiram a surpresa pela existência contínua do portal UOL (que adquiriu o BOL), notando que o UOL faz parte de um grupo que inclui o PagBank e o ingresso.com, sugerindo que essas outras empresas podem estar financiando a manutenção do portal \[xii\]. Ronaldo Dias questionou a relevância contínua do portal de notícias e do bate-papo do UOL \[xii\].
  - **Tendências de Consumo de Notícias**: Ronaldo Dias e Renan Santos observaram que o consumo de notícias por meio de portais tradicionais está diminuindo \[xiii, xiv\]. Ronaldo Dias mencionou que utiliza o \*feed\* de notícias do Google em seu Android, o que proporciona uma curadoria de conteúdo \[xiii\]. Renan Santos concordou que acessar sites de notícias é uma prática que está morrendo, especialmente entre as gerações mais jovens, que consomem notícias principalmente por meio de redes sociais como Instagram e TikTok \[xiv\]. Ronaldo Dias criticou o uso do \*feed\* por proporcionar uma câmara de eco, exibindo apenas notícias que se alinham com os interesses da pessoa \[xiv\].
  - **Relevância de Notícias e Falhas de Conectividade**: Ronaldo Dias mencionou que sua internet estava travando e que ele só fica sabendo de certas notícias, como a explosão de gás no Jaguaré, por ouvir a TV ligada, e não por acessar portais \[xiv, xv\]. A conexão de internet de Ronaldo Dias apresentou problemas durante a conversa \[xiv, xv\]. Renan Santos comentou que o resumo da conversa seria irrelevante, já que o assunto da reunião se desviou, e brincou sobre a IA documentar a falta de relevância do resumo \[xv\].

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=uZmz3xPCLbsX1Y9YOdiADxIWOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis