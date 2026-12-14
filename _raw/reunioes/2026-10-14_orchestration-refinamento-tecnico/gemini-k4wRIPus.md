# **ð Observações**  

 out. 14, 2026

## **\[Orchestration\] Refinamento Técnico**

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Mariana Munari](mailto:mariana.sampaio@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [~~Raul Sobota~~](mailto:raul.sobota@creditas.com) [~~Ronaldo Dias~~](mailto:ronaldo.dias@creditas.com) [~~Thiago Kido~~](mailto:thiago.kido@creditas.com) [~~Naionara Ramos De Maceda~~](mailto:naionara.maceda@creditas.com)

Anexos [\[Orchestration\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=MzVmMDVzNWJycmk0YnAxanNjdm9tNjBlNG5fMjAyNjEwMTRUMTcwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

  
  

### **Resumo**

Reunião abordou jornada do garantidor com foco na conversão e alinhamento técnico.  
  
**Jornada do Garantidor**  
Iniciativa visa elevar conversão em 7 pontos percentuais com isenção de renda e novos fluxos cadastrais.  
  
**Fluxo Operacional e Integração**  
Mapeamento no Miro dividiu responsabilidades e definiu links externos para biometria e validação.  
  
**Formalização e Análise**  
Decidido criar tarefa manual para validar dados de residência e vínculo do garantidor.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Validacao pendente do nome da mae** A necessidade do nome da mae do garantidor sera tratada provisoriamente como dispensavel ate confirmacao.
  - **Definicao sobre envio de documentos do garantidor** A viabilidade do proponente principal enviar documentos do garantidor esta pendente de aprovacao do risco.
  - **Centralização da política de análise do garantidor** A proposta de centralizar a validação na política de garantidor gerando tarefa manual separada foi debatida, mas ficou pendente de validação com a equipe de formalização.

  

## **Alinhada**

  - **Adocao de fluxo manual para o garantidor** O fluxo da jornada do garantidor sera implementado inicialmente de forma manual pelo time comercial.
  - **Momento da politica de isencao de residencia** A politica de isencao de residencia sera executada imediatamente apos a criacao da pessoa do garantidor.
  - **Coleta manual de documentos via backoffice** A coleta de documentos do garantidor ocorrera manualmente via backoffice com reducao de escopo inicial.
  - **Disponibilização dos dados do garantidor na ficha** Ficou alinhado que os dados do garantidor devem permanecer disponíveis na aba de participantes da ficha para que não sejam ocultados após a conclusão da tarefa.
  - **Criação de tarefa spike para o épico do garantidor** Ficou alinhado que será criada uma tarefa spike de discovery no épico do garantidor para dar início ao refinamento técnico.
  - **Paralelização das entregas de crédito e garantidor** Foi estabelecida a diretriz estratégica de paralelizar a execução da análise de crédito com o desenvolvimento do tema do garantidor.

  
  

### **Próximas etapas**

  - \[Tatiana Nogueira\] Validar envio de documentos: Confirmar com a equipe de risco se o proponente principal pode enviar os documentos de identidade e comprovante de residência do garantidor ou se o próprio garantidor deve fazê-lo.
  - \[Tatiana Nogueira\] Verificar contato de verificação: Verificar com Adriele se o contato comercial realiza alguma verificação ou se essa tarefa é exclusiva do time de formalização.
  - \[Tatiana Nogueira\] Consultar restrição de política: Confirmar com Fernando se existe alguma restrição de política para um garantidor que já atua como tal em outro produto.
  - \[Erika Miwa Takahama\] Ajustar fluxo de formalização: Avaliar se é necessário ajustar o fluxo do diagrama para refletir que as verificações de formalização ocorrem apenas ao final do processo.
  - \[Erika Miwa Takahama\] Validar Fluxo Politicas: Validar com o pessoal de risco e motores se a política de garantidor deve ser executada antes ou depois da política de contrato.
  - \[Erika Miwa Takahama\] Definir Know Your Customer: Consultar o time de risco sobre a integração da política de Know Your Customer do garantidor dentro da política de garantidor ou se ela deve ser mantida como uma etapa separada.
  - \[Erika Miwa Takahama\] Automatizar Assinatura: Validar com Tati se o envio de links para assinatura do garantidor pode ser automatizado no sistema.
  - \[Erika Miwa Takahama\] Atualizar Figma: Ajustar o fluxo no Figma para incluir as correções discutidas sobre as tarefas de garantidor e validações.
  - \[Erika Miwa Takahama\] Alinhar dúvidas de negócio: Validar as incertezas sobre o fluxo do garantidor com a Tati e a equipe de negócios.
  - \[Erika Miwa Takahama\] Validar análise de formalização: Confirmar com o time de formalização como a análise do garantidor será executada e se ela deve ser separada da análise do solicitante.
  - \[O grupo\] Criar Spike de Discovery: Realizar a tarefa de discovery para mapear as etapas técnicas necessárias e o funcionamento do orquestrador no épico do garantidor.
  - \[Erika Miwa Takahama\] Alinhar validação automática: Verificar com o Gui e outros responsáveis a viabilidade de realizar a validação automática dos documentos de vínculo.

  
  

### **Detalhes**

  - **Problema Técnico Inicial com o Pix**: Mateus Alcova e Marcelo Rodrigues (Marcelinho) relataram uma falha inédita de alta indisponibilidade relacionada à validação bancária via fornecedor externo Netrin, utilizada para enviar um centavo e validar contas em operações via Pix. O problema foi solucionado com sucesso pela equipe técnica, conforme atestado por Mateus Alcova.
  - **Contexto e Relevância da Jornada do Garantidor em Auto Equity**: Tatiana Nogueira apresentou a iniciativa voltada para a jornada de garantidores (perfil não proprietário) na modalidade de empréstimo com garantia de veículo, destacando que esse segmento representa 24,8% dos leads de auto equity. A inclusão desse perfil visa elevar a taxa de conversão em 7 pontos percentuais, passando dos atuais 4,5% para 6,9%, igualando o patamar da esteira atual.
  - **Requisitos Cadastrais e Isenções para o Garantidor**: Tatiana Nogueira pontuou que o perfil do garantidor não exige comprovação de renda, análise de crédito, autorização do Banco Central ou ATP. No entanto, são exigidos dados cadastrais (nome, CPF, data de nascimento, e-mail, telefone, endereço e nome da mãe), biometria, documento de identidade, comprovante de vínculo e, condicionalmente, comprovante de residência caso o endereço seja divergente e a política de isenção resulte em negação.
  - **Fluxo Manual Inicial e Coleta de Dados pelo Comercial**: Tatiana Nogueira e Renan Santos descreveram que o fluxo será inicialmente manual, com a equipe comercial abrindo uma tarefa para coletar os dados cadastrais do garantidor junto ao proponente principal. Uma aba exclusiva para o garantidor será disponibilizada no visualizador de dados cadastrais (LAPS), permitindo o avanço das validações.
  - **Aplicação da Política de Isenção de Residência**: Gustavo Bertolino, Tatiana Nogueira e Renan Santos discutiram o momento de execução da política de isenção de comprovante de residência para o garantidor, que deve rodar em paralelo após a criação inicial da pessoa no sistema. Ficou alinhado que se a política aprovar a isenção, o envio do documento de residência é dispensado, caso contrário, a tarefa de solicitação é gerada.
  - **Interferência de Garantidores em Outros Produtos**: Gustavo Bertolino levantou dúvidas sobre o impacto de um cliente atuar como garantidor em diferentes operações, gerando debate com Marcelo Rodrigues (Marcelinho) e Renan Santos sobre comprometimento de ativos e reestruturação de dívidas. Vinicius Rodrigues esclareceu que a esteira antiga já contempla devedores solidários que solicitam novos empréstimos com o mesmo veículo, quitando a dívida anterior e iniciando um novo ciclo como solicitante principal.
  - **Mapeamento Detalhado do Fluxo Operacional no Miro**: Erika Miwa Takahama apresentou o mapeamento detalhado da jornada no Miro, dividindo as responsabilidades entre solicitante, garantidor, sistemas automatizados, equipe comercial e formalização. O processo envolve etapas encadeadas desde a identificação do não proprietário na tela de oferta até a coleta de documentos no backoffice.
  - **Diferenciação entre Contatos Comerciais e de Formalização**: Renan Santos, Vinicius Rodrigues e Erika Miwa Takahama debateram a utilidade dos contatos telefônicos realizados pela equipe comercial para coleta de dados em contraponto aos contatos da formalização. Identificou-se que a formalização atua prioritariamente na validação de identidade e prevenção a fraudes, embora os mecanismos automatizados de biometria e documentoscopia na nova esteira exijam reavaliação sobre a necessidade dessas ligações.
  - **Modalidades de Envio de Documentos do Garantidor**: Renan Santos e Erika Miwa Takahama analisaram se o proponente principal pode enviar os documentos do garantidor ou se o contato deve ser feito diretamente com o garantidor. Constatou-se que, com exceção da biometria facial, o envio de documentos cadastrais por intermédio do solicitante pode agilizar o processo comercial, dependendo da preferência operacional.
  - **Tratamento de Erros e Exceções na Validação de Residência**: Renan Santos e Erika Miwa Takahama abordaram os cenários de falha na integração com fornecedores externos durante a execução da política de isenção de residência. Ficou pontuado que, em caso de instabilidade prolongada, o processo exigirá o pedido padrão do comprovante de residência para garantir a conformidade regulatória.
  - **Restrições de Acesso ao Autoatendimento pelo Garantidor**: Renan Santos esclareceu que o garantidor não possui uma conta autenticada na aplicação, inviabilizando o acesso direto ao portal de autoatendimento. Por essa razão, a arquitetura adotou o modelo de backoffice operado pela equipe interna, complementado por links externos para validações específicas.
  - **Geração de Links Externos para Biometria**: Renan Santos e Mateus Alcova detalharam que a coleta da biometria do garantidor opera por meio de um link externo não autenticado gerado automaticamente pelo sistema, replicando a lógica de intenção de biometria já utilizada por assistentes virtuais de inteligência artificial.
  - **Definição do Momento de Execução da Política do Garantidor**: Erika Miwa Takahama, Renan Santos e Gustavo Bertolino discutiram se a política de validação do garantidor deve ser executada antes ou depois de o solicitante finalizar sua parte na esteira. O grupo ponderou entre o custo operacional de rodar políticas antecipadamente para clientes engajados versus o risco de atrasar o retorno e prejudicar a taxa de conversão.
  - **Integração do Know Your Customer para o Garantidor**: Renan Santos, Erika Miwa Takahama e Gustavo Bertolino avaliaram a necessidade de incorporar a validação Know Your Customer diretamente na política do garantidor ou mantê-la como uma etapa separada próxima à formalização. Ficou decidido que Erika Miwa Takahama consultará as áreas de risco e crédito para definir o formato de implementação.
  - **Funcionalidade de Assinatura de Contratos e Envio de Links**: Erika Miwa Takahama, Vinicius Rodrigues e Renan Santos discutiram a nova funcionalidade de contratos com assinatura manuscrita na tela e autenticação por SMS ou e-mail. O grupo concordou que, embora o preenchimento possa ser auxiliado pelo backoffice, o envio dos links de assinatura para o garantidor deve ocorrer de forma automatizada pela esteira.
  - **Telefone do Garantidor na Ficha de Atendimento**: Mateus Alcova questionou como a equipe comercial entraria em contato com o solicitante caso a proposta possua um garantidor e o número de telefone não esteja validado por senha de uso único (\*OTP\*). Renan Santos esclareceu que a equipe utilizará o telefone pessoal informado pelo cliente na ficha do formulário de lead (\*lead form\*), embora o cadastro possa conter outros números acessíveis na aba de dados pessoais. Renan Santos identificou a necessidade de incluir uma aba específica de dados do garantidor no Figma para evitar que a informação seja perdida após a conclusão da tarefa.
  - **Gravação e Armazenamento de Áudio de Chamadas**: Mateus Alcova levantou dúvidas sobre o processo de gravação e upload de áudio das conversas. Renan Santos e Marcelo Rodrigues (Marcelinho) explicaram que as ligações são gravadas e os arquivos devem ser baixados e enviados manualmente para o backoffice da conversa. Marcelo Rodrigues (Marcelinho) e Erika Miwa Takahama detalharam que na esteira antiga os arquivos são salvos de forma duplicada em um S3 do core e no repositório de arquivos (\*documents\*). Vinicius Rodrigues esclareceu que, por utilizar o S3, o navegador web transforma o arquivo automaticamente em uma barra de reprodução de áudio, permitindo que a equipe ouça o conteúdo online na interface.
  - **Centralização e Análise Manual da Formalização do Garantidor**: Marcelo Rodrigues (Marcelinho) e Renan Santos discutiram se a validação do garantidor deve passar por uma análise automática na política de contrato ou cair em análise manual. Gustavo Bertolino sugeriu centralizar a análise na política do garantidor com a geração de uma tarefa manual para escuta do áudio, em vez de repassar para a política de contrato. Erika Miwa Takahama ponderou sobre a separação das tarefas de formalização entre solicitante e garantidor e o impacto na análise do grau de parentesco. Renan Santos concluiu que haverá uma tarefa manual para validar dados de residência e vínculo, enquanto a validação formal completa ocorrerá na política de contrato.
  - **Próximos Passos e Planejamento de Spikes de Discovery**: Renan Santos definiu os próximos passos, indicando que Erika Miwa Takahama alinhará as dúvidas de negócio com Tati e a área de negócios, enquanto a equipe técnica iniciará uma tarefa do tipo \*spike\* de discovery para desenhar as novas etapas e a validação do orquestrador. Renan Santos orientou a desconsiderar rascunhos anteriores e focar no documento do Miro para levantar as etapas necessárias e a forma como o orquestrador lidará com o fluxo.
  - **Dependências Técnicas e Integração com Trust para Documentoscopia e Biometria**: Renan Santos e Vinicius Rodrigues discutiram as dependências técnicas com a Trust para documentoscopia, biometria e comprovante de residência. Vinicius Rodrigues confirmou que a estrutura de intenção é a mesma e utiliza a identificação de pessoa (\*person ID\*), permitindo gerar biometrias e documentoscopias sem dependências de novos desenvolvimentos na Trust. Renan Santos apontou que será necessário garantir a associação correta do documento de vínculo do garantidor na aba de documentos e avaliar a necessidade de validações automáticas adicionais contra fraudes no futuro.
  - **Execução Paralela do Tema do Garantidor e Análise de Crédito**: Renan Santos destacou a estratégia de paralelizar o tema do garantidor com a análise de crédito, ressaltando que o fluxo do garantidor é mais complexo e envolve mais etapas e pessoas. Renan Santos lembrou à equipe que estão na primeira quinzena do último trimestre (\*quarter\*), exigindo foco nas entregas e na execução simultânea de até três frentes menores em paralelo com as principais entregas (\*builders\*).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=KhUH6_pqBMVGPkkkie45DxIVOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis