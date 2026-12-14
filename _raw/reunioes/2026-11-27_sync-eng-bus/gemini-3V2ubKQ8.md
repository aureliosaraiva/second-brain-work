# **ð Observações**  

 nov. 27, 2026

## **Sync Eng BUs**

convidado [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Jonattas Pedroso](mailto:jonattas.pedroso@creditas.com) [Rafael Poltronieri Xavier Borges](mailto:rafael.borges1@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Leandro Varella Tocachelis](mailto:leandro.tocachelis@creditas.com) [~~Renato Zannon~~](mailto:renato.zannon@creditas.com.br)

Anexos [Sync Eng BUs](https://calendar.google.com/calendar/event?eid=NDZxcmV1ZGMzNnAwMXA2cGoxOXBzaXBxbmpfMjAyNjExMjdUMTkwMDAwWiBlZHVhcmRvLm1hY2FuQGNyZWRpdGFzLmNvbQ) [Anotações do Gemini](https://docs.google.com/document/d/1VmeArwKntXaeZkbm_-0GYlZqSoB1J67ucOqCg61CQOo/edit?usp=meet_tnfm_calendar) [Notes - \[Proposta\] Sync Eng BUs](https://docs.google.com/document/d/1neCOqO4BCcaRv7r6u75pFhRyPkK0V6tKk8ekJys9DQQ/edit)

  
  

### **Resumo**

Reunião abordou migração de base com prazos e segurança com incidentes e automação.  
  
**Migração e Sobrecarga de Equipes**  
Discussão sobre prazos da consultoria e alinhamento de código para mitigar gargalos.  
  
**Segurança e Legados**  
Priorização da segurança após incidente e urgência na reescrita de aplicações legadas.  
  
**Automação e Testes com IA**  
Avaliação de ferramentas de automação e impacto da inteligência artificial em testes.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Plano de mapeamento de sistemas legados** Foi debatida a proposta de mapeamento de sistemas em stacks legadas ou não suportadas para estruturação de plano de priorização junto ao Forcano.

  

## **Alinhada**

  - **Uso do zelador nas rotinas de segurança** Ficou alinhado incorporar o uso do zelador para observabilidade e segurança, definindo codeowners e cobrando o acompanhamento dos requests.

  
  

### **Próximas etapas**

  - \[O grupo\] Mapear Campo: Mapear o campo e enviar para o Rider para incluir a flag de lead migrado na base de dados.
  - \[Ronaldo Dias\] Compartilhar Queries: Disponibilizar as queries das réplicas de banco de dados para os interessados.
  - \[Rafael Poltronieri Xavier Borges\] Enviar informações compras: Compartilhar detalhes e contatos sobre o processo de compra de vouchers corporativos.
  - \[Ronaldo Dias\] Confirmar taxas reembolso: Verificar junto ao setor de compras se a taxa de serviço de emissão de vouchers é elegível para reembolso.
  - \[Eduardo Maçan\] Alinhar mapeamento sistemas: Discutir com Zanon a priorização e o mapeamento de sistemas legados para melhorias de segurança.
  - \[O grupo\] Incorporar zelador rotina: Implementar o uso da ferramenta zelador na rotina dos times para monitoramento de observabilidade e segurança.

  
  

### **Detalhes**

**Migração de Base e Prazos com a Consultoria**: André Da Silva Cardoso e Rafael Poltronieri Xavier Borges discutiram atrasos decorrentes da migração de base. Ronaldo Dias agradeceu a Felipe pelo empenho rápido, explicando que a consultoria externa possui um prazo estrito para realizar a migração e garantir o recebimento dos valores ainda no ano corrente, evitando que eventuais atrasos internos sirvam de pretexto para falhas no processo.

-----

**Carga de Trabalho e Sobrecarga nas Equipes de Engenharia**: Ronaldo Dias destacou as dificuldades enfrentadas na equipe de Orchestration, resgatando que o suporte de outras frentes, como modernização de home, seria acionado se necessário. André Da Silva Cardoso relatou que atuará diretamente com código e aprovação de PRs a partir de segunda-feira para mitigar o gargalo de contar com apenas uma pessoa por time.

-----

**Incidente de Queda de Conversão em Autoecot e Atuação do Cláudio**: Ronaldo Dias relatou um tombo inexplicado na conversão em autoecot sem logs de erro aparentes, exigindo investigação minuciosa para a reunião do Monfle Review. Com o auxílio de Cláudio, descobriu-se que uma alteração em um fluxo introduziu uma Gray zone que descartava leads indevidamente ao rodar políticas de estoque em estoque parado, problema camuflado pelo funcionamento correto para novos clientes.

-----

**Volume de Leads da Inshur e Ajustes no Rider**: Rafael Poltronieri Xavier Borges e Ronaldo Dias debateram o alto volume de leads gerados pela Inshur (com registros de 33.000, 279.000 e 56.000), o que consumiu cotas e impactou os custos e as equipes de auto e home. Rafael Poltronieri Xavier Borges apontou a necessidade de mapear e enviar uma flag para o ridar indicando se um lead foi migrado ou não, para que o sistema desconsidere tais registros nas métricas.

-----

**Acesso a Réplicas de Dados na LAP**: Ronaldo Dias informou a disponibilidade de réplicas de dados diretamente na LAP, detalhando que essas tabelas oferecem informações mais amplas do que os eventos limitados de step e low application updated. Ronaldo Dias se comprometeu a compartilhar as queries correspondentes com os demais integrantes interessados.

-----

**Gestão de Budget e Aquisição de Vouchers para Eventos Remotos**: Ronaldo Dias relatou dificuldades burocráticas com o departamento de compras e o Oracle para adquirir vouchers de iFood ou Smash Card utilizando CNPJ para uma festa remota destinada a vinte e uma pessoas baseada no budget de R$ 75 por pessoa. Leandro Varella Tocachelis sugeriu o pagamento direto e posterior pedido de reembolso, enquanto André Da Silva Cardoso alertou que taxas de serviço do Smash Card não são integralmente reembolsadas, gerando pequenas perdas financeiras por colaborador.

-----

**Segurança da Informação e Adoção do Zelador**: Eduardo Maçan enfatizou a priorização da segurança após incidentes recentes e relatou medidas preventivas, como o uso de múltiplos aparelhos celulares e pastas criptografadas. No âmbito técnico, Eduardo Maçan e André Da Silva Cardoso alinharam a necessidade de incorporar o zelador como ferramenta primária de observabilidade e segurança em todos os repositórios. Com base em estudo empírico de Aurélio indicando que oitenta por cento dos PRs do zelador poderiam ser automatizados, a equipe discutiu os limites de aprovação automática e a classificação em tiers das aplicações para resguardar rotinas financeiras sensíveis.

-----

**Incidente de Segurança em Homefin e Reescrita de Legados**: Eduardo Maçan revelou um incidente em homefin em que um atacante explorou um formulário mal protegido e uma falha de SQL Injection em um backend legado, extraindo uma amostra de 0,01% de credenciais e dados pessoais. Embora o escopo não envolvesse transações financeiras, Eduardo Maçan destacou a urgência de acelerar a reescrita das aplicações legadas em conjunto com Daniel Rice, Zanon e Aurélio, além de propor ao comitê de arquitetura um mapeamento estruturado de sistemas legados para priorização junto ao Forcano.

-----

**Impacto da Inteligência Artificial em Revisões de Código e Testes End-to-End**: André Da Silva Cardoso, Eduardo Maçan e Renan Santos analisaram como o uso de inteligência artificial por atacantes facilita ataques direcionados e automatizados, assemelhando-se a script kiddies avançados. Renan Santos pontuou que, com códigos gerados por inteligência artificial, a revisão tradicional focada em estilo perde sentido, devendo o processo concentrar-se na validação de implementação e testes de comportamento. Eduardo Maçan complementou que testes end-to-end tornaram-se viáveis e eficientes com o auxílio de automação via Cloud, superando o abandono histórico dessas suites por custos de manutenção.

-----

**Custos e Processos para Testes de Frontend**: Eduardo Maçan e Renan Santos discutem a viabilidade e os custos associados à execução de testes automatizados de frontend utilizando IA. Renan Santos aponta que o sucesso da iniciativa depende de pessoas engajadas, a exemplo de Mateus Alcova, e da formalização de um processo claro para manter os testes atualizados a cada nova funcionalidade. Eduardo Maçan acrescenta que a prática de testes agrega valor ao auxiliar na validação de códigos, mesmo para profissionais menos experientes.

-----

**Interação e Automação com o Oracle Forms**: Eduardo Maçan relata dificuldades ao utilizar uma ferramenta de IA para interagir com a interface do Oracle Forms, destacando problemas com elementos de busca e aplicação de filtros. Ronaldo Dias e Leandro Varella Tocachelis comentam sobre a complexidade e o aspecto antiquado da interface do Oracle Forms. Eduardo Maçan discute a possibilidade de estruturar scripts ou chamadas de API para mitigar os custos elevados com tokens de IA em execuções recorrentes.

-----

**Avaliação de Ferramentas de Automação de Navegadores**: Eduardo Maçan, Ronaldo Dias, Renan Santos e Andre Da Silva Cardoso comparam ferramentas de automação como Selenium, Cypress e Playwright, sendo este último apontado como uma alternativa mais moderna em relação ao Selenium. Ronaldo Dias e Renan Santos detalham aspectos técnicos relacionados à manipulação direta do motor de navegadores e à simulação de ações de usuários. Andre Da Silva Cardoso compartilha o contexto sobre o desligamento de um estagiário decorrente de limitações técnicas e de raciocínio lógico na criação de suítes de testes com Selenium.

-----

**Relato de Caso sobre Recuperação de Senha no Facebook**: Eduardo Maçan compartilha um relato pessoal sobre o uso de automação com Selenium para explorar um mecanismo de recuperação de senha no Facebook com o objetivo de identificar números de telefone de contatos. Eduardo Maçan descreve que o processo automatizado testava combinações numéricas parciais com base em prefixos conhecidos de operadoras até confirmar o envio do código de recuperação.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=AJvgsLMgpQ3A14ted-U_DxIPOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis