# **ð Observações**  

 jul. 6, 2026

## **\[Orchestration\] Refinamento Técnico**

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari Sampaio](mailto:mariana.sampaio@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Thiago Kido](mailto:thiago.kido@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Luiz Morais](mailto:luiz.morais@creditas.com) [Gustavo Akira Uekita](mailto:gustavo.uekita@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [~~Renan Santos~~](mailto:renan.santos2@creditas.com)

Anexos [\[Orchestration\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=ZzA4dTdpb3Y2dWU5NWJpZTZzM29idWRkMGRfMjAyNjA3MDZUMTgwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?usp=drive_web&tab=t.j040knwom0gd) 

  
  

### **Resumo**

Reunião definiu fluxos de retrabalho com validação de arquitetura e estratégia de implementação para widgets de biometria.  
  
**Implementação de fluxos retrabalho**  
A equipe validou a execução em modo sombra para testes de novos componentes sem impactos operacionais. O desenvolvimento inicial foca no retrabalho sem suporte para edição de dados.  
  
**Estrutura de orquestração técnica**  
O sistema delegará a inteligência de regras ao orquestrador de retaguarda, enquanto a interface consumirá intenções padronizadas. Foi decidido propagar o identificador de análise para manter o contexto entre etapas.  
  
**Estratégia de implementação widget**  
A equipe optou pela substituição direta do widget de biometria, priorizando o monitoramento de conversão sobre testes complexos. A migração completa do repositório legado foi adiada para prevenir retrabalho adicional.

  
  

### **Próximas etapas**

  - \[Vinicius Rodrigues\] Comunicar Fernando: Compartilhar o status dos componentes de vistoria, renda e residência com Fernando.
  - \[Gustavo Bertolino\] Cadastrar motivos: Realizar o registro dos motivos de refluxo na estrutura da LAP nos ambientes de Staging e Production.
  - \[Tatiana Nogueira\] Consultar Erica: Perguntar sobre a diferença técnica entre a reanálise de crédito e o refluxo interno.
  - \[Tatiana Nogueira\] Iniciar discovery: Conduzir o processo de descoberta para definir quais dados podem ser editados e a melhor experiência para alteração de renda e endereço.
  - \[Guilherme Malinski\] Ajustar componente: Atualizar o componente de renda para permitir salvar a informação de renda confirmada.
  - \[Tatiana Nogueira\] Validar refluxos: Validar a questão dos refluxos internos com a equipe de crédito. Enviar a resposta final para o grupo amanhã.
  - \[Gustavo Bertolino\] Cadastrar tarefas: Cadastrar as tarefas de backoffice referentes à renda, residência e vistoria. Implementar o cadastro conforme o planejamento atual.
  - \[Guilherme Malinski\] Atualizar modelo: Solicitar que Erica retorne para atualizar o modelo de exibição. Ajustar o componente conforme a necessidade discutida.
  - \[Renato Filippelli, Vinicius Rodrigues\] Desenhar backend: Desenhar a lógica de backend necessária para diferenciar as tarefas de renda e integrar o identificador da análise. Garantir a correta criação das novas etapas no refluxo.
  - \[Ronaldo Dias\] Cobrar Autovist: Enviar mensagem para a equipe do Autovist sobre o retorno pendente. Realizar o contato após as 17h.

  
  

### **Detalhes**

  - **Atraso na entrega dos novos componentes**: Tatiana Nogueira informou que a subida dos novos componentes de vistoria, renda e residência, que estava prevista para hoje, será adiada. O time está focado em ajustes na política de isenção, e a entrega ocorrerá após essa correção, com previsão de subida inicial em "shadow mode" por volta de quarta-feira, antes de ir para produção.
  - **Definição de Shadow Mode**: Gustavo Bertolino questionou o significado e a funcionalidade do "shadow mode". Tatiana Nogueira explicou que se trata de uma execução da política de decisão em paralelo, avaliando caminhos diferentes antes da efetivação. Vinicius Rodrigues complementou que a mudança envolve diferenciar a política antiga da nova no sistema Criel, aplicando regras adicionais apenas quando o lead for direcionado para a nova esteira.
  - **Parametrização da política**: Vinicius Rodrigues confirmou que a parametrização da política com os novos parâmetros para análises aprovadas manualmente já foi concluída. Ele se comprometeu a informar Fernando sobre o progresso, visto que o time já possui os insumos necessários para o trabalho ([00:02:11](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.5xpgjnzi1o8)).
  - **Estrutura do Hub Refluxo**: A discussão avançou para o "Hub Refluxo". Gustavo Bertolino pretende cadastrar os motivos na estrutura da Lap. Vinicius Rodrigues destacou que já existem tarefas no board para alimentar o evento de "step created", o que permitirá ao orquestrador identificar o "resolution type" (descartado, interno ou cliente) e ajustar o workflow para lidar com o refluxo ([00:02:11](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.5xpgjnzi1o8)).
  - **Validação do Shadow Mode**: Ronaldo Dias esclareceu que a execução da política em shadow mode não trará impactos negativos, pois não afetará o fluxo atual de produção. Vinicius Rodrigues afirmou que, após a aprovação do Pull Request, a funcionalidade poderá ser habilitada sem riscos operacionais ([00:04:40](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.emmoy4dcpjkk)).
  - **Diferenciação entre Reanálise e Refluxo Interno**: Gustavo Bertolino questionou a necessidade de uma categoria de "reanálise de crédito" distinta de "refluxo interno". Ronaldo Dias argumentou que não deveria haver uma categoria separada, defendendo que tudo seja classificado como "refluxo interno" para evitar confusão no motor de decisão. O time concordou em alinhar essa visão para garantir a consistência do mapeamento ([00:05:31](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.7wgu5ymz7lh8)).
  - **Mapeamento de Motivos e Tipos**: Gustavo Bertolino detalhou a estrutura dos motivos, mapeando renda, residência e vistoria. Ele propôs o uso de categorias de "rework" para refluxos (customer/internal) e "rejected" para descartes. A equipe discutiu a importância da granularidade para que o orquestrador diferencie casos de retrabalho de recusas definitivas ([00:09:32](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.c179zpksvu4w)).
  - **Plano de Implementação dos Cadastros**: Gustavo Bertolino seguirá com o cadastro dos motivos via API (post) em staging e produção. Embora não haja uma interface dedicada para operações no momento, a equipe validou que o uso de endpoints é adequado e o histórico de auditoria será suficiente para controlar as alterações ([00:16:24](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.8jk01kin5gl1)).
  - **Feature de Edição de Dados**: Renato Filippelli questionou sobre a possibilidade de edição de informações (renda e endereço) por analistas. Tatiana Nogueira esclareceu que essa funcionalidade, embora importante, não é a prioridade imediata e será tratada após a conclusão dos refluxos. Portanto, na fase atual, não haverá edição de dados, resultando em recusas ou descartes caso a informação esteja incorreta ([00:18:20](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.c4wfyonx2o4k)).
  - **Refluxo e Cálculo de Renda**: Ronaldo Dias e Guilherme Malinski debateram os cenários de refluxo para renda. Eles identificaram a necessidade de evolução para lidar com casos onde a renda declarada não é confirmada ou quando são necessários mais documentos, mencionando que o cálculo de renda mínima ainda é um desafio a ser resolvido ([00:21:51](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.5x6r41rtyzq0)).
  - **Entrega Atual Sem Edição**: Ficou acordado que a entrega atual do refluxo focará em permitir que o usuário refaça atividades, sem suporte para edição de dados. Futuras evoluções incluirão a edição de renda e endereço, após um processo de descoberta liderado por Tatiana Nogueira ([00:25:27](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.czfg565ppu4v)) ([00:28:38](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.p90whrboci15)).
  - **Biometria e Gray Zone**: Guilherme Malinski abordou o fluxo de biometria, explicando que existe um mecanismo de "Gray Zone" com cinco tentativas automáticas. Ele busca eliminar a intervenção manual do analista nesses casos, automatizando o processo para evitar que o analista tome decisões sobre aprovações ou recusas que deveriam ser automatizadas ([00:26:33](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.t43fqqdgwc0e)).
  - **Distinção entre Renda Fixa e Variável**: Luiz Morais e Guilherme Malinski discutiram a necessidade de diferenciar renda fixa e renda variável no front-end. Decidiram que é necessário um campo ou filtro para essa exibição, permitindo que o analista identifique corretamente o tipo de pendência ([00:35:23](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.1s95zhrbwuc4)).
  - **Simplificação da Jornada no Refluxo**: Guilherme Malinski propôs que, no refluxo, o sistema apresente uma experiência simplificada para o usuário, solicitando apenas o que é necessário, em vez de repetir toda a jornada original. Ronaldo Dias e o time concordaram que isso é ideal para melhorar a experiência do cliente ([00:38:18](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.77meyvgfz71q)) ([00:40:29](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.mnsr1bbcenex)).
  - **Geração de Intenções no Orquestrador**: Vinicius Rodrigues e o time discutiram a implementação técnica para gerar "intenções" de coleta de documentos mais granulares (ex: aceitando especificamente documentos de renda variável). Isso evitará que o componente front-end precise conhecer as regras de negócio dos motivos de rejeição, delegando essa inteligência ao back-end durante a criação da intenção ([00:43:33](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.x440m5disql5)).
  - **Arquitetura do Fluxo de Refluxo**: Guilherme Malinski e Renato Filippelli ressaltaram a importância de o analista conseguir visualizar os documentos já enviados para evitar retrabalho, mantendo a flexibilidade de solicitar apenas o complemento necessário. A equipe reforçou que a lógica deve ser construída para suportar conjuntos de documentos ([00:50:39](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.ogw2xjw1the2)).
  - **Papel dos Orquestradores**: A equipe finalizou o alinhamento sobre as responsabilidades dos orquestradores. Ficou definido que o orquestrador de back-end (Auto Load) cuida da lógica e da criação da intenção com base no motivo do refluxo, enquanto o orquestrador front-end (widget) consome essa intenção para renderizar a interface apropriada, sem precisar conter regras complexas de negócio ([00:53:23](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.qmfq0ttm2rz)).
  - **Propagação do ID de análise para novos steps**: Gustavo Bertolino, Renato Filippelli e Vinicius Rodrigues discutiram a necessidade de manter o "ID da análise" original ao criar novos steps (por exemplo, para edição de renda), já que o orquestrador perde esse contexto durante o fluxo ([00:58:32](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.vm229qtdvo1)). Vinicius Rodrigues esclareceu que, ao reagir ao evento de criação de um step, o ID original é perdido, o que causaria dificuldades de busca se não for propagado ([00:59:25](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.px2hcd3a9x64)). Renato Filippelli sugeriu que o orquestrador propague esse ID no momento da criação do step como "pending" ([01:00:26](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.8cetrri40y3m)). O consenso alcançado foi que o ID da análise deve ser propagado para todos os steps derivados do retrabalho, garantindo que o backend saiba exatamente onde buscar as informações necessárias para processar as solicitações do cliente ([01:01:21](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.7xdebkx9pmny)).
  - **Escalabilidade e responsabilidades do time de Trust**: Vinicius Rodrigues questionou se o time de Trust deveria ser responsável por conhecer e processar todos os motivos de rejeição. Foi discutido que delegar essa regra de negócio para o time de Trust poderia aumentar exponencialmente a complexidade devido às combinações de produtos e motivos ([01:02:21](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.3cnu45saod88)). Gustavo Bertolino e Luiz Morais concordaram que a abordagem mais escalável e agnóstica é manter a lógica fora do domínio de Trust, permitindo que cada produto conheça e delegue suas ações conforme necessário ([01:03:25](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.vu43lyc67p3h)).
  - **Estrutura de squads e alinhamento**: Ronaldo Dias abordou a estrutura de trabalho, recomendando que os times (Orchestrator e Trust) voltem a operar de forma separada após a entrega atual, em vez de manterem-se como um único grande squad. A justificativa é evitar os desafios de comunicação e a ineficiência inerentes a equipes excessivamente grandes, mantendo apenas o alinhamento necessário devido às dependências mútuas ([01:05:15](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.uamy3tgrtqt)).
  - **Estratégia de migração do widget de biometria**: Luiz Morais apresentou a necessidade de migrar o widget de biometria para o novo ambiente, buscando evitar a manutenção do repositório legado ([01:06:37](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.247j9p2vdoyw)) ([01:08:59](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.ru7ia8t3n4wm)). Mateus Alcova propôs uma solução temporária, denominada "caminho laranja", onde o shell legado faria referência ao novo widget para gerar o link, sem a necessidade de migrar toda a geração de links imediatamente ([01:08:59](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.ru7ia8t3n4wm)) ([01:11:29](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.1aujesjc1eet)). O objetivo principal desta abordagem é evitar retrabalho enquanto outras demandas pendentes são finalizadas ([01:11:29](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.1aujesjc1eet)) ([01:13:53](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.kcr7ayl26aiy)).
  - **Decisão sobre a migração do widget**: Após debater os riscos e a complexidade de manter múltiplos repositórios e lidar com diferenças de contratos e autenticação, o grupo decidiu postergar uma decisão definitiva. Luiz Morais, com o apoio de Mateus Alcova e Gustavo Akira Uekita, concordou em não seguir com o "caminho laranja" imediatamente para evitar retrabalho, optando por reavaliar a situação em uma ou duas semanas, após a conclusão dos testes de documentoscopia e biometria ([01:13:53](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.kcr7ayl26aiy)) ([01:17:23](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.jckiibucyi29)).
  - **Avaliação de rollout gradual e testes A/B**: Luiz Morais sugeriu a implementação de flags para um rollout gradual (ex: 10%) do novo widget de biometria para mitigar riscos de bugs ([01:19:51](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.k0ecu1z4k1a8)). No entanto, após uma análise técnica de Ronaldo Dias e Renato Filippelli, constatou-se que o volume atual de leads é baixo (aproximadamente 600 a 700 leads com a remoção de filtros de novas contas) e que o custo de implementação de tais flags seria desproporcional ao benefício ([01:26:08](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.eq0azlwns8ux)). A decisão final foi seguir com uma substituição direta, monitorando a taxa de conversão, e recorrer a medidas adicionais apenas se houver impacto negativo ([01:27:15](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.ndhx2o1pvc49)).
  - **Status da comunicação com AutoVis**: Ronaldo Dias consultou sobre o retorno do AutoVis em relação a pendências anteriores. Thiago Kido informou que a última interação foi um e-mail. Ronaldo Dias definiu que, como o prazo de resposta (final do dia) expirou, ele realizará uma nova cobrança aos responsáveis ([01:28:27](https://docs.google.com/document/d/1ICV0d4FypgZrBHbWiTja0r4RipMwVPxo2RHq4XzRq0E/edit?ouid=108913238464406425154#heading=h.dlthux44p2l)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Ot-nj9WGT-FesQAYplqbDxIVOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 6, 2026

## **\[Orchestration\] Refinamento Técnico - Transcrição**

### **00:00:00**

  

**Tatiana Nogueira:** da gente subir hoje os novos componentes, né? E aí teve aquele problema que a gente identificou na sexta da política de isenção que precisa de um ajuste. E aí eles eh tão 100% focados nisso, mas não vai ficar pronto hoje. Então assim, eh a gente não vai conseguir subir hoje os componentes de vistoria, renda e residência. Eh, tô esperando a data dele, não sei se vai ser quarta, porque daí eles sobem primeiro em shadow mode e aí depois a gente sobe em produção, tá? Então acho que dos componentes é isso, não tem, acho que do nosso lado tá pronto, não tem muito o que fazer, né?

**Gustavo Bertolino:** O que que seria subir em shadow mode? Que que que que envolve eh essa

**Tatiana Nogueira:** É a política mesmo para política da decisão se vai para um maestro ou se vai paraa outra.

**Gustavo Bertolino:** parte?

**Tatiana Nogueira:** Acho se isenta,

**Gustavo Bertolino:** Hum.

**Tatiana Nogueira:** né? Se isenta e vai para um caminho e se isenta e vai pro outro caminho, né? Esterantiginal. Eh, não sei na prática o que que o Fernando tá estruturando lá. Tá, você perguntou isso porque na sua cabeça não precisaria de shadow mod, Gustavo ou não?

  
  

### **00:01:09**

  

**Gustavo Bertolino:** É, na verdade, tipo, uma vez que a gente habilitar aqui, passaria aí, eh, passaria a ter tarefas criadas ali no backoffice, né? Esse é o principal efeito em termos ali de esteira. Agora, shadow mode,

**Tatiana Nogueira:** Uhum.

**Gustavo Bertolino:** eh, a gente não colocou nada aqui em termos de ver algum resultado prévio para então habilitar alguma

**Tatiana Nogueira:** Ah, masum. Eu acho que precisa.

**Gustavo Bertolino:** coisa.

**Vinicius Rodrigues:** Eh,

**Tatiana Nogueira:** Ah, é só do lado deles mesmo.

**Vinicius Rodrigues:** eh, a alteração que tem que ser feita é dentro do criel paraa política de contrato. Daí o que eles vão fazer é primeiro diferenciar se essa política é da interiga ou da da nova, né? Porque a gente usa a mesma. E quando for da nova eles vão colocar regras adicionais que vão olhar se elite for isento de renda, residência ou vistoria. E caso não foi, ele ainda vai tentar aprovar o lead se caso ele tenha sido aprovado pelo backofice, então é uma coisa ou outra. Então essa essa regra adicional só vai ser aplicada se o lead da esteira da da nova esteira, né? Esteira antiga permanece com as com as mesmas regras.

  
  

### **00:02:11**

  

**Vinicius Rodrigues:** Daí, Tati, eh o do nosso lado tem a parte de parametrizar a política com os novos parâmetros, né? Dizendo se ele foi aprovado manualmente em cada uma das análises. Isso a gente já fez, tá? P já tá, já tá aberto, então eles já teriam insumos ali para poder trabalhar.

**Tatiana Nogueira:** Ah, tá bom. Você já avisou o Fernando?

**Vinicius Rodrigues:** Vou posso posso posso passar até até na trad

**Tatiana Nogueira:** Porque acho que ele avisar ele é uma boa porque ele me perguntou aí

**Vinicius Rodrigues:** ali?

**Tatiana Nogueira:** eu e o Ronaldo falamos que vocês já estavam endereçando, mas que não sabia se ficava pronto hoje. Mas maravilha, tá? Eh, aí das da próxima prioridade seria a parte do refluxo, né? Hub refluxo. Não sei se tem algo para refinar tecnicamente.

**Gustavo Bertolino:** É, eu tô eu pretendo fazer o cadastro lá dos motivos já no no que a gente tem de estrutura lá da Lap. E aí eu tenho uma uma dúvida sobre um step que ainda a gente não vai ser para agora, mas de um step de crédito ali que em breve vai ser vai ser cadastrado também, né? Fala

**Vinicius Rodrigues:** E e aí dando continuidade nessa estrutura inicial que tu fez ali,

  
  

### **00:03:19**

  

**Gustavo Bertolino:** aí.

**Vinicius Rodrigues:** G do resolution type e tudo mais, a gente já tem tesques no board que o Marcelin repinou para que a gente alimente ali o

**Gustavo Bertolino:** É.

**Vinicius Rodrigues:** evento de step created, né, para passar o ID da análise. E esse a ideálise deve ser e essa análise deve ser recuperada lá pelo orquestrador para entender qual que é o resolution type, né? Se é descart, se é interno ou se é de cliente. Para daí então a gente ter capacidade de alterar o workflow para lidar com o refluxo. Então a parte estrutural do workflow já recebeu esse sinal, já tem tesques ali que contemplam isso de ponta a ponta. E daí o próximo passo é modelar o workflow para trabalhar com refluxo, né? que aí acho que vai uma segunda, uma nova spike para entender como é que is vai ser feito.

**Tatiana Nogueira:** Boa. Ô Ronaldo, só para trazer para pra pauta também, a gente tá, eu perguntei aqui qual que seria o tema do refinamento de hoje e aí a gente falou: "Putz, não sei". Eh, daí eu trouxe da questão do eh do dos novos componentes ali de vistoria, renda e residência, que a gente tá com dependência da da política do ajuste, que o Fernando já tá priorizando.

  
  

### **00:04:40**

  

**Tatiana Nogueira:** E aí o time deu visibilidade aqui que do nosso lado já foi feito,

**Ronaldo Dias:** Ла.

**Tatiana Nogueira:** vai compartilhar com ele. Eh, então a previsão a gente subir, Fernando, terminando, mas eu imagino que quarta, né? É que daí eles questionaram a questão do shadow mode. Dep, não, entendo que é só do lado de política mesmo ali o teste em shadow mode, certo?

**Ronaldo Dias:** Sim,

**Tatiana Nogueira:** Tá bom.

**Ronaldo Dias:** não teria nenhum efeito pra gente. Na verdade,

**Tatiana Nogueira:** Perfeito.

**Ronaldo Dias:** se a gente quiser mandar antes até os parâmetros para produção,

**Tatiana Nogueira:** Já mandou,

**Ronaldo Dias:** é que não vai ter ninguém passando no com eles true.

**Tatiana Nogueira:** né?

**Ronaldo Dias:** Na verdade, acho que ninguém vai est enviando efetivamente, mas não quebra nada na política mandar parâmetro mais,

**Tatiana Nogueira:** Mas acho que já tá mandando,

**Ronaldo Dias:** tá?

**Tatiana Nogueira:** né, V? pelo que eu entendi.

**Vinicius Rodrigues:** É, depois que a gente aprovar o PR ali já dá para habilitar em produção.

**Tatiana Nogueira:** Ah, tá bom,

**Vinicius Rodrigues:** Realmente não tem impacto algum.

**Tatiana Nogueira:** boa.

**Vinicius Rodrigues:** M.

**Tatiana Nogueira:** Eh,

**Ronaldo Dias:** О.

**Tatiana Nogueira:** e aí o outro tema que eu tava falando era da parte de hub refluxos, que daí o Gustavo tem uma dúvida.

  
  

### **00:05:31**

  

**Gustavo Bertolino:** É, eu pegando aqui os steps, né, e os motivos, eu vi que tem um do tipo aqui para crédito, que é, deixa eu pegar aqui, Caramba, é, eu vi um que, eh, eu vi eu vi que tem alguns que tem o que tem aqui o tipo de motivo reanálise de crédito. Qual que é a diferença do reanálise para um refluxo interno? É, é quando eu quero rodar a política de crédito de novo.

**Tatiana Nogueira:** Qual que é? Desculpa.

**Gustavo Bertolino:** Eh, então, eh, algumas algumas eh alguns tipos de motivo alguns tipos de motivo aqui,

**Tatiana Nogueira:** Ah, eu tava tentando achar

**Gustavo Bertolino:** ó, tá? como reanálise em crédito pro pro tipo de atividade aqui

**Renato Filippelli:** Eu

**Gustavo Bertolino:** de de crédito. Quando que isso vai acontecer? E se acontecer, qual que vai ser a diferença desse reanálise para uma para um refluxo interno? Porque refluxo interno, eu entendi que é quando volta paraa operação fazer algum tipo de de atuação.

**Renato Filippelli:** desconheço essa informação.

**Tatiana Nogueira:** É,

**Renato Filippelli:** Quem que colocou isso aí?

**Tatiana Nogueira:** mas é dentro de vistoria ter que voltar para crédito,

  
  

### **00:06:59**

  

**Gustavo Bertolino:** Sei não, eu não sei. Tipo,

**Tatiana Nogueira:** né?

**Gustavo Bertolino:** eu tô falando do só do só da tarefa de crédito em si. foi criada uma tarefa de de análise de crédito.

**Tatiana Nogueira:** Uhum.

**Gustavo Bertolino:** Aí vai ter esse tipo do motivo aqui. A pessoa vai lá e fez algum tipo de de

**Renato Filippelli:** análise de crédito,

**Gustavo Bertolino:** atuação

**Ronaldo Dias:** É,

**Tatiana Nogueira:** Reanálise.

**Ronaldo Dias:** é uma reanálise.

**Renato Filippelli:** Го\!

**Tatiana Nogueira:** Eh,

**Ronaldo Dias:** Eu acho que,

**Tatiana Nogueira:** eu

**Ronaldo Dias:** gente,

**Tatiana Nogueira:** entendo.

**Ronaldo Dias:** acho que tem cara isso aí ter basicamente uma forma que deram para descrever que precisa voltar para análise de crédito,

**Tatiana Nogueira:** É isso.

**Gustavo Bertolino:** aqui,

**Ronaldo Dias:** mas é um refluxo interno.

**Gustavo Bertolino:** ó.

**Ronaldo Dias:** Me parece que é isso,

**Tatiana Nogueira:** É

**Ronaldo Dias:** é um refluxo interno e aí o o orquestrador tem que jogar para uma análise de

**Tatiana Nogueira:** isso.

**Gustavo Bertolino:** Tá, mas tá bom. Mas aí,

**Ronaldo Dias:** crédito.

**Gustavo Bertolino:** qual que é a diferença do refluxo interno para uma reanálise em

**Ronaldo Dias:** É que acho que não deveria ter esse reanálise em crédito.

  
  

### **00:07:38**

  

**Gustavo Bertolino:** crédito?

**Tatiana Nogueira:** É, não,

**Ronaldo Dias:** deveria ser tudo um refluxo interno,

**Tatiana Nogueira:** a gente pode validar,

**Ronaldo Dias:** só que esse caso em específico ele vai jogar para um,

**Tatiana Nogueira:** vai ter que analisar crédito.

**Ronaldo Dias:** vai ter que analisar crédito, tá?

**Tatiana Nogueira:** É,

**Ronaldo Dias:** Acho que é só

**Tatiana Nogueira:** eu acho que ele só quis deixar específico isso porque bate no motor de

**Ronaldo Dias:** isso.

**Gustavo Bertolino:** É, então acho que é bom atualizar essa visão aqui, porque senão fica confuso,

**Tatiana Nogueira:** novo.

**Gustavo Bertolino:** porque a hora que eu fui fazer o depara pro back end, a gente não tem uma tipo uma granularidade dessa. a gente tem o o rec o refluxo interno que aí vai gerar lá um

**Tatiana Nogueira:** Eu vou perguntar paraa Erica,

**Gustavo Bertolino:** um tipo vai gerar um type e um

**Tatiana Nogueira:** ela deve saber.

**Gustavo Bertolino:** resolution type específico, mas aí se tiver esse reanálise aqui,

**Renato Filippelli:** Mas que que é esse grupo crédito?

**Gustavo Bertolino:** aí fica não tem para agora

**Renato Filippelli:** A gente não tem isso mapeado, né?

**Gustavo Bertolino:** para essa para entrar e nessa V1, na evolução pelo pelo menos aqui da V1, né? Mas tá aqui contemplado já, ó.

  
  

### **00:08:34**

  

**Renato Filippelli:** É, mas eu deixaria isso como uma dúvida,

**Gustavo Bertolino:** atividade.

**Renato Filippelli:** mas a gente não precisa se focar nisso para tocar o que a gente tem de refluxo mampeado já,

**Gustavo Bertolino:** É, não é o foco.

**Renato Filippelli:** né?

**Gustavo Bertolino:** Eu já tô meio que só antecipando problemas aqui para pra gente já ter um

**Renato Filippelli:** Mas olha tocar o que a gente tem,

**Gustavo Bertolino:** entendimento correto.

**Renato Filippelli:** então só os atividades que a gente tem, sabe?

**Gustavo Bertolino:** É, os que a gente tem já tá mapeado aqui, não tem não tem nenhuma dúvida.

**Tatiana Nogueira:** Tá,

**Gustavo Bertolino:** É mais para para esses próximos aqui

**Tatiana Nogueira:** perguntei aqui. Uhum. Tá bom.

**Gustavo Bertolino:** mesmo.

**Tatiana Nogueira:** Perguntei aqui e aí eu já tava com tudo de revisar esse comum todo, tá pessoal? Porque acabei não conseguindo entrar e deixei mais com a Érica.

**Gustavo Bertolino:** É.

**Tatiana Nogueira:** Mas eh se não for isso daí eu te falo, tá, Gustavo? Mas acho que a princípio eu tendo a concordar aqui com o Ronaldo que seria um refluto interne, mas que deveria passar por uma reanálise. Então, tipo, ah, vi que mudou o valor da garantia, vi que a renda validou incorreta, é uma renda diferente, né?

  
  

### **00:09:32**

  

**Gustavo Bertolino:** Tá aí uma um outro ponto é mais de alinhamento aqui. Então, pras eh três categorias principais que vão entrar agora nesse nessa lista de motivos vai ser o de renda, residência e vistoria. E aí os dois de renda, eles vão ser ambos categorizados como com esse com esse com essa categoria aqui que tá de backs. Não sei se vocês têm algum eh porque a tarefa em si vai ser criada com esse nome

**Tatiana Nogueira:** do refluxo interno. Não.

**Gustavo Bertolino:** lá. Então o motivo ele tá no campo categoria, eu tô colocando o mesmo o mesmo o mesmo nome de step que criou a tarefa. E aí pro type eu tô colocando quando tem refluxo cliente, que é o único refluxo que tem ali eh mapeado por enquanto. Tô colocando para esse campo aqui lá do do motivo como rework e o resolution type como customer. E pro casos de recusa, eu tô colocando o type rejected e o resolution type discarted. Então, no na estrutura de motivos ali de análisis reason, ele vai ficar dessa maneira lá, tá? E aí o comentário que vai ser colocado lá vai ficar em external external description. Deixa eu ver aqui. É isso aí que é o campo que vai autopreencher ali por cada motivo escolhido, ele vai preencher ali o campo de de notas.

  
  

### **00:11:03**

  

**Ronaldo Dias:** Eu acho que o impacto aqui se funciona pra gente na implementação, que eu acho que não não parece tô vendo o problema do ponto de vista de dados, sei lá, o o Zé tentando analisar depois, eu acho que ele tem put suficiente para conseguir diferenciar. Não me parece um problema, tá? que ele consegue olhar pelo pelo type resolution type. É uma combinação de coisas para ele conseguir chegar, mas ele chega no

**Gustavo Bertolino:** É isso aqui realmente o do ponto de vista de categoria Ele ele não tem distinção.

**Ronaldo Dias:** resultado.

**Gustavo Bertolino:** Aí pelo pelo type, pelo resolution type, ele vai

**Ronaldo Dias:** Acho que quanto isso aí é tranquilo.

**Gustavo Bertolino:** Да.

**Vinicius Rodrigues:** Deixa eu ver um ponto aqui. Do lado do orquestrador era esperado que a gente só ia olhar pro resolution type caso a stat backofs ali fosse tivesse com status rejected, né? Que ali, se eu não me engano, é o type, né? Go. Então agora não é só mais o não é só mais rejected, né? Rework também entra nesse nessa questão de buscar o resolution type para entender o que fazer.

**Gustavo Bertolino:** É porque aqui ele que vai diferenciar, né, se é um refluxo ou se é uma rejeição de fato para descarte ou

**Vinicius Rodrigues:** Mas o customer, o resolution type também não, não tem esse mesmo papel.

  
  

### **00:12:21**

  

**Gustavo Bertolino:** tem, porque aí se for descarte aí você já consegue ver por ele, né, se é um descarte de

**Vinicius Rodrigues:** Então tá,

**Gustavo Bertolino:** fato.

**Vinicius Rodrigues:** mas então só resolution type já não responde essa pergunta

**Renato Filippelli:** Não entendi não. É o type.

**Vinicius Rodrigues:** não.

**Renato Filippelli:** O type vai ser uma tarefa que vai ser aberta para alguém ou ele vai ser uma rejeição,

**Gustavo Bertolino:** Ja.

**Renato Filippelli:** um descarte da proposta.

**Vinicius Rodrigues:** Hum. É porque aqui no p no mapeamento prévio, a ideia era olhar que foi rejeitado e olhar pro resolution type para daí entender o que fazer com aquele leite, sabe? Se teria refluxo ou não.

**Gustavo Bertolino:** Uhum. Ah, então os dois seriam rejected aqui, no

**Vinicius Rodrigues:** Então o previsto era isso, né? Mas agora você deu,

**Gustavo Bertolino:** caso.

**Vinicius Rodrigues:** colocou essa diferenciação,

**Renato Filippelli:** Não, já tava alinhado com o Marcelinho. Isso, Vini.

**Vinicius Rodrigues:** o rework.

**Renato Filippelli:** Ah,

**Vinicius Rodrigues:** Hum. Tá.

**Renato Filippelli:** pode ter algum alguma coisa desatualizada,

**Vinicius Rodrigues:** Sim, sim.

**Renato Filippelli:** talvez.

**Vinicius Rodrigues:** Mas independente do que do que tá aqui, mas eh olhando agora pro pro rework, ele ele é mesmo necessário com resolution type, porque resolution type não é para responder essa pergunta caso um step seja rejeitada.

  
  

### **00:13:29**

  

**Vinicius Rodrigues:** Pô, rejeitei essa análise. Agora ela eu tenho um resolution que vai dar aqui três alternativas do que do que pode ser feito. Ele tem o discarted, tem o o custom e tem o internal. ele meio que já responde essa pergunta pro orquestrador, né, do que do que deve ser feita. O rework não tem qualquer serventia nesse nesse momento.

**Renato Filippelli:** que eh eu acho que tem que ser os dois,

**Vinicius Rodrigues:** Так.

**Renato Filippelli:** tá? Nesse primeiro momento a gente pode ter uma derivação para usuário final, mas o rework ele vai ser em algum momento interno. Então acho que estruturalmente a gente tem que prever quando chegar um um step desse, a gente pegar esses dois campos lá do do

**Gustavo Bertolino:** É,

**Renato Filippelli:** Rason.

**Gustavo Bertolino:** é que pro rework eu só tenho a possibilidade de de ter o resolution como internal ou como customer, né? Não faz sentido ter um rework e depois um discarted aqui.

**Renato Filippelli:** Não vai existir, mas vai existir um rework customer e um rework interno e um descarte

**Gustavo Bertolino:** Isso. Isso sim.

**Vinicius Rodrigues:** E para

**Renato Filippelli:** e um e um descart reject,

**Gustavo Bertolino:** Mas é,

**Renato Filippelli:** mas o re pode ser mais de um.

  
  

### **00:14:33**

  

**Gustavo Bertolino:** mas essa essa essa amarração só vai tá no cadastro porque assim,

**Renato Filippelli:** Isso é isso.

**Gustavo Bertolino:** eu não tenho nenhuma lógica ali dentro do da low application.

**Renato Filippelli:** É quem quem vai ter a lógica é o

**Gustavo Bertolino:** É, por isso que é importante a gente definir certinho isso aqui,

**Renato Filippelli:** orquestrador.

**Gustavo Bertolino:** esse mapeamento aqui, ó, porque,

**Vinicius Rodrigues:** Bom,

**Gustavo Bertolino:** por exemplo, para todo rejected, ele não tem, só tem esse, só tem esse resolution type aqui.

**Renato Filippelli:** É, é,

**Gustavo Bertolino:** Aí eu

**Renato Filippelli:** ele vai descartar a proposta, por exemplo, no rejected, mas um rework,

**Gustavo Bertolino:** Uhum.

**Renato Filippelli:** ele pode abrir alguma coisa para um pro usuário preencher de novo ou para um usuário interno.

**Gustavo Bertolino:** Uhum.

**Renato Filippelli:** Então,

**Gustavo Bertolino:** Uhum.

**Renato Filippelli:** aí o orquestrador vai precisar diferenciar essas atividades,

**Gustavo Bertolino:** É. E aí, Vin? Tipo,

**Renato Filippelli:** sabe?

**Gustavo Bertolino:** isso aqui tudo é no análisis reason,

**Vinicius Rodrigues:** Sì.

**Gustavo Bertolino:** vai ter o análisis ainda com o rejected lá marcado no campo no no campo context result, tá?

**Vinicius Rodrigues:** Sim,

  
  

### **00:15:21**

  

**Gustavo Bertolino:** Então a gente tem uma granularidade boa aqui pro orquestrador saber o que que é uma recusa que só gerou um rework,

**Vinicius Rodrigues:** sim.

**Gustavo Bertolino:** por exemplo, de uma recusa que de fato gerou um um um descarte,

**Vinicius Rodrigues:** Sim.

**Gustavo Bertolino:** sabe?

**Vinicius Rodrigues:** Não acho que acho que eu entendi o ponto. Do ponto de vista prático. Não vai não não assim não agreguem nada, né? Porque veja bem, você não tem combinações ali de rework com os três estados ou reject com com os três estados. Eh, para rework você só tem custom interno e para rejected a gente só teria discarted.

**Renato Filippelli:** Por enquanto

**Vinicius Rodrigues:** Então, a gente tá planejando um outro fluxo que combina esses dois.

**Renato Filippelli:** pode ter um agente aí.

**Vinicius Rodrigues:** E como é que seria isso?

**Renato Filippelli:** Aí a gente vai ver quando chegar a hora.

**Vinicius Rodrigues:** Não. Sim,

**Renato Filippelli:** Mas o o cadastro tá preparado.

**Vinicius Rodrigues:** mas como é que seria essa combinação? Certo? Mas beleza. Então eu já altero aqui os detalhes para contemplar esse rework, mas do ponto de vista prático aqui não muda nada não, tá? É só um um novo um novo um novo status mapeado ali.

  
  

### **00:16:24**

  

**Gustavo Bertolino:** Boa. Bom, beleza, pessoal. Do ponto de vista técnico, eu vou eu vou seguir o cadastro dessa maneira aqui, tá? Aí qualquer coisa que qualquer coisa que a gente precisar de alteração, tem os tem um método ali também de atualização, mas aí eu já sigo na eh com essa com essa estrutura aqui para para fazer os cadastros lá do que a gente precisa para agora.

**Vinicius Rodrigues:** Alguma pergunta? O cadastro a gente vai fazer via point mesmo manualmente.

**Gustavo Bertolino:** Olha, eu pensei em fazer tipo rodar um bet ali para aquele post que já tem disponível,

**Vinicius Rodrigues:** Sì.

**Gustavo Bertolino:** né? Aí não sei se futuramente a gente vai evoluir para algum algum tipo de interface ali pro pros TLS ou coisa do tipo, mas por hora acho que a gente pode recebendo o pedido ali de fazer um post, eu vou fazer esse primeiro post em Bet, né, para cadastrar os motivos já alinhados, mas é conforme a gente for for tendo necessidade, a gente pode fazer via post mesmo.

**Vinicius Rodrigues:** Tá. Aí você tem que fazer para stagem e para prod,

**Gustavo Bertolino:** Não é,

**Vinicius Rodrigues:** né?

**Gustavo Bertolino:** não contemplei nenhuma nenhum tipo de de interface para pra operação por

  
  

### **00:17:32**

  

**Vinicius Rodrigues:** Sim.

**Gustavo Bertolino:** enquanto.

**Vinicius Rodrigues:** É porque na esteira antiga a gente faz esses cadastros que nós mesmos fazíamos geralmente era pro migration, né?

**Gustavo Bertolino:** Ah, não, mas aí, tipo,

**Vinicius Rodrigues:** Você

**Gustavo Bertolino:** acho que é melhor eu usar o o end point mesmo de cadastro, né, que ele já é feito para

**Vinicius Rodrigues:** é porque quando a gente rodava imigration,

**Gustavo Bertolino:** isso.

**Vinicius Rodrigues:** a gente tinha o controle, o versionamento ali do que foi feito, né? Eh, mas

**Gustavo Bertolino:** É, tipo,

**Vinicius Rodrigues:** beleza.

**Gustavo Bertolino:** entendi seu ponto é que a gente a gente eh

**Renato Filippelli:** É melhor fazer migration mais estrutura de dados. Eu não, a ideia não não é ter dado assim estrutura das tabelas,

**Gustavo Bertolino:** mas e a

**Vinicius Rodrigues:** Eh,

**Renato Filippelli:** né? A parametrização de dados geralmente acontece por outros

**Gustavo Bertolino:** gente é,

**Vinicius Rodrigues:** não.

**Gustavo Bertolino:** acho que me

**Vinicius Rodrigues:** Sim,

**Renato Filippelli:** canais.

**Vinicius Rodrigues:** acho que acho que na na estra antiga era super útil ter isso por causa justamente pra gente ter o controle ali,

**Gustavo Bertolino:** chamou,

**Vinicius Rodrigues:** né? Mas aqui tá tranquilo.

**Gustavo Bertolino:** a gente tem um audit, então dá para ver as dá para auditar ali,

  
  

### **00:18:20**

  

**Vinicius Rodrigues:** Eh, perfeito. É.

**Gustavo Bertolino:** entendeu? As mudanças.

**Vinicius Rodrigues:** Perfeito. Ч.

**Renato Filippelli:** Só fiquei com uma dúvida,

**Gustavo Bertolino:** О.

**Renato Filippelli:** eh, Na verdade, a gente com fallar trazer para discussão a atualização das informações de renda, né? Então acho que tem que fazer esse ajuste também nos backoffices, certo? de renda e compromete de endereço. Além desse que o Gu falou, né, de preparar o cadastro, o orquestrador preparar as tarefas, a gente tem que possibilitar o analista informar as informaçõ eh confirmar as informações que ele coletou ali do do piló de documentos. E aí eu me recordo que a gente ficou de falar com a Érica de ser uma aba e não tá no modal de approval rejected. Aí eu não sei como que como a gente andou nessa

**Guilherme Malinski:** É,

**Renato Filippelli:** parte.

**Guilherme Malinski:** aí até para acho que dar o detalhe, acho que não faz sentido ficar dentro de uma tarefa trocar a informação do cliente enquanto o contrato ainda não foi gerado, né? Porque ele pode trocar o endereço, pode trocar a renda ali no momento que ele tiver fazendo análise do crio ali também, né, para preencher algum endereço que ele achou de um de algum outro retorno.

  
  

### **00:19:40**

  

**Guilherme Malinski:** E se associar isso à tarefa, ele não vai conseguir editar mais, né, depois em outro lugar. Então, já era o certo nascer numa aba separada para ele poder trocar o endereço sempre lá, enquanto o contrato não foi gerado.

**Renato Filippelli:** Não entendi. Gui, é uma aba que eu digo é nessa aí que tá sendo mostrada.

**Guilherme Malinski:** Isso. Mas não não é do comprovante de renda em específico e nem do de residência,

**Renato Filippelli:** Cada um tem que ter sua visão para atualizar os dados.

**Guilherme Malinski:** entendeu?

**Renato Filippelli:** É daí dentro, não é fora,

**Guilherme Malinski:** Ah, eu não sei se eu concordo, mas daí eu posso ver com a Érica lá que ela tinha a mesma visão,

**Renato Filippelli:** não.

**Guilherme Malinski:** tá? Tinha que ser uma coisa mais geral ali do lead do do da vida do lead enquanto o contrato não foi gerado, tá? Não, não, só da tarefa.

**Renato Filippelli:** São duas coisas,

**Tatiana Nogueira:** É essa parte,

**Renato Filippelli:** né?

**Guilherme Malinski:** Não sei. Sì.

**Tatiana Nogueira:** é o que eu ia falar que essa parte de edição de dados é uma uma iniciativa que a gente vai priorizar também, mas não agora.

  
  

### **00:20:34**

  

**Tatiana Nogueira:** Então a princípio, não tenho a possibilidade de edição de dados. Terminando refluxos, aí provavelmente vai ser a próxima que a gente vai priorizar. E aí a gente não evoluiu ainda no descover para definir onde que edita dados, quais podem editar. Só ainda eu tô

**Renato Filippelli:** Então, Então, mas para s de fall de refluxo,

**Tatiana Nogueira:** puxando.

**Renato Filippelli:** desculpa, se o cliente preencheu o endereço ABC e o compromente é ZW, o analista vai precisar alterar isso na proposta do cliente.

**Tatiana Nogueira:** Isso daí ele não vai ter, não vai ter a feature para poder editar. Aí vai descartar, vai negar, vai recusar e vai cair no fall.

**Ronaldo Dias:** A gente não tá pronto ainda para ter esse refluxo. A gente só vai ter ele quando tiver edição de endereço, né? Acho que esse é o

**Renato Filippelli:** Hum. Hum.

**Ronaldo Dias:** ponto.

**Renato Filippelli:** Então o refluxo não faz sentido enquanto a gente não tiver

**Ronaldo Dias:** Para esse cenário que você falou,

**Tatiana Nogueira:** Depende do refluxo, né? Yeah.

**Ronaldo Dias:** depende do refluxo. Um refluxo onde onde,

**Renato Filippelli:** edição.

**Ronaldo Dias:** por exemplo, o documento tá completamente legível ou ele mandou um comprovante de residência que a gente não aceita, sei lá, ao invés de mandar uma conta de consumo, ele mandou um, sei lá, boleto da faculdade.

  
  

### **00:21:51**

  

**Ronaldo Dias:** A gente eventualmente não aceita.

**Renato Filippelli:** Mhm.

**Ronaldo Dias:** Não sei, tá? pode ser que a gente não aceite, eh, a gente pode pedir para ele reenviar. Então, nesse caso, é um refluxo do cliente

**Renato Filippelli:** Tá? E um exemplo de renda, a gente também não vai

**Ronaldo Dias:** mês. Eh,

**Renato Filippelli:** alterar.

**Ronaldo Dias:** renda aí abre um outro ponto. Era até um lado que eu ia comentar. Acho que até legal que o pessoal de Trust tá aqui, porque eu acho que a gente tá lançando uma versão inicial do Decisões assistidas de renda, mas que eu acho que a gente carece de uma evolução que a gente deveria priorizar o quanto antes, porque é aquela questão da renda mínima que a pessoa precisa paraa operação, né? a gente combinou de aprovar se a renda bater com a renda informada, mas às vezes a renda pode ser um pouco menor que a renda informada, mas ainda assim ser o suficiente para manter a operação de pé. Esse é um cenário que hoje a operação corrige a renda da pessoa e a prova, né? E acho que esse é um cenário que pode falar mais a respeito

**Guilherme Malinski:** Boa.

**Ronaldo Dias:** aí.

**Guilherme Malinski:** eh, eu só acho que o renda mínima ele é uma operação que ele tá faltando até ali no cálculo do crédito, tá?

  
  

### **00:23:04**

  

**Guilherme Malinski:** Aí eu não sei se é trust aqui o renda confirmada, que é a renda que ele vai precisar, a partir do que ele extraiu lá dos comprovantes, o analista precisa informar somando todos esses comprovantes, qual foi a renda confirmada. E esse sim, esse daí já tem até o protótipo. A gente só não entregou nessa versão porque a gente despriorizou lá, pelo que eu entendi, por conta do momento, né? Mas esse da renda confirmada é trust que puxa dentro do componente ali para poder informar a renda confirmada. Eu cheguei até a fazer o refinim com os meninos ali na no dia, mas esse renda mínima, acho que daí não é trusth, mas tem que pensar em como que vai obter esse cálculo de renda mínima, tá? Que hoje, pelo que o Renan validou, ele vem lá de lá de uma aplicação do core essa esse cálculo lá. Então não tá em price, não tá em lugar nenhum.

**Ronaldo Dias:** É, eu acho que é eh acho que temos um desafio, acho que até bom pra gente combina o jogo, mas eh Renato, acho que até te trazendo, então esse é um cenário, tá? Eh, de renda tem vários refluxos possíveis. tem um refluxo do tipo, a pessoa mandou um olerite, eh, e a gente precisa de mais e aí ela precisa mandar mais, sei lá, ela ela mandou um, que ela recebeu uma um bônus, uma comissão que não é uma renda recorrente.

  
  

### **00:24:15**

  

**Ronaldo Dias:** A gente precisa de meses anteriores para entender qual que é a renda, a média de renda dessa pessoa. Aí a gente pode ter um refluxo pro cliente. da mesma forma que eh acho que no caso de renda tem esse cenário que a gente comentou que ele pode ser aprovado com uma renda um pouco menor, mas eu acho que aí não seria nenhum refluxo, ele ajustaria na própria tarefa, talvez. E pode ter um outro caso que eu não sei se pode acontecer aqui, tá? em home acontece, é da gente validar uma renda menor e a gente ajustar as condições desse cliente em crédito para um valor menor, tá? Pode ser que ele não consiga pegar todo o valor que ele tinha pedido, mas pode ser que ele consiga pegar um valor menor e aí a gente gera uma proposta com valor menor. Eu acho que esse cenário a gente não tá pronto para receber também, tá? a gente não tem como recalcular as operações ali fácil hoje, mas é um cenário relativamente comum em home, tá? Pessoal declarou que ganha 10, na prática a gente viu oito. Aí talvez com 10.000 de renda ela ela conseguiria pegar R$ 100.000. Com 8.000 de renda ela vai pegar, não sei, 80, sabe?

  
  

### **00:25:27**

  

**Ronaldo Dias:** Aí tem um ajuste de condição e mostra pro cliente para ver se ele topa.

**Renato Filippelli:** Bom, então na primeira fase que a gente tá entregando é sem fall, né? É sem refluxo que tá praticamente pronto. O que a gente tá puxando aqui é com refluxo,

**Ronaldo Dias:** Isso.

**Renato Filippelli:** mas sem edição de dados nenhum. Tanto sem edição de dados de endereço, sem edição de dados de renda confirmada e blá. Tem mais um componente que a gente tá entregando também, né?

**Ronaldo Dias:** Eu acho que para agora o que a gente vai conseguir colocar de refluxo é o que vai pro usuário para ele poder refazer a atividade que ele fez anteriormente. Na prática vão ser, acho que vão ser esses que a gente vai conseguir tratar,

**Tatiana Nogueira:** Isso aí.

**Ronaldo Dias:** sabe?

**Tatiana Nogueira:** Dá para pensar em pegar documentoscopia e biometria também.

**Ronaldo Dias:** É,

**Renato Filippelli:** Não, beleza. Mas ainda sem edição de dados,

**Ronaldo Dias:** sim, edição de dados. Acho que quando a gente tiver edição de dados,

**Renato Filippelli:** então é mais simples,

**Ronaldo Dias:** aí a gente vai ter que evoluir também os refluxos. Tá.

**Renato Filippelli:** tá? Beleza. Aí tá, você comentou de biometria.

  
  

### **00:26:33**

  

**Renato Filippelli:** Eh, eu me recordo que biometria, um analista não pode aprovar uma biometria se ele foi rejeitado, né? Qual que seria o cenário paraa biometria?

**Tatiana Nogueira:** Acho que ele pode reenviar o link, né?

**Ronaldo Dias:** Em caso de Grey Zone da biometria, acho que pessoal de TR pode comentar melhor ali, sei lá. A pessoa não tirou foto,

**Renato Filippelli:** Mas então ele ele não pode aprovar, né?

**Ronaldo Dias:** não é?

**Renato Filippelli:** Ele só pode pedir de novo.

**Ronaldo Dias:** Ele não pode aprovar,

**Guilherme Malinski:** É isso.

**Ronaldo Dias:** ele tem que pedir de novo.

**Renato Filippelli:** Oh.

**Guilherme Malinski:** É assim,

**Ronaldo Dias:** Isso.

**Guilherme Malinski:** ou ele faz e é aprovado, se ele já é reprovado de primeira é descart e ele tem o Gorzone. O Gone lá quando ele tenta uma primeira chamada da biometria, ele tem cinco tentativas. Se ele excedeu essas cinco tentativas, a gente pode reenviar um link para ele tentar mais cinco vezes. O que que é tentar cinco vezes? Encaixar o rosto na moldura, certo? eh alinhar lá longe, perto para ir sim ele liberando lá você de seguir ser confirmado. Uma vez que tentou essas duas vezes não deu certo, você é descartado, é negado lá como uma recusa.

  
  

### **00:27:40**

  

**Guilherme Malinski:** Tem duas, tem uma guerzone da biometria que já é certeza que a gente pode reenviar pro cliente fazer novamente. Então não precisaria do analista em formalização fazer nesse envio. E tem uma outra que o analista de formalização hoje ele consegue tomar uma decisão sim, tá? do Gorzone lá, se ele vai aprovar ou se vai reprovar, que é um um outro subtipo lá da Gzone, hoje ele é menor em volume, mas ele cai pro analista formalização tomar decisão lá. E aí eu tentei alinhar lá com o time de risco para isso não acontecer, né, para ou a gente pede um novo ou a gente recusa, porque senão é um trabalho manual que dá para automatizar também.

**Renato Filippelli:** Mas por que então teria o analista no meio de biometria? Não, se ele não vai tomar nenhuma

**Guilherme Malinski:** Hoje ele toma.

**Renato Filippelli:** ação?

**Guilherme Malinski:** Eu que eu tô alinhando é para ele não tomar mais. e acabar com esse fluxo. Mas hoje o time de risco entende que ainda é necessário nesse fluxo ali de Grayzone, né? Nesse segundo tipo de Gorzone,

**Renato Filippelli:** Então ele vai, ele pode passar por cima de uma política de

**Guilherme Malinski:** isso ele pode tomar uma decisão nesse Gzone aí se vai aprovar

  
  

### **00:28:38**

  

**Renato Filippelli:** biometria.

**Guilherme Malinski:** ou se vai reprovar a partir da face que extraímos da biometria. Aí o que eu não queria era isso, entendeu? Porque vai gerar uma tarefa no backoffice lá por um pro analista tomar uma decisão de um

**Renato Filippelli:** Fingi.

**Guilherme Malinski:** pequeno bem pequeno volume mesmo, sabe? Acho que no mês ali era uns oito casos desse em um cenário de autoecity que passavam, sei lá, 6.000 leads ali para contrato pago, né? Então é muito pequeno mesmo, tá? Eu tô alinhando ainda com eles lá para ver se tem alguma estratégia pra gente seguir assim ou se eles realmente precisam disso para tomar uma decisão depois. M.

**Renato Filippelli:** Beleza, beleza, entendido. Então, acho que um foco então da semana é o ser fluxo sem edição de

**Ronaldo Dias:** Isso.

**Renato Filippelli:** dados e talvez

**Ronaldo Dias:** Eu acho que eu olharia por essa ótica.

**Renato Filippelli:** trazer já de documentoscopia e biometria,

**Ronaldo Dias:** Eh,

**Renato Filippelli:** não é isso?

**Ronaldo Dias:** exato. e aí entender aí acho que o Gui tá aqui que vocês vão priorizar já agora a questão do da edição da renda até pra gente entender se precisa priorizar alguma coisa relacionado à renda mínima orquestração.

  
  

### **00:30:10**

  

**Guilherme Malinski:** Uma dúvida, eh, o da renda que você fala é eu salvar a renda confirmada na LAP e também lá em person. É isso,

**Ronaldo Dias:** É, a renda sempre fica em person,

**Guilherme Malinski:** né?

**Ronaldo Dias:** né? Mas tem que salvar em personar,

**Guilherme Malinski:** Tá. É, esse daí eu vou vou vou ter que sentar ali com o time de novo para ver,

**Ronaldo Dias:** tá?

**Guilherme Malinski:** mas a gente vai precisar priorizar sim, tá? para

**Ronaldo Dias:** É só para ver, pra gente casar os times também, porque assim, se a menos que a gente faça tudo por trust,

**Guilherme Malinski:** entregar.

**Ronaldo Dias:** tá? Mas se a gente for puxar alguma coisa em orquestração, acho que aí é bacana a gente casar um pouco o time das coisas para vocês não desenvolverem e a feature só trazer valor de fato eh quando tiver essa segunda entrega, só pro map não ficar descasado,

**Guilherme Malinski:** Tá. Eh,

**Ronaldo Dias:** tá?

**Guilherme Malinski:** eu tenho uma dúvida. O aquela lista de motivos hoje ela já tá pronta para ser consumida dos refluxos. Pelo que eu fiquei sabendo, ela tava pendente de alguma coisa, por isso que a gente não utilizou também.

  
  

### **00:31:13**

  

**Gustavo Bertolino:** É,

**Guilherme Malinski:** Então,

**Gustavo Bertolino:** eu vou fazer o cadastro dos motivos lá na na estrutura da Lap agora, ô Gui

**Renato Filippelli:** Se olem ligar todas as pontas aqui.

**Guilherme Malinski:** tá,

**Gustavo Bertolino:** M.

**Renato Filippelli:** Tem desenvolvimento ainda para ser

**Ronaldo Dias:** S

**Guilherme Malinski:** tá? Porque aí eu queria aqui, pelo menos dentro do time tentar fechar tudo que era de backoffice quando tudo tivesse pronto assim,

**Renato Filippelli:** feito.

**Guilherme Malinski:** sabe? Quando os motivos esverem prontos, a gente já pode puxar para incluir os motivos lá nos componentes de renda e residência, que é que é isso que tá faltando. E aí eu já peço também pro time já ajustar essa parte para salvar a renda lá no componente de renda, sabe? Aí pelo menos a primeira parte, tudo que tem backofice de trusth, a gente já finaliza. Aí ficaria só futuramente a outra entrega que seria pro consultor,

**Renato Filippelli:** Ah.

**Guilherme Malinski:** né?

**Renato Filippelli:** Cara, desculpa, eu fiquei na dúvida de novo. A gente tá falando de edição de dados,

**Luiz Morais:** อ

**Renato Filippelli:** né?

**Guilherme Malinski:** O edição de dados da renda.

  
  

### **00:32:03**

  

**Guilherme Malinski:** É, eu vou salvar.

**Renato Filippelli:** Não, não, eu eu sei, mas assim,

**Guilherme Malinski:** É isso.

**Renato Filippelli:** ainda tem um discovery que a gente precisa puxar, né, de edição de

**Guilherme Malinski:** É, é isso que eu tô em dúvida.

**Renato Filippelli:** dados.

**Guilherme Malinski:** Eu não sei se é aqui, ô, ô, Renato, eu não sei se é o time de Trus que vai priorizar dentro do próprio ajuste.

**Tatiana Nogueira:** Edição de dados tá comigo. Eu preciso puxar esse

**Renato Filippelli:** Então aí então tanto comprovante de endereço quanto renda estaria com a TAT.

**Tatiana Nogueira:** discovery.

**Renato Filippelli:** É isso,

**Tatiana Nogueira:** É, eu vou puxar isso,

**Renato Filippelli:** né?

**Tatiana Nogueira:** mas daí eu vou envolver o Gui, porque o que que eu vou fazer primeiro? Eu não puxei, tá gente? Eu tô tentando me organizar com os 500 temas aqui, tá? é meio, eu preciso dar um jeito, vou conseguir. Eh, mas o primeiro ponto é quais dados eu posso editar ou não do ponto de vista de risco, tá? Então isso é o mapeamento que eu já tô pedindo para eles. O outro ponto que daí eu já tô pedindo ajuda paraa Rafa designer é qual que é a melhor experiência para isso.

  
  

### **00:32:54**

  

**Tatiana Nogueira:** E aí tem tanto a experiência do cliente lá nas componentes quanto a experiência interna dos times aqui de formalização, enfim, qual crédito, qualquer outro time. Então, provavelmente a gente vai ter quebra de entrega de valor aqui. de repente, ah, primeiro eu vou viabilizar pro pro cliente, depois pro time de formalização ou sei lá, vai fazer sentido fazer os dois juntos. Então, eu preciso primeiro ter esse mapa, esse discover aqui, quais quais dados eu posso editar eh em relação a risco e como que vai ser essa experiência. Aí eu tendo isso pronto, daí eu consigo trazer mais ou menos uma proposta para vocês, para daí a gente discutir ali de tipo: "Putz, tá fazendo sentido, não tá? Quem que faz, quando? Como? Tá, mas como a gente tá focado em refluxo, daí eu achei que eu estava com tempo para isso, mas os assuntos estão se misturando, então acho que tem que dar um gás aqui para já sair do outro lado com isso de edição

**Ronaldo Dias:** eh,

**Tatiana Nogueira:** também.

**Ronaldo Dias:** que eu acho que a pelo menos a edição da renda e do endereço,

**Tatiana Nogueira:** É.

**Ronaldo Dias:** como tem uma relação muito próxima com o que a gente acabou de entregar,

**Tatiana Nogueira:** M.

**Ronaldo Dias:** eu entregar quase no ar ali, né?

  
  

### **00:34:05**

  

**Ronaldo Dias:** Mas acho que vale a pena a gente dar um gás para fechar como um todo ali esse esses pontos primeiro, pelo menos, né?

**Tatiana Nogueira:** Boa. Então, acho que não tem, a princípio não tem nada para refinar,

**Ronaldo Dias:** Да.

**Tatiana Nogueira:** mas tem essa questão dos repuxos pra gente deixar mais redondo, né? É, aí até te respondendo, Gustavo, a Érica vai tentar resol na visão, a visão dela mesma que a minha do Ronaldo, que poderia ser refluxo interno. Eh, mas ela vai porque é uma validação ali com o pessoal de crédito, tá?

**Gustavo Bertolino:** Tá

**Tatiana Nogueira:** E aí amanhã devo te dar uma resposta,

**Gustavo Bertolino:** beleza.

**Tatiana Nogueira:** mas a princípio a gente entende que é tudo interno mesmo.

**Gustavo Bertolino:** Beleza. Aí, só para deixar alinhado, eu vou por enquanto cadastrar só os das tarefas de backofice que a gente já tem aqui e implementados, tá? Que é renda, residência e vistoria. Todo o resto vai precisar ainda fechar qual que vai ser o step, o nome ali do motivo para então a gente ir cadastrando lá para esses outros, para esses outros tipos de tarefa aqui,

**Guilherme Malinski:** Ô Gu, só uma dúvida,

**Gustavo Bertolino:** tá?

**Guilherme Malinski:** eu entrei atrasado.

  
  

### **00:35:23**

  

**Guilherme Malinski:** O o de renda variável e renda fixa, eles são associados ao mesmo step da Lap, né?

**Gustavo Bertolino:** Isso aí.

**Guilherme Malinski:** Boa. Legal. Ô Luiz, eu acho que isso daí não impacta pra gente naquele modelo que eu te apresentei,

**Gustavo Bertolino:** Угу.

**Guilherme Malinski:** né, para cadastrar o motivo. Acho que até melhor pra gente assim, né?

**Luiz Morais:** Eh, agora deixa eu tirar outra dúvida aqui com eh o Gui trouxe no protóprio de fazer uma separação ali entre os motivos de renda fixa e renda variável. Para isso, a gente precisa de algum tipo de de campo que diga se o motivo é de renda fixa ou renda variável. Eh, até a última vez que a gente tinha falado, não tinha nada previsto. Vocês chegaram a prever algum campo, algo para guardar essa informação para que a gente possa lá no fronte usar ela para exibir?

**Gustavo Bertolino:** Não, não fizemos nenhum tipo de mapeamento. Eh,

**Luiz Morais:** Aa, falta,

**Gustavo Bertolino:** eu é,

**Luiz Morais:** né?

**Gustavo Bertolino:** eu acho que, por exemplo, a gente pode até evoluir isso junto com vocês, ô Luiz. Vocês podem criar um campo novo nesse subcurso da Lap isso vai atender

  
  

### **00:36:26**

  

**Luiz Morais:** Pronto. Boa.

**Renato Filippelli:** Mas não seria

**Gustavo Bertolino:** vocês e sem impactar os outros fluxos,

**Luiz Morais:** Boa.

**Gustavo Bertolino:** entendeu?

**Renato Filippelli:** Mas não seria uma nova atividade,

**Luiz Morais:** Perfeito. Não,

**Renato Filippelli:** por que a gente fala o componente?

**Luiz Morais:** é só um fil, é só um filtro. Só um filtro. Só mais para a exibição do fone.

**Renato Filippelli:** Mas mas o que que diferencia a nível de tarefa? Eu tô analisando. Vai chegar para mim uma tarefa de operação assistida. Vai chegar uma tarefa que pode ser tanto renda,

**Guilherme Malinski:** Isso,

**Renato Filippelli:** a as duas rendas na mesma.

**Guilherme Malinski:** isso, isso.

**Renato Filippelli:** O que o que que vai para um para outro?

**Guilherme Malinski:** Porque na tem a diferença do

**Renato Filippelli:** Ou pode ser uma só? Tem alguma diferença uma da

**Guilherme Malinski:** tipo de refluxo, né? Então,

**Renato Filippelli:** outra?

**Guilherme Malinski:** por exemplo, na renda fixa do cliente, quando ele é CLT, ele pode enviar tanto um olerite mensal quanto uma renda variável do trampo que ele pega no sábado e no domingo ali de Uber ou a lojinha que ele tem.

  
  

### **00:37:13**

  

**Guilherme Malinski:** São dois extratos sobre o componente de renda fixa que ele vai enviar. E aí quem vai diferenciar qual refluxo deve fazer sobre o comprovante enviado é o analista. E aí para cada refluxo, para cada documento, existe um detalhamento específico ali. Então, p\*\*\*, se o analista viu que é um é um extrato bancário dos últimos 30 dias, ele consegue usar o refluxo lá de extrato bancário pro cliente entender que o problema que deu foi do extrato bancário e não do olerite que ele me enviou que já tava certo, entendeu? Então, é mais ou menos isso. A gente achou que faz sentido não diferenciar as duas tarefas, porque é difícil, né? Ele vai ter o fluxo de renda fixa que ele vai poder enviar também a renda variável lá para comprovar os os o a renda dele, né?

**Renato Filippelli:** Aí no cenário que ele que a gente pendente fazer o input de novo dessa formação, eh, vai ter alguma descrição ali, ele vai saber dizer que que Porque para ele aparece um combo para ele selecionar,

**Guilherme Malinski:** É,

**Renato Filippelli:** né?

**Guilherme Malinski:** é hoje eh um combo para ele selecionar. Como assim?

  
  

### **00:38:18**

  

**Guilherme Malinski:** O por conta do que vai chamar novamente o componente ali para

**Renato Filippelli:** É,

**Guilherme Malinski:** ele.

**Renato Filippelli:** é porque eu fiz os testes,

**Luiz Morais:** para ele saber o que é que ele o que é que tá pendente,

**Renato Filippelli:** é a como o componente vai saber,

**Luiz Morais:** né?

**Guilherme Malinski:** É.

**Renato Filippelli:** na verdade, porque pros testes que eu fiz em staging, eu eu chego, coloco o meu comprovante, ele pergunta ali se eu tenho alguma renda extra que eu quero subir.

**Guilherme Malinski:** Isso, isso é

**Renato Filippelli:** Vai ser essa mesma visão pro refluxo.

**Guilherme Malinski:** seria só que com detalhamento lá na jornada para ele, né? Por conta do refluxo que a gente mapeou e o comentário do refluxo.

**Gustavo Bertolino:** Mas

**Guilherme Malinski:** Aí o Raul tá prevendo dar um detalhe lá na hubionar do que que ele tem que enviar, né?

**Gustavo Bertolino:** ô, ô, Gui, mas só aproveitando aí para não perder o raciocínio, essa esse esse essa escolha do tipo de de renda que ele tá analisando seria aqui na no backoffice ou

**Guilherme Malinski:** Isso não.

**Gustavo Bertolino:** seria mais um efeito lá pro cliente lá do do back cliente não seria um uma

**Luiz Morais:** Aí também

  
  

### **00:39:14**

  

**Gustavo Bertolino:** informação pro backend de trust se decidir o que fazer.

**Luiz Morais:** para esse fronte aí também, desculpa aqui, nesse nesse campo aí onde tem outros,

**Gustavo Bertolino:** Ah.

**Luiz Morais:** ao abrir, né, teria as a lista separada por renda fixa e por renda

**Gustavo Bertolino:** Ah,

**Luiz Morais:** variável.

**Gustavo Bertolino:** tá.

**Guilherme Malinski:** É só aí dentro, tá? Tipo aí dentro, ó, se você quiser, eu posso. p\*\*\*, que aqui não tá atualizado da Érica, tá igual esse seu. Depois eu peço para ela,

**Gustavo Bertolino:** Entendi.

**Guilherme Malinski:** para ela voltar aqui, mas ali dentro daquele penciar por outros, ele vai ter renda fixa, os motivos logo abaixo de renda fixa, renda variável os motivos logo abaixo ali dentro do do seletor do desse select aí mesmo. E eu não sei, tipo, eu eu sinto que talvez a gente confunde um pouco aqui, tá? Porque o componente de trust hoje ele tá preparado para coletar a primeira residência e renda ali pro refluxo para quando o cliente for mandar um novo documento. Hoje ele tá chamando a experiência. Hoje não sei na verdade porque isso não aconteceu ali na huba, mas o que a gente tá prevendo é que ele chame novamente o componente de trush.

  
  

### **00:40:29**

  

**Guilherme Malinski:** Aí a gente pode fazer uma mudança do lado de cá para mudar a experiência como é hoje, tá? Porque hoje é só pra primeira coleta de documento. O refluxo nunca aconteceu esse tipo de refluxo aqui na esteira, tá? Isso é novo para mandar pro mesmo componente que vai coletar uma primeira vez, entendeu? Então a gente pode receber um evento,

**Ronaldo Dias:** Ja.

**Guilherme Malinski:** alguma coisa do tipo, e aí a gente mostra uma tela mais simples, sabe? Para ele enviar um comprovante só com de acordo com o refluxo dele, sabe? Isso não tem mapeado para cá.

**Ronaldo Dias:** O de residência me parece mais um reenviar, né? Aí tá. Seria legal tratar no componente,

**Guilherme Malinski:** Isso

**Ronaldo Dias:** mas até pra gente tentar tratar, enviar comunicação, alguma coisa do tipo, explicar para ele o que ele precisa fazer de diferente, porque que não deu certo, né?

**Guilherme Malinski:** sim.

**Ronaldo Dias:** Agora o de renda talvez tenha algum ajuste a mais aí realmente que ele é mais complexo,

**Guilherme Malinski:** Isso aí, tipo, na tela da,

**Ronaldo Dias:** né?

**Guilherme Malinski:** acho que na própria tela da hubestão, talvez não seria nem a gente chamar novamente o componente de trush ali, tipo a própria próprio microfront, né?

  
  

### **00:41:30**

  

**Guilherme Malinski:** Não sei, disponibilizar um campo qualquer ali como é na huba, né? Para coletar e aí chama o end point de trust para pedir essa validação lá na certa, entendeu? Que daí vai passar pela política igual. Isso tem que ser pensado, tá? Só para, acho que o único que é obrigatório é de fato biometria e documentoscopia lá, porque é é tirar a foto na hora, né, do documento ali ou enviar um pronto já. Isso daí acho que não tem impacto, mas pra renda, como ele é complexo a esteira ali, acho que a gente tem que ver junto ali, tá? Para principalmente pro refluxo como que vai ser o de residência. Acho que dá para reaproveitar o que ele é hoje, porque é o que o Ronaldo falou, ele é bem simples já. Ou você reenvia ou você não reenvia o comprovante de residência, ele agora de renda, como tem vários vários comprovantes. Acredito que pro refluxo usar a mesma experiência da primeira coleta, não sei se faz sentido, que é o que o Renato comentou, entendeu? Você vai passar pela mesma esteira, como que eu vou saber o que que eu tenho que enviar de primeiro ou não?

  
  

### **00:42:23**

  

**Guilherme Malinski:** Entendeu?

**Ronaldo Dias:** Aí, nesse caso, galera, faria sentido o componente conhecer os motivos? Será que a gente poderia lidar com isso? Porque acho que o que vai dizer o que ele precisa fazer ali é um pouco do motivo,

**Renato Filippelli:** Ne.

**Ronaldo Dias:** né?

**Guilherme Malinski:** ou ou do próprio refluxo,

**Renato Filippelli:** อ

**Ronaldo Dias:** Não vejo um outro livro.

**Guilherme Malinski:** né? Porque eh, por exemplo, eu sei que o detalhamento lá do que que vai ter que fazer na hub, isso daí é o Raul que tá pegando a partir do backoffice e vai dar um detalhamento lá na hub. Agora, iniciar uma segunda, entre aspas, de ingestão de documento, se a gente consegue entender que é uma segunda chamada, a gente pode direcionar ele para uma tela mais simples, sabe? para não precisar passar por todo o fluxo de renda de novo.

**Luiz Morais:** Eh, se, por exemplo,

**Guilherme Malinski:** M.

**Luiz Morais:** o analista selecionar que o motivo foi algum problema no comprovante de renda variável,

**Ronaldo Dias:** Eu

**Luiz Morais:** ao chamar novamente, poderia solicitar apenas esse comprovante de renda

**Ronaldo Dias:** acho que isso é o que faria mais sentido.

**Luiz Morais:** variável.

**Ronaldo Dias:** Só que aí como que a gente teria para fazer isso?

  
  

### **00:43:33**

  

**Ronaldo Dias:** Teria que entender o motivo,

**Luiz Morais:** Eu teria que persistir.

**Ronaldo Dias:** né?

**Luiz Morais:** Esse motivo, no caso, ele já vai ser persistido, ó. selecionar o motivo, a gente já vai persistir ele em algum lugar, vai ter o ID, aí no por aí a gente já pode relacionar com alguma regra. Essa regra só precisa chegar no Idget para que o Widget conheça e possa renderizar a

**Ronaldo Dias:** Ou ou isso fica no orquestrador e o orquestrador parametriza que

**Luiz Morais:** experiência.

**Ronaldo Dias:** ele quer um só para só para pedir documento de tal tipo.

**Luiz Morais:** O orquestrador também pode passar via custom props proget e aí o saber qual experiência tem que renderizar.

**Vinicius Rodrigues:** Como a gente vai gerar uma nova intenção para essa nova coleta, o orquestrador delega esse pro Auto Luan como é hoje. O Auto Lans olha pelo o motivo pelo qual houve ali o a rejeição e aí decide quais arquivos devem ser aceitos ali na hora de gerar intenção.

**Ronaldo Dias:** Boa. Acho que faz mais sentido.

**Luiz Morais:** Boa,

**Ronaldo Dias:** Então,

**Luiz Morais:** boa, boa.

**Ronaldo Dias:** nesse caso,

**Vinicius Rodrigues:** Então

**Ronaldo Dias:** acho que o componente ele só precisa reagir a esse saber interpretar esse essas configurações do que do que tá sendo pedido,

**Vinicius Rodrigues:** isso do ponto de vista do read fica indiferente,

  
  

### **00:44:42**

  

**Ronaldo Dias:** né?

**Vinicius Rodrigues:** né? Ele recebe o dói do mesma da mesma forma.

**Renato Filippelli:** Mas aí a gente tem que desenhar isso no backend, né, V?

**Vinicius Rodrigues:** tem que desenhar.

**Renato Filippelli:** E como interpretar que para essa proposta ele teve essa característica?

**Vinicius Rodrigues:** Perfeito. Tem que desenhar assim. E tem um tem um detalhe, né? Eh, hoje quando a gente gera intenção paraa renda, o único type que a gente tem disponível é aquele eh o de salário, né? É salary sleep, alguma coisa assim. Teria que diferenciar,

**Guilherme Malinski:** Isso

**Vinicius Rodrigues:** teria que ter novos tipos para para poder diferenciar, né? É renda fixa de renda variável, correto?

**Guilherme Malinski:** é o o problema, Vin, eu acho que não é nem o tipo documento, que é o que vai ser salvo em document, que é isso que você comentou, que é o seller sleep,

**Vinicius Rodrigues:** Certo.

**Guilherme Malinski:** né? Mas o problema é qual experiência eu vou chamar, né? Aí acho que ela não precisa ter a ver com com a diferenciação de renda fixa e variável, mas sim pelo motivo, né? Aí pelo próprio motivo lá que é persistido do refluxo, aí a gente pode criar alguma coisa, entendeu?

  
  

### **00:45:45**

  

**Vinicius Rodrigues:** Hum. Tá. Mas quando você fala gente, você fala vocês e trust.

**Guilherme Malinski:** É isso.

**Vinicius Rodrigues:** Não, mas a o ideal dessa dessa dessa primeira abordagem é que a tradução do eh olhar pro olhar pelo pelo tipo de rejeição ali ficaria só do nosso lado. Então vocês não precisariam se preocupar eh se aquele lead foi descartado pelo motivo A, B ou C. a gente geraria uma

**Luiz Morais:** Isso a gente precisaria, desculpa, Vini, eh, a gente tem um aced types, algo. Eu,

**Vinicius Rodrigues:** intenção.

**Luiz Morais:** o Akira deve saber melhor que ele quem fez essa parte no nesse componente aí, mas trabalhando com essa lista de tipos aceitos, como o V passou, pode renderizar a partir disso aí.

**Gustavo Akira Uekita:** Eh, tá. Eh, então vocês queriam diferenciar renda fixa e renda variável. É isso.

**Vinicius Rodrigues:** E então a gente faria isso para vocês não terem que fazer, para vocês não terem que conhecer motivos de rejeição,

**Gustavo Akira Uekita:** Ah,

**Renato Filippelli:** É,

**Vinicius Rodrigues:** entendeu?

**Renato Filippelli:** na verdade eles não precisam,

**Gustavo Akira Uekita:** sim.

**Renato Filippelli:** a gente que tem que a gente faz a intenção,

**Luiz Morais:** Aí a gente só precisaria saber qual tipo de documento você tá pedindo.

  
  

### **00:46:46**

  

**Vinicius Rodrigues:** Então é porque hoje nós tem isso.

**Renato Filippelli:** né?

**Vinicius Rodrigues:** Exato. É porque exato. É porque hoje não ter essa granularidade, né, que eu comentei do salary sleep, teria que passar a ter essa granularidade em algum lugar ali na hora de gerar intenção. Então eu geraria intenção aceitando tais documentos.

**Gustavo Akira Uekita:** É,

**Vinicius Rodrigues:** Então aceitando ou documento de renda fixa ou renda variável ali, né?

**Gustavo Akira Uekita:** é que hoje a gente só faz a diferenciação por tag, né? a gente coloca a tag lá que a renda, aquele documento foi de renda variável, que é renda fixa. Então a gente só faz esse tipo de diferenciação no próprio accepted types, não.

**Vinicius Rodrigues:** Sim.

**Gustavo Akira Uekita:** Aí teria que fazer essa

**Luiz Morais:** M.

**Vinicius Rodrigues:** Ou ou vocês podem adicionar um novo recurso ali na intenção, tá?

**Gustavo Akira Uekita:** modificação.

**Vinicius Rodrigues:** Sem mudar o acceptes e ter um novo campo que indique que que deixe indica essa granularidade. Não sei. Eu eu acho essa abordagem mais interessante do que delegar isso para você, sabe? de vocês terem que conhecer,

**Gustavo Akira Uekita:** Mm.

**Vinicius Rodrigues:** olharem pro motivo para entender como renderizar ali o o ID.

  
  

### **00:47:46**

  

**Renato Filippelli:** É, na verdade isso quebra.

**Luiz Morais:** Fica mais diagnóstico.

**Renato Filippelli:** É, isso quebra, né?

**Vinicius Rodrigues:** Exato.

**Renato Filippelli:** Isso quebra.

**Gustavo Akira Uekita:** Scal.

**Guilherme Malinski:** Eh, mas eu tô confuso ainda, tá, galera? Eu não sei se diferenciar ali por tipo de renda vai ajudar a construir, a direcionar para uma tela diferente, porque hoje já tem a tela de renda fixa e renda variável que a gente consulta pela profissão do cliente. A gente já faz a diferenciação a partir da profissão do cliente que a gente consulta lá no sei se é em PSO, não lembro onde fica salvo isso. E a gente renderiza a tela a partir disso.

**Gustavo Bertolino:** M.

**Guilherme Malinski:** O que eu tô falando é pro refluxo que o que o Gu tá mostrando na tela. Então, a gente tem ali, eh, consegue descer um pouquinho, Gu, por favor, pro de renda aí, pro de renda fixa e variável,

**Gustavo Bertolino:** M.

**Guilherme Malinski:** a gente tem esses motivos. Falta de extrato, documento não aceito, renda extra, esclarecimento, renda aluguel. Aí tem ali em cima portal transparência, renda insuficiente. A partir do motivo, pendência, eu tô fazendo uma pendência por esse motivo.

  
  

### **00:48:50**

  

**Guilherme Malinski:** Como que eu peço pro cliente me enviar um novo dentro do componente atual de renda, certo? Hoje ele renderizaria a mesma experiência pro PR para de acordo com a profissão dele. Aí o que eu tô falando é uma sugestão. Se a gente entende que é um refluxo, a gente em trust pode construir um componente front end que de alguma forma entende que foi um refluxo que tá acontecendo e deixa uma tela mais simples ali pro usuário só enviar o que falta. Não precisa passar pela mesma jornada que ele já passou anteriormente, entendeu?

**Vinicius Rodrigues:** Ah, então Gu, então, eh, um mesmo cliente, ele não pode formar fixo ou variável,

**Guilherme Malinski:** Ele

**Vinicius Rodrigues:** tá? Mas a o a questão que a gente levantou aqui é quando na no refluxo ele precisar informar só um dos

**Guilherme Malinski:** pode.

**Vinicius Rodrigues:** dois e como vocês vão fazer essa essa diferenciação. Porque quando você olha pra person, você olha ali pelo você diz que faz isso pelo tipo de carga que que a pessoa tem, né? Eh,

**Guilherme Malinski:** Isso.

**Vinicius Rodrigues:** isso não responde à pergunta do refluxo, responde à pergunta inicial da experiência original,

**Guilherme Malinski:** Do que que ele enviou?

**Vinicius Rodrigues:** né?

**Guilherme Malinski:** você fala do que que eu gerei a pendência ali.

  
  

### **00:49:54**

  

**Guilherme Malinski:** Então, mas pela pendência eu consigo,

**Vinicius Rodrigues:** Isso.

**Guilherme Malinski:** não preciso diferenciar o tipo do comprovante ou não?

**Vinicius Rodrigues:** Então, o ponto é, a gente não quer que vocês olham pra pendência,

**Guilherme Malinski:** Você quer olhar pelo tipo do documento,

**Vinicius Rodrigues:** entendeu? Isso é é uma forma, tá,

**Guilherme Malinski:** tá? Então

**Vinicius Rodrigues:** de vocês não precisarem conhecer as pendências e aí a gente delegar eh instruir quais o

**Guilherme Malinski:** que

**Vinicius Rodrigues:** tipo eh na intenção de na intenção de de de

**Guilherme Malinski:** tá tá. Então pera aí.

**Vinicius Rodrigues:** ingestão.

**Guilherme Malinski:** Então você você pegaria o motivo e a partir do motivo você faria uma tradução ali de que aquele motivo ele tem a ver com uma renda fixa ou variável, por exemplo. E aí você tá,

**Vinicius Rodrigues:** Isso é uma das alternativas.

**Guilherme Malinski:** e aí você me mandaria: "p\*\*\* guia, eu vou precisar de um refluxo aqui, de uma renda variável, porque o refluxo foi sobre renda variável. Aí eu poderia ter uma tela só para esse refluxo ali,

**Vinicius Rodrigues:** Exato. Seria algo

**Guilherme Malinski:** entendendo o tipo do Tá, entendi. Acho que funciona também agora.

  
  

### **00:50:39**

  

**Vinicius Rodrigues:** assim.

**Guilherme Malinski:** Entendi.

**Ronaldo Dias:** Так.

**Guilherme Malinski:** Tá, porque daí é o que eu que o Renato falou, por exemplo, renda fixa lá, ele passou pelo pelo pela experiência de renda CLT. Aí ele pode enviar tanto um olerite quanto uma renda variável. Beleza? Nisso que ele envia esse conjunto de informações, eu faço um refluxo apenas da renda variável que ele me enviou, porque tava incorreto. Quando você me manda renda variável, eu não preciso que ele passe naquela tela de novo de informar o olerite dele novamente. Eu já posso mandar ele enviar uma renda variável lá direta, né? Enfim, acho que daí é do lado de trush aqui, mas eu tô entendendo aqui, tá? Mas daí acho que tem que tem que entender um pouco melhor como que eu vou desenhar isso aqui.

**Luiz Morais:** É hoje.

**Renato Filippelli:** Pode ter pendência dos dois.

**Guilherme Malinski:** Eh, hoje eles aí isso foi um foi até um alinhamento que eu fiz com eles lá.

**Luiz Morais:** Yeah.

**Guilherme Malinski:** Hoje eles preferem fazer um um refluxo sobre o conjunto de documentos e não de forma individual, tá? Então para eles é melhor.

  
  

### **00:51:38**

  

**Vinicius Rodrigues:** M.

**Guilherme Malinski:** Só que, por exemplo, é outro ponto. Por isso que eu eu fico muito confuso em muito papo que a gente tem puxado, porque a galera fala bastante coisa que eu não vejo às vezes no no nas reuniões que a gente puxa. Eles uma vez que eles vão fazer um refluxo de um conjunto de documentos, alguns dos que eles nos enviaram, do que o cliente enviou, só para detalhe a jornada, o cliente enviou seis documentos. Hoje o analista vai fazer um um refluxo do conjunto e ele vai lá,

**Renato Filippelli:** Caraca.

**Guilherme Malinski:** vai selecionar o motivo, ó, cara, sua renda variável não bateu. O cliente vai lá e vai enviar mais um ou dois comprovantes de renda variável. Só que se eles quiserem reaproveitar os que o cliente já enviou, eles têm que conseguir visualizar também, entendeu? Esse é um ponto.

**Renato Filippelli:** Vai tá em documentos,

**Guilherme Malinski:** Vai,

**Renato Filippelli:** vai tá na aba de documentos.

**Guilherme Malinski:** tá? Isso, isso vai dar para visualizar, que é o que eu alinhei lá, vai dar para ver tranquilo. Só que esse é o ponto, sabe?

  
  

### **00:52:32**

  

**Guilherme Malinski:** para eles fazer um refluxo sobretudo do que um a um é melhor. Então, se ele olha tudo lá, somou, não bateu, aí ele faz um refluxo. Cara, preciso que você me mande um pouco mais de renda variável aqui para eu entender. Aí ele vai lá e manda o que falta,

**Renato Filippelli:** Boa.

**Guilherme Malinski:** tá?

**Renato Filippelli:** E vai ter e pode ter direcionamento texto no componente de de upload de renda

**Vinicius Rodrigues:** Так.

**Renato Filippelli:** também, direcionando esse motivo.

**Guilherme Malinski:** Hoje a gente já tenta direcionar, tá, para para cada jornada lá já tem o detalhamento,

**Renato Filippelli:** Você falou

**Guilherme Malinski:** mas a gente pode enriquecer com o motivo, tá? Eu não sei como que a gente faria para buscar esse motivo,

**Renato Filippelli:** dan

**Guilherme Malinski:** né, o detalhamento pro cliente para exibir hoje no nosso componente, mas eu acredito que dá. Mas isso já vai ser feito na hub, não vai? Eu tô com essa dúvida também.

**Renato Filippelli:** beleza, mas você passa de página, você não lembra o que você fez ontem.

**Guilherme Malinski:** É isso. Tem, isso é bom.

  
  

### **00:53:23**

  

**Guilherme Malinski:** Isso é realmente,

**Renato Filippelli:** Eu acho que seria legal a gente conseguir transporde ele tá executando a ação,

**Guilherme Malinski:** mas

**Renato Filippelli:** o que de fato ele precisa fazer, sabe? E eu vejo da mesma forma que o Vini trouxe isso ser alguma opção ali na

**Guilherme Malinski:** sim.

**Renato Filippelli:** eh como parâmetros de quem tá chamando o

**Ronaldo Dias:** configuração do componente, né? Quem chama ele,

**Renato Filippelli:** componente.

**Ronaldo Dias:** porque você não associa essa regra de negócio ao componente, porque pode ser diferente de produto para produto,

**Luiz Morais:** Isso.

**Ronaldo Dias:** né?

**Luiz Morais:** Exato.

**Renato Filippelli:** Uhum.

**Luiz Morais:** Aí o orquestrador que já conhece qual foi o motivo selecionado e tudo, ele entende a regra, ele verifica e passa uma parâmetro pra gente. Hoje é renderizado a experiência conforme a profissão. Nesse caso do a gente a gente renderizaria conforme esse parâmetro também.

**Guilherme Malinski:** É, pode É um é

**Renato Filippelli:** Só só trazendo o nivelamento aqui. Quando a gente fala de orquestrador, a gente tem dois. Aí eu sempre fico na dúvida do que que a gente tá falando.

**Guilherme Malinski:** um

**Renato Filippelli:** A gente tem o orquestrador de fato, o componente low application orchestrator,

  
  

### **00:54:16**

  

**Luiz Morais:** Eu

**Renato Filippelli:** que é o que tem os steps macros das operações. E a gente tem o orquestrador web, aonde chama os widget. Eu acho que quando você comenta, Luiz, é muito focado no widget, né, nesse web

**Luiz Morais:** acho que envolve tudo,

**Renato Filippelli:** widget.

**Guilherme Malinski:** steps,

**Luiz Morais:** né? Porque Berkolen conhece mais essa parte aí.

**Guilherme Malinski:** né?

**Luiz Morais:** O acho que o back e você falou de um orquestrador de front,

**Gustavo Bertolino:** É,

**Luiz Morais:** outro de back, basicamente, né? Simplificando um pouco mais.

**Gustavo Bertolino:** é o o back o backend ele reage também às ao aos às

**Luiz Morais:** Eh, passa pelos dois,

**Gustavo Bertolino:** atualizações dos análises,

**Luiz Morais:** né?

**Gustavo Bertolino:** né? Então, cada tarefa que for atualizada ali, vai ter um um acionamento ali, tanto da Long Application, que recebe essa atualização do análisis, como também do step. Agora, se se a gente tá falando só de uma reação do orquestrador do front,

**Luiz Morais:** Iso.

**Gustavo Bertolino:** que é o CJ web, para direcionar o ID o o qual vai ser o widget a ser renderizado, aí eu não sei se envolve o orquestrador do backend necessariamente, porque ali o o step vai tá ali pendente ainda,

  
  

### **00:55:24**

  

**Luiz Morais:** Quem pega os motivos onde salvou?

**Gustavo Bertolino:** né?

**Vinicius Rodrigues:** Então a gente poderia pegar os então o o eh talvez não precisaria passar pelo de

**Gustavo Bertolino:** É.

**Vinicius Rodrigues:** back porque teria a questão do fronte. Na hora de renderizar o componente, a gente a gente geraria a intenção e na intenção a gente olharia pro motivo.

**Luiz Morais:** L

**Vinicius Rodrigues:** Aí sim para para poder gerar intenção de acordo com os tipos adequados ali, né? Então, talvez de falar

**Gustavo Bertolino:** É porque o step ali de backoffice ele vai tá paradinho ali, né? Ele não vai se resolver enquanto esse essa esse ciclo todo de tarefas não se resolver, né? Tanto cliente como analista. Aí quando isso, quando o step de fato for atualizado, aí o orquestrador do back, aí ele toma uma ação sobre o próximo passo. Mas com relação a direcionar o widget, é muito mais do orquestrador do front ali, o CJ web, ter o parâmetro ali na hora, né, em voo, para ele saber, ah, esse widget aqui é para renda variável só. Então, chama chama o edit correspondente

**Luiz Morais:** Então,

**Renato Filippelli:** Mas isso não é plataforma ID.

**Gustavo Bertolino:** ali.

**Renato Filippelli:** No front a gente não chama só plataforma ID.

  
  

### **00:56:28**

  

**Renato Filippelli:** E aí com base no na intenção,

**Luiz Morais:** Ne.

**Renato Filippelli:** no caso, não sei se é dói nesse caso, ele pega, ele monta o edit com com essas

**Gustavo Bertolino:** É. E tipo,

**Renato Filippelli:** parametrizações,

**Gustavo Bertolino:** aí eu pensei que nesse momento ele teria informações de outros de outras de e de coisas relacionadas à tarefa, né? Ele poderia ter alguma informação ali sobre o tipo

**Renato Filippelli:** não. Aí tudo bem, só que não é não são não é orquestrado pelo fronte, que eu quis dizer, né? Eh, na criação da intenção.

**Gustavo Bertolino:** de

**Renato Filippelli:** Só me confirme se eu tô com raciocínio certo, por favor.

**Vinicius Rodrigues:** Certo.

**Mateus Alcova:** É, seria no auto act,

**Renato Filippelli:** Então isso é

**Mateus Alcova:** né? É isso, né, gente?

**Renato Filippelli:** então ali a gente tem eh do da parte do back end saberia tudo isso e iria criar intenção com base nessas informações e a parte web e widget só faria um get nesse plataforma edi para montar toda a estrutura

**Gustavo Bertolino:** Hum,

**Luiz Morais:** ler.

**Renato Filippelli:** e o que precisa ser feito de fato.

**Gustavo Bertolino:** entendi. Tem a perninha.

  
  

### **00:57:28**

  

**Luiz Morais:** Basicamente o CJ web vai só repassar isso,

**Gustavo Bertolino:** Ah,

**Luiz Morais:** né?

**Gustavo Bertolino:** entendi.

**Renato Filippelli:** Mas seria só um plataforma edi, né? Não tem parâmetros a mais que a gente coloca

**Mateus Alcova:** Entendeu, Luiz? Tipo,

**Renato Filippelli:** ali.

**Luiz Morais:** Tem tem um carinha que chama

**Mateus Alcova:** só e Gustavo só passaria o dói, entendeu? E aí internamente vocês com dói vocês teriam lá lista de motivos.

**Luiz Morais:** Bum.

**Mateus Alcova:** É isso, né, Renato?

**Renato Filippelli:** É, aí teria toda essa customização que a gente tá

**Mateus Alcova:** Para saber direcionar. É, então não seria um parâmetro no front end pro Wid,

**Renato Filippelli:** falando,

**Mateus Alcova:** tá? Só seria o DO mesmo ali, como é hoje, não mudaria nada.

**Renato Filippelli:** mas eu concordo com o Vini.

**Luiz Morais:** Beleza.

**Renato Filippelli:** Isso seria na criação da intenção mesmo. Então a gente vai vai ter que aí só dando um pouco mais de de contexto como um todo, né? O orquestrador é macroetapas, ele só vai saber que é renda. renda pendente cliente e quem que for criar a intenção, que hoje é o Autooc Lons, que vai ter essa capacidade de saber, ah, é A, é B ou é C, é uma foto, uma selfie, sei

  
  

### **00:58:32**

  

**Gustavo Bertolino:** Então,

**Renato Filippelli:** lá.

**Gustavo Bertolino:** mas nesse momento então autoe equity los vai bater lá na no recurso no subcurso da LAP para saber que tipo de motivo é,

**Renato Filippelli:** Vai, aí vem uma dúvida.

**Gustavo Bertolino:** né?

**Renato Filippelli:** A gente associa o tem o referência key source do step referente à

**Gustavo Bertolino:** A gente tem esse campo que é o ID do que é o justamente o reason ID,

**Renato Filippelli:** análise.

**Gustavo Bertolino:** vai ter esse campo lá no step, né? reference source, que é o ID, que é simplesmente o o ID da análise da do análise reason,

**Renato Filippelli:** da análise.

**Gustavo Bertolino:** né? Pelo que ou é o ID da É o pera aí,

**Renato Filippelli:** Mas a

**Gustavo Bertolino:** pera aí. É o é o ID da análisis ou o ID da análisis reason? Agora fiquei confuso.

**Vinicius Rodrigues:** É o ID da análise.

**Renato Filippelli:** análises,

**Gustavo Bertolino:** Ah, tá,

**Renato Filippelli:** mas aí na criação do novo step,

**Gustavo Bertolino:** tá bom.

**Renato Filippelli:** Vini, a gente tá propagando esse

**Vinicius Rodrigues:** E a gente, isso a gente vai,

**Renato Filippelli:** referí

**Vinicius Rodrigues:** é inclusive a tes que eu tô, que eu tô trabalhando agora, tá?

  
  

### **00:59:25**

  

**Vinicius Rodrigues:** A gente vai receber esse esse esse ID pelo evento de step created pro orquestrador. Aí o

**Renato Filippelli:** o orquestrador vai ter o fluxo que cria, por exemplo,

**Vinicius Rodrigues:** orquestr

**Renato Filippelli:** a intenção de de renda de novo. Só que a gente precisa linkar com a ID da análise que foi a origem dele.

**Vinicius Rodrigues:** perfeito. Quando o orquestrador criar a step, que deve acionar essa nova essa a step relacionada ali ao a para a ao edit de renda, na hora que ele faz, na hora que ele cria step como pending, a gente cria e perde ali o ID da análise. Então quem vai ter que recuperar esse ID novamente é o autoec low na hora de gerar intenção,

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** porque primeiro o cria step e o e o e depois a gente depois que a gente reage a isso para o orquestrador web entende que a step tá como pending, vai chamar o id, né, de de coleta. É nesse momento que chama o ID que a gente que vai que a gente vai gerar intenção. Então a gente gera intenção na hora e aí o auto low vai o auto low na hora que vai reagir a isso, ele não tem mais o ID da análise porque ele perdeu,

**Renato Filippelli:** Por

**Vinicius Rodrigues:** perdeu,

  
  

### **01:00:26**

  

**Renato Filippelli:** quê?

**Vinicius Rodrigues:** ele não tá mais em voo, né? A gente recebeu o ID via step created, então o alcançador, o alcançador reage a isso. Eh,

**Renato Filippelli:** Não, não daria para criar.

**Vinicius Rodrigues:** depois que ele criar uma nova tesque como pending.

**Renato Filippelli:** Não daria para criar nesse fluxo novo que ele foi criado com base num refluxo e qual é o

**Vinicius Rodrigues:** Oi,

**Renato Filippelli:** refluxo dele?

**Vinicius Rodrigues:** cara, dá para criar. Você fala para para ter para ter o link ali,

**Renato Filippelli:** Porque é porque aí o backend vai receber e já vai saber onde vai ter que procurar.

**Vinicius Rodrigues:** né?

**Renato Filippelli:** Senão a gente vai ter que criar uma lógica de search vai virar uma sopinha,

**Vinicius Rodrigues:** Eh,

**Renato Filippelli:** sabe?

**Vinicius Rodrigues:** seria chato mesmo. Teria, ele se teria que se autorresolver ali por conta própria, né? Mas com a informação ele já saberia o que fazer, o que fazer. Pode

**Renato Filippelli:** Aí falando que a gente análises geram um resultado que gera um step de backoffice com link de

**Vinicius Rodrigues:** ser.

**Renato Filippelli:** análises. Aí se tem algum step derivado desse rework, por exemplo, né, que eu processei,

  
  

### **01:01:21**

  

**Vinicius Rodrigues:** Uhum.

**Renato Filippelli:** deu rejected no de análises, eu vou, o orquestrador vai ver, pô, tá pedindo um customer para fazer alguma coisa, já traz o link da análises junto no step pending, já propaga a criação do do com base no que que foi que foi criado esse step,

**Vinicius Rodrigues:** Boa,

**Renato Filippelli:** sabe?

**Vinicius Rodrigues:** perfeito.

**Renato Filippelli:** Porque aí o back end já vai saber ali, opa, aqui tem um cara que eu preciso, eu vou fazer um get lá para ver o que que eu vou pedir para dói, se eu preciso mandar só frente verso ou selfie. Aí eu comecei a estourar tudo, né? Mas vocês entenderam mais ou

**Vinicius Rodrigues:** Não ficou,

**Gustavo Bertolino:** propagar o análises ID pros diferentes steps.

**Renato Filippelli:** menos.

**Vinicius Rodrigues:** ficou pro step,

**Gustavo Bertolino:** É isso que você tá falando, Renato?

**Vinicius Rodrigues:** pros steps que foram derivados daquele eh que que foram derivados do refluxo, né?

**Gustavo Bertolino:** Угу.

**Vinicius Rodrigues:** Perfeito.

**Renato Filippelli:** Isso

**Mateus Alcova:** Ah, mas aí você poderia trazer uma visualização como ficaria o pro noigo daí, Renato, eh, referente até pro pessoal,

**Renato Filippelli:** transparente, mano.

**Mateus Alcova:** tipo transparente

  
  

### **01:02:21**

  

**Vinicius Rodrigues:** Ne.

**Renato Filippelli:** Não muda nada.

**Vinicius Rodrigues:** Ja.

**Renato Filippelli:** O que a gente tá falando é mais ter uma regra pra gente conseguir diferenciar o que que a gente vai pedir pro

**Mateus Alcova:** mesmo.

**Renato Filippelli:** pra renda, por exemplo.

**Gustavo Bertolino:** É na hora da intenção ali, na hora de gerar a intenção.

**Renato Filippelli:** Mas no final seria o plataforma edit só que vai trfegar nesses na parte doit, sabe?

**Mateus Alcova:** Sim.

**Gustavo Bertolino:** No.

**Mateus Alcova:** Eh,

**Renato Filippelli:** E entre o CJ web e o ID é só o plataforma medida a intenção que foi retornado pelo

**Mateus Alcova:** mas ele,

**Renato Filippelli:** backend.

**Mateus Alcova:** o pessoal de Trust vai ter então todas essas informações no DOY lá, certo?

**Renato Filippelli:** É,

**Mateus Alcova:** Tudo que precisa.

**Renato Filippelli:** precisa entender se a estrutura do DOI comporta tudo isso que a gente tá falando pra

**Mateus Alcova:** А тазал.

**Renato Filippelli:** gente conseguir parametrizar eles conseguirem resgatar lá no noit.

**Vinicius Rodrigues:** Só uma uma pergunta, só para uma provocação. A gente assumiu que isso deve ser feito do nosso lado para que o time de Trust não conheça motivos de rejeição, né? Então assim, não teria regra de negócio do lado deles, porque isso poderia aumentar exponencialmente de de acordo combinações de motivos e produto, né?

  
  

### **01:03:25**

  

**Vinicius Rodrigues:** Então é melhor cada produto conhecer os motivos e conseguir delegar a ação, né? É, esse é o motivo, né? gente não só para mim entender porque que a gente não foi na alternativa B, que é trust fazer tudo isso por conta

**Gustavo Bertolino:** É,

**Renato Filippelli:** Exatamente.

**Vinicius Rodrigues:** própria.

**Gustavo Bertolino:** eu eu entendi que é deixar no lugar que é mais eh escalável,

**Renato Filippelli:** Isso

**Gustavo Bertolino:** né?

**Luiz Morais:** e agnóstico também,

**Vinicius Rodrigues:** Efeitos.

**Gustavo Bertolino:** É,

**Luiz Morais:** né?

**Renato Filippelli:** aí, como a gente sempre fala, se vi um agente, ele consegue montar todo essa informação e o componente já tá preparado lá na frente.

**Gustavo Bertolino:** é, é. E essa da lógica ela vai ser replicável para outros tipos de atividade,

**Renato Filippelli:** Ч.

**Gustavo Bertolino:** né? do tipo análise de crédito, pode ter alguma bifurcação desse tipo parecida e aí se tiver em trust lá vai ficar acoplado lá em trust, né?

**Luiz Morais:** e fica até mais escalável porque futuramente é o refluxo pode não voltar pro mesmo widget, pode ir para outro widget,

**Gustavo Bertolino:** Hum.

**Luiz Morais:** né? pode ir para outro domínio também e dessa forma fica mais

**Gustavo Bertolino:** Uhum.

  
  

### **01:04:24**

  

**Luiz Morais:** escalado.

**Vinicius Rodrigues:** Pô,

**Luiz Morais:** Pessoal,

**Vinicius Rodrigues:** pode falar,

**Luiz Morais:** tem aqueles dois assuntos que falamos que ia trazer,

**Gustavo Bertolino:** О.

**Vinicius Rodrigues:** L.

**Luiz Morais:** vocês já teriam outros pontos ou vamos puxar.

**Renato Filippelli:** Aí eu acho que talvez não seja a prioridade da semana, mas o Ronaldo pode ajudar a gente

**Luiz Morais:** Boa. Mas se vocês pudessem pelo menos eh discutir junto com a gente pra gente rematar esse assunto,

**Renato Filippelli:** aí,

**Luiz Morais:** porque a gente tá dependendo um pouquinho da decisão de vocês e aí a gente precisa também tocar alguma coisa dos outros lado

**Renato Filippelli:** então. Mas desculpa,

**Luiz Morais:** aqui.

**Renato Filippelli:** eu entendo que como a gente tá mais unido agora assim,

**Mateus Alcova:** Так.

**Renato Filippelli:** todo mundo junto, talvez o foco nosso seja tudo isso que a gente conversou, sabe? Não deveria ser nada além

**Luiz Morais:** Uhum. Tá.

**Renato Filippelli:** disso.

**Luiz Morais:** Os dois assuntos que eu falei foi aqueles que na gente combinou que ia trazer aqui. São dois novos assuntos além desse que a gente já discutiu. Querem posso trazer logo eles aqui ou vocês ainda têm outros?

  
  

### **01:05:15**

  

**Renato Filippelli:** Aí refresca pra gente.

**Ronaldo Dias:** bota na mesa aí só pra gente ver.

**Renato Filippelli:** Só o sumário por enquanto.

**Ronaldo Dias:** E é, mas assim, acho que até uma leitura, tá, galera? Eh, eu acabei unificando um as da cerimônias, atuação do time durante o pegaapá ali pra gente entregar a virada, tá? Mas acho que a ideia é que a gente não a gente se separe de novo, a gente não vire um grande squadzão, tá? Porque acho que aí traz desafios de um time gigante de comunicação, reuniões ficam maiores. Eu acho que a gente ganha em alguns aspectos, mas traz uma série de outras complexidades, tá? Então, acho que o mundo ideal é porque extração segue o barco ali do no seu cantinho e truste segue o barco no seu cantinho ali. Obviamente que a gente se alinha porque tem muita dependência do que um tá fazendo em relação ao outro. Acho que isso é natural, tá? Mas não precisem, a menos que vocês gostarem muito de estarem juntos, aí a gente pode conversar aí se a gente faz alguma coisa. Mas tá, mas o a ideia é que vocês tocar trabalhassem em conjunto só naquele no período ali para essa entrega que a gente tá tendo agora, tá? Pro dia 6. Mas manda aí, Luiz, que qual que é o que vocês estavam querendo pôr na mesa.

  
  

### **01:06:37**

  

**Luiz Morais:** Perfeito. Eh, essa parte aqui, pessoal, só um contexto rápido, eh, envolve a migração do do novo ediquet de biometria para monep. Eh, nós já tínhamos discutido essa essa questão aqui em uma trad.

**Ronaldo Dias:** Eu vou

**Luiz Morais:** Inclusive, a opção mais viável na TRG seria essa daqui, esse caminão três. Eh, porém hoje a gente, eu pedindo a confirmação na dele, pessoal achou interessante falar novamente aqui dessa feature. Então, vamos lá com todos aqui. Hoje

**Renato Filippelli:** Mas É só desculpa,

**Luiz Morais:** o tá

**Renato Filippelli:** eu sou eu sou chato, eu sei. Tá gente, mas deixa eu só fazer uma provocação, Luiz, por favor. Que que a gente tá atacando aqui com base nas nossas próximas entregas,

**Luiz Morais:** Так.

**Renato Filippelli:** metas? Acho que é bom dar um passo para trás e não ir de fato no técnico, mas o que que isso habilita, sabe? Habilita para cliente, habilita para entregas de que a gente tá prevendo no rollout.

**Ronaldo Dias:** Acho que esse aqui é um caso mais de padronização, né? Porque acho que esses componentes ainda estavam no padrão antigo, né? Não sei se isso se isso resolve, por exemplo, alguns mecanismos que a gente tinha que fazer, acho que não, né?

  
  

### **01:07:58**

  

**Ronaldo Dias:** de fazer refresh depois,

**Luiz Morais:** Não, não.

**Ronaldo Dias:** esse tipo de coisas. Acho que não vai mudar nada,

**Luiz Morais:** A gente só se a gente quiser trazer o os widgets novos.

**Ronaldo Dias:** né?

**Mateus Alcova:** Eh, vamos lá, Luiz. Umas dúvidas já. Eu acho que você tá trazendo é a questão da biometria ter um link externo, certo? Eh, novo fluxo de autoe equity,

**Luiz Morais:** Isso

**Mateus Alcova:** em que momento o cliente eh precisa ter um link externo para ele fazer uma biometria ou

**Luiz Morais:** quando manda para WhatsApp.

**Mateus Alcova:** documentoscopia?

**Luiz Morais:** Eh, Auto equity não tem ainda o Isso não teria o que,

**Mateus Alcova:** Não teria isso ainda, né?

**Luiz Morais:** qual a situação? Por que o motivo que a gente tá trazendo isso paraa mesa? nós precisamos migrar, né, para o novo fluxo. Se nós não migrarmos, eh, aliás, se nós migrarmos e não resolvermos a via, nós vamos precisar manter componentes novos e legados, né? O fluxo atual é esse daqui, ó. ABU que até hoje só de Auto ETF e home, usam biometria via que vem pelo WhatsApp, batem nesse componente nosso e bate no MFE antigo de biometria.

  
  

### **01:08:59**

  

**Mateus Alcova:** Entendi.

**Luiz Morais:** Eh, aí o ideal pra gente não ter que manter esse componente antigo aqui, manter nos dois lugares, seria a gente já fazer esse shell, como a tinha conversado lá, já chamando pro novo. Então, tanto o o fluxo novo aqui de Aw já utilizaria esse MFE novo, ah, nós trocaríamos também para biometria pelink utilizar esse X novo e nós aposentaríamos de vez esse carinha aqui para não ter que ficar mantendo eh o repositório antigo. Então, a necessidade de tá trazendo essa mesa é pra gente não ter que estar mantendo mais o repositório antigo.

**Mateus Alcova:** Aham. Ó, eh, o que a gente tinha falado na trad lá e uma solução legal, cara, eh, visto que o link hoje e de biometria, ele tá linkando o o idgit antigo, que é o lega ali, certo? Eh, o que que a gente pode fazer por hora, por hora? visto que tudo é um microfrontend, a gente pode no na aplicação que faz o deploy e gera o link, a gente referencia o novo widget por hora. Então a gente não tem nenhum eh a gente pode ver ali as dependências novas, tá? Eh, mas por hora, o que que iria acontecer? ficaria com o repositório antigo ainda, só que ele não teria ele ele faria a o link geraria conforme o widget novo em outro repositório.

  
  

### **01:10:26**

  

**Mateus Alcova:** Não sei se se deu para entender, eh, porque, ó, vou vou enviar um link. Eh, os microfrontends eles são carregados, né, com base no system de S, né, que é o nosso resolver eh resolvedor de módulos no JavaScript ali. Então, cada microfront tem uma entrada com uma entrada dos assets e uma entrada do

**Luiz Morais:** Uhum.

**Mateus Alcova:** ciclo de vida com single spa que orquestra ali.

**Luiz Morais:** Mas dessa forma nós não precisaríamos manter o legado

**Mateus Alcova:** É só para gerar o link para ser possível mandar pr as pessoas e

**Luiz Morais:** ainda.

**Mateus Alcova:** com o novo widget não, entendeu? Você faria referência já ao novo widget, entendeu? Por hora. Aí depois a gente vê de trazer essa geração de link pro nosso novo, pra nossa nova arquitetura de Widgets. Não sei se deu para

**Luiz Morais:** Aí no caso batia bateria diretamente aqui. Não precisaria passar por um novo shell

**Gustavo Akira Uekita:** Eh, na na verdade era que o Mateus tá falando de a gente bater no antigo apps y

**Luiz Morais:** aqui.

**Mateus Alcova:** entender.

**Gustavo Akira Uekita:** tá? a gente vai passar para cá e depois a gente vai apontar pro biometric novo.

  
  

### **01:11:29**

  

**Luiz Morais:** Essa daqui aqui.

**Gustavo Akira Uekita:** Então,

**Luiz Morais:** Então seria esse caminho

**Gustavo Akira Uekita:** basicamente a gente mant a gente manteria o Y para gerar o link,

**Luiz Morais:** aqui.

**Gustavo Akira Uekita:** mas o a gente apontaria pro novo

**Mateus Alcova:** Isso, isso mesmo.

**Gustavo Akira Uekita:** widget.

**Luiz Morais:** Pronto.

**Mateus Alcova:** Vên as necessidades.

**Luiz Morais:** Seria esse caminho aqui,

**Mateus Alcova:** Exato.

**Luiz Morais:** ó.

**Mateus Alcova:** O laranja. Isso. Boa. É isso mesmo. Usaria o caminho laranja, visto que você viu, né, os assuntos que a gente falou aqui, tem muita coisa pra gente fazer ainda. Eh, talvez trazer uma complexidade agora de geral um indigate,

**Luiz Morais:** Uhum. Ah.

**Mateus Alcova:** ser possível subir uma app que gere único para ela. Agora, eh, talvez a gente possa deixar para depois para ver a melhor forma,

**Luiz Morais:** Se nós mesmo de trust fizermos isso daqui,

**Mateus Alcova:** sabe?

**Luiz Morais:** seria ruim,

**Mateus Alcova:** Ah, não,

**Luiz Morais:** professor,

**Mateus Alcova:** mas cara, talvez, tipo assim, a gente possa esperar, ver com calma, ver se é o caminho certo, se fazer mesmo, tipo, é mais por conta disso,

  
  

### **01:12:23**

  

**Luiz Morais:** tá?

**Mateus Alcova:** sabe? Eh,

**Luiz Morais:** Para evitar retrabalho,

**Mateus Alcova:** enquanto exatamente

**Luiz Morais:** né? Porque tá indefinido. Beleza?

**Ronaldo Dias:** É, esse link único é para aquela aquela questão da gente poder,

**Mateus Alcova:** M.

**Ronaldo Dias:** sei lá, ter um fluxo do garantidor com com LCK externo alguma coisa assim que a gente tá

**Luiz Morais:** Então,

**Ronaldo Dias:** falando de link aqui, gente,

**Gustavo Akira Uekita:** Eh,

**Ronaldo Dias:** só para eu pegar o fio da meada,

**Gustavo Akira Uekita:** não exatamente. A gente tá falando do link de biometria, quando, por exemplo, ah,

**Ronaldo Dias:** tá?

**Gustavo Akira Uekita:** você tem um fluxo que não tem uma experiência, né? Aí a B quer fazer um link para a pessoa só fazer uma biometria para enviar pro WhatsApp da pessoa ou por

**Ronaldo Dias:** Senta na jornada diretamente,

**Gustavo Akira Uekita:** SMS.

**Mateus Alcova:** Isso. Não. Vocês conseguem enviar um exemplo aí,

**Ronaldo Dias:** tá?

**Gustavo Akira Uekita:** Isso,

**Mateus Alcova:** Gustavo Luiz? Só para para os pessoal entender. Tipo, fica em trush no domínio de Trush, né?

**Gustavo Akira Uekita:** isso.

  
  

### **01:13:06**

  

**Mateus Alcova:** Lembro que já tinha sido enviado, cara.

**Gustavo Akira Uekita:** Да.

**Luiz Morais:** Posso mandar lá no canal porque demora alguns minutinhos para gerar aí lá no canal eu

**Mateus Alcova:** Não, mas é só para ver como ele é.

**Luiz Morais:** mando.

**Mateus Alcova:** Não quero clicar, é só para mostrar como é o link.

**Luiz Morais:** Deixa eu ver se tem algum aqui.

**Mateus Alcova:** Tipo, vê se tem no seu histórico aí alguma coisa.

**Luiz Morais:** Aqui, ó. Biometria via link.

**Mateus Alcova:** Isso.

**Luiz Morais:** Bate direto

**Mateus Alcova:** Ó lá, entendeu, Ronaldo?

**Luiz Morais:** aqui.

**Mateus Alcova:** Ele acessa com o Bill ID ali e ele já carrega o widget dele.

**Ronaldo Dias:** Sì.

**Mateus Alcova:** Só que a questão que ocorre aí,

**Luiz Morais:** Tá inspirado, mas vai aparecer isso.

**Ronaldo Dias:** Eu

**Mateus Alcova:** ele tá carregando o widget legado, entendeu? Vi o ID.

**Ronaldo Dias:** pensei a mesma

**Mateus Alcova:** Bom,

**Ronaldo Dias:** coisa.

**Mateus Alcova:** tá carregando. Ah, o Bill. Ah, verdade, eu falava de Bill. Muito bom, cara. Eh, ele tá carregando o Widgit legado. Eh, ou seja, o que que o Luiz tá querendo trazer?

  
  

### **01:13:53**

  

**Mateus Alcova:** Agora a gente tem o os eles já estão migrando pros novos widgets, né, na novas na nossa nova estrutura. Se eles começarem a colocar alterações ali, fates novas, eles vão ter que replicar em dois lugares por conta desse link.

**Luiz Morais:** Esse aqui é

**Mateus Alcova:** E aí, qual é a ideia?

**Ronaldo Dias:** Sim.

**Mateus Alcova:** Tipo,

**Luiz Morais:** aqui.

**Mateus Alcova:** mantém esse repositório legado, gerando esse link, só que na referência de montar o microfrontend lá, carrega o importmap, carrega o novo, oig nosso,

**Luiz Morais:** Beleza.

**Mateus Alcova:** entendeu?

**Luiz Morais:** A gente só desvia daqui, ó. aqui nesse nesse shell aqui que é o shell legado,

**Mateus Alcova:** Eh,

**Luiz Morais:** em vez de bater no mfeado, ele vai bater novo widgate,

**Mateus Alcova:** isso eh,

**Luiz Morais:** seria o caminho temporário,

**Mateus Alcova:** talvez só precisa ver o tipo, depois eu a gente pode abrir uma tradu eh o que muda no

**Luiz Morais:** né?

**Mateus Alcova:** nosso vídeo novo é o rede de dependências de bibliotecas externas, que aí vocês vão ter que preencher todas elas.

**Luiz Morais:** É a questão da autenticação também, entendeu? É por isso que a gente tava até querendo já se livrar desse carinho aqui, porque o que acontece no legado para ir pro novo tem a questão da autenticação, tem a a questão de esse arreio que você falou, então os contratos mudam um pouquinho e aí a gente teria que ficar fazendo

  
  

### **01:15:05**

  

**Mateus Alcova:** Uhum.

**Luiz Morais:** eh features eh aqui around nesse carinha aqui. Além disso, tem diferenças de leções.

**Mateus Alcova:** Entendi.

**Luiz Morais:** que pode ter algumas ativas.

**Ronaldo Dias:** Так.

**Luiz Morais:** Por isso que a gente queria se livrar de vez desse cara aqui, se fosse possível, entendeu? Por isso até que eu coloquei como melhor caminho para evitar todo esse trabalho agora e é trabalho futuro de migração.

**Mateus Alcova:** Uhum.

**Ronaldo Dias:** Tá, mas galera,

**Luiz Morais:** M.

**Ronaldo Dias:** acho que vendo um ponto aqui, um pouco da provocação até do Renato, tá? Acho que talvez aqui vale mais até eu provocar o Gui, mas só para botar vocês no mesmo passo aqui. É essa feature da gente poder gerar um link standalone, digamos assim, pr pra biometria, ela me parece interessante pensando em uma operação em que a gente tenha o comercial, né, o time comercial atuando, porque eu vejo, sei lá, eles, ah, gera um link e manda pro cliente fazer a biometria e para um cenário de garantidor, talvez alguma coisa assim que a gente Ah,

**Luiz Morais:** é usada aqui nessas duas PU, viu?

**Ronaldo Dias:** mas usa na esteira antiga, né,

**Luiz Morais:** Tá é não antiga,

**Ronaldo Dias:** onde a gente tem atuação comercial,

**Gustavo Akira Uekita:** SP

  
  

### **01:16:19**

  

**Luiz Morais:** não

**Ronaldo Dias:** tá? Eh,

**Luiz Morais:** tira

**Ronaldo Dias:** se a gente for pensar só pela esteira nova, o valor talvez venha quando a gente tiver esses dois fluxos.

**Luiz Morais:** e não,

**Ronaldo Dias:** Mas talvez o ponto aqui é,

**Luiz Morais:** para esteira nova não tem necessidade não.

**Ronaldo Dias:** talvez é mais uma evolução para quem já tá rodando,

**Luiz Morais:** O ponto é mais mesmo a gente não ficar mantendo dois dois monorrepos,

**Ronaldo Dias:** né?

**Luiz Morais:** entendeu?

**Ronaldo Dias:** Tá, entendi.

**Luiz Morais:** Mas eh vocês vem então um grande eh problema em ficar fazendo o feature aqui com essa

**Ronaldo Dias:** Ja.

**Luiz Morais:** toda essa indefinição. seria o melhor caminho fazer essa daqui ou depois que a gente conversou agora sobre a diferença de contrato, a diferença de versões, vocês vê mais sentido acelerar isso daqui.

**Gustavo Bertolino:** Cara, eu acho que se fosse mexer em alguma coisa já mexeria da maneira menos eh eh que tenha menos convivência possível, né? Tipo, se você falou que, ah, tem a parte de autorização que se manter o legado, vou ter que ficar ficar fazendo duas vezes, eu já reapontaria para para esse para essa estrutura nova.

**Luiz Morais:** É isso, né?

**Gustavo Bertolino:** É, agora

**Luiz Morais:** E o que vocês acham da gente fazer um inource aqui?

  
  

### **01:17:23**

  

**Luiz Morais:** Aí a gente subir um ch desse e mandar o PR aí, ver se vocês aprovam. Se vocês aprovar, tá? resolvido aqui. A gente já apusenta o legado, a gente tá fazendo fixo em dois lugares, tá esse trabalho todo. O trabalho que a gente poderia fazer aqui para habilitar esse caminho pode ser o mesmo trabalho já de criar um novo caminho

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** definitivo.

**Gustavo Akira Uekita:** mas assim, eh, isso seria outra épico, né, dois, a gente ainda tem que terminar os testes aqui de documentoscopia e biometria do novo edit e depois a gente teria isso separado. Então, até entendo que tem um tempinho ainda para decidir essas coisas,

**Luiz Morais:** Iso.

**Gustavo Akira Uekita:** essa essa decisão assim, porque eu concordo que ficar fazendo mudanças no antigo que a gente vai ter que mudar, migrar pro novo uma hora seria ruim, mas também o retrabalho de tomar uma decisão que depois a gente também pode mudar é ruim também. Então,

**Mateus Alcova:** É, talvez ir pro caminho laranja ali fazer uma poqu que por hora,

**Gustavo Akira Uekita:** M.

**Mateus Alcova:** só para ver o que o que sai. E e a gente já conversa via que em alguma na mesma trad que já tinha

  
  

### **01:18:23**

  

**Luiz Morais:** Eu

**Mateus Alcova:** aberto sobre isso aí, né? reforça lá o que seria ideal, o caminho ideal para para seguir.

**Luiz Morais:** não fico muito feliz no caminhão laranja devido do retrabalho, mas como vocês que são do orquestrador aí, vocês acham que também não é um bom momento para seguir por esse caminho. Então, acho que é bom seguir, talvez, como ara tá citando aí, simplesmente a gente postergar um pouquinho aí, talvez daqui a uma semana ou duas a gente volta a conversar com vocês, ver se vocês já tem uma definição sobre isso. Enquanto isso aí a gente se volta para outras demandas para evitar retrabalho. Eh, e por agora só adiar. a gente já tá meio que alinhado sobre as duas opções, né? Aí quando a gente se esgotar aqui as demandas que a gente pode ir focando, a gente volta a conversar de novo. E a depender o caminho mais eh viável e de preferência definitiva, a gente vai a gente vai preferir, se não a gente continua por esse caminho lá na agenda. Então por agora acho que por agora acho que fechou, né? Beleza?

**Ronaldo Dias:** Boa.

**Gustavo Bertolino:** Boa.

**Ronaldo Dias:** Tinha um outro ponto também ou Ah,

**Luiz Morais:** É o outro.

  
  

### **01:19:51**

  

**Ronaldo Dias:** tem boa que você não tinha falado dois,

**Gustavo Bertolino:** Вот.

**Luiz Morais:** Tem o outro ponto que a gente começou mais cedo também,

**Ronaldo Dias:** né?

**Luiz Morais:** deixa eu colocar na tela inteira aqui, que era sobre eh isso daí também vai acabar sendo relacionado à migração do novo widget. E aí, se vocês até verem, ok, vamos fazer a mesma coisa, só dar um tempo, qualquer coisa vocês falam, tá? Mas seria sobre a possibilidade de a gente colocar um rollout gradual por flag, por exemplo, 10% no etcet novo para ir experimentando ele. Pela manhã a gente conversou sobre algumas opções,

**Mateus Alcova:** M.

**Luiz Morais:** como colocar o flag no eh no web, na fronte, também sobre o back. Eu vi que eu analisei também aqui sobre uma opção do flagif. Eh, ser, na verdade, a questão que eu tá desatualizada aqui, ser por trust mesmo. No fluxo atual, eh, tem um ponto que o customer de web, ele vai injetar o uma parte lá que chama o biometric injection. Nesse use mutation ele faz mostrar aqui, ó, ele aqui mutation, ele vai chamar o cliente do o pf tudo que ele vai fazer o start biométric anal passando, ele vai acabar passando pelo BFF.

  
  

### **01:21:25**

  

**Luiz Morais:** BFF ele vai acabar passando por autoepans que vai bater lá em trust. Nós poderíamos colocar flag aqui, trust, inclusive point já consulta algumas flags já provide, etc. A gente poderia colocar flag aqui para decidir se é o novo ou se é o legado aqui e vai acabar devolvendo essa resposta pro mesmo ponto aqui. Voltando para no web, para esse caminho poucos já existe. E esse ponto já tendo essa resposta é um ponto antes da de injetar o o idget. Hoje aqui ele já tem até uma slag manual que a gente colocou para teste para ver se tá brilado novo. Se tiver ele já injeta o novo, senão ele injeta o MFE antigo. E aí, o que vocês acham desse fluxo a gente fazer isso? Porque me pareceu a opção que mais equilibra separação de domínio, segurança e performance, porque segurança já tá tá lá embaixo já encapsulando todas essas questões de autenticação e tudo. A performance também não vamos ficar criando requisições novas só para isso. E a separação de domínio também porque essa flag se a gente vai usar um novo ou antigo, só que a gente vai saber é trust mesmo. Que vocês acham?

**Renato Filippelli:** Fiquei na dúvida do que que o que que a gente tá derivando pro pro A, pro cenário A e pro cenário B.

  
  

### **01:22:51**

  

**Luiz Morais:** O idgat novo e o gat antigo.

**Renato Filippelli:** Mas porque a gente a gente precisa fazer isso?

**Luiz Morais:** Nós estamos para não soltar de vez, né?

**Renato Filippelli:** Eu acho que isso não é problema,

**Luiz Morais:** A outra opção seria a gente soltar de vez.

**Renato Filippelli:** pelo menos por enquanto,

**Luiz Morais:** Não teria problema porque o fluxo tá pequeno,

**Renato Filippelli:** porque a gente exato,

**Luiz Morais:** né?

**Renato Filippelli:** se a gente garantir pelo menos nos testes,

**Luiz Morais:** Melhor então.

**Renato Filippelli:** não,

**Luiz Morais:** Boa,

**Renato Filippelli:** a gente não precisa nesse momento pensar nisso, sabe?

**Luiz Morais:** boa.

**Renato Filippelli:** Talvez para umas próximas evoluções.

**Luiz Morais:** Então só só ligar, né?

**Renato Filippelli:** É,

**Luiz Morais:** Então,

**Renato Filippelli:** aí o que o que acho que válido é a gente sempre fazer o teste alinhando com design ali para ver se tá tudo todos os processos rodando eh como esperado, sabe?

**Mateus Alcova:** sobre testes. Eh, no CJ web tem um teste end, onde dá para dá para executar ali e ver em tempo de dev, você precisa subir em stage antes, tá? Alteração. E só que biometria é o único trange, infelizmente, que eu só espero carregar o widget e aí eu passo o step por baixo dos panos mesmo, porque não tem como criar um itend para isso, né?

  
  

### **01:23:52**

  

**Mateus Alcova:** Eh, então talvez você possa usar ele e criar até e chegar até lá e cortar a execução e começar de forma manual

**Luiz Morais:** Faço end aqui, ó.

**Mateus Alcova:** dali.

**Luiz Morais:** Eu faço uma flag no na URL e aí ele habilita.

**Mateus Alcova:** Não, eu digo passando pelo usuário,

**Luiz Morais:** Procurar teste manual,

**Mateus Alcova:** né? Passando pelo usuário mesmo,

**Luiz Morais:** não é?

**Mateus Alcova:** Luiz.

**Luiz Morais:** Para passando pelo usuário aí,

**Mateus Alcova:** Aham.

**Luiz Morais:** como seria? A gente já liberaria de três pro usuário e acompanharia?

**Mateus Alcova:** Isso você libera, você libera em stage sem essas condicionais. Ah,

**Luiz Morais:** Eh, em produção a gente teria que mandar um deploy,

**Mateus Alcova:** e aí você

**Luiz Morais:** né, para ficar ligando,

**Mateus Alcova:** eh se quem no Renato comentou,

**Luiz Morais:** ligando.

**Mateus Alcova:** se stage funcional, você já pode enviar paraa produção, tipo, não precisaria ficar criando bfrucações, eu diria. Ne.

**Luiz Morais:** Perfeito. Então, tá resolvido. Ficou menos custoso ainda. Maravilha. Mais

**Renato Filippelli:** É,

  
  

### **01:24:50**

  

**Gustavo Bertolino:** É, é agora

**Renato Filippelli:** eu acho que cenários de teste AB eles são importantes pro para alguns cenários,

**Luiz Morais:** um.

**Renato Filippelli:** né? Não, como a gente tá com a gente está pensando aí na numa chamada de componente um pouco mais macro, talvez se você, se a gente precisar fazer alguma um teste AB, seria mais interno de trust, por exemplo, chamar biometria A ou fornecedor A, fornecedor B, mas da parte de quem tá do cliente, né, eu não vejo isso eh necessário porque ou vai ou racha. Acho que é mais nesse sentido, tem que ir mesmo e a gente tem que fazer de tudo para ir, né?

**Luiz Morais:** Es o motivo que poderia ter, porque a gente, por exemplo, utilizamos eh SDC que são des fornecedores externos e tudo. A migração envolveu muito código, eh muito código BFF de de fronte e de tudo. Seria mais essa essa precaução para caso algum fluxo não óbvio, ele tivesse algum tipo de até mesmo bug e a gente vê com um volume menor. Ear essa

**Ronaldo Dias:** Dependendo time,

**Luiz Morais:** motivação.

**Ronaldo Dias:** gente, acho que aqui vem um pouco do time das coisas. A gente quer pisar no acelerador, mas por enquanto a gente já tá com uma volumetria muito pequena.

  
  

### **01:26:08**

  

**Ronaldo Dias:** Então, se a gente for até ligar um teste ver,

**Luiz Morais:** Então vina,

**Ronaldo Dias:** pode ser que a gente fique com um charm muito muito pequeno e não consiga ver. Eh,

**Luiz Morais:** então já tá pequeno então,

**Ronaldo Dias:** o ponto é, talvez semana que vem,

**Luiz Morais:** né?

**Ronaldo Dias:** se a gente tirar o o new account, né, não sei quanto todo mundo tá par desse ponto, a gente tá para tirar o filtro do new account. Eh, na PQ deve vir umas três vezes mais leads paraa esteira do que vem hoje, o que não significa tanta gente assim, tá? A gente vai sair de 150 para uns 600, 700 L, vai no máximo. E ainda tem as elegibilidades que aí vai, vamos ver como é que vai se comportar depois do que a gente subia, eh, provavelmente, sei lá, amanhã ou quarta ali, né, do que a gente desenvolveu os novos componentes. Então, disso tem que escolher proposta e avançar. Então, só só ver esse esforço porque dependendo do timing, pode ser que a gente coloque no ar ainda com volume pequeno. Se a gente for avançar um pouco mais no desenvolvimento, aí eu acho que é super válido, porque realmente pode ter mais gente passando, tá?

**Luiz Morais:** Boa. Então, já que a volumetria tá pequena ainda, então faz sentido a gente simplesmente trocar 100%, monitorar, ver se a a taxa de conversão impacta.

  
  

### **01:27:15**

  

**Luiz Morais:** Se impactar, a gente vai para esse outro plano aí. Senão, a gente só segue, né?

**Ronaldo Dias:** Eu acho que sim, porque tem dia que passa dois leads, gente, em biometria na Estera nova. Então, se a gente colocar, tem que ser um 50% pra gente pegar M.

**Gustavo Bertolino:** Eh, eu tenho uma tem uma dúvida aí sobre esse fluxo.

**Luiz Morais:** Maravilha.

**Gustavo Bertolino:** Luiz, você falou de bater em autoequit para então buscar a flag pela abstração dele, né?

**Luiz Morais:** Isso seria hoje ele vai, independente de vários, abstraindo, simplificando muito, ele vai bater no end point de biometria. Aí seria esse próprio end point ele já lê essa flag se usa o o widget novo ou antigo.

**Gustavo Bertolino:** Tá, mas por exemplo, ele passa por autoe equity inevitavelmente. É isso que você tá falando, essa

**Luiz Morais:** É passa, passa pro web,

**Gustavo Bertolino:** chamada

**Luiz Morais:** depois no BFF, depois passa no Lance ver aqui de novo.

**Gustavo Bertolino:** por porque se passa por auto porque se passa por autoecit,

**Luiz Morais:** Auto

**Gustavo Bertolino:** beleza. Aí como ele já tem abstração lá de chamar flag,

**Luiz Morais:** Lance.

**Gustavo Bertolino:** tudo bem.

  
  

### **01:28:27**

  

**Gustavo Bertolino:** Mas se fosse alguma coisa especificamente só pro front, né, para esse teste AB aí de telas, talvez o front ter no BFF dele já alguma abstração para buscar direto no Flagmith, né?

**Luiz Morais:** É, mas aí teria requisições a mais, né? seria, seria um fluxo mais simples, teria um curso maior de performance e a gente talvez tivesse que criar

**Gustavo Bertolino:** อ

**Luiz Morais:** mais coisas, a gente teria que criar instalar liba, que não tem, pode acabar sendo mais custoso. Hoje o end, esse mesmo endulta o flagm para saber, por exemplo, se é o provider da um docerado. Aí é fácil a gente injetar um FAD e também chamar essa outra aqui. Bem

**Gustavo Bertolino:** Tá, entendi.

**Luiz Morais:** pequeno.

**Renato Filippelli:** Mas eu entendi que a gente não vai fazer isso, né?

**Luiz Morais:** Não,

**Renato Filippelli:** Tá bom.

**Luiz Morais:** Ronaldo levantou.

**Ronaldo Dias:** Boa, gente. Eu só vou mudar de assunto, só fazer uma pergunta rapidinho, porque eu preciso fugir aqui para focar numas paradas aqui para amanhã. Eh, galera, acho que talvez o Kiddo tá mais a trad ali. A gente teve algum retorno do Autovist ou a última mensagem foi aquele e-mail mesmo que eles mandaram à tarde falando que até o fim do dia dava um retorno?

**Thiago Kido:** Eh, para mim foi a última resposta que eu tive deles.

**Ronaldo Dias:** Eu acho resposta boa. Coisas vou deixar das 5 horas que eu acho que já podemos considerar um limear aí do fim do dia. Aí eu já dou uma cobrada de novo lá. Então era mais para confirmar.

**Gustavo Bertolino:** Over

**Thiago Kido:** Beleza.

**Ronaldo Dias:** Belê gente? Ajudem algo mais aqui que senão eu preciso fugir para dar uma focada. Eu preciso fechar uns materiais aí para amanhã. Pode ser. Alguém precisa de algum de mim? Senão, tô bom.

**Gustavo Bertolino:** aqui. aqui. OK,

**Ronaldo Dias:** Então, valeu,

**Gustavo Bertolino:** cara.

**Ronaldo Dias:** gente. Falou. M.

**Renato Filippelli:** Valeu,

**Luiz Morais:** M.

**Mateus Alcova:** Acho que é isso então, né,

**Luiz Morais:** Olha,

**Mateus Alcova:** galera?

**Renato Filippelli:** segundou.

**Gustavo Bertolino:** Beleza, valeu.

**Gustavo Akira Uekita:** Não,

**Mateus Alcova:** Beleza. Valeu, galera. Yeah.

**Gustavo Akira Uekita:** pessoal.

**Luiz Morais:** pessoal.

  
  

### **A transcrição foi encerrada após 01:30:36**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr