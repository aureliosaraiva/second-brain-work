# **ð Observações**  

 set. 11, 2026

## **Sync Eng BUs**

convidado [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Jonattas Pedroso](mailto:jonattas.pedroso@creditas.com) [Rafael Poltronieri Xavier Borges](mailto:rafael.borges1@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Leandro Varella Tocachelis](mailto:leandro.tocachelis@creditas.com) [~~Renato Zannon~~](mailto:renato.zannon@creditas.com.br)

Anexos [Sync Eng BUs](https://calendar.google.com/calendar/event?eid=NDZxcmV1ZGMzNnAwMXA2cGoxOXBzaXBxbmpfMjAyNjA5MTFUMTkwMDAwWiBlZHVhcmRvLm1hY2FuQGNyZWRpdGFzLmNvbQ) [Notes - \[Proposta\] Sync Eng BUs](https://docs.google.com/document/d/1neCOqO4BCcaRv7r6u75pFhRyPkK0V6tKk8ekJys9DQQ/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1DylTwWqnc8ZrwxNNTtmGcZIpuFtg24AtdZ7waAN3Mz8/edit?usp=drive_web&tab=t.njs67rt1z6bo) 

  
  

### **Resumo**

Reunião de alinhamento estratégico com foco em infraestrutura e IA.  
  
**Certificados e Armazenamento de Contratos**  
Certificado digital tornou-se obrigatório nas jornadas de home. Arquivos de contratos são salvos na aplicação documents após o encerramento.  
  
**Unificação de Business to Business**  
Proposta central consiste em unificar a base de cadastro de CNPJ e contratos. Portal de logistas do México será reaproveitado para reduzir esforços.  
  
**Governança de Inteligência Artificial**  
Uso do Harness Creditas é monitorado para garantir melhores práticas de engenharia. Métricas de utilização são reportadas semanalmente.

  
  

### **Decisões**

## **Alinhada**

  - **Adequação da aplicação para múltiplos fornecedores de assinatura** Estabeleceu-se a realização de estudos e ajustes na arquitetura da aplicação para suportar um segundo fornecedor de assinatura de contratos além da ClickSign.
  - **Diretriz de adoção do Harness para desenvolvimento** Definiu-se a diretriz de monitoramento e incentivo obrigatório para que os times de desenvolvimento utilizem o Harness e suas skills nas entregas da Creditas.

  
  

### **Próximas etapas**

  - \[Eduardo Maçan\] Encaminhar DocuSign: Encaminhar as informações recebidas da DocuSign para que Henrique possa avaliar.
  - \[Henrique Luiz Sousa\] Analisar DocuSign: Analisar a documentação e o portal de desenvolvedor da DocuSign para identificar funcionalidades relevantes.
  - \[Eduardo Maçan\] Solicitar Preços: Solicitar via e-mail informações sobre valores e escalonamento para um volume de 100 mil assinaturas mensais na DocuSign.
  - \[Henrique Luiz Sousa\] Atualizar Estudo: Atualizar o estudo de viabilidade para inclusão de um segundo fornecedor de assinatura e apresentar os custos e capacidade de abstração.
  - \[Henrique Luiz Sousa\] Investigar WhatsApp: Investigar como incorporar o canal de WhatsApp no modelo atual de assinatura de contratos.
  - \[Henrique Luiz Sousa\] Alinhar Arquitetura: Coordenar com o time para definir a arquitetura necessária para suporte a múltiplos fornecedores de assinatura.
  - \[Andre Da Silva Cardoso\] Revisar Observabilidade: Analisar a ADR de observabilidade para identificar falhas e discutir melhorias necessárias com os times.
  - \[Andre Da Silva Cardoso\] Follow-up ReIs: Questionar Eron e Thiago sobre o progresso do projeto ReIs.
  - \[Eduardo Maçan\] Publicar receita Claude: Escrever artigo no LinkedIn contendo o passo a passo de como configurar e utilizar o Claude como interface principal de trabalho.
  - \[Eduardo Maçan\] Verificar métricas Harness: Investigar se existe uma plataforma ou painel onde a gestão possa acompanhar as métricas de utilização das skills do Harness.
  - \[Renan Santos\] Implementar usando Harness: Implementar uma tarefa utilizando o Harness para compreender o processo e o fluxo de desenvolvimento oficial.
  - \[Renan Santos\] Validar uso Harness: Confirmar com o time se estão utilizando as ferramentas do Harness nos processos de desenvolvimento.
  - \[O grupo\] Experimentar Claude: Adotar o uso do Claude como interface de trabalho para organizar tarefas, documentos e interações diárias.
  - \[O grupo\] Garantir adoção Harness: Assegurar que todos os times utilizem as skills e os recursos providos pelo Harness nos fluxos de trabalho.

  
  

### **Detalhes**

  - **Status de Home e Requisitos de Certificado Digital**: Eduardo Maçan relatou uma conversa mantida com a DocuSign a respeito das jornadas de home, apontando que o processo exige obrigatoriamente assinatura com certificado digital. Henrique Luiz Sousa confirmou a obrigatoriedade do certificado e mencionou que a ClickSign suporta essa utilização, assim como a DocuSign ([00:01:32](https://docs.google.com/document/d/1DylTwWqnc8ZrwxNNTtmGcZIpuFtg24AtdZ7waAN3Mz8/edit?ouid=108913238464406425154#heading=h.oy1dzqazxtlg)).
  - **Gestão e Armazenamento Pós-Assinatura de Contratos**: Henrique Luiz Sousa esclareceu que o processo de contrato é encerrado após a assinatura, sendo os arquivos salvos na aplicação documents gerenciada pelo time trust, após uma estrutura antiga realizar o salvamento no S3. Eduardo Maçan e Henrique Luiz Sousa alinharam que não há fluxos complexos remanescentes no módulo contracts após a finalização ([00:03:53](https://docs.google.com/document/d/1DylTwWqnc8ZrwxNNTtmGcZIpuFtg24AtdZ7waAN3Mz8/edit?ouid=108913238464406425154#heading=h.3dl8c52fmbpc)).
  - **Visão Unificada de Business to Business para Auto Equity e Home Finance**: Andre Da Silva Cardoso apresentou os desdobramentos de uma reunião sobre a visão de logistas de auto equity, discutindo a criação de uma estrutura unificada de business to business para abranger auto equity, portal do logista e home finance. A proposta central consiste em unificar a base de cadastro de CNPJ, contratos, taxas e acordos, preservando jornadas independentes para cada modalidade de negócio ([00:06:02](https://docs.google.com/document/d/1DylTwWqnc8ZrwxNNTtmGcZIpuFtg24AtdZ7waAN3Mz8/edit?ouid=108913238464406425154#heading=h.v3ie6ljgf45w)).
  - **Reaproveitamento do Portal de Logistas do México**: Andre Da Silva Cardoso constatou que o México já possui um portal de logistas operacional e compartilhou o acesso em ambiente de estágio com Jota ([00:07:08](https://docs.google.com/document/d/1DylTwWqnc8ZrwxNNTtmGcZIpuFtg24AtdZ7waAN3Mz8/edit?ouid=108913238464406425154#heading=h.r9tgtrr9k616)). Eduardo Maçan e Andre Da Silva Cardoso avaliaram que a adoção dessa solução mexicana pode eliminar um esforço de desenvolvimento estimado entre três e cinco semanas, dependendo da análise de adequação aos produtos locais ([00:07:59](https://docs.google.com/document/d/1DylTwWqnc8ZrwxNNTtmGcZIpuFtg24AtdZ7waAN3Mz8/edit?ouid=108913238464406425154#heading=h.hxju4hoaq4mz)) ([00:11:13](https://docs.google.com/document/d/1DylTwWqnc8ZrwxNNTtmGcZIpuFtg24AtdZ7waAN3Mz8/edit?ouid=108913238464406425154#heading=h.w9zxiy384jb0)).
  - **Incidente no Aplicativo Dendrito e Qualificação de Leads**: Andre Da Silva Cardoso informou sobre uma falha crítica no Dendrito, um componente de machine learning aplicado à qualificação de leads de home, que estava retornando valor zero para aprovações e gerando recusas indevidas ([00:12:14](https://docs.google.com/document/d/1DylTwWqnc8ZrwxNNTtmGcZIpuFtg24AtdZ7waAN3Mz8/edit?ouid=108913238464406425154#heading=h.y7dn082t3kal)). O time de engenharia de dados identificou a origem do problema e planejou a aplicação da correção corretiva ([00:13:29](https://docs.google.com/document/d/1DylTwWqnc8ZrwxNNTtmGcZIpuFtg24AtdZ7waAN3Mz8/edit?ouid=108913238464406425154#heading=h.9oyqd54v20vr)).
  - **Desafios de Observabilidade e Confiabilidade dos Sistemas**: Andre Da Silva Cardoso criticou a baixa observabilidade dos sistemas e a proliferação de alarmes ignorados pelos times, o que dificulta a detecção precoce de falhas operacionais. Eduardo Maçan e Andre Da Silva Cardoso pontuaram que lacunas na observabilidade expõem a operação a incidentes críticos inesperados ([00:15:27](https://docs.google.com/document/d/1DylTwWqnc8ZrwxNNTtmGcZIpuFtg24AtdZ7waAN3Mz8/edit?ouid=108913238464406425154#heading=h.iy1ni35eehb4)).
  - **Análise de Custos e Estudo para Múltiplos Fornecedores de Assinatura**: Eduardo Maçan encaminhará a documentação da DocuSign para Henrique Luiz Sousa analisar as funcionalidades e verificar os custos para um volume escalonado de 100.000 assinaturas mensais ([00:16:44](https://docs.google.com/document/d/1DylTwWqnc8ZrwxNNTtmGcZIpuFtg24AtdZ7waAN3Mz8/edit?ouid=108913238464406425154#heading=h.p8u9ruczp5bj)). Eduardo Maçan destacou que a DocuSign possui tarifas superiores às da ClickSign, cujos custos em volume chegam a 85 centavos por assinatura. Henrique Luiz Sousa relatou que o time iniciou um estudo técnico para adequar a aplicação a múltiplos fornecedores, permitindo chaveamento dinâmico entre eles ([00:17:59](https://docs.google.com/document/d/1DylTwWqnc8ZrwxNNTtmGcZIpuFtg24AtdZ7waAN3Mz8/edit?ouid=108913238464406425154#heading=h.g1rpbray5xrm)).
  - **Inovações na Experiência do Cliente com Assinatura via WhatsApp e Biometria**: Eduardo Maçan exibiu uma demonstração de assinatura e captura de biometria facial realizada diretamente pelo WhatsApp, utilizando as interfaces da Meta ([00:21:58](https://docs.google.com/document/d/1DylTwWqnc8ZrwxNNTtmGcZIpuFtg24AtdZ7waAN3Mz8/edit?ouid=108913238464406425154#heading=h.3g0iqqbadw64)) ([00:26:23](https://docs.google.com/document/d/1DylTwWqnc8ZrwxNNTtmGcZIpuFtg24AtdZ7waAN3Mz8/edit?ouid=108913238464406425154#heading=h.m095ba5s6ed4)). Henrique Luiz Sousa comentou que a ClickSign planeja disponibilizar recursos semelhantes em futuros lançamentos e mencionou a tentativa de eliminar o token por SMS para reduzir o atrito na jornada ([00:23:43](https://docs.google.com/document/d/1DylTwWqnc8ZrwxNNTtmGcZIpuFtg24AtdZ7waAN3Mz8/edit?ouid=108913238464406425154#heading=h.uxgy4uabmoz4)). No entanto, Henrique Luiz Sousa alertou que a remoção do token pode introduzir riscos jurídicos de contestação ([00:26:23](https://docs.google.com/document/d/1DylTwWqnc8ZrwxNNTtmGcZIpuFtg24AtdZ7waAN3Mz8/edit?ouid=108913238464406425154#heading=h.m095ba5s6ed4)), enquanto Eduardo Maçan solicitou a investigação técnica da integração com o canal de WhatsApp ([00:28:14](https://docs.google.com/document/d/1DylTwWqnc8ZrwxNNTtmGcZIpuFtg24AtdZ7waAN3Mz8/edit?ouid=108913238464406425154#heading=h.vtznmcc8j7se)).
  - **Automação de Requisições de Compra Corporativas utilizando o Claude**: Eduardo Maçan demonstrou o uso bem-sucedido do Claude com navegador embutido para abrir automaticamente uma requisição de compra destinada à Cox Automotive do Brasil devido à falta de saldo ([00:31:32](https://docs.google.com/document/d/1DylTwWqnc8ZrwxNNTtmGcZIpuFtg24AtdZ7waAN3Mz8/edit?ouid=108913238464406425154#heading=h.z1sgli76selz)) ([00:35:03](https://docs.google.com/document/d/1DylTwWqnc8ZrwxNNTtmGcZIpuFtg24AtdZ7waAN3Mz8/edit?ouid=108913238464406425154#heading=h.sit8o5rujd4h)). O Claude navegou pelas interfaces administrativas corporativas do Oracle, preencheu descrições complexas, calculou o orçamento anual com projeção de reajuste de 5% com base em notas anteriores, e notificou Franciele via Slack ([00:32:47](https://docs.google.com/document/d/1DylTwWqnc8ZrwxNNTtmGcZIpuFtg24AtdZ7waAN3Mz8/edit?ouid=108913238464406425154#heading=h.av59gqfe4hji)) ([00:46:18](https://docs.google.com/document/d/1DylTwWqnc8ZrwxNNTtmGcZIpuFtg24AtdZ7waAN3Mz8/edit?ouid=108913238464406425154#heading=h.7b59l1yj5yqt)).
  - **Integração do Claude com o Obsidian para Gestão de Conhecimento e Tarefas**: Eduardo Maçan apresentou a utilização do Claude integrado via Model Context Protocol ao Obsidian para consolidar transcrições de reuniões desde o início do ano, registrar action items de participantes como Renan Santos e automatizar a limpeza da caixa de entrada de e-mails ([00:37:30](https://docs.google.com/document/d/1DylTwWqnc8ZrwxNNTtmGcZIpuFtg24AtdZ7waAN3Mz8/edit?ouid=108913238464406425154#heading=h.kd4f656cutu2)) ([00:45:24](https://docs.google.com/document/d/1DylTwWqnc8ZrwxNNTtmGcZIpuFtg24AtdZ7waAN3Mz8/edit?ouid=108913238464406425154#heading=h.ios8p1ihbdx0)). Renan Santos expressou interesse em adotar automações similares para gerenciar tarefas e notas pessoais ([00:38:53](https://docs.google.com/document/d/1DylTwWqnc8ZrwxNNTtmGcZIpuFtg24AtdZ7waAN3Mz8/edit?ouid=108913238464406425154#heading=h.d2e8mdah460q)) ([00:44:18](https://docs.google.com/document/d/1DylTwWqnc8ZrwxNNTtmGcZIpuFtg24AtdZ7waAN3Mz8/edit?ouid=108913238464406425154#heading=h.4g4df8evz635)).
  - **Desafios de Ruído e Gestão de Conectores de Inteligência Artificial**: Renan Santos e Andre Da Silva Cardoso discutiram os desafios relacionados ao ruído gerado por resumos automáticos e potenciais erros de tradução em contextos multilíngues ([00:39:57](https://docs.google.com/document/d/1DylTwWqnc8ZrwxNNTtmGcZIpuFtg24AtdZ7waAN3Mz8/edit?ouid=108913238464406425154#heading=h.t4izt1rwatg3)). Andre Da Silva Cardoso alertou que o uso excessivo de Model Context Protocol eleva o consumo de tokens e o risco de estourar cotas operacionais ([00:51:42](https://docs.google.com/document/d/1DylTwWqnc8ZrwxNNTtmGcZIpuFtg24AtdZ7waAN3Mz8/edit?ouid=108913238464406425154#heading=h.gfpgswvpdmpc)).
  - **Obrigatoriedade e Acompanhamento do Uso do Harness pelos Desenvolvedores**: Eduardo Maçan enfatizou que o uso do Harness Creditas não é opcional e que a liderança monitorará sua adoção para garantir o cumprimento das melhores práticas de engenharia, como a instrumentação de observabilidade com o Datadog ([00:54:25](https://docs.google.com/document/d/1DylTwWqnc8ZrwxNNTtmGcZIpuFtg24AtdZ7waAN3Mz8/edit?ouid=108913238464406425154#heading=h.cviq1d1uyp07)). Embora a geração de código por inteligência artificial alcance índices superiores a 90%, o uso de skills específicas do Harness permanece em torno de 20%, exigindo maior disciplina dos desenvolvedores ([00:55:50](https://docs.google.com/document/d/1DylTwWqnc8ZrwxNNTtmGcZIpuFtg24AtdZ7waAN3Mz8/edit?ouid=108913238464406425154#heading=h.kfx9ruhsgewv)).
  - **Estratégia de Governança das Skills de Inteligência Artificial pela Artificial Intelligence Factory**: Renan Santos e Henrique Luiz Sousa discutiram o comparativo entre o uso de ferramentas anteriores, como o Super Powers, e o Harness, concluindo que o Harness oferece maior especificidade para o contexto da Creditas ([00:57:00](https://docs.google.com/document/d/1DylTwWqnc8ZrwxNNTtmGcZIpuFtg24AtdZ7waAN3Mz8/edit?ouid=108913238464406425154#heading=h.6k2wpafrsqj4)). Eduardo Maçan concluiu que o time da Artificial Intelligence Factory deve estruturar os blocos principais e manter canais abertos para contribuições e curadoria de novas práticas criadas pelos desenvolvedores ([00:57:59](https://docs.google.com/document/d/1DylTwWqnc8ZrwxNNTtmGcZIpuFtg24AtdZ7waAN3Mz8/edit?ouid=108913238464406425154#heading=h.1ra0ki4251l)).
  - **Métricas e Acompanhamento do Hardness**: O problema abordado refere-se à forma de evolução e monitoramento do hardness, com a perspectiva de que a ferramenta deve evoluir coletivamente e não ser uma imposição hierárquica. Henrique Luiz Sousa questiona onde é possível observar as métricas de utilização do Harners. Eduardo Maçan aponta que essas métricas são reportadas semanalmente nos sistemas da Factory, e assume o compromisso de verificar se existe um local específico para o acompanhamento gerencial ([00:59:08](https://docs.google.com/document/d/1DylTwWqnc8ZrwxNNTtmGcZIpuFtg24AtdZ7waAN3Mz8/edit?ouid=108913238464406425154#heading=h.wcr4pkou7uyg)).
  - **Atualização e Verificação da Engineer Matrix**: A discussão aborda a ausência de métricas específicas para o hardness na Engineer Matrix, que contempla apenas dados gerais de inteligência artificial. Renan Santos e Henrique Luiz Sousa avaliam o status de atualização da plataforma, verificando que há um snapshot de 04/09 referente ao fechamento do mês de agosto, o que indica uma rotina de atualização mensal ([00:59:08](https://docs.google.com/document/d/1DylTwWqnc8ZrwxNNTtmGcZIpuFtg24AtdZ7waAN3Mz8/edit?ouid=108913238464406425154#heading=h.wcr4pkou7uyg)). Renan Santos menciona que os times cadastrados na ferramenta ainda contêm incorreções e precisam de ajustes ([01:00:03](https://docs.google.com/document/d/1DylTwWqnc8ZrwxNNTtmGcZIpuFtg24AtdZ7waAN3Mz8/edit?ouid=108913238464406425154#heading=h.w8af0umna1mb)).
  - **Integração de Inteligência Artificial na Rotina de Trabalho**: Renan Santos compartilha a observação de que a inteligência artificial utilizada por Renato Felipell envia mensagens no Slack utilizando termos como "nós validamos", refletindo um trabalho em conjunto em formato de par entre a pessoa participante e a tecnologia. Eduardo Maçan e Henrique Luiz Sousa expressam interesse e bom humor com a instrução customizada aplicada por Renato Felipell ([01:00:03](https://docs.google.com/document/d/1DylTwWqnc8ZrwxNNTtmGcZIpuFtg24AtdZ7waAN3Mz8/edit?ouid=108913238464406425154#heading=h.w8af0umna1mb)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=eb9PKKQkPmEvP3KUpef9DxIPOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 11, 2026

## **Sync Eng BUs - Transcrição**

### **00:00:25**

  

**Leandro Varella Tocachelis:** Opa, mal demora aí que eu tava na

**Eduardo Maçan:** Não, eu também entrei agora também Não sabia se vocês tinham me esperado e e saído ou se todo mundo tava atrasado.

**Leandro Varella Tocachelis:** não sei, não sei. O André acho que tá de volta, né? Mais ou menos, mas tá por aí.

**Eduardo Maçan:** Não, ele já tá já me passou ali algumas coisas, inclusive um, eh uma coisa pra gente conversar ali, eu sei ele sobre, eh, sobre o status de catelió, o estado, melhor dizendo.

**Leandro Varella Tocachelis:** de home, imagino eu, né?

**Eduardo Maçan:** É.

**Leandro Varella Tocachelis:** Beleza. É, ele também já eu tenho que bater um papo com ele sobre isso também. Nossa, né?

**Eduardo Maçan:** Hum.

**Leandro Varella Tocachelis:** Ajeitar os ponteiros. Beleza, Henrique.

**Henrique Luiz Sousa:** E aí, gente? Boa tarde.

**Leandro Varella Tocachelis:** Ai

**Eduardo Maçan:** que eu tive uma conversa ontem com a com a Docin. Eles eu não não tive tempo de olhar o que eles me mandaram depois ali.

  
  

### **00:01:32**

  

**Henrique Luiz Sousa:** Uhum.

**Eduardo Maçan:** Eles eh, basicamente falaram que já tem um contrato nosso aqui com eles. Eu não sei, eu não acho que talvez você tivesse falado sobre isso que a gente já tem, né? Mas não que a gente use no pro cliente final. Acho que era algumas coisas mais assim estatutárias e coisas da da operação de acreditas mesmo.

**Henrique Luiz Sousa:** Hum. Legal.

**Eduardo Maçan:** E aí eles me questionaram sobre as nossas jornadas,

**Henrique Luiz Sousa:** Угу.

**Eduardo Maçan:** né? Eu falei:"Olha, eu eu tô muito por dentro da jornada atual de altas. A gente vai mexer na jornada de home". E e aí depois eu roubei uma horinha do do Ronaldo ontem para falar com ele sobre algumas coisas de de Rome para me preparar lá pro pro Imperson. E ele mencionou que Rome também tem que e e o Renan também comentou alguma coisa em outra conversa que Rome tem um um caso especial lá, né, de uma complicação extra contrato que vocês

**Henrique Luiz Sousa:** Uhum. Que é com relação ao certificado,

**Eduardo Maçan:** estavam para isso.

**Henrique Luiz Sousa:** né? Assinatura é com certificado que eles utilizam.

**Eduardo Maçan:** Tem em home.

  
  

### **00:02:42**

  

**Eduardo Maçan:** É obrigatório, é obrigatório ser assinatura com certificado.

**Henrique Luiz Sousa:** É. é obrigatório. Aí a gente tem um processo primeiro que gera o certificado, né? E o segundo, eh, no momento da assinatura, esse, esse certificado precisa ser utilizado. E a gente deu uma olhada na Click. A Clicks suporta o essa utilização de certificado. Acho que vale a gente olhar depois paraa Docsign também se eles têm essa funcionalidade. Se eles tiverem, acho que é é viável.

**Eduardo Maçan:** Eles eles têm eles têm.

**Henrique Luiz Sousa:** Tem. Ah, boa.

**Eduardo Maçan:** Eh, mas ele eles já meio que deram a letra lá que eles são mais caros que a Clix. Falei:"Ó, a gente tá abrindo espaço para outros fornecedores, a gente tá olhando os fornecedores que tem aí.

**Henrique Luiz Sousa:** Mhm.

**Eduardo Maçan:** A gente acabou encontrando com vocês no Pebrabante e eu eu achei que a abordagem deles mais corporativa no sentido de vamos cuidar de toda

**Henrique Luiz Sousa:** Угуm.

**Eduardo Maçan:** a sua jornada, do ciclo de vidas, dos seus documentos. E inclusive no pós assinatura, na gestão do repositório de documentos, etc.

  
  

### **00:03:53**

  

**Eduardo Maçan:** No final das contas, eu eu meio que dei uma engabelada neles porque eu não sabia o nosso processo depois da assinatura. Eu tava me preocupando só com a assinatura.

**Henrique Luiz Sousa:** Sì.

**Eduardo Maçan:** Mas depois eu imagine, eu falei para eles que achava que assim depois que isso acontecia a gente tinha nossa própria gestão lá dentro de do portfólio. Mas que que acontece? você que tem mais proximidade com esse processo.

**Henrique Luiz Sousa:** É, na verdade a gente acaba encerrando depois da assinatura, né? Aí nós temos ainda ali, nós salvamos o contrato do nosso lado e dentro de contracts a gente não tem nenhum fluxo após isso aí. E eu não sei se tem algum time que acessa ali formalization, talvez precisa entender um pouquinho melhor o qual seria o se tem algum

**Andre Da Silva Cardoso:** Perdão. No.

**Henrique Luiz Sousa:** fluxo pós assinatura, mas eu entendo que não.

**Eduardo Maçan:** Tá. É, eu também não conhecia nada. Eu só tinha tido sido exposto a até a assinatura do contrato,

**Henrique Luiz Sousa:** Uhum.

**Eduardo Maçan:** né? Porque é o que e eu não sei, realmente não sei dizer o que acontece com o contrato.

  
  

### **00:04:55**

  

**Eduardo Maçan:** Depois a gente salva ele assinado no S3.

**Henrique Luiz Sousa:** Uhum.

**Eduardo Maçan:** Que que como é que é?

**Henrique Luiz Sousa:** a gente salva em documents, que é uma aplicação que nós temos para fazer a gestão ali, né, de de documentos.

**Eduardo Maçan:** Ah, tá, tá.

**Henrique Luiz Sousa:** Então,

**Eduardo Maçan:** Verdade. Fica em documents

**Henrique Luiz Sousa:** eh, tem eh acho que a gente ainda tem da estrutura antiga salvando nós três, mas o destino final deve e deve ser em documents, que aí sim que faz no final das contas faz esse salvamento aí ness

**Eduardo Maçan:** verdade e

**Henrique Luiz Sousa:** também tá

**Eduardo Maçan:** documents tá no seu time também, não tá?

**Henrique Luiz Sousa:** tá em trust.

**Andre Da Silva Cardoso:** Perdão, um atraso, pessoal. a gente tava numa reunião de visão de logistas de auto equity e aí ela acabou envolvendo uma visão de evolução de business to business pra gente em vez de ficar criando cada um uma solução de business to business pensar em criar uma evolu um business to business para todo mundo de auto equity portal do logista e home fin para rentals e essas coisas e aí o Carlos falando, o J falando e tava tendo ali uma acabando evoluiu Yeah. para caramba. E a gente não conseguiu cortar o assunto.

  
  

### **00:06:02**

  

**Andre Da Silva Cardoso:** Perdão.

**Eduardo Maçan:** Não, sem problema. Mas eh isso é interessante também. Chegaram alguma conclusão a respeito? Porque assim, une os dois os braços que você tá olhando ali.

**Andre Da Silva Cardoso:** Eu falei que para mim isso era maravilhoso, seria perfeito, principalmente para organizar home, porque eu vejo que auto tá muito mais avançado em muita coisa do que home. E eu acho que seria muito uma visão muito boa de você criar o portal de logista que fosse uma coisa única, mas que tivesse cada um a sua própria jornada e que não precisasse, porque eles estavam falando:"Ah, mas autofim, autoecot não é exatamente a mesma coisa." Então ter uma visão de de unificada de business to business talvez não funcione. Aí o J trouxe uma uma imagem que se eu não me engano, ele apresentou pro Sérgio ou o Sérgio mostrou que eram de ilhas, mas que essas ilhas elas estavam embaixo com juntas. E aí ele desenhou que a parte de de essa essa parte de de back, né, de de cadastro de logista ou cadastro de parceiros seria unificada de CNPJ, contrato, acordo, taxa, valores e tal, ficaria uma coisa mais unificada, mas cada um teria a sua própria jornada, faria da forma que quisesse.

  
  

### **00:07:08**

  

**Andre Da Silva Cardoso:** Ou seja, o cara poderia ter ali a venda de autofim, mas ele também poderia ter motofim, ou o cara poderia ter o fazer o ter lá o que ele achasse que fosse interessante para ele, né? Mas que a gente tivesse um contrato só, não precisava ficar levantando muitos contratos. E a Ol ficou irritada, entre aspas, né, de que ela falando assim:"Ah, não, porque eu vou fazer uma reunião agora sobre Portal do Logista". Aí o Portal do Logista? Aí eu falei com o Eduardo:"Edu, você fez uma loja do Rams?" Não foi? É o portal de logista para auto equity, não é? Ele é. Falei:"Cara, você tem o link?" Aí ele tem o staging ou Prod? Eu falei:"Não, Prod não, me dá um link de staging." Aí ele me passou um link de stage, usuário de 100 e tal. Aí eu testei e falei assim:"Olha aqui, ela já tem no México". Eu falei:"Já tem no México". Aí ela chegou agora no final da reunião, ela mostrou, falou assim:"O México já tem?" Aí o Jomo assim já tem.

  
  

### **00:07:59**

  

**Andre Da Silva Cardoso:** Eu falei:"Cara, se quiser, Jota, eu te passo o usuário e senha, um usuário e senha de login de stage que a gente tem o teste, porque já tem a jornada, já tem o o viso, o estado de cada de cada LOA, né, que é feito, que é pedido, qual o passo que tá aí. Ele, cara, pelo amor de Deus, me passa isso. Aí eu passei, ele tá alucinado lá e vai dar uma investigada. Porque isso era uma coisa que a gente tava pensando que talvez a gente levasse de três a cinco semanas de desenvolvimento, mas como o México já tem, dependendo da forma que a gente queira fazer, se a gente quiser, vai analisar o produto do México, fala assim:"Cara, eu quero isso, isso, isso, mas isso aqui não." Talvez a gente coma muito do tempo de desenvolvimento, entendeu?

**Eduardo Maçan:** É dois pontos. aquilo que você falou de ter uma coisa na base e todas, basicamente estava descrevendo em Lay Man words uma plataforma e aí

**Andre Da Silva Cardoso:** É, é basicamente isso. Basicamente isso. É que era o J é mais De de o Jot é de quê?

**Eduardo Maçan:** Pia,

  
  

### **00:08:59**

  

**Andre Da Silva Cardoso:** Ele é de vendas, não de CX. Ou eu tô falando besteira?

**Eduardo Maçan:** eu acho que assisti

**Andre Da Silva Cardoso:** CX. Parcerias.

**Eduardo Maçan:** eu é é mais difícil é

**Andre Da Silva Cardoso:** Red de parcerias. CX.

**Eduardo Maçan:** custom experience mais para CNPJ

**Andre Da Silva Cardoso:** Uhum.

**Eduardo Maçan:** tá. Ah, interessante. O México tem um cadastro de logistas. Por que a gente teria isso?

**Andre Da Silva Cardoso:** Não é um cadastro de logistas.

**Eduardo Maçan:** Que que é esse portal?

**Andre Da Silva Cardoso:** Porque quando quando aqui, ó, deixa eu te mostrar, quando chega esse pedido, quando chega esse pedido, geralmente a gente cadastra especificamente a pessoa, entendeu?

**Eduardo Maçan:** Угу.

**Andre Da Silva Cardoso:** Mas tipo assim, aparece assim, bem-vindo a companhia, né? Tem o dashboard que diz quantos leades, quantos foram firmados, aprovados, ativos e tá tá tá o estado de cada um. Tem mais informação, mas é basicamente só o valor e quantas parcelas. Eh, tem aqui a quantidade de páginas, né? Tem a um a uma nova uma nova solicitação que é basicamente o form, o lead form, né?

  
  

### **00:10:06**

  

**Andre Da Silva Cardoso:** Tem o simulador que é para você fazer uma análise rápida, provavelmente para você conversar com o cliente na própria loja, né? Só que e e encerrar. Mas é o México é muito mais simples do que o Sítio C, por exemplo, né?

**Eduardo Maçan:** Ja.

**Andre Da Silva Cardoso:** O sítio si você tem as lojas do pacotão, você tem as lojas que não são do pacotão, então cada um tem uma taxa diferente. Então, cada cliente aqui eh tem uma parametrização diferente. E aí e pela quantidade de lojas não não funciona a gente criar na mão igual cria no México, né, cara? No México isso aqui é criado na mão.

**Eduardo Maçan:** Como assim?

**Andre Da Silva Cardoso:** É criado na mão entre aspas.

**Eduardo Maçan:** Que não

**Andre Da Silva Cardoso:** Não, o dashboard, não, a não a não o link. o o o a loja entre si,

**Eduardo Maçan:** o cadastro da loja.

**Andre Da Silva Cardoso:** o cadastro e o CNPJ, digamos assim, isso é criado individualmente, mas o não tem como a gente fazer isso, porque o carro estava até comentando que, se eu não me engano, a quantidade mínima de lojas que ele cadastraria seriam tipo 560. mesmo se ele me a não ser que ele me passasse um um SV gigante para eu

  
  

### **00:11:13**

  

**Eduardo Maçan:** de bet.

**Andre Da Silva Cardoso:** inserir, seria um trabalho absurdo,

**Eduardo Maçan:** Não,

**Andre Da Silva Cardoso:** entendeu?

**Eduardo Maçan:** mas aí o que eu tô vendo ali, o que é mais complicado de reaproveitar isso do México é que o México não usa a nossa plataforma. A gente tá, teria que pegar eh esses lead, status do lead, etc. Tudo da de low application.

**Andre Da Silva Cardoso:** Eu acho, é só mudar. Eu acho que é é basicamente fazer o depara do back end. Em vez de você vai chamar outro link de API, outro end point e vai fazer o a tradução do da das paradas de outra forma. Vai, vai ser eu, André desenvolvedor, acho que não seria tão difícil, mas é péssimo e o André como é L falar que para um desenvolvedor que é fácil de fazer. Então eu vou evitar de fazer isso assim.

**Henrique Luiz Sousa:** M.

**Andre Da Silva Cardoso:** Agora com Clou,

**Eduardo Maçan:** É porque aqui a eh falando

**Andre Da Silva Cardoso:** ô, o Clou faz isso com pé nas costas, eu diria.

**Eduardo Maçan:** nisso, eh como estamos com o projeto de reis

**Andre Da Silva Cardoso:** Eron não me respondeu. Vou perguntar de novo aqui a ele. Deixa eu perguntar aqui a ele.

  
  

### **00:12:14**

  

**Andre Da Silva Cardoso:** Na verdade, Eron e Thiago tinha que falar com os dois.

**Eduardo Maçan:** A gente tem um canalzinho nosso lá, né? Pode,

**Andre Da Silva Cardoso:** É verdade. Mas eu eu vou perguntar primeiro a ele, depois eu pergunto lá.

**Eduardo Maçan:** tá? Eu também não olhei depois do do do inerson, não, depois do offsite o offsite quebrou um pouquinho meu ritmo. Ainda não vou, não consegui voltar lá pro

**Andre Da Silva Cardoso:** É, e essa semana a gente tá com os BOPs, tempo que tá com BOP esquisito no home, que é do Dendrito. Eu te falei isso. Foi com você que eu falei,

**Eduardo Maçan:** não, mas no Zeduque, porque o acho que o Toca também tá chegando

**Andre Da Silva Cardoso:** cara. É, é. Assim, é quase uma, eu acho que é quase um comentário recorrente nessa reunião aqui da gente falar de um, que a gente teve um BOP num aplicativo que quase ninguém conhece, assim, geralmente não é que é pequeno, mas que quando ele falha trava tudo e fica todo mundo ferrado. Parece que o Dendrito é uma é um app pequeno de machine learning, né? Que que lá de de home e que tava tendo um problema que a gente tava retornando zero para aprovação para pra qualificação de leads de home para todo mundo.

  
  

### **00:13:29**

  

**Andre Da Silva Cardoso:** Tipo, o lead não era qualificado para nada. E aí o o Gus gastou um tempão estudando para tentar entender qual era a motivação para descobrir que era no aplicativo dos outros, né? Era esse dendrito. Aí o pessoal parece o pessoal da de data de data já descobriu onde é o problema e já tá aplicando a correção e deve aplicar hoje.

**Eduardo Maçan:** Dendrito, dendrito, dendrito. tem o nome do do trequinho do do da sinapse lá do do neurônio,

**Andre Da Silva Cardoso:** É,

**Eduardo Maçan:** né?

**Andre Da Silva Cardoso:** é a as que conectam uma uma neurônio no outro,

**Eduardo Maçan:** Que que que ele faz?

**Andre Da Silva Cardoso:** se eu não me engano. Eu acho que é isso, cara.

**Eduardo Maçan:** É, eu acho que também o que que ele faz no na nossa arquitetura mesmo esse

**Andre Da Silva Cardoso:** Eu não sei,

**Eduardo Maçan:** serviço?

**Andre Da Silva Cardoso:** eu não entendi. Eu acho que ele é uma, ele é um componente, pelo que eu entendi, ele é um componente de machine learning para fazer eh qualificação de leads.

**Eduardo Maçan:** Ah, deve ser alguma coisa de data engineer, então que que a gente que a gente bate lá só com os parâmetros e pega o

  
  

### **00:14:23**

  

**Andre Da Silva Cardoso:** Isso é de data engineering.

**Eduardo Maçan:** resultado de algum modelo. M.

**Andre Da Silva Cardoso:** É, e pelo que eu entendi, ele tava zer dando dava, tava dando zero pras pros leads e aí o lead acabava sendo recusado. Eu não sei se ele tava sendo recusado ou se ele tava sendo jogado para GRE Zone para ser analisado em mesa, mas de qualquer forma atrapalha o processo que já é muito demorado. Cara, o processo de home, o lead de home leva uma semana para terminar, entendeu? O processo inteiro do início ao fim. M.

**Eduardo Maçan:** Eh, uma semana para terminar um um empréstimo, se diz não.

**Andre Da Silva Cardoso:** para começar para analisar todo para analisar todo o pedido de

**Eduardo Maçan:** Pois é.

**Andre Da Silva Cardoso:** empréstimo.

**Eduardo Maçan:** É porque o pedido de empréstimo de imóveis geralmente demora bastante, né? Pelo menos lá no banco tradicional são 30,

**Andre Da Silva Cardoso:** É por isso.

**Eduardo Maçan:** 40 dias.

**Andre Da Silva Cardoso:** É, é. Não, então isso é o que eu tô entendendo do lead.

**Eduardo Maçan:** Aham.

**Andre Da Silva Cardoso:** Eu ainda acho que o lead ainda ele vai entrar ali num determinado momento que vai começar o processo de desembolso e etc.

  
  

### **00:15:27**

  

**Andre Da Silva Cardoso:** Então,

**Eduardo Maçan:** M.

**Andre Da Silva Cardoso:** mas é é ruim porque aí entra o problema que eu falei, que era o que eu queria até trazer aqui. A gente tem uma ADR eh de observabilidade, né? Eu acho que a gente devia só um segundo, só um segundo. Perdão. Desculpa, gente, que minha filha tá aqui no quarto rapidinho.

**Eduardo Maçan:** Não vai.

**Andre Da Silva Cardoso:** Mas o o que eu acho é o seguinte, a gente tem que voltar a marretar em todos os times. Eu tô falando dos eu vou falar com os meus, eu vou fazer uma reunião importante com isso, eu vou dar uma, eu vou martelar isso, porque a observabilidade tá muito ruim. muito ruim. E aí eu não tô falando só de É impressionante como a gente tem um 1 milhão de alarmes que a gente ignora, porque tem 1 milhão de alarmes e o que importa, que efetivamente afeta a gente, a gente não consegue descobrir. Eu queria, eu eu vou vou pensar aqui numa, eu falei até com a Ola, eu vou dar uma olhada nesse nessa ADR aqui de observabilidade, vou ver onde a gente tá falhando e vou dar uma conversada com os times pra gente melhorar a nossa observabilidade que tá tá muito ruim, cara.

  
  

### **00:16:44**

  

**Andre Da Silva Cardoso:** Tá muito ruim mesmo. Ruim que que eu quero dizer? Tá falha,

**Eduardo Maçan:** О.

**Andre Da Silva Cardoso:** tem muito buraco aberto e a gente só descobre quando causa um bope, sabe? Isso tá não tá legal. A Rebeca perguntando, mas como é que a gente não percebeu? Eu não tenho o que dizer para ela.

**Eduardo Maçan:** É o Bom, deixa eu fazer uma coisa para não esquecer aqui. Eh,

**Andre Da Silva Cardoso:** Uhum.

**Eduardo Maçan:** deixa eu achar o mensagem da Docign. Caramba, quanto lixo que eu tenho no meu inbox, cara. Faz sei um dia que ele aqui. Eu vou encaminhar para você, ô Henrique, para você dar uma olhadinha no que eles mandaram ali. Bom, a documentação da Docsign é toda aberta, eh, o portal de desenvolvedor deles lá. Eh, aí a gente dá uma olhadinha, vê o que que que eles têm de interessante lá. bota o close para ler também lá e dá um resumo do por onde começar

**Henrique Luiz Sousa:** Boa. Угуm.

**Eduardo Maçan:** e a gente faz umas perguntas o que que eles têm lá.

  
  

### **00:17:59**

  

**Eduardo Maçan:** de de funcionalidade que de repente atenderia nesse esse cenário de de home. E aí vou eu vou ver se se eu peço para eles uma eu pedi, na verdade, eu vou reforçar por e-mail ali que eu gostaria de ter uma ideia dos do

**Henrique Luiz Sousa:** Угу.

**Eduardo Maçan:** dos valores deles, desse escalonamento de valores deles para 100.000 assinaturas por mês, que é, sei lá, é um volume grande da Creditas aqui para se a gente obviamente não vai contratar 100.000 com eles, mas pelo menos a gente saber ali que se a gente tivesse escalonamento até eles falaram que são mais caros, né? E caramba, eh, cada assinatura da da cert sign ali em volume, o melhor que a gente chega, acho que era 85 centavos por assinatura.

**Henrique Luiz Sousa:** Uhum.

**Eduardo Maçan:** Se eles são mais caros, eles vão custar quanto? 1,50 para cada.

**Andre Da Silva Cardoso:** Ups.

**Henrique Luiz Sousa:** Vê o quanto,

**Eduardo Maçan:** É.

**Henrique Luiz Sousa:** né? Boa. Eh, a gente começou no time um estudo para eh adequar para adequar nossa aplicação, né, para receber um segundo fornecedor. Então, hoje ela tá muito amarrada com a ClickSign e aí a gente precisa fazer esses ajustes, essa adequação para permitir que a gente tenha esse segundo fornecedor no dentro do mecanismo ali de assinatura e que a gente que a gente possa também chavear entre eles,

  
  

### **00:19:23**

  

**Henrique Luiz Sousa:** né? Угу.

**Eduardo Maçan:** Eh, já faz um uma atualização desse estudo e apresenta aqui pra gente, para pra gente entender ali quais quais são seriam os custos e e também o quanto que a gente consegue abstrair isso, né? Porque o que eu tava vendo com a Click lá e com a da com a Docine, perdão, e para variar eles não são uma não querem ser uma empresa só de assinatura de contratos.

**Henrique Luiz Sousa:** Угуm.

**Eduardo Maçan:** Eles falaram:"Olha, isso era a gente de alguns anos atrás, agora a gente tem muito mais coisas, a gente quer realmente participar mais da jornada." E aí assim, a Click também, né? Click você consegue fazer eh um monte de coisa usar o Serasa através da click, né? Fazer eles da mesma maneira.

**Henrique Luiz Sousa:** Угу.

**Eduardo Maçan:** Eles estavam incluindo.

**Henrique Luiz Sousa:** Угу.

**Eduardo Maçan:** Uma coisa que me chamou atenção na Docsign é que eles eh tem esses níveis, né, de de auditabilidade diferentes de cada assinatura, né, tipo da assinatura de de imóveis tem que ter uma um certificado. Eles lá,

**Henrique Luiz Sousa:** Sim.

**Eduardo Maçan:** inclusive o processo de validação biométrica, etc., Eles fazem e incluem no nas evidências da assinatura.

  
  

### **00:20:45**

  

**Henrique Luiz Sousa:** Uhum.

**Eduardo Maçan:** Eh,

**Henrique Luiz Sousa:** Né?

**Eduardo Maçan:** eu não sei o quanto

**Henrique Luiz Sousa:** A Clicks tem um recurso semelhante, né? a gente consegue com a ClickSign, por exemplo, pegar a face da biometria que nós realizamos aqui no nosso processo, e anexar na na assinatura, né? Então,

**Eduardo Maçan:** Ah,

**Henrique Luiz Sousa:** quando a pessoa assina, você tem a evidência da face da biometria que ela realizou naquele momento, né?

**Eduardo Maçan:** mas durante a assinatura ou de uma de uma etapa anterior do nosso da nossa jornada?

**Henrique Luiz Sousa:** Hum. Eu entendi que eles tinham as duas possibilidades. Eles têm a possibilidade de anexar a face na biometria que você realizou e também tem a possibilidade de assinar com biometria.

**Eduardo Maçan:** Hum. Então vamos vamos dar uma levantada nessas features assim, porque eu acho que tem muita coisa que a gente poderia explorar no para ter uma experiência melhor pro nosso pro nosso cliente.

**Henrique Luiz Sousa:** Uhum.

**Eduardo Maçan:** E a gente tipo não tá olhando para isso, a gente tá olhando só para pro fluxo de assinatura.

**Henrique Luiz Sousa:** Boa.

**Eduardo Maçan:** E aí a a da Docusin também é bom a gente dar uma levantada nisso e a gente pensar assim:"Putz, como é que eu poderia melhorar o que a gente tem do ponto de vista do nosso cliente, olhando paraas funcionalidades que os fornecedores têm,

  
  

### **00:21:58**

  

**Henrique Luiz Sousa:** Mhm.

**Eduardo Maçan:** que a gente não olha uma que eu até tenho aqui, ó, posso compartilhar com vocês?

**Henrique Luiz Sousa:** Угу.

**Eduardo Maçan:** Deixa eu só ver se eu acho que o o Nati que que me mandou, porque a gente tava em outra discussão, eh, é a experiência que eles já têm de assinatura em pelo WhatsApp. Quer ver?

**Andre Da Silva Cardoso:** Assinatura pelo WhatsApp é legal.

**Eduardo Maçan:** Ele provavelmente vai ter que dar um um loop aqui de novo para assinar o documento. El tá rolando, mas não tá rolando.

**Henrique Luiz Sousa:** Угуm.

**Eduardo Maçan:** Pera aí. É, pronto. A assinatura aí a validação é CPF e

**Andre Da Silva Cardoso:** Ah. M.

**Eduardo Maçan:** e data de nascimento, eu acho.

**Andre Da Silva Cardoso:** Aproveitando para trazer uma curiosidade, Natio, é um apelido barra diminutivo de Inácio. Eu não sabia disso.

**Eduardo Maçan:** É, é, eu descobri no México,

**Henrique Luiz Sousa:** Não sabia também não.

**Eduardo Maçan:** porque inclusive é uma comida, né?

**Andre Da Silva Cardoso:** Sim,

**Henrique Luiz Sousa:** É.

**Andre Da Silva Cardoso:** eu só conhecia a comida.

**Eduardo Maçan:** É comida.

  
  

### **00:23:43**

  

**Eduardo Maçan:** Pois é.

**Henrique Luiz Sousa:** Угу.

**Eduardo Maçan:** Então aqui, tipo, tá vendo que a experiência de assinatura foi dentro do do da janela do WhatsApp usando as interfaces da meta. É, eles embutiram a Isso é uma coisa que a gente poderia bem fazer o nosso próprio se

**Henrique Luiz Sousa:** Так.

**Eduardo Maçan:** a gente integrasse diretamente com a meta.

**Henrique Luiz Sousa:** Uhum.

**Eduardo Maçan:** Mas eu acho que eles têm a a preferência deles é por fazer isso através de de integradores.

**Henrique Luiz Sousa:** Uhum. Eh, eu lembro que quando a gente conversou com a Click, a Iana comentou desse fluxo e ela falou que nos próximos releases deles eles iriam permitir que fizesse a assinatura dentro da comunicação que a gente já estabeleceu com o cliente, que aí acaba sendo um atrito, né, que a gente cria um canal com o cliente ali de Creditas, começa a comunicação com ele e aí de repente ele recebe de um de um outro uma outra mensagem ali fora daquela conversa para fazer a assinatura, né?

**Eduardo Maçan:** Sim.

**Henrique Luiz Sousa:** E se se tiver a possibilidade da gente trazer isso paraa conversa principal, aí tem muito valor, né, na na experiência do cliente.

**Eduardo Maçan:** Então, mas isso não é aquele negócio que a gente já tinha e liga ficou meio com o pé atrás e falou:"Não, tem que ter, tem que jogar um token, tem que fazer tirar da da experiência." São coisas diferentes.

  
  

### **00:25:06**

  

**Henrique Luiz Sousa:** Não, o que o é é diferente. O que liga o tá com o pé atrás é que hoje a gente entregou o componente de assinatura em tela, né? Só que aí como que funciona, né? Eh, quando a gente quando o cliente chega nessa fase de contrato, ele faz ali a visualização do contrato e quando ele clica em assinar, ele recebe um token via SMS. E ele tem que ir no SMS, pegar esse token, voltar na tela ali da jornada, preencher esse token.

**Eduardo Maçan:** M.

**Henrique Luiz Sousa:** E é esse tokenzinho que a gente tá tentando tirar, né, que é o que faz a pessoa sair da experiência, aí pro pro SMS, pegar token e voltar. E a gente tá eh levou a sugestão de permitir que o usuário que tá autenticado, já passou por biometria, por documentoscopia, permitir que ele possa eh fazer a assinatura ali, por exemplo, ou ele eh assinando em tela através do touch ou com as com o as iniciais do nome dele ou preenchendo ali o nome, né? Ele já preenche CPF, se eu não me preenche o CPF. e aí eh fazendo esse ajuste para que ele não tenha que sair pro pro

**Eduardo Maçan:** Eu

**Henrique Luiz Sousa:** SMS.

  
  

### **00:26:23**

  

**Henrique Luiz Sousa:** E aí esse é o ponto que eles estão trazendo ali que pode gerar problemas na contestação dessa assinatura depois problemas jurídicos.

**Eduardo Maçan:** tava tentando mostrar aqui para vocês, mas não sei qual das duas. Acho que será que é essa daqui? Deixa eu ver. Tem uma inclusive aqui que é que ele demonstrou usando biometria. Pera aí. Será que essa outra aqui eu fiquei passando a mesmo o tempo todo? Vamos ver. Eu tinha visto um que era doção. Absolutamente iguais esses dois vídeos. Ah, não, esse aqui é diferente, sim. Isso aqui é tipo dentro do WhatsApp o processo de assinatura e

**Andre Da Silva Cardoso:** Biometri

**Eduardo Maçan:** e captura de selfie, biometria. Eu tava pensando muito que, cara, isso daqui a gente, qual que seria a nossa participação nisso? Se a AI Factory eh, por exemplo, no num agente conversacional quiser incluir a assinatura do do contrato. Imagina a experiência da assinatura do contrato é uma coisa que a gente tá pensando só em tela agora, mas a gente tá apostando muito pra nossa nova arquitetura em WhatsApp.

**Henrique Luiz Sousa:** Mhm.

**Eduardo Maçan:** Então, como é que seria pra gente integrar e disponibilizar isso para por outros canais que um agente pudesse chamar uma ferramenta, sabe?

  
  

### **00:28:14**

  

**Eduardo Maçan:** Eh,

**Henrique Luiz Sousa:** Sim. É,

**Eduardo Maçan:** a gente teria que fazer a integração direta com a click sign paralelo ao time de contra isso aqui de trust.

**Henrique Luiz Sousa:** né? Não, eu eu acho que nesse cenário utilizaria a nossa própria integração, né? Talvez nós precisa precisamos só adicionar esse novo canal, essa nova forma com a ClickSign, mas poderia ser através de de contracts mesmo, né? Que aqui nesse fluxo você faz a solicitação para click sign de assinatura. Eh, você define o canal ali WhatsApp para eles e eles mandam pro para pro cliente no WhatsApp. Eh, e aí o que me o o recurso que eu que eu comentei ali de que permitiria que a assinatura

**Eduardo Maçan:** Eu

**Henrique Luiz Sousa:** ocorresse na nossa na nossa própria comunicação ali com o cliente, né, que talvez possa ter algum detalhe ali para incluir o componente, alguma coisa, né? Mas ainda eh precisamos dar uma olhada se a ClickSign já fez o release disso e se a gente já pode considerar, mas traria um bom ganho.

**Eduardo Maçan:** entendi que sim.

**Henrique Luiz Sousa:** Hum.

**Eduardo Maçan:** Eu entendi que eles já fizeram e acho seria legal a você pegar e dar uma investigada eh em como a gente poderia incorporar isso,

  
  

### **00:29:25**

  

**Henrique Luiz Sousa:** Boa.

**Eduardo Maçan:** o canal de WhatsApp eh na nossa no nosso modelo de assinatura.

**Henrique Luiz Sousa:** Uhum.

**Eduardo Maçan:** O pessoal da também disse que poderia fazer alguma coisa nessa linha.

**Henrique Luiz Sousa:** Угу.

**Eduardo Maçan:** Então assim, é um trabalho duplo, né? Ao mesmo tempo, a gente tá vendo eh se como é que a gente faz para colocar outros fornecedores e de usar mais do que a Click tem para oferecer.

**Henrique Luiz Sousa:** Угу.

**Eduardo Maçan:** Idealmente, se a gente tiver mais de um fornecedor com essa mesma possibilidade de experiência, né? Eh, a gente não fica dependente, ah, click caiu. Ah, a gente não consegue mais fazer assinatura por WhatsApp porque a gente só tem transbordo para um outro fornecedor de tela e e app,

**Henrique Luiz Sousa:** Uhum.

**Eduardo Maçan:** né? Então assim, acho que tem duas coisas aqui pra gente dar uma olhada na nossa arquitetura ali. Se você puder puxar um o time ali pra gente ter o entendimento,

**Henrique Luiz Sousa:** Sim. Sim.

**Eduardo Maçan:** não precisa fazer um spike uma se o pessoal falar,

**Henrique Luiz Sousa:** Uhum.

**Eduardo Maçan:** não, dá pra gente fazer uma poquzinha rápida para só para ver qual é em staging aqui ou algum outro ambiente

  
  

### **00:30:30**

  

**Henrique Luiz Sousa:** Uhum.

**Eduardo Maçan:** de ou na minha própria máquina do desenvolvedor, seria legal.

**Henrique Luiz Sousa:** Sim.

**Eduardo Maçan:** Mas não precisa colocar isso para tirar a atenção do que o time tá tá fazendo, não. É importante a gente dizer assim,

**Henrique Luiz Sousa:** Boa.

**Eduardo Maçan:** a gente quando essa pra gente oferecer essa possibilidade pra empresa

**Henrique Luiz Sousa:** Uhum.

**Eduardo Maçan:** e quando essa alguém eventualmente levantar essa possibilidade,

**Henrique Luiz Sousa:** Hum.

**Eduardo Maçan:** a gente falar:"Opa, a gente tá aqui na boca do gol, só precisa de um usase para implementar", entendeu?

**Henrique Luiz Sousa:** Legal. Uhum.

**Eduardo Maçan:** Acho que isso é uma coisa muito bacana estrategicamente pra gente pensar em termos de experiência do nosso cliente. E a o Sérgio pediu pra gente pensar a assinatura de contratos do futuro, né, a experiência de assinatura.

**Henrique Luiz Sousa:** Uhum.

**Eduardo Maçan:** Então, então é uma coisa que eu gostaria da gente ter bem na ponta da nossa língua.

**Henrique Luiz Sousa:** Hum. Legal. Boa. Vou puxar essa análise também.

**Eduardo Maçan:** E já que eu tô compartilhando o meu eh a minha tela aqui do meu slack, deixa eu mostrar para vocês a coisa que eu fiquei mais satisfeito hoje.

  
  

### **00:31:32**

  

**Eduardo Maçan:** Cadê a Fran? Fran, Fran, Fran, Fran, Fran, Fran.

**Henrique Luiz Sousa:** Acho que passou ali

**Eduardo Maçan:** É a sua, eu tô, eu sou, tô tô muito aqui, Franco.

**Henrique Luiz Sousa:** aí.

**Eduardo Maçan:** Ah, tinha um negócio aqui da da Cox Automotive do Brasil. Eu não sabia o que que era porque aí ah, foi uma poque no ano passado, não sei o quê. Dá para abrir um uma requisição de compra para para resolver isso aqui, porque a gente tá sem saldo, precisa cadastrar o saldo pra gente poder fazer o pagamento. Falei:"Cara, nunca chegou nenhuma nota da Cox para mim. Eu imaginei que fosse alguma coisa da do da KBB, do Molicar, né, essas coisas assim de que tivesse integrado autos, mas não tinha certeza". Aí eu levantei assim o o que consegui aqui com a minha memória do do meu secondinho ali do do Obsidian, etc. E o Clou também buscou o histórico de e-mail, buscou ali o histórico de levantou. Beleza, é isso mesmo. A gente usa lá em autos. Cara, meu a minha satisfação foi usar o Cloud para abrir essa requisição de compra e eu ficar assistindo ele clicando na na nas coisas assim.

  
  

### **00:32:47**

  

**Eduardo Maçan:** Tem uma coisa que eu odeio são interfaces administrativas de sistemas corporativos que são e vocês sabem, né? Quem compra o sistema não é quem usa. Então assim, eles não, eles têm zero incentivo.

**Andre Da Silva Cardoso:** Oracle RP.

**Eduardo Maçan:** Nossa,

**Andre Da Silva Cardoso:** Nossa Senhora.

**Eduardo Maçan:** o Oracle é horrível. Eles têm zero incentivo para para fazer uma coisa eh assim usável por um mero mortal. Se o Oracle é contabilidade, ele vai usar toda a linguagem contábil, todo negócio lá. Enfim, eh, eu pedi pro Clud fazer e ainda gerei uma skill depois, né? falar, com base nessa experiência que a gente fez aqui, cri uma skill para criar eh para criar a solicitação de compra e e aí no final ele ainda perguntou se eu queria informar a Franciele da, né, que eu tinha concluído não sei o quê. Falei assim, por favor, tá vendo aqui o envio foi feito usando cloud. Aí ele deu o resuminho para ela aqui, tá t, ele preencheu o a a descrição, que é um negócio chato para caramba. Ele já preencheu falando, ó, isso daqui é uma renovação por conta disso, disso, disso, já é um contrato recorrente.

  
  

### **00:34:00**

  

**Eduardo Maçan:** O o budget aqui anual a gente estimou pelo valor das últimas notas uma eh uma média de correção de 5% anual, já incluindo aqui o valor do budget eh sugerido é esse. Tá tão mandou. Cara, que satisfação assistir aquele negó, ele fazendo isso enquanto eu tava prestando atenção numa reunião com o Sérgio ali agora a pouco. Meu, eh, é para isso que eu quero inteligência artificial,

**Leandro Varella Tocachelis:** É isso.

**Eduardo Maçan:** não é para fazer arte.

**Andre Da Silva Cardoso:** Sì.

**Leandro Varella Tocachelis:** É esse negócio do supply realmente é chatinho de ficar abrindo ali. Olha isso. Ô Bão, mas é é um conector que tem ou como é que foi que tu Ah,

**Eduardo Maçan:** O conector no navegador,

**Leandro Varella Tocachelis:** no navegador.

**Eduardo Maçan:** ele foi navegou e foi clicando e fazendo as coisas.

**Leandro Varella Tocachelis:** Olha aí, rapaz. Ah, interessante. Gente,

**Henrique Luiz Sousa:** É o Cláudio de Chrome.

**Eduardo Maçan:** Inclusive, isso inclusive agora ele tem ele nos últimos versões do Cloud, sei lá, umas duas semanas pelo menos, eh ele embutiu o browser em Nap.

  
  

### **00:35:03**

  

**Eduardo Maçan:** Então ele tem a própria sessão dele, os próprios cooks ali, assim como um INAP browser numa aplicação do Android, sabe? Então ele abre a janelinha do browser do lado da janela de conversa e você fica vendo ele indo clicando, fazendo as coisas. E aí eu fui só e tem, eu achei engraçado que tinha um campo lá que era Mas ele

**Leandro Varella Tocachelis:** Dá para fazer ele para fazer para ele para ficar votando no Big Brother.

**Eduardo Maçan:** é lento, cara. Às vezes assim, tipo, eh, ele faz, tira um screenshot,

**Leandro Varella Tocachelis:** Ja.

**Eduardo Maçan:** vê se acertou. Eu eu achei interessante que eu que eu não concordei com uma coisa que ele preencheu lá que tava ele tinha lá motivo, não sei o quê, ele botou não se aplica e aí eu col eu vi que tinha um lá que era renovação. Eu eu tirei o não se aplica e coloquei renovação. Ele foi lá, adicionou de novo o não se aplica e tirou meu renovação. e depois ainda se justificou dizendo que como era um contrato em andamento, não era uma renova inovação de contrato. Eu falou:"Ah, tá bom, tá bom, vou aceitar essa essa interpretação." Muito bom,

  
  

### **00:36:08**

  

**Eduardo Maçan:** recomendo a vocês. E a E aí a ele já cadastrou no meu no Obsidian

**Andre Da Silva Cardoso:** Sent.

**Eduardo Maçan:** aqui. Ah, eh, deixa eu mostrar para vocês aqui. Essa daqui, essa daqui foi a a telinha que foi lá no postzinho que eu fiz no LinkedIn, mas aí tem aqui, quer ver? Eh, tecnologia. Aí o meu inventário aqui de fornecedores Bird aqui agora tem todo aqui o Cox Automative fornecedores de base de dados avaliação, precificação, serviço base de dados molar de score, não sei o que não sei o quê, cobrança mensal a fonte das pessoas com quem as trads, é o histórico financeiro das notas que eu ela tinha me mandado lá para eu não sabia que nota era essa, que valor era esse, que contrato era esse. Ela me mandou, ele já incorporou aqui a a projeção que ele fez nessa sessão que eu tava enquanto tava na reunião, eu tava falando para ele:"Ah, tá, vê aí para mim, me mostra o gráfico das últimas eh dos últimos pagamentos de acordo com que ela mandou e tal, tal t tal". Aí depois da Form STEC, que foi outra que eu não sabia que a gente tinha descobrir também.

  
  

### **00:37:30**

  

**Eduardo Maçan:** Então, a Ital eh inclusive a gente eh aqui, ó, contrato em encerramento, decisão tomada, risco avaliado, já tá encerrado. Ele não anotou aqui ainda, mas esse aqui também já tivemos o assim, cara, eu tô assim mega feliz com o meu wikzinho aqui de memória e com as interações que o que o Cloud tem com esse negócio e com essas ferramentas. Então assim, eh, eu só reviso, o Cloud vai lá, pega dessa memória, eh, compartilhada aqui, que que eu tenho entre as sessões todas, esse wickzinho local, na hora de fazer uma coisa chata, como preencher a descrição do negócio lá, ele pega daqui, eh, na hora que ele descobre alguma coisa sobre um detalhe de um fornecedor, eu peço para ele anotar aqui, para eu não perder aquilo da eh no para aquela informação importante. E aí vai, tá aqui todas as minhas tarefas, processos, tecnologias, eh, pessoas, vocês viram ali, mas eu não abri ninguém. Em pessoas, o que geralmente acontece, eu pedi para ele pegar, ir anotando as pessoas que pegaram action items de reunião. Então, sei lá, o Renan ficou de levantar tal coisa. Naquela reunião, então ele link uma eh o Renan como tendo tido um action item.

  
  

### **00:38:53**

  

**Eduardo Maçan:** E aí na página do Renan, esses action items, eu tô pedindo para ele eh para ele organizando. Então, se eu vou lá na página do Renan, sei lá, o Action item que ele pegou de ele ficou de fazer tal coisa em tal reunião, ele ficou de fazer tal outra coisa. Então não é que eu tenha ali um uma ficha corrida das pessoas no meu obsídian, não é? É mais nesse sentido. Eu até tenho,

**Renan Santos:** Tô precisando dessa página para mim também.

**Eduardo Maçan:** eu é,

**Renan Santos:** uma página renaminha aqui também para vocês ter que fazer algo parecido.

**Eduardo Maçan:** eu te eu te mando o eu até tenho assim uma certa ficha corrida das pessoas assim, né, que ele acaba anotando alguma coisa lá. Mas do tipo, além desse negócio dos action items que ficaram, né, papel. Eh, porque às vezes e eu falo:"Putz, essa pessoa igual a gente tava falando, né, agora a pouco do do J, o J ele responde para quem? Ele é de qual?" E, pô, você pode ir lá no comp agora e ver o organograma que acho que da agora finalmente deve est organizado, mas às vezes só de bater o olho ali num arquivo que já tá no seu computador, você já tem essa essa informação detalhada, né?

  
  

### **00:39:57**

  

**Eduardo Maçan:** Então, eu às vezes até só de, já tô com a janela do Cloud aberta, de perguntar para ele, ele já pega dali. Então, eh, é uma ficha corrida, mas muito mais no sentido de informações sobre aquela pessoa que ele consolidou de diferentes reuniões e diferentes conversas ali do Sle e colocou

**Renan Santos:** É, não, eu eu quis dizer nem essa página específica, mas ter tipo algum fluxo meu que faça algo parecido, porque tem muito tudozinho que sai de reunião e você sai com essa atitude de uma reunião que tá acabando já no horário de uma outra, você já tem que ir paraa outra, cara, você não vai ter tempo de anotar, de ficar pensando que ficou eh talvez uma automação desse tipo ajude, ajude nisso também, cara. O único problema é que esse esses notas de reunião ele dá uma prisada às vezes no que ele entende que é do tá com um monte de coisa lá que putz às vezes nem era algo firmado assim mesmo, mas enfim era é filtro que depende do mano dele,

**Eduardo Maçan:** É, mas aí, mas aí é a sua memória humana ajudando a porque igual eu falei para vocês,

**Renan Santos:** complemento,

**Eduardo Maçan:** um dia numa reunião numa reunião de seguros,

**Renan Santos:** né?

**Eduardo Maçan:** ele falou, ele resumiu a reunião dizendo que era expansão internacional de seguros.

  
  

### **00:41:09**

  

**Eduardo Maçan:** É, né? Tipo, fala:"Não, não é, né?" É, daí você vai ver, se vê que a transcrição do Google traduziu Latan, que era um parceiro para Japan e aí achou que era o Japão. Mas enfim, e eu acho que assim no Hum

**Renan Santos:** Não vai não vai resolver o problema para você, mas vai te ajudar com essa lembrete, com essa listagem,

**Eduardo Maçan:** vai até deixa eu ver o que que ele anotou aqui.

**Renan Santos:** tá tudo.

**Eduardo Maçan:** Eh, Renan Santos, cadê? Ah, tá bom.

**Andre Da Silva Cardoso:** Isso é porque vocês não tentam,

**Eduardo Maçan:** Depois a gente fala em ano ano.

**Renan Santos:** Tá, tá grande a lista.

**Andre Da Silva Cardoso:** vocês não tentam pegar reunião de do México e tentar entender o contexto em outra língua, porque ele traduziu errado algumas coisas. Então, parecem umas siglas. Eu falei assim, eu não tenho a menor ideia da qual sigla que ele tá falando, porque ele ele traduziu o que ele achou que foi dito em espanhol. E não, não é isso. Falou, cara, é uma desgraça. Mas assim, é melhor do que nada.

  
  

### **00:42:06**

  

**Andre Da Silva Cardoso:** Quando você não consegue participar, pelo menos você consegue ter um bastante coisa.

**Eduardo Maçan:** Ó, o que eu tenho aqui de que ele anotou automático. Óbvio que esse tipo de coisa não é necessariamente, né, tipo, não é minha minha fonte de verdade, mas vê se faz sentido. Tem alguma coisa a ver com instrumentação mixpion, adicionar tags de monitoramento nas telas de produto. Você teve isso em algum momento de alguma reunião?

**Renan Santos:** Pô, é possível que a gente tenha falado sobre mixpion, mas que ficou uma tarefa para fazer alguma coisa assim para mim não me lembro.

**Eduardo Maçan:** Repetition type. Dados de reestruturação. Especificar tipos de repetição para novas superfícies de negócio. Desenvolver abordagem de processamento de dados de reestruturação separada da LAP.

**Renan Santos:** Esse sim. Eh, mas pelo contexto, se ele conseguir linkar com qual foi a reunião, conte da reunião, acho que ajuda, porque eh porque é uma questão de timing,

**Henrique Luiz Sousa:** Yes.

**Renan Santos:** esse é mais antigo.

**Eduardo Maçan:** É.

**Renan Santos:** Eu já falei desse assunto em outros assuntos e se abriu, mas é aquela questão das tags que a gente tava discutindo para ter tag para marcar repetição na LAPN.

  
  

### **00:43:13**

  

**Renan Santos:** E teve um problema que a gente resolveu de filtrar a repetição, mas isso faz isso faz mais sentido.

**Eduardo Maçan:** Então, eh, é porque assim, eu também preciso refinar isso. O que que eu, que que eu fiz aqui, né? Eu peguei as, as transcrições de reunião desde o início do ano, fala, vamos ver o que acontece com o volume,

**Renan Santos:** Sim,

**Eduardo Maçan:** né? E e assim eu se eu tivesse uma coisa um pouquinho mais refinada de classificação do tipo todo dia pegue link

**Renan Santos:** tem que ser diário do máximo semanal, né?

**Eduardo Maçan:** e link a pessoa no assunto e depois link de volta o assunto na pessoa, tipo na para você recuperar qual reunião que foi e tal. Óbvio que eu não fiz, então ainda tem muito ruído

**Renan Santos:** Mas é que o é o teu é mais complexo porque você tá colocando para outras pessoas, né? Mas pegando um individual, tipo eu ter um para mim só com os meus assuntos facilita. E aí é o que você falou, se se eu faço um review diário, um review semanal, alguma coisa, só para eu mesmo atualizar, eu não perco muito time, né?

**Eduardo Maçan:** experimentem isso, cara. Experimentem pegar e falar assim:"Eu vou trabalhar usando o cloud como minha interface com o trabalho".

  
  

### **00:44:18**

  

**Renan Santos:** Mas você tá fazendo com Obsidian ou dentro do próprio cloud,

**Eduardo Maçan:** E

**Renan Santos:** naqueles projetos lá? Ele cria um MD num projeto cloud ou é dentro do que o Obsidian considera? Aquele que estava mostrando ali?

**Eduardo Maçan:** eu vou eu vou eu vou fazer uma eu vou botar um um artiguinho lá no no LinkedIn. Depois eu vou colocar o a sei lá, a receitinha do bolo que eu que eu apliquei aqui. Mas você pega, tá? Esse daqui, inclusive,

**Andre Da Silva Cardoso:** Sabe o que eu sinto falta às vezes completamente aleatório? Eu o Teams, o Teams, a Microsoft, eu estou elogiando uma coisa da Microsoft, não tô falando o que tem que fazer. Eh, a Microsoft tinha um app uma parte, um dos aplicativos que ela tinha que Eu não me lembro qual era o nome que você tinha, uma espécie de de todo,

**Eduardo Maçan:** Clip

**Andre Da Silva Cardoso:** você montava algumas coisas suas mesmo que você tinha uma espécie de microgira seu, sabe, pessoal. Se a gente conseguisse ter esse tipo, o ideal seria que a gente conseguisse ter um tipo de coisa assim que a gente conseguisse lidar com o cloud. Então, o Clou pegava, não tô falando que não dá para fazer, não, tô só pensando nisso aqui agora.

  
  

### **00:45:24**

  

**Andre Da Silva Cardoso:** A gente podia é pegar o cloud,

**Eduardo Maçan:** ele faz.

**Andre Da Silva Cardoso:** fazer essa mastigação e botar num lugar que a gente consiga acompanhar e ficar ticando. Eu faço isso pessoalmente, mas

**Eduardo Maçan:** Ah, eu eu tentei, mas para mim a melhor interface para eu conseguir me eh criar esse hábito é o texto conversar com o Cláudio para fazer isso. Se eu tiver que ir num cambanzinho, eu esqueço de ir no cambanzinho, sabe? Então,

**Andre Da Silva Cardoso:** entendi.

**Eduardo Maçan:** por isso que eu tô dizendo que eu tô tentando fazer e eu sugiro que vocês experimentem, que é interessante esse experimento de você usar o cloud como interface,

**Andre Da Silva Cardoso:** Com certeza. Com certeza.

**Eduardo Maçan:** usar todos os conectores. E aí, por exemplo, a minha limpeza do inbox, que eu falei que meu inbox tá um lixo agora, eu já botei nele também,

**Andre Da Silva Cardoso:** Uhum.

**Eduardo Maçan:** então eu peço para ele, ele ele me lista quais são os documentos que os e-mails que são code calls, de fornecedor, propaganda, newsletter que eu nunca assinei, começo a vir. Eh, e ele vai arquivando, vai tirando o inbox para mim.

  
  

### **00:46:18**

  

**Eduardo Maçan:** Primeiro ele me mostra o que ele vai e eu falo:"Tira daí". A hora que depois eu olho pro meu inbox, ele tá limpo, sabe? Mas eu tô tentando evitar até ir muito pro e-mail e fazer dentro do cloud. E esse negócio que eu fiz aqui de pegar até do começo do ano até agora, ele fez meio marrom meno, né? Como vocês viram, tem algum valor ali, mas é muito ruído. Acho que o o a abordagem legal seria começar limpo e acrescentando com alguns skills mais e e mais refinados antes. É, ó, esse daqui foi a minha, essa aqui foi a minha sessão lá para, tá vendo? Para ele preencher para mim. Esse aqui é o browser ainda aberto, embutido na própria experiência que ele foi clicando. E aí eu eu falei:"Ób também se envi resumo paraa Franciele". Aí ó, usou a integração do Slack, enviou para ela aquela mensagem que vocês vocês viram ali. E ali o que que eu faço, né? Ah, deixa eu ver aqui no clouds.

**Renan Santos:** Ó, uma dúvida rápida aí antes de você mostrar o browser. Aí você teve que logar nessa aplicação que você tá, né?

  
  

### **00:47:20**

  

**Eduardo Maçan:** Foi

**Renan Santos:** E uma vez que você loga o cloud mantém tua sessão logada para outros chats ou é por chat que relogar?

**Eduardo Maçan:** ele, ele mantém porque é um é uma sessão do browser que ele abriu. Então, ele tem os cooks dele, dessa sessão nesse browser do INEP browser dele em um arquivo

**Renan Santos:** Ah, boa.

**Eduardo Maçan:** separado.

**Renan Santos:** É porque eu pensei uma

**Eduardo Maçan:** Eu loguei no Google e aí todos os sistemas que t single signon da Acreditas no Google, ele clica e segue.

**Renan Santos:** ele já faz suas impor porque eu pensei nisso porque eu queria eu tava pensando numa automação que eu ia depender de clique porque ele não consegue fazer de MCP pelo browser, só que Yeah. área logada. Aí eu pensei, p\*\*\*\*, mas daí eu tenho que, como é que eu faço para logar, né? Se ele vai manter, eu não consegui testar. Aí era só era mais essa dúvida, né?

**Eduardo Maçan:** É, eu também, eu também tenho que sair, mas só para mostrar aqui, ó. Ah, aqui esse aqui é a configuração geral, né? Aqui, tá vendo, ó?

**Renan Santos:** Вот.

**Eduardo Maçan:** Instruções para o cloud.

  
  

### **00:48:17**

  

**Eduardo Maçan:** Isso aqui vale para tudo no cloud. Ele e é o master prompt dele. Então, ó, sempre consulte o MCP do obsidian para contexto e sempre que o novo aprendizado ou pedido de nota que quando eu pedir explicitamente, né, acontecer, organize-o de acordo com a estrutura do obsídian. Então ele ele eh com isso daqui, esse negócio de projetos, as diferentes sessões, meio que passa a compartilhar contexto,

**Renan Santos:** Entendi.

**Eduardo Maçan:** porque senão o que você faz num projeto, numa sessão, fica perdido ali.

**Renan Santos:** É, e é manual, você tem que ficar escolhendo o projeto certo onde você salvou antes para seguir, tipo, ele não se linca, né? Depende de você o projeto.

**Eduardo Maçan:** Então, como eu falei para ele sempre consultar essa memória externa e criei a o Obsidian ali, o Volt e e a parte mais complicada foi entender como é que você editava o cloud. Lá, o config. Cloud para colocar o a chamada MCP e a autenticação que o que o obsidian precisava lá, o Better Talking, aquelas coisas. Uma vez, uma vez configurado isso e você deixando a aplicação do Obsidian sempre rodando porque é local na máquina, né?

**Renan Santos:** Eh É isso que eu perguntar.

  
  

### **00:49:27**

  

**Renan Santos:** Ele pede autenticação porque por quê? Porque você joga pra nuvem ou mesmo para quando é local, ele precisa de autenticação?

**Eduardo Maçan:** o plugin de MCP do do Obsidian,

**Renan Santos:** Ah, entendi.

**Eduardo Maçan:** ele

**Renan Santos:** Você não pega pelo pelas pastas. Você tem o, você usa o MCP do Obsidio mesmo para ele encontrar no teu computador.

**Eduardo Maçan:** o que é muito melhor porque ele usa o Obsidian, ele faz busca, ele não precisa ir ler um monte de arquivos no entendeu?

**Renan Santos:** Entendi. Boa.

**Henrique Luiz Sousa:** M.

**Eduardo Maçan:** Então ele,

**Renan Santos:** Faz sentido.

**Eduardo Maçan:** então ele eh ele tem tools ali do tipo buscar notas, listar notas de uma pasta, então ele vai muito mais direto na informação. Talvez tenha demore um pouquinho mais, eu acho, porque ele tem que dar mais iteradas do que se ele tivesse lido alguma coisa.

**Renan Santos:** Вот.

**Eduardo Maçan:** Mas, cara, experimentem isso. Tá, é, é essa parte chata do trabalho de ter que mexer em sistemas corporativos. Eh, putz, o que que é que fazia mesmo esse form stack aqui que eu nunca vi e vou te buscar no no slack? Pô, ele faz isso bem enquanto você tá olhando para outras coisas e e grava essa informação num organizado para você ou melhor organizado do que você teria saco de fazer.

  
  

### **00:50:42**

  

**Renan Santos:** Sim.

**Eduardo Maçan:** Então assim, 100% incentivado aqui para vocês fazerem isso também, experimentarem.

**Renan Santos:** E teoricamente tarefa você poderia fazer com obsidian também, né? Você pode ter um projetinho, não sei como é que eu chamo no termo do obsídian ali, mas uma pastinha tarefas e o cloud poderia criar um HTML com base nessas tarefas. fazer sincronizar, alguma coisa do tipo,

**Eduardo Maçan:** Sim. E no meu no na minha página pessoal de tarefas,

**Renan Santos:** tá?

**Eduardo Maçan:** eles ele tem ali um to meio que um ele tem uma lista

**Henrique Luiz Sousa:** Ja.

**Eduardo Maçan:** de tarefas com os ticks, né? E uma vez que você que ele marca,

**Renan Santos:** Uhum.

**Eduardo Maçan:** ele vai jogando num histórico. Então não tem assim um cambanzinho de to do don progress, backlogem, nada desse tipo, mas não seria difícil de fazer. Eu acho que o próprio Obsidian tem eh tabelas,

**Henrique Luiz Sousa:** Так.

**Eduardo Maçan:** tem algumas coisas assim.

**Renan Santos:** Entendi.

**Eduardo Maçan:** É um próxima, uma próxima coisa que eu quero que eu quero fazer eventualmente poderia até usar o Trelo para isso. Eh, e o Trelo é da é da Atlácia também.

  
  

### **00:51:42**

  

**Renan Santos:** Eh,

**Eduardo Maçan:** Então,

**Renan Santos:** eu eu tentei pegar outras ferramentas, mas o problema é sincronizar a informação. Por isso que eu acho que é o que você faz no obsídio é melhor,

**Eduardo Maçan:** Ja.

**Renan Santos:** porque se eu vou pro Trar um slack já é ruim lá. Então ele tem que clicar, ele vai abrir no navegador, vai pro slack, não fica com texto tão fácil. E e eu tenho que ficar copiando o texto para jogar pro telos mesmo que se caia vai ficar enchendo de formação lá, enchendo de link, começa a espalhar muito. Eu tentei com planilha, planilha ruim, tentei fazer com slack,

**Andre Da Silva Cardoso:** e

**Renan Santos:** no próprio slack, criar canvas do slack para listar as coisas lá fica ruim também. Eh, eu queria pegar uma coisa mais computador ali, mais fora desses.

**Andre Da Silva Cardoso:** streamlined.

**Renan Santos:** É,

**Andre Da Silva Cardoso:** E tem uma parada também,

**Renan Santos:** exato.

**Andre Da Silva Cardoso:** quanto mais MCP você tiver atuar atuando, mais token você gasta, mesmo sem saber.

**Renan Santos:** Isso

**Andre Da Silva Cardoso:** E a possibilidade de você estourar a tua cota acontece seriamente.

**Eduardo Maçan:** Você

**Renan Santos:** é, eu vou eu vou testar esse esquema Cobsí.

  
  

### **00:52:33**

  

**Renan Santos:** Eu não usava ele porque eu não achava estranho ele ser local, não tem nuvem. Só que como é para creditas, eu não preciso ter nuvem, não preciso ter no celular. É, basta ter na máquina aqui.

**Eduardo Maçan:** pode usar o Notion, por exemplo,

**Renan Santos:** Ah,

**Eduardo Maçan:** que tem bastante gente aqui na CR que usa o Notion,

**Renan Santos:** já,

**Eduardo Maçan:** eh, que é o Obsidian Cloud.

**Renan Santos:** mas ele é muito muito mais complexo,

**Eduardo Maçan:** Mas eu eu prefiro,

**Renan Santos:** né, de usar hoje em dia.

**Eduardo Maçan:** eu eu gostei do fato de ser arquivo texto na minha própria máquina. Porque assim, se eu tiver com a energia fora do ar, a internet fora do ar, eu ainda tenho acesso à informação, sabe?

**Renan Santos:** Sim, sim. O o no eu não gosto.

**Henrique Luiz Sousa:** Se queimar seu seu HD, você perde.

**Renan Santos:** É, sim, tem tá usando o inverso, né, da vantagem da nuvem, né,

**Andre Da Silva Cardoso:** Cara,

**Eduardo Maçan:** Mas aí,

**Andre Da Silva Cardoso:** só comentário, eu preciso só aproveitar isso que você falou, cara, que eu preciso fazer um comentário. Uma vez eu trabalhava no exército, a gente fazia a o backup do dos dados do do sistema, fazia o backup do dado e tinha um cara que era responsável pelo backup, aquela parada de antigamente, né?

  
  

### **00:53:31**

  

**Andre Da Silva Cardoso:** Aí a a minha chefe falou assim:"Eh, então o HD, o disco, era você tinha uma máquina física que era o servidor, não era cloud, né? O servidor tal, deu o problema. Eh, onde é que tá o backup do banco?" Ah, ele, ah, pô, fica tranquila. tá no barra MNT, não sei que antes que ela ela em qual máquina?

**Eduardo Maçan:** Vai.

**Andre Da Silva Cardoso:** Não, na própria máquina. O cara fazia backup do banco na própria máquina. Aí a máquina fritou. Yeah. E a gente perdeu tudo,

**Henrique Luiz Sousa:** Meu Deus.

**Andre Da Silva Cardoso:** cara. Aí ela, a minha,

**Renan Santos:** Так.

**Andre Da Silva Cardoso:** aí a minha chefe falou assim, cara. Ela falou:"Eu sei que eu fiz uma cagada, que eu mandei um RMF no lugar errado e tal, mas o cara me faz cap da máquina na própria máquina, cara. Ela entrou em pânico, cara. Perdão, isso que eu lembrei dessa história e fiquei triste.

**Eduardo Maçan:** Pois é, mas é isso. Eu ia só dar um recado aqui pra gente pegar os nossos devs ali.

  
  

### **00:54:25**

  

**Eduardo Maçan:** O Filipelli eh me puxou ali e pegou como missão de fazer um Cloud me. Não sei se ele já fez ali especial falando sobre eh uso da do Harness Creditas. Eh hoje a gente teve outra discussão com Forcana sobre isso. Não é opcional. Eh, não é que a gente vai penalizar quem não tiver usando, mas a gente vai observar, a gente tem que observar e e acompanhar o nosso uso, incentivar as pessoas a usarem as os steps e as skills que o nosso harness provê.

**Andre Da Silva Cardoso:** Ja.

**Eduardo Maçan:** tem benefícios ali metrificados já em termos de uso de de token, em termos de de qualidade do do da entrega, porque se não é o humano mais que tá gerando o código, é um ponto que eu falei ali na na reunião, acho que vocês estavam nela, né? Putz, se tá especificado lá, que é para você fazer colocar observabilidade no negócio, o código que ele vai cuspir vai ter a chamadinha lá do pro data

**Andre Da Silva Cardoso:** Mhm.

**Eduardo Maçan:** doog, sabe? Então assim, se você pedir para ele implementar alguma coisa simplesmente ali na na no vibe ali, né, eh, ele não necessariamente vai seguir a os passos recomendados de melhores práticas da Creditas que estão embutidos dentro da skill.

  
  

### **00:55:50**

  

**Eduardo Maçan:** Então, a gente tem que meio que incentivar um uso cada vez maior da skill ali para até para para virar. É difícil falar isso. Eu me sinto um i\*\*\*\*\* quando eu entrou por Morfiso desse jeito, mas pro Cloud se acostumar a fazer aquilo daquele jeito, sabe? Eh, tem ali uma uma coisa da do setup que ele pega do do repositório que tá instruindo a fazer aquilo, mas ele também pega ali das interações do desenvolvedor. Então, se o desenvolvedor usa mais explicitamente as skills, ele meio que na memória dele lá, ele vai consolidando que ele precisa usar aquelas skills.

**Andre Da Silva Cardoso:** Sì.

**Eduardo Maçan:** Então, é uma coisa que a gente tem que fazer paraos nossos desenvolvedores. Isso tá começando a ser acompanhado. Eh, antes a gente tinha métrica de quantas pessoas estão usando IA e a gente chegou em 90 e tantos por de códigos sendo usado, de P sendo feitos por IA. Agora a gente tá lá em 20% de uso das skills. E a gente percebeu e o que o pessoal lá da E Factory colocou, né? em parte. É porque o usuário ainda não, o cliente, o o desenvolvedor ainda não tá habituado a usar.

  
  

### **00:57:00**

  

**Eduardo Maçan:** E mesmo quando ele tá habituado, se ele atua em diferentes projetos ali, ele também, esse efeito que eu comentei ali que o Cloud acaba meio que às vezes usando, às vezes não. Então é uma coisa que a gente tem que meio que colocar uma disciplina no desenvolvedor e também configurar os nossos projetos para para colocando ali na no no ponto cloud/w lá dele para usar as skills da Creditas, né? Enfim.

**Renan Santos:** É,

**Eduardo Maçan:** Bom,

**Henrique Luiz Sousa:** Угуm.

**Eduardo Maçan:** tem que ir para outra lá.

**Renan Santos:** eu tô eu tô eu tô com uma tesque que eu quero implementar usando o Harness lá para eu poder ver como funciona, porque eu perdi as apresentações lá no início de quando eles lançaram e eu não sei muito bem o processo do Devil. Eh, mas eu mas eu entendi agora. Então, tipo, nem todo mundo tá usando IA para codar, mas nem não necessariamente tá usando harness,

**Eduardo Maçan:** Harness. Exatamente.

**Renan Santos:** tá?

**Eduardo Maçan:** E agora o que a gente precisa garantir que os nossos times estejam usando o Harness.

**Renan Santos:** Beleza, eu vou confirmar com eles ali porque às vezes eu não olho tão de perto.

**Eduardo Maçan:** Eh,

**Renan Santos:** Tem, eu sei que o pessoal gostava de usar o superpers que era para criar as testes.

  
  

### **00:57:59**

  

**Renan Santos:** Eh,

**Eduardo Maçan:** sim.

**Renan Santos:** e aí dos superpers das testes,

**Henrique Luiz Sousa:** Uhum.

**Renan Santos:** imagino que eles usariam harness para fazer, mas talvez eles não estejam fazendo esse processo também. Aí é melhor confirmar.

**Eduardo Maçan:** Sì.

**Henrique Luiz Sousa:** O a o harness tem um processo de gerar tesque semelhante ao superpers. Então ele tem o planeo ao brainstorm lá que o superpers faz, né?

**Renan Santos:** Aham.

**Henrique Luiz Sousa:** E gera, vai gerando todos os artefatos.

**Renan Santos:** Ah, boa.

**Henrique Luiz Sousa:** É.

**Renan Santos:** Não,

**Eduardo Maçan:** E

**Renan Santos:** beleza.

**Henrique Luiz Sousa:** Aí tem gente que gosta mais ainda do super poers pelos recursos ali, as coisas que ele tem, mas eh

**Eduardo Maçan:** mas em comparações que o time da Ei Factory fez entre Super Powers e o Harness, o Harness ganhou pela especificidade da Creditas.

**Henrique Luiz Sousa:** boa,

**Eduardo Maçan:** Então a gente também tem que fazer um pouco dessa propaganda. E a ideia, o que eu tava falando para eles, a gente tem que criar um modelo em que o time da eh fica responsável pelo pelos grandes blocos, né, que skills existem, o que skill no macro faz e que a gente tem que ter essa espaço paraas inovações e paraas contribuições dos desenvolvedores, dos times, eh, que vão criar novas práticas e algumas práticas que se mostrarem eh interessantes, ela a curadoria leva pro Harnes oficial.

  
  

### **00:59:08**

  

**Eduardo Maçan:** E isso é como a gente deve atuar, porque assim, a ideia é que todo mundo ajude a evoluir o hardness, não seja só uma uma coisa imposta que veio de algum lugar ali da torre de marfim que jogou para você, sabe?

**Henrique Luiz Sousa:** Uhum. A gente tem onde observar as essas métricas de utilização do Harners.

**Eduardo Maçan:** tem eh vou checar porque elas são reportada semanalmente nos sys que a gente tem da Factory,

**Henrique Luiz Sousa:** Uhum.

**Eduardo Maçan:** mas eu vou ver se se tem algum lugar onde a gente possa acompanhar de eh nós na gestão aqui.

**Renan Santos:** É, no engineer matrix eu acho que não tem do hard especificamente,

**Henrique Luiz Sousa:** Tá.

**Renan Santos:** é só IA no geral lá, sei se eles atualizaram e até dar uma olhada aqui se teve alguma atualização,

**Eduardo Maçan:** É Porque

**Henrique Luiz Sousa:** É aquele engineer matrix falar nisso, ele tá sendo atualizado. Parece que eu tava vendo um conteúdo,

**Renan Santos:** cara. Ele tá, acho que é manual, porque, ó,

**Henrique Luiz Sousa:** Mas Uhum.

**Renan Santos:** eu acabei de acessar tá com snapshot de 4/09. A última vez que eu vi tava bem antigo, então ele já tá,

**Henrique Luiz Sousa:** É, então tava bem antigo.

  
  

### **01:00:03**

  

**Renan Santos:** ele já tá,

**Henrique Luiz Sousa:** Eu eu eu acho que eu peguei no final do mês ali de agosto e tava bem assim defasado. Aí agora já tá 4/09. Então,

**Renan Santos:** aparentemente tá aqui, ó, o último mês fechado, agosto de 26. Eu acho que eles devem estar atualizando todo o mês, né? Tempo que o mês fecha,

**Henrique Luiz Sousa:** hum,

**Renan Santos:** faz um update ali do do cenário e aproveita para incluir novos itens.

**Henrique Luiz Sousa:** boa.

**Renan Santos:** Eh, só vou ver se eles ajustaram os times aqui, porque os times estava errado ainda, mas enfim. Pô, eu acho que vocês tinham que ir para outro,

**Henrique Luiz Sousa:** M.

**Renan Santos:** ia só comentar essa humanização que você falou, mas eh a Iá do Renato, ela fala:"Nós nós analisamos, nós fizemos, que é o Renato ea fazendo juntos".

**Eduardo Maçan:** Qual Renato?

**Renan Santos:** Ele já tem uma Renato Felipell,

**Eduardo Maçan:** Ah, é.

**Renan Santos:** ele no na quando a IA dele manda alguma mensagem no Slex, ele fala:"Nós validamos aqui e tem tal coisa". É, os dois já trabalhando junto em par mesmo.

**Eduardo Maçan:** Ai, ai,

**Renan Santos:** Alguma instrução que ele deve ter dado lá,

**Eduardo Maçan:** muito bom.

**Renan Santos:** mas é engraçado.

**Eduardo Maçan:** Bom, deixa eu ir lá para próximo.

**Renan Santos:** Boa. Valeu.

**Henrique Luiz Sousa:** Valeu,

**Renan Santos:** Até mais.

**Henrique Luiz Sousa:** gente.

  
  

### **A transcrição foi encerrada após 01:01:05**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr