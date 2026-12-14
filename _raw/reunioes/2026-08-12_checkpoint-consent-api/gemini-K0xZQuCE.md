# **ð Observações**  

 ago. 12, 2026

## **Checkpoint - Consent API**

convidado [Cleonice Dos Santos Cavalcante](mailto:cleonice.cavalcante@creditas.com) [Aline Pacheco Ferreira](mailto:aline.pacheco1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Carolina Gancev](mailto:carolina.gancev@creditas.com) [Jota](mailto:joao.galvao@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Tuane Westphal](mailto:tuane.westphal@creditas.com) [Leonardo Cruz](mailto:leonardo.cruz@creditas.com) [Carlos Gabriel Sluzala](mailto:carlos.sluzala@creditas.com) [Washington Da Silva Florentino](mailto:washington.florentino@creditas.com) [Jessica Bazilio](mailto:jessica.bazilio@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Olívia Gabardo](mailto:olivia.cruz@creditas.com) [Vitor Marliere](mailto:vitor.marliere@creditas.com) [Chinnon Santos](mailto:chinnon.santos@creditas.com) [~~Renato Zannon~~](mailto:renato.zannon@creditas.com) [~~Felipe Garcia De Oliveira~~](mailto:felipe.garcia@creditas.com) [~~Vinicius Gomes Felipe~~](mailto:vinicius.felipe@creditas.com)

Anexos [Checkpoint - Consent API](https://calendar.google.com/calendar/event?eid=MmlvbnJjbGxjb2VudTFwYzNkdm80djhiZWRfMjAyNjA4MTJUMTMwMDAwWiBsZW9uYXJkby5jcnV6QGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1CCgz9-2WqQe-wbKy9vHBqKyETgGtPKc7CzqK0xZQuCE/edit?usp=drive_web&tab=t.1ti1slcmcqly) [Gravação](https://drive.google.com/file/d/1hSDZRLpTXGoDNuyVJeAOEbDzXG5tbgJ8/view?usp=drive_web) 

  
  

### **Resumo**

Discussão da Consent API abordou desafios técnicos de integração e governança com decisão de priorizar roadmap.  
  
**Introdução da Consent API**  
O serviço foi concebido para centralizar permissões de comunicação e garantir conformidade com LGPD. A solução utilizará um sistema imutável sem armazenar textos de termos de uso.  
  
**Desafios de Integração Técnica**  
A implementação via MDM foi descartada devido a limitações técnicas e de performance. A equipe identificou riscos críticos em comunicações descentralizadas e fluxos não governados.  
  
**Definição de Roadmap Estratégico**  
O grupo decidiu adotar uma estratégia baseada em produtos, priorizando a integração de parceiros via Braze. Esta abordagem visa resolver dores urgentes antes de expandir para outros produtos.

  
  

### **Próximas etapas**

  - \[Leonardo Cruz, Carlos Gabriel Sluzala\] Agendar reunião: Agendar uma reunião com Vini e Max para discutir os caminhos possíveis para a solução de consentimento, avaliando as integrações com Braze e Segment.
  - \[O grupo\] Mapear jornada: Realizar o mapeamento completo da vida do cliente desde o lead até a quitação ou inadimplência. Identificar todos os momentos e canais de comunicação para gerenciar as regras de consentimento.
  - \[Leonardo Cruz, Carlos Gabriel Sluzala\] Avaliar impacto: Avaliar como a mudança de MDM para Braze e Segment impacta o escopo original do projeto. Documentar as alterações necessárias na arquitetura da solução.
  - \[O grupo\] Checar campanhas: Realizar um teste de sanidade em todas as campanhas atuais. Verificar a conformidade das comunicações existentes com as novas regras de consentimento.
  - \[Leonardo Cruz\] Mapear integracao Braze: Identificar o melhor metodo para enviar os dados para a plataforma Braze.
  - \[Leonardo Cruz\] Enviar documentacao reuniao: Compartilhar o video, a transcricao e as definicoes da reuniao no canal de comunicacao da equipe.
  - \[O grupo\] Definir lideranca roadmap: Determinar o responsavel pela gestao e criacao do roteiro de produtos.

  
  

### **Detalhes**

  - **Apresentação da Solução de Consent API**: Carlos Gabriel Sluzala apresentou o novo serviço de "Consent API", concebido como um sistema independente para servir como fonte única de permissão de comunicação, utilizando contatos como e-mail e telefone como identificadores principais. O objetivo do serviço é garantir conformidade regulatória, especificamente com a LGPD, mantendo um histórico imutável de consentimentos e revogações, sem armazenar textos de termos de uso, apenas referências e versões dos mesmos ([00:04:40](https://docs.google.com/document/d/1CCgz9-2WqQe-wbKy9vHBqKyETgGtPKc7CzqK0xZQuCE/edit?ouid=108913238464406425154#heading=h.lhgfs1kt4zs)) ([00:08:14](https://docs.google.com/document/d/1CCgz9-2WqQe-wbKy9vHBqKyETgGtPKc7CzqK0xZQuCE/edit?ouid=108913238464406425154#heading=h.xerhrimmtpn6)).
  - **Arquitetura e Regras de Negócio do Consent API**: O serviço funcionará em camadas, onde a camada um resolve a elegibilidade com base no canal e propósito, enquanto outras camadas operacionais definem regras específicas, como bloqueios de parceiros. O sistema não realizará gestão de campanhas ou frequência, mas publicará eventos (CFCA) que outros sistemas podem consumir, utilizando arquivos de configuração (YAML) para definir regras de "trust" (nível de confiança) sem necessidade de alterações constantes no código ([00:07:15](https://docs.google.com/document/d/1CCgz9-2WqQe-wbKy9vHBqKyETgGtPKc7CzqK0xZQuCE/edit?ouid=108913238464406425154#heading=h.ubntcc6ddsvb)) ([00:13:04](https://docs.google.com/document/d/1CCgz9-2WqQe-wbKy9vHBqKyETgGtPKc7CzqK0xZQuCE/edit?ouid=108913238464406425154#heading=h.o3ake0zee1ab)).
  - **Desafios na Integração com o MDM**: Leonardo Cruz e Daniely Luz Santos discutiram a viabilidade técnica da implementação, com Daniely Luz Santos argumentando contra o uso do MDM (Master Data Management) devido a restrições de arquitetura e falta de capacidade de processamento em tempo real. A recomendação técnica foi conectar a solução diretamente à API da Braze ou utilizar o Segment como intermediário para garantir que a base de comunicação seja lida adequadamente ([00:17:06](https://docs.google.com/document/d/1CCgz9-2WqQe-wbKy9vHBqKyETgGtPKc7CzqK0xZQuCE/edit?ouid=108913238464406425154#heading=h.nj1ej3avhv4t)).
  - **Alinhamento Estratégico com Braze e Segment**: Ficou acordado que Leonardo Cruz buscará uma reunião técnica com Max e Vini para formalizar o caminho de integração via Braze ou Segment, visando mitigar a dependência da arquitetura do MDM ([00:18:57](https://docs.google.com/document/d/1CCgz9-2WqQe-wbKy9vHBqKyETgGtPKc7CzqK0xZQuCE/edit?ouid=108913238464406425154#heading=h.ui2xfbbw83el)). O time de Communication, representado por Washington Da Silva Florentino, destacou que o ideal seria a gestão de regras de negócio ocorrer no momento da criação da campanha, permitindo que a Braze filtre os contatos automaticamente antes do disparo ([00:20:20](https://docs.google.com/document/d/1CCgz9-2WqQe-wbKy9vHBqKyETgGtPKc7CzqK0xZQuCE/edit?ouid=108913238464406425154#heading=h.vvxycbcu4ahu)).
  - **Complexidade e Riscos no Uso da Plataforma Customer IO**: Washington Da Silva Florentino apontou dificuldades na aplicação de regras de comunicação na plataforma Customer IO, pois ela não possui visibilidade de produto nem campos de "opt-in" padrão para todos os fluxos ([00:21:55](https://docs.google.com/document/d/1CCgz9-2WqQe-wbKy9vHBqKyETgGtPKc7CzqK0xZQuCE/edit?ouid=108913238464406425154#heading=h.wrp2ddl48vl1)) ([00:28:36](https://docs.google.com/document/d/1CCgz9-2WqQe-wbKy9vHBqKyETgGtPKc7CzqK0xZQuCE/edit?ouid=108913238464406425154#heading=h.drcirvglanca)). A adaptação das campanhas existentes exigiria esforços manuais consideráveis por parte das unidades de negócio (BUs), gerando riscos de erro humano e falhas na governança da comunicação ([00:23:35](https://docs.google.com/document/d/1CCgz9-2WqQe-wbKy9vHBqKyETgGtPKc7CzqK0xZQuCE/edit?ouid=108913238464406425154#heading=h.8u0lx0wje99q)) ([00:28:36](https://docs.google.com/document/d/1CCgz9-2WqQe-wbKy9vHBqKyETgGtPKc7CzqK0xZQuCE/edit?ouid=108913238464406425154#heading=h.drcirvglanca)).
  - **Necessidade de Mapeamento do Ciclo de Vida do Cliente**: Carolina Gancev ressaltou a importância de mapear toda a jornada do cliente, desde a fase de lead até a gestão de empréstimos, incluindo perfis adimplentes e inadimplentes, para evitar comunicações indevidas. Foi identificado que áreas como cobrança possuem lógicas de comunicação distintas das campanhas de marketing, sendo necessário um esforço conjunto entre CRM, Cobrança e Portfólio para evitar sobreposição ou falhas de conformidade ([00:35:22](https://docs.google.com/document/d/1CCgz9-2WqQe-wbKy9vHBqKyETgGtPKc7CzqK0xZQuCE/edit?ouid=108913238464406425154#heading=h.yisotefryk41)).
  - **Discussão sobre Ownership e Governança**: Jota e Carolina Gancev discutiram a necessidade de definir um responsável (ownership) para esta iniciativa, sugerindo que o tema transcende a área de Acquisition e deveria ser conduzido como uma responsabilidade de CRM ([00:39:11](https://docs.google.com/document/d/1CCgz9-2WqQe-wbKy9vHBqKyETgGtPKc7CzqK0xZQuCE/edit?ouid=108913238464406425154#heading=h.qxcl9w9goly8)). O grupo identificou a existência de réguas de comunicação "piratas" criadas por unidades de negócio sem governança centralizada, o que representa um risco de conformidade e de experiência do usuário ([00:37:51](https://docs.google.com/document/d/1CCgz9-2WqQe-wbKy9vHBqKyETgGtPKc7CzqK0xZQuCE/edit?ouid=108913238464406425154#heading=h.a9nfipty9ye0)) ([00:40:24](https://docs.google.com/document/d/1CCgz9-2WqQe-wbKy9vHBqKyETgGtPKc7CzqK0xZQuCE/edit?ouid=108913238464406425154#heading=h.ihjnq65es0kj)).
  - **Limitações Operacionais e Técnicas**: Tuane Westphal destacou limitações atuais, como a existência de cerca de 50 números de WhatsApp distintos na Acreditas, o que dificulta a centralização da governança. Apesar do objetivo de centralizar a comunicação na Braze, o grupo reconheceu que limitações técnicas e a dependência da plataforma Customer IO impedirão uma migração total imediata, exigindo uma abordagem gradual ([00:41:29](https://docs.google.com/document/d/1CCgz9-2WqQe-wbKy9vHBqKyETgGtPKc7CzqK0xZQuCE/edit?ouid=108913238464406425154#heading=h.twjhvkdsufr6)).
  - **Estratégia de Roadmap Baseada em Produtos**: O grupo concordou em adotar uma mentalidade de produto, priorizando a resolução do problema de comunicação com parceiros por ser a dor mais urgente, para posteriormente expandir para outros produtos como Auto Equity, Home Equity e Seguros ([00:46:16](https://docs.google.com/document/d/1CCgz9-2WqQe-wbKy9vHBqKyETgGtPKc7CzqK0xZQuCE/edit?ouid=108913238464406425154#heading=h.r549wlgvbfoz)). Leonardo Cruz reafirmou que a equipe de Acquisition focará na integração do caso de parceiros com a Braze, utilizando as reuniões semanais de quarta-feira para alinhar os próximos passos e expandir o fórum de discussão para incluir áreas como Cobrança e Portfólio conforme o roadmap evoluir ([00:47:22](https://docs.google.com/document/d/1CCgz9-2WqQe-wbKy9vHBqKyETgGtPKc7CzqK0xZQuCE/edit?ouid=108913238464406425154#heading=h.iumftlbh11a0)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=lGjy0YPaIKarwKYKhPB6DxIQOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 12, 2026

## **Checkpoint - Consent API - Transcrição**

### **00:00:18**

  

**Leonardo Cruz:** Cos

**Carlos Gabriel Sluzala:** E aí?

**Leonardo Cruz:** J.

**Jota:** E aí, gente? Beleza?

**Leonardo Cruz:** Beleza, então.

**Washington Da Silva Florentino:** E aí, Léo? Beleza? Bom dia, gente. Bom dia,

**Jota:** Bom dia,

**Leonardo Cruz:** G,

**Washington Da Silva Florentino:** J.

**Leonardo Cruz:** Jéssica,

**Jessica Bazilio:** Bom dia, pessoal. Tudo bem?

**Leonardo Cruz:** tudo?

**Tuane Westphal:** Bom dia,

**Leonardo Cruz:** Só um minutinho só, gente, para para esperar a Dani. Hoje a gente queria falar mais da conexão entre o que a gente tá fazendo e a parte de data. Mais dois minutinhos a gente começa.

**Carolina Gancev:** M.

**Leonardo Cruz:** A gente tá só esperando mais uns minutinhos, tá gente? Para todo mundo entrar. Bom, eu mandei aqui mensagem para Dani, ela deve entrar daqui a pouco. Acho que dá pra gente começar aqui que já tem bastante gente. Seguinte, eh, a gente dando status para vocês, nós começamos o o desenvolvimento da do consent API, da base de dados que o time de Acquisition tinha combinado anteriormente que a gente ia construir. Aí, Carlos, depois acho que vale você abrir aquele material eh que você produziu para pra gente ah tentar elucidar alguns pontos aqui.

  
  

### **00:02:45**

  

**Leonardo Cruz:** a gente dependeria do time da Dani, se ela se ela conseguia entrar, mas a ideia da reunião de hoje era a gente já fechou a solução do lado da Jack, a gente já discutiu Kom. com data, como que a gente vai fazer a conexão, mas a gente ainda não formalizou. A gente queria aproveitar essa essa reunião de hoje para fazer esse esse próximo passo aí, Carlos, caso o pessoal não entre, você acha que a gente consegue eh mudar o foco pro time de communication eh e tentar fazer o alinhamento com eles, que agora eu fiquei um pouquinho eh perdido que a gente tinha preparado um outro uma outro direcional da conversa.

**Carlos Gabriel Sluzala:** Eu acho que sim, né? A gente pode dar uma passada daí, talvez naquela naquela documentação mesmo que eu te enviei.

**Leonardo Cruz:** Boa,

**Carlos Gabriel Sluzala:** Aí a gente vai tirando dúvidas aqui.

**Leonardo Cruz:** boa. Você quer abrir ela para para apresentar pro pessoal? Quer que eu apresente?

**Carlos Gabriel Sluzala:** Deixa eu só me ajeitar minutinho.

**Leonardo Cruz:** Beleza. Daí acho que vale você fazer um recap, explicar, dar um um tweet o que que é a solução para depois a gente passar pro para tirar nossas dúvidas.

**Carlos Gabriel Sluzala:** Vou compartilhar aqui. tá funcionando, né?

  
  

### **00:04:40**

  

**Leonardo Cruz:** Sim, dá para ver.

**Carlos Gabriel Sluzala:** Tá, beleza? Então, bom, a ideia desse serviço novo, né, vai ser um serviço apartado, como a gente já falou algumas vezes, né, não vai estar dentro de nenhum serviço existente, é que ele seja uma fonte única de permissão mesmo de comunicação aqui, né? Eh, eh, a gente vai passar ali pela documentação, mas todos os inputs eles são muito baseados em no contato em si, seja o e-mail, seja um telefone. Então, esse é o nosso identificador principal. Só fechar a porta. Beleza. O principal, né,

**Daniely Luz Santos:** Yeah.

**Carlos Gabriel Sluzala:** eh,

**Leonardo Cruz:** parou de compartilhar.

**Carlos Gabriel Sluzala:** pode compartilhar,

**Leonardo Cruz:** Tak. Yeah.

**Carlos Gabriel Sluzala:** ué, compartilhar a janela toda aqui. Tá, voltou, né? Eh, bom, principal motivação que ele eh vai existir aí é regulatório, né? eh surgiu ali da necessidade da gente não comunicar, por exemplo, um parceiro que por questão contratual ele não autoriza, né? Mas todo o serviço ele é muito construído em volta de da LGPD, né?

  
  

### **00:06:07**

  

**Carlos Gabriel Sluzala:** Eh, então o controlador tem onda de provar o consentimento, quem coletou, quando, com que texto, para qual finalidade. Então ela, a gente tem todo um histórico, né? A gente além de gravar esses consentimentos, a gente tem toda um um histórico de quando ele consentiu, quando não consentiu mais, enfim. Então a gente vai gravando tudo isso para que por enquanto não tem tempo mínimo, né? A gente vai só gravar, mas depois a gente pode pensar em 5 anos e, né, a deletar automaticamente, mas por enquanto todo esse histórico vai ser mantido. Eh, então, né, só para deixar claro aqui, hoje esses optins vivem espalhados, né? A gente tem, por exemplo, optin de push notification, fica numa parte, né? Se a gente fosse fazer, por exemplo, do nosso lado aqui, essa questão do parceiro, ficaria espalhado em outra parte. Então, a gente não tinha um lugar para centralizar isso. A ideia é que a gente tem agora com o serviço, né? Então, é muito baseado nessa nessas camadas aqui, né, de perguntas, né? Então, o consentimento, o titular aceitou e nenhum bloqueio derrubou esse purpose nesse canal, né?

  
  

### **00:07:15**

  

**Carlos Gabriel Sluzala:** Então, o propósito de comunicação e o canal é alcançabilidade. O canal alcança o contato. Então, a partir a camada um, quem vai resolver o serviço. As outras camadas, né, regras operacionais, né, pode ser também aquela regra de parceiro que a gente comentou, ficam em outros outras camadas, né, dos serviços. Aqui é só consentimento dado determinado contato. Eh, então o que que faz e o que não faz, né? ele vai registrar, né, o aptin opt out por canal, finalidade e o produto. Eh, ele vai resolver a elegibilidade, né? Então é uma decisão composta, né? A pergunta é se eu posso enviar para esse contato, vai devolver sim ou não. Pode ser vários contatos, pode ser um contato específico, né? Tem formas de consumir esse esse dado. Eh, então ele tem uma trilha pendol. Então, o que que isso quer dizer, né? A gente vai ter um histórico que sempre só vai ser inserido. A gente nunca vai deletar nada. Então, se a gente precisar de um histórico, a gente vai ter acesso.

  
  

### **00:08:14**

  

**Carlos Gabriel Sluzala:** Eh, ele vai publicar eventos CFCA, então quem se interessar nesses eventos vai poder consumir, como eh Authentication emite também os eventos deles, personito, de parceiro como está. Eh, não faz regras de campanha, frequência, quir hours, enfim, eh, identity resolution, né? Ele fazer essas essas ligações de PF, mail, Person ID, vai ter algumas formas de você referenciar, mas não é o é não é muito foco. Ele não vai hospedar nenhum texto de termo, por exemplo, ah, tem um termo de uso X no lead form Y. Ele não vai armazenar isso. que a gente vai armazenar são referências a esse termo, uma um versionamento desse termo, um hash dele paraa gente comparar, esse tipo de coisa. O termo em si não, porque ficaria se todo optinha a gente começar a armazenar esses termos, fica uma coisa bem bem inviável, né? Depois eh migrar o aptins emlegados, né? também não será feito. Então aqui é um pouco de como tá estruturado, mas eu acho que fica não não é tão tecniquecis assim, né? Então a gente tem algumas entidades ali. Então o subject é o identificador principal, né?

  
  

### **00:09:34**

  

**Carlos Gabriel Sluzala:** É o contato que vai receber a mensagem, pode ser um e-mail, telefone ou um device token, no caso de push notification, né? é a forma que a gente tem para referencial o o dispositivo e vai ter um hash desse desse subject. Então, através desse hash que a gente gera, a gente consegue buscar ele, né? Ele vai gerar um identificador e a gente consegue buscar para ver se já existe, se é opin, optartout, enfim. Aí o canal, né? Por enquanto a gente tem cadastrado aquiil, SMS, WhatsApp, voice e push. A finalidade, né? Pode ser marketing transacional, onboarding, por aí vai. O produto. Então aqui a gente tem os produtos cadastrados. Claro que tanto propósito quanto produto, base legal que tá logo embaixo, a gente pode, né, aumentar, né, ou diminuir. A gente pode colocar quantas a gente quiser. A gente consegue configurar essas regras facilmente. Eh, status, né? Então a gente tem quando ele tá pendente, quando ele tá quando deu optin, quando foi revogado, quando foi, né, bloqueado por algum motivo e anumo que a gente não conseguiu determinar o status daquele daquele contato.

  
  

### **00:10:47**

  

**Carlos Gabriel Sluzala:** E trust é aqui é a forma que a gente tem de verificar. É, é, é, é basicamente, é algo que Aurélio acho que trouxe que a gente precisa ter níveis de confiança naquele, naquele optim, né? Eh, eu posso ir, por exemplo, no Leadform, colocar o contato do Léo e, mas eu não provei posse desse contato. Eu eu me inscrevi numa newsletter, eu não sei o que tá acontecendo. Acho que eu tô com pouca memória no computador de ficar parando a exibição aqui, compartilhar de novo. Então, eu posso dar um optim de um contato que não é meu. Então, a gente tem formas de verificar isso, né, de do da da do nível de confiança que a gente tem. A gente vai escutar muito eventos, por exemplo, de authentication que ele emite, de persons que emite também quando cadastra um contato. E com isso a gente vai montando essa confiança nesse contato em si. Nunca vai ser algo que o serviço que tá consumindo vai dizer: "Ó, pode confiar que o contato ele ele ele é quente". Não, a gente vai ter formas de identificar isso baseado em outros sinais aí que a gente tem de outros serviços.

  
  

### **00:11:59**

  

**Carlos Gabriel Sluzala:** Ã, bom, quem vai falar com consents, né, basicamente qualquer p que vá precisar, né, mas tem que ser consumidor interno. A gente nunca vai fazer com que o front end bata diretamente nessa PI. Não é, não é a ideia. É muito parecido com a ideia que a gente tem persons, então vai seguir a mesma premissa. Tem alguns exemplos aqui, mas nada muito, né? É, é, é só alguns consumidores aqui. Pode ser um BFF, leadm, um portal. campaign builder, worker bra. E aí vai, né? Daí a gente escuta aqui os eventos de person de de trust, pode ser de autentication também. Ah, e aqui, né? Aqui a gente tem o os perfis, né? Basicamente quando vai ser o aonde a gente tem gravado o último estado desse desse contato. O history é o histórico mesmo, né? O que é eu mencionei ali que a gente vai ser só inserindo informação, nunca deletando e outbox daí é o que tá aqui do lado. Eh, então o posso enviar ele é uma decisão composta, né?

  
  

### **00:13:04**

  

**Carlos Gabriel Sluzala:** Então aqui a ordem de avaliação, né? o canal revogado pelo titular, daí bloqueia tudo. Eh, ele busca a entrada, né, pelo canal, purpose e e o produto. Então, a gente pode determinar um optim de determinado produto ou ele pode ser um optim, né? Eu posso não ter um produto atrelado, põe um leador, por exemplo, eu daí nesse caso cai numbrella aqui. Eh, o canal exige um gr específico e não tem, daí ele nega e avalia status mais trust da entry. Então isso aqui a gente vai ter arquivos de configuração, que é bem tranquilo assim, a gente não precisa mexer de fato em código, são arquivos apartados ali. Eh, são emels que a gente pode dizer, ó, esse canal aqui a gente precisa o mínimo dessa, desse trusth, o mínimo desse, desse status e daí você pode dar optin, né? Pode dar o a permissão para para contato. Então, não vai precisar um trabalho pesado, por exemplo, se a gente precisar mudar essas regras, né? tem arquivos já separados, né? São três principais arquivos para você mudar essas regras sem precisar mexer em código de fato.

  
  

### **00:14:14**

  

**Carlos Gabriel Sluzala:** Eh, bom, aqui é um pouco, né? Então, deixa eu lembrar o que que é isso daqui. É, que é o que ele vai devolver, né, nas consultas, né? Então, eh, aqui ele tá dando uns exemplos de, ah, foi explicitamente dado optin, né? E o trust dele tá OK. Então, né, o WhatsApp nesse caso ele precisa de pelas regras da da meta, é ele precisa de ele é um pouquinho mais chato pra gente de fato ter um optimin, né? ele tem que ter basicamente provado posse, né, da daquele número. Então aqui tá um exemplo disso. E daí aqui um caso que não vai ser permitido, né? Por exemplo, bloqueado por fraude, titular deu optout em SMS de marketing, daí, né, ele revogou, então ele respondeu pare, por exemplo, automaticamente a gente consegue dar o optout e ele não vai receber mais comunicação. Aqui é um pouco mais de como tá feit as tabelas, né? São três tabelas principais, uma para de as entradas, o estado atual, né? Igual eu tinha dito, a o histórico é a trimutável, então a gente só insere informações, não vai ter nem atualização e nem o, né, deleção.

  
  

### **00:15:36**

  

**Carlos Gabriel Sluzala:** E Outbock, Outbox é a o que a gente manda de evento, né, das alterações que foram feitas. Então aqui é uma sugestão de isso aqui acho que é o principal ponto que a gente precisa alinhar como vai ser consumido, né? Mas se a gente fosse fazer uma réplica no Ridesh, não seria um dado 100% confiável, porque a gente sempre tem D-1. Então, às vezes um revoke ali de última hora, a gente acaba tendo ele refletido só no dia seguinte. Então, o recomendado é, claro, né, consumir direto da fonte ou escutar os eventos e daí ter uma, né, uma forma de de replicar internamente. Fala, Léo.

**Leonardo Cruz:** na última reunião, a gente tinha eh começado uma discussão sobre isso e a gente tava eh pensando nos caminhos, se a gente usar segment, se a gente usar a braze para fazer o a esse momento. E aqui eu acho que é como o Carlos bem trouxe, a solução lá do Jaquition, a gente conseguiu validar a engenharia, a gente já tá desenvolvendo, é algo que a gente vai entregar até o fim de agosto, mas ainda falta esse esse direcional, eh, pelo menos formalizar junto com a toda a documentação de qual que é a melhor abordagem para data consumir e para communication garantir que a base vai ser lida antes de fazer o disparo.

  
  

### **00:17:06**

  

**Leonardo Cruz:** É, a gente já falou muito sobre isso, a gente sabe o caminho, mas acho que é legal a gente formalizar mesmo, bater o martelo, documentar para garantir que a solução que a gente vai desenvolver vai atender mesmo da melhor forma.

**Daniely Luz Santos:** Eu vou usar, até fui pesquisar aqui para mim garante que eu não vou falar bestecer, mas eu vou usar f de alguém te me passar isso para falar que essa solução tech, não vai funcionar. Eh, a gente não consegue dentro do MDM trazer dados y e não é o core. Por quê? que a gente tem processo. Eh, o dado ele chega para mim, ele vai ser processado em várias etapas. Ele chega na bronze, ele vai dar bronze para silver para conseguir fazer todas as análises.

**Leonardo Cruz:** M.

**Daniely Luz Santos:** E aí da última vez eu te trago que é esse dado é um dado de API API para mim assim, para mim o melhor cenário eh consumo na brace. Eu não preciso estar aqui, não. Não precisa existir a minha visão aqui. A BR consome esses dados para inclusive para validar antes de comunicar com a pessoa, porque eh o MDM tem um outro detalhe que o MDM não trata contato por contato. Por exemplo, se um contato tá eh com uma pessoa com nome dúbio, vamos dizer assim, que é é aqueles nomes de duplo sentivo do que as pessoas colocam no de forma incorreta, vergonhosa para fazer graça, o MDM não vai ter esse contato dessa pessoa lá, porque o MDM ele faz um filtro de proteção.

  
  

### **00:18:57**

  

**Daniely Luz Santos:** Então, eu não acho que faz sentido levar pro MDM, tá? Eu acho que já eu já tinha trago isso aqui. Eu gostaria de reforçar porque assim, eh, a gente tá trazendo uma complexidade. Aqui no caso tem uma parte de desenvolvimento de engenharia de dados aqui que eu nem tenho time, eu tenho uma pessoa hoje MDM, então eu não consigo nem desenvolver isso para trazer real time e para dentro do MDM. Eu teria que mudar toda a arquitetura do MDM. Esse bullet point ali é alteração de arquitetura do MDM completamente. Então não faz sentido. Eh, então o que eu vejo aqui como melhor solução, a solução mais viável, que mais encaixa aqui, seria conectar na P da Braz. Se não pudesse na P da Braze, mandar esses eventos eh direto pra segí a Segmit manda para pra pro ambiente, mas eu não lembro. Chin não tá aqui, mas te atrai até um ponto de por que que seria melhor pela Brazy. Eu acho que até o próximo passo nosso seria uma reunião com Max e com Vini nesse caso.

**Leonardo Cruz:** Bom, acho que aqui até também para não ter a dependência da Braz, eu lembro dele ter conversado comigo segment a nossa CDP e a informação tá lá.

  
  

### **00:20:20**

  

**Leonardo Cruz:** Se a gente precisar plugar em outro lugar, eh, em um momento futuro, a solução já estaria pronta. Mas eu acho que aqui, Carlos, eh, vamos marcar esse então essa discussão com o Vini, com o Max, pra gente entender junto com eles o os caminhos possíveis. Mas então o caminho que a gente recomenda ele não é ele não é funcional. Então vamos entender como que a gente poderia levar para braze e para segment e como que isso impactaria no nosso escopo original, tá? da solução. Então, acho que aqui é o ponto que faltava para pra gente entender. E Dani, se tivesse na braze já direto, por exemplo, eh, e Dan aí fica mais simples para para communication, colocar a gestão de regra de negócio, não é indiferente, muda alguma coisa. Queria também ter essa visão.

**Washington Da Silva Florentino:** Pô, eh, para Braz, o aqui na visão de comunication, né, para Braz, o ideal seria que a gestão da regra ficasse dentro da campanha. Então, eh, ter um uma forma da, no momento da construção da campanha, né, que é tem todo um workflow, eh, os times conseguirem consultar se aquele contato deve ou não serem eh contactado e a BRZ mesmo já filtrar. Eh, do lado de communication, qual que tá sendo a dificuldade?

  
  

### **00:21:55**

  

**Washington Da Silva Florentino:** É uma coisa que eu tô tentando desenhar ali com base no último papo, eh, é que a gente não tem, eh, visão de produto ali na íris. Por exemplo, a gente recebe uma informação de contato e dispara o uma mensagem para esse contato. A gente não recebe eh informação de produto e informação de regra de origem desse contato, por exemplo, que foi até um um dos pontos que surgiu ali por conta do do da questão ali do envio e indevido ali pro Picpay. Eh, e isso pode ser um problema ali pra questão da customer IO, por conta que a Customer IO gera campanhas ali também e ela não tá conectada ali na segment. Eh, uma forma que eu tô desenhando ali pra gente poder popular esses dados ali na customer seria de eventos, eh, onde a gente pode popular os atributos de opinuário. Aí, só que qual que seria o problema? Eh, as BU elas vão ter que adaptar as campanhas que elas já têm para poder eh fazer a a gestão desse filtro, né? Tipo, eh, elas vão ter que olhar pro para esses atributos novos que a gente vai incluir para poder filtrar os contatos que ela vai colocar na segmentação ou não. Eh, ainda não dá para pra gente colocar isso em comunication, porque realmente a gente não tem uma visão de produto dentro do do dos fluxos que tem de serviço mesmo, sabe?

  
  

### **00:23:35**

  

**Washington Da Silva Florentino:** para poder fazer esse bloqueio e e fazer isso daí também geraria um um workload ali pro pessoal de de produtos para poder fazer a adaptação das campanhas e eles passarem essa informação pra gente. É, então também é tá bem complexo aqui do do lado de communication e como que a gente vai definir essa responsabilidade ali. e para para todo mundo eh poder se adaptar também aos fluxos que passam pela Camera.

**Tuane Westphal:** Gente, eu sou nova aqui no fórum, mas me parece que essas alternativas eh que a gente agora depois, né, que a Dani trouxe, que a gente não consegue fazer pelo MDM, elas apresentam um risco grande ali, porque vai depender de cada campanha, então acho que pouco escalável e eu acho que é o a receita, enfim, pronta pra gente, sei lá, ter erro humano e tal, da gente eh acabar esquecendo de alguma coisa e a gente não conseguir atacar que é o problema que a gente tem na raiz, assim, eu acho que a gente tem que dar mais uma pensada e entender quais seriam as alternativas aqui que a gente tem para tentar fazer algo mais escalável assim, porque eh entendo que essas soluções elas me parecem aqui, pode posso estar com a com a percepção errada, mas bem puxadinho assim, tá? Então, acho que

  
  

### **00:24:58**

  

**Daniely Luz Santos:** Na na verdade não, tá tu é o oposto na minha visão. Oinho levar pro MDM, daí eu você vai comunicar com alguém com o risco da pessoa ter atualizada ou também ter as regras de qualidade do MDM que barra essa pessoa. Aí sim eu acho que é um puxadinho. Se eu levo, por exemplo, para segment, eh, o dado vai chegar is igual chega a interação da tela. Então, chega da mesma forma. O MDM também tá pela segment. Então assim, não faz muita diferença. Hoje a gente já manda MDM pela segment, da segment vai paraa brace. Aí seria mais uma origem que manda dados assim como frontend. não vai ser por campanha, eles conseguem setar lá como um um um filtro, né, na hora de selecionar e construir a audiência deles. Eh, eu imagino, pelo que eu acho que no dia que a gente tava conversando, eu pesquisei na Braid, a Bra também vai funcionar dessa mesma forma, mas aí eu preciso do Max para poder falar da segment consigo falar. Mas a Brace também funcionaria da mesma forma como um filtro na não na campanha, mas um filtro na seleção de pessoas que são eh habilitadas paraa audiência.

  
  

### **00:26:09**

  

**Daniely Luz Santos:** Eh, normalmente essas ferramentas, principalmente uma Brave, que é uma das melhores do mercado, já deve ter esse filtro como default, sabe? Você consegue setar para não comunicar. Então não é seria um problema não, assim não acho que se passou sensação. Eu até na última reunião eu parabenizei a a solução dos meninos tá super robusta e conectar no final assim, acho que a gente há anos eu vejo a gente falando sobre ter consentimento na acreditas e a gente nunca teve algo tão bem feito assim. Eh, a, até citei no dia que eu citei uma das pessoas que trabalhou aqui pro Tom, que a pessoa falava que a gente era um exestalker, sabe? a pessoa fala que não quer falar com a gente, a gente volta e fala com ela. Oi, tô aqui. Não reclame aqui. Inclusive, se vocês gastarem um tempo lá, tem várias pessoas falando isso. Não usando Talker, mas eu sempre gostei desse termo. Então, tá robusto, ele na verdade tá super escalável. O que não é escalável é passar pelo MDM. Se eu passo pela segment, eu tenho exatamente a mesma robustez,

**Leonardo Cruz:** M.

**Daniely Luz Santos:** só que daí real time,

  
  

### **00:27:17**

  

**Tuane Westphal:** Mas aí,

**Daniely Luz Santos:** que é o ponto que a gente ainda não tem.

**Tuane Westphal:** mas aí não, não se encaixa pro Customer IO, por exemplo, que é um,

**Daniely Luz Santos:** Eu tenho uma dúvida aqui pro

**Tuane Westphal:** uma plataforma que a gente faz comunicações hoje. Felipe.

**Daniely Luz Santos:** Tom. E aí pro Tom e paraa Jessica, provavelmente. E aí, gente?

**Washington Da Silva Florentino:** У,

**Daniely Luz Santos:** Por conta das migrações ali, mas não tinha uma parte que ia migrar tudo para Bravew? Tipo, a gente não tem uma migração para as campanhas saírem da

**Tuane Westphal:** Tem, mas não vai ser esse ano.

**Daniely Luz Santos:** Brave?

**Tuane Westphal:** Tem, mas não vai ser esse ano.

**Washington Da Silva Florentino:** eh, eu não não tava priorizado ainda para ainda não não chegou uma priorização pra gente para fazer essa migração. É, e aí nessa parte realmente eu eu tô dando uma pesquisada e a customer ela não tem uma um setup default para todas as campanhas. Aí teria que ser feito ali meio que manualmente. Mas o, acredito que a solução mesmo seja a gente fazer o tramento dessas informações ali, eh, eh, para, para inserir esses dados ali pr, pra customer IO e, e a gente ter essa informação assim de como que a gente envia com um uma notificação pro pro usuário ali pelas campanhas da Camera.

  
  

### **00:28:36**

  

**Washington Da Silva Florentino:** eh através desses filtros, o eh o risco mesmo ainda é o erro humano ali na CMA. Eh, isso é um é um leque muito grande mesmo da da plataforma, não tem eh eh não tem como a gente definir tanto guard raio ali sem também correr um risco da gente impactar a empresa como um todo, bloqueando várias comunicações, sabe? Eh, tá tá um pouco mais complexo ali do lado da mel como resolver.

**Daniely Luz Santos:** Então, e a individo,

**Washington Da Silva Florentino:** Eu

**Daniely Luz Santos:** sei lá, novas informações lá para facilitar

**Washington Da Silva Florentino:** pensei nisso,

**Daniely Luz Santos:** Так.

**Washington Da Silva Florentino:** só que ainda implica nenhuma mudança na customer. Eu eh é como comentei, o quando a gente recebe uma comunicação, a gente recebe um dado de contato e o canal para que ele vai ser enviado. E e isso vem diretamente da cima da só vem o contato e qual é o dado que vai ser enviado. se eu tiver alguma alteração dentro da plataforma para poder prover mais dados ali e de optin dentro da plataforma e ainda mais no na complexidade que os meninos estão montando, Ok. eh impere produto e e e objetivo do daquele contato, eu vou ter que receber mais informações também da Camera.

  
  

### **00:30:07**

  

**Washington Da Silva Florentino:** Então implica também ter mudanças nas campanhas da Camera. Aí volta de novo para as be uma uma ação manual dentro das campanhas.

**Daniely Luz Santos:** Vou fazer mais uma pergunta, tá? Eu juro que eu paro, mas agora vai para Tuane só para vocêar. Eh, tu, mas aí pensando, CRM hoje é o mais crítico a gente mandar marketing pra pessoa depois do da pessoa falar que ela não quer receber comunicação. As regras que estão na customer io que não passam pela braze, porque pensando que a Brazy já vai filtrar, né? Esse filtro se não tem,

**Washington Da Silva Florentino:** Угу.

**Daniely Luz Santos:** mesmo que seja um WhatsApp, né? Então não vai chegar esta audiência lá. Eh,

**Washington Da Silva Florentino:** Não.

**Daniely Luz Santos:** as a régla que tá lá dentro do ambiente da customer IO, eh, e aí, por favor, aí, então pode me corrigir, Jess, mas são a pessoa que acabou de cadastrar no nosso no nosso ambiente, ela tá passando pelo Leadform, ela tá informando as coisas aí, nesse caso, por mais que ela já tenha, não quero mais que você fale, a gente volta a poder falar, corretas nesse caso. E a pessoa e a pessoa que tá devendo.

  
  

### **00:31:28**

  

**Daniely Luz Santos:** São esses dois casos que estão hoje na Ceraiol,

**Washington Da Silva Florentino:** Isso são mais campanhas

**Tuane Westphal:** Olha,

**Daniely Luz Santos:** né?

**Tuane Westphal:** a gente entende que sim,

**Washington Da Silva Florentino:** transacionais.

**Tuane Westphal:** né? Eh, hoje, só que a gente sempre, enfim, muda as coisas no meio do caminho, assim. Então, meu receio é: "Ah, beleza, a gente tá com essa solução, OK? Hoje para Brace funciona, mas vai que a gente inventou alguma coisa no meio do caminho ou se a gente não pensou em alguma coisa também aqui, nãoou, eh, isso volta a ser um problema, sabe? Então eu vejo que tem que dar uma olhada um pouquinho mais aprofundada assim.

**Daniely Luz Santos:** Ah, eu acho que poderia fazer um cheque, eh, poderia fazer um cheque de sanidade em todas as campanhas, mas eu entendo. E aí eu acho que a Carol tá tem mais experiência ali na na visão de por onde as qual os momentos que acontecem a comunicação. Eu entendo que o a customer IO, o que tá lá que é cor lá, não é um problema a gente comunicar com o cliente ou eu não tô chegando para negociação aí pode ser que que na teoria posso eu posso encher o saco do cliente.

  
  

### **00:32:38**

  

**Daniely Luz Santos:** Desculpa, eu nem tinha visto que ela tinha levantado a mão.

**Leonardo Cruz:** Não, que isso, Daniely. Eh, eu acho que essa é uma discussão importante, mas daí vem o desdobramento que eu queria dar pro assunto aqui. E obviamente a gente pode retomar, mas eh a gente quando começou a estruturar a solução é uma solução, crditas. A gente quer chegar na solução ideal que resolva todos esses cases, mas nesse momento, pelo que eu entendo da estrutura do que a gente criou e do problema inicial, que é a gente não pode comunicar de hipótese alguma um lead de parceiro se isso tá fora das regras. Eu acho que a solução que a gente pensou idealmente que o Carlos apresentou, enviando o evento para Braise, a gente trava essa porta. Passo um, como a gente vai tratar o customer? Porque eu também tinha essa visão lá, era o transacional, eu acho que não entrava nessa nessa primeira regra ali. A gente tava discutindo não promocionar o lead do parceiro, mas falar pro pro lead do parceiro: "Olha, volta e termina o seu a sua proposta". Eu acho que não me parece o problema original. Então acho que a solução que a gente pensou mudando de MDM para Braze, acho que a gente resolve o passo um e daí acho que a gente pode quebrar em etapas.

  
  

### **00:33:57**

  

**Leonardo Cruz:** Eu não acho que essa solução é uma solução que e no Q3 vai tá entregue, mas acho que agora a gente tem que começar realmente essa discussão mais mais complexa. A gente primeiro pulou um pouco o Cerou porque a gente entendia que não era exatamente onde estava o problema, mas agora eu tenho a clareza que a gente tem que retomar essa discussão, testar mais e cases, eh estruturar melhor a solução e até porque o maçã, o Aurélio, eles também querem usar essa ideia de solução para ser a solução definitiva. Então meio que aqui a gente tá fazendo o passo basilar para essa solução, mas tem muito mais complexidade que até a gente aqui talvez não consiga mapear agora, que é os pontos que Aurélio sempre traz. Acho que é uma discussão importante, mas acho que o problema inicial, a solução atende. Mas agora a gente tem que começar esse mapeamento do do restante das questões.

**Carolina Gancev:** Eh, eu eu queria falar sobre as campanhas. Na verdade, são vários vários pontos que a gente tem que tocar aqui, né? Tem CRM que cuida das campanhas transaccionais e relacionais, e a gente tem as réguas de cobrança, que, até onde eu entendo, não estão com CRM, elas ficam eh com outro time, né? Então aqui a gente já vê que tem um gap e uma oportunidade, porque tudo bem que são momentos distintos da jornada, mas a pessoa uso é a mesma, né?

  
  

### **00:35:22**

  

**Carolina Gancev:** Então, a gente precisa entender, a gente não tem, eu pelo menos nunca vi, nunca fiz um mapeamento da vida dessa pessoa na acreditas e os momentos em que a gente fala com essa pessoa por quais canais. Isso falando de a de do momento em que a pessoa é livre para depois o momento que a pessoa faz a gestão do empréstimo e eh fique na implant porque na parte do pós venda, né? Então, depois que a pessoa contratou o crédito, a gente tem duas réguas distintas. A gente tem a régua de adimplentes, que é onde a pessoa vai recebendo os boletos, os os os e-mails mensais ali sobre os pagamentos.

**Washington Da Silva Florentino:** M.

**Carolina Gancev:** e a dinad implência, que é uma régua de cobrança, que ela segue uma outra lógica, principalmente porque a gente começa a ativar eh o nosso atendimento em que as pessoas ligam para ir atrás dessas pessoas e tudo mais, tá? Então, eu acho que a gente, quando a gente tá falando de pegar o consenso da pessoa para entrar em contato com ela, a gente precisa olhar a vida inteira dessa pessoa, do momento do lead até o momento em que ela quita o contrato ou que ela vira W e a gente faz a retomada, porque aí a gente vai entender os momentos que a gente tá falando, a frequência que a gente tá falando e como isso vai acontecer, porque as regras de consentimento elas elas têm que considerar a questão da nadimplência.

  
  

### **00:36:38**

  

**Carolina Gancev:** Então, uma pessoa que está na gente. Contato com ela. E ou a pessoa que tem um contrato fechado com a gente, ela também não pode pedir pra gente não entrar em contato com ela, porque a gente precisa conseguir mandar o boleto para essa pessoa. Boa, se essa regra já existe, é boa, mas é bom a gente considerar. Da mesma forma que a gente precisa pensar nas campanhas de repeating, né? Então, a pessoa que já é cliente, a gente ela recebe, continua recebendo incentivo de pré-aprovado e tudo mais. Então, eu acho que a gente podia fazer um um esforço aqui e fazer esse mapeamento da vida da pessoa, considerando esses diferentes casos de uso de lead returning, de repeating, quitados, eh, adimplantes e nadimples. Aí adimplantes por faixa de atraso, porque dependendo a faixa de atraso a gente entra numa régua de retomada, né? Então, é bem complexa essa essa régua. Acho que a gente podia tentar fazer esse mapa para ter essa visão geral dos dos momentos em que a gente fala com as pessoas, tá? E aí não é só design aqui. Acho que design pode com certeza eh ajudar, mas a gente tem aqui eh CRM, cobrança, portfólio, collections, a própria tua aqui com a visão cross de return.

  
  

### **00:37:51**

  

**Carolina Gancev:** Então, acho que são várias áreas que a gente vai ter que envolver para fazer esse MPA.

**Jota:** O meus 5 centavos aqui são dois, tá? Primeiro que além de tudo isso que a Carol falou, acho que tem ainda algumas réguas que são criadas pelas unidades de negócio, né, que estão fora do nosso radar aqui, né, que são disparados por BP, cara, são tem umas coisas ali, você puxa o esqueleto, acontece. Eu acho que inclusive é uma das coisas que eu tenho mais medo aqui, tá? São essas réguas que foram criadas por time de BP, porque eu vi uma recentemente de um cliente de parceiro que a régua era assim: "Cara, você não teve o teu crédito aprovado em alto, então vem aqui e contrata um crédito consignado". Tipo, era uma era alguma coisa, tipo, você oferecer num outro produto sem citar o nome do parceiro e e era uma régua, tipo, na hora que o cara teve o crédito negado, entendeu? Tipo, não teve nenhum tempo de maturação desse cliente, nada, entendeu, cara? Então, tu e aí o outro papo aqui que eu já tive Vinicius é sobre o ownership disso aqui, porque eu acho que tá todo mundo envolvido, acho que todo mundo tem ciência do caso, mas a gente precisa ter um ownership aqui, alguém que vai tocar o bombo disso aqui.

  
  

### **00:39:11**

  

**Jota:** O Léo tá super dedicado desde que a gente trouxe o tema. Acho que o Léo é é um dos mais interessados aqui, tu, mas eu acho que o tema não é necessariamente aquisition, tá? Eh, assim, eh, eu não sei se esse tema deveria ficar como ownership de acquisition. Eu acho que isso aqui, pela complexidade para mim é um tema, é um tema muito mais de CRM mesmo, tu e foi esse papo que eu dei pro Vinicius, tá? que eu acho que tem que ser algo que e tá todo mundo aqui com interesse de de nos comprometer. Eu acho que a gente tem um risco hoje, cara, que é que eu já dei visibilidade para principalmente paraas lideranças de de contratos que a gente tem com parceiros e que a gente tá infringindo, né? Então, eu acho que o risco tá relativamente controlado, mas eh a gente tem esse risco hoje, tá? E os principais parceiros. Então, eu acho que tem essa questão de ownership aqui também, tá? Então, acho que eh eu não sei se vai ser você exatamente, tá? Acho que é um é um trabalho complexo aqui. Acho que eu tô super aqui para apoiar no que for necessário. Do mesmo jeito que eu apoiei o Léo e o time de Comunication, quem precisar do meu apoio aqui, eu ajudo a apoiar, a dar a tentar priorizar esse assunto com as lideranças.

  
  

### **00:40:24**

  

**Jota:** Isso para mim não é não é problema nenhum. Eu ajudo. Não seja alguém aqui mesmo tocando bumbo, cara, indo atrás. Tem várias áreas envolvidas, sabe? eh, marcando reunião, cara, fazendo isso, mesmo que o Léo tem se esforçado aqui para fazer, tá? É, é a minha opinião, tá? Não posso tá errado aqui, mas acho que é um assunto que essas duas coisas, né? tentar tirar do eh esse essas outras réguas que existem aí, pirata, essas outras, vou chamar de pirata, essas réguas piratas que foram criadas pelas unidades de negócio. A gente precisa, cara, botar a mão nisso e tentar, já que a gente tá criando tudo isso aqui, olhando esse contexto mais amp acho que também mergulhar nisso. E a outra coisa é, cara, é eh ficar meio que de PM disso aqui, entendeu?

**Tuane Westphal:** Não, realmente eu concordo que essa parte ela tem que teria que ter mais governança e inclusive é um desejo antigo de CRM aqui que tudo isso viesse para Braz inclusive, só que a gente tem várias limitações, né? E aqui entra limitações de dados. Por exemplo, hoje a gente não tem dado real time para trazer essa comunicação transacional para Braz. já entra aí.

  
  

### **00:41:29**

  

**Tuane Westphal:** A gente já queria inclusive trazer isso tudo para cá eh esse ano, mas a gente teve que estender mais um ano customer só para vocês terem uma noção, eu participei de um outro fórum recente. A gente tem mais 50 números de WhatsApp eh hoje na Acreditas que falam com o cliente. É muita coisa. Inclusive o Tom aqui já tá vendo porque foi ele que apresentou esse dado. Eu fiquei chocada, sabe? Então, realmente tem muita coisa que a gente fez, muito puxadinho aqui e não acho que a gente vai conseguir resolver isso, por exemplo,

**Washington Da Silva Florentino:** M.

**Tuane Westphal:** nem até o final desse ano, assim, porque tem muita limitação técnica também ao longo desse negócio, sabe? Acho que é um ponto que a gente sempre precisa mapear, concordo com vocês, que a gente precisa olhar, mas não adianta a gente achar que a gente vai acabar com o customer IO, porque não vai, até porque tem várias áreas que usam ele, várias áreas de cobrança, inclusive, como a Carol já falou. Então acho que é um ponto aqui que vale esse mapeamento pra gente entender um pouquinho mais, mas não conseguimos garantir, por exemplo, que isso vai acabar até o final desse ano, por exemplo, até o final de 2026, que está em 2027, porque a gente tem algumas limitações técnicas aqui ainda que não nos permitem que isso vá tudo paraa race, que é o nosso sonho, né?

  
  

### **00:42:39**

  

**Tuane Westphal:** Aqui eu acho que no momento em que a gente tiver toda a governança dessas réguas, esse é o melhor dos mundos que a gente tem. M.

**Jota:** E só pegando carona, eu acho que assim hoje um dos temas do T hall muito return, né? Então acho que assim tem tudo a ver com o que a gente tá falando aqui, entendeu? Então você vê é uma coisa que tá na cabeça do Sérgio, tá na cabeça do Renato, entendeu? Cara, eu acho que a gente precisa trazer se é realmente eh um um tema super estratégico que tá sendo tocado eh eh eh conduzido por eles. Acho que a gente precisa expor isso e eventualmente já tentar amarrar isso com uma solução eh eh não definitiva, né, mas uma solução mais robusta pro para essa questão, entendeu? Então acho que para mim o que o que o ideal aqui era a gente ter, eu entendo o que você tá falando, p\*\*\* que sá nem em 2027, mas o que que precisaria pra gente corrigir isso? Qual que é o esforço? Aonde estão os problemas, entendeu? Acho que a gente precisava ter realmente aqui um diagnóstico, entendeu, de de disso tudo que a gente tá falando. Acho que a gente tem que conseguir em paralelo aqui, tentando resolver minimizar aqui o nosso risco, que é o que a gente tá fazendo, mas precisava ter um diagnóstico um pouquinho mais robusto aqui do que que a gente tem hoje e aonde a gente quer chegar, entendeu?

  
  

### **00:43:51**

  

**Jota:** Eu acho que isso é é um tema aqui que eu acho que ele seria importante.

**Daniely Luz Santos:** Mas aí aqui até pegando o gancho do J, eh, o problema que a gente e o que o Léo trouxe, essa iniciativa veio para resolver o problema de comunicação com os parceiros. Aqui a gente resolve porque eu posso comunicar com uma pessoa que veio de parceiros, mas ela tá devendo pra gente. Isso não é um problema. que seria via eh customer eu posso comunicar com uma pessoa que veio eh por parceiros e depois voltou no meu leadform novamente, organicamente? Então quando eu penso em no problema que isso, essa frente nasceu, a gente tá resolvendo end to end com glória, com com total tranquilidade, porque não tem comunicação do CRM. que não sai da brave. Concordam? Tipo, para mim tá bem perdido isso.

**Tuane Westphal:** Eu não tenho certeza, Dani. Eu não tenho realmente certeza. Eu acho que não. Eu acho que não, mas eu não tenho certeza. Por isso que eu acho que a gente precisa mapear. Eu concordo com o que a gente com a Carol que a gente precisa mapear isso de uma forma mais assertiva, porque é isso,

**Jota:** E quando você fala

  
  

### **00:45:18**

  

**Tuane Westphal:** é o que é o que a gente falou. A gente tem 50 números de WhatsApp hoje em tese,

**Jota:** só

**Tuane Westphal:** CRM tem três aqui, um para cada BU. E esses outros 47 que a gente tem aqui, de onde eles estão saindo? Não

**Jota:** é 18 no meu time aqui que são os se você tá falando WhatsApp,

**Carolina Gancev:** Так.

**Jota:** tem 18 no meu time aqui que eles vão migrar aí,

**Tuane Westphal:** sei.

**Jota:** se Deus quiser, né, Tom, para Tu né, então a gente vai acabar com isso. Mas o o o Dani, quando você falou aqui de p\*\*\*, ela já saiu,

**Tuane Westphal:** sa

**Jota:** mas quando ela falou da questão da comunicação, o problema hoje não é a comunicação, o problema é a comunicação por tipo de parceiro, né? Isso a gente ainda não consegue segmentar. Essa é a dor hoje, né? E aí a gente tem as regras diferentes pro tipo de parceiro, né, Léo? Acho que é isso que a gente ainda tem aqui de desafio. A gente sabe quando vem de parceiro, mas eu não sei de qual parceiro vem. E é isso o problema que eu enfrento hoje, né? E é isso que expôs a gente.

  
  

### **00:46:16**

  

**Carolina Gancev:** É, o que eu ia sugerir aqui é a gente começar usar uma mentalidade de produto aqui, começar a menor, né? Então, acho que isso que a Dani trouxe é importante. A gente vai começar pelo usage de parcerias, que acho que é o que tá mais quente e que a gente vai resolver ponta a ponta. Então, acho indo na linha também do que o J propôs de alguém liderar essa frente com essa cabeça meio de produto, é fazer de fato esse holdmap. A gente começa com parcerias, depois a gente entende autoe equity, depois a gente entende home equity. Aí quando eu falo entende autoe equity não é só lead, é o que eu falei, ponta a ponta, régua de cobrança, como é que tá e essas essa essa parte lá em portfólio pra gente ter essa visão do todo, porque se a gente for tentar mapear tudo, a gente vai morrer na praia. Então, minha sugestão seria, vamos resolver parcerias. Resolvido parcerias, já é uma parte de autoequity, aí a gente foca em autoequity e depois a gente segue pros outros produtos, porque uma hora a gente vai ter que falar de seguros, que ninguém lembra de seguros. A gente tem que lembrar que existe seguros aqui na Creditas, seguros tá naído, a gente precisa começar a entender como é que vai ser essa régua.

  
  

### **00:47:22**

  

**Carolina Gancev:** A gente tem que falar de consignado, né? a gente tem que falar de cartão de crédito, de cartão benefício. Então assim, a gente costuma ficar em mente só alto e home porque são as nossas maiores BUUS, mas a gente tem um monte de produto que um monte de régua. E essa API e o que a gente tá estabelecendo aqui como padrão de trabalho deveria servir para todos os produtos creditas, que é isso que a Tô falou, a gente tem 50 números. Por que que tem 50 números? Deveria ser um número que atende todo mundo, principalmente agora que a gente tá indo com essa questão do username e do WhatsApp, né? Que a gente não vai ter como ter vários usernames, a gente vai ter que definir um e vai ter que ser um número oficial. acreditas, né? Eh, então acho que a minha sugestão é essa para pra gente otimizar o nosso tempo aqui da reunião, é acho que é definir quem vai ser, quem vai encabeçar, quem vai ser o dono e começar a puxar um roadmap aí de próximos passos de como a gente trabalha isso aí. Não sei, J, você tá com a mão levantada, não sei se você quer falar.

  
  

### **00:48:16**

  

**Carolina Gancev:** Yeah.

**Jota:** Sorry, sorry, gente. Desculpa.

**Leonardo Cruz:** Ó, mas acho que aqui isso me parece o caminho mesmo, Carol. Acho que agora é a gente ter esse entendimento e e começar a construir esse road map. A gente tá bem avançado nas discussões do do case e de parceiros. Acho que é o que tá mais próximo da gente conseguir e daí a gente pode construir. Acho que de próximo passo a gente pode considerar isso. E aqui do nosso lado em exition, nessa situação específica dos parceiros, a gente vai voltar para casa e tentar entender a melhor forma da gente mandar o dado para braze, né, pra gente continuar trabalhando nisso enquanto a gente pensa quais são os próximos itens do nosso roadmap. É isso, gente, por enquanto.

**Carolina Gancev:** Essa essa reunião já tá recorrente, né, Léo?

**Leonardo Cruz:** Toda quarta-feira às

**Carolina Gancev:** É, aí acho que a gente pode ir falando desses próximos passos aqui e rever o fórum,

**Leonardo Cruz:** 10.

**Carolina Gancev:** porque não tem ninguém de collections, não tem ninguém de portfólio. Eh, eu acho que nesse momento, enquanto a gente tá falando de parcerias, talvez não é o momento, mas pensar em como nos quando a gente for começar a falar de jornada mesmo, por exemplo, autoecot e começar a trazer as pessoas para cá.

**Leonardo Cruz:** Fechado. Gente,

**Jota:** Fechado,

**Leonardo Cruz:** muito obrigado. Eu vou mandar no nosso canal o vídeo e a transcrição e os próximos passos que a gente acordou aqui, tá bom?

**Carolina Gancev:** Combinado.

**Jota:** gente. Obrigado, viu?

**Leonardo Cruz:** Ali

**Jota:** Valeu,

**Carolina Gancev:** Valeu,

**Carlos Gabriel Sluzala:** Ле.

  
  

### **A transcrição foi encerrada após 00:50:09**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr