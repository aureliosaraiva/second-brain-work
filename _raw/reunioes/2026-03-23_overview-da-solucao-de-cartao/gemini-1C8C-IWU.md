# ð Observações  

 23 de mar. de 2026

## Overview da solução de Cartão

Convidados [Amanda Ogoshi](mailto:amanda.ogoshi@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [João Vitor Monteiro Nandes](mailto:joao.nandes@creditas.com) [Sergio Orugian Scudelari Telles](mailto:sergio.telles@creditas.com) [Igor F A Rodrigues](mailto:igor.rodrigues@creditas.com) [Mateus Coradini Santos](mailto:mateus.coradini@creditas.com) [Charley Oliveira](mailto:charley.oliveira@creditas.com) [~~André Nery~~](mailto:andre.nery@creditas.com)

Anexos [Overview da solução de Cartão](https://www.google.com/calendar/event?eid=MXBlMDJmNDU4dDdvbTZ0c3NhODJwc3JpYWUgYXVyZWxpby5zYXJhaXZhQGNyZWRpdGFzLmNvbS5icg) 

Registros da reunião [Transcrição](?tab=t.9rmirqc14qzm) 

  

### Resumo

Revisão de planejamento para a oferta inicial de cartão de crédito focada em clientes "perfil ouro" no fluxo de autoequity com detalhes sobre a arquitetura e desafios de contratação.  
  
**Oferta de Cartão e Autoequity**  
A oferta de cartão de crédito será inicialmente para clientes de primeiro empréstimo e perfil ouro de autoequity, exigindo menos consultoria e integrando-se ao BSP Contracts. A única alteração na jornada do autoequity é a inclusão do cartão como um opt-in padrão, com limite mínimo de R$ 300.  
  
**Arquitetura e Integração com Pomelo**  
A arquitetura envolve a aplicação Credit Card e o Credit Card Adapter Pomelo, comunicando-se via Kafka, e usando 2 bancos de dados PostgreSQL para auditoria e domínios. A elegibilidade do cartão envolve uma política de KYC Light na Pomelo, com o retorno sendo traduzido para a aplicação.  
  
**Desafios de Desenvolvimento e Rollout**  
A jornada de desbloqueio do cartão requer biometria e deve estar concluída até quarta-feira, embora componentes cruciais como políticas de elegibilidade e desbloqueio estejam mockados. Um desafio de escopo significativo é a necessidade de a Creditas gerar e mesclar o PDF da fatura, pois a Pomelo não gera simulações de novo empréstimo.

### Detalhes

  - **Entrada na Oferta de Cartão de Crédito e Perfil do Cliente Inicial**: Sergio Orugian Scudelari Telles descreveu que a oferta de cartão de crédito será iniciada apenas para clientes que estejam realizando seu primeiro empréstimo (first low) e que sejam identificados como "perfil ouro" em autoequity. O perfil ouro foi escolhido para utilizar um fluxo que exige menos consultoria, permitindo etapas de autosserviço e ignorando outras, como o envio de fotos do veículo e comprovante de residência. Esse perfil também é necessário porque se integrará ao BSP Contracts, que é um requisito técnico essencial para gerar a CCB mãe e a CCB filhote ([00:00:00](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.nzyr1lva8x34)).
  - **Modificações na Jornada de Autoequity para Inclusão do Cartão**: A única modificação na jornada de autoequity será a inclusão de uma informação de que o cliente está contratando um cartão, que virá como \*opt-in\* por padrão, mas com a opção de \*opt-out\* se eles não quiserem o cartão. Não há modificação no valor de autoequity, apenas a adição de um cartão com um limite mínimo de R$ 300 para qualquer cliente que o aceite. O processo de análise de risco e cálculo da oferta permanece como está, mas na etapa de fechamento de pasta, é verificada a elegibilidade para o cartão ([00:01:39](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.b69vfyy76r6k)).
  - **Elegibilidade do Cartão e Integração com a Pomelo**: No fechamento da pasta em autoequity, é acionada uma política para verificar a elegibilidade do cartão e seus limites ([00:02:57](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.ciijoajx2dfq)). O processo de elegibilidade em autoequity verifica se o cliente é elegível nas políticas da Creditas, e se sim, um usuário espelho é criado na Pomelo, onde é executada uma política de "KYC Light". Se o cliente for aprovado na Pomelo, é registrado na Lua Application que eles são elegíveis ao cartão de crédito ([00:03:56](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.azn8ji7ksou9)).
  - **Fluxo de Contratação e Contratos**: Se a elegibilidade for positiva, o cliente é informado de que o cartão faz parte da oferta. Autoequity se comunicará com o Contracts para apresentar dois contratos ao cliente: um para o CCB e outro apenas de adesão ao cartão de crédito, que não gera CCB. Após a identificação da assinatura, o processo segue para a alienação da garantia, sem alterações no fluxo atual de autoequity ([00:05:09](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.pl9lk2pbbvcg)).
  - **Jornada de Desbloqueio e Desenvolvimento do Cartão**: Depois de a alienação ser confirmada por meio de um evento, o cliente pode iniciar a jornada de desbloqueio do cartão. Essa jornada inclui a criação de uma senha, a emissão do cartão virtual e a escolha da data de vencimento, o que criará uma linha de crédito para eles. Sergio Orugian Scudelari Telles mencionou que esta parte do desenvolvimento precisa ser concluída até quarta-feira ([00:06:16](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.qiwbfwds24b5)) ([00:20:03](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.mppw3au6tbvv)).
  - **Arquitetura de Componentes para o Cartão de Crédito**: A arquitetura principal consiste na aplicação Credit Card, que contém todas as regras de negócio do cartão, e no Credit Card Adapter Pomelo, usado para se comunicar com a Pomelo. A comunicação também envolve o Kafka, e são utilizados dois bancos de dados PostgreSQL: um de auditoria para chamadas à Pomelo e outro que armazena os domínios do cartão de crédito ([00:07:47](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.an0l7p9ca6r8)). Inicialmente, será utilizado o \*backoffice\* da Pomelo, mas a equipe acredita que precisará ter um próprio no futuro próximo, especialmente para auditoria e conciliação ([00:09:10](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.6y3rcoap69b5)).
  - **Fluxo de Onboarding e Comunicação com a LAP**: O autoequity se comunica com a Loan Application (LAP), onde o processo de fechamento de pasta aciona a parte de cartão de crédito, que realiza as etapas de elegibilidade, criação do cliente e KYC na Pomelo. O retorno do KYC da Pomelo é recebido por meio de um \*webhook\* pelo \*adapter\*, que o traduz para a aplicação. Após a elegibilidade ser confirmada, a comunicação é feita via evento Kafka para gerenciar a liberação do cliente após a assinatura e alienação ([00:10:23](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.5oilm4cnin4s)).
  - **Estrutura de Aplicações de Oferta e Fechamento de Pasta**: Aurelio Saraiva questionou a repetição dos contextos de "oferta" e "fechamento de pasta" nos desenhos, e Sergio Orugian Scudelari Telles esclareceu que são a mesma aplicação de autoequity, repetida no desenho apenas para ilustrar o processo ([00:11:28](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.6ovx6xxczvoh)). Sergio Orugian Scudelari Telles se comprometeu a montar um desenho mais detalhado da arquitetura, incluindo todos os componentes como BSP Contracts e Loan Application, até o final do dia ([00:12:32](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.z8quabfca7e9)).
  - **Experiência do Cliente e Limite Progressivo**: Na jornada de cartões em autoequity, o cliente visualiza uma tela de oferta onde pode optar por remover o cartão (\*opt-out\*), mas se não o fizer, segue o fluxo de contratação. São apresentadas informações sobre o uso do crédito pré-aprovado, como zero anuidade e controle total pelo Creditas. A funcionalidade de "limite progressivo" ainda está em discussão com os times de risco e experiência de crédito, e não está 100% definida ([00:13:46](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.g7274rpxrl8w)).
  - **Desbloqueio e Biometria no Aplicativo**: A jornada de desbloqueio do cartão no aplicativo exige o reconhecimento facial (biometria) ([00:18:59](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.tt2t718v4eap)). Sergio Orugian Scudelari Telles confirmou que a biometria não é apenas visual; a análise da biometria é salva em uma entidade para auditoria ([00:22:10](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.arlq0i3v0odr)). O desbloqueio do cartão é um gatilho que depende da verificação do status da biometria e da política de desbloqueio, garantindo que o cartão não possa ser desbloqueado sem a validação desses passos ([00:23:05](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.38s7q2scuihe)) ([00:26:44](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.a2gh9q2jwiji)).
  - **\*\*Desenvolvimento e \*Mocks\* Atuais\*\***: Para a entrega de quarta-feira, que inclui o fluxo de ativação do cartão, alguns componentes estão \*mockados\* (simulados). Especificamente, a política de elegibilidade e a política de desbloqueio estão \*mockadas\* ([00:24:53](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.3flv40ubc9mo)). Além disso, o BSP Contracts também está sendo desenvolvido por Mateus Coradini Santos e Igor ([00:25:56](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.ib7bsgetarix)).
  - **Transações e Persistência de Dados**: Atualmente, a equipe não está salvando os dados de transação localmente, contando com as APIs da Pomelo para obter informações "quentes", o que é um padrão para os clientes deles ([00:27:26](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.15isyg76ranq)). As informações de auditoria do processo de contratação (\*onboarding\*) estão sendo gravadas na Loan Application ([00:28:33](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.4egttsc3wnqo)).
  - **Visualização de Cartão Virtual e Senha**: A visualização dos detalhes do cartão virtual e a escolha da senha pelo cliente são realizadas por meio de \*iframes\* fornecidos pela Pomelo. Isso ocorre porque a Creditas não é PCI \*compliant\*, e esses dados de texto simples não passam pelos serviços internos ([00:29:11](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.e0thj8jokifv)).
  - **Status Atual dos Desenvolvimentos Pendentes**: Os componentes visuais do aplicativo estão adiantados, mas a integração do \*front-end\* com o \*back-end\* (BFF e app) está sendo construída. A parte de \*wallet\* (Apple e Google Pay) exige o preenchimento de formulários e o desenvolvimento de componentes para \*push provisioning\* nas próximas semanas ([00:31:09](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.oacl21kygwv6)).
  - **Desafio da Geração de Faturas em PDF**: O produto da Creditas não é tradicional, pois não tem rotativo ou pagamento mínimo. Em caso de não pagamento, um novo empréstimo do tipo autoequity com subproduto cartão de crédito é gerado ([00:35:31](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.5ov3atuzc8d)). A Pomelo não consegue gerar o PDF da fatura contendo a simulação desse empréstimo, exigindo que a Creditas gere o PDF e faça um \*merge\* ([00:36:32](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.7wznug6by0z)). Essa responsabilidade de geração de PDF não estava no escopo inicial e é um ponto de discussão ([00:37:47](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.vplyeig0cvbo)).
  - **Próximas Etapas e Cronograma (Ativação e Gestão do Cartão)**: Para ter o cartão funcional, a próxima etapa é finalizar as políticas para o \*onboarding\* sem \*mocks\* e concluir a jornada de desbloqueio, que será revisada em uma \*product review\* na quarta-feira ([00:37:47](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.vplyeig0cvbo)) ([00:42:54](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.soro8z25plx2)). As semanas seguintes incluem o \*discovery\* e desenvolvimento da visualização de transações e extrato, e, em seguida, a gestão da fatura ([00:39:04](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.u92g25yt892t)) ([00:42:54](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.soro8z25plx2)). A integração de transações com o Oracle via SFTP é um processo de \*background\* que será tratado depois ([00:40:00](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.ihb7171lsw5e)).
  - **Desafios no Rollout e Escala**: Sergio Orugian Scudelari Telles achou o plano de \*rollout\* agressivo, especialmente a escalada para a esteira inteira de autoequity e, subsequentemente, de equity. Aurelio Saraiva concordou que a escalada para a esteira inteira exigirá a revisão de algumas coisas e argumentou que a expansão do produto deveria ocorrer na esteira nova, para evitar a sustentação de dois produtos em esteiras antigas e novas ao mesmo tempo ([00:44:14](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.9lxjx0eevc1m)).
  - **Conceito de Limite de Crédito e Entidades**: Aurelio Saraiva e Sergio Orugian Scudelari Telles discutiram a necessidade de o limite de crédito ser uma entidade separada dos conceitos de empréstimo (\*loan\*) e cartão ([00:47:35](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.6wp3xjujm1ue)) ([00:49:59](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.9mrkilku45ek)). Essa entidade deve ser mais consistente e perdurar em vários ciclos de produtos, não se limitando apenas à garantia (colateral) ([00:47:35](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.6wp3xjujm1ue)) ([00:50:58](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.ukoa9fg3e15z)). Aurelio Saraiva mencionou que a gestão do limite deve ser automatizada e definida por regras claras, e não por processamento manual ou \*batch\* ([00:47:35](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.6wp3xjujm1ue)) ([00:51:47](https://docs.google.com/document/d/1QN4Z0AuyXnwSIoSLWzqXBqiRzppz2vhxLqT1C8C-IWU/edit?ouid=108913238464406425154#heading=h.25jify413id7)).

### Próximas etapas sugeridas

  - Sergio Orugian Scudelari Telles will montar e enviar a Aurelio Saraiva o desenho de arquitetura atualizado com todos os componentes hoje, para revisão.
  - Aurelio Saraiva will discutir com Anaú a questão dos próximos rollouts, além do primeiro, a fim de organizar o que é necessário para escalar.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=hNNdw4pWCRua-hkTbHogDxIWOAIIigIgABgDCA&detailid=standard)

# ð Transcrição  

 23 de mar. de 2026

## Overview da solução de Cartão - Transcrição

### 00:00:00

   
**Aurelio Saraiva:** Sì, me tá grande. Угу.  
**Sergio Orugian Scudelari Telles:** Então, a gente entra somente nas primeiras semanas, né? A gente vai entrar somente com clientes que estão fazendo seu first low e que estão no per que serão identificados como perfil ouro em autoequity. E aí, por que o perfil ouro? É uma forma da gente usar um fluxo hoje que ele exige menos de um consultor. É um fluxo que permite que a gente execute alguns steps como autosserviço e que a gente dê bypass em outros como eh envio das fotos do veículo, acho eh comprovante de residência. Eu sei que existem alguns alguns pulos ali dentro do processo atual de de autoequit. E esse perfil também é o perfil que tá integrando que na esteira de autoe equity vai entregar, vai integrar com BSP contracts. Integrar com BSP Contracts é um requisito que a gente tem, né, de técnico,  
**Aurelio Saraiva:** Угу.  
**Sergio Orugian Scudelari Telles:** porque é ele que vai executar a geração da CCB mãe e CCB filhote. OK?  
   
 

### 00:01:39

   
**Sergio Orugian Scudelari Telles:** É isso. Então, eh, dentro de autoequity, a gente vai ter o leadform, o lead. E aí, dentro da jornada de autoequity, um dos princípios do produto é fazer com que a gente tenha o menor modificação  
**Aurelio Saraiva:** Угу.  
**Sergio Orugian Scudelari Telles:** possível. Aí você vai ver que a única modificação é que a gente colocou um uma informação de que aquele cliente tá contratando um cartão também e ele pode ter a opção de um opt out. Vem como opt in por default. Ele pode remover se ele de fato não quiser o cartão, essas coisas. E a ideia é não mexer, a gente não mexe em valor de autoequity, a gente não modifica nada,  
**Aurelio Saraiva:** M.  
**Sergio Orugian Scudelari Telles:** a gente só tá acrescentando um cartão ali que vai ter um limite definido de mínimo de R$ 300 para qualquer cliente que aceitar ele. E clientes que tiverem um limite maior, a gente vai trabalhar ali em cima da da política de price. Mas então, lead for asis e faz a a análise de risco, faz o cálculo da oferta is eh no momento da esteira em que ele chega no fechamento de pasta, a gente também ele é ele é exis com  
   
 

### 00:02:57

   
**Sergio Orugian Scudelari Telles:** asterisco. A gente executa o fechamento de pasta com todos os steps que existem hoje lá dentro de autoequity da  
**Aurelio Saraiva:** Угу.  
**Sergio Orugian Scudelari Telles:** esteira. Porém, a gente tem um tempo em que ele identifica na LAP se a elegibilidade do cartão é verdadeira e se ele passou na esteira, né? Se existe de fato uma análise de onboarding de cartão de crédito salva na LAP. Se existir, ele vai jogar ali para BSP Contar isso. Mas vamos lá. Tem a política de contrato, beleza? Verifica elegibilidade limites. Só dar um PVP somente perfil ouro. Aciona política de elegibilidade, cartões de crédito. Beleza? E aí aqui somente fechamento da pasta porque é só momento,  
**Aurelio Saraiva:** Угу.  
**Sergio Orugian Scudelari Telles:** é só nesse momento que a gente sabe que ele é um perfil ouro na esteira de auto equity.  
   
 

### 00:03:56

   
**Sergio Orugian Scudelari Telles:** Eh, então o que que acontece? Auto equity bate no ed point aqui nosso para executar essa elegibilidade, tá, Aurélio? Aí aquele processinho interno, depois eu mostro para você também no na base de dados daquele workflow. Então ele passa o step, ele bate em política, ele verifica que o cliente eh é elegível nas políticas da Creditas. Sabendo que o cliente é elegível na política das da Creditas, a gente cria usuário espelho lá na Pomelo. Então a gente pega o nosso Person e salva na Pomelo. A gente executa a política de QYC da Pomelo, que é uma política que eles chamaram de QYC Light. que significa que eles não precisam receber documentos, eles só pegam os dados da pessoa e fazem uma análise do lado deles e retornam pra gente sim  
**Aurelio Saraiva:** M.  
**Sergio Orugian Scudelari Telles:** ou não ali que ele foi aprovado. Passou nesses steps, a gente escreve na Lua Application, a gente registra lá que esse cliente é legível no atributo de cartão de crédito dele, eh, que aqui tá um fluxo mais macro.  
   
 

### 00:05:09

   
**Sergio Orugian Scudelari Telles:** Então, tipo, ah, é legível, sim, aqui o IC pomelo. Beleza. Eh, executa aqui o IC. Só deixa eu definir a experiência da negativa para o cliente. Beleza. Se for negativa, o cliente nem vai saber que ele tem o cartão. Informa se o cartão faz parte da oferta. Beleza. Informou se o cartão faz parte da oferta, ele vai cair na em auto equity. Auto equity vai bater em contracts e vai dizer que ele vai mostrar, né, os dois contratos para ele. Um contrato é realmente uma CCB, o outro contrato é só de adesão na no cartão de crédito, não gera uma CCB. Identificou a assinatura, beleza? Ele vai pra parte ali de alienação da garantia, que é do fluxo atual. Hoje a gente não mexeu em nada. Eh, assim que a gente sabe que é elegível, a gente vai, ele fica, assim que a gente sabe que é alienado, a gente vai saber isso através de um evento que ele tá alienado.  
   
 

### 00:06:16

   
**Sergio Orugian Scudelari Telles:** A gente permite que o cliente faça os a jornada de desbloqueio do cartão. Então ele vai poder desbloquear o cartão dele, que é criar uma senha, eh, emitir o cartão virtual, pegar o cartão virtual, ele vai escolher a data de vencimento, a gente vai criar uma linha de crédito para esse cliente, essas coisas. Isso tá sendo desenvolvido agora, tá? A gente tem que terminar até quarta-feira. Eh, cara, eu acho que no geral de negócio é isso da originação de um cartão de  
**Aurelio Saraiva:** Ah,  
**Sergio Orugian Scudelari Telles:** crédito,  
**Aurelio Saraiva:** beleza. E beleza. E como é que tá o a parte de de arquitetura aí nesse que que o que que a gente tem de componente desenvolvido,  
**Sergio Orugian Scudelari Telles:** tá? Beleza.  
**Aurelio Saraiva:** fluxo,  
**Sergio Orugian Scudelari Telles:** Uhum.  
**Aurelio Saraiva:** né?  
**Sergio Orugian Scudelari Telles:** Vamos lá. É certo que tá o desenho aqui, ele tá um desenho menos componentizado, eh, mais de processo, mas eu deixa eu te explico tranquilamente.  
   
 

### 00:07:47

   
**Sergio Orugian Scudelari Telles:** Tã tã tã. Na prática, cara, que a gente tem. Vamos lá. A gente tem uma aplicação aqui do nosso lado que é a Credit Car. Ela, todas as nossas regras de negócio do cartão de crédito estão dentro dela e ela conversa com o adapter da Pomelo. Beleza?  
**Aurelio Saraiva:** Mhm.  
**Sergio Orugian Scudelari Telles:** A forma da gente se comunicar é com esse adapter e acredito que ele que ele a gente pode considerar ele um ACL também, mas que não tá, algumas coisas estão passando devido à entrega como a CL, mas a gente vai ter capacidade de fazer as abstrações de regras específicas por melo. É, a gente acabou de colocar o o um consumer do Cafka nele. Então ele vai interagir com o Cafka. Então de componentes, né? A gente tem as duas aplicações, a gente tem o Cafka, a gente tem dois bancos de dados, post grezum para cada serviço. O da Pomelo, praticamente hoje o banco é de auditoria, ele ele registra as chamadas que a gente faz na Pomelo e quem foram os autores das chamadas.  
   
 

### 00:09:10

   
**Sergio Orugian Scudelari Telles:** Nada além disso. O banco de dados de cartão de crédito, ele ele grava, eles têm todos os domínios, né, as entidades ali. Eh, e de resto é comunicação com outros serviços, tá? A gente aqui dentro, por exemplo, a gente não tem cash, camada de cash e a gente vai ter só BFF do aplicativo. A gente não tem um BFF de backofice, porque o backoffice a gente vai utilizar o da o da Pomelo eh de início,  
**Aurelio Saraiva:** Mhm.  
**Sergio Orugian Scudelari Telles:** mas eu acho que a gente não vai escapar de ter o nosso num futuro próximo, até porque o Becops da Pomelo existem propriedades que a gente não vê lá, sabe? em algumas entidades da Pomelo mesmo que a gente não consegue enxergar do lado deles. Eh, e a gente vai precisar ter, acho que uma auditoria de relacionada à conciliação, né, essas coisas, mas vamos lá. Ah, e a gente se comunica com a Lap também, né? Então, se a gente fal olhar pra jornada de de onboarding, né, um cliente a gente colocou, né, que ele tem oferta, então autoe equity.  
   
 

### 00:10:23

   
**Sergio Orugian Scudelari Telles:** Auto equity tem a comunicação dele com a L application. Eh, em auto equity, que eu tava falando, fechamento de pasta, ele cai na parte de cartão de crédito, onde a gente faz todos os steps lá que eu tinha comunicado, tinha falado, desculpa, de elegibilidade, de criação do cliente, da sessão de QIC na pomelo, etc. Tudo isso a gente tem registrado um workflow dentro do banco de dados e a gente recebe o retorno da do QIC.  
**Aurelio Saraiva:** Угуm.  
**Sergio Orugian Scudelari Telles:** Ele é assin a gente recebe da Pomelo através do nosso adapter. Ele recebe um web hook, o adapter traduz e devolve um que o útil para nós aqui dentro da aplicação. Eh, a gente tem uma integração com a L application. Quando a gente sabe que o cliente é legível, a gente sabe qual que foi aquela lap e a gente bate na lua. Depois disso é o comunicação via evento Cafca pra gente saber se foi assinado, se foi assinado da alienação, etc. pra gente fazer a liberação desse cliente.  
   
 

### 00:11:28

   
**Sergio Orugian Scudelari Telles:** Deixa eu pegar aqui. Hum.  
**Aurelio Saraiva:** О. Esse o oferta e o fechamento de pasta auto isso aí são coisas são aplicações de que contexto é que  
**Sergio Orugian Scudelari Telles:** É, é de alto. É auto equity.  
**Aurelio Saraiva:** isso,  
**Sergio Orugian Scudelari Telles:** É, são, é tudo autoe equity.  
**Aurelio Saraiva:** tá? Eh,  
**Sergio Orugian Scudelari Telles:** É.  
**Aurelio Saraiva:** é que é que eu fiquei na dúvida no desenho porque aí eh é que tem vários contextos aqui, né? E não, e parece que é são várias aplicações, mas na verdade são a mesma aplicação de várias vezes,  
**Sergio Orugian Scudelari Telles:** Exato. É, não, esse desenho,  
**Aurelio Saraiva:** né?  
**Sergio Orugian Scudelari Telles:** esse desenho foi feito num refinamento para que ficasse claro o que a gente faz, assim como esse daqui, ó, do que a gente tava fazendo do, tipo, você vai ver que o desenho se repete, é para praticamente um desenho para cada processo. O que eu tenho que atualizar e pra próxima semana é um de arquitetura mesmo, né?  
   
 

### 00:12:32

   
**Sergio Orugian Scudelari Telles:** Esse daqui foi o primeiro que a gente fez, mas eu vou montar um com todos os componentes. Eu eu vou fazer isso hoje até, tá? um mais parecido com isso, mais um de arquitetura mesmo. Todos os componentes, a gente tem que colocar aut, a gente tem que colocar a parte do cfa, o que que se comunica, tudo mais, tá?  
**Aurelio Saraiva:** Uhum.  
**Sergio Orugian Scudelari Telles:** BSP Contracts, Long Application,  
**Aurelio Saraiva:** De aplicação,  
**Sergio Orugian Scudelari Telles:** tudo só credit card e  
**Aurelio Saraiva:** a gente só criou aquela cri card,  
**Sergio Orugian Scudelari Telles:** credit card adapter pomelo.  
**Aurelio Saraiva:** só que só essas duas,  
**Sergio Orugian Scudelari Telles:** Só só essas duas.  
**Aurelio Saraiva:** né?  
**Sergio Orugian Scudelari Telles:** Não tem nada além disso. Deixa eu só pegar aqui o, deixa eu mostrar só para você uma coisa, né? Dentro da jornada de cartões de autoequity, o que a gente colocou foi o cliente ver aquela tela de oferta, que é o mesmo a mesma tela que existe lá hoje e no final até no appente tem que rolar para ele ver isso daqui.  
   
 

### 00:13:46

   
**Sergio Orugian Scudelari Telles:** Ele vai ver essa informação, como você pode usar seu crédito pré-aprovado. E o optim que a gente falou é, ele tem a opção de remover, tá vendo? Mas se ele não remover, passa pelo fluxo do de contratação.  
**Aurelio Saraiva:** อ  
**Sergio Orugian Scudelari Telles:** Eh, ele vê algumas informações, né? Tipo isso daqui, se ele quiser clicar no saiba mais, deixa eu só voltar, a gente mostra isso daqui para ele como funciona. Eh, crédito em conta, mais cartão de crédito, limite progressivo,  
**Aurelio Saraiva:** Угуm.  
**Sergio Orugian Scudelari Telles:** mais controle em caso de imprevisto, zero anuidade, controle total pelo Creditas. Essa parte de limite progressivo, cara, tá sendo discutido lá com o time de fin risk, de credit experience, como que vai ser feito esse processo, tá? Eh, aqui é muito mais uma venda de algo que tá que a gente sabe que vai existir, mas que não tá definido 100%. Se a gente vai fazer as análises para cada fechamento de fatura, como vai ser feito.  
   
 

### 00:14:56

   
**Sergio Orugian Scudelari Telles:** Eles est eles estavam numa discussão se ser viage maker, se ser via algum outro processo, por exemplo, de pré like préq usando núcleo. É uma discussão que tá tendo lá do time deles, mas que o time de dados já falou, cara, tipo, o time de crédito deveria ter uma aplicação a devolver isso, que eu acho que até o que eles estavam criando,  
**Aurelio Saraiva:** Угуm.  
**Sergio Orugian Scudelari Telles:** né, com o Edu Costa, Miriam, uma aplicação onde os contextos de pré-aprovado e e tipo limites de crédito estariam lá dentro. Eh, tá, é só isso. Então, se ele remove o cartão, simplesmente em autoe equity vai ficar registrado que ele removeu o cartão e não vai fazer a chamada aqui pro nosso onboard. É isso. E fica salvo na lap também que ele não aceitou, sabe? É isso.  
**Aurelio Saraiva:** Tá  
**Sergio Orugian Scudelari Telles:** E se ele e assim a gente não salva no clique do botão,  
**Aurelio Saraiva:** legal.  
**Sergio Orugian Scudelari Telles:** se ele aceitou ou não é salvo a hora que ele bate, vai pra próxima tela, a hora que ele entra e solicitar esse crédito.  
   
 

### 00:16:07

   
**Sergio Orugian Scudelari Telles:** Isso daqui é mera ilustração, sabe? o o loading a gente não faz nenhuma chamada até que ele clique no solicitares crédito. Quando ele bate no solicitares crédito, a gente valida e aí a gente salva na lap se ele aceitou ou não. É isso. Eh, aí, cara.  
**Aurelio Saraiva:** Tá? E da parte do Beleza, aí tem essa parte aí, né? E o desbloqueio do cartão, tá no fluxo ali no no app. Como é que tá  
**Sergio Orugian Scudelari Telles:** Tá dos bloqueio do capitão.  
**Aurelio Saraiva:** aí?  
**Sergio Orugian Scudelari Telles:** Tem bastante coisa, né? Isso daqui não vai ter agora solicitar cartão. Vamos entrar aqui. Ah, mas cara, teve atualizações isso daqui, né? OK. Beleza. É isso. No desbloqueio do cartão, quando ele entrar na home, ele tem o edit.  
   
 

### 00:17:45

   
**Sergio Orugian Scudelari Telles:** Eh, ele também vai ter uma aba de cartões aqui,  
**Aurelio Saraiva:** Mas essa aba de cartão só vai aparecer se ele tiver o cartão,  
**Sergio Orugian Scudelari Telles:** só se ele tiver o cartão.  
**Aurelio Saraiva:** né?  
**Sergio Orugian Scudelari Telles:** É isso. E tanto que a gente fez um end point para bater, né, e saber se o cliente tem um cartão ou não. Eh, mas o cartão de crédito, ah, por que que eu falei que mudou? Porque a gente não tava mostrando valor aqui.  
**Aurelio Saraiva:** Угу.  
**Sergio Orugian Scudelari Telles:** E aí entrou pessoal de negócio, produto falou e eu concordo que, cara, se eu não mostrar o limite, mano, dificilmente o cliente vai clicar ou vai entender que esse cartão já tem um limite, sabe? Eh, então vai, a gente vai mostrar qual é o valor que ele tem e se ele tem um cartão. Aí quando ele clicar no no desbloquear, ah, se for aba de cartão, tá aqui.  
**Aurelio Saraiva:** Tá aí. Então nessa parte aí eh a comunicação do do app tá indo direto com a Pomelo no SDK ou a gente tá passando pelos nossos pelos nossos serviços?  
   
 

### 00:18:59

   
**Sergio Orugian Scudelari Telles:** Não, não tem nenhum SDK. Vai sempre para usar serviços. Eh, bom, beleza. Aqui é, se fosse na aba, vamos pra parte boa. Aí tem a parte de biometria que a gente vai ter, que é o reconhecimento facial, beleza? Pro desbloqueio. Isso também tá sendo construído. Agora a gente vai ter a parte, como é hoje mesmo, o componente lá de biometria facial não muda  
**Aurelio Saraiva:** อือ  
**Sergio Orugian Scudelari Telles:** nada. Uma vez que ele tem um desbloqueio, só uma coisa, sabometria, é, uma vez que a gente valida, a gente entra na no onboarding do cliente. Mas isso tudo aqui tá, eu diria que o João deixou um asterisco, né? A gente tá vendo se precisa de fato ter essas animações e o objetivo dessas introduções, tá?  
**Aurelio Saraiva:** Угу.  
**Sergio Orugian Scudelari Telles:** Mas o que é importante aqui, a escolha da data de vencimento.  
   
 

### 00:20:03

   
**Sergio Orugian Scudelari Telles:** E aí, por que que ele tem que escolher a data de vencimento? Sem a data de vencimento, o cliente não consegue criar, a gente não consegue criar uma linha de crédito para esse cliente. Então, a gente tem configurado lá na Pomelo o produto. O produto tem qual é o tipo de cartão de crédito que a gente vai oferecer, então se é aquele gold, platinum, etc. A gente tem configurações de limite, de limite mínimo e máximo. A gente tem configurações de possíveis data de vencimento que a gente quer oferecer. Então aqui já tá, eu acho que já foi combinado pela Gabi. Essas três datas, elas são reais. Antes a gente tinha até mais data nesse desenho.  
**Aurelio Saraiva:** Угу.  
**Sergio Orugian Scudelari Telles:** A gente tem informações de, por exemplo, taxa de juros, eh, rotativo, essas coisas, mas que a gente não vai utilizar no nosso produto porque não é não faz parte dele, né? a gente não vai ter essa esse tipo de cobrança.  
   
 

### 00:21:04

   
**Sergio Orugian Scudelari Telles:** Bom, escolheu a data de vencimento, cara, ele já vai poder ver o cartão de crédito dele. Então,  
**Aurelio Saraiva:** Nesse ponto ele já,  
**Sergio Orugian Scudelari Telles:** na prática é já tá desbloqueado um  
**Aurelio Saraiva:** nesse ponto ele já tá desbloqueado, né?  
**Sergio Orugian Scudelari Telles:** cartão virtual, ele nasce desbloqueado,  
**Aurelio Saraiva:** Tá.  
**Sergio Orugian Scudelari Telles:** mas ele precisa, ele precisa ter uma associação por baixo dos panos. Aqui a gente criou a linha de crédito, a gente criou o cartão digital e a gente fez a associação do cartão com essa linha de crédito. É, é,  
**Aurelio Saraiva:** Uhum.  
**Sergio Orugian Scudelari Telles:** são é um encadeamento de chamadas para que isso aconteça,  
**Aurelio Saraiva:** Dúvida, o a biometria que a gente fez ali para desbloquear essa etapa aí,  
**Sergio Orugian Scudelari Telles:** tá?  
**Aurelio Saraiva:** né? Eh eh como que a gente tá tratando ali, né? A gente tá, quando a gente vai fazer a liberação do cartão, a gente pega o ID da biometria e verifica o estático ali do que a gente foi criado ali assim, ou a gente tá fazendo uma biometria só eh tipo eh, só visual, sabe?  
   
 

### 00:22:10

   
**Aurelio Saraiva:** e não fazer nada por baixo.  
**Sergio Orugian Scudelari Telles:** Não, a gente salva, a gente tem uma entidade que inclusive eu tava vendo um PR que a Duda subiu  
**Aurelio Saraiva:** Угу.  
**Sergio Orugian Scudelari Telles:** agora e a gente tava usando essa entidade para ter as análises do que o pomelo. E a gente deixou ela agora um pouco mais genérica para ela salvar também análises de biometria. Ela chama background check, mas agora como a gente tem essa biometria, eu não sei se faz sentido esse nome para ela. Eh, eu vou pensar aqui, mas a ideia é que ela consiga salvar esses dois tipos de análise que a gente solicita ou outro tipo de  
**Aurelio Saraiva:** Угу.  
**Sergio Orugian Scudelari Telles:** análise. Então, por que isso? Eu não sei se a gente vai ter que fazer de tempos em tempos essa execução do background checkelo, sabe? Ou não. Se eu fiz uma vez na vida, nunca mais faço. Mas é uma forma da gente salvar auditorias aqui de que a gente fez alguma análise daquele cliente, né?  
   
 

### 00:23:05

   
**Sergio Orugian Scudelari Telles:** Então, a gente tem, a gente salva o ID da biometria e a gente espera a resposta síncrona para salvar a o resultado final da análise. Eu eu não cheguei tão perto  
**Aurelio Saraiva:** Mas o mas o acionamento pra gente desblocar o cartão,  
**Sergio Orugian Scudelari Telles:** de  
**Aurelio Saraiva:** eu só tô fazendo verificando o status dessas operações.  
**Sergio Orugian Scudelari Telles:** É, sim.  
**Aurelio Saraiva:** Acho.  
**Sergio Orugian Scudelari Telles:** É, você verifica o status e aí você tem os gatilhos, né? volta o consumer, você termina a análise,  
**Aurelio Saraiva:** Ah,  
**Sergio Orugian Scudelari Telles:** terminando a análise é possível que seja desbloqueado.  
**Aurelio Saraiva:** ah, tá. Não, eu eu pergunto isso aí porque a gente tem vários casos aqui que a gente usa biometria,  
**Sergio Orugian Scudelari Telles:** Uhum.  
**Aurelio Saraiva:** mas é uma biometria shake, né? Eh,  
**Sergio Orugian Scudelari Telles:** Tá.  
**Aurelio Saraiva:** a faz a biometria e e só que aí o processo por baixo, né? W end point, eu poderia simplesmente chamar ele diretamente, sem fazer a biometria que ele desbloquea o cartão de qualquer jeito, por exemplo.  
   
 

### 00:24:00

   
**Aurelio Saraiva:** Ou ou ou ação, né? A gente tem várias situações desse tipo aí,  
**Sergio Orugian Scudelari Telles:** Mhm.  
**Aurelio Saraiva:** por exemplo, né? A tela de edição de dados dados pessoais do da da pessoa no no aplicativo lá eles pedem biometria antes de entrar para edição de dados dos pessoais, sabe? Eh,  
**Sergio Orugian Scudelari Telles:** Uhum.  
**Aurelio Saraiva:** só que ela é puramente em interface. Se se do aplicativo eu bater no point direto lá para editar os dados,  
**Sergio Orugian Scudelari Telles:** Entendi.  
**Aurelio Saraiva:** né? Eh, eu edito os dados sem passar pela biometria. Então, por isso que eu perguntei da da questão dessa, sea, a gente realmente tá verificando se realmente foi feita uma biometria e que a biometria realmente tá válida? É só esse tempo cheque, né? Mas beleza,  
**Sergio Orugian Scudelari Telles:** Não, perfeito.  
**Aurelio Saraiva:** entendi aí já.  
**Sergio Orugian Scudelari Telles:** a gente tá em tudo que a gente tá fazendo aqui, a gente tá buscando um desenho que a gente tem as informações se a gente precisar consultar, tá?  
   
 

### 00:24:53

   
**Sergio Orugian Scudelari Telles:** E essa parte de modelagem tá sendo bem bem bem rígido em ter as informações. Eh, a gente salva o Bom, aí beleza. Aí cartão de crédito, aí ele vai ter as funcionalidades. Até uma das entregas dessa semana. para quarta-feira até se você quiser participar lá da de quando a gente for mostrar, né, a gente mostra para Nalu, para Gabi, o fluxo acontecendo de fato,  
**Aurelio Saraiva:** Угу.  
**Sergio Orugian Scudelari Telles:** inclusive mostrando os dados que estão sendo gerados por baixo, a gente vai mostrar o fluxo de ativação do essa jornada de ativação. Então é o desbloqueio do cartão, né, com tudo isso funcionando. Só que tem coisas que, cara, estão mocadas. por exemplo, a parte de política, eles devolveram paraa gente na sexta-feira eh o que eles fizeram lá, mas existem algumas dúvidas que a gente tá tirando, a gente tirou ao longo do final da sexta e vai tirar hoje também, sabe? Então, política tá mocado.  
   
 

### 00:25:56

   
**Sergio Orugian Scudelari Telles:** Eh, a gente fez um end point fake só para continuar o fluxo. Que mais tá mocado? BSP Contracts tá sendo desenvolvido, inclusive o Mateus e o Igor, eles vão estar na agenda depois, eles que estão ajudando lá o time de BSP. Eh, que mais tá mucado, turma, vocês vocês lembram? Acho que é isso, né?  
**Mateus Coradini Santos:** as duas,  
**Sergio Orugian Scudelari Telles:** Do restante biometria.  
**Mateus Coradini Santos:** né, as duas políticas, na verdade,  
**Sergio Orugian Scudelari Telles:** É  
**Mateus Coradini Santos:** a gente tem duas políticas, uma de elegibilidade,  
**Sergio Orugian Scudelari Telles:** como desbloqueio.  
**Mateus Coradini Santos:** né,  
**Sergio Orugian Scudelari Telles:** É.  
**Mateus Coradini Santos:** e uma desbloqueio.  
**Aurelio Saraiva:** M.  
**Mateus Coradini Santos:** Isso.  
**Sergio Orugian Scudelari Telles:** É, é, inclusive, Aurélio, valeu por me lembrar, Mateus. Nesse, dentro desse fluxo desbloqueio, a gente vai bater numa política, a gente vai fazer a biometria.  
   
 

### 00:26:44

   
**Aurelio Saraiva:** Certo.  
**Sergio Orugian Scudelari Telles:** E eu acho que é isso.  
**Aurelio Saraiva:** Что?  
**Sergio Orugian Scudelari Telles:** E aí é isso tudo, né? Política desbloqueio dando OK, a biometria dando OK, a gente vai permitir que o que faça toda essa criação da linha de crédito, cartão, associação, essas coisas. Tem tem mais essa política ainda, cara.  
**Aurelio Saraiva:** Ah,  
**Sergio Orugian Scudelari Telles:** É, é isso. E aí ele entra nessa jornada, cara. Aí vamos andar um pouquinho aqui,  
**Aurelio Saraiva:** perfeito.  
**Sergio Orugian Scudelari Telles:** mas essas coisas ainda não estão sendo feitas. A gente vai refinar inclusive para essa semana. Então, a parte de transações eh do cartão de crédito que a gente vai ter que ter,  
**Aurelio Saraiva:** Isso aí a gente bate tudo, tudo direto da pomela, a gente não salva nada do nosso lado, estruturações, nada, né?  
**Sergio Orugian Scudelari Telles:** a gente não tá salvando nada, Aurélio, até porque a gente nem sabe, cara, o que vai precisar no futuro,  
   
 

### 00:27:26

   
**Aurelio Saraiva:** Угу.  
**Sergio Orugian Scudelari Telles:** o que não. A ideia é, vamos pro Family Friends, assim, vamos executar MVP e aí depois a gente começa a entender o que de fato, tipo, poderia ter um cash do nosso lado, sabe? Eh, que não muda, o que muda, essas coisas. Inclusive, a gente teve uma conversa, não sei se foi na sexta-feira ou se foi na quinta, tô meio perdido com os com a galerinha da Pomelo e eles falaram, eu perguntei se é normal que a gente, tipo, bata neles para todas as nossas requests, a gente pegar informação quente. Eles falaram que é é o padrão normal dos clientes deles mesmo, usarem as APS deles para mostrar essas  
**Aurelio Saraiva:** Pelo menos a gente não vai derrubar a gente.  
**Sergio Orugian Scudelari Telles:** informações. Fala aí, Mateus.  
**Mateus Coradini Santos:** um lance que não sei se você já explicou para ele, eu cheguei meio atrasado. O lance que a gente tá fazendo, Aurélio é gravando lá na LOAM os process, que é um um conjunto de etapas que o cara passou, né, lá na LOA e aí fica tanto de auditoria lá na LOA,  
   
 

### 00:28:33

   
**Aurelio Saraiva:** M.  
**Mateus Coradini Santos:** né,  
**Sergio Orugian Scudelari Telles:** na  
**Mateus Coradini Santos:** gravada para isso. Na low application, é verdade.  
**Sergio Orugian Scudelari Telles:** loation  
**Mateus Coradini Santos:** Agora eu tô com dois caras de lowan também. É isso, na low application. E aí fica essa comunicação, né? Então ela vê centralizadora da informação também do do processo do  
**Sergio Orugian Scudelari Telles:** na jornada,  
**Mateus Coradini Santos:** cartão.  
**Sergio Orugian Scudelari Telles:** mas da jornada de contratação, né, do onboard.  
**Mateus Coradini Santos:** Isso.  
**Sergio Orugian Scudelari Telles:** da da aplicação  
**Mateus Coradini Santos:** Dombardinho.  
**Sergio Orugian Scudelari Telles:** mesmo,  
**Mateus Coradini Santos:** Ah, acho que o desbloqueio também seria interessante a gente gravar depois, né?  
**Sergio Orugian Scudelari Telles:** é que o desbloqueio já não é jornada de contratação, entendeu?  
**Mateus Coradini Santos:** Aí já virou,  
**Sergio Orugian Scudelari Telles:** Já virou,  
**Mateus Coradini Santos:** já virou.  
**Sergio Orugian Scudelari Telles:** já é pósordinação.  
   
 

### 00:29:11

   
**Mateus Coradini Santos:** Tá.  
**Sergio Orugian Scudelari Telles:** Aí a Loan já não é mais entidade para Luan Application não é mais entidade para isso.  
**Mateus Coradini Santos:** Isso, isso.  
**Sergio Orugian Scudelari Telles:** Eh,  
**Mateus Coradini Santos:** Boa.  
**Sergio Orugian Scudelari Telles:** não. Beleza. Aí tem a parte do ah de detalhes do cartão virtual. Isso daqui, cara, eh, como a gente não é psic psy, nossa, a gente não é PC compliance, eh, a gente tem que mostrar um iframe da pomelo aqui dentro. Ora, é essa  
**Aurelio Saraiva:** Ah, tá. Essa essa parte aí que que eu tava achando que a gente ia usar o nosso DK,  
**Sergio Orugian Scudelari Telles:** parte  
**Aurelio Saraiva:** mas é belão,  
**Sergio Orugian Scudelari Telles:** é pomelo.  
**Aurelio Saraiva:** né?  
**Sergio Orugian Scudelari Telles:** Inclusive quando a gente vai digitar a senha, o cliente vai escolher a senha dele. É um iframe também da Pomelo. Ass. Então, nada disso passa por nós assim, né?  
   
 

### 00:30:04

   
**Sergio Orugian Scudelari Telles:** PL Text, eh, direto com Pomelo. A única coisa que a gente faz é pegar um token da Pomelo e a gente mandar usar esse token para pegar essa essas informações. É um token diferente, não é o token da aplicação, é um token de visualização mesmo. Então eles conseguem ter registro de quando a gente pediu token, quando chamou o código, etc. O que a gente consegue ter dentro dele é modificar um pouquinho o CSS, mas eu não sei em qual nível a gente vai chegar, cara, se vai chegar nesse nível ainda, porque a gente não começou isso. Eh,  
**Aurelio Saraiva:** Tá legal.  
**Sergio Orugian Scudelari Telles:** espero que sim, que a gente consiga chegar nesse  
**Aurelio Saraiva:** Tá. O o dúvida,  
**Sergio Orugian Scudelari Telles:** nível.  
**Aurelio Saraiva:** eh, talvez eh dentro dessa estrutura aí, por tanto de app quanto outros cls aí, né? Eh, o que que a gente tem pronto? Eh, o que que o que que ainda tá pendente ainda, tá? tanto em termos de de experiência quanto também eh serviços e background que a gente tem que desenvolver, né, para fazer  
   
 

### 00:31:09

   
**Sergio Orugian Scudelari Telles:** Tá, cara, do app, o que eu sei é o João, Vittor e o Charlie, eles adiantaram todos os componentes, gráficos. Então, tudo que a gente enxerga aqui de componentes, eles andaram bem. Tudo que não precisa de, como que não é online, né? Não precisa de integração com back end, eles andaram. A primeira integração com o back end eles iniciaram na sexta-feira, que é a parte de consulta, né, do de um de um cliente para saber o status daquele cliente dentro do produto de cartão. Então, quero bater com Person ID e saber se ele tem um cartão de crédito. Eh, eles iniciaram na segunda e essa e entre hoje, amanhã e até quarta-feira a gente começa a ter essa integração pronta. Então, parte de BFF, integração com app, isso tá sendo construído agora, a parte de transação, mas a parte de componentes visuais tá tá bem adiantado. E a parte de wallet,  
**Aurelio Saraiva:** Угу.  
**Sergio Orugian Scudelari Telles:** a parte de wallet, a gente vai preencher os formulários do Google, depende de nós.  
   
 

### 00:32:23

   
**Sergio Orugian Scudelari Telles:** Acredito que o da Apple, a gente vai preencher o formulário da Pomelo e eles preencham da o da Apple. E aí a gente vai começar nas próximas semanas a desenvolver o componente lá para fazer o acho que é chama push provisioning que eles chamam, né? que a o cadastro do cartão de crédito dentro da wallet direto pelo nosso aplicativo. É isso. Para families in friends, a gente consegue habilitar um ID de cartão.  
**Aurelio Saraiva:** Okay.  
**Sergio Orugian Scudelari Telles:** Eles conseguem colocar no que eles chamam lá de whitelist, que era o whelist o nome. Então a pomelo consegue falar: "Cara, esse cartão eu autorizei". E aí a o nosso cliente do Family Friends vai conseguir cadastrar o cartão dele dentro da wallet, mas não pelo push provisioning, vai cadastrar porque tá em hard coded lá aquele código do cartão. Mas aqui tem tudo, ó. Parte de gerenciamento de alterar alteração de vencimento, já tá desenhado também do cartão de crédito, a parte de gerenciamento de senha.  
   
 

### 00:33:29

   
**Sergio Orugian Scudelari Telles:** Essa parte aqui, provavelmente, a gente vai usar um, é um Face ID, né? A biometria do dispositivo, sabe? Eh, a gente tava até comentando qual que seria o nome, mas não seria a biometria facial,  
**Aurelio Saraiva:** M.  
**Sergio Orugian Scudelari Telles:** seria a biometria do dispositivo ali, onde ele digita senha, etc. Parte de ajuda, parte de contestação de compra,  
**Aurelio Saraiva:** Так.  
**Sergio Orugian Scudelari Telles:** que provavelmente vai ser uma das últimas coisas que a gente vai fazer, eh, se ele teve um problema ou não. Isso daqui a gente nem chegou a modelar se a gente vai salvar algo do nosso lado ou não. Provavelmente eu eu salvaria. E a parte de fatura, cara, fatura também tá em discussão. E fatura aqui a gente tem um problema. Eh, eu vou te explicar qual é,  
**Aurelio Saraiva:** อ  
**Sergio Orugian Scudelari Telles:** mas a parte visual, beleza, de fatura e tranquila, mas a nossa, o nosso problema da fatura tá no PDF e eu vou É isso.  
   
 

### 00:34:33

   
**Sergio Orugian Scudelari Telles:** Tem parte de pagamento de uma fatura. Pagamento de uma fatura só é possível também quando a gente tem um boleto, né? Senão é, eu também explico dor disso daqui, mas vamos lá. De aumento de limite, tá? Tá um produto um produto completo assim no desenho. O desenho foi fácil, né? Tá pronto. Mas vamos lá. O que que eu vou falar da ah da fatura, cara? A fatura tem um tem um uma questão, Orélio. Que que acontece? O nosso produto, como todos sabem, não é um produto tradicional do mercado. Quando a gente entra na fatura, deixa eu abrir aqui, cara, a gente fala especificamente  
**Aurelio Saraiva:** Угуm.  
**Sergio Orugian Scudelari Telles:** disso. Esse é um modelo de fatura da Pomelo.  
   
 

### 00:35:31

   
**Sergio Orugian Scudelari Telles:** E aí a gente tem, tipo, totalo, pagamento mínimo, período, fechamento, vencimento, essas coisas. Tem o desenhinho. Mas o que que acontece, velho? Esse cara aqui, opções de parcelamento, isso é montado de acordo com a configuração do que eu falei lá, do Affinity Group, mais produto, mais linha de crédito do cliente.  
**Aurelio Saraiva:** Certo.  
**Sergio Orugian Scudelari Telles:** E o problema é, nós não vamos ter isso. A gente não não, como a gente falou,  
**Aurelio Saraiva:** Угуm.  
**Sergio Orugian Scudelari Telles:** o nosso produto não tem rotativo, a gente não tem pagamento mínimo, ou paga tudo ou é executado um um empréstimo do tipo autoe equity com subproduto lá, cartão de crédito. A questão é que a gente tem que mostrar pro cliente, se ele não pagar, o que que vai acontecer. E aí é como se a gente tivesse que mostrar a nossa simulação do empréstimo que vai ser gerado caso ele não pague. É isso.  
   
 

### 00:36:32

   
**Sergio Orugian Scudelari Telles:** E aí a gente não consegue colocar essa informação dentro da das funcionalidades que a Pomelo tem. A gente vai ter que colocar na mão mesmo do PDF. E a Pomelo falou: "Cara, eu não consigo fazer isso e eu não conseguiria entregar antes do que três desse ano ou algo desse tipo". A minha sugestão é, nós temos uma PI aqui que devolve todos os dados da fatura e aí são duas sugestões, na verdade. A primeira sugestão é vocês consomem, vocês geram PDF e a segunda é cara a gente te entrega o PDF, vocês fazem um merge de PDF, que eu nos meu, no meu tempo gerar PDF na mão era terrível. Hoje deve ter várias libs que a gente consegue acho que gerar em HTML. transformar, né? Mas ficaria sobre sobre a nossa responsabilidade, a geração de um PDF. Isso tá sendo discutido eh por produto, o que que deveria ser aí? A a Fabi,  
**Aurelio Saraiva:** M.  
**Sergio Orugian Scudelari Telles:** a Fabi, desculpa, a Gabi, ela ela montou até esse documento que eu não li ainda, ela mandou ontem à noite esse documento.  
   
 

### 00:37:47

   
**Sergio Orugian Scudelari Telles:** E deixa eu até, cara, nem sei se eu tenho, mas ela mandou no grupo que tá todos os devs, tá? Isso daqui no nosso. Mas aí ela colocou algumas coisas aqui para paraa gente ler, cara, que eu nem eu confesso que nem li. Eh, é isso, velho. Tipo, então isso daqui me dá medo. Se ficar as faturas na nossa mão, a geração, é mais uma coisa pra gente fazer que não tava no escopo  
**Aurelio Saraiva:** Entendi.  
**Sergio Orugian Scudelari Telles:** inicial.  
**Aurelio Saraiva:** Tá. Mas o o olhando assim pro que tá de tudo assim, o que que onde onde que a gente tá assim, né, pra gente ter o cartão já um sei lá funcionando,  
**Sergio Orugian Scudelari Telles:** Uhum.  
**Aurelio Saraiva:** né?  
**Sergio Orugian Scudelari Telles:** A gente tá na ativação do cartão, então a gente tá, a gente precisa ter finalizado as políticas pra gente deixar o onboarding sem nenhum mock. O onboard funcionando, a gente tem um cliente elegível ao cartão.  
   
 

### 00:39:04

   
**Sergio Orugian Scudelari Telles:** Cliente elegível, ele vai fazer a jornada de desbloqueio, que é o que a gente tá desenvolvendo para entregar na quarta-feira. Eh, a gente vai ter um cartão para ser utilizado. Aí o que a gente vai montar agora é a visualização de transações e o extrato, né, do que é o extrato, na verdade, do cartão. Tendo isso, a gente vai depender do fechamento da fatura. Tendo fechamento de fatura, acho que a gente consegue ter uma jornada, um fluxo feliz de início e fim. E vai ficar para para Families and Friend, até a entrega do Families and Friends, a parte de os corner cases, no meu ponto de vista, que são eh, desculpa, também da da parte de originação, o que o pessoal tá fazendo em BSP Contracts, que é o a CCB, mãe e filha, eh, acontecerem. Depois disso, é gestão do cartão. Tendo a gestão do cartão, é fechamento de fatura, cara.  
**Aurelio Saraiva:** Угу.  
   
 

### 00:40:00

   
**Sergio Orugian Scudelari Telles:** E aí tem esse ponto da da fatura pra gente definir. Tem também os fluxos em background, que é a gente integrar as transações com Oracle. Mas esse processo eu não tenho tanto medo, porque ele não tem interface. Eh, é simplesmente pegar um arquivo no SFTP da Pomelo D -1. O arquivo é gerado em D + 1 com as informações de D -1. eh e integrar com Oracle, velho, essa parte nossa burocrática de de conciliação ali contáb essas coisas. Eu diria que é isso. Depois são corner cases, eh, parte de contestação de compra, eh, a parte de não paguei a fatura, preciso gerar uma um um novo auto equity ali com subproduto, cartão de crédito no valor da fatura vencida e preciso ter a recorrência de processamento de limite, né? Por exemplo, quando o cliente não paga e a gente emite um autoe equity, eh, o limite dele na nossa mão vai ser analisado. Cara, falta essas coisinhas, bastante coisa.  
   
 

### 00:41:26

   
**Sergio Orugian Scudelari Telles:** A gente tem um, deixa eu mostrar.  
**Aurelio Saraiva:** Tá, mas a a gente então a gente tá praticamente a tá um track aí pro com que com as datas também, né?  
**Sergio Orugian Scudelari Telles:** Cara, estamos. Mas quer ver? Ó, deixa eu te mostrar essa cara, a parte de gestão, a o Anderson, a Gabi e a Nalu trabalharam forte nos na última semana. Deixa. Cadê o desenho da Nal? Ela falou que tava aqui. Alguém sabe, pessoal, onde tá aquele calendário que a Lu fez?  
**Amanda Ogoshi:** Ela falou que tava no meiro  
**Sergio Orugian Scudelari Telles:** Então,  
**Amanda Ogoshi:** mesmo.  
**Sergio Orugian Scudelari Telles:** mas eu tô no miro que lembra que eu até fui,  
**Amanda Ogoshi:** Deixa eu ver,  
**Sergio Orugian Scudelari Telles:** eu tava tirando o print, ela falou: "Ah, nem precisa tirar o  
**Amanda Ogoshi:** né? Deixa eu ver se eu acho aqui.  
**Sergio Orugian Scudelari Telles:** print aqui.  
   
 

### 00:42:54

   
**Aurelio Saraiva:** Угуm.  
**Sergio Orugian Scudelari Telles:** Achei, tá pequenininho, ó. A gente tem esse cara aqui, meu que é discovery, refinamento ou desenvolvimento e o que tá sendo feito. Então, para essa semana a gente vai ter o discovery da parte de transação, que é o que eu te falei. A gente tá no desenvolvimento que é a gente tá chamando aqui de arranjo de CCBs, a ativação do cartão, ó, como eu te falei aqui na quarta-feira a gente vai fazer uma o product review dela. E aí a gente entra nessa gestão do cartão, beleza? Aí na outra semana, fatura, a gente vai entrar no descover de fatura, refinamento, transação, a gente desenvolve transação e gestão do cartão também paralelo a gente entra nesses dois caras. Eh, aí é isso, velho. Depois inadimplência, depois gestão de limites, fazer o fluxo topapo, conhecer o limite do cartão mais longo,  
**Aurelio Saraiva:** Não.  
**Sergio Orugian Scudelari Telles:** que é a parte que eu falei da gente ter uma recorrência de consulta do mecanismo ali no nosso de gestão de de crédito, né?  
   
 

### 00:44:14

   
**Sergio Orugian Scudelari Telles:** Eh, na place wallets, ó. E aí aqui essa semana é aqui é o rollout, mas meu depois do rollout a gente vai ter um monte de coisa. Inclusive, cara, uma coisa que eu, né, é que a gente, eu achei o rollout bem agressivo depois do dos perfis dos clientes, sabe? Tipo, ah, vai entrar perfil ouro até tal data. Depois a gente vai colocar,  
**Aurelio Saraiva:** Так.  
**Sergio Orugian Scudelari Telles:** eh, tipo, a esteira de auto equity inteira, depois a esteira de equit inteira, a gente vai permitir top pros cantes ativos. Tipo, tem bastante coisa.  
**Aurelio Saraiva:** É o depois da eh para escalar para este inteira, a gente vai precisar rever algumas coisas, né? a gente precisa eh organizar,  
**Sergio Orugian Scudelari Telles:** É, então Não.  
**Aurelio Saraiva:** né, para poder conseguir escalar, né, assim, entendo que a gente fez um monte de coisas que a gente precisa rever porque a gente precisa acelerar o MVP,  
**Sergio Orugian Scudelari Telles:** Eu concordo.  
**Aurelio Saraiva:** sabe?  
   
 

### 00:45:19

   
**Aurelio Saraiva:** Mas muito provavelmente a gente não vai conseguir escalar dessa forma,  
**Sergio Orugian Scudelari Telles:** É, eu concordo.  
**Aurelio Saraiva:** né?  
**Sergio Orugian Scudelari Telles:** Mas assim, aí aí eu vou pedir sua ajuda para você também trazer essa visão, porque a galera tá horrojada, sabe?  
**Aurelio Saraiva:** É, até até porque, né, assim, o MV ele deveria nascer na esteira,  
**Sergio Orugian Scudelari Telles:** Eu coloquei meus pontos também.  
**Aurelio Saraiva:** na esteira atual, né, mas eh a expansão desse produto deveria acontecer na na esteira nova e não na esteira não na  
**Sergio Orugian Scudelari Telles:** E  
**Aurelio Saraiva:** esteira atual, né?  
**Sergio Orugian Scudelari Telles:** perfeito.  
**Aurelio Saraiva:** Então, um ponto, um ponto aí eh que a gente precisa discutir até e porque é importante, né, queira nova não vai est se for dos leads, ela vai est com limitações ainda, tipo primeiro cliente ouro e depois é a gente vai expandindo algumas capacidades, ou seja, não vou eu não vou ter a esteira inteira, né? E eu não posso ficar sustentando dois produtos na esteira antiga e na esteira nova ao mesmo tempo, né? ser que eu quero desligar a  
   
 

### 00:46:16

   
**Sergio Orugian Scudelari Telles:** Perfeito, cara. Eu eu embaixo.  
**Aurelio Saraiva:** interativa.  
**Sergio Orugian Scudelari Telles:** Eh, e repente não tem retrabalho, né, cara? Eh, eu acho que assim,  
**Aurelio Saraiva:** Ja.  
**Sergio Orugian Scudelari Telles:** em suma, eu vou eu eu vou atualizar o desenho hoje dos componentes. Isso é algo que já tava no meu roap para pra gente ter essa arquitetura up to date. Que mais?  
**Aurelio Saraiva:** Beleza.  
**Sergio Orugian Scudelari Telles:** Isso.  
**Aurelio Saraiva:** Me manda depois aí o desenho para dar uma olhada também e aí eu vou ver. Eh, cara, eu vou trocar uma ideia depois com Anaú pra gente ver a questão do rollout depois disso. Não, o primeiro rollout, né, mas o os próximos aí,  
**Sergio Orugian Scudelari Telles:** Sim, o plano  
**Aurelio Saraiva:** né, que a gente vai precisar organizar algumas coisas para poder escalar, senão a gente não vai conseguir escalar, até porque eh eu acho que a gente precisa organizar melhor o que que é essa entidade cartão de crédito cartão dele acredit, né?  
   
 

### 00:47:35

   
**Aurelio Saraiva:** Beleza, tem ali o credit card, né? tá com um grande agregador de várias informações ali, sabe? Mas eh como é que eu transformo isso numa entidade de cartão, né? Sabe, mais consistente para perdurar em em vários ciclos de de produtos,  
**Sergio Orugian Scudelari Telles:** Eu eu concordo.  
**Aurelio Saraiva:** né?  
**Sergio Orugian Scudelari Telles:** E assim, o que a gente precisa entender também é aquele aquele paradigma que acreditas, ela tinha os componentes de empréstimo e cartão de crédito não é um empréstimo, né? Eh, acho que essas definições, outra coisa que a gente deveria ter bem definido também, eh, deixa eu, como aquiidade de cartão, o paradigma de que eu não sou empréstimo e essa parte de gestão de limite, né, cara, assim, eh, entendo que a gente não deveria ser um processo manual em cima disso ou de processamento bet em que alguém vai lá, extrai uma base, processa aquela base, deveria ser algo mais automatizado, ao meu ver, sabe? os períodos de reprocessamento  
**Aurelio Saraiva:** Uhum.  
   
 

### 00:48:55

   
**Aurelio Saraiva:** Eh, a gente já teve um conceito de limite, não acredita?  
**Sergio Orugian Scudelari Telles:** E  
**Aurelio Saraiva:** já eh a gente não foi muito paraa frente, mas eh o ideal é que a gente volte nesse assunto, que é realmente um processo de limite mais abrangente, né? Eh com regras mais dinâmicas, até porque eu tenho eu tenho vários coláteros disponíveis aí, né? Eu tenho alto em volume, né? E e eu posso ter combinações deles inclusive, né? Então a gestão do limite aí, beleza? Aí eu tenho cartão, né? né? Como é que o comprometo limite no cartão e como é que o comprometo limite no no para empréstimo, eh como vai resolver? Não faço nem ideia, mas talvez a gente tenha que rever esse esse conceito, né?  
**Sergio Orugian Scudelari Telles:** Perfeito.  
**Mateus Coradini Santos:** Mutado. Boa. Falando um pouco disso, até um pouco novidade aí pro Sérgio que aí tava eu e o Igor, mais nesse assunto, Aurélio, lá na LOA a gente tá criando, eles já existiam um linha de crédito, né?  
   
 

### 00:49:59

   
**Mateus Coradini Santos:** E aí agora a gente vai utilizar ela para criar um loan group na primeira na primeira  
**Aurelio Saraiva:** Eh, na na L na long lá  
**Mateus Coradini Santos:** integração.  
**Aurelio Saraiva:** do É,  
**Mateus Coradini Santos:** Luan só, só lan.  
**Aurelio Saraiva:** então é isso. Eh, beleza. É que isso é é o que a gente tá fazendo agora, sabe? Mas assim, para mim a o limite ele tem que existir fora do conceito de long, de long e de cartão, né?  
**Mateus Coradini Santos:** né?  
**Aurelio Saraiva:** Ele ele por si só ele é uma ele é uma entidade separada de  
**Mateus Coradini Santos:** É  
**Sergio Orugian Scudelari Telles:** Concordo.  
**Mateus Coradini Santos:** isso, porque ele se torna,  
**Aurelio Saraiva:** tudo.  
**Mateus Coradini Santos:** eu deixo de ter um, Tudo bem que eu tenho os coláteros como garantia, mas a garantia deveria ser a própria confiança que o mercado tem em cima dele, né? Para em cima daquela linha de crédito, né?  
**Aurelio Saraiva:** Sim.  
**Sergio Orugian Scudelari Telles:** Mas eu acho que mas aí eu acho que é justo a gente ter as garantias que a gente chama.  
   
 

### 00:50:58

   
**Sergio Orugian Scudelari Telles:** Existe até um domínio chamado ets não existe. Olha aqui não  
**Aurelio Saraiva:** Não, tem o domínio, tem um ACS, né?  
**Sergio Orugian Scudelari Telles:** acredito.  
**Aurelio Saraiva:** Mas a gente também tinha, a gente também tinha uma eh um domínio chamado limite eh limitage,  
**Mateus Coradini Santos:** Yes.  
**Aurelio Saraiva:** tá? Que era responsável por agregar limite das garantias,  
**Sergio Orugian Scudelari Telles:** Sim.  
**Aurelio Saraiva:** no caso, ou seja, qual que é o valor das garantia e com base no valor das garantias, eu determinar qual que é o limite do cliente, né? ele não foi para eh a gente usou esse modelo no cartão, tá, no cartão de crédito, a primeira versão que a gente fez. Eh, mas a gente meio que des continua depois, né? Mas é algo que tem que voltar aí para para discutir, né? Eh, o limite não necessariamente tá amarrado a à garantia, né? A garantia ela dá um eh ela vai dar uma margem que permite com que eu ultrapasse  
**Mateus Coradini Santos:** Ja.  
**Aurelio Saraiva:** tipo 100, 200% em cima daquele limite, né?  
   
 

### 00:51:47

   
**Aurelio Saraiva:** nunca eh eu preciso ter essa esse local onde eu centralizo essa essa decisão, né?  
**Sergio Orugian Scudelari Telles:** Perfeito.  
**Aurelio Saraiva:** Entende? Porque é que o ponto que o Mateus comentou, beleza? O carro carro vale 20.000, beleza? Eh, eu tenho ali o meu limite de 20.000. Eh, eu posso oferecer 20.000 pro cliente? Não, eu posso oferecer 40.000. Tudo isso depende de se o cliente é um bom pagador, se tem score bom, posso aumentar isso ali. Beleza, ó. possível aumentada até 100% acima do do teu limite.  
**Sergio Orugian Scudelari Telles:** M.  
**Aurelio Saraiva:** Beleza? Coloca esse o percentual, né? Mas tem que ter algum local que defina essa regra aqui de forma clara, né?  
**Mateus Coradini Santos:** Eu  
**Aurelio Saraiva:** E que não seja um arquivo, não seja alguém gerando  
**Mateus Coradini Santos:** entendi que motor começou isso,  
**Aurelio Saraiva:** manualmente.  
   
 

### 00:52:37

   
**Mateus Coradini Santos:** né? Esse tipo de cálculo, sabe? Então eles que que tavam  
**Aurelio Saraiva:** É, então eh eles estão fazendo esses cálculos lá, sabe? Mas eu ten que ter algum eh ele sim tem que fazer um cálculo,  
**Mateus Coradini Santos:** definindo  
**Aurelio Saraiva:** mas eu deveria ter um serviço para agregar esse esse resultado. Eu não posso ficar chamando uma política toda hora que quiser saber um limite, né? Senão,  
**Mateus Coradini Santos:** e macetando a política.  
**Aurelio Saraiva:** porque senão haja chamada para crivo. Aí as apresentações não vão  
**Mateus Coradini Santos:** É, exatamente.  
**Aurelio Saraiva:** suportar.  
**Mateus Coradini Santos:** Fica mais caro a gente consultar todo dia do que o cara usando  
**Aurelio Saraiva:** Sim. Beleza,  
**Mateus Coradini Santos:** cartão.  
**Aurelio Saraiva:** gente. Eu vou precisar ir, vou lá para outra, tá?  
**Sergio Orugian Scudelari Telles:** Aham.  
**Mateus Coradini Santos:** É isso. Obrigado.  
**Sergio Orugian Scudelari Telles:** Deixa eu vou atualizar o desenho,  
**Mateus Coradini Santos:** Так.  
**Sergio Orugian Scudelari Telles:** cara.  
   
 

### A transcrição foi encerrada após 00:53:30

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr