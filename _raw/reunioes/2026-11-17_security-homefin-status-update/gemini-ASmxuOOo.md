# **ð Observações**  

 nov. 17, 2026

## **Security HomeFin - status update**

convidado [Lya Fantoni Oliveira](mailto:lya.fantoni@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Daniel Ricci](mailto:daniel.ricci@creditas.com.br) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Heron Ghellere Slovinski](mailto:heron.slovinski@creditas.com) [Leandro Varella Tocachelis](mailto:leandro.tocachelis@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com) [Thyago Ranzula Nemeth](mailto:thyago.nemeth@creditas.com) [Lucas Roberto De Souza Silva](mailto:lucas.roberto@creditas.com) [Fonseca](mailto:mateus.fonseca@creditas.com) [Willian Dos Reis](mailto:willian.reis@creditas.com) [Matheus Albarello](mailto:matheus.albarello@creditas.com)

Anexos [Security HomeFin - status update](https://calendar.google.com/calendar/event?eid=Z2poNXBwZGg3NTZjbXJ2cXMxYzhoYzRrdXMgbHlhLmZhbnRvbmlAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1GPFLRa5ACfDzKAGDM623UBxDxr-RSBB1ctZASmxuOOo/edit?usp=drive_web&tab=t.xci5f38tv65) 

  
  

### **Resumo**

Revisão de incidentes de segurança com foco na mitigação de vulnerabilidades e restabelecimento de serviços  
  
**Atualização de Banco Dados**  
Scripts serão gerados para validação prévia das atualizações de segurança no banco de dados. A execução destas atualizações ocorrerá de forma isolada entre os responsáveis técnicos.  
  
**Mitigação de Webhook Forjado**  
A verificação de assinatura foi implementada imediatamente nos chamados do gancho da web. Segredos inseridos no código foram eliminados em favor de variáveis de ambiente obrigatórias.  
  
**Retorno dos Serviços Técnicos**  
A equipe focou na execução de mitigações técnicas para viabilizar o retorno seguro dos sistemas. Lucas Roberto De Souza Silva foi realocado para o grupo de suporte técnico.

  
  

### **Decisões**

## **Alinhada**

  - **Redução de prioridade de grants** O grupo concordou em diminuir a prioridade e segurar a execução de reduzir os grants dos usuários do banco para o mínimo necessário até ver a necessidade real.
  - **Retenção de snapshot do banco** O grupo concordou em reter um snapshot do banco em vez de alterar a configuração de retenção de logs de aplicações.
  - **Mitigação com verificação de assinatura** O grupo alinhou que a mitigação para o web hook forjado da Twilio é conferir a assinatura Hmac da chamada.
  - **Remoção de item de sistema limpo** O grupo decidiu remover o item sobre manter o sistema comprovadamente limpo, pois partia da premissa incorreta de persistência do atacante.
  - **Alocação do Lucas e checkpoint** O grupo concordou em puxar o Lucas para o time de resposta à emergência e realizar um checkpoint de status às 18h30.

  
  

### **Próximas etapas**

  - \[Thyago Ranzula Nemeth\] Rotacionar credenciais: Executar a rotação dos três segredos do Credit Integration, conforme discutido.
  - \[Thyago Ranzula Nemeth, Heron Ghellere Slovinski\] Rotacionar chave JWT: Realizar o processo de rotação da chave.
  - \[Renato Zannon\] Preservar snapshots: Realizar a preservação conforme indicado para fins de investigação.
  - \[The group\] Mitigar vulnerabilidade: Conferir a assinatura da chamada com HMAC para impedir forja de Webhooks da Twilio.
  - \[Daniel Ricci\] Resetar senhas: Realizar o reset das senhas da intranet do Casas e do WordPress do blog.
  - \[Daniel Ricci\] Comunicar usuários: Informar os parceiros e usuários sobre a necessidade de alteração de credenciais.
  - \[Eduardo Maçan\] Coordenar suporte: Puxar Lucas Roberto De Souza Silva para auxiliar nos trabalhos emergenciais.
  - \[Thyago Ranzula Nemeth, Heron Ghellere Slovinski, Lucas Roberto De Souza Silva\] Atualizar status: Marcar o progresso no documento compartilhado e comunicar no canal do Slack.
  - \[The group\] Realizar checkpoint: Participar da reunião de 15 minutos às 18h30 para verificar o progresso das correções.

  
  

### **Detalhes**

**Atualização de Banco de Dados e Credenciais**: O problema discutido foi a necessidade de executar atualizações de banco de dados para correções de segurança, como injeção de SQL, e a incerteza sobre quais usuários e credenciais de interface de programação de aplicações precisavam de alterações. Thyago Ranzula Nemeth expressou preocupação em rodar as atualizações sem conhecer exatamente o conteúdo das tabelas e os usuários afetados, enquanto Eduardo Maçan sugeriu gerar scripts para validação prévia ([00:00:48](https://docs.google.com/document/d/1GPFLRa5ACfDzKAGDM623UBxDxr-RSBB1ctZASmxuOOo/edit?ouid=108913238464406425154#heading=h.qcp5biq7kkfq)). O consenso estabelecido foi que Renato Zannon e Thyago Ranzula Nemeth alinhariam diretamente os detalhes da execução de forma isolada, conforme indicado por Leandro Varella Tocachelis e Renato ([00:02:56](https://docs.google.com/document/d/1GPFLRa5ACfDzKAGDM623UBxDxr-RSBB1ctZASmxuOOo/edit?ouid=108913238464406425154#heading=h.23udbe4k3rr7)).

-----

**Revisão de Tarefas de Incidente e Redução de Privilégios**: A discussão envolveu a revisão das tarefas pendentes do incidente, incluindo alterações em ferramentas de terceiros como Grafana e a redução de privilégios de acesso ao banco de dados ([00:03:32](https://docs.google.com/document/d/1GPFLRa5ACfDzKAGDM623UBxDxr-RSBB1ctZASmxuOOo/edit?ouid=108913238464406425154#heading=h.6vqog7p3s27k)). Andre Da Silva Cardoso conduziu a verificação dos itens da lista, e o grupo debateu a proposta de restringir permissões de banco de dados para modo de consulta ([00:04:21](https://docs.google.com/document/d/1GPFLRa5ACfDzKAGDM623UBxDxr-RSBB1ctZASmxuOOo/edit?ouid=108913238464406425154#heading=h.whlgqema1if9)). Eduardo Maçan, Andre Da Silva Cardoso, Renato Zannon e Fonseca ponderaram que essa restrição poderia gerar desvios de atenção e complexidade desnecessária ([00:05:13](https://docs.google.com/document/d/1GPFLRa5ACfDzKAGDM623UBxDxr-RSBB1ctZASmxuOOo/edit?ouid=108913238464406425154#heading=h.adsotpdtpohy)). O consenso foi reduzir a prioridade dessa tarefa de restrição de privilégios e adiá-la, enquanto Renato Zannon e Fonseca confirmaram que resolveriam os acessos às ferramentas externas, conforme apontado por Fonseca ([00:04:21](https://docs.google.com/document/d/1GPFLRa5ACfDzKAGDM623UBxDxr-RSBB1ctZASmxuOOo/edit?ouid=108913238464406425154#heading=h.whlgqema1if9)).

-----

**Rotação de Segredos e Chaves de Integração**: O problema abordado foi a necessidade de rotacionar segredos em serviços de integração, especificamente as credenciais de integração de crédito e a chave JSON Web Token do Casas Credit. Thyago Ranzula Nemeth relatou que a rotação das credenciais de integração estava em andamento e quase concluída ([00:06:02](https://docs.google.com/document/d/1GPFLRa5ACfDzKAGDM623UBxDxr-RSBB1ctZASmxuOOo/edit?ouid=108913238464406425154#heading=h.58ib6n1gk7wa)). Para a chave JSON Web Token, Thyago indicou que ainda não havia iniciado o processo e solicitou que Heron Ghellere Slovinski realizasse a tarefa, embora Heron estivesse ocupado rotacionando outras credenciais solicitadas por Thyago. O consenso foi que Thyago Ranzula Nemeth concluiría os segredos de integração de crédito, Heron Ghellere Slovinski assumiria a chave JSON Web Token quando possível, e Andre Da Silva Cardoso agendou um ponto de controle de trinta minutos às 18:00 para acompanhar o progresso ([00:07:06](https://docs.google.com/document/d/1GPFLRa5ACfDzKAGDM623UBxDxr-RSBB1ctZASmxuOOo/edit?ouid=108913238464406425154#heading=h.xvq26u9arl1u)).

-----

**Preservação de Logs e Snapshots do Sistema**: O foco foi definir como reter logs de interface de programação de aplicações e dados do sistema sem sobrecarregar as configurações do projeto. Lucas Roberto De Souza Silva sugeriu configurar o tempo de retenção em arquivos de projeto, mas Renato Zannon argumentou que manter um instantâneo do banco de dados e do sistema é mais eficiente do que alterar configurações individuais de arquivos ([00:08:02](https://docs.google.com/document/d/1GPFLRa5ACfDzKAGDM623UBxDxr-RSBB1ctZASmxuOOo/edit?ouid=108913238464406425154#heading=h.26bg2pit2gwh)) ([00:13:31](https://docs.google.com/document/d/1GPFLRa5ACfDzKAGDM623UBxDxr-RSBB1ctZASmxuOOo/edit?ouid=108913238464406425154#heading=h.fjpdzoshl1qr)). O consenso foi adotar a preservação de instantâneos em vez de ajustar retenções de logs, ficando Renato Zannon encarregado dos instantâneos de disco e memória, conforme endossado por Andre Da Silva Cardoso ([00:08:56](https://docs.google.com/document/d/1GPFLRa5ACfDzKAGDM623UBxDxr-RSBB1ctZASmxuOOo/edit?ouid=108913238464406425154#heading=h.eespuniidme9)) ([00:13:31](https://docs.google.com/document/d/1GPFLRa5ACfDzKAGDM623UBxDxr-RSBB1ctZASmxuOOo/edit?ouid=108913238464406425154#heading=h.fjpdzoshl1qr)).

-----

**Investigação de Webhook Forjado da Twilio**: O problema consistiu na análise de uma resposta de cento e trinta e oito quilobytes gerada por um gancho da web recebido da Twilio que aparentava ter sido forjado ([00:08:56](https://docs.google.com/document/d/1GPFLRa5ACfDzKAGDM623UBxDxr-RSBB1ctZASmxuOOo/edit?ouid=108913238464406425154#heading=h.eespuniidme9)). Renato Zannon esclareceu que a aplicação aceitava requisições do gancho da web sem validar a assinatura de código de autenticação de mensagem baseada em hash, permitindo o envio de cargas úteis arbitrárias. Andre Da Silva Cardoso sugeriu inicialmente desabilitar o gancho da web, mas Eduardo Maçan ponderou que o objetivo principal era mitigar a falha para restabelecer a aplicação com segurança ([00:09:53](https://docs.google.com/document/d/1GPFLRa5ACfDzKAGDM623UBxDxr-RSBB1ctZASmxuOOo/edit?ouid=108913238464406425154#heading=h.p8rbib5n58hf)). O consenso foi implementar a conferência da assinatura nos chamados do gancho da web como medida imediata de mitigação, em vez de apenas tratá-lo como um item de investigação ([00:10:47](https://docs.google.com/document/d/1GPFLRa5ACfDzKAGDM623UBxDxr-RSBB1ctZASmxuOOo/edit?ouid=108913238464406425154#heading=h.ofqg2s3yg65n)).

-----

**Tratamento de Segredos Expostos no Código**: O problema levantado foi a identificação de segredos e credenciais de aplicações de negócios que estavam inseridos diretamente no código-fonte. Renato Zannon alertou que segredos abertos no código representam um risco de exploração e reforçou que o padrão correto exige o uso de variáveis de ambiente. Andre Da Silva Cardoso classificou esta medida como imediata. O consenso estabelecido foi abandonar a prática de inserir segredos fixos no código e migrar imediatamente para variáveis de ambiente, conforme orientado por Renato Zannon e Andre Da Silva Cardoso ([00:12:34](https://docs.google.com/document/d/1GPFLRa5ACfDzKAGDM623UBxDxr-RSBB1ctZASmxuOOo/edit?ouid=108913238464406425154#heading=h.dtaefeidkxwt)).

-----

**Análise de Probabilidade de Acesso a Arquivos em Repositório**: A discussão tratou de apurar se arquivos confidenciais foram acessados ou baixados de repositórios de armazenamento em nuvem durante o incidente ([00:14:23](https://docs.google.com/document/d/1GPFLRa5ACfDzKAGDM623UBxDxr-RSBB1ctZASmxuOOo/edit?ouid=108913238464406425154#heading=h.f4dimb1zkoja)). Renato Zannon explicou que não é possível ter certeza devido à ausência de registros de acesso nos compartimentos, mas avaliou a probabilidade como baixa, pois os arquivos não tinham endereços facilmente descobríveis e o invasor precisava conhecer os nomes específicos para baixá-los. Eduardo Maçan concordou em classificar o item com baixa probabilidade para avaliação posterior. O consenso foi tratar o risco de vazamento de arquivos como de baixa probabilidade e revisar posteriormente a exposição pública do compartimento em nuvem, conforme discutido por Renato Zannon e Eduardo Maçan ([00:15:08](https://docs.google.com/document/d/1GPFLRa5ACfDzKAGDM623UBxDxr-RSBB1ctZASmxuOOo/edit?ouid=108913238464406425154#heading=h.g21xr2ifkyiu)).

-----

**Redefinição de Senhas da Intranet e do Blog**: O problema abordado foi a necessidade de redefinir senhas da intranet de casas e de uma instância desativada do WordPress de blog, além de comunicar as alterações aos parceiros externos. Daniel Ricci e Renato Zannon discutiram a localização da instância do blog, e Andre Da Silva Cardoso alertou sobre os riscos de aplicações legadas inativas baseando-se em incidentes anteriores no México ([00:16:58](https://docs.google.com/document/d/1GPFLRa5ACfDzKAGDM623UBxDxr-RSBB1ctZASmxuOOo/edit?ouid=108913238464406425154#heading=h.z0x7wks4dw4i)). Daniel Ricci destacou que parceiros externos utilizam o acesso à intranet. O consenso foi que Daniel Ricci coordenará a redefinição imediata de senhas da intranet e do blog WordPress e gerenciará a comunicação subsequente para os parceiros afetados, com o apoio de Andre Da Silva Cardoso e Renato Zannon ([00:18:16](https://docs.google.com/document/d/1GPFLRa5ACfDzKAGDM623UBxDxr-RSBB1ctZASmxuOOo/edit?ouid=108913238464406425154#heading=h.mvl9yv42tc9h)).

-----

**Correções Estruturais e Tratamento de Injeção de SQL**: O problema central foi a implementação de correções estruturais de segurança, com foco na aplicação de consultas parametrizadas para evitar injeção de SQL e na checagem de propriedade nas rotas de arquivos. Renato Zannon e Andre Da Silva Cardoso enfatizaram que essas correções estruturais são obrigatórias para evitar novos ataques ([00:20:48](https://docs.google.com/document/d/1GPFLRa5ACfDzKAGDM623UBxDxr-RSBB1ctZASmxuOOo/edit?ouid=108913238464406425154#heading=h.tqsf0avvl3om)). Renato esclareceu que, embora um firewall de aplicação web esteja ativo, ataques sofisticados conseguiram contorná-lo, tornando imprescindível a correção direta das vulnerabilidades na aplicação ([00:22:34](https://docs.google.com/document/d/1GPFLRa5ACfDzKAGDM623UBxDxr-RSBB1ctZASmxuOOo/edit?ouid=108913238464406425154#heading=h.x38e1rdgzf32)). O consenso foi tratar as consultas parametrizadas e a checagem de propriedade como itens imediatos necessários para a retomada segura dos serviços ([00:20:48](https://docs.google.com/document/d/1GPFLRa5ACfDzKAGDM623UBxDxr-RSBB1ctZASmxuOOo/edit?ouid=108913238464406425154#heading=h.tqsf0avvl3om)).

-----

**Retorno dos Serviços e Avaliação de Impactos Comerciais**: A discussão abordou o cronograma para restabelecer os serviços na quarta-feira, visando normalizar cobranças paradas e operações de aluguel e originação. Daniel Ricci e Lya Fantoni Oliveira detalharam os impactos operacionais em transações e rotas de biometria via WhatsApp ([00:23:36](https://docs.google.com/document/d/1GPFLRa5ACfDzKAGDM623UBxDxr-RSBB1ctZASmxuOOo/edit?ouid=108913238464406425154#heading=h.omikyar0kyz3)). Em seguida, Renato Zannon alertou sobre os riscos associados à exposição de grandes bases de dados com CPFs e ao uso malicioso de credenciais de serviços de terceiros para envio de mensagens indesejadas e campanhas de phishing ([00:25:35](https://docs.google.com/document/d/1GPFLRa5ACfDzKAGDM623UBxDxr-RSBB1ctZASmxuOOo/edit?ouid=108913238464406425154#heading=h.hiee1isk4uve)). O consenso foi manter a equipe cem por cento focada na execução das mitigações técnicas para viabilizar o retorno seguro dos sistemas, conforme alinhado por Daniel Ricci, Andre Da Silva Cardoso e Renato Zannon ([00:23:36](https://docs.google.com/document/d/1GPFLRa5ACfDzKAGDM623UBxDxr-RSBB1ctZASmxuOOo/edit?ouid=108913238464406425154#heading=h.omikyar0kyz3)) ([00:26:44](https://docs.google.com/document/d/1GPFLRa5ACfDzKAGDM623UBxDxr-RSBB1ctZASmxuOOo/edit?ouid=108913238464406425154#heading=h.ofdcqc9h8cx3)).

-----

**Realocação de Recursos e Alinhamento de Status**: O foco foi a organização da força de trabalho de tecnologia e o estabelecimento de pontos de controle para acompanhar o progresso da resposta ao incidente. Eduardo Maçan propôs realocar Lucas Roberto De Souza Silva para o grupo de resposta devido ao seu contexto técnico, articulando a liberação com os gestores Decker Gonçalves e Daniel Ricci ([00:27:46](https://docs.google.com/document/d/1GPFLRa5ACfDzKAGDM623UBxDxr-RSBB1ctZASmxuOOo/edit?ouid=108913238464406425154#heading=h.c9xmw14f0s1p)). Andre Da Silva Cardoso instruiu as pessoas responsáveis pelas tarefas a atualizarem o documento de acompanhamento e marcou um ponto de controle de status para as 18:30 ([00:28:30](https://docs.google.com/document/d/1GPFLRa5ACfDzKAGDM623UBxDxr-RSBB1ctZASmxuOOo/edit?ouid=108913238464406425154#heading=h.n7w8bj2rk11t)). O consenso foi a inclusão de Lucas Roberto De Souza Silva no suporte técnico e a realização de uma reunião de atualização de status às 18:30, coordenada por Andre Da Silva Cardoso com a participação de Lya Fantoni Oliveira e demais integrantes ([00:27:46](https://docs.google.com/document/d/1GPFLRa5ACfDzKAGDM623UBxDxr-RSBB1ctZASmxuOOo/edit?ouid=108913238464406425154#heading=h.c9xmw14f0s1p)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=DRD7k0siJBJT7J08q7eFDxIWOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 17, 2026

## **Security HomeFin - status update - Transcrição**

### **00:00:00**

  

**Thyago Ranzula Nemeth:** a gente tá eh verificando todos esses lugares para mudar elas,

**Leandro Varella Tocachelis:** Tá,

**Thyago Ranzula Nemeth:** tá? Ao mesmo tempo, a gente tá continuando a subir os códigos que necessitam correção, tipo o do SKL Injection.

**Leandro Varella Tocachelis:** tá aí. Eu tenho pedido de ajuda ali, alguém para rodar esse update nessas linhas. É isso ou não?

**Thyago Ranzula Nemeth:** É isso. Seria mais para isso mesmo,

**Leandro Varella Tocachelis:** Tá. É, não,

**Thyago Ranzula Nemeth:** para ser mais rápido.

**Leandro Varella Tocachelis:** que daria para eh daria para ver. É, tipo, poderia falar com o Jeferson Chuantes ali para ele pegar uma das meninas. pra gente priorizar isso aí,

**Lya Fantoni Oliveira:** Что?

**Leandro Varella Tocachelis:** entendeu?

**Renato Zannon:** É assim, se é só para dar update, eu acho que não precisa envolver mais gente.

**Leandro Varella Tocachelis:** Tá.

**Renato Zannon:** Eh,

**Eduardo Maçan:** Pois é,

**Renato Zannon:** acho que a gente consegue a gente consegue resolver. Se tivesse alguma mudança de esquema, alguma coisa mais complexa, beleza. Mas nesse caso acho que a gente consegue resolver.

  
  

### **00:00:48**

  

**Eduardo Maçan:** também acho, acho que a gente também tem que manter o grupo mais fechadinho possível.

**Leandro Varella Tocachelis:** Esse, mas daí esses updates tu consegue rodar, Thyago? Como é que

**Thyago Ranzula Nemeth:** É, eu consigo rodar, mas que geralmente eu e por segurança executaria uma per cada um e daí levaria um pouco mais de tempo aí, tá?

**Eduardo Maçan:** não consegue gerar os scripts que fazem os updates deixar alguém validar e rodar.

**Thyago Ranzula Nemeth:** Mais ou menos, porque o melhor seria verificar, porque assim, por exemplo, eu não sei quais são as meu Deus do céu, quais são os usuários que vão precisar ser serem alterados,

**Leandro Varella Tocachelis:** อ

**Thyago Ranzula Nemeth:** entendeu? Então é só isso que fica um pouco um pouco preocupado com o pessoal de é de DBR, de DBRE, eles poderiam verificar quais são os usuários. Tanto é que tem logins que não precisam mais ser serem utilizados, então dava para dar uma enxogada aí. Por isso que eu tô falando que via PR eu faria com um pouco mais de cautela, tá?

**Leandro Varella Tocachelis:** Quinho agora, agora embrulhou mais ainda aqui,

  
  

### **00:01:58**

  

**Daniel Ricci:** M.

**Leandro Varella Tocachelis:** porque o time de DBRE eles não conhecem o que tem dentro das tabelas, eles não conhecem o conteúdo lá, né? E a tua dúvida é quais usuários a gente precisaria trocar essa senha. Mas usuários do banco,

**Thyago Ranzula Nemeth:** Eles não conseguem,

**Leandro Varella Tocachelis:** tu disse não,

**Thyago Ranzula Nemeth:** eles não conseguem acessar o banco de tróleo.

**Leandro Varella Tocachelis:** eles eles conseguem, mas, por exemplo, se ela tem uma tabela, sei lá, de pela cadastro de usuário, né, eles eles eles precisam saber quais são as linhas para atualizar essa tabela cadastro de usuários, entendeu?

**Thyago Ranzula Nemeth:** Entendi, entendi.

**Leandro Varella Tocachelis:** Se for os usuários que usuários do banco, ah, tem 10 usuários do banco, aí tem que atualizar esses 10 aí.

**Thyago Ranzula Nemeth:** É, é. Então, só que eu tô, tá, entendi seu ponto, só que não são usuários, tipo clientes, parceiros, tô falando, são dados de credenciais de APIs, ferramentas que estão dentro do banco. São isso que eu tô focando, tá?

**Leandro Varella Tocachelis:** É, aí teria que montar esse script que o Ma falou e aí passaria para alguém executar, entendeu?

  
  

### **00:02:56**

  

**Leandro Varella Tocachelis:** Aí sim, porque chegar só para eles,

**Eduardo Maçan:** Pera aí. Qual,

**Leandro Varella Tocachelis:** ó,

**Thyago Ranzula Nemeth:** Так.

**Eduardo Maçan:** qual,

**Leandro Varella Tocachelis:** tem que atualizar a PI do banco,

**Eduardo Maçan:** qual que é o problema?

**Leandro Varella Tocachelis:** pô. Eles não vão saber qual que é,

**Eduardo Maçan:** Qual,

**Leandro Varella Tocachelis:** entendeu?

**Eduardo Maçan:** qual que é o problema? O problema é listar quais são os os usuários de banco que tão que estão ativos hoje,

**Renato Zannon:** Não,

**Eduardo Maçan:** tipo os

**Leandro Varella Tocachelis:** É essa,

**Renato Zannon:** não, não é, não é isso.

**Leandro Varella Tocachelis:** essa fala

**Renato Zannon:** Eh, acho que acho que a gente a gente tem muita gente aqui eh para,

**Eduardo Maçan:** É,

**Leandro Varella Tocachelis:** é

**Renato Zannon:** para tocar um assunto simples. Fala comigo depois, Thyago. A gente ajusta isso.

**Eduardo Maçan:** o que eu ia sugerir é só a gente repassar a lista de tarefas de que que a gente precisa fazer, quem tá responsável por cada uma delas e em que ponto a gente tá e aí ver o que que a gente precisa fazer além dessas.

  
  

### **00:03:32**

  

**Leandro Varella Tocachelis:** beleza. M.

**Eduardo Maçan:** Essa seria a minha sugestão para esse para essa agenda.

**Thyago Ranzula Nemeth:** Aqui, só para vocês terem uma noção, a gente vai ter que mudar as redes sociais ali, né, do William, tem uma lista do Grafana. Eh, deixa eu só confirmar os outros aqui. Só um segundo, gente. Eu tô fazendo várias coisas tempo. Então,

**Leandro Varella Tocachelis:** Não, mas tranquilo isso aí.

**Thyago Ranzula Nemeth:** isso não,

**Leandro Varella Tocachelis:** Acho que dá para ver com o Zannon ali que ele sugeriu. Aí a gente consegue matar isso rapidinho.

**Thyago Ranzula Nemeth:** não é,

**Andre Da Silva Cardoso:** Estou conseguindo.

**Thyago Ranzula Nemeth:** mas é importante porque tem coisa aqui que não depende de mim, depende de gerar na ferramenta do terceiro, entendeu? Então, nem sei se o próprio Zanão e eu sei que o Zanão poderia ter acesso, mas seria acesso específico da ferramenta que tá sendo utilizada. Se fosse algum interno aqui ou seria bem rápido. Talvez o não tenha acesso.

  
  

### **00:04:21**

  

**Renato Zannon:** É, a gente consegue consegue consegue resolver, Thyago. Eh, entre eu ou Fonseca,

**Thyago Ranzula Nemeth:** Tá bom,

**Renato Zannon:** a gente consegue resolver para ter acesso,

**Thyago Ranzula Nemeth:** tá bom.

**Renato Zannon:** seja em qual for.

**Thyago Ranzula Nemeth:** Beleza.

**Renato Zannon:** Yeah.

**Leandro Varella Tocachelis:** Boa. Quer seguir, Andre?

**Andre Da Silva Cardoso:** Vamos eh manter os domínios casais. É, é porque eu peguei, eu acabei atrasando alguns minutinhos, eu deixei vocês falando, vocês querem, vamos checar aqui, como no incidente já tem os domínios casais, créditos bloqueados, continua, né, até esperando a correção. Trocar senha do usuário do banco MySQL, é o que vocês estavam conversando quando eu entrei, já tá feito. Os grites do usuário do banco para o mínimo necessário, era o que tava conversando agora também, né?

**Leandro Varella Tocachelis:** É isso,

**Thyago Ranzula Nemeth:** Acho que tem.

**Leandro Varella Tocachelis:** era,

**Thyago Ranzula Nemeth:** M.

**Leandro Varella Tocachelis:** é, isso foi um,

**Andre Da Silva Cardoso:** Perdão.

**Leandro Varella Tocachelis:** era uma, era uma sugestão que tinha até acho que no primeiro documento que o Zannon tinha feito ali.

  
  

### **00:05:13**

  

**Leandro Varella Tocachelis:** Aí eu não sei se vale a gente fazer isso aí ou não. Então pode falar.

**Renato Zannon:** É, eu acho que são refactor, tá? São melhorias. Eh,

**Eduardo Maçan:** Deu jogar para depois ali,

**Renato Zannon:** eu eu diminuiria a a prioridade.

**Eduardo Maçan:** né?

**Renato Zannon:** Uhum.

**Andre Da Silva Cardoso:** Passei para curto prazo. Isso é importante. Um, eu tinha comentado da gente pensar, eu cheguei a comentar numa tradu eu, eu, e eu toque o maçã, da gente de repente analisar os grants e se possível colocar grant só para select para tentar fazer botar o sistema no modo de consulta, mas não vale a pena porque também pode dar uma dor de cabeça e a gente no final das contas vai tirar atenção,

**Eduardo Maçan:** Beleza.

**Andre Da Silva Cardoso:** não vale a pena fazer. Então, a gente segue isso para depois. Rotacionar os três segredos.

**Renato Zannon:** Rapidinho. O Fonseca tá de de mão levantada.

**Andre Da Silva Cardoso:** O Ah,

**Renato Zannon:** Fonseca quer comentar.

  
  

### **00:06:02**

  

**Andre Da Silva Cardoso:** perdão, perdão, F que eu tava no alt tab aqui. Perdão.

**Fonseca:** sem problema. Eh, esse ponto do a reduzir o Grant, eu conversei ali com o Zanon e ele indicou o nome do Evandro Camargo para dar uma mão nessa tarefa. Mas se não tiver tão prioritário, a gente pode pedir, pode deixar para depois.

**Lya Fantoni Oliveira:** Ja.

**Andre Da Silva Cardoso:** Não, a gente pode, eu acho que a gente pode segurar isso até ver a necessidade. Tem outras coisas mais importantes e isso aí acaba vai pode acabar ficando pendurado lá. A gente faz a diminuição do grant agora,

**Eduardo Maçan:** Beleza.

**Andre Da Silva Cardoso:** de repente na frente não continua. Vamos os três segredos do Crédito Integration.

**Thyago Ranzula Nemeth:** Isso daí eu já tô tá já, eu já tôando, tem quase ou noss três pés pontas, tá? Eh, basicamente é alterar isso na base também não envolve terceiras, é só uma credencial que o VSS usa para consultar a PI do BMalado. É,

**Andre Da Silva Cardoso:** Beleza.

  
  

### **00:07:06**

  

**Thyago Ranzula Nemeth:** eh, desculpa, esse é o crédito, crédito integrity, então tá indo,

**Andre Da Silva Cardoso:** Isso. Boa. Eh,

**Renato Zannon:** Так. Yeah.

**Andre Da Silva Cardoso:** eu vou colocar eu vou colocar a data como hoje, tá? Beleza. Só pra gente poder acompanhar, tá? Eh, pins de clientes, esse aqui é mais complicado. Não, perdão, chave JWT do Casas do Casas Credit.

**Thyago Ranzula Nemeth:** é, ainda não comecei esse esse daí.

**Andre Da Silva Cardoso:** Tá, mas vai ser você ou o Heron pode fazer?

**Thyago Ranzula Nemeth:** Eu pedi pro Heron rotacionar

**Andre Da Silva Cardoso:** Como é que tá?

**Thyago Ranzula Nemeth:** as credenciais da Willian, por exemplo, para que não tem acesso. Então eu para ele fazer isso. Então ele tá adiantando alguma outra coisa.

**Andre Da Silva Cardoso:** Tá. Eh, OK. Pin, ping de cliente, mesma coisa, tem que esperar, né? Tá na ordem.

**Thyago Ranzula Nemeth:** É isso.

  
  

### **00:08:02**

  

**Andre Da Silva Cardoso:** Eu vou, eu vou te fazer uma pergunta, cara, só para paraa informação. Você acredita que esses três a gente consegue fazer para hoje,

**Thyago Ranzula Nemeth:** Tô, eu creio que sim. Tanto é que um deles já tá pronto,

**Andre Da Silva Cardoso:** tá?

**Thyago Ranzula Nemeth:** né? Só falta subir os outros dois. já em sequência.

**Andre Da Silva Cardoso:** Ah, bom. 6 horas a gente dá um, eu vou fazer uma, vou botar uma de no máximo 30 minutinhos de tarde, 6 horas, pra gente só fazer outro checkpoint e ver se de repente a gente precisa continuar em cima, tá? Mas aí é tipo assim, é só checkpoint mesmo, não precisa virem todo mundo não. Preservar a tabela de log de apoas, eu tinha falado mais coman mais cedo, mas era do data doog, né? Isso aqui a gente consegue guardar também.

**Renato Zannon:** Eh, acho que a gente pode preservar um snapshot do banco. Fica mais fácil do que ficar alterando configuração de LPs.

  
  

### **00:08:56**

  

**Renato Zannon:** Não sei para que essa esses pudo aí.

**Andre Da Silva Cardoso:** Boa.

**Lucas Roberto De Souza Silva:** Ó, esse daí seria uma PR simples, tá? Se se não forar, porque é um arquivo de Chrome do do projeto lá, dá para configurar quanto tempo que vai reter. É realmente bem simpleszinho.

**Renato Zannon:** Mas eu acho que reter o reter o Snapchat é melhor.

**Andre Da Silva Cardoso:** Mas eu acho com certeza,

**Lucas Roberto De Souza Silva:** Fechou?

**Andre Da Silva Cardoso:** porque a gente não vai guardando coisa ao tempo, porque senão a gente vai ficar guardando muita coisa em vez de guardar um snapshot, que é o que importa. Agora, nesse momento tem o log, a gente guarda o log. É isso. Realmente o que o Zannon falou faz mais sentido. Ã, esse aqui é bem específico. apurar resposta 138k do hook forjado.

**Renato Zannon:** Posso comentar desse? Eh, esse foi um caso que a gente não foi a fundo ainda, mas tem eh tem um web hook que a aplicação recebe da Twil, eh que aparentemente foi possível forjar.

  
  

### **00:09:53**

  

**Renato Zannon:** Não sei se a aplicação não não verifica a assinatura, aceita de qualquer lugar, enfim. Eh, mas teve uma resposta relativamente longa, né, que são 138K.

**Andre Da Silva Cardoso:** Mhm.

**Renato Zannon:** Tem que olhar na aplicação para ver que que esse point faz para levantar qual possivelmente foi essa resposta, se teve algum dado pessoal adicional ali que a gente não mapeou.

**Andre Da Silva Cardoso:** Esse esse Webook foi ele que foi o responsável pelo pela entrada ou não? Porque de repente a gente pode Não,

**Renato Zannon:** Não,

**Andre Da Silva Cardoso:** tá beleza?

**Renato Zannon:** não é uma é uma outra vulnerabilidade,

**Andre Da Silva Cardoso:** que senão ia falar pra gente desabilitar esse web rood,

**Renato Zannon:** tá? Eh, isso tem que ser corrigido também.

**Andre Da Silva Cardoso:** tá? Isso aqui vale a pena a gente desabilitar imediatamente ou ela tá tudo fora do ar, né? Não adianta eh desabilitar nada específico agora, mas de repente podia desabilitar esse e voltar o resto depois.

**Eduardo Maçan:** É, é, mas lembra que o nosso objetivo agora é é mitigar e subir de volta a aplicação, né?

  
  

### **00:10:47**

  

**Andre Da Silva Cardoso:** É isso.

**Eduardo Maçan:** Acho que a gente deveria se concentrar no que a gente precisa fazer para isso, para est seguro para poder subir de novo e continuar o trabalho.

**Renato Zannon:** Sim, eu não sei. Eí o que que a aplicação faz com esse seu web hook? Eh, mas a gente pode assumir que o atacante consegue mandar pelotos arbitrários aí fingindo que é atuível, tá? Eu eu consideraria que a gente tem que corrigir agora o item, como ele tá escrito, ele é um item de investigação, não é de mitigação.

**Andre Da Silva Cardoso:** Ah. Tá, depende, né? Depende. Se eles conseguiram fazer alguma coisa por aqui, talvez eu tivesse que desabilitar esse web hook até eu poder investigar ele. Mas vou vou colocar investigação.

**Eduardo Maçan:** Tá, a gente no mínimo alguma lista de origens da Tuílio que a gente deveria ter e limitar, né?

**Andre Da Silva Cardoso:** Não.

**Renato Zannon:** Ja.

**Eduardo Maçan:** Se se é que eles não usam algum tipo de é se é que eles não têm como

  
  

### **00:11:39**

  

**Andre Da Silva Cardoso:** E o o payload tem um tem um esquema.

**Eduardo Maçan:** colocar algum tipo de token lá para pra gente.

**Renato Zannon:** Eles assinam, eles assinam os hooks com HC.

**Eduardo Maçan:** Ah,

**Renato Zannon:** É só a gente não verificou.

**Eduardo Maçan:** então a gente só precisa conferir a assinatura.

**Renato Zannon:** É, a gente só não verificou.

**Eduardo Maçan:** Entendi. Tá,

**Renato Zannon:** Угуm.

**Lya Fantoni Oliveira:** Ja.

**Eduardo Maçan:** essa mitigação é conferir a assinatura Gamec da chamada.

**Andre Da Silva Cardoso:** Beleza. OK. Hã, avisar os times afetados pelas rotações. parte específica. K.

**Thyago Ranzula Nemeth:** Eu acho que nem daí daí na verdade a gente não perde que a gente vai abrir pros outros times sobre as rotações iniciais.

**Fonseca:** Sì.

**Thyago Ranzula Nemeth:** Então,

**Daniel Ricci:** É, eu acho que esse é mais simples, porque esse também aqui fica muito com a gente aqui operações e a gente tem que avisar os eventuais parceiros que

**Lya Fantoni Oliveira:** M.

**Daniel Ricci:** também utilizam, tá?

**Thyago Ranzula Nemeth:** ô Dani,

**Andre Da Silva Cardoso:** Ah.

  
  

### **00:12:34**

  

**Thyago Ranzula Nemeth:** eu acho que o ponto que o falou aqui é sobre os outros times, os outros times de tecnologia, por exemplo,

**Daniel Ricci:** Ah, não é que tudo bem.

**Thyago Ranzula Nemeth:** pessoal lá de B2B do Tá,

**Daniel Ricci:** Perfeito. Eu achei que era o credencial de acesso. Então,

**Thyago Ranzula Nemeth:** não, não.

**Daniel Ricci:** se todo mundo escrever a senha,

**Thyago Ranzula Nemeth:** Yeah.

**Daniel Ricci:** isso aí inclusive tem que ser uma um dos itens depois abaixo.

**Renato Zannon:** Pô, eh,

**Andre Da Silva Cardoso:** Não consigo colocar duas pessoas aqui.

**Renato Zannon:** inclusive aproveitando desse ponto da do B2B, eh, enfim, não que a gente tem sinal de que foi explorado, mas eh essa secret dessa aplicação tava a hard code no código, tá? tá? Eh, segredo aberto no código. Eh, não vamos fazer desse jeito agora, tá? fazer certinho com de ambiente.

**Thyago Ranzula Nemeth:** Sim, já eu já disi B

**Andre Da Silva Cardoso:** Esse Esses são os imediatos, tá? Esses são os os imediatos que a gente já trocou para investigação em curto prazo.

  
  

### **00:13:31**

  

**Andre Da Silva Cardoso:** Eh, beleza. Snapshots de disco e memória. A gente consegue fazer isso rápido,

**Renato Zannon:** É com aquele ponto que eu coloquei.

**Andre Da Silva Cardoso:** chat?

**Renato Zannon:** É, você pode deixar comigo.

**Andre Da Silva Cardoso:** Tá. Zannon, tu tem 82, cara. creditas.com creditas.com.br.

**Renato Zannon:** É, sem fazer marcar ali.

**Andre Da Silva Cardoso:** Ainda marquei a pessoa errada.

**Renato Zannon:** Não.

**Andre Da Silva Cardoso:** Calma aí. Renato Zannon.com. Pronto,

**Thyago Ranzula Nemeth:** Também o cara tava aqui quando a CR foi fundada, né?

**Andre Da Silva Cardoso:** né?

**Thyago Ranzula Nemeth:** Вот.

**Andre Da Silva Cardoso:** Registrar a cadeia de custódia das evidências. Isso aqui log a gente consegue pedir para quem? Eu vou posso falar com o pessoal de comunication que eu já não sei quem tá mais em communication.

**Lya Fantoni Oliveira:** M.

**Andre Da Silva Cardoso:** É.

**Renato Zannon:** E isso, isso, isso também é com Infosc, tá? Eh,

**Andre Da Silva Cardoso:** Ah, então beleza.

  
  

### **00:14:23**

  

**Renato Zannon:** é sobre as evidências da investigação.

**Andre Da Silva Cardoso:** Eu vou botar só infosec aqui. Então, primeiro momento com eh comprovadamente limpo. Quando você diz comprovadamente limpo, é sem ninguém,

**Lya Fantoni Oliveira:** Ja.

**Andre Da Silva Cardoso:** sem o invasor no sistema. É isso?

**Renato Zannon:** Ah, eu acho que isso aí tá errado, na verdade, porque isso tá partindo da premissa que teve uma persistência do atacante, tá? Eh,

**Andre Da Silva Cardoso:** Ah,

**Renato Zannon:** pode matar esse item.

**Andre Da Silva Cardoso:** entendi.

**Renato Zannon:** É.

**Andre Da Silva Cardoso:** Vou vou

**Eduardo Maçan:** A gente também teve o a lista inicial de tarefas foi muito uma síntese do do Claud em cima das discussões que

**Renato Zannon:** Угу.

**Eduardo Maçan:** a gente tinha tido.

**Andre Da Silva Cardoso:** do sem problema.

**Eduardo Maçan:** Então tem coisa para limpar daí.

**Andre Da Silva Cardoso:** Não,

**Daniel Ricci:** Pode.

**Andre Da Silva Cardoso:** tranquilo.

**Eduardo Maçan:** Yeah.

**Andre Da Silva Cardoso:** Vou colocar isso como um outro tom aqui, só pra gente saber que não importa mais. Ã, esse aqui é difícil, né, cara?

  
  

### **00:15:08**

  

**Andre Da Silva Cardoso:** A gente verificar se os arquivos foram acessados, se foram baixados,

**Renato Zannon:** É, é resumo, a gente não tem como ter certeza, tá? Eh,

**Andre Da Silva Cardoso:** tá?

**Renato Zannon:** porque não tem log do bucket. eh, a gente pode considerar como um pouco provável,

**Andre Da Silva Cardoso:** Ah\!

**Renato Zannon:** porque os arquivos eles não tinham eh URLs facilmente indescobríveis e os e o atacante não tinha acesso para listar arquivos, ele tinha acesso para baixar arquivos específicos, mas ele tinha que saber o nome.

**Andre Da Silva Cardoso:** Entendi, entendi. É, a gente teve uma coisa parecida no México que a gente teve um ponto que tava aberto,

**Eduardo Maçan:** Então,

**Andre Da Silva Cardoso:** mas o cara só conseguia acesso a informações que ele soubesse, tipo meio de usuário. Então assim,

**Eduardo Maçan:** então marca esse como eh pouca assim baixa probabilidade para depois ver se a gente consegue ter alguma outra informação.

**Renato Zannon:** Uhum. Sim.

**Andre Da Silva Cardoso:** tá,

**Renato Zannon:** É, é, tem um ponto de escrever, desculpa,

**Andre Da Silva Cardoso:** pode falar.

  
  

### **00:16:02**

  

**Renato Zannon:** não. Eh, tem um ponto de correção analisado eh relacionado a isso, tá? Que é o fato desse bucket tá público. Eh,

**Eduardo Maçan:** M.

**Renato Zannon:** eu no na no no tempo da contenção, eu bloqueio o acesso a esse bucket. Eh, não sei se a aplicação faz uso aí de eh URL pré-assinada, enfim, se se a gente depende do fato desse banquetar público para aplicação funcionar. Se sim, a aplicação vai ter que se ajustar.

**Andre Da Silva Cardoso:** Qualquer forma, a gente tem que analisar, mas ele investigação mesmo. A gente faz isso mais tarde. Eu acredito que nesse momento vale mais a pena a gente parar por aqui, a não ser que vocês tenham alguma ideia nessa lista, alguma coisa que vale a gente discutir para ver se realmente é investigação em curto prazo ou se de repente é imediato. Vocês acham que tem mais alguma coisa aqui? Verificar se os arquivos. Conferir acesso a gravações na subsconto. Isolar os backups.

  
  

### **00:16:58**

  

**Andre Da Silva Cardoso:** Endurecer o grafana do casais. Isso é do Casas.

**Eduardo Maçan:** Esse a é, mas endurecida grafana isso é uma atitude, é uma melhoria depois, né?

**Andre Da Silva Cardoso:** Sim,

**Eduardo Maçan:** Um refactor depois.

**Andre Da Silva Cardoso:** sim. É, eu tô olhando aqui justamente pelo para verificar se em vez de ser curto prazo

**Eduardo Maçan:** É.

**Andre Da Silva Cardoso:** imediato resetar senhas na internet casas e do

**Daniel Ricci:** É, eu acho que pode deixar mais paraa frente,

**Andre Da Silva Cardoso:** WordPress do blog,

**Eduardo Maçan:** já, né?

**Renato Zannon:** Isso é,

**Andre Da Silva Cardoso:** acho que seria é acho que é

**Renato Zannon:** isso é imediato. Esse WordPress existe ainda? Como é que é? Não consegui localizar ele.

**Daniel Ricci:** não pode tirar assim. Existe, mas podemos tirar também.

**Renato Zannon:** Mas,

**Andre Da Silva Cardoso:** mas

**Renato Zannon:** mas qual que é o RL dele?

**Daniel Ricci:** Não, não, ele não tem função, entendeu? A gente não usa ele para nada.

**Renato Zannon:** Mas ele tá publicado. M.

  
  

### **00:17:38**

  

**Daniel Ricci:** Boa pergunta. Acho que não.

**Andre Da Silva Cardoso:** Mas eu o meu medo, o meu medo ele a gente achar que não, eu vou dar um exemplo. Por que que eu tô falando isso? No México acontece a mesma coisa. a gente tem aplicação que ainda tá no ar, apesar de não ter nenhuma URL que chega nele diretamente. Isso quer dizer que alguém pode usar para acessar e chegar na gente e a gente nem vai ter visão disso. Só comentando, comparando com uma coisa que aconteceu no México. Eu não sei se é exatamente isso, mas pode acontecer.

**Daniel Ricci:** É,

**Andre Da Silva Cardoso:** Então eu acho que vale trocar a senha da mesma forma.

**Daniel Ricci:** vamosar. É, vamos,

**Eduardo Maçan:** Qual que era o endereço desse desse blog?

**Daniel Ricci:** tem que puxar, né?

**Andre Da Silva Cardoso:** Eu não sei. Thiago Eron, vocês sabem de Heron, talvez.

**Thyago Ranzula Nemeth:** C. Não sei não.

**Daniel Ricci:** Mas, mas a princípio eu já troco a senha.

  
  

### **00:18:16**

  

**Andre Da Silva Cardoso:** Vamos, a gente vai checar, mas de qualquer forma é imediato para trocar.

**Daniel Ricci:** Troco,

**Andre Da Silva Cardoso:** Temos que trocar.

**Daniel Ricci:** tá?

**Eduardo Maçan:** Ou no caso, se não for mais usado por ninguém, tirou ar.

**Daniel Ricci:** Ué.

**Renato Zannon:** É,

**Daniel Ricci:** E aí?

**Renato Zannon:** eu eu mesmo não localizei,

**Daniel Ricci:** E aí?

**Renato Zannon:** tá, o workload lado no cluster relacionado a isso, Угу.

**Andre Da Silva Cardoso:** Rapidinho,

**Daniel Ricci:** Só só falta um item aqui que é o item que eu achei que era nosso em cima,

**Andre Da Silva Cardoso:** Eu

**Daniel Ricci:** que é avisar da suspensão de senha, né? E aí nesse aviso foi o que a gente falou de manhã, a gente pode falar que olha, você não troca sua senha, faz mais de 6 meses, precisamos fazer trocas regulares e aí a pessoa acha que tá tudo bem, sabe? É só porque é uma troca regular, tá bom? Depois a comunicação é importante.

**Andre Da Silva Cardoso:** perdão. Qual é essa linha que eu não tô achando aqui?

  
  

### **00:18:57**

  

**Andre Da Silva Cardoso:** Eu acho. Ou talvez a gente não tenha posto aqui.

**Daniel Ricci:** Não, a linha que a gente acabou de falar tá tá mais para baixo, André.

**Andre Da Silva Cardoso:** Ah,

**Daniel Ricci:** É,

**Andre Da Silva Cardoso:** é porque tô falando sem é,

**Daniel Ricci:** ó, tirar a senha. Cadê trocar a senha?

**Andre Da Silva Cardoso:** mas do casas internet e do WordPress do blog.

**Daniel Ricci:** A 18.

**Andre Da Silva Cardoso:** É isso?

**Daniel Ricci:** É a 18. Só que depois tem que comunicar as pessoas de que as senhas mudaram, entendeu? Porque

**Andre Da Silva Cardoso:** A que eu acho que essas são outras senhas, não? Eu tô entendendo errado. Eu achei que isso aqui era de um dois projetos eh específicos,

**Renato Zannon:** Угу.

**Andre Da Silva Cardoso:** que é da da internet do caso,

**Daniel Ricci:** é porque vários é parceiros usam a internet

**Andre Da Silva Cardoso:** é todo mundo que acessa.

**Thyago Ranzula Nemeth:** Ne. Да.

**Daniel Ricci:** casas. Existe existe acesso externo na internet casas de parceiros.

  
  

### **00:19:40**

  

**Andre Da Silva Cardoso:** Então é imediato isso aqui, não?

**Daniel Ricci:** Tem que trocar, é, tem que trocar. Isso é imediato, com certeza. E aí depois tem que comunicar,

**Andre Da Silva Cardoso:** Tá,

**Daniel Ricci:** entendeu? Só que como agora tá fora do ar, ele primeiro precisa ir para depois resetar.

**Andre Da Silva Cardoso:** entendi. Perfeito.

**Daniel Ricci:** A gente pode resetar agora para depois comunicar que agora eles têm que refazer,

**Andre Da Silva Cardoso:** Sim, sim.

**Daniel Ricci:** tá?

**Andre Da Silva Cardoso:** Deixa eu ver. Eu tinha entendido que, na verdade, isso aqui eram coisas separadas, eram tipo sites diferentes, entendeu? Era tipo alguma coisa que era também foi afetado, mas não era tão importante. Eu tinha entendido errado. Perdão, Daniel.

**Daniel Ricci:** Não, tranquilo.

**Andre Da Silva Cardoso:** Ah, avisar comunicação a NPD, aos titulares. Esse aqui é bem mais complicado. Revogar e permitir e reemitir acessos privilegiados curto prazo. E os outros são correções estruturais.

  
  

### **00:20:48**

  

**Andre Da Silva Cardoso:** Esses aqui são bem importantes também,

**Eduardo Maçan:** Mas Então,

**Andre Da Silva Cardoso:** mas o ideal é a gente não vai

**Eduardo Maçan:** bem,

**Renato Zannon:** Esses são imediatos, tá? Porque se a gente não resolver, principalmente o ponto do do scan injection,

**Andre Da Silva Cardoso:** conseguir botar no ar,

**Lya Fantoni Oliveira:** M.

**Andre Da Silva Cardoso:** né? M.

**Renato Zannon:** Não dá para

**Eduardo Maçan:** Então é isso que eu ia perguntar. Se é se isso é alguma coisa que a gente precisa resolver para colocar no ar. Tem que tá já.

**Andre Da Silva Cardoso:** É, vamos lá. Pera aí. Ã, consultas parametrizadas no cas backend. Isso aqui a gente tem é imediato. Isso aqui a gente tem é basicamente o SKL injection. Elas são parametrizadas, mas a gente tem que limitar e trabalhar elas antes. Checagem de dono nas rotas dos arquivos, nas rotas de arquivo. Ah, inclui retor qualquer URL informado.

  
  

### **00:21:33**

  

**Andre Da Silva Cardoso:** Outro ponto de de injection. Pin com rest inspiração e limite tentativas. Cara, eu tô colocando como imediato, mas é vai tá na ordem que a gente tá já definiu lá em cima, tá? Ah, com rest tirar segredos da imagem doc do repositório. Nossa.

**Renato Zannon:** Isso é mais, cara,

**Andre Da Silva Cardoso:** Ou ou criptografar.

**Renato Zannon:** assim, de verdade, eh, é, é ponto de boa prática, mas não é para voltar ao serviço. Curto prazo.

**Andre Da Silva Cardoso:** É,

**Renato Zannon:** Curto pr É.

**Andre Da Silva Cardoso:** curto prazo. Perfeito. O parametrizado a gente precisa porque senão ele pode fazer o ataque de novo. Checagem do dono. Eu vou botar curto prazo também porque isso não vai impedir de botar o negócio no ar.

**Renato Zannon:** Eh, não ter checagem de dono implica que qualquer usuário pode acessar qualquer documento.

**Andre Da Silva Cardoso:** É.

**Eduardo Maçan:** Bastando ter o código dele lá,

**Andre Da Silva Cardoso:** Tá,

  
  

### **00:22:34**

  

**Eduardo Maçan:** né, o RL dele.

**Renato Zannon:** Exato.

**Andre Da Silva Cardoso:** tá,

**Renato Zannon:** E se você combina com o ponto do pin não não inspirar, etc., qualquer um acessa qualquer data.

**Andre Da Silva Cardoso:** é, então tirar, ligar logos de acesso aos buckets. Isso eu vou botar curto prazo, mas é galho fraco. Ah, correção estrutural, regras da OWS.

**Renato Zannon:** Isso, isso é comigo. Já tá, já tá bom.

**Andre Da Silva Cardoso:** Tá aí entra uma pergunta que é ignorância minha, Zanon, a gente conseguiria colocar um proxy na frente dele para para ligar o cloud flash shield, alguma coisa para ajudar? Não adianta entrar net, né?

**Renato Zannon:** Não, não. A gente já tem um AF na frente dessas aplicações, tá? Eh,

**Andre Da Silva Cardoso:** Aham.

**Renato Zannon:** o ponto é que a gente tá com um atacante que foi sofisticado e conseguiu passar apesar do AF, tá?

**Andre Da Silva Cardoso:** Tá.

**Renato Zannon:** Nunca vai ser uma uma defesa 100%. Aí, eh,

**Andre Da Silva Cardoso:** Entendi.

**Renato Zannon:** a correção é resolver as vulnerabilidades na aplicação.

  
  

### **00:23:36**

  

**Andre Da Silva Cardoso:** Não, com certeza, com certeza. Era só pensando algo em paralelo que a gente pudesse fazer para aumentar o nível de segurança mesmo no geral, entendeu? Não só pontual agora.

**Renato Zannon:** Não, perfeito. Tem tem mudanças na infraestrutura que inclusive o time já tá fazendo, tá? Eh, para, enfim, aumentar a complexidade de tentar explorar uma vulnerabilidade assim. Yeah.

**Andre Da Silva Cardoso:** Так.

**Eduardo Maçan:** Eu

**Leandro Varella Tocachelis:** Ô, pessoal, só uma dúvida rápida, não sei se vai ser isso que a gente vai entrar agora, mas paraa gente conseguir eh fazer o nosso restart aí nas nossos deployments ali, a gente primeiro precisa resolver tudo que tá de imediato, é isso? E aí se a gente consegue restabelecer os serviços ou isso é é depois ou enfim, não sei como é que tá o andamento dessas atividades também.

**Thyago Ranzula Nemeth:** Oi,

**Daniel Ricci:** É,

**Eduardo Maçan:** entendi que a gente tá marcando imediato tudo que a gente precisa para subir.

**Daniel Ricci:** é, na verdade aqui, até ampliando a pergunta do Leandro, eh, eu queria também entender com vocês como que tá o encaminhamento pra gente subir de fato na segunda-feira.

  
  

### **00:24:39**

  

**Daniel Ricci:** Se não, perdão, na segunda não, amanhã, na quarta-feira, eh, dado que a gente tá com cobrança parada, tem impactos em rentals também na parte do B2B do rentals. Então, se a gente pudesse subir pelo menos a intranet, seria um avanço aqui importante pra gente, tá? E claro,

**Lya Fantoni Oliveira:** Dani,

**Daniel Ricci:** tudo seguro

**Lya Fantoni Oliveira:** não é só cobrança. de rent que tá impactada. da originação também. Minha biometria tá fora.

**Daniel Ricci:** por causa disso. Ah, porque a biometria vai pro WhatsApp. Dá pra gente, dá pra gente rotear por e-mail,

**Lya Fantoni Oliveira:** Já tô, já tô resolvendo aqui Угу.

**Daniel Ricci:** tá? Mas, mas enfim, então a gente tem bastante impacto aqui se der paraa gente sem querer rush, né, as coisas.

**Andre Da Silva Cardoso:** Não,

**Daniel Ricci:** Mas

**Andre Da Silva Cardoso:** sem querer não, com querendo. Todos nós aqui estamos enfocados, enfocados a espanhol, perdão. Estamos focados 100% na parada.

**Daniel Ricci:** porque tem uma outra preocupação minha que eu não sei se a gente vai conseguir resolver nessa leva agora emergencial é home fin em si mesmo.

  
  

### **00:25:35**

  

**Daniel Ricci:** Ele não tem grandes riscos pensando que a gente não movimenta dinheiro, a gente é só correspondente bancário. existe um risco, óbvio, de LGPD, de um monte de coisa, mas assim, se a gente não tem uma interface muito clara com acreditas, o nosso impacto vai ser limitado. Agora, se eventualmente a pessoa consegue entrar via home fin e fazer infiltração lateral para acreditas, aí pode ser catastrófico, entendeu?

**Andre Da Silva Cardoso:** Sì.

**Renato Zannon:** Sim. É, isso é uma possibilidade, tá? Por mais que a gente não tenha visto essa classe de vulnerabilidade nesse caso, eh, mas é uma possibilidade sim que não dá para descartar. Eh, mas outro risco aqui, além da questão de dados pessoais, que pode ser bastante impactante, né? A gente tá falando de uma base que tem centenas de milhares de CPFs, eh, que o atacante teve acesso e a gente teve sorte dele não ter filtrado porque ele poderia. Eh, então, além disso tudo, tem também credenciais de serviço que podem ser usadas maliciosamente, tá? E gerar bastante impacto financeiro para creditos. Então, por exemplo, a IPS da Tío, se ele começa a usar para enviar spam, para mandar mensagens, enfim, a gente fica com a conta depois.

  
  

### **00:26:44**

  

**Renato Zannon:** Eh, ou até em personar acreditas, tá? por exemplo, pega uma IP kid um e-mail, alguma coisa assim, começa a mandar fishing a partir do e-mail da do e-mail da Acreditas paraos clientes da Creditas,

**Andre Da Silva Cardoso:** Oh.

**Renato Zannon:** tá? Então pode ter bastante impacto aí mesmo fora da infraestrutura.

**Fonseca:** M.

**Renato Zannon:** Yeah.

**Andre Da Silva Cardoso:** Sim, perfeito. Então, continuamos nessa sequência. Tá claro para todo mundo os próximos passos?

**Renato Zannon:** E aí faz aquele corte lá fosse fosse e

**Andre Da Silva Cardoso:** Eh, Thago Eron,

**Renato Zannon:** aí

**Andre Da Silva Cardoso:** ajuda a colocar o Wendel e o Matias para ajudar vocês. Que que vocês acham? Precisa de mais alguém?

**Heron Ghellere Slovinski:** Eu acredito que não.

**Thyago Ranzula Nemeth:** também acho que vou M.

**Heron Ghellere Slovinski:** Agora,

**Lya Fantoni Oliveira:** E o Wendel e o Matias, eles estão atuando indiretamente aqui, tá, André? com as coisas que tão,

**Andre Da Silva Cardoso:** Perfeito.

**Lya Fantoni Oliveira:** né, caindo aí. Eles estão vendo, eles estão, eles não estão aqui,

  
  

### **00:27:46**

  

**Andre Da Silva Cardoso:** Ô,

**Lya Fantoni Oliveira:** mas eles estão atuando indiretamente.

**Andre Da Silva Cardoso:** maravilha. Só para saber mesmo,

**Daniel Ricci:** O o Luquinhas,

**Andre Da Silva Cardoso:** entendeu?

**Daniel Ricci:** o Luquinhas tá ajudando que o Luquinhas tem bastante contexto, né? Talvez ele consiga ajudar rápido também.

**Eduardo Maçan:** Eh, E e assim, se a gente tiver como paralelizar algumas dessas ações, eu colocaria mais alguém para fazer, para ver se a gente mata todas elas o quanto antes.

**Andre Da Silva Cardoso:** Sim,

**Daniel Ricci:** Éado,

**Lya Fantoni Oliveira:** Mas tem alquinhas,

**Daniel Ricci:** seria o Luquinhas, que ele tem contexto, só isso que eu quero dizer.

**Andre Da Silva Cardoso:** boa. Perfeito, Daniel. É,

**Lya Fantoni Oliveira:** como que

**Andre Da Silva Cardoso:** o Lucas tava participou na reunião hoje mais cedo, né, no Warroom. Ele tava lá e tava ajudando bastante também.

**Eduardo Maçan:** É, eu acho que vale a gente puxar ele da da Ifector ali. É uma situação de emergência, né?

**Andre Da Silva Cardoso:** Concordo.

**Eduardo Maçan:** Se precisar falar com alguém, acho que o o Decker e o e acho que o Daniel,

  
  

### **00:28:30**

  

**Daniel Ricci:** Decker

**Eduardo Maçan:** que é o o gestor dele também, né, de tec.

**Daniel Ricci:** Gonçalves.

**Eduardo Maçan:** É,

**Daniel Ricci:** Dem Ges.

**Eduardo Maçan:** a gente posso,

**Daniel Ricci:** Tá.

**Eduardo Maçan:** eu posso puxar os dois,

**Daniel Ricci:** É, se você preferir, mas pode ser, senão eu puxo aqui o que você acha melhor.

**Eduardo Maçan:** não tá?

**Daniel Ricci:** Beleza,

**Eduardo Maçan:** E vocês que puder então que daqui a pouco eu tenho uma reunião com o com o Ricardo.

**Daniel Ricci:** tranquilo.

**Eduardo Maçan:** Eh,

**Daniel Ricci:** Não, tá tranquilo.

**Eduardo Maçan:** então perfeito.

**Daniel Ricci:** Eu chamo eles aqui até te coloco em cópia, a gente resolve mais,

**Andre Da Silva Cardoso:** quiser me colocar também,

**Eduardo Maçan:** Sì.

**Andre Da Silva Cardoso:** Daniel. Então eu posso qualquer coisa eles podem me contactar também se precisarem de alguma informação

**Daniel Ricci:** tá?

**Andre Da Silva Cardoso:** extra.

**Daniel Ricci:** Então, beleza. E Luquinha, obrigado aí pela sua colaboração, né?

**Andre Da Silva Cardoso:** Obrigadaço.

**Daniel Ricci:** Vou a volta foram.

**Andre Da Silva Cardoso:** Eh eh Thiago Eron e Lucas, se vocês puderem ir nesse documento, quando vocês forem iniciando, marcando que vocês estão trabalhando já neles e seria só pra gente poder dar uma olhada que que tá sendo feito, que que tá sendo já atacado ou não, tá?

  
  

### **00:29:23**

  

**Eduardo Maçan:** ou ou também avisar no canal que aí a gente também pode botar o Cloud para atualizar

**Andre Da Silva Cardoso:** Lógico. Sim, sim.

**Eduardo Maçan:** aqui. M.

**Andre Da Silva Cardoso:** Maravilha. Perfeito. E 6 horas a gente 6:30 6:30 15 minutinhos eu peço um a gente faz um status. Pode ser um status update.

**Lya Fantoni Oliveira:** Beleza.

**Andre Da Silva Cardoso:** Eu sei que é chato a gente ficar em cima disso, mas o bagulho é sério, galera. Foi mal.

**Leandro Varella Tocachelis:** Beleza.

**Andre Da Silva Cardoso:** Car,

**Leandro Varella Tocachelis:** Acho que acho que faz sentido,

**Andre Da Silva Cardoso:** está

**Leandro Varella Tocachelis:** ô André, eh, aí se vocês quiserem fazer via, talvez. Sim, mas me coloca junto aí.

**Andre Da Silva Cardoso:** beleza. Eu vou atualizar essa reunião aqui para 6. 6 e 6:30. Eu vou basicamente editar ela e botar para 6:30 também. Aí aparece outra chamada. Beleza?

**Lya Fantoni Oliveira:** Boa.

**Andre Da Silva Cardoso:** Valeu, pessoal. Obrigadaço. Boa tarde.

**Lya Fantoni Oliveira:** Beleza.

**Eduardo Maçan:** Да.

**Lya Fantoni Oliveira:** Valeu,

**Eduardo Maçan:** Co?

**Lucas Roberto De Souza Silva:** Alô,

**Daniel Ricci:** Aí obrigado.

**Lucas Roberto De Souza Silva:** boa tarde.

**Daniel Ricci:** Давай.

  
  

### **A transcrição foi encerrada após 00:30:27**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr