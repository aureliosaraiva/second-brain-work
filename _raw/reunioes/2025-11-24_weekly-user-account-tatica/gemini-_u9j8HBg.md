# ð Anotações  

 24 de nov. de 2025

## \[Weekly\] - User Account tática

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Rudolfo Borges Oliveira](mailto:rudolfo.oliveira@creditas.com) [~~Pedro Correia~~](mailto:pedro.correia@creditas.com) [~~Daniely Luz Santos~~](mailto:daniely.santos@creditas.com)

Anexos [\[Weekly\] - User Account tática](https://www.google.com/calendar/event?eid=MXFxc2JmcGdza2J1ZmJ1aXZ2aHU0dGtubGNfMjAyNTExMjRUMTMwMDAwWiBwZWRyby5jb3JyZWlhQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.e9418rgjwyy4) 

  

### Resumo

Rudolfo Borges Oliveira confirmou sua chegada a Congonhas na segunda-feira, e ele e Eduardo Costa debateram a segurança pública no Brasil, com Rudolfo Borges Oliveira destacando as altas taxas de letalidade policial na Bahia. Aurelio Saraiva e Rodolfo Borges Oliveira, juntamente com Henrique Luiz Sousa, discutiram o retorno de Aurelio Saraiva ao Brasil, concordando sobre a dualidade de viver no país e no exterior.

Henrique Luiz Sousa e Rudolfo Borges Oliveira atualizaram sobre a migração em Collections e Finops, mencionando o fechamento de épicos como Billing e Invoice, e F engine, e o status crítico de Service. Aurelio Saraiva, Rudolfo Borges Oliveira, e Henrique Luiz Sousa discutiram as estratégias de dados em Service com a V2 e a persistência de dados de PII, e abordaram a dependência de versão para a geração do KNAB em *fund eligibility*, concordando em criar um *card* para alterar o *endpoint* de consulta para o histórico.

Rudolfo Borges Oliveira descreveu um problema de dessincronização de eventos no fluxo de autenticação que gera mensagens na DLQ, e Aurelio Saraiva sugeriu ignorar mensagens de e-mail/telefone que chegam antes do CPF para reduzir o ruído. Eles também debateram o risco de consistência de dados em autenticação com a possível remoção de contas sem CPF e a substituição de *account ID* em casos de duplicidade, com Aurelio Saraiva sugerindo escutar o evento \`claim de CPF\` revogado.

### Detalhes

*Tamanho das anotações: Padrão*

  - **Logística da Viagem e Assuntos de Segurança** Rudolfo Borges Oliveira confirmou que estará no escritório na segunda-feira e que chegará pelo Aeroporto de Congonhas, o que é mais próximo do escritório e deve ter menos trânsito. Eduardo Costa e Rudolfo Borges Oliveira discutiram problemas de segurança pública no Brasil, com Eduardo Costa mencionando casos no Rio de Janeiro, Salvador (Bahia) e Ceará, onde o crime organizado estaria desalojando pessoas ([00:00:00](https://docs.google.com/document/d/1a_fUKu4kxmO2ODCh1fX2hno-a7gJ-9WK7Ap_u9j8HBg/edit?ouid=108913238464406425154#heading=h.ea5hbmom7u6x)). Rudolfo Borges Oliveira destacou que a polícia da Bahia é a que mais mata no Brasil, em volume gradual, e que os números são altos, mas não são amplamente divulgados ([00:04:31](https://docs.google.com/document/d/1a_fUKu4kxmO2ODCh1fX2hno-a7gJ-9WK7Ap_u9j8HBg/edit?ouid=108913238464406425154#heading=h.n24k9bpnnxbl)).
  - **Segurança e Opiniões sobre Viver no Brasil e Exterior** Rodolfo Borges Oliveira, que mora em Camaçari, na região metropolitana de Salvador, mencionou que a cidade era uma das mais perigosas do Brasil, mas ele não sente o impacto diariamente por morar na área litorânea em Abrantes ([00:05:25](https://docs.google.com/document/d/1a_fUKu4kxmO2ODCh1fX2hno-a7gJ-9WK7Ap_u9j8HBg/edit?ouid=108913238464406425154#heading=h.91j9u0nv3y8b)). Aurelio Saraiva e Henrique Luiz Sousa se juntaram à conversa, e Aurelio Saraiva, morando fora, afirmou que tem planos de voltar ao Brasil e concordou com a expressão de que morar fora do país é bom, mas é ruim, e morar no Brasil é ruim, mas é bom ([00:08:20](https://docs.google.com/document/d/1a_fUKu4kxmO2ODCh1fX2hno-a7gJ-9WK7Ap_u9j8HBg/edit?ouid=108913238464406425154#heading=h.bi0xwch1ecik)). Eles notaram que, apesar dos problemas, o Brasil é superior em termos de clima e belezas naturais. Aurelio Saraiva compartilhou sua experiência como estrangeiro e a situação de sua filha, que nasceu na Espanha, mas que ainda será considerada uma imigrante por não ter a cultura espanhola ensinada pelos pais ([00:09:12](https://docs.google.com/document/d/1a_fUKu4kxmO2ODCh1fX2hno-a7gJ-9WK7Ap_u9j8HBg/edit?ouid=108913238464406425154#heading=h.4549gpp4a61b)).
  - **Andamento da Migração em Collections e Finops** Henrique Luiz Sousa forneceu uma atualização sobre a migração em Collections e Finops, destacando o fechamento de alguns épicos como Billing e Invoice, e F engine ([00:10:10](https://docs.google.com/document/d/1a_fUKu4kxmO2ODCh1fX2hno-a7gJ-9WK7Ap_u9j8HBg/edit?ouid=108913238464406425154#heading=h.95wm6gqc2xe3)). Eles mencionaram que Repossession foi concluído, mas um *card* foi aberto para um ajuste, e Service continua sendo o mais crítico. Rudolfo Borges Oliveira informou que em Service, a tela de bloqueio de edição foi entregue, mas falta a alteração do link para o Green Care e a aprovação do *code review* ([00:11:21](https://docs.google.com/document/d/1a_fUKu4kxmO2ODCh1fX2hno-a7gJ-9WK7Ap_u9j8HBg/edit?ouid=108913238464406425154#heading=h.yzhv4flbuthr)).
  - **Estratégias de Dados e Integração em Service** Aurelio Saraiva questionou sobre as alterações em Service para usar a V2 e a persistência de dados de PII (Informações de Identificação Pessoal) em relatórios e consultas analíticas. Rudolfo Borges Oliveira confirmou que o V2 está com *feature flag* e que estão persistindo os dados, mas não alterando, seguindo um padrão. Eles esclareceram que os dados são persistidos no Service escutando o evento \`low created\` e que apenas o Kafka escreve na tabela, enquanto a *feature flag* será usada para bloquear *endpoints* de escrita que vinham do Green Care ([00:13:40](https://docs.google.com/document/d/1a_fUKu4kxmO2ODCh1fX2hno-a7gJ-9WK7Ap_u9j8HBg/edit?ouid=108913238464406425154#heading=h.g8d1ojrdhq8k)). Rudolfo Borges Oliveira também detalhou que em *stage* a tela de Service já está bloqueando a edição com a nova estratégia, enquanto em produção a edição segue ativa ([00:15:32](https://docs.google.com/document/d/1a_fUKu4kxmO2ODCh1fX2hno-a7gJ-9WK7Ap_u9j8HBg/edit?ouid=108913238464406425154#heading=h.8umz9yeikcw6)).
  - **Dependências de Versão para Geração do KNAB** Aurelio Saraiva levantou a preocupação sobre a alteração em *fund eligibility* para usar V2, enfatizando que esse serviço sempre utiliza uma versão congelada do Person, e não a informação mais recente, o que é crucial para a geração do KNAB no momento da assinatura do contrato ([00:15:32](https://docs.google.com/document/d/1a_fUKu4kxmO2ODCh1fX2hno-a7gJ-9WK7Ap_u9j8HBg/edit?ouid=108913238464406425154#heading=h.8umz9yeikcw6)). Rodolfo Borges Oliveira reconheceu a necessidade de usar o *endpoint* de histórico para a geração do KNAB, o que foi corroborado por Henrique Luiz Sousa, que mencionou que Valquíria havia comentado que *F Engine* também tem essa relação com a versão do contrato para a geração correta do KNAB ([00:17:11](https://docs.google.com/document/d/1a_fUKu4kxmO2ODCh1fX2hno-a7gJ-9WK7Ap_u9j8HBg/edit?ouid=108913238464406425154#heading=h.pt4e4lt9dgbb)). Eles concordaram em criar um *card* para mudar o *endpoint* e consultar o histórico, já que a versão já havia sido removida nesse serviço ([00:18:21](https://docs.google.com/document/d/1a_fUKu4kxmO2ODCh1fX2hno-a7gJ-9WK7Ap_u9j8HBg/edit?ouid=108913238464406425154#heading=h.yg8eby75s70a)).
  - **Pendências de Migração e Próximos Passos** As pendências incluem entender melhor a questão do KNAB e quais aplicações ele afeta, como *funding eligibility* e *file engine*. Rudolfo Borges Oliveira planeja gravar um vídeo esta semana mostrando a experiência da página em *stage* e subirá a documentação com orientações para o Confluence ([00:18:21](https://docs.google.com/document/d/1a_fUKu4kxmO2ODCh1fX2hno-a7gJ-9WK7Ap_u9j8HBg/edit?ouid=108913238464406425154#heading=h.yg8eby75s70a)). Outro ponto discutido foi a questão de autenticação, onde Rudolfo Borges Oliveira aguarda um novo *dataset* de Ari para analisar o impacto, que inicialmente parecia ser menor do que o esperado ([00:19:33](https://docs.google.com/document/d/1a_fUKu4kxmO2ODCh1fX2hno-a7gJ-9WK7Ap_u9j8HBg/edit?ouid=108913238464406425154#heading=h.bcv9gi6oc1f)).
  - **Tratamento de Mensagens DLQ no Fluxo de Autenticação** Rudolfo Borges Oliveira descreveu um problema no fluxo de autenticação onde a chegada dessincronizada de eventos de e-mail/telefone antes do evento de CPF causa erros e envia mensagens para a DLQ (Dead Letter Queue) ([00:21:05](https://docs.google.com/document/d/1a_fUKu4kxmO2ODCh1fX2hno-a7gJ-9WK7Ap_u9j8HBg/edit?ouid=108913238464406425154#heading=h.tmduny5vzbcz)). Aurelio Saraiva sugeriu que, nesses casos onde o evento de e-mail ou telefone chega antes do CPF e não há uma conta associada, a mensagem deveria ser ignorada e não tratada como erro, para reduzir o ruído gerado no canal de notificações. Eles concordaram que a chegada do evento de CPF é a que deve criar a associação completa ([00:22:26](https://docs.google.com/document/d/1a_fUKu4kxmO2ODCh1fX2hno-a7gJ-9WK7Ap_u9j8HBg/edit?ouid=108913238464406425154#heading=h.fqc5j9yq177w)).
  - **Ajustes no Fluxo de Autenticação e Riscos de Consistência** Eles debateram a possibilidade de adiar a correção do problema de autenticação para o *backlog*, dependendo do tamanho do *dataset*. Rudolfo Borges Oliveira mencionou que a área de autenticação planeja remover contas sem CPF para evitar inconsistências, e há um risco de que a criação de novas contas no futuro possa resultar em IDs diferentes associados ao mesmo CPF, caso eles não removam do lado deles ([00:19:33](https://docs.google.com/document/d/1a_fUKu4kxmO2ODCh1fX2hno-a7gJ-9WK7Ap_u9j8HBg/edit?ouid=108913238464406425154#heading=h.bcv9gi6oc1f)) ([00:24:22](https://docs.google.com/document/d/1a_fUKu4kxmO2ODCh1fX2hno-a7gJ-9WK7Ap_u9j8HBg/edit?ouid=108913238464406425154#heading=h.9alt25isfsgo)). Aurelio Saraiva suspeita que, em caso de contas duplicadas, um evento futuro de CPF com um novo *account ID* possa substituir o *account ID* existente. Por fim, Aurelio Saraiva sugeriu que é necessário escutar o evento \`claim de CPF\` revogado para desassociar o Person no futuro ([00:25:31](https://docs.google.com/document/d/1a_fUKu4kxmO2ODCh1fX2hno-a7gJ-9WK7Ap_u9j8HBg/edit?ouid=108913238464406425154#heading=h.mjzbh8otyphf)).

### Próximas etapas sugeridas

  - Rudolfo Borges Oliveira dará uma olhada para entender por que o merge no Grincar não destravou, apesar da aprovação do Reginaldo.
  - Rudolfo Borges Oliveira gravará os vídeos de instrução, mostrando a experiência em stage, e colocará o link para a documentação no Confusão com orientações sobre o processo.
  - Rudolfo Borges Oliveira checará no fund eligibility se está pegando a última versão de Person V2 para a geração do knab fund e comentará na task que o Samuel puxou que será usado o end point de histórico.
  - Rudolfo Borges Oliveira pingará o Auri para solicitar o dataset, seguir com o script de Authentication, e então colocará o dataset na thread para decidir sobre a prioridade de ajuste.
  - Rudolfo Borges Oliveira validará o comportamento de dois account IDs diferentes para o mesmo CPF e colocará as informações na thread.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=lAUSHf-tPIFHsg-Y2gEtDxIYOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 24 de nov. de 2025

## \[Weekly\] - User Account tática - Transcrição

### 00:00:00

   
**Rudolfo Borges Oliveira:** Opa, bom dia do joia.  
**Eduardo Costa:** Bom dia. Tudo bem? Você vai no presencial?  
**Rudolfo Borges Oliveira:** Vou tô aí segunda-feira.  
**Eduardo Costa:** Boa. Vai chegar por Guarulhos ou Congoens?  
**Rudolfo Borges Oliveira:** Essa vez é Congonhas, cara. Congress. Tem um tempinho que eu comprei a passagem, mas acho que é com Gonhas.  
**Eduardo Costa:** É melhor, é mais perto do escritório, então você vai pegar menos trânsito.  
**Rudolfo Borges Oliveira:** Sim, sim. Eu vou, acho que vou e volto pro Congos. Aí eu peguei com bastante antecedência, aí eu consegui até o IBS, um preço, um preço interessante que aí quando você compra em cima da hora já não dá. Aí fica melhor e BNB. Mas como eu peguei com bastante antecedência, deu para pegar até o IBS ali.  
**Eduardo Costa:** Eh, teve o caso lá do Rio de Janeiro, né, sobre segurança, favela, etc. Daí começaram a falar muito sobre contexto de segurança ao longo do Brasil. Aí eu vi muita gente falando do de Salvador mesmo na Bahia, né, dos problemas de segurança que hoje tem.  
**Rudolfo Borges Oliveira:** Salvadora.  
**Eduardo Costa:** Ah, eu até lembrei que você tinha comentado, né, que tipo tinha muitos problemas mesmo de segurança.  
   
 

### 00:03:12

   
**Rudolfo Borges Oliveira:** É, sim, sim. É naquela ação que aconteceu ali no Alemão, eh, acho que tinha três ou quatro e líderes aqui da Comando Vermelho aqui na Bahia. É porque aqui eh a polícia ainda consegue entrar nas comunidades, né? Nós chegou no nível ali do do Rio de Janeiro que tem que montar uma operação gigante com 2500 policiais para poder conseguir entrar numa comunidade aqui. Eles ainda entram, né? Eh, eles estão começando a colocar barricada aqui.  
**Eduardo Costa:** Sì.  
**Rudolfo Borges Oliveira:** Aí colocar a barricada, a polícia na semana, na outra semana vai lá, desmonta. Então ainda a polícia tá conseguindo ainda conter, né? Mas tá tá tá fácil não, cara.  
**Eduardo Costa:** É. E aí tem o, não sei se era no Ceará, eh, algumas cidades do interior que o pessoal falou que o crime lá ele desocupa, né, várias casas, eh, literalmente tá mandando nas cidades lá.  
**Rudolfo Borges Oliveira:** Acho que o Será tá pior.  
**Henrique Luiz Sousa:** Так.  
**Eduardo Costa:** Eh, teve um caso lá, né, que protestaram contra a prefeitura echaram lá a prefeitura, tipo, ameaçaram.  
**Rudolfo Borges Oliveira:** Sì.  
**Eduardo Costa:** Aí teve alguém do governo que saiu. Então, acho que era do Ceará, era algumas cidades interior aí.  
   
 

### 00:04:31

   
**Rudolfo Borges Oliveira:** É Ceará. Isso é Ceará tá pior. Acho que Ceará tá pior que a Bahia. Mas é é aquela coisa, tipo, falaram um monte ali dação que aconteceu na lá no Rio, 120 mortos. Não sou a favor, evidentemente, mas aqui na Bahia, cara, a polícia que mais mata hoje no Brasil é a polícia da Bahia. Só que vai matando aos poucos.  
**Eduardo Costa:** Isso é, eu ouvi falar isso também, que em números eh na Bahia era bem mais, só que não é divulgado, né, dessa forma.  
**Rudolfo Borges Oliveira:** Mata cinco, não mata 120 de vez, sabe? Mas é que por isso é que mais mata hoje no Brasil.  
**Eduardo Costa:** Então assim, nem é divulgado, sabe?  
**Rudolfo Borges Oliveira:** Exatamente.  
**Eduardo Costa:** como se não acontecesse. Então, tava rolando isso também.  
**Rudolfo Borges Oliveira:** Exato. É só mais um dia, né? Um dia normal. Mas acho que pelo útimo número que eu vi, a polícia do Rio tava matando 800 por mês. Aqui tava matando quase o dobro já. A 1500 por mês já.  
**Eduardo Costa:** Ô louco, mas aí não é porque tem grandes operações, é o dia a dia mesmo, todo dia.  
   
 

### 00:05:25

   
**Henrique Luiz Sousa:** Caramba.  
**Rudolfo Borges Oliveira:** É o dia a dia.  
**Eduardo Costa:** Então,  
**Rudolfo Borges Oliveira:** Entra lá, mata os dois, aí outro dia mata mais dois. Aí vai conta gotas, né? Eu não sou a favor, evidentemente não sou a favor de matar ninguém, mas eh quem sente na pele, cara, acho que se não existe outra forma, infelizmente alguma coisa tem que ser feita, sabe? Porque realmente aqui tá tá feio mesmo.  
**Eduardo Costa:** mora mais aonde? Mais pro norte, mais para que lugar de Salvador ali é.  
**Rudolfo Borges Oliveira:** Eu eu não moro em Salvador, eu moro na região metropolitana, que é eu moro em Camaçari, né?  
**Eduardo Costa:** Ah, mas é na cidade mesmo, lá em cima.  
**Rudolfo Borges Oliveira:** Mas não moro na cidade. Eu moro, tem cidade lá, tem uma cidade mais Laur de Freitas, que é que liga com Salvador, onde fica o aeroporto.  
**Eduardo Costa:** Tô vendo aqui no mapa.  
**Rudolfo Borges Oliveira:** E aí logo depois lá de Freitas tem uma tem um rio, você vai avançando, subindo, tem um rio.  
**Eduardo Costa:** Tá, tem abrantes.  
**Rudolfo Borges Oliveira:** Depois desse rio tudo é Camaçari. Aí todas as praias é praia do Forte, Guajuba, tudo é Camaçari.  
   
 

### 00:06:27

   
**Rudolfo Borges Oliveira:** Eu moro em Abrandes. Pronto. Moro em Abrandes.  
**Eduardo Costa:** Ah, abrantes. Achei aqui.  
**Rudolfo Borges Oliveira:** Moro em Abrandes. Isso. Moro em Abrandes.  
**Eduardo Costa:** Tem até um outlet premium aí.  
**Rudolfo Borges Oliveira:** Isso é fica pertinho do outlete. Aí tem um pedágio. Um pouquinho depois do outlet. Eu moro antes do pedágio. Quem morar depois do pedágio também é complicado. Mas tem quem more, porque aí quem mora no depois do pedágio tem que não consegue fazer nada em Salvador, né? que aí tem que passar pelo pedago dia, é engarrafamento, você paga a taxa. Eu moro antes do pedágio. Eu moro eu moro em Abrantes. Mor em Abrantes, cara.  
**Eduardo Costa:** Aí é um pouco mais tranquilo.  
**Rudolfo Borges Oliveira:** A Camaçari acho que até pouco tempo atrás acho que era a quarta cidade mais perigosa do Brasil.  
**Eduardo Costa:** Oh no.  
**Rudolfo Borges Oliveira:** Mas como eu não moro na cidade, eu moro na mais na parte do litoral, aí eu não vejo tanto assim, sabe?  
   
 

### 00:07:19

   
**Rudolfo Borges Oliveira:** Eh, se bem que aqui perto tem uma comunidade aí que às vezes uns tiros que a gente dá para escutar daqui, mas nunca tive nada. Moro aqui h três, quatro, quase 4 anos, nunca tive nenhuma situação assim. Fora minha esposa que foi roubada, mas nada mais crítico assim, não.  
**Aurelio Saraiva:** Oi, gente.  
**Henrique Luiz Sousa:** Opa, acho que somos nós quatro hoje.  
**Rudolfo Borges Oliveira:** Opa.  
**Aurelio Saraiva:** E aí? E o que que tá pegando de bom aí?  
**Eduardo Costa:** A gente tá falando de problemas. de segurança no Brasil.  
**Aurelio Saraiva:** Ah, tem. Não sabia não.  
**Eduardo Costa:** Não, né?  
**Rudolfo Borges Oliveira:** esqueceu, né, Aurélio? esqueci  
**Aurelio Saraiva:** Ah, esqueci. Não, não, a gente não tem problema de segurança não, gente.  
**Henrique Luiz Sousa:** Falta Aurélio falar, não é só mato aí.  
**Aurelio Saraiva:** Não, pera aí. Agora a gente tá falando de segurança de quê? Eh, eh, cbernética ou ou de facções?  
**Eduardo Costa:** Segurança públ segurança pública mesmo, né? Mas o Aurélio se preocupa, pô.  
   
 

### 00:08:20

   
**Eduardo Costa:** Ele ele tem planos de voltar um dia, então acho que ele ele não ele não deve ter desligado totalmente aí do que tá acontecendo.  
**Henrique Luiz Sousa:** Ah, você pretende voltar um dia para cá, Aurélio?  
**Aurelio Saraiva:** Com certeza. Não, tô tô bem por dentro aí do caos que tá rolando.  
**Henrique Luiz Sousa:** Caramba, cara.  
**Aurelio Saraiva:** Ah, um dia sim, né? É bom, né? Brasil é bom, não é ruim.  
**Henrique Luiz Sousa:** É verdade.  
**Eduardo Costa:** A Você você concorda com aquela expressão Orel morando fora do do país, que é assim, morar fora do país é bom, mas é ruim e morar no Brasil é ruim, mas é bom.  
**Rudolfo Borges Oliveira:** Ah, mas ele vai voltar para Floripa, pô.  
**Aurelio Saraiva:** É, é para São Paulo.  
**Rudolfo Borges Oliveira:** É quase Europa.  
**Aurelio Saraiva:** Para São Paulo, nem f\*\*\*\*\*\*.  
**Rudolfo Borges Oliveira:** É quase  
**Aurelio Saraiva:** Isso eu só trocaria ruim para m\*\*\*\*. Morar que a que a frase a frase melhor é morar fora no Brasil é bom, mas é uma m\*\*\*\*.  
**Eduardo Costa:** Ô louco.  
**Aurelio Saraiva:** E morar no Brasil é uma m\*\*\*\*, mas é bom, né?  
   
 

### 00:09:12

   
**Henrique Luiz Sousa:** Eh, acho que em termos de clima e local e belezas naturais, tudo mais, o Brasil ganha de muitos lugares, né, cara?  
**Rudolfo Borges Oliveira:** boa. É bem isso aí mesmo.  
**Aurelio Saraiva:** Prz Lá ó lá, ó.  
**Henrique Luiz Sousa:** O problema é só o brasileiro que vive aqui, né?  
**Eduardo Costa:** Acho que as pessoas tal, o fato de você se sentir, sei lá, você tá quantos anos aí, você ainda se sente, você sente 100% parte assim de tudo, da cultura das pessoas, etc? Ou talvez isso nunca vai ser, né?  
**Aurelio Saraiva:** Não, não se parte de nada aqui ainda.  
**Eduardo Costa:** É, então tem gente que mora há 10 anos, fala idioma tudo, mas sabe, a pessoa meio que sempre se sente que não é assim, Yeah.  
**Aurelio Saraiva:** Não, você sempre vai ser sempre vai ser sempre vai ser estrangeiro.  
**Henrique Luiz Sousa:** É, você tá quanto tempo aí?  
**Rudolfo Borges Oliveira:** A sua filha é espanhola, é que da hora.  
**Aurelio Saraiva:** Minha filha, minha filha é, é, mas me mas é ela tá com 9 meses, vai fazer 10 agora, né?  
**Henrique Luiz Sousa:** Você tá quanto tempo aí?  
**Aurelio Saraiva:** E aí, mas mesmo ela assim, beleza, ela é espanhola, mas ela sempre vai ser eh imigrante também, sabe?  
   
 

### 00:10:10

   
**Henrique Luiz Sousa:** S  
**Aurelio Saraiva:** Ela nunca vai ser 100%.  
**Rudolfo Borges Oliveira:** Entendi.  
**Aurelio Saraiva:** Por quê? Porque a gente não a gente não conhece a cultura espanhola, então ela não vai aprender a cultura espanhola com com a gente.  
**Rudolfo Borges Oliveira:** Sim. Sim, sim, verdade.  
**Aurelio Saraiva:** Ela vai conhecer alguma coisa na rua, mas é é um fragmento, né?  
**Henrique Luiz Sousa:** Você tá há quanto tempo aí, ô Aurélio?  
**Aurelio Saraiva:** É dois anos um pouquinho assim.  
**Henrique Luiz Sousa:** Do anos. É agora que tá começando a se familiarizar um pouquinho mais, então, né? Entender melhor como as coisas são por aí, como que é a cultura e tudo mais.  
**Aurelio Saraiva:** É, não é agora que já se adaptou um pouquinho mais, né? Então tá mais tranquilo. Agora já temos rotina, né?  
**Henrique Luiz Sousa:** Uhum. M. Bom, gente, eh queria dar uma passada rápida sobre o o andamento aí da migração que a gente tá fazendo aqui em Collections e Finops.  
**Rudolfo Borges Oliveira:** Sì.  
**Henrique Luiz Sousa:** Eh, a gente tá sempre atualizando aqui, né, para fazer a revisão junto com o Pedro.  
   
 

### 00:11:21

   
**Henrique Luiz Sousa:** Pedro tem aquele dashzinho que apresenta de forma diferente, mas acho que por dentro do épico aqui também funciona pra gente conversar. Eh, nessa última semana a gente conseguiu fechar alguns eh épicos que a gente tava em andamento, né? Então, a gente fechou Billing em Invoice, eh acho que F engine também, né? e collection já tava fechada. Eh, repossession a gente eh tinha concluído também, mas aí o Kid achou um um ponto ali que dava conflito e abriu um novo card para fazer esse ajuste, né? Então agora ele tá em code review também. E acho que o mais crítico é serve, sim, né? Aí Rodolfo, se você quiser dar uma comentada de como que tá o andamento também.  
**Rudolfo Borges Oliveira:** Eu acho que service tinha aqueles pontos de dos backoffices, né, dos dos fronts, né, mas nós avançamos semana passada, já entregamos já a tela ali de que bloqueia a edição. Tá faltando só a alteração do link, que aí se de fato fica no green care. Eh, tava faltando o code review também aprovação do pessoal. O Reginaldo aprovou, mas continua travado. Daí eu vi que tava travado ali.  
   
 

### 00:12:41

   
**Rudolfo Borges Oliveira:** Eu vi hoje, na verdade, agora quando entrei ele aprovou. Hoje entrei, vi que tá travado. Aí eu vou dar uma olhada ali para entender o o porque se é aprovação de alguém de negociation. Aí eu vi que o o Reginaldo estava lá no no eh entre os membros, mas eu vou entender ali porque não destravou o merge. Mas na teoria essa parte de fronte já já foi. Falta fazer aquela gravar os vídeos, né? Gravar o vídeo com instrução e colocar o link ali para pra documentação. Eh, e tem uma tesque de bloqueio dos end points de alteração lá no no service, que é essa eu tô tocando. Mas é simples também. Na verdade, eu já fiz a parte dela, falta só mudar os testes. Tá quebrando ali, resistar os testes para poder a gente avançar.  
**Aurelio Saraiva:** Так, Na parte de service ali tem o link lá pro Gink. A gente alterou o link do Winc pro backoffice.  
**Rudolfo Borges Oliveira:** Isso é esse que tá em PR aberto ali que o Reginaldo aprovou, mas não liberou o o Mérgio lá no Grincar.  
   
 

### 00:13:40

   
**Aurelio Saraiva:** Tá legal. E outra outra coisa, eh, e a gente já fez as alterações em service para usar V2, já tá com Flag, tá? Outra dúvida, eh, a gente conseguiu alinhar com relação a sobre os dados da tabela de deor, os dados de PII em relatórios e queres analíticas?  
**Rudolfo Borges Oliveira:** Exatamente. Tá com todo com fature flag. Iso. Eu acho que a gente tinha a gente ia seguir com view,  
**Aurelio Saraiva:** Como é que ficou isso?  
**Rudolfo Borges Oliveira:** mas isso não andou não, então eu eu acabei a gente segue persistindo os dados, a gente só não altera.  
**Aurelio Saraiva:** Uhum.  
**Rudolfo Borges Oliveira:** a gente meio que tá seguindo um padrão de todo mundo ali que a gente persiste, mas não altera.  
**Henrique Luiz Sousa:** Ah.  
**Rudolfo Borges Oliveira:** Então, a parte de alteração a gente tirou, mas os dados seguem sendo persistidos por lá.  
**Aurelio Saraiva:** Tá beleza. Mas os dados estão sendo persistidos lá em servicing. Eh, a gente escuta, tá escutando evento para persistir os dados, long created para persistir os dados, tá?  
**Rudolfo Borges Oliveira:** A gente escuta o evento do o low created.  
   
 

### 00:14:45

   
**Aurelio Saraiva:** Aí a gente vira lá pelo V2, né? E se tiver o perso ID, a gente sobra escreve os dados.  
**Rudolfo Borges Oliveira:** Exatamente. É.  
**Aurelio Saraiva:** Tá, então a gente tá sincronizando, tá tá sincronizando pelo menos read only tá tá disponível na base, tá?  
**Rudolfo Borges Oliveira:** Isso. Exatamente. Isso mesmo.  
**Aurelio Saraiva:** Mas aí o código Rub ali Point, ele não escreve mais nada nessas tabelas.  
**Rudolfo Borges Oliveira:** Isso. Exatamente. Exatamente.  
**Aurelio Saraiva:** Só quem escreve nessa tabela é o Kafka.  
**Rudolfo Borges Oliveira:** Eh, isso era esse esse essa testa que tá lá no nosso board que eu tô bloqueando ali onde point de de escrita, né?  
**Aurelio Saraiva:** Tá, entendi. Aí se p a gente vai remover depois, né?  
**Rudolfo Borges Oliveira:** Que é que vinha do green car. É, eu eu tô subindo uma fiture flag ali só para poder bloquear, mas depois a gente vai ter que voltar removendo todas essas fit flags aí, provavelmente remover também.  
**Aurelio Saraiva:** Tá legal. É. E aí quem gente tiver conectado nele, tiver tendo 404, tá tudo bem, tá?  
   
 

### 00:15:32

   
**Henrique Luiz Sousa:** de novo.  
**Aurelio Saraiva:** Eh, deixa eu ver.  
**Rudolfo Borges Oliveira:** Perfeito. É isso aí do dos fronts foi essa estratégia que eu tinha comentado. A gente conseguiu subir a tela. Então quem vai pra tela, eu eu coloquei uma flagzinha lá também. Então stage já tá assim. Produção segue ainda com a edição. Stage já tá bloqueando ali com aquela mensagem. Quem vai pra tela direto cai na cai na mensagem. Quem vai a partir do Greencare já vai ser redirecionado direto lá pro backoffice porque a gente tá alterando o link lá no back no greenc.  
**Aurelio Saraiva:** Tá. A a alteração em fund eligil, eh, o que que é que tem que ser fazer lá para V2? Ah, porque porque F eh elegibility el ele usa sempre uma versão eh congelada, né?  
**Rudolfo Borges Oliveira:** É só mudar o gator também. Vai ser um Gate.  
**Aurelio Saraiva:** Ele sempre ele nunca acessa o último a última informação, né?  
**Rudolfo Borges Oliveira:** Ele usa, ele usa sempre a versão. Eu acho que o único que não usa a versão é o biling que usa a partir de CPF.  
   
 

### 00:16:30

   
**Aurelio Saraiva:** Usa parp, né? Mas o f eleg eh elegibility eh sempre usa a versão, tá?  
**Rudolfo Borges Oliveira:** Isso.  
**Aurelio Saraiva:** Então, não sei, vale só dar uma checada aí, tá? Para não se para não pegar a última versão de Person aí, tá? V2, tá? Porque não pode, tá? Dá uma checada, tá? Dá, dá uma checada.  
**Rudolfo Borges Oliveira:** Ah, tá.  
**Henrique Luiz Sousa:** Eh, esse é relacionado ao Knab.  
**Aurelio Saraiva:** Por quê?  
**Rudolfo Borges Oliveira:** Eu tenho esse ponto.  
**Aurelio Saraiva:** Porque quando eu faço isso, quando eu vou gerar o knab, né, e fazer a sessão, tá? Eh, tem que ser os dados da assinatura do contrato, tá? Tá. Exceto, tá? exceto quando ocorre, por exemplo, em algumas situações, é, ah, eu dou erro no Knab porque o endereço da pessoa tava errado com CP errado, beleza?  
**Rudolfo Borges Oliveira:** Ah, tá.  
**Aurelio Saraiva:** Aí eles vão lá e alteram essas coisas, tá? E aí muda o número da versão lá para poder corrigir isso, tá?  
   
 

### 00:17:11

   
**Rudolfo Borges Oliveira:** Hum. Ah, beleza.  
**Aurelio Saraiva:** Mas só para lembrar, porque não pode pegar a última versão para gerar o fund, eh, o queab fund, tá?  
**Rudolfo Borges Oliveira:** Tem que comentar na dele que eu acho que o o Samuel puxou isso na sexta-feira. Mas comentando que aí vai usar o end point de histórico.  
**Aurelio Saraiva:** Isso é aí tem que no caso desse ponto aí ser pelo de ponte histórico, tá?  
**Rudolfo Borges Oliveira:** Sim. Beleza, fechado.  
**Henrique Luiz Sousa:** Eh, eu fale, eu estava falando na semana passada com a Valquíria, ela comentou eh que o F engine também tem relação ali com a geração do de Knab.  
**Aurelio Saraiva:** Eu  
**Henrique Luiz Sousa:** E ela falou exatamente isso também. Ele falou que em F Engine eles precisam que seja a versão do contrato para que a geração do KNAB eh do arquivo lá do do Knab não seja afetada também.  
**Aurelio Saraiva:** fale de bate em perso. Não lembrou.  
**Rudolfo Borges Oliveira:** Bate em perso.  
**Henrique Luiz Sousa:** É que esse aí é até aquele ponto que eu pedi para você para você dar uma olhada lá, Rodolfo.  
**Aurelio Saraiva:** А Так.  
**Rudolfo Borges Oliveira:** Sim, sim.  
**Henrique Luiz Sousa:** Você conseguiu chegar a ver ainda?  
**Rudolfo Borges Oliveira:** Cara, eu eu dei uma olhada lá, mas a nossa alteração de fato, a gente remove a versão, mas eu não consegui ver essa dependência que ela comentou ali com o Kinab, né?  
   
 

### 00:18:21

   
**Henrique Luiz Sousa:** Угуm.  
**Rudolfo Borges Oliveira:** Eu não cheguei a ver se não cheguei a esse ponto ainda, não. Eu comecei na sexta a dar uma olhada ali, mas não, mas aí até seguindo a minha estratégia de fund, se for de fato kinab, aí a gente vai ter que criar uma card ali para poder remover o que nós fizemos, na verdade, mudar o end point, né?  
**Henrique Luiz Sousa:** Угу.  
**Rudolfo Borges Oliveira:** Passar, consultar histórico, que esse já foi já com a gente já removeu a versão desse aí.  
**Henrique Luiz Sousa:** Boa. Beleza. Eh, acho que como pendências ainda que nós temos é entender um pouquinho melhor essa questão do KINAB e quais são as aplicações. Então, se é só em funding eligibility ou se file engine também entra, né?  
**Rudolfo Borges Oliveira:** Sim, eu vou gravar, eu vou gravar o vídeo essa semana porque como já tem ali já o serviço aí, a página em em stage,  
**Henrique Luiz Sousa:** e puxar o alinhamento lá com relações para que eles fiquem a par do do processo, né? Boa.  
**Rudolfo Borges Oliveira:** já dá para gravar ali como vai ficar a experiência, né?  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** Aí eu já vou gravar e aí eu coloco o link lá para doc também que eu vou subir lá no confuso, né, com orientações sobre esse processo.  
   
 

### 00:19:33

   
**Henrique Luiz Sousa:** Maravilha. Beleza.  
**Rudolfo Borges Oliveira:** Aí fora isso, tem aquele ponto lá do que o Auri trouxe lá do Ari trouxe do Authentication, né? Eh, na quinta-feira ele tinha comentado que ele iria coletar um novo dataset com ele tinha que refinar um pouco mais a querer e aí na sexta ele ficou ausente, acho que muita gente acabou ali pegando, emendando. E aí ele ficou de me entregar essa informação hoje. Eu vou pingar ele para ver se ele me passa esse dataset. Aí eu vou seguir ali com script. Mas pelo que ele começou a analisar na quinta, parece que o impacto era menor. Tinha inicialmente 372 contas. Parece que eram eram reduzir bastante esse esse número aí.  
**Henrique Luiz Sousa:** E se a gente não fizer nada do nosso lado, tem algum impacto?  
**Rudolfo Borges Oliveira:** Teria que dar uma olhada lá como funcionaria esse processo de criação de novos. Acho que não, porque se chegar novos clim no futuro a gente vai somar, né? É, fica estranho ter uma conta, uma personflaim, né?  
**Henrique Luiz Sousa:** Uhum. É perguntando isso pra gente pensar se a gente não foca primeiro na em finalizar Collection ofops e deixa isso no backlog, né?  
   
 

### 00:21:05

   
**Henrique Luiz Sousa:** Se não tiver impacto, talvez faça sentido. Pensando que são menos de 300 contas agora, a gente põe no backlog e a hora que tiver um tempo mais tranquilo, a gente faz esses ajustes.  
**Rudolfo Borges Oliveira:** É possibilidade.  
**Henrique Luiz Sousa:** p\*\*\*\*.  
**Rudolfo Borges Oliveira:** É, eu eu comecei a analisar ali o esse fluxo na sexta porque tem aquele outro ponto lá que tá rolando, não é tão frequente. Geralmente rola ali duas, três mensagens da LQ é por semana também nesse fluxo de do authentication que é do account, né? Basicamente eh chega primeiro o e-mail e porque são dois eventos, né? Cada claim ele gera um evento que vai para SKS. Então a gente consome primeiro a mensagem do e-mail ou de um do telefone e depois a consumir a mensagem do CPF. E aí acho que ele não consegue lincar, né? Quando ele vai tentar gravar lá o e-mail, ele não tem o CPF ainda. E aí ele vai pro DLQ.  
**Aurelio Saraiva:** É, o ponto é que o o que que acontece ali, tá?  
**Rudolfo Borges Oliveira:** Э  
**Aurelio Saraiva:** Quando eu recebo um evento de do clan e-mail ou telefone modificado, tá? Eh, ele tenta ver, ele só tenta verificar se existe uma peça com aquela coun, tá?  
   
 

### 00:22:26

   
**Aurelio Saraiva:** Ele não tá nem verificando pelo CPF, ele tá verificando pela coun ali. Se não existir, ele não faz nada. Então, nesse caso aí eh eu entendo que talvez eh não deveria se lançar um erro, tá? E e simplesmente deveria ser ignorado, tá? Não precisaria mandar para uma DLQ nesse caso, tá? Por quê? Porque o que pode estar acontecendo seja uma eh inconsistência eventual aí, porque tá chegando o e-mail de porque assim são vários eventos, tá? Tá chegando o evento de e-mail primeiro do CPF, quando deveria chegar o CPF primeiro, tá?  
**Rudolfo Borges Oliveira:** Sì.  
**Aurelio Saraiva:** E aí quando rola o CPF, aí sim eu vou pegar um person, vou associar o account ID, né? E quando eu gerar o account ali, eu bato lá em authentication, eu faço uma request, pego todos os telefone e salvo também. Ou seja, então o CPF, o CPF ele já vai pegar tudo que precisa. Então se chegou e-mail, telefone e depois, por exemplo, tá, e não tem um account, poderia ser descartado esse esse e-mail aí, tá?  
**Rudolfo Borges Oliveira:** Ah, tá, entendi.  
   
 

### 00:23:28

   
**Aurelio Saraiva:** Não precisaria ser tratado como erro, tá? Então aí eu acho que isso aí deve deve tirar os ruídos aí que tá rolando com DLQ, sabe?  
**Rudolfo Borges Oliveira:** Tá beleza. Então, fechou. Exatamente. Tá acontecendo.  
**Aurelio Saraiva:** Isso para mim, isso vai gerar ruído e é é complicado de gerenciar aí, né?  
**Rudolfo Borges Oliveira:** Não, exatamente não.  
**Aurelio Saraiva:** Mas como chegando chega o CPF primeiro, CPF bate nota de queixo, pega o jado completo, tá?  
**Rudolfo Borges Oliveira:** Beleza. Exatamente tá acontecendo. Chega primeiro o e-mail, depois a gente consome o CPF e aí essa mensagem do e-mail dá um erro. E aí acho que faz sentido a gente tratar porque tá gerando os eh tá sempre notificando a gente ali no canal, né, de de notificações, não.  
**Aurelio Saraiva:** É, o que eu pode fazer no máximo é gerar um uma entrada no log, né? Só avisando que a gente descartou aquele aquele clan ali, porque não foi encontrado um CPEF com aquele account ali, né? Pelo menos pra gente ter registro aí, não ficar seco, né?  
**Rudolfo Borges Oliveira:** Beleza, fechado.  
   
 

### 00:24:22

   
**Rudolfo Borges Oliveira:** Beleza? Bom, eu vou eu vou fazer o seguinte, eu vou pegar aqui o dataset com a gente tem a noção do tamanho. E aí eu coloco na trad lá e a gente decide se segue agora, se segura um pouco.  
**Eduardo Costa:** Mas teria que fazer algo além da do da atualização direto no banco de dados lá que a gente tinha pensado inicialmente.  
**Rudolfo Borges Oliveira:** Vamos ver o que faz sentido.  
**Eduardo Costa:** Угуm.  
**Rudolfo Borges Oliveira:** Não, aí são duas coisas diferentes. Essa correção ali fazer o skip ali é uma coisa que tá gerando as notificações, por mais que seja o mesmo fluxo, né? São coisas diferentes. Eu acho que lá em em account eles vão account, não, lá em authentication eles vão remover essas contas, né, essas essas entradas lá, porque não faz sentido ter uma uma autenticação só com CPF, porque ele não vai conseguir nunca usar essa logar, né, partir com só com CPF. Então eles vão vão remover para não ficar sem consistência e eles queriam que a gente removesse do nosso lado também para poder meio que meio equip que parar nas dois lados. Mas eu acho que aí não sei o Aurélio aqui entende mais, conhece mais o fluxo. Eu acho que não tem impacto se a gente não remover, né?  
   
 

### 00:25:31

   
**Rudolfo Borges Oliveira:** Aliás, pode ter um impacto porque se uma pessoa tentar criar uma nova conta no futuro, acho que vai ter um novo ID, só que já vai ter essa conta criada aqui do nosso lado com ID diferente, com associada  
**Aurelio Saraiva:** Ah, é, eu acho que eles vão remover.  
**Rudolfo Borges Oliveira:** ao mesmo CPF. Faz sentido, que eles vão remover lá da base deles.  
**Aurelio Saraiva:** Eh, eu acho que vai rolar um, vai rolar só um pet, tá? A minha minha suspeita assim assim, não vai dar nenhum nenhum tipo de conflito, tá? Simplesmente eu acho que vai chegar uma futuramente um evento de CPF, uma client, né, com novo account ID e ele deve fazer uma substituição do do account ID que tá naquela persa, tá? Se ela existir, eu acho que isso que eu, se eu não me engano, eu acho que esse é o comportamento, tá?  
**Rudolfo Borges Oliveira:** Tá, entendi.  
**Aurelio Saraiva:** Porque e eu lembro que tenho certeza que eu eu não previ o cenário que a gente poderia chegar o eh dois dois account, né, com ID diferente CPF, tá? Porque a gente nunca deletou conta, tá?  
**Rudolfo Borges Oliveira:** Sim, sim. Sim. É, eu como eu tô dando uma olhada ali no no fluxo para ver se esse outro problema também, eu já valido esse comportamento, eu coloco na trade.  
**Aurelio Saraiva:** É uma coisa que eu acho que tem que fazer, tá? Eu já para deixar no backlog. Eh, a gente tem que escutar o evento da Clan de CPF do tipo revogado e aí desassociar a perso, tá? Isso a gente vai precisar fazer, tá? Então assim, se a gente já tivesse, por exemplo, esse evento aí, tá?  
**Rudolfo Borges Oliveira:** Não.  
**Aurelio Saraiva:** Eh, a hora que a gente deletasse a conta lá, ia dar só como revogado e a gente ia resolver esses casos dentro de pers, tá?  
   
 

### A transcrição foi encerrada após 00:27:42

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr