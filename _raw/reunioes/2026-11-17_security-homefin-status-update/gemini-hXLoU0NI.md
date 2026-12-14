# **ð Observações**  

 nov. 17, 2026

## **Security HomeFin - status update**

convidado [Lya Fantoni Oliveira](mailto:lya.fantoni@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Daniel Ricci](mailto:daniel.ricci@creditas.com.br) [Heron Ghellere Slovinski](mailto:heron.slovinski@creditas.com) [Leandro Varella Tocachelis](mailto:leandro.tocachelis@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com) [Thyago Ranzula Nemeth](mailto:thyago.nemeth@creditas.com) [Lucas Roberto De Souza Silva](mailto:lucas.roberto@creditas.com) [Fonseca](mailto:mateus.fonseca@creditas.com) [Willian Dos Reis](mailto:willian.reis@creditas.com) [Matheus Albarello](mailto:matheus.albarello@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com) [~~Eduardo Maçan~~](mailto:eduardo.macan@creditas.com)

Anexos [Security HomeFin - status update](https://calendar.google.com/calendar/event?eid=Z2poNXBwZGg3NTZjbXJ2cXMxYzhoYzRrdXMgbHlhLmZhbnRvbmlAY3JlZGl0YXMuY29t) [Anotações do Gemini](https://docs.google.com/document/d/1GPFLRa5ACfDzKAGDM623UBxDxr-RSBB1ctZASmxuOOo/edit?usp=meet_tnfm_calendar)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1iceZwk0-E6L63QOkzGLstRl9NU0bK0JOs2ahXLoU0NI/edit?usp=drive_web&tab=t.uh702ct1ytdn) 

  
  

### **Resumo**

Revisão de incidentes debateu segurança de dados e correções de código com foco na mitigação de riscos  
  
**Gestão de incidentes e vulnerabilidades**  
Quedas de sistemas revelaram dificuldades no rastreamento de atacantes devido a limitações técnicas e legais. Equipe descartou a remoção de ex-tripulantes e optou por um reset geral de senhas.  
  
**Correções críticas e base de código**  
Falhas graves de autorização foram identificadas na base de código, exigindo correções urgentes antes do sistema voltar ao ar. Novas mitigações de borda serão compartilhadas para acelerar o processo.  
  
**Organização da jornada noturna**  
Equipe equilibrou a urgência da crise com o descanso dos participantes para evitar exaustão. Profissionais foram liberados para retornar mais cedo enquanto outros finalizaram pendências imediatas.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Correção de novas vulnerabilidades críticas** A inclusão das novas vulnerabilidades críticas descobertas pelo time de infosec no plano de correção imediato ficou dependente da consolidação da análise de risco.

  

## **Alinhada**

  - **Adoção de reset geral de senhas** O grupo concordou em rejeitar a remoção temporária de ex-tripulantes e optar por forçar um reset geral de senhas para mitigar riscos.
  - **Remoção de leads do atacante** Ficou alinhado que Heron será responsável por remover os leads criados pelo atacante no banco do Casas.
  - **Ajuste de consultas parametrizadas** Thyago assumiu a realização das consultas parametrizadas no Casas Backend como tarefa em andamento.

  
  

### **Próximas etapas**

  - \[Lya Fantoni Oliveira\] Acionar Segredos: Acionar os 3 segredos dos clientes do crédito Integrations.
  - \[Heron Ghellere Slovinski\] Remover Leads: Remover os leads criados pelo atacante no banco de dados do CAS.
  - \[Thyago Ranzula Nemeth\] Parametrizar Consultas: Ajustar as consultas do Backend do Casas para o formato parametrizado.
  - \[Renato Zannon\] Consolidar Vulnerabilidades: Finalizar a consolidação de novas vulnerabilidades críticas da base de código. Compartilhar a lista completa com a equipe.
  - \[Leandro Varella Tocachelis\] Avisar Gestores: Notificar Maçã e Daniel sobre o conteúdo e a situação atual do incidente.
  - \[Renato Zannon\] Analisar Mitigação: Realizar análise para implementação de bloqueios de segurança na borda.
  - \[Thyago Ranzula Nemeth\] Preparar Correções: Desenvolver os artefatos de correção para as falhas de injeção de SQL.

  
  

### **Detalhes**

**Dificuldades na Gestão de Incidentes e Rastreamento de Ataques**: A reunião aborda a complexidade de lidar com quedas de sistemas e a dificuldade de rastrear atacantes ([00:00:21](https://docs.google.com/document/d/1iceZwk0-E6L63QOkzGLstRl9NU0bK0JOs2ahXLoU0NI/edit?ouid=108913238464406425154#heading=h.ii4b2hk2neyp)). Leandro Varella Tocachelis relata a angústia de atuar em um cargo de gestão pela primeira vez em comparação com a atuação técnica direta ([00:02:28](https://docs.google.com/document/d/1iceZwk0-E6L63QOkzGLstRl9NU0bK0JOs2ahXLoU0NI/edit?ouid=108913238464406425154#heading=h.e6t6p9tr3502)). Renato Zannon explica que os atacantes utilizam mecanismos avançados para ocultar suas localizações e que o rastreamento exigiria uma investigação policial formal com danos demonstráveis, o que muitas vezes inviabiliza a ação jurídica imediata. O consenso é reconhecer a gravidade da invasão e a limitação técnica e legal para rastreamento direto dos criminosos ([00:03:15](https://docs.google.com/document/d/1iceZwk0-E6L63QOkzGLstRl9NU0bK0JOs2ahXLoU0NI/edit?ouid=108913238464406425154#heading=h.13upqbez9f5e)).

-----

**Discussão sobre a Remoção Temporária de Ex-Tripulantes**: Andre Da Silva Cardoso sugere remover temporariamente os ex-tripulantes do banco de dados para evitar que sejam vetores de ataque durante o incidente ([00:04:24](https://docs.google.com/document/d/1iceZwk0-E6L63QOkzGLstRl9NU0bK0JOs2ahXLoU0NI/edit?ouid=108913238464406425154#heading=h.71o8qwyj95g8)). Lya Fantoni Oliveira aponta que remover e recriar acessos geraria caos devido a configurações específicas da intranet, mas se dispõe a separar a lista caso necessário ([00:05:17](https://docs.google.com/document/d/1iceZwk0-E6L63QOkzGLstRl9NU0bK0JOs2ahXLoU0NI/edit?ouid=108913238464406425154#heading=h.mg4lvcgor96j)). Renato Zannon e Heron Ghellere Slovinski ponderam que usuários desativados já não possuem acesso e que o esforço operacional de reconfiguração traria mais problemas do que soluções. A decisão consensual é descartar a remoção dos ex-tripulantes e optar por um reset geral de senhas para mitigar riscos ([00:06:10](https://docs.google.com/document/d/1iceZwk0-E6L63QOkzGLstRl9NU0bK0JOs2ahXLoU0NI/edit?ouid=108913238464406425154#heading=h.iaeg8ixop5m6)).

-----

**Acompanhamento do Checklist de Resposta a Incidentes**: A equipe revisa o andamento das tarefas imediatas de segurança após a invasão. Lya Fantoni Oliveira conduz a checagem, confirmando que o bloqueio de domínios e a troca de senha do MySQL foram concluídos ([00:07:03](https://docs.google.com/document/d/1iceZwk0-E6L63QOkzGLstRl9NU0bK0JOs2ahXLoU0NI/edit?ouid=108913238464406425154#heading=h.on0v9iinvncv)). Thyago Ranzula Nemeth relata que a rotação dos PINs de clientes estava pendente devido a um bloqueio no banco de dados, mas o problema foi corrigido e a tarefa finalizada ([00:08:12](https://docs.google.com/document/d/1iceZwk0-E6L63QOkzGLstRl9NU0bK0JOs2ahXLoU0NI/edit?ouid=108913238464406425154#heading=h.82qoywc9rlbg)) ([00:12:24](https://docs.google.com/document/d/1iceZwk0-E6L63QOkzGLstRl9NU0bK0JOs2ahXLoU0NI/edit?ouid=108913238464406425154#heading=h.ghhejnd9p9c0)). Fonseca informa que o reset de senhas da intranet, Grafana e WordPress está em andamento no workspace para evitar o reuso de credenciais. Heron Ghellere Slovinski assume a remoção dos leads criados pelo atacante no banco de dados do Casas ([00:09:43](https://docs.google.com/document/d/1iceZwk0-E6L63QOkzGLstRl9NU0bK0JOs2ahXLoU0NI/edit?ouid=108913238464406425154#heading=h.gabzvts2q35u)). Thyago Ranzula Nemeth está encarregado das consultas parametrizadas no backend do Casas, identificadas como uma tarefa demorada ([00:11:04](https://docs.google.com/document/d/1iceZwk0-E6L63QOkzGLstRl9NU0bK0JOs2ahXLoU0NI/edit?ouid=108913238464406425154#heading=h.e3tf3x8n8ilq)). Lucas Roberto De Souza Silva confirma a conclusão da restrição, expiração e limites de PIN ([00:12:24](https://docs.google.com/document/d/1iceZwk0-E6L63QOkzGLstRl9NU0bK0JOs2ahXLoU0NI/edit?ouid=108913238464406425154#heading=h.ghhejnd9p9c0)).

-----

**Identificação de Novas Vulnerabilidades Críticas na Base de Código**: Renato Zannon relata que o time de segurança da informação (Infossec) identificou vulnerabilidades graves adicionais na base de código, como falhas de autorização e execução remota de código. Renato Zannon defende que essas falhas críticas devem ser corrigidas antes de recolocar o sistema no ar, independentemente da migração em andamento do frontend para a plataforma da Creditas ([00:14:29](https://docs.google.com/document/d/1iceZwk0-E6L63QOkzGLstRl9NU0bK0JOs2ahXLoU0NI/edit?ouid=108913238464406425154#heading=h.2sykgwwhq357)). Andre Da Silva Cardoso questiona o investimento no backend frente à migração quase concluída do frontend ([00:15:38](https://docs.google.com/document/d/1iceZwk0-E6L63QOkzGLstRl9NU0bK0JOs2ahXLoU0NI/edit?ouid=108913238464406425154#heading=h.a2wpsw8m3w1d)). Renato Zannon argumenta que ignorar as falhas representa um risco alto dado o perfil sofisticado do atacante, embora admita que a decisão depende de ponderar o custo de permanecer offline versus o risco de um novo ataque ([00:16:29](https://docs.google.com/document/d/1iceZwk0-E6L63QOkzGLstRl9NU0bK0JOs2ahXLoU0NI/edit?ouid=108913238464406425154#heading=h.61h9mq6jgagq)). A equipe decide consolidar e adicionar as novas correções à planilha de controle após a análise completa ([00:17:25](https://docs.google.com/document/d/1iceZwk0-E6L63QOkzGLstRl9NU0bK0JOs2ahXLoU0NI/edit?ouid=108913238464406425154#heading=h.z4qgfmh0ir6)).

-----

**Organização da Jornada de Trabalho e Distribuição de Tarefas Noturnas**: A equipe discute o equilíbrio entre a urgência da crise e o bem-estar dos participantes para evitar exaustão. Andre Da Silva Cardoso reforça que as horas extras serão contabilizadas e que ninguém é obrigado a trabalhar até altas horas da madrugada, embora o ideal seja avançar o máximo possível ([00:17:59](https://docs.google.com/document/d/1iceZwk0-E6L63QOkzGLstRl9NU0bK0JOs2ahXLoU0NI/edit?ouid=108913238464406425154#heading=h.20q0wzyellu)). Leandro Varella Tocachelis concorda que jornadas excessivas prejudicam a produtividade do dia seguinte ([00:20:03](https://docs.google.com/document/d/1iceZwk0-E6L63QOkzGLstRl9NU0bK0JOs2ahXLoU0NI/edit?ouid=108913238464406425154#heading=h.q2gipzqojl03)). Lya Fantoni Oliveira propõe liberar Lucas Roberto De Souza Silva para descansar e retornar mais cedo no dia seguinte, enquanto Thyago Ranzula Nemeth e Heron Ghellere Slovinski decidem concluir as tarefas remanescentes do dia. O consenso estabelece que Lucas Roberto De Souza Silva descansa e retorna cedo, enquanto Thyago Ranzula Nemeth e Heron Ghellere Slovinski finalizam os pendentes imediatos ([00:20:47](https://docs.google.com/document/d/1iceZwk0-E6L63QOkzGLstRl9NU0bK0JOs2ahXLoU0NI/edit?ouid=108913238464406425154#heading=h.utzslqqibxax)).

-----

**Próximos Passos, Mitigações e Alinhamento de Comunicação**: Renato Zannon anuncia que uma lista preliminar com novas tarefas e análises de mitigação na borda (como o uso de WAF) será compartilhada em breve para ganhar tempo nas correções ([00:23:29](https://docs.google.com/document/d/1iceZwk0-E6L63QOkzGLstRl9NU0bK0JOs2ahXLoU0NI/edit?ouid=108913238464406425154#heading=h.v2zuhwc8s8gq)). Andre Da Silva Cardoso e Lya Fantoni Oliveira colocam-se à disposição para apoio moral e logístico a qualquer momento ([00:24:16](https://docs.google.com/document/d/1iceZwk0-E6L63QOkzGLstRl9NU0bK0JOs2ahXLoU0NI/edit?ouid=108913238464406425154#heading=h.xj8b8pl83s96)). Leandro Varella Tocachelis assume a responsabilidade de informar a liderança, incluindo Maçã e Daniel, sobre o andamento e o conteúdo da reunião ([00:25:00](https://docs.google.com/document/d/1iceZwk0-E6L63QOkzGLstRl9NU0bK0JOs2ahXLoU0NI/edit?ouid=108913238464406425154#heading=h.jtt3fuph214t)). Em um alinhamento técnico final, Thyago Ranzula Nemeth e Heron Ghellere Slovinski validam revisões de código (PRs) e confirmam a resolução de um problema de bloqueio em tabela do banco de dados ([00:25:26](https://docs.google.com/document/d/1iceZwk0-E6L63QOkzGLstRl9NU0bK0JOs2ahXLoU0NI/edit?ouid=108913238464406425154#heading=h.qb06132ujj2d)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=wor9gUqehCIfGg1Dwc7RDxIWOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 17, 2026

## **Security HomeFin - status update - Transcrição**

### **00:00:21**

  

**Lya Fantoni Oliveira:** E

**Heron Ghellere Slovinski:** Ja.

**Andre Da Silva Cardoso:** Thaago, eu falei, tu viu lá que eu falei com o o Lucas, né, sobre o cartão para segurar?

**Thyago Ranzula Nemeth:** Sim, sim.

**Andre Da Silva Cardoso:** Só na melhor das hipóteses a gente faz essa reunião na quinta, mas qualquer coisa, cara, se se chegar amanhã e a gente achar que ainda não vai rolar, eu falo com o Eduardo, cara.

**Leandro Varella Tocachelis:** Ih, rapaz,

**Lya Fantoni Oliveira:** He. M.

**Leandro Varella Tocachelis:** não é para pedir.

**Thyago Ranzula Nemeth:** às vezes às vezes o universo bac

**Leandro Varella Tocachelis:** Mais alguém vai entrar? Será, turma? Ora o André congelado.

**Renato Zannon:** Imagino que aqui de devem entrar.

**Lya Fantoni Oliveira:** E aí, Luquinha? Luquinha, quando ele acha que ele vai se livrar de HomeFin?

**Lucas Roberto De Souza Silva:** Tem nada teu carro.

**Lya Fantoni Oliveira:** Eron, agora você bate no peito, fala: "Eu sou deve". Depois primeiro, primeira situação bizarra do Heronda. O Zanon deve tá cansado de passar por essas, né? Zan.

  
  

### **00:02:28**

  

**Thyago Ranzula Nemeth:** Não, a cara do Zan é um cara que você já viu isso umas 300 vezes.

**Heron Ghellere Slovinski:** Так.

**Thyago Ranzula Nemeth:** Ele tá tão calmo. Valeu.

**Leandro Varella Tocachelis:** Pô,

**Renato Zannon:** Cara,

**Leandro Varella Tocachelis:** 300 é sacanagem,

**Renato Zannon:** eu sou é

**Leandro Varella Tocachelis:** bicho. Tá querendo dizer que é tudo ruim aí o sistema.

**Thyago Ranzula Nemeth:** Não é que ele já passou por muita coisa.

**Lya Fantoni Oliveira:** Na vida. na vida.

**Thyago Ranzula Nemeth:** Isso. Calma.

**Renato Zannon:** chamou de velha. É, é, cara. A gente tem que manter a calma, senão a gente não resolve as coisas.

**Leandro Varella Tocachelis:** É, é a primeira vez que eu passo no cargo de gestão, porque acho que quando o cara tá cargo técnico assim, acho que é mais fácil, é menos agonia, né, cara? Cargo técnico, baixa a cabeça, sai batendo no código, tu vê acontecer as coisas, né? Mas do outro lado, rapaz, olha, difícil,

**Lya Fantoni Oliveira:** É um nervoso, não é? Toca.

  
  

### **00:03:15**

  

**Leandro Varella Tocachelis:** meu Deus.

**Lya Fantoni Oliveira:** Eu como nunca tô do lado do técnico, eu só passo esse nervoso aí de

**Leandro Varella Tocachelis:** Var de fazer que nem o Z não fez abrir o cloud aí, pedir arruma essa p\*\*\*\* toda aí.

**Renato Zannon:** Mas nesse estágio não tem não tá fazendo muito mais diferente que isso não, viu? Eh,

**Leandro Varella Tocachelis:** arruma essa p\*\*\*\* toda, procura a pessoa, manda FBI na porta dela.

**Lya Fantoni Oliveira:** algum um jeito de de rastrear é difícil, né?

**Renato Zannon:** É,

**Lya Fantoni Oliveira:** E se rastrear também vai cair num G.

**Renato Zannon:** ele é tem duas coisas aí. Primeiro, eles fazem de tudo para se esconder, usam biomecanismos, né, para para conseguir eh esconder de onde estão as vind. Isso é criminosas, né? não é alguém que tá, né, no quarto de casa. Eh, tem primeiro isso, segundo também eh isso aí já é uma investigação policial, né? E aí a gente tem que ter um dano demonstrável aqui, já entra do ponto de vista jurídico. Aí muitas vezes não vale a pena.

  
  

### **00:04:24**

  

**Lya Fantoni Oliveira:** Mhm.

**Andre Da Silva Cardoso:** Pessoal, não sei se vocês estão me escutando bem. Eu tô sem luz no condomínio inteiro, então eu tô de celular aqui, cara.

**Lya Fantoni Oliveira:** A bruxa tá solta,

**Andre Da Silva Cardoso:** Perdão,

**Lya Fantoni Oliveira:** André.

**Leandro Varella Tocachelis:** Угуm.

**Andre Da Silva Cardoso:** cara. A luz piscou umas oito vezes seguidas aqui. Eu tive que desligar no parada geral, mas eu tô aqui acompanhando.

**Lya Fantoni Oliveira:** Tá, eu vou, quer que eu abra aqui os pra gente?

**Andre Da Silva Cardoso:** Seria legal, cara, se alguém puder.

**Lya Fantoni Oliveira:** Eu abro.

**Andre Da Silva Cardoso:** Eu vi que a gente já teve uma uma boa um bom avanço. Tem bastante coisa que já foi feita. A minha preocupação é só eu adicionei aquela linha lá, né? Não sei se vocês viram, adiciona a parte do casas. Ah, como é que é o nome?

**Leandro Varella Tocachelis:** A última linha tu diz os ex tripulantes ou não?

**Andre Da Silva Cardoso:** Isso,

  
  

### **00:05:17**

  

**Lya Fantoni Oliveira:** entrar Net.

**Andre Da Silva Cardoso:** isso. De tripulantes. Eu adicionei ela. Eu não sei o quanto importante ela é,

**Leandro Varella Tocachelis:** M.

**Andre Da Silva Cardoso:** entendeu? se vale a pena, como a gente fez, eu não sei se a gente já fez o backup dos bancos, se a gente fez a backup dos bancos, de repente remover esses caras do banco temporariamente como como backup e depois adicionar, não sei se seria uma uma solução mais rápida, eu não sei, mas é só trazendo essa essa possibilidade. Okay.

**Lya Fantoni Oliveira:** Se tiver Alice, André, eu posso separar. Se a gente conseguir a lista, eu posso separar quem é ex-tripulante, que aí a gente já exclui, talvez, porque qual é o problema de a gente tirar o acesso e dar um novo acesso para quem? já era. É porque a intranet ela tem configurações específicas para uso de cada time e cada pessoa. Aí reconfigurar tudo isso ia ser bem bem caótico assim.

  
  

### **00:06:10**

  

**Andre Da Silva Cardoso:** Não,

**Lya Fantoni Oliveira:** Mas se tiver uma lista eu posso apontar.

**Andre Da Silva Cardoso:** a ideia é justamente essa. É, acho que a ideia era meio essa, era tipo remover o pessoal temporariamente para eles não serem um vetor de ataque até a gente conseguir resolver tudo. Mas isso assim é só uma ideia minha, tá? Obviamente eh pessoal pode Zanão, por favor, pode falar, inclusive de repente eu ten um ponto de vista melhor aí.

**Lya Fantoni Oliveira:** M.

**Andre Da Silva Cardoso:** M.

**Renato Zannon:** É, acho que é uma ideia legal, mas eu acho que a chance de dar mais caos do que dar retorno vai ser grande, sabe? Porque a gente vai ter um esforço operacional relevante aí com essa galera tentando entender o que tá rolando,

**Lya Fantoni Oliveira:** Vai Ле.

**Renato Zannon:** refazendo as configurações, enfim. Eu acho que a alternativa de forçar um reset de senha pro mundo é melhor.

**Andre Da Silva Cardoso:** Boa. No.

**Heron Ghellere Slovinski:** Eh, só dando só dando um parecer sobre esse se essa parte.

  
  

### **00:07:03**

  

**Heron Ghellere Slovinski:** Eu já puxei isso, já dei uma olhada aqui. Não, realmente não tem quem está desativado ali não tem nenhum acesso não, nada acontece. Então não tirar esses usuários não vai ter impacto nenhum, né? Como já não disse, vai dar mais trabalho do que solução.

**Lya Fantoni Oliveira:** Até porque os quando no caso de ex-tripulante, tá? Não de parceiro, né, que era parceiro, tal, é tudo e-mail da Acreditas. Aí teria que ter o e-mail da acesso ao e-mail da Acreditas para reformular talvez uma senha, enfim. Mas boa, aqui tá já tá filtrado o que que é imediato, né? Eh, aí vocês querem trazer um update aqui aí, definir comando do incidente aí é com aí, com Dani. Eh, manter os domínios casas crédito, crédito bloqueados, tá? Tá bloqueado, certo?

**Renato Zannon:** Sim,

**Lya Fantoni Oliveira:** Trocar a senha do usuário do banco MySQL envolvido. Fonseca colocou como sim.

**Renato Zannon:** já foi feito. Так.

**Lya Fantoni Oliveira:** Feito. Beleza.

  
  

### **00:08:12**

  

**Lya Fantoni Oliveira:** Vou acionar os três segredos out clients do crédito Integrations. Thaago.

**Thyago Ranzula Nemeth:** Tá OK.

**Lya Fantoni Oliveira:** Beleza. Votacionar a chave JWT de casas credit. Feito também, Luquinha.

**Lucas Roberto De Souza Silva:** Feito.

**Lya Fantoni Oliveira:** Eh,

**Lucas Roberto De Souza Silva:** Yeah.

**Lya Fantoni Oliveira:** rotacionar os pins do cliente. Ti, tá, como que tá isso?

**Thyago Ranzula Nemeth:** Tá pendente ainda. Eh, tô sinalizando aqui. Deu um problema. É, é o que tava me bloqueando o negócio do banco. Então, já foi, cor, já foi arrumado o banco de dados, tá? Tô subindo um monte de coisinha e já vai tá finalizado, tá?

**Lya Fantoni Oliveira:** Boa. Eh, tem um aqui preservar a tabela de log da PI Casas. Não tem ninguém. aqui para usar a limpeza automática que apaga linhas com mais de três dias.

**Renato Zannon:** Ah,

**Lya Fantoni Oliveira:** guardar

**Andre Da Silva Cardoso:** Era um snapshot,

**Renato Zannon:** na verdade isso isso eu já fiz.

  
  

### **00:09:08**

  

**Andre Da Silva Cardoso:** né? O Renato já gerou um snapshot do banco,

**Renato Zannon:** Isso.

**Andre Da Silva Cardoso:** então já tá meio que salvo.

**Lya Fantoni Oliveira:** feito. Colocar aqui.

**Leandro Varella Tocachelis:** E eu acho que essas aí que não tem o dono ali, acho que daria para ir colocando. Que que tu achou ali?

**Lya Fantoni Oliveira:** É, eu coloquei os anom aqui. Depois eu marco certinho,

**Leandro Varella Tocachelis:** Tá.

**Lya Fantoni Oliveira:** mas já pus ele aqui que ele fez feito.

**Leandro Varella Tocachelis:** E tem aquela linha, a linha número dois ali também. Eu não sei se quem é que vai pegar isso aí depois.

**Lya Fantoni Oliveira:** É, não é manter os domínios casos crédito bloqueados. Esse aqui acho que já é o que tá tá feito, né? Já tá bloqueado.

**Renato Zannon:** É, acho que dá para colocar como feito,

**Andre Da Silva Cardoso:** É, esse é o guarda-chuva,

**Renato Zannon:** só para não confundir.

**Andre Da Silva Cardoso:** né? É, esse é o guarda-chuva de que tá tudo para desligado enquanto a gente tá fazendo investigação.

  
  

### **00:09:43**

  

**Lya Fantoni Oliveira:** Eh, resetar senhas da intranet, casas e do WordPress do blog. Aí o Fonseca comentou aqui, listei, solistei o reset da senha dos tripulantes que estavam no banco de dados, grafando e blog. Aliás, eu já até recebi do time de segurança que a senha do Grafana vai ser resetada. Eh, o reset está sendo feito no no workspace, pois pode ter casos de reuso de credencial. Então, tá em andamento, mas eu acho que pelo que eu entendi que tá bem adiantado, né?

**Fonseca:** É, basicamente a preocupação é que se tem alguém reusou a senha tanto do blog ou do do Grafana pode dar acesso a outras aplicações dentro da Creditas. Então,

**Andre Da Silva Cardoso:** Yeah.

**Fonseca:** por isso que foi solicitado também o o reset do Google. Vai ser substito.

**Lya Fantoni Oliveira:** Perfeito, perfeito. Eh, remover os leads criados pelo atacante. Esse aqui pode ser com você, Ron.

**Heron Ghellere Slovinski:** É, mas aí eu vou precisar depois eu acesso o banco de novo para conseguir remover.

**Lya Fantoni Oliveira:** Mas posso deixar com você ou que

  
  

### **00:11:04**

  

**Heron Ghellere Slovinski:** Pode, pode.

**Fonseca:** até uma dúvida. Esses leaders eles constam o banco do CAS, mas ou ele pode estar em alguns outros outras aplicações.

**Heron Ghellere Slovinski:** É só no banco do CAS.

**Thyago Ranzula Nemeth:** Pelo menos isso é Cado.

**Lya Fantoni Oliveira:** Boa. Eh, consultas parametrizadas do Casas Backend, cerca de 2000 linhas em 73 arquivos de

**Thyago Ranzula Nemeth:** Pode colocar eu. E é é realmente arrumar, né? arrumar essas conas do injector. Coloca eu e eu tô tá em andamento. Talvez esse seja o cara que talvez demor mais para animal, sabe?

**Lya Fantoni Oliveira:** Já tá em andamento. Beleza.

**Andre Da Silva Cardoso:** Coloquei ele aqui já.

**Lya Fantoni Oliveira:** checagem de Checagem de dono nas rotas de arquivo. Вот.

**Thyago Ranzula Nemeth:** Tá, isso daí tá quase finalizado. Tem um outro téc de um de um de um R que precisou corrigir. Eh, mas aí eu até até mandei mensagem para você, ô Zando, para ver uma questão subir o casar no catálogo info e tá pedindo de aprovar as pessoas aprovarem, tipo eu Heron eu vazia aprovado, tá?

  
  

### **00:12:24**

  

**Thyago Ranzula Nemeth:** Depois a gente conversa sobre isso, tá?

**Renato Zannon:** É, eu subi o catálogo info Já. Eh, mas aí o build ainda tá quebrando. Eu preciso olhar por quê?

**Thyago Ranzula Nemeth:** Beleza.

**Lya Fantoni Oliveira:** Checagem de dona nas rotas de arquivo,

**Thyago Ranzula Nemeth:** É isso daí. Calma

**Lya Fantoni Oliveira:** tá? Desculpa. Pin com rest, inspiração e limite de tentativas. Feito, Luquinha.

**Lucas Roberto De Souza Silva:** Ah, tá no meu nome, mas foi o Thaago. Fui puxar, mas tinha feito.

**Thyago Ranzula Nemeth:** Sem querer, sem querer, sem querer. Oh.

**Lya Fantoni Oliveira:** Extripulantes na na base. O que a gente já falou sobre esse. Tá bom. Bom, então aqui a gente tem esse primeiro dois pontos aqui a gente não considera. A gente tem um, 2, 3, 4, 5, 6, sete coisas para fazer ainda. Dessas sete, cinco já estão em andamento e duas ainda precisamos começar. Pera aí. Aqui tem uma avisar os times afetados pelas votações.

  
  

### **00:13:28**

  

**Lya Fantoni Oliveira:** Desculpa, tem uma só a começar. Isso aqui é meu e o Dani. Tá tudo certo.

**Renato Zannon:** Eh,

**Andre Da Silva Cardoso:** Esse de remover os os leads criados, eu acho que não é é importante fazer, é importante a gente fazer logo, mas eu não sei o quão assustador isso, né? Porque a gente consegue só flagar isso que tá com problema, isso não vai passar por crédito, não vai passar nada, né? Diga, Renato.

**Renato Zannon:** É, aí depende se através disso o atacante consegue explorar alguma coisa.

**Lya Fantoni Oliveira:** É, eu acho que é melhor porque tem área logada do cliente ali. Se ele tem os dados, pode ser que ele tente logar. Ô Eron, não sei se em algum momento se você puder trazer quem são, né, esses leads, porque assim não será um problema dependendo do parceiro que indicou o lead, dependendo do parceiro, se for de algum parceiro meio cricó para informar ali pro pro comercial,

**Heron Ghellere Slovinski:** Чу.

**Lya Fantoni Oliveira:** depois seria legal saber quem são.

  
  

### **00:14:29**

  

**Lya Fantoni Oliveira:** Eh,

**Heron Ghellere Slovinski:** M.

**Lya Fantoni Oliveira:** deixa eu dar uma

**Renato Zannon:** Pode deixar só comentar rapidinho. E até ligando com esse ponto assim, eh, o time de Infosc tava fazendo mais algumas análises na COD base, tá? Eh, isso que a gente fez todo são as vulnerabilidades que a gente sabe que foram exploradas,

**Lya Fantoni Oliveira:** perfeito.

**Renato Zannon:** mas existem outras vulnerabilidades bem sérias na COD base, tá? Eh, e aí eu tive terminar de consolidar isso, a gente vai compartilhar, mas vai ter mais correção que a gente vai ter que subir, tá? coisas críticas que inclusive eh coisas do tipo uma um cliente poder

**Fonseca:** Yeah.

**Andre Da Silva Cardoso:** Ja.

**Renato Zannon:** acessar dados de qualquer outro, eh falhas de autorização vários administrativos, eh até eh execução remota de código. Então,

**Lya Fantoni Oliveira:** Ah.

**Renato Zannon:** bem séria e que eu eu colocaria como algo imediato pra gente desolor.

**Andre Da Silva Cardoso:** Nesse não, certeza. Mas veja bem, eu não sei se isso, apesar de que isso é no back end, né? Porque a gente tá fazendo a migração, a migração tá praticamente terminada do front end para sair de PHP e ir pro pro Cotlin perdão, pro pra outra pro outro pra outra pra nossa plataforma da Credit, plataforma do Creditas no sentido o stack da Creditas mesmo.

  
  

### **00:15:38**

  

**Andre Da Silva Cardoso:** Então a gente resolveria vários desses problemas. Aí a pergunta é o quanto vale o investimento de front end nas partes back end? que a gente tem que fazer de qualquer forma, mas no no front end, já que a gente já tava terminando, eu acho que esse aqui é um ponto que a gente vai ter que pesar bem isso,

**Renato Zannon:** do ponto de vista de Infossec, cara, é indiferente. É é estar implementado. Eh, e eu dando a minha opinião como deve,

**Andre Da Silva Cardoso:** claro. Não

**Renato Zannon:** eu acho pouco provável que seja mais produtivo, tá?

**Andre Da Silva Cardoso:** tá

**Renato Zannon:** Mas eh até porque uma migração dessa tende a ter problema de compatibilidade também e aí você vai comprar junto um problema ali de migração nessa

**Andre Da Silva Cardoso:** bem.

**Renato Zannon:** correria, sabe? Então do meu ponto de vista não seria recomendável, mas falando defc,

**Andre Da Silva Cardoso:** Perfeito,

**Renato Zannon:** cara, importante é a vabilidade tá corrigida.

**Andre Da Silva Cardoso:** perfeito. Não, certíssimo.

  
  

### **00:16:29**

  

**Lya Fantoni Oliveira:** Não,

**Andre Da Silva Cardoso:** Eh,

**Lya Fantoni Oliveira:** esses, desculpa, André, pode seguir depois.

**Andre Da Silva Cardoso:** não, não fala. Você pode falar, pode falar.

**Lya Fantoni Oliveira:** esses pontos que você trouxe dessas novas vulnerabilidades que a gente tá identificando, eh, que é o mundo ideal, né, também já aproveitar para fazer toda a varredura, isso implica em não subir hoje, eh, amanhã, quer dizer, a gente não conseguiria subir sem sem atuar nessas novas

**Renato Zannon:** É assim, é uma visão de risco, porque tem vulnerabilidades tão graves quanto as que foram exploradas. Aí é a gente a gente subir sem isso. Bom, tem camadas de mitigação que a gente pode tentar colocar o AF, etc. Mas nada vai ser 100%.

**Andre Da Silva Cardoso:** Mhm.

**Renato Zannon:** Aí é uma questão de quão caro pra gente é ficar mais tempo offline versus quão arriscado

**Leandro Varella Tocachelis:** Sim.

**Renato Zannon:** a gente acha colocar no ar novamente uma aplicação que já foi atacada e a gente sabe que é um atacante sofisticado.

**Leandro Varella Tocachelis:** É, eu acho que talvez faça sentido adicionar na planilha isso daí.

  
  

### **00:17:25**

  

**Leandro Varella Tocachelis:** Então,

**Lya Fantoni Oliveira:** É, é isso que eu ia falar agora.

**Renato Zannon:** Sim. É, é porque ainda não tá consolidado, por isso que eu não coloquei. Mas,

**Andre Da Silva Cardoso:** Não. Sim,

**Leandro Varella Tocachelis:** tá.

**Lya Fantoni Oliveira:** Tá boa.

**Andre Da Silva Cardoso:** sim.

**Renato Zannon:** mas isso fechando a gente compartilha.

**Andre Da Silva Cardoso:** Tá ótimo. É,

**Leandro Varella Tocachelis:** É porque se já tentaram uma vez,

**Andre Da Silva Cardoso:** nesse caso eu acho que não.

**Leandro Varella Tocachelis:** já tentaram uma vez atacar, vamos tentar de novo, né, cara?

**Andre Da Silva Cardoso:** Com certeza.

**Leandro Varella Tocachelis:** tentar de novo tudo que é possível.

**Andre Da Silva Cardoso:** Com certeza.

**Lya Fantoni Oliveira:** Agora o ponto é,

**Andre Da Silva Cardoso:** Não.

**Lya Fantoni Oliveira:** a gente fica com essa essa essa incógnita, né? A gente não sabe se a gente pode eh confirmar, não. Pode ser que o sistema volte amanhã ou não, porque a gente precisa saber o tamanho do dessas novas ações que a gente tem que fazer, né? M.

  
  

### **00:17:59**

  

**Renato Zannon:** É, e de todo jeito tem que finalizar as que estão em andamento, né?

**Lya Fantoni Oliveira:** Perfeito.

**Renato Zannon:** que tem tem eh correções complexas aí que que eu tive já focar.

**Lya Fantoni Oliveira:** Tá. E André toca, como que vocês orientam aí pra gente seguir? Porque não quero dar dar minha opinião sobre isso,

**Andre Da Silva Cardoso:** Não,

**Lya Fantoni Oliveira:** mas por mim eu mando Red Bull paraa casa de todo mundo. T de casa.

**Renato Zannon:** M.

**Andre Da Silva Cardoso:** não é assim, infelizmente é uma situação de crise que a gente tá, entendeu? A gente não tem, como o ideal seria, obviamente que a gente, se pudesse, continuasse a atuar o máximo tempo que a gente conseguisse e voltar a atuar amanhã de manhã de novo, entendeu? Então assim, obviamente vai da produtiv como como Thiago, o Eron e o Lucas estiverem se sentindo no sentido de,

**Renato Zannon:** Ah.

**Andre Da Silva Cardoso:** cara, vocês preferem continuar hoje mais um tempo e depois voltar amanhã umas 9, eu não sei ou vocês preferem dar uma pausa agora cara, tem a a vida de cada um, mas é uma parada bem séria, o sistema tá fora do ar e aí a gente tudo isso, obviamente são horas que a gente vai contar e que vocês vão tirar depois, que fique muito claro, tá?

  
  

### **00:19:07**

  

**Andre Da Silva Cardoso:** Ninguém tá mandando você ficarem até sei lá que horas da noite, isso vai ser ignorado. Mas assim, o ideal é que se a gente puder continuar até a gente conseguir resolver, eu vou ter que levar minha mãe em casa e eu provavelmente vou voltar e voltar para cá pro computador de novo, entendeu? Obviamente eu tô apoiando vocês aqui à distância, o que eu puder fazer, sabe? Mais

**Lya Fantoni Oliveira:** Aí quero ouvir vocês Thaago, Luquinha, como que vocês estão? Sei que, né, pode ter compromissos assim,

**Leandro Varella Tocachelis:** M.

**Lya Fantoni Oliveira:** só pra gente tentar organizar a quantidade de tarefa que tem aqui para ver se a gente consegue dividir, para pelo menos eh terminar essas, né, o que for possível terminar hoje e amanhã assim que o Zanão conseguir trazer as próximas, a gente atualiza,

**Leandro Varella Tocachelis:** Uhum.

**Lya Fantoni Oliveira:** não fica com você o mais rápido que você conseguir fazer esse levantamento e colocar aqui na planilha pra

**Andre Da Silva Cardoso:** Eu

**Lya Fantoni Oliveira:** gente.

**Leandro Varella Tocachelis:** Não é, eu acho que faz faz sentido esse ter esse equilíbrio aí que o André falou, sabe?

  
  

### **00:20:03**

  

**Leandro Varella Tocachelis:** Então não adianta se rasgar de trabalhar até 3 da manhã e depois, né, não conseguir produzir direito amanhã. Então,

**Lya Fantoni Oliveira:** Perfeito,

**Leandro Varella Tocachelis:** eh, mantendo esse equilíbrio aí, eu acho que é o melhor cenário pro momento que a gente tá.

**Lya Fantoni Oliveira:** Thaago Erom Luquinha, acho que o Luquinha, não sei se nem se se precisaria ficar hoje. A gente pode se revesar.

**Andre Da Silva Cardoso:** chorei. Eu chorei lá com os teus chefes, cara. Chorei lá com o Daniel, eu e o Toca. Não, eu e o Daniel, acho.

**Leandro Varella Tocachelis:** Mhm.

**Andre Da Silva Cardoso:** Choramos lá com o Daniel e com o e o e o Decker,

**Lya Fantoni Oliveira:** Ok.

**Andre Da Silva Cardoso:** entendeu? Então assim, cara, a gente vai te segir segurar enquanto você puder ajudar a gente,

**Thyago Ranzula Nemeth:** Так. Yeah.

**Andre Da Silva Cardoso:** porque é mais pelo paralelismo, entendeu? Se a gente conseguir com vocês três,

**Leandro Varella Tocachelis:** Ah.

  
  

### **00:20:47**

  

**Andre Da Silva Cardoso:** a gente consegue teoricamente,

**Lya Fantoni Oliveira:** É,

**Andre Da Silva Cardoso:** em teoria atuar em três coisas ao mesmo tempo, sabe?

**Lya Fantoni Oliveira:** mas o que que tá marcado aqui, ó, gente? Que tá marcado aqui, tá?

**Leandro Varella Tocachelis:** Так.

**Lya Fantoni Oliveira:** O que tá a fazer em andamento, tá Thyago na maioria E Eron. Então a gente pensando, tentando pensar alto aqui junto com vocês. Ainda nem ouvi os meninos que eu acho que seria importante ouvi-los, mas a gente poderia liberar o Luquinha hoje e o Luquinha volta mais cedo possível amanhã já com a nova lista do do Zanon. Sugestão aí, Luquinha, Thyago, antes da gente decidir a vida de vocês, fale vocês também aí o que que vocês acham.

**Andre Da Silva Cardoso:** Ja.

**Thyago Ranzula Nemeth:** Pode falar, Luquinha dele. M.

**Lucas Roberto De Souza Silva:** Não, eu ia falar que aí praticamente não tem tarefa sobrando, né?

**Lya Fantoni Oliveira:** Sim.

**Lucas Roberto De Souza Silva:** Aí se quiser dividir alguma coisa que você já tá fazendo passar para mim e eu puxo aqui, não tem problema.

  
  

### **00:21:39**

  

**Lucas Roberto De Souza Silva:** Ou também pode ser eu puxo amanhã cedo, já cedo, a gente já começa logo cedo.

**Thyago Ranzula Nemeth:** Eh, no que eu vou falar pra gente fazer essa segunda opção, por quê? O número 24, o número seis, tá? Então assim, um pontinho já finaliza, entendeu? Então, eh, não acho vale a pena dividir, sabe?

**Lucas Roberto De Souza Silva:** Tá beleza.

**Thyago Ranzula Nemeth:** Então eu vou terminar esses dois hoje e também vou preparar as várias peças que a gente precisa fazer por causa da correção do SP injection e amanhã você dá uma olhada nelas. Que amanhã coisa dar cedo também tenho filho, então não tenho muito o que fazer, mas eh a gente faz isso

**Lya Fantoni Oliveira:** Aliás, obrigada aos seus filhos por te acordarem cedo.

**Thyago Ranzula Nemeth:** desaperdade cedo hoje. Nossa, 7 da manhã. Nossa.

**Lya Fantoni Oliveira:** A única pessoa que o Daniel achou acordada de cedo para começar a tocar. Acordado não, né? Mas que ele conseguiu contato. Thyago tá desde cedo já trabalhou.

  
  

### **00:22:36**

  

**Thyago Ranzula Nemeth:** Pô, até que pior tava acordando menos naquele momento.

**Lya Fantoni Oliveira:** Oi.

**Thyago Ranzula Nemeth:** Eu tava bem acordando. Quando você acorda e vai entender em que mundo você tá, então mas a gente faz assim, tá gente? Yeah.

**Lya Fantoni Oliveira:** Beleza. E você, Ron, você tem compromisso?

**Heron Ghellere Slovinski:** Não,

**Lya Fantoni Oliveira:** Como é que você tá aí?

**Heron Ghellere Slovinski:** não tô de boa. Eu consigo cir até o Thiago finalizar essas duas que ele falou que tá tão mais próximas, né? E aí já revisa as per, já dou uma olhada.

**Lya Fantoni Oliveira:** Zanon,

**Heron Ghellere Slovinski:** Ja.

**Lya Fantoni Oliveira:** quando você conseguir alimentar, beleza Eron, obrigada. Mas aí não estendam madrugada não, porque amanhã o negócio vai ficar mais complexo ainda, pelo que eu tô entendendo. Eh,

**Andre Da Silva Cardoso:** He. M.

**Lya Fantoni Oliveira:** ô Zannon, quando você puder publicar, manda no grupo, pelo menos aí todo mundo já tem noção do que que já começa a colocar os clouds para trabalhar também, né?

  
  

### **00:23:29**

  

**Lya Fantoni Oliveira:** Enfim, para olhar as coisas. Você tem ideias ou não?

**Renato Zannon:** Fechado.

**Lya Fantoni Oliveira:** Se é um é um ainda não tem, né? Se tipo são 15 tarefas ou 30.

**Renato Zannon:** É versão preliminar aqui são oito, mas nem tudo tem um pouco de overlap, tá? algumas coisas que a gente já tava tocando.

**Lya Fantoni Oliveira:** Boa. Você consegue mandar?

**Andre Da Silva Cardoso:** Aí tem a complexidade também,

**Lya Fantoni Oliveira:** Quando você colocar aqui,

**Andre Da Silva Cardoso:** né?

**Lya Fantoni Oliveira:** você consegue. Pode até ser uma outra aba, né? Enfim.

**Andre Da Silva Cardoso:** Что?

**Lya Fantoni Oliveira:** Depois eu o André organiza amanhã cedo, mas colocar o que seria imediato assim, porque é isso que a gente, né, tá propondo, né, trabalhar o que que é imediato agora para poder voltar o sistema no ar e depois,

**Renato Zannon:** Perfeito.

**Leandro Varella Tocachelis:** อ

**Lya Fantoni Oliveira:** por favor,

**Renato Zannon:** É, eu vou vou vou ajudar aqui com uma análise também e e levantar esses pontos, inclusive o que que a gente consegue colocar de mitigação, tá?

  
  

### **00:24:16**

  

**Renato Zannon:** Porque aí eventualmente é algo que precisa corrigir, mas a gente consegue bloquear na borda, por exemplo, tá? E aí daria mais tempo para corrigir.

**Thyago Ranzula Nemeth:** Legal.

**Renato Zannon:** Então, a gente ainda tem que fazer essa análise aqui, por isso que eu não compartilhei.

**Lya Fantoni Oliveira:** Tá bom. Boa, gente. Obrigada. Então,

**Leandro Varella Tocachelis:** Beleza,

**Lya Fantoni Oliveira:** vou compartilhar o resumo lá no grupo,

**Leandro Varella Tocachelis:** turma.

**Lya Fantoni Oliveira:** tá?

**Andre Da Silva Cardoso:** Boa. E pessoal,

**Lya Fantoni Oliveira:** Eu

**Andre Da Silva Cardoso:** qualquer coisa que vocês precisarem, seja a hora que for, me mandem mensagem que eu dou meu jeito aqui e eu entro, tá? Eu tô a, cara, um um segundo de sentar no computador para resolver, tá?

**Leandro Varella Tocachelis:** Beleza.

**Andre Da Silva Cardoso:** o que eu puder fazer,

**Thyago Ranzula Nemeth:** بس

**Andre Da Silva Cardoso:** eu não consigo fazer muito para ajudar, é exceto um apoio mais moral do que outra coisa, mas qualquer coisa que eu puder facilitar, vocês me avisem.

**Lya Fantoni Oliveira:** ia falar isso também pro apoio moral.

  
  

### **00:25:00**

  

**Lya Fantoni Oliveira:** Tô disponível também, gente.

**Andre Da Silva Cardoso:** 100% às vezes,

**Leandro Varella Tocachelis:** Me avisa também, ô André,

**Andre Da Silva Cardoso:** cara.

**Leandro Varella Tocachelis:** se precisar de alguma coisa aí.

**Andre Da Silva Cardoso:** Tranquilo,

**Leandro Varella Tocachelis:** Tamamos junto.

**Andre Da Silva Cardoso:** Toca. Se tu quisesse mandar uma mensagem pro Maçã, só para deixar ela informado mais ou menos do conteúdo dessa, eu acho que é uma boa.

**Leandro Varella Tocachelis:** Tá comigo. Deixa que eu faço isso.

**Lya Fantoni Oliveira:** Eu vou vou mandar lá no grupo também, mas beleza, fechou,

**Andre Da Silva Cardoso:** É, é,

**Leandro Varella Tocachelis:** Tá.

**Lya Fantoni Oliveira:** gente.

**Andre Da Silva Cardoso:** no caso toca avisa maçã ali, avisa o Daniel.

**Lya Fantoni Oliveira:** É isso aí. Valeu,

**Andre Da Silva Cardoso:** Beleza,

**Lya Fantoni Oliveira:** gente.

**Leandro Varella Tocachelis:** Valeu,

**Lya Fantoni Oliveira:** Obrigada.

**Leandro Varella Tocachelis:** Turma.

**Andre Da Silva Cardoso:** Zannon. Obrigadaço pelo apoio também,

**Leandro Varella Tocachelis:** Obrigado.

**Lya Fantoni Oliveira:** Valeu,

**Heron Ghellere Slovinski:** Valeu.

**Andre Da Silva Cardoso:** cara. Valeu, pessoal.

  
  

### **00:25:26**

  

**Renato Zannon:** Estamos juntos.

**Thyago Ranzula Nemeth:** Vale, gente.

**Lya Fantoni Oliveira:** valeu,

**Renato Zannon:** M.

**Lucas Roberto De Souza Silva:** É

**Fonseca:** Valeu,

**Lya Fantoni Oliveira:** valeu.

**Heron Ghellere Slovinski:** Tá precisando de alguma ajuda aí, alguma coisa?

**Thyago Ranzula Nemeth:** Não, somente olhar PRs. Olhei as suas já as que você mandou lá.

**Heron Ghellere Slovinski:** Já já subir lá.

**Thyago Ranzula Nemeth:** Mandei uma tá

**Heron Ghellere Slovinski:** Vai mandando aí que eu vou conseguiu resolver o bo do banco que tinha rolado.

**Thyago Ranzula Nemeth:** do 100. Tem uma consulta do não é de Nossa, qual que o nome da da tabela? Nem sei se era document user, cri, não sei, alguma tabela aí que tava dando lock mesmo, tava sendo numa consulta, por isso que eu não tava conseguindo operar ela. É, meu amigo, tá fís agora

**Heron Ghellere Slovinski:** Agora resolveu. Dá para subir.

**Thyago Ranzula Nemeth:** uma outra aqui. Tô mandando tudo com o Luquin para Luquinas tá ter nosso convit acontecendo, já esse é o último aqui. remover o negócio e aproveita para para subir e ver se dá tudo certo. Belezura.

**Heron Ghellere Slovinski:** Deixa eu aprovei essa última do card

**Thyago Ranzula Nemeth:** E também tem uma outra que é de casas.

**Heron Ghellere Slovinski:** Crédit.

**Thyago Ranzula Nemeth:** Beleza.

**Heron Ghellere Slovinski:** Fechou. de olho aqui.

**Thyago Ranzula Nemeth:** Fechou aí vou te mandando mensagem aí também de alar, tá? Beleza.

**Heron Ghellere Slovinski:** Beleza, beleza.

**Thyago Ranzula Nemeth:** Valeu, hein?

**Heron Ghellere Slovinski:** Valeu. Falou.

**Thyago Ranzula Nemeth:** Então,

**Heron Ghellere Slovinski:** M.

**Thyago Ranzula Nemeth:** Yeah.

  
  

### **A transcrição foi encerrada após 00:26:47**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr