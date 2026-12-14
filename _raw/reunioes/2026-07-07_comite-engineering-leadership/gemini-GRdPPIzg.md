# **ð Observações**  

 jul. 7, 2026

## **Comitê Engineering Leadership**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Fabricia Doria](mailto:fabricia.doria@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Ricardo Forcano Garcia](mailto:ricardo.forcano@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [~~Nubia Basso~~](mailto:nubia.basso@creditas.com)

Anexos [Comitê Engineering Leadership](https://calendar.google.com/calendar/event?eid=MTRmYzJnMzZwNzV1aWdsdW1pcDNmdXM1aTFfMjAyNjA3MDdUMTcwMDAwWiByaWNhcmRvLmZvcmNhbm9AY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/10Ou521FmM8WVin6D4h8oo4eyr5M6kGRdpt1GRdPPIzg/edit?usp=drive_web&tab=t.lsnxo67v16r5) [Anotações do Gemini (Espanhol)](https://docs.google.com/document/d/1GxBv38xIIgoBEKodVlhkUOUXMveYEgE_6EuA8H0ZXgw/edit?usp=meet_tnfm_email) 

  
  

### **Resumo**

Reunião revisou testes arquiteturais, modelos de suporte operacional, autenticação via WhatsApp e governança de ferramentas internas.  
  
**Testes arquiteturais e suporte**  
Frameworks automatizados avaliam robustez sem impactar produção. Modelo híbrido substitui suporte de 24 por 7 para reduzir custos operacionais.  
  
**Riscos de autenticação e ferramentas**  
Alterações na verificação de números pelo WhatsApp exigem nova estratégia de autenticação. Decisão mantém a ferramenta de sinalizadores de funcionalidade com foco estrito em governança.  
  
**Governança de back-office interno**  
Fluxos operacionais exigem migração de ferramentas analíticas para sistemas dedicados. Liderança estabelece fórum estratégico para evitar complexidade técnica desnecessária.

  
  

### **Próximas etapas**

  - \[Eduardo Maçan\] Testar decisões assistidas: Realizar testes de fluxos e refluxos de decisões assistidas. Finalizar a execução destas validações até o final da semana.
  - \[Eduardo Maçan\] Testar transbordo humano: Simular cenários de transbordo de grey zones para atuação humana. Concluir a validação completa destas operações até o final deste mês.
  - \[Ana Lucia\] Revisar custos escala: Analisar as projeções financeiras para a nova escala de engenharia com o time de People. Validar os custos associados aos cenários de jornada de trabalho levantados.
  - \[Ana Lucia\] Ajustar custos flags: Negociar o aumento da projeção de custos da ferramenta de flags com o departamento de compras. Atualizar os limites de acesso conforme a necessidade atual dos times.
  - \[Ana Lucia\] Revogar acessos inativos: Implementar processo de revogação de acessos para usuários inativos na ferramenta de feature flags. Estabelecer a regra de remoção para quem não acessar o sistema por um mês.
  - \[Renato Zannon\] Desenvolver autenticação: Desenvolver métodos alternativos de autenticação para clientes no canal de WhatsApp. Avaliar soluções com o time de comunicação para garantir a segurança dos processos.
  - \[Thiago Goncalves\] Discutir autenticação: Organizar discussão abrangente sobre o processo de autenticação de clientes. Definir estratégias para mitigar riscos na identificação e proteger os processos de negócio.
  - \[Eduardo Maçan\] Verificar Integração: Confirmar com Carlos o funcionamento da integração Bitrix e TU. Esta verificação visa esclarecer se o ambiente utiliza a infraestrutura de TU.
  - \[Eduardo Maçan\] Confirmar Detalhes: Validar informações da integração com Vander e comunicar os resultados na C. O objetivo é garantir visibilidade sobre o funcionamento completo da integração.
  - \[Aurelio Saraiva\] Desativar Metabase: Encerrar a instância de Metabase sem tráfego identificada anteriormente. O procedimento serve para testar possíveis impactos operacionais.
  - \[O grupo\] Organizar Fórum: Agendar reunião de liderança para definir o direcionamento estratégico do backoffice e ferramentas analíticas. O grupo deve alinhar as diretrizes antes de comunicar aos times.
  - \[O grupo\] Categorizar Fluxos: Analisar e classificar a lista de 30 a 40 fluxos pendentes no Metabase entre uso analítico ou transacional. A tarefa ajudará a definir o que pode ser migrado ou descontinuado.

  
  

### **Detalhes**

  - **Contexto Inicial e Construção**: O time iniciou a reunião com uma breve discussão sobre questões pessoais relacionadas a obras residenciais e infraestrutura, antes de dar prosseguimento à pauta principal ([00:00:00](https://docs.google.com/document/d/10Ou521FmM8WVin6D4h8oo4eyr5M6kGRdpt1GRdPPIzg/edit?ouid=108913238464406425154#heading=h.xv737rfibn2r)).
  - **Testes de Pressão na Arquitetura**: Eduardo Maçan apresentou o progresso de um novo framework para realizar "testes de pressão" na arquitetura de orquestração, projetado para testar exaustivamente cenários de refluxo e flexibilidade sem causar impactos nos ambientes de produção ou staging ([00:02:22](https://docs.google.com/document/d/10Ou521FmM8WVin6D4h8oo4eyr5M6kGRdpt1GRdPPIzg/edit?ouid=108913238464406425154#heading=h.9f0x34zmbu3)). A ferramenta utiliza a biblioteca "Hypothesis" do Python, permitindo a randomização de massas de dados baseadas em limites definidos, o que possibilita a avaliação da robustez e dos pontos de quebra no fluxo de originação de leads ([00:05:05](https://docs.google.com/document/d/10Ou521FmM8WVin6D4h8oo4eyr5M6kGRdpt1GRdPPIzg/edit?ouid=108913238464406425154#heading=h.dau90klw11s3)).
  - **Implementação de Fluxos de Teste**: Os testes focam inicialmente em fluxos lineares, com planos para incorporar cenários de "zonas cinzentas" que requerem intervenção humana no portal de operações, além de cenários de modificação de dados que podem invalidar garantias ([00:06:50](https://docs.google.com/document/d/10Ou521FmM8WVin6D4h8oo4eyr5M6kGRdpt1GRdPPIzg/edit?ouid=108913238464406425154#heading=h.c5iahkli7ek2)). A equipe prevê finalizar os testes para fluxos de decisões assistidas até o final do mês, com o desenvolvimento de cenários de alteração de dados planejado para o terceiro trimestre ([00:10:01](https://docs.google.com/document/d/10Ou521FmM8WVin6D4h8oo4eyr5M6kGRdpt1GRdPPIzg/edit?ouid=108913238464406425154#heading=h.l6n5fpelldis)).
  - **Nova Ferramenta de Testes (DAM)**: Eduardo Maçan introduziu um novo produto denominado "DAM", que possibilita a realização de testes em ambiente de produção sem disparar ações em sistemas conectados, oferecendo uma forma segura de avaliar a capacidade de processamento (throughput) da arquitetura ([00:12:38](https://docs.google.com/document/d/10Ou521FmM8WVin6D4h8oo4eyr5M6kGRdpt1GRdPPIzg/edit?ouid=108913238464406425154#heading=h.3y6ummfolq7v)).
  - **Escalabilidade da Engenharia**: Ana Lucia apresentou um estudo sobre a escalabilidade da engenharia, indicando que um modelo de atendimento 24/7 custaria aproximadamente 4 milhões anuais, o que foi considerado impraticável devido a custos elevados e limitações de pessoal ([00:14:20](https://docs.google.com/document/d/10Ou521FmM8WVin6D4h8oo4eyr5M6kGRdpt1GRdPPIzg/edit?ouid=108913238464406425154#heading=h.4urp1h4xirrl)). A proposta atual segue um modelo híbrido baseado na criticidade das áreas, priorizando setores de alto impacto como cartão de crédito e banking, visando uma redução significativa de custos ([00:15:47](https://docs.google.com/document/d/10Ou521FmM8WVin6D4h8oo4eyr5M6kGRdpt1GRdPPIzg/edit?ouid=108913238464406425154#heading=h.yd49sxoktmww)).
  - **Reestruturação de Suporte em Segurança e Operações**: Fabricia Doria explicou a estratégia para substituir o monitoramento externo de segurança (SOC) por um rodízio interno com três membros da equipe de InfoSec para cobrir madrugadas e finais de semana ([00:20:06](https://docs.google.com/document/d/10Ou521FmM8WVin6D4h8oo4eyr5M6kGRdpt1GRdPPIzg/edit?ouid=108913238464406425154#heading=h.mxuxi07dol49)). Paralelamente, a área de TI Operações está formalizando um rodízio para eliminar lacunas de cobertura e estabelecer níveis de serviço (SLAs) claros, substituindo acordos informais ([00:21:20](https://docs.google.com/document/d/10Ou521FmM8WVin6D4h8oo4eyr5M6kGRdpt1GRdPPIzg/edit?ouid=108913238464406425154#heading=h.6s1kti9mf5rj)).
  - **Estratégia de Operação e Dados**: Thiago Goncalves pontuou que, para as áreas de Dados e IA Factory, a necessidade de suporte 24/7 é menor, sendo voltada principalmente para decisões analíticas, embora suporte para back-office possa ser necessário aos finais de semana ([00:22:44](https://docs.google.com/document/d/10Ou521FmM8WVin6D4h8oo4eyr5M6kGRdpt1GRdPPIzg/edit?ouid=108913238464406425154#heading=h.qrgqbmgdwfdi)). Ricardo Forcano Garcia enfatizou que essa escala deve estar alinhada com a visão de longo prazo de transformar a operação da companhia para o próximo ano ([00:24:19](https://docs.google.com/document/d/10Ou521FmM8WVin6D4h8oo4eyr5M6kGRdpt1GRdPPIzg/edit?ouid=108913238464406425154#heading=h.fngy7wbf0kf)).
  - **Planejamento de Custos e Risco Trabalhista**: A equipe debateu o impacto econômico do rodízio híbrido (terça a sábado), buscando reduzir custos de sobreaviso enquanto reconhece os riscos trabalhistas associados à atuação em horários não cobertos formalmente ([00:25:41](https://docs.google.com/document/d/10Ou521FmM8WVin6D4h8oo4eyr5M6kGRdpt1GRdPPIzg/edit?ouid=108913238464406425154#heading=h.1ustizhmm3hh)).
  - **Gestão de Ferramentas (Flagsmith)**: Ana Lucia informou que a ferramenta de feature flags, Flagsmith, está atingindo o limite de 60 licenças, criando gargalos para as equipes ([00:28:49](https://docs.google.com/document/d/10Ou521FmM8WVin6D4h8oo4eyr5M6kGRdpt1GRdPPIzg/edit?ouid=108913238464406425154#heading=h.7c3xr3nwyz51)). Ficou decidido manter a ferramenta atual, focando na governança e na remoção de acessos inativos, enquanto se avalia a necessidade de aumentar o número de licenças ou considerar alternativas de código aberto a longo prazo ([00:30:16](https://docs.google.com/document/d/10Ou521FmM8WVin6D4h8oo4eyr5M6kGRdpt1GRdPPIzg/edit?ouid=108913238464406425154#heading=h.4o1hkpzfmzhc)).
  - **Riscos de Identificação no WhatsApp**: Thiago Goncalves apresentou a nova funcionalidade do WhatsApp que permite aos usuários ocultar o número de telefone, o que representa um risco para o processo atual de autenticação de clientes baseado em verificação de número ([00:37:43](https://docs.google.com/document/d/10Ou521FmM8WVin6D4h8oo4eyr5M6kGRdpt1GRdPPIzg/edit?ouid=108913238464406425154#heading=h.nue6qdw3wdd9)). A equipe identificou esse ponto como um gargalo crítico para a escalabilidade de operações que exigem identidade verificada, como assinaturas e desembolsos ([00:43:21](https://docs.google.com/document/d/10Ou521FmM8WVin6D4h8oo4eyr5M6kGRdpt1GRdPPIzg/edit?ouid=108913238464406425154#heading=h.ojbhfnc9l9l2)).
  - **Estratégia de Autenticação**: Renato Zannon e outros participantes destacaram a necessidade de desenvolver métodos de autenticação alternativos e padronizados, visto que a Meta deixará de fornecer o número de telefone diretamente ([00:41:44](https://docs.google.com/document/d/10Ou521FmM8WVin6D4h8oo4eyr5M6kGRdpt1GRdPPIzg/edit?ouid=108913238464406425154#heading=h.nk969jaaa1mf)) ([00:44:20](https://docs.google.com/document/d/10Ou521FmM8WVin6D4h8oo4eyr5M6kGRdpt1GRdPPIzg/edit?ouid=108913238464406425154#heading=h.34v7g3mlds20)). O grupo concordou que esse desafio deve ser tratado como uma oportunidade para padronizar um fluxo robusto de autenticação em todos os canais ([00:45:34](https://docs.google.com/document/d/10Ou521FmM8WVin6D4h8oo4eyr5M6kGRdpt1GRdPPIzg/edit?ouid=108913238464406425154#heading=h.k7nkl551hr9y)).
  - **Impactos da Nova Funcionalidade do WhatsApp**: Thiago Goncalves e Eduardo Maçan discutiram desafios de integração técnica, especialmente como diferentes portfólios (como Minuto e Bitrix) lidarão com os novos identificadores de usuário, e se comprometeram a investigar a implementação para garantir a continuidade das operações ([00:46:53](https://docs.google.com/document/d/10Ou521FmM8WVin6D4h8oo4eyr5M6kGRdpt1GRdPPIzg/edit?ouid=108913238464406425154#heading=h.z5riztximyp)).
  - **Inventário e Gestão do Metabase**: Thiago Goncalves iniciou a discussão sobre a limpeza de instâncias do Metabase, revelando a existência de três instâncias distintas em vez de uma centralizada ([00:50:09](https://docs.google.com/document/d/10Ou521FmM8WVin6D4h8oo4eyr5M6kGRdpt1GRdPPIzg/edit?ouid=108913238464406425154#heading=h.jkvblo375ciu)) ([00:53:23](https://docs.google.com/document/d/10Ou521FmM8WVin6D4h8oo4eyr5M6kGRdpt1GRdPPIzg/edit?ouid=108913238464406425154#heading=h.ujf2vxcdcr0a)). O time identificou a necessidade de melhor governança de dados, sugerindo que fluxos operacionais importantes deveriam ser migrados para funcionalidades de back-office dedicadas, em vez de dependerem de ferramentas analíticas ([00:51:16](https://docs.google.com/document/d/10Ou521FmM8WVin6D4h8oo4eyr5M6kGRdpt1GRdPPIzg/edit?ouid=108913238464406425154#heading=h.f90csmwmzca1)) ([00:54:29](https://docs.google.com/document/d/10Ou521FmM8WVin6D4h8oo4eyr5M6kGRdpt1GRdPPIzg/edit?ouid=108913238464406425154#heading=h.ee8dwdmcmsqx)).
  - **Soluções para Fluxos Operacionais**: A reunião encerrou-se com a sugestão de criar pequenos grupos de trabalho (squads) para desenvolver recursos de back-office que permitam o acompanhamento de filas e processos operacionais, superando a dependência de consultas analíticas lentas na base transacional ([00:55:50](https://docs.google.com/document/d/10Ou521FmM8WVin6D4h8oo4eyr5M6kGRdpt1GRdPPIzg/edit?ouid=108913238464406425154#heading=h.pzi01qob6dmt)).
  - **Backoffice e Soluções Analíticas**: Renato Zannon aborda tarefas analíticas que não exigem necessariamente a solução headshift. Thiago Goncalves sugere que times poderiam focar em acelerar outras soluções, mencionando a expectativa sobre ITB Xaps, e questiona como o atendimento é resolvido atualmente no backoffice. Ana Lucia esclarece que não existe uma solução de backoffice consolidada, o que justifica a existência de controles manuais, e ressalta que os backoffices variam conforme o produto, como no caso de antecipação e cartão de benefícios ([00:58:44](https://docs.google.com/document/d/10Ou521FmM8WVin6D4h8oo4eyr5M6kGRdpt1GRdPPIzg/edit?ouid=108913238464406425154#heading=h.cvuq3smd04eu)).
  - **Estratégia de Implementação e Distribuição de Esforço**: Ana Lucia avalia que a criação de uma squad dedicada para backoffice pode não ser viável devido ao volume de trabalho atual, sugerindo, em vez disso, revisar a lista de pendências para categorizar o que é analítico versus o que é aplicação. Ana Lucia propõe que as demandas sejam distribuídas entre times existentes, citando como exemplo o time de HRTEC que atua em cartão de benefícios, dependendo do esforço estimado ([00:59:47](https://docs.google.com/document/d/10Ou521FmM8WVin6D4h8oo4eyr5M6kGRdpt1GRdPPIzg/edit?ouid=108913238464406425154#heading=h.o4l28dm95240)).
  - **Governança de Desenvolvimento e Evitação de Complexidade**: Aurelio Saraiva expressa preocupação sobre como os times diferenciarão o que pertence ao contexto de headshift (analítico) e o que pertence a contextos intermediários, alertando contra a transformação de ferramentas de backoffice em sistemas analíticos complexos com agregação de dados e múltiplas APIs apenas por demandas de negócio ([00:59:47](https://docs.google.com/document/d/10Ou521FmM8WVin6D4h8oo4eyr5M6kGRdpt1GRdPPIzg/edit?ouid=108913238464406425154#heading=h.o4l28dm95240)). Thiago Goncalves concorda e defende que a liderança realize a análise das ferramentas atuais para evitar essa complexidade indevida, embora reconheça o risco de os tópicos se misturarem organicamente com o tempo ([01:00:58](https://docs.google.com/document/d/10Ou521FmM8WVin6D4h8oo4eyr5M6kGRdpt1GRdPPIzg/edit?ouid=108913238464406425154#heading=h.bzlt9ix5dxo4)).
  - **Prevenção de Evolução Orgânica Descontrolada**: Aurelio Saraiva destaca o risco de projetos se tornarem soluções complexas e despadronizadas, descritas como "Frankenstein", após a entrega inicial e evolução orgânica ([01:00:58](https://docs.google.com/document/d/10Ou521FmM8WVin6D4h8oo4eyr5M6kGRdpt1GRdPPIzg/edit?ouid=108913238464406425154#heading=h.bzlt9ix5dxo4)). Para mitigar esse risco, Ana Lucia sugere a criação de um fórum sênior, com poucas pessoas, para definir direcionamentos estratégicos antes de repassar as tarefas aos times, proposta que recebe a concordância de Thiago Goncalves ([01:01:52](https://docs.google.com/document/d/10Ou521FmM8WVin6D4h8oo4eyr5M6kGRdpt1GRdPPIzg/edit?ouid=108913238464406425154#heading=h.xxvtmntj1z7b)).
  - **Manutenção de Ferramentas Técnicas**: Em relação à ferramenta Metabase, Aurelio Saraiva observa que não há tráfego de usuários e comunica a intenção de desativá-la para verificar se há impactos, decisão que conta com o apoio de Thiago Goncalves ([01:01:52](https://docs.google.com/document/d/10Ou521FmM8WVin6D4h8oo4eyr5M6kGRdpt1GRdPPIzg/edit?ouid=108913238464406425154#heading=h.xxvtmntj1z7b)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=5tcqr1kQnLEhJKC9QeUaDxITOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 7, 2026

## **Comitê Engineering Leadership - Transcrição**

### **00:00:00**

  

**Thiago Goncalves:** se funciona? Funciona p\*\*\*\* nenhum. Eu tava tava tava legal. Tudo da tudo que era relacionado à água tava funcionando bem até então, que foi o primeiro problema que a gente teve.

**Aurelio Saraiva:** Nossa, esse é outro nível, né, gente? É assim, eu preocupado com calor aqui do inferno,

  
  

### **00:00:11**

  

**Thiago Goncalves:** Ah.

**Aurelio Saraiva:** preocupado com bebê, com rotina e eu tinha preocupado com a piscina dele,

**Fabricia Doria:** Não,

**Aurelio Saraiva:** com a cascata.

**Fabricia Doria:** eu preocupada em não morrer congelada no ar funcionar com a minha mãe. com, né? E o Thago ostentando o novo luxo, né? Cascata daina. Ô, tia,

**Ricardo Forcano Garcia:** Onde

**Fabricia Doria:** vai ser uma sede pra gente fazer offsite só para

**Thiago Goncalves:** É,

**Fabricia Doria:** saber.

**Aurelio Saraiva:** อ

**Thiago Goncalves:** então vai dar pra gente fazer offsite aqui assim.

**Fabricia Doria:** Ah, bom. Já aviso o Ricardo que temos uma nova sede de offsite,

**Thiago Goncalves:** Eh,

**Fabricia Doria:** tudo bom?

**Ricardo Forcano Garcia:** é? Onde é isso?

**Fabricia Doria:** na casa nova do

**Thiago Goncalves:** minha

**Ricardo Forcano Garcia:** Ah,

**Eduardo Maçan:** Да.

**Fabricia Doria:** Thago.

**Ricardo Forcano Garcia:** vai ficar barato.

**Thiago Goncalves:** casa

**Ricardo Forcano Garcia:** Então, vou propor a a Ian.

**Fabricia Doria:** Muito

**Ricardo Forcano Garcia:** Está.

**Thiago Goncalves:** é uma boa,

**Fabricia Doria:** bom.

**Thiago Goncalves:** é uma boa. Eu tava contando aqui que faz dois anos que que a gente tá construindo, né, Ricardo?

  
  

### **00:01:06**

  

**Thiago Goncalves:** E a gente tá na fase bem finalzinha e aí tá naquela fase que você começa a testar tudo e até agora toda a parte hidráulica não tinha dado nenhum problema.

**Ricardo Forcano Garcia:** Ah.

**Fabricia Doria:** Eu

**Thiago Goncalves:** Aí nesse final de semana a gente foi testar a cascata da piscina e aí começou a dar problema na piscina. Aí eles estão brincando aqui do do

**Ricardo Forcano Garcia:** As casas novas sempre son fonte de moitos problemas,

**Thiago Goncalves:** luft.

**Ricardo Forcano Garcia:** não? Quando você pensa que já terminou, então comenzan todos os detalles pequeños, não?

**Fabricia Doria:** achava que o novo luxo Era token.

**Ricardo Forcano Garcia:** ra

**Fabricia Doria:** Agora eu descobri que é token e cascata. E aí, Ricardo? Tá feliz

**Ricardo Forcano Garcia:** feliz sufrimos sufrimos ontem al final ganamos

**Fabricia Doria:** hoje?

**Ricardo Forcano Garcia:** partido difícil con Portugal un timeadores no passamos a seguente no vamos a ver que Bica debercil que Portugal nunca sa no

**Thiago Goncalves:** Segundo

**Eduardo Maçan:** O nosso prêmio de consolação aqui tá sendo que pelo menos até o primeiro tempo, a Argentina tá perdendo pro

**Ricardo Forcano Garcia:** s vi queentina va perdendo vi os primeros minutos Egipto salió

**Eduardo Maçan:** Egito

**Ricardo Forcano Garcia:** forte

  
  

### **00:02:22**

  

**Eduardo Maçan:** e defenderam Pal do Messi.

**Ricardo Forcano Garcia:** marcar

**Fabricia Doria:** Ja.

**Thiago Goncalves:** pênalti que o Messi erra nessa copa.

**Fabricia Doria:** Ja.

**Ricardo Forcano Garcia:** H vamos conta se podemos facer un pouco máis rápido hoy é

**Eduardo Maçan:** Ah.

**Ricardo Forcano Garcia:** perfectito probablemente para todos nós ter tempo para outras cousas non eh porque ao que non temos temas así moito grandes mas vamos a comenzar o primeiro masán era ese punto da de presupu da arquitectura,

**Eduardo Maçan:** Eh,

**Ricardo Forcano Garcia:** non?

**Eduardo Maçan:** eu vou passar rapidinho. Eh, a gente já falou algumas atrás, eh, mas aí eu fiquei de trazer um um detalhamento do que tava acontecendo. Deixa eu botar aqui de show. Tá, então, o tema do pressure test, acho que todo mundo já tá familiarizado aqui, né? a gente eh trabalhando na numa maneira de exaustivamente testar todos os cenários de refluxos e etcas que vão passar pela nova

**Ricardo Forcano Garcia:** Sì,

**Eduardo Maçan:** arquitetura.

**Ricardo Forcano Garcia:** o único como contexto como a gente está evoluindo na direção de separar un pouco o mundo entre a etapa formal de orina de etapa previa de consideração aqui quando falamos de pressure testing de flexibilidade refluxo, etcétera.

  
  

### **00:03:38**

  

**Ricardo Forcano Garcia:** Estamos todo tempo falando de originação orção. Estamos incluindo escenarios de refluxo, flexibilidade, simula etca de consideração que raña paralela

**Eduardo Maçan:** Sim,

**Ricardo Forcano Garcia:** Ja.

**Eduardo Maçan:** que a gente começou a a desenvolver e elaborar agora, né? aqui é exclusivamente em cima do orquestrador e dos componentes que a gente tá colocando para paraa originação. Então, a ideia o o que a gente buscou fazer nesse teste é que a gente eh eh tivesse um framework que permitisse o isolamento dos testes, a gente poder fazer isso e não ter efeitos colaterais nem em produção, nem em nem em stagar. Eles podem podem ser rodados no desenvolv no na máquina do próprio desenvolvedor. O o workflow ele é replicado através da manipulação das das longs, né, com uma aplicação em Python. Depois eu explico um pouquinho porque decidiram por por usar Python para fazer isso. E a ideia é explorar, né? E além do do caminho feliz, testar o que acontece em cenários paralelos de concorrência, eh ela não interfere na na implementação do orquestrador em si. ela usa o orquestrador, né, para para reagir. A gente vê qual o estado final da daquele lead simulado, como é que ficou depois do dos testes, tirar relatórios e o foco eh não é teste de carga.

  
  

### **00:05:05**

  

**Eduardo Maçan:** A gente poderia eventualmente fazer teste de carga usando isso, mas a gente quer avaliar a robustez regras e da e do pontos de quebra ao longo do dos refluxos da da jornada de originação. Então, basicamente, a gente tem essa ferramenta de de pressure test de automação, que ela atua diretamente alterando o status da low application. E aí o orquestrador reage e o orquestrador é é implementado em cima da tecnologia da Templ, né? Eh, o time identificou a biblioteca Hipóteses de Python, que permite eh especificar esses testes com os boundaries, né, com o os intervalos ali do tipo, sei lá, se você tem um campo que deveria ir de 0 a 10, você pode dizer esses boundaries e ele vai testar o 0 men 1, 9, o 10 em diferentes combinações nos diferentes eh elementos a serem testados, né? Então ele aleat aleatoriza a massa de de testes a partir dessas especificações. Isso permite que a gente teste casos, combinações que que não seriam eh triviais da gente pensar e enumerar. Então, onde a gente tá nessa, a gente já fez a estrutura de testes e a seleção, implementação básica da da biblioteca. A, a gente tá fazendo o o que a gente chamou dos testes do fluxo linear, que é o a sequência que a gente espera eh que o lead aconteça que tá hoje em produção no pro cliente ouro lá de autoequity.

  
  

### **00:06:50**

  

**Eduardo Maçan:** E a gente vai seguir depois. a gente acabou de colocar em produção, né, os componentes e a e dentro do portal de operações a resolução das gray zones desses componentes lá para com através das decisões assistidas. Então, se algum desses, sei lá, se a vistoria eh caiu num greay zone e precisa da da atuação de um humano, isso vai é possível a partir de agora no portal de operações. Então, o próximo passo é a gente testar também esses fluxos e refluxos usando esse framework. E o que ainda tá mais distante aqui, assim que a gente implementar a os fluxos de alteração de dados dessa desses leads, isso vai gerar alguns cenários mais drásticos de alteração, né? eventualmente isso vai invalidar uma garantia e vai fazer com que o lead tenha que voltar eh desde o início. Então, nesse cenário aqui, a gente vai testar realmente todas as possibilidades do orquestrador. Então, só para mega rapidinho, o nosso fluxo atual linear, na realidade ele não é tão linear assim. Existe uma etapa aqui em que várias possibilidades diferentes de componentes podem entrar em ação. Então ele é ele é linear da esquerda paraa direita, mas em uma da o último aqui é assinatura de contrato e etc, que geralmente chega no fim, mas a gente tem várias possibilidades que já podem ser acionadas no começo.

  
  

### **00:08:28**

  

**Eduardo Maçan:** Isso aqui a gente tá já testando e a previsão é a gente finalizar eh ainda essa semana para os refluxos de decisões assistidas. a gente tá ainda implementando e a previsão é que a gente termine ainda esse mês já testando todas essa esses cenários do eh em que existe um refluxo e um transbordo das greayones para um humano. A gente vai simular esses cenários sem a presença do humano. E aí no fim é esse fluxo baseado em mudanças de dados ou de documentos que pode ocorrer a qualquer momento e não necessariamente vindo do da experiência do usuário, mas isso pode ser provocado por um agente externo, alterando a LAP, por exemplo. Então, a gente já quer se preparar para cenários inesperados que podem vir de uma atuação eh agêntica no num fluxo que começou pela experiência web e pode estar continuando pela app, por exemplo. Então, esse daqui é o terceiro passo para o qual a gente ainda não tem data. A gente vai estimar essa data assim que a gente atuar no na edição de dados que vem ainda na sequência para na na agenda do de orquestração. E aqui, Mega, só para depois eu passar o link, se quem quiser consultar, um resumo dos refluxos já mapeados, né, e do dos números.

  
  

### **00:10:01**

  

**Eduardo Maçan:** E aqui a a tabela que a gente tá usando para elencar todos os refluxos que vêm sendo mapeados pelo time de produto e design no levantamento dessa. E sendo super sucinto,

**Thiago Goncalves:** M.

**Eduardo Maçan:** é isso que eu queria compartilhar com vocês. Depois a gente pode eh esclarecer mais assim que para dar tempo dos outros tópicos.

**Ricardo Forcano Garcia:** Ok. Só só una pregunta, ¿alendario pela frente? Quando vamos a poder ter un pouco esos cenarios de altera de dados

**Eduardo Maçan:** A gente a gente tá vai trabalhar nisso agora no no Q3. Eu não tenho a data exata ainda,

**Ricardo Forcano Garcia:** feitos.

**Eduardo Maçan:** por isso ela ainda tá ali to be finance. Agora, nesse momento, o que o time tá fazendo? A gente fez alguns ajustes junto da eh Autovist, que é nossa fornecedora de vistoria, que a gente pegou na no momento de levar paraa produção, eles tiveram que ajustar do lado deles e a gente tava validando uma última mexida em uma regra de motores que foram ao ar hoje. Então assim, hoje a gente tá colocando, a gente tá até hoje a gente tá focando o time para deixar tudo redondo em produção.

  
  

### **00:11:14**

  

**Eduardo Maçan:** E aí a gente vai passar agora eh para alguns refluxos que que a gente ainda

**Thiago Goncalves:** M.

**Eduardo Maçan:** ainda precisa priorizar relativos às regras de de contrato que causam alguns refluxos que ainda não tem um tratamento no portal de operações. E na sequência a gente a gente já entra com essa edição de dados e o refinamento desse passo final, porque o nosso blocker agora é ter todo a formalização, podendo ser tratada dentro do portal de operações, pra gente parar de descartar tantos leads que estão chegando na nova arquitetura e poder escalar o número de leads que a gente desvia para lá. Então, o nosso foco tá todo nesse momento, nesse nesse ponto, mas eu acredito que eh antes do final desse mês, a gente já tem o refinamento do desse passo último,

**Ricardo Forcano Garcia:** Ok.

**Eduardo Maçan:** provavelmente para agosto, mais tarde da setembro, ainda dentro do Q3.

**Ricardo Forcano Garcia:** No, porque por un lado, para mí esto isto era un tema un pouco tático de facer pressure testing para ver en que medida a arquitectura que estamos creando funciona esos casos ou non, mas entendo o punto de que más que un one oftático é un pouco un contínuo, no de conforme vamos ampliando o escopo dos casos que que soportar

**Eduardo Maçan:** Sì.

**Ricardo Forcano Garcia:** arquitectura, vamos faendo presur ao longo do camino.

  
  

### **00:12:38**

  

**Ricardo Forcano Garcia:** Então, tá bom, tá bom.

**Eduardo Maçan:** É porque a gente ainda não tem todas as regras implementadas para poder aplicar o teste. A gente vai usar um pouco de behavior ou test driven development aqui. Então a ideia é a gente fazer esses testes já ir aplicando durante o desenvolvimento. Aí só um detalhezinho interessante que eu esqueci de mencionar, a gente criou um produto novo, Dami, né? que aí com esse produto DAM a gente consegue eh fazer testes inclusive em produção sem que eles disparem ações em outros sistemas, porque a gente pode escolher o o que se conecta e quem escuta esse produto, né? né? Então, assim, não vai ter ninguém escutando ações nesse produto eh em autos, por exemplo. Isso permite também depois a gente fazer até usar esse produto DAM que a gente criou para PR para pro PRF testes para fazer testes de carga também em produção quando a gente precisar avaliar o truput da nossa arquitetura. É uma possibilidade que antes a gente não tinha,

**Thiago Goncalves:** Okay.

**Eduardo Maçan:** sem gerar efeitos colaterais e agora a gente passa a

**Ricardo Forcano Garcia:** Ok, ok, perfecto. Obrigado. Pasamos escala eneria.

**Ana Lucia:** Então, a gente tinha feito um primeiro exercício sobre a escala de engenharia e aí bastante focada em cartão de crédito, banking e aí você tinha feito uma indagação trazendo e se a gente fosse considerar a estrutura como um todo, até pra gente entender dos custos reais, eh também a provocação sobre eh mudar a possibilidade de mudar a escala de a jornada de trabalho dos times, né?

  
  

### **00:14:20**

  

**Ana Lucia:** Então, ter times ali, às vezes que tivessem um rodízio para trabalhar, ao invés de segunda, a sexta por semana, a gente ter pessoas começando em outros dias, outros horários. Eh, eu ainda tô finalizando, mas para trazer uma prévia, até para socializar com o grupo e ver se a gente tem alguma visão diferente, que a coisa ela só foi crescendo. É impressionante esse tema. ele ele pode ser bastante cansativo, mas só falando de engenharia, sem contabilizar data, sem contabilizar AI Platform, AI Factory, e em níveis gerais, se a gente falasse assim: "Ah, se a gente fosse ter um time de engenharia com uma jornada 24x7 padrão de mercado, né, a gente teria aí pelo menos uns 4 milhões de custo." Por isso que é impraticável esse cenário aqui. Mas acho que só pra gente entender o ponto, o que que seria o cenário ideal, quanto que isso nos custaria. Então, se a gente tiver sem contar o custo de service, sem considerar custo de Infossex, só engenharia, nos custaria por volta de 4 milhões por ano pra gente ter o time todo trabalhando e 24x7. Além do custo ser praticável, a gente não tem pessoas suficientes para rotacionar e ainda ter uma jornada saudável do time.

  
  

### **00:15:47**

  

**Ana Lucia:** Por isso que isso aqui tá descartado, tá? Eh, num segundo cenário, a gente fala de rodizo entre equipes. Então, as equipes trabalharem majoritariamente de segunda a sexta, mas sempre ter um integrante do time que trabalha de terça a sábado. Isso minimizaria o gap que a gente tem de pessoas eh de gap de gente fora do jornada de trabalho. Mas isso ainda não seria o suficiente porque a gente ainda precisaria ter um sobreaviso, algumas coisas aqui. Reduziria aquele custo de quase 4 milhões para 2.450. Eh, mas a gente ainda tem um custo alto. Então, o modelo que a gente tá imaginando vai mais por um modelo híbrido, onde as áreas são classificadas por criticidade, tá? Então, cartão de crédito, risco e banking foundation, por exemplo, são áreas de criticidade alta, que eu tenho um grande impacto pro negócio, eu tenho, né, por exemplo, cartão de crédito, a gente sabe do risco regulatório, um produto que tem que funcionar 24 horas, a parte de banking também, então toda a parte do desembolso se para ou a gente tem alguma suspeita de algum problema ali, é bastante grave. As outras BU, no geral elas acabam indo para uma para um outro tipo de criticidade. E a gente tá revisando isso.

  
  

### **00:17:15**

  

**Ana Lucia:** Rome até trouxe, né? O o SLA do produto de home, ele é alto pelo produto porque envolve cartório, porque envolve várias coisas. Ele não precisaria estar classificado na no mesmo lugar que alto, a gente poderia descer. Então, a gente tá revisitando eh esse cenário aqui como um todo. E esse cenário parece ser mais factível, onde para esses times que são mais críticos, além da jornada de trabalho de segunda a sexta, a gente teria uma questão de rodízio dos times. Aqui ele colocou sobre aviso noturno, mas eu tô removendo, tá? Mas a gente teria pessoas revesando de terça a sábado pra gente ainda ter o sábado coberto. O que a gente teria de adicional mesmo seria a questão do sobreaviso no domingo pra gente não ficar tão descoberto. Mas engenharia noturno a gente não atuaria mesmo no cenário crítico, tá? E por aí vai um pouco essa discussão. Eu tô agora fazendo um trabalho também com a Fá.

**Ricardo Forcano Garcia:** Qual è o custo último escenario? Nalu vi os

**Ana Lucia:** Tá aqui.

**Ricardo Forcano Garcia:** números.

**Ana Lucia:** Pera, pera só um minutinho que foi o errado.

**Fabricia Doria:** Já deixa compartilhar. Ah, tá.

**Ana Lucia:** Pera aí que eu fiz um resumo. Pera aí.

  
  

### **00:18:43**

  

**Ana Lucia:** Mhor. Isso aqui.

**Ricardo Forcano Garcia:** Primera 4 millones, segundo 2.4 Qu terzo?

**Ana Lucia:** É, eu vou revisar todas essas contas ainda também com o timid people.

**Ricardo Forcano Garcia:** aproximadamente un ordem magní

**Ana Lucia:** É, é. Então aqui se a gente voltar em Prodtec fazendo essas revisões de criticidade e removendo atuação de sobreaviso noturno, porque o pior cenário é o 24% lá, que fica aquele valor superal, a gente cairia aqui por volta de R$ 460, R$ 500.000 por ano de custo, tá? nesse cenário híbrido, mas a gente também precisa considerar que eh data, né, que a gente vai ter que entrar na conversa se a gente precisaria inserir AI Platform e AI Factory estão de fora desse levantamento inicial. E também tem algumas particularidades hoje, tanto em ITSOPS quanto em Infosc, que quando a gente olha para um cenário mais abrangente, eh, conversando aqui com a Fá, a gente achou que valeria a pena a gente revisitar. Aí a Fá pode explicar melhor, mas só dando o contexto, hoje N1, N2 em contrato, né, Fá me trouxe o o contrato do segunda a sexta.

**Ricardo Forcano Garcia:** Okej.

**Fabricia Doria:** É, hoje a gente hoje na realidade qual é o cenário, né?

  
  

### **00:20:06**

  

**Fabricia Doria:** Em Fossec a gente não tem nenhum tipo de sobrevisa, né? De sobreviso. A gente tem uma empresa que faz o serviço de soque, de monitoria pra gente,

**Thiago Goncalves:** Ja.

**Fabricia Doria:** que é de segunda a sexta em horário comercial. Então, na madrugada, sábado e domingo, a gente não tem cobertura. A gente hoje já é assim. Qual é a nossa proposta, né? avaliamos três cenários ali, mas é, a gente vai desalocar essa empresa porque a gente desenvolveu internamente uma ferramenta que vai fazer e está fazendo já todo esse trabalho de triagem, filtragem, enfim. E nós vamos estamos propondo aqui um sobreaviso, um rodízio entre três pessoas do time de Infossec, né? E aí esse rodízio seria para atuar nas madrugadas e no final de semana para cobrir o período em que a gente não tem alguém atuando no trabalho, porque daí a gente tem a ferramenta que vai fazer o acionamento a gente já vai ter quem possa atuar ali de forma mais imediata. Então, para Infossec é isso. Para Etiops, hoje a gente tem um horário formal de trabalho, né, que é de segunda a sexta-feira, horário comercial pro time.

  
  

### **00:21:20**

  

**Fabricia Doria:** O que a gente tem é um acordo, né, com um rodízio com seis tripulantes ali do time, aonde eles trabalham sábado das 8 às 17 horas numa escala e aí eles folgam, né, na semana seguinte. Então é um é um combinado informal e aí a gente fica descoberto em Itiops todas as madrugadas, né, fora o horário comercial e de sábado até a segunda-feira de manhã. Então hoje a gente não tem e e eu acho que um ponto importante aqui é que como é um combinado informal, a gente não tem um SLA definido, né? Eh, se a pessoa tem algum tipo de problema, a gente tem que reorganizar a escala. Então assim, eh, falando das duas áreas, a gente não tem essa cobertura nem madrugadas e nem no final de semana.

**Thiago Goncalves:** É,

**Ricardo Forcano Garcia:** Да.

**Thiago Goncalves:** eu acho que só trazendo aqui minha perspectiva sobre dados e factor platform, tá? Eh, olhando para para dados, eu acho que cenário ideal seria legal ter, mas eu não acho que a gente não morre que a gente morre se no outro dia de manhã a gente processar o dado. Eh, geralmente é uma decisão analítica, alguma coisa do tipo. Não vejo tanto essa essa necessidade.

  
  

### **00:22:44**

  

**Thiago Goncalves:** Olhando pra IA Factory de modo geral, lógico que essa é uma discussão que a gente precisa ter com os líderes de do da de cadeia factory ali, com os os business owner, mas na minha percepção também, quando a gente tá falando de a factory conversacional, hoje a gente não faz atendimento na madrugada. Eh, então para mim também seria um problema quando a gente tem um problema de fila às vezes e a gente acaba acumulando um pouco daquele atendimento pro outro dia. Se não compensar aqui, eh, no final das contas, quando a gente tiver um incidente e não se pagar, eu não vejo tanto com essa necessidade. Agora, becfice, quando tiver em um processo mais crítico, os agentes de beoffice que vão impactar no processo de originação da nova arquitetura ou algo do tipo, aí sim eu vejo que esse pode ser um cenário um pouco mais crítico com o time de Platform também para conseguir dar esse suporte, mas eu diria que seria talvez mais final de semana e afins.

**Ricardo Forcano Garcia:** Sì, na verdade la parte de temo que ver com essa essa linha de trabalho que a gente tem de definição de o portal de operações do futuro, o modelo de monitoramento,

**Thiago Goncalves:** Sim.

**Ricardo Forcano Garcia:** torre de controle e todo ese mundo e vai ser o modelo de operação porque o conceito é que Factory nos próximos meses cada próximo ano va mudar de ser unos equipes de qu desenvolvendo sistemas idénticos a ser a operação da compañía em vendas em collections en etc.

  
  

### **00:24:19**

  

**Ricardo Forcano Garcia:** Claro temos que pensar no modelo de operação da compañía para o próximo ano e qual é a a escala que precisamos ter para ese tipo de operação, não? Mas ficou ficou claro Renato un minuto e foo con un comentario.

**Renato Zannon:** Não, eu só fazer uma pergunta para confirmar o entendimento, que é se a ideia da mudança da escala para também com o ter sábado, né, esse ponto do terça a sábado, seria para diminuir o tamanho do sobreaviso ou você tem algum outro motivo?

**Ana Lucia:** Sim, sim. seria para diminuir o custo do sobreaviso.

**Renato Zannon:** Yeah.

**Ana Lucia:** Senão são dois dias de sobreaviso que a gente tem que pagar para pra engenharia, o sábado e o domingo. Se a gente coloca a escala de terça a sábado, a gente só paga o sobreaviso do domingo. E se eu não me engano aí, mas eu não sei se essa informação é certa ou não, eu não lembro se foi people ou se foi alguém de alto que me falou que acho que para o Tofinim até a galera meio que trabalha assim de alguma forma já por causa das lojas.

**Eduardo Maçan:** engenharia, não? Eh, eh, o que a gente costuma ter ali eh o sobre avisos informais, né? Eh,

**Ricardo Forcano Garcia:** No, mas esse punto falamos con Sio con BP en algún momento sobre a necesidade de ter esa, non sei qual é a palabra, non sei se rodío é a palabra, non?

  
  

### **00:25:41**

  

**Ricardo Forcano Garcia:** Esa eh movimentação de que algunas personas comenzan a traballar na segunda, outras coman a traballar na terra, inclusive poderiamos cobrir o domingo e a escala si podíamos cobrir o domingo também desa maneira no extremo, non? Eh, mas eh en conunto direcionalmente eu concordo con con escenario e temos que fechar desde o punto de vista de economics, não? Então, o que gustaría ver é esse extra coste como comparar con base de coste de estrutura de engeneria e evolu para final do ano. tal vez na você pode falar con people que temos una proye de un escenario orzamento de un escenario luego escenarios de aquí a final deo ver este extra coste que supondría percepalmente en cada uno escenari et cono tomar una decisi que probablemente va a ser algo un poco intermedios avanar en esa direbida ao mesmo tempo un coste e agora no temos ese ese modelo implantado. Então buo dependendo de incremento de coste tal vez podemos facer ese escenario ya ou podemos planejar ese escenario para o próximo ano e comar con ese escenario parcialmente este ano. Bu un pouco iso é o que temos que tomar a decisão vendo o impacto económico, non?

**Ana Lucia:** Sim, eu acho que tem a questão desse impacto econômico. Acho que tem essa questão que pensando no ano que vem a gente vai ter menos pessoas nesse rodízio que a gente tá falando.

  
  

### **00:27:27**

  

**Ana Lucia:** Acho que a gente vai precisar também levar isso em conta para ver se o rodízio aconteceria de fato nesse formato. E eu não sei e eu vejo isso com G, mas eu acho que também tem uma questão que eu não sei como a gente pode colocar do risco trabalhista hoje, né? Tem muito acionamento que nem a gente sabe que acontece. Teve um ontem mesmo que eu vi que rolou no domingo todo numa trad de um canal do time. Aí ontem que eu me dei conta, né? Dois desenvolvedores atuando, sendo que em teoria a gente não tem essa cobertura. Então tem um risco, né? Aqui no Brasil é um risco alto que acontece.

**Ricardo Forcano Garcia:** Sì,

**Ana Lucia:** Yes.

**Ricardo Forcano Garcia:** eu concordo, mas de novo, esto va a ser un proceso, non temos un risco que vamos a ir reducendo, mas no vamos a passar ser o risco no vai un poco como punto de partida está claro avisado de llegada que queremos ter também que facer un planeamento razonábel para avanzar esa direcenando os custos incrementais então por iso vamos aar un pouco o análise con ese avisado de orzamento em pessoas en reais etc etcera.

**Ana Lucia:** Certo.

**Ricardo Forcano Garcia:** Ok,

**Ana Lucia:** Tá

**Ricardo Forcano Garcia:** perfecto.

**Ana Lucia:** bom.

  
  

### **00:28:49**

  

**Ricardo Forcano Garcia:** Seguente punto rápido na flagm.

**Ana Lucia:** Não queria tomar mais de 5 minutos sobre isso. É bem rápido mesmo. Flexmith é a nossa ferramenta hoje para ligar e desligar features em produção, né? A gente tomou uma decisão consciente no passado e até na renovação recente com fornecedor, eh, de manter 60s. E aí toda pessoa que tem necessidade de fazer criação ou alteração de feiture flag em produção ou cupom. Qual que é o cenário atual? A gente tá encostando nesse 60, tá com 59 e já apareceu uma pessoa para aprovar, vamos estourar. E eu acho que isso é muito reflexo justamente do novo formato de trabalho, onde lá atrás a gente conseguia ter todos os times cobertos pelos cargos de principal e staff e a gente tava considerando que essas pessoas teriam esse acesso era o suficiente. Nesse momento a gente tem bastante time que não tá carregando STF, não tá carregando principal e as pessoas estão precisando desse acesso para conseguir trabalhar. Aí é mais um ponto aqui se vale a pena e eu puxar o pessoal ali de compras e do Flagsmi pra gente olhar para aumento de custo, porque hoje a gente tem um custo que ele é semestral dessa ferramenta que eu preciso pegar aqui, mas ele não é tão alto comparado com outras coisas.

  
  

### **00:30:16**

  

**Ana Lucia:** Eu acho que a gente eh manter esse acesso reduzido a esse, eu acho um custo baixo também e tá atrapalhando muito os times, sabe? Eu acho que é o tipo de economia que não que que nesse momento vai mais atrapalhar do que ajudar. Fala, mas

**Eduardo Maçan:** Não, só recuperando o histórico que a gente fez ano passado, né? A gente tinha 80, a gente baixou para 50 e manteve 60 como teto, né? Eh, não tem muita diferença. Se a gente passar para 65 ou 70, eles vão continuar cobrando o mesmo valor da gente. Tinha essa eh assim, não, não, eles não vão cobrar um extra fora do preço ou alguma coisa assim.

**Ana Lucia:** Eles cobram na próxima,

**Eduardo Maçan:** Então assim,

**Ana Lucia:** é porque é semestral.

**Eduardo Maçan:** não,

**Ana Lucia:** Eles sempre apuram o que tá para trás.

**Eduardo Maçan:** não,

**Ana Lucia:** M.

**Eduardo Maçan:** não. Perfeito. Mas o que eu tô dizendo é eles não vão cobrar, tipo, se tiver dentro do plano custa 10, se estiver excedente custa 20. Cada uma delas é o mesmo valor. Eles só vão cobrar o que a gente deixou de pagar, né?

  
  

### **00:31:20**

  

**Eduardo Maçan:** Óbvio que é sei, acho que é um 80 era o que a gente já usava. Me parece ser razoável se for o caso de aumentar. não é, não é a ferramenta mais cara que a gente tem.

**Aurelio Saraiva:** É, o a gente tem um número de assentos maiores aí nessa ferramenta, tá? O ponto principal aí é que a gente tinha um volume alto, tá? Ou seja, muita gente pedia acesso e aí depois a gente descobria que eh pelo menos 30% das pessoas nunca fizeram login na plataforma, nunca acessaram, sabe? Aí, ou seja, aí eu eu liberei acesso para alguma pessoa, ela tá ocupando assento lá e assim e tava seis meses lá na plataforma e não tinha, ela nunca nem logou na na plataforma, sabe? Eu acho que eu não vejo o problema da gente talvez aumentar, né, a quantidade, né, realmente quem precisa, mas eu acho que o controle de quem precisa ainda precisa ter, porque senão a gente vai, todo mundo só vai pedindo, né? Ah, não, eu posso pedir porque daqui a 6 meses eu posso precisar usar. Não, você tem que pedir porque você precisa usar agora, né?

  
  

### **00:32:28**

  

**Ana Lucia:** É, é, é, é cerca de 18.500 que dólares esse cara a cada seis meses que a gente paga, tá? Hoje eu vou entender com compras, eu mando no nosso canal aumentando essa projeção e pra gente flexibilizar também um pouco ali a aprovação pra gente não barrar que hoje toda a aprovação desse acesso

**Ricardo Forcano Garcia:** Sì.

**Ana Lucia:** tá passa ou por mim ou pelo Mação ou pelo Thiago. E tem um ponto, não para hoje, não para agora, que eu não sei se depois vale a gente discutir, se a gente não deveria ter uma solução dessa interna, ao invés de ter esse custo. É muito comum no mercado a gente ter esse tipo de solução em house. Ela não costuma ser tão cara eh de desenvolver e dá tantos problemas, sabe? De novo, acho que para esse ano eu não sei como é que estão os roadmaps, mas talvez pro ano que vem a gente pensar em algum momento do ano que vem nas na renovação, talvez não renovar. Yeah.

**Ricardo Forcano Garcia:** M.

**Renato Zannon:** Pô, eu tava dando risada porque essa história é antiga. Eh, o próprio flagm tem uma versão open source, tá? Então, a gente pode rodar a princípio internamente, apesar de ter algumas funcionalidades que não tem na versão open source, mas enfim, como é geralmente o caso.

  
  

### **00:33:46**

  

**Renato Zannon:** A gente pode olhar para isso. Eh, só que operacionalmente não necessariamente é tão simples, tá? uma ferramenta de feiture flame, porque se torna um componente crítico, dependendo de como as features forem consumidas nas aplicações. Então assim, só só apesar isso pelo fato da gente ter que manter mais um componente que fica no critical path dentro de casa, mas também não me oponho se a gente considerar como parte, por exemplo, se tiver claro o ownership dessa ferramenta que seja em foundation, seja algum monto de engenharia, mas a gente tem que ter muito claro quem é responsável por manter historicamente a gente pega só algumas ferramentas open source e e fica sem parí

**Aurelio Saraiva:** É, complementando aí, né? Eu tô nesse exato momento, eu tô desligando uma aplicação do Flexmit local. Tô derrubando ela no núcleo ali que tá em produção. Sabe por quê? Porque a gente não tá mais usando. A gente tem todo esse projeto e e tá lá uma aplicação abandonada lá 4 anos lá rodando sem ninguém não ter mais uso, tá? Eh, mas assim, eu não vejo também da gente voltar a ter o perance, tá? Só que eu acho que tem dois universos completamente diferente aqui, tá?

  
  

### **00:34:56**

  

**Aurelio Saraiva:** Uma coisa é a gente usar o Flagmit para features como toggle, tá? Para dentro das nossas aplicações transacionais, tá? Isso eu acho que faz sentido, talvez a gente usar internamente, mas não tem como a gente, tá, na minha visão, assumir eh um processo de flag, né, de feature flag na camada de leitad form, na camada de web, sabe? onde eu preciso fazer testes AB com cliente, com flags lá diretamente lá, ou seja, a volometria mais alta, eu tenho que trabalhar com percentual, tenho que disponibilidade, eu tenho que tenho latência, eu tenho várias outras coisas envolvidas aí que eu não sei se a gente eh quer comprar essa briga, tá? Eu acho que para tangle internamente transacionar alguma coisa, mas talvez para camada de experiência eu manteria ainda o a versão paga, tá?

**Eduardo Maçan:** Eu acho que é, cara, por 18.000 000 a cada se meses.

**Ricardo Forcano Garcia:** Si, non é un costo grande. Então, en resumo, eu acho para m o máis importante, o punto do Aurelio de garantir que estamos pagando pelo uso de verdade, non? que revisar un poco esas usuarios que piden acceso luego no uso ordenar gobernar un poco.

  
  

### **00:36:20**

  

**Ricardo Forcano Garcia:** Eso es lo má importante. A partir de ahí vamos a continuar de momento por en cuanto con la ferramenta vamos a pagar podemos en paralelo esa podemos too mudar a una versa open source. Ok,

**Ana Lucia:** Tá bom?

**Ricardo Forcano Garcia:** perfetto.

**Ana Lucia:** Depois eu mando um resumo de custos, quantos sites a mais a gente deve projetar aí. E aí, fala, acho que ali com o seu time, a gente pode fazer um trabalho de a pessoa ficou um mês sem logar na ferramenta, a gente derruba.

**Ricardo Forcano Garcia:** Perfecto. Vamos, Teo,

**Thiago Goncalves:** É, eu fui antecipando aqui,

**Ricardo Forcano Garcia:** con WhatsApp.

**Thiago Goncalves:** eh, mas vou tentar fazer 5 minutos do tema, eu acho que mais para trazer visibilidade para todo mundo. E aí, talvez, eh, mas tem duas frentes que talvez não vão ser cobertas aqui, que precisa dar uma investigada lá em minuto e e ao fim eu vou pedir um um help seu, qualquer coisa, pra gente dar uma olhada, tá bom? Mas qual que é o tema aqui, tá, pessoal? O tema é a nova feature do WhatsApp, que é a possibilidade de se criar usernames, eh, sejam nós como pessoas físicas, os nossos usuários, ou seja o a gente como empresa também, tá?

  
  

### **00:37:43**

  

**Thiago Goncalves:** Então, basicamente, o que que vai ser possível fazer agora, tá? Cada cliente vai poder utilizar um um username específico, um @ a gente também como empresa vai poder ter um username nosso, então as reservas já estão acontecendo desses usernames e a partir de agosto a gente começa a ter um rollout de uma nova feature no WhatsApp. Que que é essa nova feature no WhatsApp, tá? os nossos clientes ou as pessoas ou nós como usuários do WhatsApp, nós vamos poder ocultar o nosso telefone eh quando a gente quiser entrar em contato com uma empresa ou uma pessoa e afins. Mas vou trazer pro contexto da empresa. O que que acontece nesse caso se a gente oculta o nosso telefone? Então, o Ricardo está entrando em contato nobald para Creditas. Como um cliente novo, ele vai ter a possibilidade de ocultar o telefone dele. Cada cada pessoa que entrar em contato com a gente creditas ou a gente entrar em contato com elas também agora, passa a ganhar um BS ID da e o ID da da meta, tá? que é basicamente um ID do usuário. Esse ID ele é um ID único por username e por portfólio da meta. O que que significa portfólio da meta?

  
  

### **00:39:09**

  

**Thiago Goncalves:** Significa que as contas creditas que estão no mesmo portfólio da meta, a gente vai ter um business user para cada cliente. Mas vamos supor que a conta da minuto tá num portfólio diferente. O mesmo cliente lá minuto, ele vai ter um business user ID eh diferente, tá? Pra gente fazer o cruzamento entre essas pessoas, por exemplo, a gente vai ter que cruzar por CPF, por Person ID, por outros eh mecanismos. A mesma coisa pode acontecer, por exemplo, com Autofim, que tá lá na Bitrix ainda tá não tá no ecossistema Creditas com um todo, tá? Então esse é algo que muda. Só um ponto de atenção, a gente não vai ter acesso em qual que vai ser o username do cliente. Então, MariaSilva, a gente não vai receber Maria. possível, a gente recebe o ID dela, um hash. Isso é justamente para evitar compartilhamento de contatos entre empresas e afins que a meta tá tá criando essa essa restrição. Para quem utiliza hoje a plataforma de comunicação, toda essa identificação por trás dos panos, ela vai ser transparente. Então a gente já tá fazendo alterações lá que a gente vai receber o business userid.

  
  

### **00:40:30**

  

**Thiago Goncalves:** A gente vai agregar isso nas informações que a gente já tem hoje de identificação do do indivíduo, tá? E a gente vai disponibilizar uma forma padrão de quando o cliente entrar em contato com a gente, as pessoas poderem solicitar o número ou algum tipo de confirmação de identificação. A própria Meta e a Tuío vão vão disponibilizar um botão que a gente vai poder enviar pro cliente e ele vai revelar qual que é o número dele. E aí a gente consegue fazer a identificação aqui. Mas a gente vai precisar, talvez, se o cliente não quiser falar o número dele, a gente vai precisar do CPF, uma identificação pro CPF, afins. A gente vai ter que pensar em como fazer isso. Eh, então acho que esse é o principal impacto aqui. O impacto é no inbut para quem chega a a gente e a o não compartilhamento de informações de portfólios diferente entre a meta, tá? Qual?

**Renato Zannon:** Pô, não, comentário super rápido, só a gente já falou aqui, mas esse ponto do da autenticação é super importante, tá? Então hoje a gente acaba contando implicitamente com o número que a gente recebe do WhatsApp como uma forma de autenticação, porque a gente bate o número com o que a gente tem na base.

  
  

### **00:41:44**

  

**Renato Zannon:** Eh, a partir do momento que a gente não tem informação direta do número verificada pelo WhatsApp, a gente tem que ter algum meio alternativo de saber que o cliente que tá entrando, a pessoa que tá entrando em contato é o cliente de fato, tá? Então, eh, só perguntar o CPF, por exemplo, não adianta, porque eu posso ir lá e falar o CPF do Thago. Então, a gente tem vai explorar um pouco melhor ainda com o time de communication como a gente pode fazer esses meios de

**Thiago Goncalves:** Sim.

**Renato Zannon:** autenticação. Eh, a gente ainda tem, por exemplo, a possibilidade da gente enviar um uma mensagem com um código que viria provavelmente separada, né? Porque se tem uma mensagem de de autenticação para verificar que a pessoa que tá falando com a gente é de fato cliente. Mas enfim, o IX aí fica meio estranho.

**Thiago Goncalves:** É, a gente vai ter que pensar um pouco nesse cenário de autenticação. Concordo 100%. Eh, principalmente para quem não, quem quiser revelar hoje o número de telefone via esse botão da meta, ele vai, vai, ele vai garantir que é o número que a pessoa tá ligando e afins, igual a gente faz hoje, tendo o número.

  
  

### **00:42:41**

  

**Thiago Goncalves:** Mas quem não quiser fazer isso, ser via CPFs e afins, a gente vai ter que pensar em como fazer isso, tá? com o time de trust. Inclusive, eu acho que a gente precisa discutir isso de uma maneira mais

**Ricardo Forcano Garcia:** Так. Yeah.

**Thiago Goncalves:** abrangente.

**Eduardo Maçan:** Mas a gente tem como saber se a pessoa tá compartilhando com a gente ou não, tipo alguma flag, alguma coisa ali na interação,

**Thiago Goncalves:** Tem, tem,

**Eduardo Maçan:** né?

**Thiago Goncalves:** é tipo um via CTA lá deles mesmo se ela compartilhou ou não.

**Eduardo Maçan:** De repente,

**Thiago Goncalves:** Na verdade, a gente já tá recebendo o o que vai acontecer é que a gente não vai receber da meta o número de telefone, vai vir como um número vazio. alguma coisa assim,

**Eduardo Maçan:** Então, de repente a gente vai ter que fazer assim,

**Thiago Goncalves:** tá?

**Eduardo Maçan:** para continuar a partir daqui, você precisa compartilhar seu número com a gente e mostrar o botãozinho de novo, né?

**Thiago Goncalves:** É,

**Eduardo Maçan:** Sì.

**Thiago Goncalves:** é que mesmo só compartilhando o número, eu ainda acho que aqui tem uma oportunidade de melhorar o nosso processo, né?

  
  

### **00:43:21**

  

**Thiago Goncalves:** Mesmo só compartilhando número hoje já é um processo que eu acho que não garante muito que é aquela pessoa que tá falando, né? Valeu, Aurel.

**Aurelio Saraiva:** Não, eu ia comentar esse ponto aí do da identificação do cliente, né, e autenticação, né, eh, não é um problema só desse caso agora de username aqui. aqui, tá? Mas eh a ausência da gente não ter o mecanismo de autenticação na camada de chat, tá? Vai ser um gargalo pra gente expandir agentes, né? Tipo, a gente vai começar a se limitar a o que que a gente pode fazer com os agentes, né? Ou seja, os agentes vão ficar só consultores, né, de tirar dúvida com o cliente, mas a hora que eu quiser assinar um contrato, fazer um desembolso, começar a operacionalizar outras features com o cliente, né? Eh, sem uma autenticação, a gente a gente vai esbarrar num blocker aqui, tá? Então, eu acho que é um ponto crítico pra gente tentar resolver o quanto antes, né? Eh, pra gente escalar,

**Ricardo Forcano Garcia:** Sì,

**Thiago Goncalves:** Concordo.

**Ricardo Forcano Garcia:** eu concordo que o tema máis importante é ese,

  
  

### **00:44:20**

  

**Aurelio Saraiva:** né?

**Thiago Goncalves:** Ja.

**Ricardo Forcano Garcia:** no de autenticação non sei se entendí ben a resposta Tiago, eh, porque si a gente pide ao cliente que compartil o número a través de entendo que a través da propia plataforma de meta podemos garantir que o número é o número certo, então tornamos de volta ter a mesma auténtica que a gente tinha antes, não é? Simplemente que temos que pedir ese paso adicional, não?

**Thiago Goncalves:** É, é que na verdade aqui a gente vai ter que eh a gente pode aproveitar essa oportunidade para melhorar o que o Aurel trouxe de autenticação, porque hoje a gente faz essa make autenticação, a a gente assume que é aquela pessoa só atende o telefone dela. E aí geralmente é o time comercial que vai fazer algum processo de tentar garantir que é aquela pessoa ou algo ou algo do tipo. Esse já é um tema que eu e a na Lua a gente já até discutiu, mas hoje a gente não tem um processo padrão nem na operação de como fazer essa autenticação. Salvo engano, eles pedem alguns dados e afins, mas é um processo bem simplificado assim. Então,

**Ricardo Forcano Garcia:** Então toda a crise é una oportunidade,

**Thiago Goncalves:** exato,

**Ricardo Forcano Garcia:** no então esta pequeña crise vamos a tomar como oportunid para repensar un poco

  
  

### **00:45:34**

  

**Thiago Goncalves:** exato,

**Ricardo Forcano Garcia:** iso, porque é un

**Thiago Goncalves:** sim, sim. Esse é um tema que a Ana Lu,

**Ricardo Forcano Garcia:** Sì.

**Thiago Goncalves:** a gente já conversou no passado, né, Lora, sobre como fazer autenticação via chamadas e afins.

**Ana Lucia:** É, e a gente já tá com esse problema lá em cartão nesse momento,

**Thiago Goncalves:** Eh,

**Ana Lucia:** né? Cartão de crédito.

**Thiago Goncalves:** é um bom

**Ana Lucia:** A gente já ali já precisa identificar que a pessoa é lá mesma.

**Thiago Goncalves:** ponto.

**Ana Lucia:** que eu entendi, o teu time ali de communication tá dando umas uns imbromation,

**Thiago Goncalves:** um jeito.

**Ana Lucia:** tá dando um jeito, mas o cenário ideal que a gente discutia antes até de passar trush pro maçã era

**Thiago Goncalves:** É,

**Ana Lucia:** que trush deveria ter um fluxo a ser usado por todos os canais, né, de autenticação da dessas pessoas aí, né?

**Thiago Goncalves:** mas

**Ricardo Forcano Garcia:** que dearlos e continuen con timago.

**Thiago Goncalves:** tá bom, tá bom.

**Ricardo Forcano Garcia:** Ja.

**Thiago Goncalves:** Aí aqui, só para para continuar, pessoal, o que que muda paraa gente aqui do do ponto de vista aí aí eu acho que tem eu tenho algumas dúvidas em relação, por exemplo, a gente tá preparando lá em Comunication como receber esse esse ID, armazenar, fazer identificação lá no indivíduos, lidar com isso, né?

  
  

### **00:46:53**

  

**Thiago Goncalves:** Mas a minuto a gente ainda não migrou 100% do fluxo, correto? Ô Marcã, se eu não me engano, a gente tá no processo de migrar agora.

**Eduardo Maçan:** processo.

**Thiago Goncalves:** É, e aí assim, sendo bem honesto, eu não sei o quanto vale gastar tempo ali, eu só assumi que no embalde a gente talvez nem sei qual é o volume de embalde que vocês têm seguro, se vocês precisam fazer alguma coisa só acelerar a migração. Mas eu confesso que auto fim para mim é um universo ali que é um pouco mais à parte por causa da Bitrix. Aí eu não sei como como eles estão liderando ali com isso. Eu envolvi já o Carlos ali, mas eu ainda não tive muito um retorno. É, e não sei se vocês em engenharia tem um pouco de visibilidade de como que vai funcionar isso na prática, porque lá é um ecossistema completamente diferente mesmo, né?

**Eduardo Maçan:** Eu Eu preciso checar. Eu tô confuso aqui nas minhas memórias se a Bírix também usava tu por baixo dos planos ou se eles têm um número separado lá.

**Thiago Goncalves:** Não sei te dizer

**Eduardo Maçan:** É, pois é.

**Thiago Goncalves:** também,

  
  

### **00:47:52**

  

**Eduardo Maçan:** Eu eu eu já eu tô com minha memória tá me traindo aqui. Não lembro qual dessas duas é verdadeira. Eu vou checar com o Carlos também, se for o caso.

**Thiago Goncalves:** pô. Eu amanhã tenho uma reunião com eles lá. Eu pedi pro pessoal tocar nesse nesse tópico, mas pelo menos para alguém tá olhando lá. E assim de novo, eu acho que o impacto aqui é no balde. Talvez lá nem tenha embalde, não sei se tem impacto. Eh, mas de qualquer maneira a gente e se lá tiver num portfólio diferente, a gente não consegue conectar os clientes. O que que muda pra gente eh no no cliente novo que tá chegando aí? Pode ter alguns impactos. Ontem a gente fez uma reunião com o negócio para alinhar ali possíveis impactos e afins. E aqui o que que vai existir também, vou pular aqui, é que a gente como creditas a gente vai poder ter as nossas os nossos arrobas. Então, @creditas, @creditas, acreditas benefícios e afins. E o que a gente discutiu ontem, mas só para est todo mundo a par, é que essa é uma discussão sobre marca e sobre como as pessoas vão encontrar acreditas dentro do WhatsApp, porque a meta tá evoluindo o ecossistema deles para eles não só monetizar via troca de mensagens igual é hoje, mas eles também monetizar por search.

  
  

### **00:49:02**

  

**Thiago Goncalves:** Então vai ter barra de busca, você vai conseguir encontrar as empresas lá dentro, você vai conseguir falar direto com as empresas sem ter nenhum contato lá e afins.

**Eduardo Maçan:** Eu

**Thiago Goncalves:** Então tem algumas questões ali de quando a meta tiver disponibilizando também a gente vai ter que pensar aqui numa fila de atendimento para esse creditas, esse @acreditas, se isso vai cair tipo num CX e CX vai direcionar, se vai ter um agente, sei lá o que, sabe? Mas vai ser um, eles querem ganhar uma grana aí com busca com ads, no futuro talvez integrações com Instagram e outras plataformas, beleza?

**Eduardo Maçan:** Eu

**Thiago Goncalves:** Mas queria só trazer a visibilidade para vocês da das mudanças aí.

**Eduardo Maçan:** perguntei lá pro pro Vander se conhece de cabo a rabo a integração. Qualquer coisa eu respondo na

**Thiago Goncalves:** Por

**Eduardo Maçan:** C.

**Thiago Goncalves:** beleza?

**Fabricia Doria:** Pessoal, só confirmando, o offsite ficou para 31 de agosto,

**Aurelio Saraiva:** Sim,

**Fabricia Doria:** né?

**Aurelio Saraiva:** começaram na segunda-feira, tá? Antes era domingo, agora

**Thiago Goncalves:** É, e o outro tópico era metabase aqui,

  
  

### **00:50:09**

  

**Aurelio Saraiva:** segunda.

**Thiago Goncalves:** mas eu na Lu a gente tá conversando e não sei se a gente tem todas as informações aqui eh agora, mas posso trazer um overview de algumas informações que que a gente conseguiu daquela planilha que a gente começou a analisar na Lu. Quer que eu entro nesse tópico?

**Aurelio Saraiva:** Vamos desligar metab, gente.

**Ana Lucia:** Não, acho que é legal só socializar, principalmente Aurélios Anão, que de repente podem saber de alguma coisa que nós estamos

**Thiago Goncalves:** Estamos na estamos na missão tentando

**Ana Lucia:** esquecendo.

**Thiago Goncalves:** matar,

**Ana Lucia:** Missão HIP metabas.

**Thiago Goncalves:** mas aqui é eh repiment.

**Ana Lucia:** M.

**Thiago Goncalves:** Acho que de modo geral, tá? O que que bom? A Nalu puxou uma discussão na semana passada que a gente já tava falando já há algum tempo. Originalmente o foco era em algumas questões de engenharia que talvez precisaria do metabase para para colocar alguns agentes e afim. a gente entendeu lá que isso não necessariamente é é uma necessidade. Dá pra gente bypassar e nem nascer esse fluxo no metabase. Não faz sentido.

  
  

### **00:51:16**

  

**Thiago Goncalves:** Então esse ponto tava conseguimos endereçar. E aí a gente puxou o negócio para entender como a galera tava usando o metabase pra gente entender, cara, o que que já dá pra gente migrar, porque parte da do ecossistema de dados já evoluiu, eh, e a gente já consegue migrar. Então, a gente teve um BOPE, a galera já começou a migrar no BOPE mesmo, então o pessoal já migrou diversos fluxos lá pro pro nosso ecossistema, mas ficaram alguns fluxos. No final, se eu não me engano, acho que tem 30, 40 fluxos lá que eles colocaram como fluxos importantes. Eu, cara, eu duvido que tenha 40 fluxos tão relevantes lá, assim, sendo bem honesto, a gente deveria estressar mais isso, mas é o que eles colocaram na planilha. E aí, de modo geral, da análise ainda meio que prematura que que a gente fez, eh, a gente tem quatro 21 processos que eles trouxeram que precisariam estar isolados dentro da SCD, então que são processos isolados. Aí a minha dúvida ali foi esses processos eles precisam ser isolados, estar dentro da SCD ou a gente precisa ter um ambiente isolado eh com essas informações?

  
  

### **00:52:33**

  

**Thiago Goncalves:** Tipo, eu posso ter um ambiente completamente isolado dentro da fintec com ecossistema lá de dados, por exemplo, e ele pode ficar eh apartado com red shift serv. A gente não sabe juridicamente se isso pode ou não, tá? Então essa a gente tá

**Ana Lucia:** Eu só conheço um

**Thiago Goncalves:** falando, então essa é uma boa pergunta.

**Aurelio Saraiva:** A gente a gente tem três,

**Ana Lucia:** Zão.

**Thiago Goncalves:** Agora, agora que você fez essa pergunta,

**Aurelio Saraiva:** então

**Thiago Goncalves:** eu comecei a ficar preocupado,

**Ana Lucia:** Na minha cabeça tudo era um só,

**Aurelio Saraiva:** tá

**Thiago Goncalves:** mais preocupado,

**Ana Lucia:** tá?

**Renato Zannon:** Porque eu sei que tem um de benefícios e um da SCD.

**Aurelio Saraiva:** é não tem mais é mais um,

**Renato Zannon:** Agora falou,

**Ana Lucia:** É a mesma coisa,

**Renato Zannon:** tem três.

**Aurelio Saraiva:** tá?

**Ana Lucia:** não é?

**Aurelio Saraiva:** Eh,

**Ana Lucia:** Que assim,

**Aurelio Saraiva:** eu tô

**Ana Lucia:** na minha cabeça é Metabase tá associado a SCD.

**Aurelio Saraiva:** fazendo

**Ana Lucia:** E esse CD tem três produtos lá dentro, na verdade toda nosso banking, cartão de benefícios e antecipo. Na minha cabeça era isso.

  
  

### **00:53:23**

  

**Ana Lucia:** E não que a gente tinha tipo três instâncias de metabase.

**Aurelio Saraiva:** eh isso aí. Eu tô fazendo, tava até ros aluna, mas assim, eu tava fazendo um catálogo, inventário de todo o ecossistema aqui, tá? e descobrindo coisas que não estavam na visibilidade de ninguém, sabe? E assim, tem três metabase. Tem o metabase de BP, o metabas de Creditas Metabase e tem o Metabase Metabase, tá? Ou seja, a gente tem três instâncias de rodando. Se tá todas em oso, eu não sei, eu não cheguei a olhar todas elas ainda, tá? Mas assim, a gente tem três instâncias hoje do metabase rodando,

**Thiago Goncalves:** M.

**Aurelio Saraiva:** tá? E aí sobre o ponto ali do isolamento, tá? Eh, assim, o existe uma instância metabas que se conecta aos bancos de dados diretamente da ECD pelo fato de não estar disponível no headshift, né? Então, eh, tem algumas questões nesse desse cenário aí, tá? Que aí sim é realmente eu acho complicado, né? A gente talvez eh disponibilizar, por exemplo, dados do banquim, né?

  
  

### **00:54:29**

  

**Aurelio Saraiva:** eh ou outras estruturas dentro da da fintec, né, sendo que o nosso processo de governança de acesso é ruim ainda, né, aos dados, né, a gente cria uma tabela lá a partir de uma outra e libera dados e ninguém mais perde,

**Thiago Goncalves:** Uhum.

**Aurelio Saraiva:** todo mundo perde rastreabilidade da onde que ela surgiu, né?

**Thiago Goncalves:** Sim. Vai

**Ana Lucia:** Eu só ia reforçar que a menos que a gente puxe a Camila e ela traga qualquer informação diferente. Eu entendo que todos os dados que completem scd precisam ficar restritos dentro da scd em termos de info. É aquele ponto que eu falei, o risco é inclusive de auditoria. Se a gente começa a ter a mesma infra compartilhada com coisas de fintec e scd, a gente passa a correr o risco de bater uma auditoria, bater o bassenho e falar: "Bom, como o ambiente é compartilhado, eu vou auditar tudo", né?

**Fabricia Doria:** É isso que acontece.

**Ana Lucia:** E aí tem uma questão de dados que em teoria a SCD pode ter acesso a dados da Fintec, mas a Fintec não poderia ter acesso a dados da SCD, diz a teoria.

**Thiago Goncalves:** É, sim.

**Ana Lucia:** Amen.

**Thiago Goncalves:** Mas em tese, mesmo mesmo se a gente tivesse a restrição, acho que em tese colocar lá um servess pra galera não seria um negócio tão complexo também na SD.

  
  

### **00:55:50**

  

**Thiago Goncalves:** Lógico que é mais esforço do que eh no no na fintec que a gente já tem tudo estruturado, mas lá não é um um esforço gigante. Eu acho que o ponto da análise que a gente tá tá entendendo e é até um ponto que eu queria avaliar com vocês, que eu acho que esse que é o interessante, é a maioria dos casos de uso me parece muito um negócio que a gente resolveu incrédito com backoffice, pelo menos nas discussões que eu tô tendo lá de de de backoffice da IA Factor, né? O um dos principais usos deles é para eles, tipo assim, estão acompanhando lá desembolso e é eles eles usam para descobrir onde que o processo travou, onde que a fila travou. para eles ir lá entrar, intervir e fazer o atendimento. O que me parece muito uma feature de backoffice que a gente tem, por exemplo, sei lá, nos processos de crédito que estão na esteira e aí descobre onde que tá travado e afins a pessoa entra lá para intervir. Muito parecido com a discussão que a gente tá tendo lá de backoffice com com IA. Então, a minha a minha dúvida, o que eu tava pensando é talvez a gente, ao invés da gente tentar migrar tudo para pro analítico, a gente fazer uma mini squad ou duas, três pessoas aí, uma de engenharia, dados e afins e a gente tentar evoluir lá dentro de backoffice mesmo, o que for de, tipo, uma frente de backoffice.

  
  

### **00:57:28**

  

**Thiago Goncalves:** Aí eu não sei se seria possível por causa dessa questão do scd e tudo mais, mas eh mas me parece que não seria talvez um esforço gigantesco pra gente também já disponibilizar isso como como uma featuro, né?

**Renato Zannon:** que aqui eu coloco aquele aquele mesmo estíico do papo do data do Dog.

**Thiago Goncalves:** Ah, em gestão real

**Renato Zannon:** Na real é não só em gestão real time,

**Thiago Goncalves:** time.

**Renato Zannon:** que é primeiro eu não vou querer ter uma aplicação mesmo de backofice apontando pro headshift, certo? Então eu eu vou ter o eu vou ter que ter outra base hoje. A alternativa que tem isso é a própria base transacional da aplicação. E tudo que iniciou isso foram queres que estavam levando mais de um minuto para rodar na base transacional da aplicação, ou seja, não tava rodando. Eh, e aí minha minha preocupação é esse, cara, a gente não tem muita alternativa entre esses dois, tá? ou é analítico ou é transacional no nível da aplicação.

**Thiago Goncalves:** Так.

**Renato Zannon:** A gente até pode colocar um TIB para, sei lá, fazer uma denormalização, criar umas views, etc. Mas, eh, eu, eu sinto falta de algo intermediário aí pra gente construir essas funcionalidades de fila.

  
  

### **00:58:44**

  

**Renato Zannon:** Às vezes há coisas um pouco mais analíticas, mas que não chegam a ponto de precisar do headshift.

**Thiago Goncalves:** Sim, que pode ser que e esse time, por exemplo, poderia justamente tentar focar em, tipo, ao invés de usar a solução que a gente tem hoje, acelerar alguma outra solução. Tudo bem que, por exemplo, a gente tá discutindo lá do ITB Xaps que vai ter provavelmente tudo isso também que resolve. Aí seria uma questão de aguardar, é uma um caminho aí também pra gente, mas esses, por exemplo, do processo de atendimento hoje, como que a gente resolve isso em backoffice? Ou a gente não tem nenhuma seleução disso em backoffice?

**Ana Lucia:** Não resolve. Não resolve.

**Thiago Goncalves:** Ah,

**Ana Lucia:** Por isso que eles têm esses controles

**Thiago Goncalves:** eu achei que backf, tá? Entendi.

**Ana Lucia:** todos.

**Thiago Goncalves:** Eu achei que a gente tinha em backofice, a gente tava fazendo um acompanhamento lá

**Ana Lucia:** E só pra gente lembrar, são backoffses diferentes, né? porque eh tem o backsite de alto, backf consignado. Eh, e quando a gente fala do produto de antecipo e do cartão de benefícios,

**Renato Zannon:** Ка

  
  

### **00:59:47**

  

**Ana Lucia:** sei nem se dá para chamar muito do de BOPS que a gente tem ali. Eu eu não sei, ti se uma squad, um time para focar nisso vai parar de pé pelo volume de coisas que a gente tem agora. Eu acho que talvez o que valha mais é o que a gente tinha começado. Tem a tem a lista. Agora acho que assim, a gente tem que voltar e entender essa lista. esmiçar o que que é analítico e o que que é aplicação e etc. E eu acho que a gente vai acabar distribuindo em alguns times.

**Thiago Goncalves:** Sì.

**Ana Lucia:** Então tem um time de HRTEC que tá mexendo em cartão de benefícios. Talvez tenha alguma coisa que eles estimem um esforço baixo e que consegue. Alguma outra coisa talvez não.

**Aurelio Saraiva:** É, o um ponto que eu tenho de preocupação, né? É, é como que os times vão saber a diferença entre o que deveria estar no headshift, um analítico e o que que deveria est sendo nesse contexto intermediário, né? Eh, me preocupa não ter muito claro isso e aí a gente começar evoluir, por exemplo, ferramentas de backoffice com gráficos, né? Eh, e outras informações, queres complexa, consultando várias IPIs, fazendo agregação, né?

  
  

### **01:00:58**

  

**Aurelio Saraiva:** Porque negócio pediu um gráfico diferente ali na no painel, né? E o time vai fazer, sabe? Pouca gente acaba questionando. Então existe uma linha tênua aí, né, de como é que a gente garante que a gente não tá transformando o backofice num analítico, tá? Então é um bom ponto pra gente pensar

**Thiago Goncalves:** Sim, sim. Ah,

**Aurelio Saraiva:** aí.

**Thiago Goncalves:** eu eu acho que a solução é, tô apostando em apps aqui, mas eh mas eu acho que essa análise do que tem hoje, Aurélio, eu não sinto que a gente tem que deixar com o negócio ali para fazer essa análise, tá? Eu acho que na verdade a gente que tem que fazer essa análise, que é o que a gente tá capturando lá com eles todas na cidade. Mas eu entendi também aqui que tem um ponto além, né? Depois que a gente começar a fazer isso, por exemplo, em backof alguma coisa,

**Aurelio Saraiva:** Uhum.

**Thiago Goncalves:** isso começar a evoluir naturalmente para pros tópicos se misturarem

**Aurelio Saraiva:** É isso, é que enquanto que enquanto a gente tá focado na migração, fazendo o processo,

  
  

### **01:01:52**

  

**Thiago Goncalves:** demais.

**Aurelio Saraiva:** tudo funciona e tá todo mundo alinhado, né? Passou seis meses que o projeto foi entregue assim, né? Eh, a evolução segue de forma orgânica, né? E e aí é como é que isso não vira um Frankstein,

**Thiago Goncalves:** Sim,

**Aurelio Saraiva:** né?

**Thiago Goncalves:** sim.

**Ana Lucia:** Mas eu acho, se eu puder dar uma sugestão, acho que vamos olhar depois esse material do pessoal e talvez a gente precise de um forum senior com menos pessoas,

**Thiago Goncalves:** Ah,

**Ana Lucia:** tipo steing.

**Thiago Goncalves:** não. Que aquele que aquele lá daquele lá que não.

**Ana Lucia:** Aquele foi Deus me livre.

**Thiago Goncalves:** Sim,

**Ana Lucia:** Não, não,

**Thiago Goncalves:** com certeza.

**Ana Lucia:** bastante que eu digo meio que a gente mesmo, Stetir Comir para falar sobre isso e a gente quando chegar pros times para falar o que vai

**Thiago Goncalves:** Sim, sim,

**Ana Lucia:** para onde já chegar com a com direcionamento, entendeu?

**Thiago Goncalves:** sim. Concordo.

**Ana Lucia:** Tá bom,

**Thiago Goncalves:** Concordo.

**Ana Lucia:** eu vou precisar ir lá. Valeu, gente. Beijo. Tchau. Tchau.

**Aurelio Saraiva:** Olha,

**Thiago Goncalves:** Beleza.

**Renato Zannon:** Valeu,

**Aurelio Saraiva:** Thaago, parece que o metabase aqui não tem tráfego nenhum,

**Thiago Goncalves:** Falou.

**Aurelio Saraiva:** tá?

**Fabricia Doria:** Ja.

**Aurelio Saraiva:** Eu vou derrubar ele para ver se caidente

**Thiago Goncalves:** É, cara, pelo amor de Deus. Eu tô querendo matar essa cabeça,

**Aurelio Saraiva:** amanhã.

**Thiago Goncalves:** eu não consigo. Ah, toda vez que Ah, que raiva, cara. É igual você falou,

**Aurelio Saraiva:** Não, eu assim não,

**Thiago Goncalves:** né?

**Aurelio Saraiva:** eu vi o eu vi o problema ali, né? Eh, então vou parar

  
  

### **A transcrição foi encerrada após 01:03:09**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr