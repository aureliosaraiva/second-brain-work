# **ð Observações**  

 out. 23, 2026

## **NFs - RECEITAS**

convidado [Guilherme Silva](mailto:guilherme.silva@creditas.com.br) [Milena Figueiredo](mailto:milena.figueiredo@creditas.com.br) [Rodrigo Soares](mailto:rodrigo.soares@creditas.com) [Gabriela Mendonça](mailto:gabriela.mendonca@creditas.com.br)

Anexos [NFs - RECEITAS](https://calendar.google.com/calendar/event?eid=NmVkMXI2aTM3ZXJsbWl0a29tZWY4ZGNpbGsgZ3VpbGhlcm1lLnNpbHZhQGNyZWRpdGFzLmNvbS5icg)

Registros da reunião [Transcrição](https://docs.google.com/document/d/18ix1SpiCqXK2i0dldF3je5FvuT6WLaJqbh4j0FInIsQ/edit?usp=drive_web&tab=t.7skh1yty9t7s) [Gravação](https://drive.google.com/file/d/186cVhvzGBiauCAUUznHEdfJ7Mge5sU5p/view?usp=drive_web) 

  
  

### **Resumo**

Reunião de faturamento tratou planilhas, notas fiscais e validações via Jira.  
  
**Atualização de faturamento e notas**  
Atualização de planilhas de faturamento e notas fiscais com tratamento de valores zerados.  
  
**Geração e chamados no Jira**  
Geração de faturamento via macro e preenchimento de chamado no Jira.  
  
**Divergências e cronograma de envio**  
Investigação de divergências contratuais e alinhamento do cronograma de faturamento.

  
  

### **Decisões**

## **Alinhada**

  - **Discriminação de descontos no painel de benefícios** A equipe alinhou a adição de colunas no painel de benefícios para detalhar o valor real e o desconto aplicado, respondendo ao questionamento do Endbank.

  
  

### **Próximas etapas**

  - \[Milena Figueiredo\] Atualizar link: Atualizar o link na planilha de faturamento Fintec utilizando o link da receita portfólio do mês atual até o edit.
  - \[A equipe\] Validar faturas: Marcar OK na coluna AE da planilha de notas fiscais portfólio para todos os casos que já possuem aprovação.
  - \[A equipe\] Abrir chamado Jira: Criar uma solicitação no Jira e anexar os arquivos das notas fiscais gerados para que seja feita a emissão.
  - \[Guilherme Silva\] Corrigir boletos: Demonstrar a correção dos arquivos de boletos que foram anexados incorretamente anteriormente.
  - \[Milena Figueiredo\] Solicitar pagamento: Enviar e-mail para a equipe responsável solicitando a data possível de pagamento após o envio das notas.
  - \[Milena Figueiredo\] Solicitar acesso: Solicitar acesso ao sistema via IAM para permitir a consulta de dados necessários.
  - \[Milena Figueiredo\] Restaurar acesso MDO: Restabelecer o acesso pessoal ao sistema MDO para consulta de informações.
  - \[Milena Figueiredo, Guilherme Silva\] Atualizar Painel de Benefícios: Adicionar uma coluna discriminando o valor original e o desconto aplicado conforme solicitado na revisão das receitas.
  - \[Milena Figueiredo\] Solicitar Correção de Dados: Pedir para que Ágata diferencie os contratos de LCK 1 e LCK 2 nas bases de dados para evitar erros de numeração.
  - \[Guilherme Silva, Gabriela Mendonça\] Aprimorar Processo de Receitas: Desenvolver e acompanhar a nova lógica de conferência para as receitas do Ang.
  - \[Guilherme Silva\] Verificar Contatos OT: Consultar o time da OT para obter os dados de contato atualizados da SRM após a aquisição da Empírica.
  - \[Milena Figueiredo\] Enviar Retificação: Enviar e-mail para a Lick corrigindo as divergências identificadas nos contratos.

  
  

### **Detalhes**

**Atualização da Planilha de Faturamento Fintec e Links de Portfólio**: O problema discutido foi a alteração no processo de emissão de notas fiscais ocorrida no mês anterior, o que exigia a atualização correta dos links nas planilhas de faturamento. Guilherme Silva argumentou que era necessário copiar o link da planilha de notas fiscais de portfólio do mês de outubro até o termo "edit" e colá-lo na planilha de faturamento Fintec, enquanto Milena Figueiredo acompanhou o procedimento para garantir a extração adequada dos dados por meio de \*import range\*. A decisão tomada foi a de que Milena Figueiredo atualizaria o link conforme as orientações repassadas por Guilherme Silva para padronizar o caminho de emissão.

-----

**Averiguação de Aprovações e Tratamento de Valores Zerados nas Notas Fiscais**: O problema consistia em identificar os casos aprovados na coluna AE e tratar os valores zerados decorrentes de repasses e boletos com saldo neutro. Guilherme Silva mencionou que apenas o caso \*Crivert Home\* contava com aprovação manual, enquanto \*enda\*, \*vertuto\*, \*Angá\* e \*Krelic\* ainda careciam de aprovação completa, além de apontar um erro de nomenclatura em algarismos romanos no \*Fidic Tempos 4\* que impedia a localização correta pelo sistema. A decisão final, executada por Milena Figueiredo com a validação de Guilherme Silva, foi a de registrar os status corretos para os casos aprovados e omitir o envio de dados desnecessários para as notas com saldo zerado após a conferência cruzada no painel.

-----

**Geração de Notas Fiscais via Macro e Preparação para Envio no Jira**: O problema abordado foi a execução da macro de geração de faturamento e a preparação para o envio dos arquivos gerados. Milena Figueiredo acionou a macro no sistema de faturamento Fintec, resultando na criação de 98 notas fiscais salvas na pasta designada do Google Drive, ao passo que Guilherme Silva solicitou uma conferência do valor total de 2.210.780,66 reais para assegurar a correspondência com os dados aprovados. Rodrigo Soares esclareceu o comportamento de marcação automática da macro, e a decisão estabelecida foi a de prosseguir com o armazenamento dos arquivos no drive para posterior abertura de chamado no Jira direcionado a Caio Duarte.

-----

**Preenchimento do Chamado no Jira e Adição de Participantes**: O problema envolveu o preenchimento adequado dos campos do ticket no Jira para o mês de referência. Milena Figueiredo relatou dificuldades iniciais para localizar o chamado anterior de exemplo, mas Rodrigo Soares encontrou o registro associado a Caio Duarte (responsável por soluções financeiras e contabilidade). A decisão tomada foi a de que Milena Figueiredo preencheria o ticket com o mês de outubro, inseriria o montante total de 2.210.780,66 reais, e incluiria Gabriela Mendonça no ticket para acompanhamento, momento em que as partes conversaram brevemente sobre o tempo de prestação de serviços na empresa.

-----

**Acompanhamento da Emissão e Análise de Contratos Ausentes no Home e Alto**: O problema consistiu no questionamento levantado por Amanda sobre contratos não localizados nas bases de home e alto. Guilherme Silva sugeriu tentar contatar Evely para agilizar a emissão das notas devido ao afastamento de Caio por férias, e Gabriela Mendonça utilizou a ferramenta Kipon para consultar o novo organograma e localizar analistas. A decisão foi a de que Milena Figueiredo avaliaria a necessidade de solicitar acessos adicionais via IAM para consultar as bases no Cobana e responder aos questionamentos sobre os contratos.

-----

**Investigação de Divergências na Numeração de Contratos com o Banco**: O problema identificado foi a divergência entre os números finais dos contratos gerados no sistema e os registros reconhecidos pelo banco, apresentando uma diferença de menos um dígito (como finais 97 versus 98). Guilherme Silva analisou os dados no Cobana e em registros físicos, debatendo o tema com Milena Figueiredo, Rodrigo Soares e Gabriela Mendonça, que exploraram ferramentas como o MDO e o backoffice. A decisão adotada foi a de registrar a ocorrência e encaminhar para a equipe técnica caso o erro de comunicação bancária volte a se repetir.

-----

**Esclarecimento sobre Regras de Emissão de Boletos via Cobana versus Service**: O problema abordado foi a compreensão das diferenças operacionais na emissão de boletos entre as plataformas internas. Gabriela Mendonça explicou que o \*Service\* possui travas automáticas para valores, descontos e descrições padronizadas vinculadas ao Cobana, enquanto casos de sinistro de auto, situações fora de plataforma, BCED e PJ exigem emissão direta no Cobana, ambiente que não registra o login individual da pessoa operadora para fins de rastreabilidade. A decisão foi a de utilizar essas premissas para fundamentar o fluxo de emissão, enquanto Milena Figueiredo prosseguiu com a atualização manual dos dados de contratos como o de Gabriel Henrique Caxeta.

-----

**Correção de Divergências de Benefícios e Atualização do Painel para o Endbank**: O problema discutido foi o questionamento de Amanda (Endbank) a respeito da divergência entre os valores previstos de benefícios e os apresentados no painel, gerada pela ausência de discriminação dos descontos aplicados. Guilherme Silva orientou Milena Figueiredo a inserir uma coluna entre as colunas P e Q no painel, adicionando o valor real de benefícios e calculando o valor aprovado mediante a subtração do desconto acordado. A decisão final foi a de que Milena Figueiredo realizaria essa alteração no painel e o reenviaria devidamente corrigido para Amanda antes de concluir os trâmites do mês.

-----

**Processo de Envio e Automação para Andbank**: Gabriela Mendonça abordou a transição de processos manuais para automação em sistemas relacionados a decisões judiciais, retomadas e baixa de vendas com o Knab e Andbank ([00:59:23](https://docs.google.com/document/d/1pfAJTeiFgWVuD6PZZw7208E3ZekpQWB6quQA5Hb_gSc/edit?ouid=108913238464406425154#heading=h.9zqcpgvhwro)). Guilherme Silva apresentou uma nova lógica para a conferência e o envio de informações de receitas, explicando que esse fluxo passará a ser o padrão após ajustes necessários ([01:00:27](https://docs.google.com/document/d/1pfAJTeiFgWVuD6PZZw7208E3ZekpQWB6quQA5Hb_gSc/edit?ouid=108913238464406425154#heading=h.f777b17nx7zc)). Milena Figueiredo mencionou a entrega de um plano ao líder Rafa até o final da semana e informou o envio de uma primeira versão para Gabriela na segunda-feira para recolher críticas e buscar melhorias no processo ([01:01:22](https://docs.google.com/document/d/1pfAJTeiFgWVuD6PZZw7208E3ZekpQWB6quQA5Hb_gSc/edit?ouid=108913238464406425154#heading=h.wxm7nku830op)).

-----

**Discrepâncias e Erros no Painel de Receitas**: Guilherme Silva relatou ter identificado inconsistências nos valores e na quantidade de boletos ao conferir a base de aprovação de receitas e o painel ([01:04:13](https://docs.google.com/document/d/1pfAJTeiFgWVuD6PZZw7208E3ZekpQWB6quQA5Hb_gSc/edit?ouid=108913238464406425154#heading=h.o819xirk6o59)). Guilherme constatou que a planilha utilizada para LCK era a mesma da True, gerando contagens incorretas, como 171 boletos em LCK 2 e divergências em relação aos valores esperados ([01:05:26](https://docs.google.com/document/d/1pfAJTeiFgWVuD6PZZw7208E3ZekpQWB6quQA5Hb_gSc/edit?ouid=108913238464406425154#heading=h.cs2261lypb1)). Milena Figueiredo questionou inicialmente os números com base nos repasses, e o consenso foi de que o painel precisará ser refeito com os dados devidamente corrigidos ([01:04:13](https://docs.google.com/document/d/1pfAJTeiFgWVuD6PZZw7208E3ZekpQWB6quQA5Hb_gSc/edit?ouid=108913238464406425154#heading=h.o819xirk6o59)) ([01:06:31](https://docs.google.com/document/d/1pfAJTeiFgWVuD6PZZw7208E3ZekpQWB6quQA5Hb_gSc/edit?ouid=108913238464406425154#heading=h.zf9fxnf2xdn1)).

-----

**Padronização de Contratos e Evidências**: Milena Figueiredo e Guilherme Silva discutiram as diferenças nos formatos de retorno dos bancos, destacando que o Endbank realiza a conferência por contrato e CPF/CPI, diferentemente de outros bancos que utilizam a cédula de crédito imobiliário ([01:07:31](https://docs.google.com/document/d/1pfAJTeiFgWVuD6PZZw7208E3ZekpQWB6quQA5Hb_gSc/edit?ouid=108913238464406425154#heading=h.y9ctiwhbn8cm)). Milena decidiu registrar e manter documentados em conversa os números de contratos enviados incorretamente por Amanda para servir como evidência em caso de novas dúvidas ou auditorias ([01:08:23](https://docs.google.com/document/d/1pfAJTeiFgWVuD6PZZw7208E3ZekpQWB6quQA5Hb_gSc/edit?ouid=108913238464406425154#heading=h.809lp7kqduwy)).

-----

**Cronograma de Faturamento e Prazos de Aprovação**: Guilherme Silva detalhou o cronograma de faturamento, indicando que a data de corte de outubro é o dia 20, o envio para aprovação dos fundos ocorre no dia 21, o prazo de resposta estende-se até o dia 29 e o envio das notas fiscais vai até o dia 30 ([01:11:57](https://docs.google.com/document/d/1pfAJTeiFgWVuD6PZZw7208E3ZekpQWB6quQA5Hb_gSc/edit?ouid=108913238464406425154#heading=h.vucefeg5is1m)). Guilherme explicou que a equipe não aguarda necessariamente o dia 29 para realizar cobranças caso os retornos demorem ([01:12:50](https://docs.google.com/document/d/1pfAJTeiFgWVuD6PZZw7208E3ZekpQWB6quQA5Hb_gSc/edit?ouid=108913238464406425154#heading=h.o1qj2wt9oweu)). Milena Figueiredo verificou com Vinícius a emissão de notas, priorizando a Verte devido aos prazos da tesouraria ([01:13:50](https://docs.google.com/document/d/1pfAJTeiFgWVuD6PZZw7208E3ZekpQWB6quQA5Hb_gSc/edit?ouid=108913238464406425154#heading=h.4i95azyu6h8z)).

-----

**Quarentena de E-mails e Atualização de Contatos**: Milena Figueiredo relatou que o envio conjunto de todas as bases da Canastra resultou em bloqueio por quarentena de e-mail, diferentemente de outros bancos onde dados sensíveis foram removidos ([01:14:48](https://docs.google.com/document/d/1pfAJTeiFgWVuD6PZZw7208E3ZekpQWB6quQA5Hb_gSc/edit?ouid=108913238464406425154#heading=h.oumcssllsoeq)). Guilherme Silva pontuou que chamados de quarentena costumam ser resolvidos rapidamente ([01:15:45](https://docs.google.com/document/d/1pfAJTeiFgWVuD6PZZw7208E3ZekpQWB6quQA5Hb_gSc/edit?ouid=108913238464406425154#heading=h.1mzy0tj9hz6a)). Além disso, Milena apontou dificuldades para localizar novos contatos e e-mails após alterações corporativas (como a compra da Empírica pela SRM), sugerindo consultar Pedro ou a equipe de operações para obter orientações ([01:16:47](https://docs.google.com/document/d/1pfAJTeiFgWVuD6PZZw7208E3ZekpQWB6quQA5Hb_gSc/edit?ouid=108913238464406425154#heading=h.jp9t1r73bqmp)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=hugEdd8t-U90dZa0HQDlDxITOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 23, 2026

## **NFs - RECEITAS - Transcrição**

### **00:00:10**

  

**Guilherme Silva:** Boa, boa. E aí até um contexto para pra Gabi, esse processo de nota fiscal mudou no mês passado, né? Então, eh, de emissão, então até um pouco diferente com pra gente aqui também. Eh, a imi para começar vamos atualizar lá o link que fica na nos cheats de faturamento. Fintec. Boa. Eh, atualizar esse primeiro link mesmo, que aí é o que tá com a receita de setembro, né? A gente vai precisar colocar o de outubro. Eu lembro que tem até um regrinha para colocar até um certo ponto do link, né? Não sei se até o edit, como é que tá aqui? É até o edit.

**Milena Figueiredo:** colocar o geral aqui.

**Guilherme Silva:** A gente vai pegar o link lá da notas fiscais. Isso não, aquele lá mesmo que você tava. Isso aí a gente vai copiar até o edit,

**Milena Figueiredo:** Aí,

**Guilherme Silva:** até o sinal de interrogação do edit ali.

**Milena Figueiredo:** tá? Então, para colocar lá na planilha de faturamento fintec do time de notas fiscais, a gente vem no arquivo de receitas portfólio do mês, né, no caso que a gente tá trabalhando aqui a outubro.

  
  

### **00:01:37**

  

**Milena Figueiredo:** Copio até o link até edit e atualizo aqui no link da planilha do mês. Угуm.

**Guilherme Silva:** Exato. Boa. Aí tá atualizado o link, né? Tu indica que sim. O seu até tinha dado um chabuzinho quando a gente ia rodar macro. Espero que não dê. Mas ok. Pra gente conseguir agora também emitir, a gente precisa dar o OK lá na planilha mesmo de receitas portfólio daquelas que já foram aprovadas. Então a eh não, perdão, agora que eu vi. Você copiou de receitas portfólio? É de notas fiscais portfólio.

**Milena Figueiredo:** aqui.

**Guilherme Silva:** Isso. Sim mesmo.

**Milena Figueiredo:** Tá.

**Guilherme Silva:** Não, não,

**Milena Figueiredo:** Então é por isso que

**Guilherme Silva:** não é a planilha de receitas portfólio. Essa daqui, ó.

**Milena Figueiredo:** eu Qual planilha?

**Guilherme Silva:** R. Eu acho que tinha até mandado lá nos links que a gente estava usando.

**Milena Figueiredo:** Então, por isso que eu te perguntei essa planilha aqui, qual que era essa planilha aqui? É isso que eu estava te perguntando, não da receita cortólica.

  
  

### **00:02:55**

  

**Milena Figueiredo:** Então ela muda. Como que eu crio essa essa planilha aqui que foi

**Guilherme Silva:** Essa planilha é é você que criou no mês passado, é aquela que a gente duplica.

**Milena Figueiredo:** a aquela que a gente fizera e cria,

**Guilherme Silva:** Não, essa daí a gente não zera,

**Milena Figueiredo:** tá?

**Guilherme Silva:** né? A gente só duplica ela porque ela tem import range na aba auxílio da das receitas portfólio da planilha receitas portfólio.

**Milena Figueiredo:** Tá, porque aí ele puxa das receitas portfólio para cá e aí vai

**Guilherme Silva:** Isso.

**Milena Figueiredo:** então na nota fiscal ou emissão de nota fiscal aqui,

**Guilherme Silva:** Base na aba base.

**Milena Figueiredo:** tá?

**Guilherme Silva:** Boa aí.

**Milena Figueiredo:** Então, na verdade,

**Guilherme Silva:** Isso aí. Essa daí que você vai pegar até o edit e colar aí.

**Milena Figueiredo:** tá, então, só reformulando o caminho para deixar transcrito aqui. É por isso que eu tô falando. Eh,

**Guilherme Silva:** Ага.

**Milena Figueiredo:** na no arquivo do time de nota fiscal, para emissão de nota fiscal do faturamento Fintec Receitas, a gente tem que copiar o link da planilha notas fiscais, receita portfólio do mês que nós estivermos fazendo, tá aba base até o edit e copiar lá para que ele puxe a base, certo?

  
  

### **00:04:11**

  

**Milena Figueiredo:** OK.

**Guilherme Silva:** Boa. Aí agora sim tá atualizado, tá certinho. Aí agora lá na planilha de notas fiscais e receitas portfólio, aí sim a gente precisa dar o OK na coluna AE daqueles casos que a gente tem já a aprovação, que a gente já consegue eh emitir,

**Milena Figueiredo:** Так.

**Guilherme Silva:** que aí são aqueles casos que já estão com com OK. Não, eu acredito que seja só esses. Não sei se vocês acompanharam alguma outra aprovação fora esses.

**Milena Figueiredo:** Não, isso aqui na verdade eu só mudei porque são aqueles que realmente as o pessoal não faz a aprovação, vai à nota fiscal direto. Tam.

**Guilherme Silva:** Uhum. Eu mudei ali na mão também, até pra gente não se perder, o Crivert Home, que foi a qual o pessoal tava cobrando e a qual também a Joyce ali já deu de acordo para seguir. Eh, e aí os demais realmente faltam a aprovação, né, que seria o enda, não aprovou, o vertuto também não aprovou,

**Milena Figueiredo:** Угуm.

**Guilherme Silva:** o Angá também não aprovou, Krelic também não. E é isso.

  
  

### **00:05:18**

  

**Guilherme Silva:** A gente vai emitir então esses daí que tá com aprovação completa. Então aí lá na notas fiscais portfólio, na última coluna inclusive tem o filtro por gestor que fica mais fácil pra gente dar o OK ali e não esquecer de nenhum, principalmente dos Cris. Boa,

**Milena Figueiredo:** Tá. A gente vai começar pela caixa.

**Guilherme Silva:** canasta aprovado que não precisa para falar a verdade não.

**Milena Figueiredo:** Ah, já separa tudo,

**Guilherme Silva:** Na verdade já pode isso porque aí já dá um OK no em tudo já.

**Milena Figueiredo:** né, para colocar lá. Sei. Tá. Anastra. Bank precisa, Ang. Precisa, Li precisa. Província não, né?

**Guilherme Silva:** Aham.

**Milena Figueiredo:** Re também não. Verde. Precisa Roma precisa. Outro só pode ser a partir do dia primeiro, certo?

**Guilherme Silva:** Boa.

**Milena Figueiredo:** OK. E aí aqui é na parte da validação, certo?

**Guilherme Silva:** Uhum.

**Milena Figueiredo:** Só dar é literalmente OK, né?

**Guilherme Silva:** É só um OK mesmo. Tem esses casos que tem nota, o total tá como zero.

  
  

### **00:06:32**

  

**Guilherme Silva:** Esses casos você pode colocar como, não sei se OK ele vai chegar a emitir, mas a gente coloca um OK só para não dar não coloca o OK, perdão, para não enviar a informação que não precisa lá pro pessoal de que emite que esses daí.

**Milena Figueiredo:** OK. OK. não emitir

**Guilherme Silva:** Calma, só vamos confirmar.

**Milena Figueiredo:** tempos quatro aqui que tem

**Guilherme Silva:** É que não tá. Deixa eu ver.

**Milena Figueiredo:** o que que a gente precisa olhar aqui?

**Guilherme Silva:** Calma que eu tô olhando. Eh, esse é de server s 4. Esse é de alto. Alto normalmente não. Não deve ter mesmo. Só tô confirmando que que o do Tempos 4, eu sei que teve o boletos zerados mesmo por conta dos repasses, tipo entrou 15 boletos e teve repasse saída de 15 boletos, então no final deu mete zero.

**Milena Figueiredo:** M.

**Guilherme Silva:** Aí eu só tô confirmando o de saldo remanescente de alto que eu acho que puxou errado. os quatro alto. Tem dois casos aqui. Por que que errado?

  
  

### **00:08:04**

  

**Guilherme Silva:** Porque tá em número romano. Vou colocar aqui assim.

**Milena Figueiredo:** Então é bom sempre confirmar aqui no no quadro.

**Guilherme Silva:** É porque normalmente assim quando tá fazendo e olhando certinho, prestando atenção, a gente já consegue ter uma noção do que que tem de valores ali, né? Então, por exemplo, eu sabia que o de boleto tinha dado zero, então faz sentido. Agora aí tinha outro que tinha dado zero também. Aí para mim já não fez muito sentido, por isso que eu vim conferir. E porque tem quatro tá

**Milena Figueiredo:** é de repasse

**Guilherme Silva:** procurando. Já estou

**Milena Figueiredo:** R

**Guilherme Silva:** mais fácil fazer assim.

**Milena Figueiredo:** aqui é sempre esse aqui, né? O total que a gente Olha, zero. E você que tá mexendo aí, Guardar.

**Guilherme Silva:** Sim.

**Milena Figueiredo:** Eu falei, foi bem na hora que eu cantei. Eu falei, mas eu não mexi nada. Ah, tá.

**Guilherme Silva:** 49,

**Milena Figueiredo:** Porque bem na hora que eu cliquei no negócio o resultado.

**Guilherme Silva:** mas deu chabu no outro remanescente alto

  
  

### **00:09:57**

  

**Milena Figueiredo:** Que shabu que deu no outro.

**Guilherme Silva:** no de tempos no no doal.

**Milena Figueiredo:** de Rome. Não,

**Guilherme Silva:** também o de 10 de 2%.

**Milena Figueiredo:** o que que Deus chamou?

**Guilherme Silva:** Porque ele faz a procura com o nome que tá aí nesse quadrante, que no caso é Fidic tem os quatro em romano.

**Milena Figueiredo:** Sim.

**Guilherme Silva:** Antes tava quatro com número normal.

**Milena Figueiredo:** Ah,

**Guilherme Silva:** Aí por conta de aí

**Milena Figueiredo:** entendi. Sim, ele vai procurar o nome, não vai encontrar e não vai emitir.

**Guilherme Silva:** eh aqui

**Milena Figueiredo:** Ah, e da um do Lak do também tem que colocar aqui ou ele vai puxar direto porque é o mesmo? Como a secretizadora é a mesma, o CNPJ a mesma, ele já considera ou não?

**Guilherme Silva:** eh só um minutinho que eu já respondo para senão no no próximo pode ter que dê

**Milena Figueiredo:** Tá bom.

**Guilherme Silva:** problema de novo. Eh, fundo da parção. es que se cou Cadê? Cadê? Cadê? Boa. Aparentemente foi.

  
  

### **00:11:52**

  

**Guilherme Silva:** Só deixa reconfirmar aqui se os valores batem. O de home, o de home tá como 4 mesmo. Beleza. Aqui eu quero só auto quatro 41. Sim. 8501. OK.

**Milena Figueiredo:** Так.

**Guilherme Silva:** Remanescente do Tempos 4, tá? OK. Agora, como a gente atualizou, se você for ver lá como tá com import range, veio com número OK.

**Milena Figueiredo:** Acho que só eram esses dois daqui mesmo.

**Guilherme Silva:** É, é só o é só o de boletos mesmo do de home que não iria entrar, o outro entraria.

**Milena Figueiredo:** Tá? Então a gente atualiza aqui no faturamento, aí a gente vem na planilha de nota das notas fiscais, eh, filtra lá pelos gestores que estão aprovados, dá um OK, confere se tem alguma coisa zerada ou não. Melhor sempre bater no quadro pelo painel, né, para ver se não tem alguma algum erro, enfim, algum equívoco. É, uma vez batido sendo OK, a gente volta pra nota, pra planilha de notas fiscais, receitas portfólio, tira o que tiver zerado, dá OK no que tiver que emitir. Eh, e aí agora a gente faz a transmissão lá.

  
  

### **00:13:59**

  

**Guilherme Silva:** Bom, aí agora a gente ativa a macro lá da faturamento fintec.

**Milena Figueiredo:** Aí aqui

**Guilherme Silva:** Se Deus for amigo, não vai dar nenhum erro e vai dar tudo certo. As notas estão

**Milena Figueiredo:** sem imposto com imposto. As nossas estão nas aulas output, mas os arquivos não foram salvos no drive.

**Guilherme Silva:** Qual que qual macro que você tinha apertado?

**Milena Figueiredo:** Eu nem apertei,

**Guilherme Silva:** Eu não vi. Perdão.

**Milena Figueiredo:** eu fui apertar, ele já abriu.

**Guilherme Silva:** Cadê? Cadê? Cadê?

**Milena Figueiredo:** Print que ele tá de férias. Tá de férias.

**Guilherme Silva:** notificar outubro com

**Milena Figueiredo:** Porque teoricamente aquela pasta, né, do drive que ele tinha, que ele ia sempre para aquela mesma pasta, né?

**Guilherme Silva:** data transição 23.

**Milena Figueiredo:** Eu

**Guilherme Silva:** É porque é que você tinha apertado o mark para gerar. Acho que esse botão é com ele só. É, dá OK aí.

**Milena Figueiredo:** nem apertei. Eu só fui, eu nem cheguei a apertar.

**Guilherme Silva:** Não, se você apertar aí, eu acho que vai dar a mesma mensagem.

  
  

### **00:15:48**

  

**Guilherme Silva:** Vai no faturamentos receitas lá na macro. Boa. Dá só um conferir só para não gerar os arquivos, né? No caso. Aí, aparentemente tá tudo OK.

**Milena Figueiredo:** Tá. Então, primeiro aqui a gente volta então para uma vez que a gente deu OK lá na nota fiscal, a gente volta pra planilha de faturamento fintec receitas do pessoal de notas. Vou no faturamento receitas, confiro, dou um chequezinho. Tá em execução ainda. OK. E aí agora

**Guilherme Silva:** conferiu. Certo. É, dá um conferir de novo.

**Milena Figueiredo:** 98 notas.

**Guilherme Silva:** Boa. Eu pedi isso porque eh só para reconferir, como é um processo novo também, inclusive teve a entrada do Lak também,

**Milena Figueiredo:** Uhum.

**Guilherme Silva:** eh, só para confirmar se tá certo ali o valor total, que seria dos OKs que a gente já tinha dado. É.

**Milena Figueiredo:** Ja.

**Guilherme Silva:** E aí essa conferência eu fiz lá na na aba notas fiscais, receitas portfólio também na aba não, perdão, no cheits. Isso aí eu só peguei a soma desse de tudo que você deu como OK,

  
  

### **00:17:17**

  

**Milena Figueiredo:** Isso aqui. 2 210 780 666.

**Guilherme Silva:** que aí é o mesmo valor do total ali, ó, 2210.

**Milena Figueiredo:** Beleza.

**Guilherme Silva:** Boa OK.

**Milena Figueiredo:** OK.

**Guilherme Silva:** Aí a gente agora vai lá no na aba de no na macro de faturamento e coloca gerar faturamento.

**Milena Figueiredo:** É que que ele fala? Marque para gerar ou use o menú.

**Guilherme Silva:** É, então eu é que eu realmente não lembro E eu não lembro duas vezes porque também tinha sido o o R, mas eu acho que é marque para gerar quando ele for gerar nota, sei lá.

**Milena Figueiredo:** Tá

**Guilherme Silva:** Mas ou agora ou eu realmente não lembro em que tá,

**Milena Figueiredo:** aqui. Tá.

**Guilherme Silva:** mas deu certo ali, tá?

**Milena Figueiredo:** Eu tava se tinha

**Guilherme Silva:** OK.

**Rodrigo Soares:** O que que você não lembra, Gu?

**Guilherme Silva:** Do da caixa de aí,

**Milena Figueiredo:** que flegar aqui ou não.

**Guilherme Silva:** ó, de flegar o mark para gerar.

**Rodrigo Soares:** Ah, não. Gera, ela flega automaticamente quando você gera as notas.

**Guilherme Silva:** Cadê aqui? Luz menor do drive, enfim.

  
  

### **00:18:43**

  

**Rodrigo Soares:** Vai ter o caminho lá que as notas vai ser salvas.

**Guilherme Silva:** Sim. Aí tem o drive que as notas vai ser salvas, que é esse drive aí, pasta para salvar o link. Aí no caso, conferindo aqui, elas já foram salvas.

**Milena Figueiredo:** 23 esses dois aqui, né?

**Guilherme Silva:** Yes. E aí, pelo que eu me lembro agora, a gente faz o chamado lá para ele,

**Milena Figueiredo:** Girou.

**Guilherme Silva:** abre o gira e aí anexa esses arquivos, né, para ele. E aí só aguardar ele e fazer a emissão ou outra pessoa ali fazer emissão.

**Milena Figueiredo:** Isso.

**Guilherme Silva:** Não sei quem que tá no lugar dele.

**Milena Figueiredo:** Deixa eu só pegar aqui o link.

**Gabriela Mendonça:** pergunta,

**Guilherme Silva:** Pode,

**Gabriela Mendonça:** eh,

**Guilherme Silva:** pode mandar.

**Gabriela Mendonça:** se na conferência tivesse dado divergência, eh, tipo, se vocês não tivessem corrigido aquele erro do zerado, ia aparecer na conferência que vocês apertaram primeiro?

**Milena Figueiredo:** Não.

**Guilherme Silva:** Não, porque ali ia fazer sentido. Ali foi uma conferência mesmo no cham conferência no olhômetro, né? Tipo, só percebi que não fazia sentido aquele valor, tá?

  
  

### **00:19:59**

  

**Guilherme Silva:** como zerado, porque eu não me recordava de nenhum outro valor zerado, a não ser aquele de boletos que eu tinha falado. Então, para mim não fazia sentido outro. Aí eu fui só reconferir o porque que tava zerado mesmo, se fazia sentido. Aí eu fui lá na planila, lá onde a gente alimenta as bases para ver se realmente não tinha nada. E aí eu conferi que tinha,

**Gabriela Mendonça:** Entendi. Sì.

**Milena Figueiredo:** E voltando da Lick, eh, que eu te perguntei,

**Guilherme Silva:** tá? É verdade, não respondi. Boa,

**Milena Figueiredo:** eh, como a gente vai colocar, porque acredito que possam nascer novos, eh, uma vez ali que ele tá, ele vai ser cri um, dois, enfim, infinitamente, que nem a vert. Eh, ele vai ser contabilizado a partir do do CNPJ ou eu tenho que fazer alguma um reapontamento para pegar esses novos campos?

**Guilherme Silva:** é por nome. É por nome. A gente consegue até, se você conseguir me lembrar, a gente vê no final para não misturar, porque a gente faz os anexos, envia tudo.

  
  

### **00:21:03**

  

**Guilherme Silva:** Me lembro que tem alteração para de boleto ali que a Agnes tinha anexado errado, que a gente tem que corrigir. E aí eu já mostro já também desse parte do l. Eh, beleza. Aí eu não sei também. Ele disse que ia alterar. Não sei se ele chegou a alterar, né, os campos. Você tem o último chamado ou que você

**Milena Figueiredo:** É, não sei, mas enfim. Então, a gente abre aqui.

**Guilherme Silva:** tinha aberto? Chega

**Rodrigo Soares:** tava procurando você aqui na janela. Eh, tenho, mano, tenho sim. Deixa eu pegar aqui.

**Guilherme Silva:** aí para usar de exemplo.

**Rodrigo Soares:** Inclusive, acho que tá lá naquela nossa conversa com ele que eu não lembro o nome dele.

**Guilherme Silva:** Eu também não.

**Milena Figueiredo:** Caio, Caio. Está receitas automação da solicitação.

**Rodrigo Soares:** Desde manhã eu tô tentando lembrar que eu tava falando com a Gabi e não lembro o nome do Cab.

**Gabriela Mendonça:** E cai. Cai do quê?

**Milena Figueiredo:** É Caio Duarte,

**Rodrigo Soares:** Caio Duarte.

  
  

### **00:22:11**

  

**Gabriela Mendonça:** De que área que é?

**Milena Figueiredo:** mas aqui na conversa ele é de notas fiscais, ele é ali do da contabilidade, Caio Mateus Silva Duarte.

**Rodrigo Soares:** Aqui, ó.

**Milena Figueiredo:** Eh,

**Rodrigo Soares:** Achei.

**Gabriela Mendonça:** Que tá de férias.

**Milena Figueiredo:** é, ele tá diferente, pelo que eu lembro, é, acredito soluções financeiras, que é o 17, né, 077. Aqui eu acho que a gente não tem que preencher porque são diversas o valor inscrição. Ah, ele falou que ele ia arrumar porque não, isso daqui não era obrigatório.

**Guilherme Silva:** É, tem várias coisas que não usa.

**Milena Figueiredo:** É setembro. Então a gente coloca outubro, né? Porque setembro, outubro, né?

**Guilherme Silva:** É, sempre é de outubro,

**Milena Figueiredo:** Não,

**Guilherme Silva:** né?

**Milena Figueiredo:** último. É. Você achou erro na conversa?

**Rodrigo Soares:** Não.

**Milena Figueiredo:** Não achei o chamado não. Deixa eu abrir meu e-mail aqui que começar a subir.

**Rodrigo Soares:** Achei.

**Milena Figueiredo:** No.

**Guilherme Silva:** Опа,

**Rodrigo Soares:** Aqui,

**Guilherme Silva:** Жа.

**Rodrigo Soares:** ó. Cadê? Cadê? Cadê?

  
  

### **00:23:52**

  

**Rodrigo Soares:** Cadê? Ja.

**Milena Figueiredo:** Então é isso mesmo, ó. Cred soluções financeiras. Qual a razão? Não localizado. Informar na descrição, que aí a gente não informar. Ah, eu acho que ele mudou para isso aqui, então, hein. Ah, não, aqui. Qual o valor?

**Guilherme Silva:** Aí é o valor total, né? No caso 2 milhões, eu acho.

**Milena Figueiredo:** Pera aí, deixa eu ver como se implica. Ó, pera aí, é esse aqui, né, que a gente tem que colocar.

**Guilherme Silva:** Isso.

**Milena Figueiredo:** Não dá para copiar aqui, né?

**Guilherme Silva:** Então isso é uma crítica que eu tenho do Google no Excel.

**Gabriela Mendonça:** M.

**Milena Figueiredo:** Dá, né?

**Guilherme Silva:** Eu sempre vou lá aperto maior paz.

**Milena Figueiredo:** Ô cta esa glória. Tem que digitar meu 10. Pera aí. Deixa eu ver se eu digitei certo, né? Tá certo. Aí, gente, é 2 210 780.66. Não,

**Guilherme Silva:** Repete de novo.

**Milena Figueiredo:** 78 2 780 66.

**Guilherme Silva:** É isso mesmo.

**Milena Figueiredo:** Tá, deixa eu pegar os arquivos aqui.

  
  

### **00:25:43**

  

**Milena Figueiredo:** Baixar, baixar. Ok. Beleza. É isso, né? Enviar, compartilhar com Quer que eu te coloco, Gabi, para você dar uma olhada.

**Gabriela Mendonça:** Sim, porque eu não tenho acesso ao ticket do Gira.

**Milena Figueiredo:** Ah,

**Gabriela Mendonça:** Vou ter pedido.

**Milena Figueiredo:** bom. Sim, sim.

**Gabriela Mendonça:** Provavelmente eu não vou conseguir ver que eu não tenho autorização, mas tudo bem.

**Milena Figueiredo:** Não, mas aí se se eu te coloco no ticket, aí você consegue abrir.

**Gabriela Mendonça:** Hum.

**Milena Figueiredo:** Ué, porque tem dois Rodrigo aqui.

**Rodrigo Soares:** O meu é creditas.com.

**Milena Figueiredo:** Uma

**Guilherme Silva:** do Rodrigo Sempre, tipo, nunca quando coloca o Rodrigo aparece o Rodrigo faz assim igual aos outros.

**Gabriela Mendonça:** Tem que ser igual igual eh no confluence, sabe? Ou quando você vai abrir um ticket pro para IAM, que você tem que anexar a liderança, tipo, pelo e-mail. Eu

**Milena Figueiredo:** bênção. Ah, você também é pcom.br. BR, quanto tempo de casa você tem?

**Gabriela Mendonça:** tô fazendo quase 7 anos já.

**Milena Figueiredo:** Não,

**Gabriela Mendonça:** Faço 7 anos.

**Milena Figueiredo:** aqui.

  
  

### **00:27:38**

  

**Gabriela Mendonça:** É, faço 7 anos em janeiro,

**Milena Figueiredo:** Eita, gente.

**Gabriela Mendonça:** tenho 6 anos e 6 anos e 9 meses.

**Rodrigo Soares:** já fez sete chan

**Guilherme Silva:** fez, fiz semana aí.

**Milena Figueiredo:** Ontem não foi alguma coisa.

**Gabriela Mendonça:** Ontem, ontem perguntou

**Milena Figueiredo:** Você tava na reunião, você falou: "Nossa, tô fazendo 7 anos.

**Guilherme Silva:** É, eu abri o painel apareceu.

**Rodrigo Soares:** mais vel aqui

**Gabriela Mendonça:** que agora nesse organograma novo aí aparece, né? Tipo, fica do ladinho assim.

**Guilherme Silva:** Ja.

**Milena Figueiredo:** Uhum. Tá, então aberto aqui.

**Rodrigo Soares:** em 21 julho de 21.

**Gabriela Mendonça:** Ah, você é velha também de casa

**Rodrigo Soares:** Uhum. tempinho já, né?

**Gabriela Mendonça:** é uma vida já.

**Rodrigo Soares:** Verdade. Se tivesse tido um filho quando você entrou, não acredita, seu filho já estaria indo pro primeiro ano.

**Gabriela Mendonça:** Então, já a primeira infância já passou tudo.

**Milena Figueiredo:** Misericórdia, gente.

**Rodrigo Soares:** Loucura,

**Milena Figueiredo:** Que que coisa,

**Rodrigo Soares:** velho.

**Milena Figueiredo:** né, vocês fazerem essa comparação,

**Gabriela Mendonça:** He. Ah.

**Rodrigo Soares:** É, eu sempre comparo as coisas assim com vida,

  
  

### **00:28:44**

  

**Milena Figueiredo:** tá?

**Rodrigo Soares:** sempre imagino.

**Milena Figueiredo:** Então aqui feito. E aí a gente tem que esperar os demais para depois vir aqui e dar o chequezinho. Certo? Falta, enfim, três aqui. Depois dou um ar no André.

**Gabriela Mendonça:** Так.

**Milena Figueiredo:** A Amanda já tá vendo, então acredito que ali o

**Guilherme Silva:** Bom, Eu ia até falar, eh, eu até optei por fazer hoje, tipo, já para porque a ver tava apressando.

**Milena Figueiredo:** Sim.

**Guilherme Silva:** Aí se a gente conseguir eles e emitirem hoje aqui, eu não sei, não é mais não cita de férias, não sei quem queria emitir na ausência dele, mas se conseguisse emitir hoje, tipo, enviava hoje, mesmo que seja tardão.

**Milena Figueiredo:** Qual que é o qual que é o nome da Evely, né?

**Gabriela Mendonça:** É Evely. Ah, eu fui olhar aqui. Tem outros analistas. Tem uma, tem a Gabriela, Paulo Venícius.

**Guilherme Silva:** É, antes quem emitia sempre no começo, quando eu comecei as receitas foi a Evely, acho que dá para chamar ela. Ela já tem o norte já.

  
  

### **00:29:51**

  

**Gabriela Mendonça:** É, aí eu vou ler a TL agora.

**Milena Figueiredo:** É,

**Rodrigo Soares:** Gente,

**Gabriela Mendonça:** Eh,

**Rodrigo Soares:** onde que vê o organograma agora?

**Milena Figueiredo:** vou perguntar para ela

**Gabriela Mendonça:** que hum

**Rodrigo Soares:** Na Kipom. Organograma agora vem na Kipon.

**Milena Figueiredo:** não vi.

**Guilherme Silva:** Não,

**Gabriela Mendonça:** não v tipo,

**Guilherme Silva:** é que esqueci o nome So

**Gabriela Mendonça:** você abre uma aba nova no Google, eh, no Chrome e aí do lado esquerdo tem organização, aí tem embaixo organograma.

**Rodrigo Soares:** Nossa, top.

**Gabriela Mendonça:** Mas assim,

**Rodrigo Soares:** Ficou fácil.

**Gabriela Mendonça:** a única coisa que eu achei ruim é porque no outro a gente conseguia procurar por e-mail. E esse a gente não consegue, a gente só consegue procurar por nome e aí precisa ser um nome completo. E normalmente você não sabe o nome completo da pessoa porque,

**Milena Figueiredo:** Não sabe mesmo.

**Gabriela Mendonça:** por exemplo, não tá no slack,

**Rodrigo Soares:** M.

**Gabriela Mendonça:** então você tem que ficar caçando a pessoa tipo por lá. Mas tudo bem, tudo bem, tudo bem. que, enfim, aqui eu uso bastante.

  
  

### **00:30:45**

  

**Gabriela Mendonça:** Eh, uma última pergunta, esse processo que vocês falaram que mudou, mudou por causa dessa parte do dos scripts que que fizeram? Quem fez foi o o Gabriel o Cai porque eu falei,

**Milena Figueiredo:** Caio. Eu caio.

**Gabriela Mendonça:** Gabriel?

**Milena Figueiredo:** Abri não, Caio. É o Caio. Eles fizeram lá. Eles fizeram.

**Gabriela Mendonça:** Eles que fizeram,

**Milena Figueiredo:** É.

**Gabriela Mendonça:** tá?

**Milena Figueiredo:** E aí na última vez ele veio falar que tinha mudado, então a gente já fez nesse novo formato,

**Guilherme Silva:** Isso.

**Milena Figueiredo:** porque não fazia sentido a gente fazer no se migrar. Aí a gente já pegou esse o último,

**Gabriela Mendonça:** Uhum.

**Milena Figueiredo:** já foi nesse novo formato.

**Gabriela Mendonça:** Porque antes vocês tinham que fazer manualmente esses documentos que vocês tinham que anexar lá no ticket.

**Milena Figueiredo:** Na verdade é por e-mail.

**Guilherme Silva:** É, tipo, a gente lá na, só mostrando nesse daí a gente dava o OK, fazia tudo certinho. Aí na aba controle tinha essa macrozinha que eu alguém de BP acho que fez. Na época eu também não fazia as receitas, já veio, já tinha já.

  
  

### **00:31:47**

  

**Milena Figueiredo:** Так.

**Guilherme Silva:** E aí, tipo,

**Gabriela Mendonça:** M.

**Guilherme Silva:** só dava um OK falando pro Caio, Caio, Guilherme deu OK nas notas, dá para emitir. Aí o Caio, não sei qual que era o processo que ele fazia, ele emitia e me enviava. Aí ele voltava com OK. Aí ele falava: "Guilherme, ó, caiu emitiu, as notas estão nesse meio e assim vai". Aí ele mudou para dessa forma que tá hoje, né?

**Gabriela Mendonça:** que agora tem o giro que é um controle maior.

**Guilherme Silva:** Yeah.

**Milena Figueiredo:** Isso acho que é bem melhor também.

**Rodrigo Soares:** Ja. Yeah.

**Milena Figueiredo:** Então essa parte tá OK. Bom, aqui teoricamente então pra gente continuar tem temos que aguardar os retornos, certo? aqui.

**Guilherme Silva:** Exato.

**Milena Figueiredo:** Diga,

**Guilherme Silva:** Não, aí só recapitulando. Então, aí você fez a solicitação lá pro pessoal emitir, o pessoal emitindo, aí a gente envia lá para eles eh com só com a observação no corpo do e-mail lá,

**Milena Figueiredo:** no data do

**Guilherme Silva:** solicitando a data de possível pagamento ali.

  
  

### **00:32:38**

  

**Milena Figueiredo:** pagamento.

**Guilherme Silva:** Eh,

**Milena Figueiredo:** Tá,

**Guilherme Silva:** e aí depois disso enviou a nota fiscal, aí já não é mais com a gente,

**Milena Figueiredo:** tá.

**Guilherme Silva:** aí já é com time de cobrança.

**Milena Figueiredo:** Beleza. Aí agora as minhas dúvidas.

**Guilherme Silva:** vai mandar.

**Milena Figueiredo:** Porque a Amanda questionou ali e aí eu até te marquei pedindo

**Guilherme Silva:** Eu tinha,

**Milena Figueiredo:** um

**Guilherme Silva:** eu até abri a imagem e eu não sei da onde que eu abri a imagem, mas eu abri a imagem, eu vi assim,

**Milena Figueiredo:** me ignorou. Ela mandou no e-mail aqui.

**Guilherme Silva:** eu tenho que assumir,

**Milena Figueiredo:** Eh,

**Guilherme Silva:** tá?

**Milena Figueiredo:** primeiro ela disse que não tinha recebido lá os arquivos. Acho que na hora que eu zipei, como tá na tava na pasta por fora, então acabou não indo para ela, porque eu anexei também no drive só a parte de benefícios, né? Então esqueci de mandar. Aí eu mandei para ela. Aí o primeiro que ela me questionou eh foi a questão do

**Rodrigo Soares:** Ой.

  
  

### **00:33:29**

  

**Milena Figueiredo:** receitas eh de auto. Identificamos cinco contratos que não foram localizados na base. Eh, ela não deveria reportar isso pra gente. Qual é quais são os cinco contratos?

**Guilherme Silva:** Normalmente quando ela responde o e-mail ele Ela envia uma base junto.

**Milena Figueiredo:** Que que ela faz? Uma base. Deixa eu ver aqui então. Pera aíinha. Ah, boa. Aí de home que ela ela falou que ela dos remanescentes de home tem base de home de remanescentes.

**Guilherme Silva:** Não, não existe.

**Milena Figueiredo:** Ah, então tá. Obrigada. que eu falei assim, acho que não tem porque tudo que vai é quitado ou retomado e aí é dado por completo, né?

**Guilherme Silva:** É, aí o o retomar, no caso é uma receita de outro time, né?

**Milena Figueiredo:** É de outro.

**Guilherme Silva:** O pessoal já envia, não existe o remanescente.

**Milena Figueiredo:** É boa. Queres já consigo responder para

**Guilherme Silva:** É porque os remanescentes, né, pelo assim, já é triste o cliente ser tomado o carro e ainda ficar devendo, ainda ter que pagar.

  
  

### **00:34:34**

  

**Guilherme Silva:** Eu acho que por leio, acho que não tem isso, tipo, em home,

**Milena Figueiredo:** Rome? Não tem.

**Guilherme Silva:** tipo, toma casa,

**Milena Figueiredo:** Rome não tem.

**Guilherme Silva:** realmente já era,

**Milena Figueiredo:** É que passou. É, não passou a régua.

**Guilherme Silva:** independente do que tiver.

**Milena Figueiredo:** vendeu não tem remanescente em em alto, mas é que todo mês eles me pedem auditoria de consignado, eu respondo que não tem aditamento, mas eles insistem em pedir e então acho que em home vai ser a mesma coisa e aí eu vou replacar a mensagem, mas tudo bem.

**Guilherme Silva:** Че?

**Milena Figueiredo:** Eh, são esses aqui. E aí, minha dúvida. Quando ela fala que não localizou na base, eh, qual base que ela tá falando é a que a gente mandou ou se porventura talvez não esteja no endank. Eu fiquei confusa, não sei.

**Guilherme Silva:** Normalmente é que ela não encontrou na base deles lá. Eh,

**Milena Figueiredo:** Tipo no estoque,

**Guilherme Silva:** sim.

**Milena Figueiredo:** né? Então, tipo, não, tipo, não tá, não foi cedido para ele um exemplo assim hipotético imaginário.

  
  

### **00:35:42**

  

**Milena Figueiredo:** Não,

**Guilherme Silva:** Pode ser que sim.

**Milena Figueiredo:** não é que não tem nem na nossa. Tem nem na nossa. Ô, glória. Ah, será que pode ir naquele? Não, pera. É, não existe os contratos. Ah, que veio da francesinha.

**Guilherme Silva:** A aqui

**Milena Figueiredo:** H, aí você precisa abrir o o cobana para ver. É isso.

**Guilherme Silva:** é um caminho que eu uso.

**Milena Figueiredo:** Tem alguma alguma possibilidade só de consulta para nada? Será que é mais fácil para eles darem o acesso pra gente ou no?

**Gabriela Mendonça:** Tem, tem, mas não sei, não, não sei. Enfim,

**Milena Figueiredo:** Você sabe onde eu posso pedir, Gabi? Qual a chamada?

**Guilherme Silva:** É com IAM mesmo.

**Milena Figueiredo:** É, eu

**Gabriela Mendonça:** é a M. Vai ter que o Rafa vai ter que atualizar, enfim. Mas acho que é IM.

**Milena Figueiredo:** é, eu vou explicar para ele porque, né, senão Guilherme pessoa é persona não grata no slack dele,

**Gabriela Mendonça:** Ne.

**Milena Figueiredo:** porque eu já não sou, né?

  
  

### **00:36:55**

  

**Milena Figueiredo:** Então,

**Guilherme Silva:** 69. Mas eu acho, eu acho que tá errado mesmo esse seu número.

**Milena Figueiredo:** tá. Hum. Tá que veio.

**Gabriela Mendonça:** É, esse número é é o número de contrato, né? Número de boleto.

**Milena Figueiredo:** É de CCB.

**Guilherme Silva:** Não, não. Sim. É, mas eu acho que tá errado. Por exemplo, eu tô vendo esse último. Eu baixei a base aqui.

**Milena Figueiredo:** Ah, tá.

**Guilherme Silva:** O último eu vi pelo Coban aqui no aí na francesinha ele tá dando como final 97.

**Milena Figueiredo:** 697.

**Guilherme Silva:** E aqui no no sistema ele tá dando como final 698.

**Milena Figueiredo:** Tá. Então foi na hora que girou a francesinha, talvez que ele tenha eh misturado os números.

**Guilherme Silva:** Então é,

**Milena Figueiredo:** Isso.

**Guilherme Silva:** eu acho que eu peguei um desse um tempo atrás. Deixa eu fazer matar a dúvida aqui também, só para ver se é algo da francesinha ou se é algo da automação do time da R,

**Milena Figueiredo:** M.

**Guilherme Silva:** porque é uma coisa é tipo tá com um número totalmente diferente, agora a diferença de

  
  

### **00:38:06**

  

**Milena Figueiredo:** Gente, ele usa caderno. Chocada. Não, eu eu uso.

**Gabriela Mendonça:** Tá bem.

**Milena Figueiredo:** Estou chocada. Mas estou chocada com a inform vendo ali ele abrindo um caderno.

**Guilherme Silva:** Deixa eu ver aqui.

**Milena Figueiredo:** Só as pessoas arcaicas entenderam usadero.

**Rodrigo Soares:** Usar,

**Guilherme Silva:** Sim.

**Rodrigo Soares:** pô, cabeça do homem não é uma nuvem, não. Fala aí,

**Milena Figueiredo:** Você anota tudo, não sei, em algum lugar, em bloco de nota,

**Rodrigo Soares:** eu anoto no bloco de notas do PC.

**Milena Figueiredo:** mas exato.

**Rodrigo Soares:** Eu não,

**Milena Figueiredo:** Tô tô aqui falando que é o caderno aqui,

**Rodrigo Soares:** eu não tenho a manha de anotar.

**Milena Figueiredo:** ó, o escrever, entendeu? que é para não esquecer, porque também tem essa questão.

**Guilherme Silva:** É que tem tem coisas

**Gabriela Mendonça:** Não, agora tem transcrição, né? Mas

**Milena Figueiredo:** Não,

**Guilherme Silva:** eh

**Milena Figueiredo:** mas o hábito de você escrever é diferente Ja.

**Guilherme Silva:** aqui esse daqui a mesma coisa. Eh, Não, não sei se é algo da francesinha. Esse daqui é bank, né?

  
  

### **00:39:04**

  

**Gabriela Mendonça:** Mas é tudo um a menos.

**Guilherme Silva:** Eu vi dois,

**Gabriela Mendonça:** menos

**Guilherme Silva:** né? Eu vi os dois últimos ali que tá como vermelho também. Ele tá com final 98 e o final correto é 99.

**Milena Figueiredo:** Deixa eu ver. Então, é um a mais que deveria ser tá com um a menos.

**Guilherme Silva:** É, ele tá reportando com

**Milena Figueiredo:** Ele tá tá. É porque aí eu achei aqui, Gilson, não sei o quê. Aí tá falando que é doend B, né?

**Guilherme Silva:** rapidinho,

**Milena Figueiredo:** Aí Carlos Henrique.

**Guilherme Silva:** só um segundo. Pera aí. M.

**Milena Figueiredo:** Ai o ruim de por nome que às vezes não necessariamente a gente consegue procurar no MDO por nome, né, gente? Aliás, eu nunca consigo procurar por nome.

**Gabriela Mendonça:** Não,

**Milena Figueiredo:** Não consigo.

**Gabriela Mendonça:** também não.

**Milena Figueiredo:** Por mais que fale que porque é possível, eu nunca consigo.

**Gabriela Mendonça:** Eu acho que não tem essa essa opção nessa tela. No existe.

**Milena Figueiredo:** Quer ver?

**Guilherme Silva:** Eu tinha visto,

  
  

### **00:41:11**

  

**Milena Figueiredo:** Costa,

**Guilherme Silva:** eu tava vendo vocês falando que do nome, eu acho que antigamente em service você conseguia pesquisar pelo nome quando era exato, né?

**Milena Figueiredo:** teoricamente ele coloca aqui nome, CPF,

**Guilherme Silva:** É.

**Milena Figueiredo:** número de contato.

**Guilherme Silva:** Então aí eu acho que eles tiraram o meio de procura por nome. Eu não me lembro o meu tio, mas teve, mas eles não arrumaram aí o visual. Porém, novo MDO lá, você consegue pesquisar por por nome.

**Milena Figueiredo:** Acesso. Não passa porque não tem acesso. Passa o link, por favor,

**Gabriela Mendonça:** no backoffice você consegue o

**Milena Figueiredo:** Hã.

**Gabriela Mendonça:** novo MDO é o backoffice. Sì.

**Guilherme Silva:** Aqui agora veio se Brasil.

**Milena Figueiredo:** Ai gente,

**Guilherme Silva:** Eh, não sei qual que é o nome que tá andando não, para ser sincero.

**Gabriela Mendonça:** Qual que é o link? É isso.

**Milena Figueiredo:** é, então é isso. É que o meu caiu e nunca mais voltou, entendeu? Ah, agora voltou. Porque assim, né? Você conseguiu restaurar seus favoritos, Guilherme?

  
  

### **00:42:20**

  

**Guilherme Silva:** Sim.

**Milena Figueiredo:** É porque foi a tragédia, né? Deixa eu ver aqui.

**Rodrigo Soares:** O novo MDO, ele é linkado com Green Care, Gabi. Eh,

**Milena Figueiredo:** É,

**Rodrigo Soares:** ele não é esse aí que você disse,

**Milena Figueiredo:** não,

**Rodrigo Soares:** não.

**Milena Figueiredo:** não.

**Rodrigo Soares:** Esse aqui é o último mando.

**Milena Figueiredo:** Aquele backofice é só para reestruturação. Ô, Gabi, eu acho.

**Guilherme Silva:** Man

**Gabriela Mendonça:** Não é que a ideia é que tudo vire backoffice, gente. O admin migre para backoffice e o MDI para backfic.

**Milena Figueiredo:** Então, por isso que eu tô falando, é porque é onde tá as a primeira parte das reestruturações, que é uma página bonitona que você tem que tá linkada no Credditas SCD para você entrar. É exato. É, não é, é diferente. Esse daqui é o antigo, novo antigo que a gente tem algumas funcionalidades.

**Gabriela Mendonça:** É, daí ele já não é mais novo.

**Milena Figueiredo:** É, é aqui. Tá boa. Aqui é que eu sempre Mas aí porque tem pode ter problema de homônimo, né?

  
  

### **00:43:16**

  

**Milena Figueiredo:** Então acho que o realmente pesquisa por nome acaba ficando é um pouquinho delicado. Vou até salvar aqui,

**Guilherme Silva:** Esse daqui.

**Milena Figueiredo:** aproveitar o e restabelecer o meu acesso.

**Gabriela Mendonça:** Meu Deus, eu descobri que eu tenho a que eu tenho.

**Rodrigo Soares:** Eu

**Guilherme Silva:** Que

**Gabriela Mendonça:** Você consegue colocar se aí tá quitado ou se tá retomado.

**Milena Figueiredo:** Eu

**Gabriela Mendonça:** É, aperta esse mais aí,

**Rodrigo Soares:** tenho esse acesso de edição.

**Milena Figueiredo:** nem sabia, hein?

**Gabriela Mendonça:** gente. Que perigo.

**Rodrigo Soares:** É da hora da meu. É,

**Milena Figueiredo:** Nem sabia,

**Rodrigo Soares:** tá transcrevendo.

**Milena Figueiredo:** hein?

**Rodrigo Soares:** Melhor eu me abster, mas tem

**Milena Figueiredo:** Pelo amor da deusa.

**Gabriela Mendonça:** Tem umas tem umas coisas que eu pensei também, eu não falei.

**Rodrigo Soares:** uns tem uns bagulho de segurança aí meio estranho mesmo.

**Milena Figueiredo:** Ano de vencimento.

**Guilherme Silva:** Oxe,

**Milena Figueiredo:** Nossa,

**Guilherme Silva:** convencimento.

**Milena Figueiredo:** mudaram as coisas aqui mesmo.

**Gabriela Mendonça:** Nossa,

**Milena Figueiredo:** Deixa eu ver.

**Gabriela Mendonça:** é bonito mesmo.

**Rodrigo Soares:** A gente tem que ter até acesso porque a gente fazia o as decisões judiciais,

  
  

### **00:44:13**

  

**Milena Figueiredo:** É, eu fiquei aqui, ó,

**Rodrigo Soares:** né?

**Milena Figueiredo:** do pagamento. Eu vim olhar isso. Decisão judicial.

**Rodrigo Soares:** A gente editava a parcela, tá?

**Gabriela Mendonça:** Mas aí agora é o time da Carla que faz,

**Milena Figueiredo:** você não sempre foi,

**Gabriela Mendonça:** não é?

**Milena Figueiredo:** na verdade, entre Renata e Carla, mas a gente entrou para ajudar eh por conta de mão.

**Gabriela Mendonça:** Hum. Ah, tá.

**Milena Figueiredo:** Então, o processo ele veio para mim, pro o Eu reestruturei decisão judicial e devolvi paraa Renata. Então, a gente arrumou gira,

**Gabriela Mendonça:** Ла.

**Milena Figueiredo:** a gente arrumou o fluxo, a gente arrumou tudo que precisava fazer e aí devolveu.

**Guilherme Silva:** Eu

**Milena Figueiredo:** Aí veio o prestamento tava lá comigo, era na mão. Aí a Elisa entregou a a como é que fala? Entregou a tela. Aí eu parei de me humilhar com um ticket para fazer geral. Aí eu, mas aí não deu tempo. Eu ia criar uma automação também com MCP ali para poder fazer a a baixa. Mas aí antes a seguradora mandava por contrato.

  
  

### **00:45:13**

  

**Milena Figueiredo:** Aí depois ela, bem quando eu mandei, quando eu fiz a passagem de bastão, ela começou a mandar os valores eh numa atacada só.

**Guilherme Silva:** Ощ.

**Milena Figueiredo:** E aí a Gabi tinha que conferir inclusive os valores e enfim, mas tinha já um gira tal que eu não consegui também devolvi para poder fazer outras coisas. Aí veio receita. Tá vindo receita agora. E é isso. Bate a gente se arruba e devolve. Bate, né? Devolve.

**Gabriela Mendonça:** Ih, ó, Guilherme, você tá ouvindo que vai voltar para você, então, que ela vai devolver.

**Guilherme Silva:** Nunca. Pior que o Rafa já tinha falado também que por conta das visões que tá tendo, realmente não vai dar para abandonar 100% como eu gostaria. Não,

**Milena Figueiredo:** É, eu vi ali que você criou um painel que inclusive estava na minha cabeça criar esse painel. A hora que eu olhei isso, eu falei: "Não é, não, isso aqui precisa ser painel de

**Gabriela Mendonça:** Que painel?

**Milena Figueiredo:** receitas".

**Guilherme Silva:** menina, não é que no banco ele tá vindo com o número errado mesmo?

  
  

### **00:46:08**

  

**Milena Figueiredo:** Caraca. E aí, como é que faz, gente? É,

**Gabriela Mendonça:** Mas aí,

**Milena Figueiredo:** vou pedir

**Gabriela Mendonça:** eh, pera, esse contrato foi emitido, esse boleto pode ser.

**Milena Figueiredo:** por que que ele foi emitido no Cobana. Alguém pode me dizer, explicar a diferença? Eu não sei,

**Gabriela Mendonça:** Porque assim, existem boletos que a gente consegue, que a gente consegue emitir via servicia. eh, que é tudo vinculado ao Cobana,

**Milena Figueiredo:** tá?

**Gabriela Mendonça:** tipo, sempre a gente vai emitir o boleto via Cobana, só que eh mesmo os boletos que a gente emite via service ou via recupera, só que os boletos que a gente emite dentro dessas duas plataformas tem algumas travas, então não são todos os valores que a gente consegue emitir,

**Milena Figueiredo:** Так.

**Gabriela Mendonça:** tipo, a gente só consegue emitir alguns valores específicos pré prédeterminados, então valor de desconto ou modo de calcular os descontos ou a cobrança. a multa, etc.

**Milena Figueiredo:** Угу.

**Gabriela Mendonça:** E a descrição do boleto também é travada, tipo, é uma descrição eh padrão para todos os boletos.

  
  

### **00:47:15**

  

**Milena Figueiredo:** Sì.

**Gabriela Mendonça:** Tem alguns casos, por exemplo, casos de sinistro de alto, eh casos de fora de plataforma, então casos BCED, casos PJ e tal, que o contrato não está dentro de servicing, a gente não consegue emitir via service. Aí tem que emitir eh via cobana, porque aí e não são todos os consultores que t acesso ao cobana são e é um time restrito de pessoas, porque a gente tem um problema maior que é a gente não consegue ter um lastro. Então eu não sei dentro do Cobana,

**Milena Figueiredo:** Sim.

**Gabriela Mendonça:** mesmo cada um tendo o seu login, quem emitiu aquele boleto?

**Guilherme Silva:** Так.

**Milena Figueiredo:** Sim.

**Gabriela Mendonça:** Eh,

**Milena Figueiredo:** Não tem tipo, não fica o login, não fica nada.

**Gabriela Mendonça:** não,

**Milena Figueiredo:** Eita,

**Gabriela Mendonça:** tipo,

**Milena Figueiredo:** entendi.

**Gabriela Mendonça:** dentro do comando, até as a gente só consegue saber na maioria das vezes que aquele boleto foi emitido via servicing, porque quando o service emite fica lá registrado em service ou em pagamentos e tal.

**Milena Figueiredo:** Sim, fica aqui. Uhum.

**Gabriela Mendonça:** Eh,

**Milena Figueiredo:** Aquium.

**Gabriela Mendonça:** isso.

  
  

### **00:48:19**

  

**Gabriela Mendonça:** E aí, se não tá registrado aí, quer dizer que foi emitido direto no Cobana. Pode ser dito um erro, Gui, erro manual de pessoa,

**Guilherme Silva:** Não, não. Eh,

**Gabriela Mendonça:** não foi?

**Guilherme Silva:** não. O que eu tinha dito aqui é que foi tudo emitido de fato pelo por service. Não, não teve diferença, mas estranho que o banco reconheceu como seu número diferente. Aí eu não sei se é aí é comunicação do banco com service, porque no boleto, na descrição do boleto, inclusive tá o contrato com o número correto também.

**Milena Figueiredo:** Aqui, ó, fica certinho mesmo, ó. R046.

**Guilherme Silva:** Só que quando eu vejo lá direto no banco mesmo aqui que eu tava vendo,

**Gabriela Mendonça:** Tipo,

**Guilherme Silva:** ele tá com um número que de fato tava apresentando ali. Uma doideira.

**Gabriela Mendonça:** então o banco,

**Guilherme Silva:** Eh, pode falar.

**Gabriela Mendonça:** o banco entendeu que que aquele que aquele boleto era de outro contrato, tipo, porque não é o contrato real daquele boleto.

**Guilherme Silva:** Não. Então o eh sim. Não, não é o contrato, né?

  
  

### **00:49:19**

  

**Guilherme Silva:** é o contrato, mas a diferença tá com um número no final. Tipo, no banco ele veio com no final com número menos1, no caso vai, se o contrato é 67, no banco, ele veio como 66 final.

**Gabriela Mendonça:** Mhm.

**Guilherme Silva:** Se no o contrato é 84, aí ele veio como 83 no no banco também. Mas esse erro aqui é estranho mesmo. Enfim, é que eu tô tentando ver aqui o que que pode ter sido mesmo.

**Gabriela Mendonça:** M.

**Milena Figueiredo:** ticket.

**Guilherme Silva:** É, acho que se acontecer de novo, vale levar para tecigar. Até porque quando eu ver

**Milena Figueiredo:** M.

**Guilherme Silva:** Ah, ele não é vinculado a ele é baixado normal no sistema também. Deixa eu ver, Carlos. Esse daqui, Carlos. Deixa eu ver se foi uma baixa manual ou não. Tia 19. Não foi automático. também retorna com um contrato correto. Так. Enfim, enfim, enfim, enfim. Você conseguiu achar eles? Me senão eu passo para você aqui o que que eu tinha, que que eu os contratos já.

  
  

### **00:51:09**

  

**Milena Figueiredo:** Eu tava caçando pelo nome e parei. Quando você abriu o cobiet aqui na frente.

**Guilherme Silva:** Ah, tá. Não, eu te mando aqui já. Quer dizer, ou se você

**Milena Figueiredo:** Pera aí. Ah, tá. Pera aí. É um a mais, né? Todos são um a mais.

**Guilherme Silva:** rapidinho aí sim,

**Milena Figueiredo:** Deixa eu pegar dois.

**Guilherme Silva:** todos é um a mais.

**Milena Figueiredo:** Deixa eu ver se Gabriel.

**Guilherme Silva:** O que tá no final 97 é 98 e assim em

**Milena Figueiredo:** Gabriel Henrique Caixeta.

**Guilherme Silva:** diante.

**Milena Figueiredo:** Não, Gabriel Henrique Caxeta. OK. Esse aqui é o três. Não me recordo. Mês passado a gente não teve não. Pelo menos ela não reclamou. Baixar.

**Guilherme Silva:** Eu me lembro que ela falou de um, eu não recordo qual que foi o erro, mas foi só um, mas a gente tinha encontrado. É,

**Milena Figueiredo:** É,

**Guilherme Silva:** vale se no próximo acontecer de novo levantar

**Milena Figueiredo:** Sant Figueira. Tá.

  
  

### **00:52:08**

  

**Guilherme Silva:** essa bola.

**Milena Figueiredo:** Eh, era com o time da Elisao no final

**Guilherme Silva:** É,

**Milena Figueiredo:** com Carlos Henrique Feitosa.

**Guilherme Silva:** aí provavelmente a Elisa vai falar pro Guilherme ver também.

**Gabriela Mendonça:** É porque a Elisa coisa tudo de longe,

**Milena Figueiredo:** É Moreira.

**Gabriela Mendonça:** né?

**Guilherme Silva:** Uhum.

**Milena Figueiredo:** Pera então arrumei aqui. Eh, vou substituir aqui para

**Guilherme Silva:** Pode ser. OK.

**Milena Figueiredo:** certinho.

**Guilherme Silva:** Então,

**Milena Figueiredo:** Então, está OK.

**Guilherme Silva:** nesse caso de home tá

**Milena Figueiredo:** Identificou.

**Guilherme Silva:** OK. Qual que foi os outros questionamentos dela? De auto, tá OK?

**Milena Figueiredo:** OK. Eh, aí remarescente não recebemos a base, não tem. E aí o outro é sobre eh receitas benefícios. Os valores previstos para cobrança estão divergentes dos apresentados no painel. Caso a diferença esteja relacionada ao desconto acordado anteriormente, precisamos que sejam discriminados o valor original e o valor do desconto aplicado, conforme disponibilizado no mês passado.

**Guilherme Silva:** Boa. О.

**Milena Figueiredo:** Então aqui que esse já foi resolvido e aí

**Gabriela Mendonça:** Não ia Oi.

  
  

### **00:53:29**

  

**Milena Figueiredo:** a gente volta para Deixa fechar você aqui também, querido. Fechei, já fechei setas. Um quadro resumo bank benefício. Eu olhei o colei o certo, tá?

**Guilherme Silva:** Não,

**Milena Figueiredo:** Não tô doida não.

**Guilherme Silva:** tá certo. É, o que que ela que é aquilo que eu sempre falo do Endbank, né? Tem que ser escrito e tipo detalhado falando o que que é, o que que é. Eh, tá certo, tá tudo certo. Só eles só precisam discriminar eh sobre o desconto, porque quando a gente enviou a base de benefícios, tá lá com valor real que a gente aplica mesmo. E aí quando a gente ver nesse painel aí não tá com com o valor que tá lá, né?

**Milena Figueiredo:** Sim,

**Guilherme Silva:** Eh,

**Milena Figueiredo:** que tá aqui tá no desconto.

**Guilherme Silva:** isso é exatamente, é exatamente isso. Hã, é que aí a gente não muda.

**Milena Figueiredo:** Então isso que eu que eu fiquei falei, cara, porque a gente pegou aqui tudo bonitinho,

**Guilherme Silva:** É,

**Milena Figueiredo:** falei: "Tá batendo, tá?" Então,

  
  

### **00:54:43**

  

**Milena Figueiredo:** literalmente, a gente vai ter que copiar e colar esse quadrinho para ela

**Guilherme Silva:** só abre o painel lá, o painel que você que a gente envou pro endo. Esse daí a gente não vai alterar não.

**Milena Figueiredo:** aqui.

**Guilherme Silva:** Boa. Aí, nesse daí cria uma coluna aí do lado da Q.

**Milena Figueiredo:** Da Q entre a P e a Q ou entre Q e a R.

**Guilherme Silva:** Pode ser, pode ser. Aí mesmo que eu tô pensando aqui. Aí a gente vai colocar ali no aprovado ou valor, não sei como a gente consegue discriminizar para eles terem ciência, mas a gente ali no de dois de no de c no de 2 e no de 10%, vamos colar o valor real do valor que tá lá na planilha de de benefícios mesmo. Ah, não, isso. Essa daí mesmo. Cola esse esse valor mesmo.

**Milena Figueiredo:** Ordem

**Guilherme Silva:** Tá, tá. Cola do lado ali, ó, no valor de que tá em negrito.

**Milena Figueiredo:** aqui.

**Guilherme Silva:** Isso aí. Aí no aprovado aí a gente só faz esse valor menos o desconto.

  
  

### **00:56:00**

  

**Guilherme Silva:** Basicamente isso que ela pediu pra gente fazer. Boa.

**Milena Figueiredo:** Coloca ver

**Guilherme Silva:** Aí depois se quiser desenhar, colocar um desenhinho, colocar umas setinhas. Eh, mas beleza. Eu acho que é isso mesmo. Aí salva porque a gente reenvia para ela e informa, né? Segue o painel corrigido com valor, confirma que é o referente ao desconto de benefícios que foi cobrado a mais.

**Milena Figueiredo:** Não tá puxando não, viado. Ai, calma aí. Então, a gente vai desenhar. Pera, cadê meu e-mail? Cadê vocês? Ai, pera, calma. Eu acho que eu tô precisando de um terceiro monitor, gente. Tá ficando pouco.

**Gabriela Mendonça:** Você não vai ficar perdida não?

**Guilherme Silva:** Já vai parecer que vai aparecer o pessoal trabalhando com bolsa. Ah.

**Milena Figueiredo:** Ai,

**Guilherme Silva:** com bolso de valores.

**Milena Figueiredo:** né gente? É, tinha o Caio na época que ele era de ALM, ele trabalhava com e ainda trabalhava com notebook meio fechado aqui. Gente, como que garoto?

**Gabriela Mendonça:** Ai gente, eu vou ter que sair, mas acredito que acabou, né?

  
  

### **00:57:17**

  

**Gabriela Mendonça:** Tipo receita.

**Guilherme Silva:** Não. Sim. É o E aí só faltando, é que a gente pegou as correções no meio, né?

**Gabriela Mendonça:** Uhum.

**Guilherme Silva:** Mas o a questão de receita, o passo final é fazer emissão de nota fiscal. Aí o pessoal emite a nota fiscal, envia paraa gente, a gente só anexa no e-mail e aí em tese os fundos pagam e aí finalizou do do mês, tá? Eh,

**Gabriela Mendonça:** Tá.

**Guilherme Silva:** basicamente isso mesmo.

**Gabriela Mendonça:** E as correções sempre tem correção.

**Guilherme Silva:** Não, não sempre não. Eh, é um outro erro que a gente pega no no meio do processo. Eh, um outro questionamento que o pessoal faz, normalmente quem faz questionamentos é sempre o endank e com e não é questionamentos que o ang faz, mas o ang fazida dos casos.

**Gabriela Mendonça:** Mhm.

**Guilherme Silva:** Então aí a gente atualiza os valores do Angali também, dos valores que é pendente pra gente cobrar no próximo mês, né, dos valores que eles pendenciaram. Mas é é isso mesmo.

**Gabriela Mendonça:** Beleza? São casos mais pontuais. E aí,

  
  

### **00:58:18**

  

**Guilherme Silva:** Sim.

**Gabriela Mendonça:** pelo que eu vi aqui, também são eh é rápido na teoria, é rápido de de responder os questionamentos e e

**Guilherme Silva:** É,

**Gabriela Mendonça:** enfim resolver os

**Guilherme Silva:** é, é mais analisar mesmo, tipo esse caso do Endbank mesmo, eles não questionam padrão. Então, esse do alto a gente pegou agora, a gente viu, reconheceu o erro. Eh,

**Gabriela Mendonça:** Uhum.

**Guilherme Silva:** o caso ali de benefícios é o desenho que a gente tem que mandar para eles. Eh, de remanescente também é o só questionamento, a gente só confirma. É mais isso que o Bank faz aí.

**Gabriela Mendonça:** Entendi.

**Guilherme Silva:** O doangá já é mais um padrãozinho mesmo

**Gabriela Mendonça:** Eh, e aí, só uma pergunta para talvez vocês não saibam responder, mas a Elisa vai entregar, fazer uma entrega para pro time da Renata referente à coisas de colateral. Eh, mas eu não sei se é só de alto que vai facilitar a comunicação. Basicamente as coisas vão ficar mais automáticas. Aí, tipo, elas não vão precisar mais enviar CCB. Elas não enviam CCB, né?

  
  

### **00:59:23**

  

**Gabriela Mendonça:** É Knab e e planilha para pro Andbank. Não sei se afeta vocês aqui nessa parte.

**Milena Figueiredo:** Ah, não estava previsto, na verdade são os quináis da parte de decisão judicial e de retomada também, né? Que aí o pessoal fazia na mão e aí agora vai pelo sistema, né? que na verdade é

**Gabriela Mendonça:** Vai ver não, na verdade, tipo, a baixa de venda e a,

**Milena Figueiredo:** Ah, não, isso aqui não pega a gente aqui, não.

**Gabriela Mendonça:** né, vai ficar tipo tudo automático porque hoje em dia respon

**Milena Figueiredo:** É o que a gente precisa só aquele pipe lá mesmo. Aquele,

**Guilherme Silva:** He. P

**Milena Figueiredo:** aquele

**Gabriela Mendonça:** ali eu escaram chei E aí eu falei assim: "Ai, eu só f perguntar um negocinho e a pessoa já quer tipo assim,

**Milena Figueiredo:** carap

**Gabriela Mendonça:** não, se você entregar um relatório atualizado, querida, só vinha avisar do seu erro, de um erro aqui e foi isso." Enfim, mas tá bom, né?

**Milena Figueiredo:** é isso. Não, mas o nosso é só mesmo aquele pipe vai lá.

  
  

### **01:00:27**

  

**Milena Figueiredo:** Aí acho que de resto não

**Guilherme Silva:** É, acho que se se impactar é mais o pessoal que faz a receita de garantias,

**Gabriela Mendonça:** Hum.

**Guilherme Silva:** né?

**Gabriela Mendonça:** Calma aí.

**Guilherme Silva:** Mas aí eu não sei como é que é o processo que eles fazem mesmo.

**Milena Figueiredo:** é de ser positivo pra

**Guilherme Silva:** Não sei se vai ter um impacto.

**Gabriela Mendonça:** Sim. Beleza,

**Milena Figueiredo:** galera.

**Gabriela Mendonça:** entrh

**Milena Figueiredo:** É tudo que vai pro sistema, né, gente? tende a ser melhor.

**Guilherme Silva:** E e aí, Gabi, eh eu só tô pegando o É importante depois você pegar para dar uma melhorada,

**Gabriela Mendonça:** Hm.

**Guilherme Silva:** que são justamente esses casos do Ang. Eh, eu tô pegando uma nova lógica para fazer a conferência e enviar.

**Gabriela Mendonça:** Угуm.

**Guilherme Silva:** Aí a partir dessa lógica aqui que a gente vai fazer também é importante você acompanhar porque eh com certeza vai ter um um ponto ali de melhoria nesse processo, porque aí sim se torna o padrão, né? Eh, contexto, a gente envia lá pro pro angar referente aos valores, eles analisam, retornam pra gente falando: "Olha, esse daqui tá aprovado, a gente vai eh fazer o pagamento,

  
  

### **01:01:22**

  

**Gabriela Mendonça:** Угу.

**Guilherme Silva:** né, fazer dessas receitas e esse daqui tá pendente". E aí a gente pega esses pendentes, coloca na base, faz análise, pega os relatórios lá de liquidagem do fundos e vê se de fato eles foram baixados ou não durante o mês pra gente fazer ou não o envio de novo no mês seguinte, né? Então esse é um outro processo que é importante acompanhar para incluir também no processo.

**Gabriela Mendonça:** Tá bom. Aí quando eh tiver estruturado,

**Guilherme Silva:** Sim.

**Gabriela Mendonça:** você me avisa, me chama ou ou eu eu te chamo também.

**Milena Figueiredo:** Só

**Gabriela Mendonça:** No final da semana eu vou apresentar tipo um plano pro Rafa de como tal como eu repensei esse processo aí. Enfim, aí a gente pode marcar talvez outra conversa para apresentar para vocês também. Enfim,

**Guilherme Silva:** O Rafa, o seu líder mesmo ou o nosso líder?

**Gabriela Mendonça:** não,

**Milena Figueiredo:** O nosso Rafa,

**Gabriela Mendonça:** o Rafa é líder de vocês.

**Milena Figueiredo:** o nosso Rafa.

**Guilherme Silva:** Ah, tá. mais cá.

**Milena Figueiredo:** O nosso Rafa. É.

  
  

### **01:02:20**

  

**Guilherme Silva:** Eh, OK.

**Gabriela Mendonça:** Beleza, então gente, muito obrigada.

**Milena Figueiredo:** E Gabri,

**Gabriela Mendonça:** Bom final de semana para vocês. Fal,

**Milena Figueiredo:** segundo eu acredito que eu consigo te mandar.

**Gabriela Mendonça:** tá bom?

**Milena Figueiredo:** Dá, não tem.

**Gabriela Mendonça:** Não,

**Milena Figueiredo:** Segundo,

**Gabriela Mendonça:** Trou.

**Milena Figueiredo:** eu consigo mandar ali para você pelo menos um um uma primeira versão ali para você ver

**Gabriela Mendonça:** Uhum.

**Milena Figueiredo:** e aí é bom que aí depois você dá uma olhada, faz umas críticas também pra gente pensar em como melhor.

**Gabriela Mendonça:** Combinado.

**Milena Figueiredo:** Isab final de semana. Obrigada, viu? Valeu. O banco errou a numeração. Será que você coloquei os contratos corretos? Sim. diferentes servos com segue pilo. E de ação do mais alguma coisa aqui?

**Guilherme Silva:** Bom, só os questionamentos deles mesmo.

**Milena Figueiredo:** Oi, acho que é isso. Cogilha, enfim, foi aqui questionou. Aí você falou que tinha que coisinhas erradas no na true ou na Nick.

**Guilherme Silva:** Нали.

**Milena Figueiredo:** Pera, então deixa eu pegar lá que a Agnes falou que colocou láum.

  
  

### **01:04:13**

  

**Milena Figueiredo:** Eu questionei a data, mas eu não entrei. Não tinha como ver qual que é L. Qual que é Lick dois, meu pai? Eu vou pela data, né?

**Guilherme Silva:** É,

**Milena Figueiredo:** Mas eu vou pedir para ela colocar ali.

**Guilherme Silva:** é depois é depois manda lá no grupo, tipo, ah, é porque eu acho que é um fundo novo, aí não sei como é que,

**Milena Figueiredo:** É,

**Guilherme Silva:** mas importante colocar depois.

**Milena Figueiredo:** eu não tenho a conta, gente. Não ten a conta de cabeça. Não sei. Per que lá no de consideração.

**Guilherme Silva:** Mas eu acho que é isso mesmo.

**Milena Figueiredo:** Tá. Então aqui a gente vai ter que refazer o painel, né?

**Guilherme Silva:** É isso mesmo. É de 200 e pouco. O outro deu 117 boletos, eu acho.

**Milena Figueiredo:** Como é que você viu essa diferença?

**Guilherme Silva:** Calma aí, deixa eu fechar essas planilhas, eu não vou usar mais. Eh, eu vi porque antes da gente entrar aqui, eu tava conferindo as informações novamente, tanto do desse painel aí de receitas, como também aquela base lá que é de aprovação de receitas lá para fazer notas fiscais.

  
  

### **01:05:26**

  

**Guilherme Silva:** Eh, e aí me chamou atenção que primeiro o valor de no quadro resumo lá você já

**Milena Figueiredo:** A não.

**Guilherme Silva:** alterou no valor de quadro resumo? Aí isso eu vi vendo os valores ali mesmo, tá? Eu fui ver o da LCK. Aí por eh coincidência eu tinha visto que o valor da LCK tava igual ao valor da true. Pode acontecer, tá? De de ser igual, mas eu achei estranho. Mas eu falei: "Putz, tá igual". Aí depois eu achei estranho que o valor, a quantidade de boletos do Lak 2 estava maior do que o do Lak 1, sendo que Lak 1 tinha sido veio novo, é, não, não deveria ter menos boletos assim. Aí foi aí que eu fui entrar na francesinha para conferir os contratos que estavam lá. Aí eu percebi que a francesinha que tá lá no como leak, que estava como leak, era a mesma francesinha do do crew

**Milena Figueiredo:** Então é o LCK um, né?

**Guilherme Silva:** liqu.

**Milena Figueiredo:** Tá? Então o número 222 porque o do LCK 2 me chamou atenção porque eu falei: "Nossa, 171", mas não teve.

  
  

### **01:06:31**

  

**Milena Figueiredo:** Eu questionei mais por conta do repasse, né, que eu achei, falei: "Ah, 107". Eu falei, será que é só isso mesmo? E nã? Aí você falou: "Não é f somando os repasses com os boletos". falei: "OK, eh, mas realmente nessa parte do líquido eu não não me atentei porque eu não lembro do tamanho da carteira, sendo bem honesto, mas ok, boa.

**Guilherme Silva:** É, é a mesma coisa que aconteceu,

**Milena Figueiredo:** É,

**Guilherme Silva:** por exemplo, lá com saldo remanescente. vendo os valores, você meu esse valor aqui eu acho que não não tá OK.

**Milena Figueiredo:** faz sentido.

**Guilherme Silva:** E e aí e às vezes faz, tá? Aí às vezes, tipo, acontece de, por exemplo, bateu leak com true, mas eu vou lá, eu vou na onde que tá vindo, da onde que eu peguei informação para realmente confirmar que tá batendo, né, que foi o que aconteceu, tipo, no do tempos quatro de alto, tipo, pode acontecer de vir sem saldo remanescente no dia, eh, no mês, mas, tipo, vamos lá, vamos confirmar, vamos bater o martelo mesmo para confirmar que não Tem

  
  

### **01:07:31**

  

**Milena Figueiredo:** Uma dúvida que eu percebi agora no seu número também tá vindo o número do contrato. É só o da do endp que a gente muda ou tem que mudar esse aqui

**Guilherme Silva:** não,

**Milena Figueiredo:** também?

**Guilherme Silva:** só do bank mesmo, porque todos os de home vem assim,

**Milena Figueiredo:** Tá bom. É isso que eu notei. Falei: "Eu acho que é um padrão, né?"

**Guilherme Silva:** todos de home o o banco retorna assim, esse esse campo.

**Milena Figueiredo:** Tá.

**Guilherme Silva:** E aí só o dobank, porque o Bank ele faz a conferência pelo contrato e aí a gente deixa mastigado para

**Milena Figueiredo:** pela CPI e não pela pela CCI,

**Guilherme Silva:** eles.

**Milena Figueiredo:** não pelo contrato, tá? Na verdade, para mim,

**Guilherme Silva:** Eh,

**Milena Figueiredo:** eu acho que tudo deveria ser amarrado com a CCI, porque toda a nossa base ela roda em cima da CCI, né?

**Guilherme Silva:** é, eu tinha que também é que faz muito tempo, é vários questionamentos que ocorrem durante o ano, mas eu a gente levantou essa bola uma vez paraa Elisa porque tava vindo assim também,

  
  

### **01:08:23**

  

**Milena Figueiredo:** É,

**Guilherme Silva:** Mas

**Milena Figueiredo:** acho que vale aí deixar. Calma aí, então. Deixa eu deixar aqui anotado. Eh, deixa eu ver aqui na nossa conversa porque não vou deixar questionar por e o número do contrato ser no bol do E apareção. Ah, vou até pegar. Putz, boa. Pera aí, per aí, pera aí. Eu vou deixar aqueles contratos que a menina, que a menina, como é que fala? Que a menina Amanda eh mandou o número errado. Aí eu vou deixar já na conversa porque a gente fica com evidência se, né? evidências e caso apareça novos boletas deixar aqui só anotado para não esquecer que gente fazendo esse negócio em três dias correndo, nunca que eu vou lembrar disso. Talvez depois de seis meses atuando. Eh, tá. Então tem que refazer isso aqui e mandar para ele. Certo? ali que precisa de aprovação, né? Que a é a Ágata que faz,

**Guilherme Silva:** Sim.

**Milena Figueiredo:** né? Uma boa.

  
  

### **01:09:57**

  

**Milena Figueiredo:** Que bom mesmo que e ela nem deu tempo dela nem deu tempo dela questionar. Pera aí. Receitas provincia receitas link pente de aprovação. Ah, não vai com pena de aprovação. Boa. Salvei o painel. As receitas estão, as evidências estão salvas, bonitinhas. Deixa eu zipar isso de novo. E não lembro se a gente, eu lembro que a gente comentou, mas não lembro qual é a resposta. O prazo é que você falou que assim, que normalmente eles respondem é de dois a três dias, né? Ou eles têm cinco dias para responder e a gente cobra em dois ou três dias.

**Guilherme Silva:** Eh, é que esque quanto até que dia útil o pessoal precisa de aprovação? Cadê? Ó lá, no caso, no o todo o cronograma, ele já fica lá na planilha de faturamento, serviços.

**Milena Figueiredo:** Tá, deixa eu lá.

**Guilherme Silva:** Eh,

**Milena Figueiredo:** Eu lembro que eu tinha visto em algum lugar.

**Guilherme Silva:** aham.

**Milena Figueiredo:** Pera aí, pera aí, pera aí.

**Guilherme Silva:** É o primeiro.

  
  

### **01:11:57**

  

**Guilherme Silva:** Primeira plan. Isso.

**Milena Figueiredo:** Então, aqui tem o a data de corte,

**Guilherme Silva:** Ó lá. Boa. Então, ó lá. Na primeira linha a gente tem a data de corte de outubro, que seria do dia 20, tá? Então,

**Milena Figueiredo:** tá?

**Guilherme Silva:** aí no caso, no dia 21 a gente começa porque os pagamentos só ocorrem ali. Eh, ali os envios para para eles, tá vendo que tá pro envio de de aprovação dos fundos? Deveria ser até ontem, né? É por isso que a gente tava tentando correr também para fazer o envio ontem.

**Milena Figueiredo:** Uhum.

**Guilherme Silva:** E aí, posteriormente depois ele já tem ali a o cronograma também da da aprovação do de isso das receitas que que nós

**Milena Figueiredo:** Até dia 29. Pera aí.

**Guilherme Silva:** enviamos, né? Então, tá até dia 29.

**Milena Figueiredo:** É quinta. Não, então são cinco dias.

**Guilherme Silva:** Daí, mas daí o que acontece? E aí no final ali o envio das notas tá até o dia 30 no máximo. Só que ali, eh,

  
  

### **01:12:50**

  

**Milena Figueiredo:** Угуm.

**Guilherme Silva:** por exemplo, não sigo a risco essa parte aí de análise de faturamento para baixo, né, até as notas fiscais, porque eu envio para eles, por exemplo, a gente enviou ontem, hoje, né, vamos colocar que a gente enviou hoje, cara, até o dia 27 ali, tipo, já estaria cobrando, porque digamos que a gente tinha enviado tudo ontem mesmo, no melhor dos cenários,

**Milena Figueiredo:** Угу.

**Guilherme Silva:** a gente até tinha enviado tudo ontem, no dia 27, tipo, já tava meu, como é que tá? tá, tá indo. Não, não, não, não tá indo. E ia, ia cobrando antes de chegar o dia 29 mesmo, tá? Porque tem alguns fundos que demoram, outros que eh enfim, nem nem analisam, então não tem por esperar até o dia 29 mesmo pra gente conseguir fazer todo o processo, tá? Eh, é basicamente isso.

**Milena Figueiredo:** Não tá. Então sem seguir aqui não, porque eu na verdade quando já tinha questão de não, que a gente já tem os que são as aprovações automáticas, vamos dizer assim, eu já tava vendo até o vídeo aqui para poder emitir as notas e aí eu falei:

  
  

### **01:13:50**

  

**Guilherme Silva:** Uhum.

**Milena Figueiredo:** "Ah, o que tiver e como a Joyce já pediu e já deu o chequezinho ali, eu falei que a Verte que é a mais corrida por conta do prazo da tesouraria, então já dá pra gente,

**Guilherme Silva:** Exato.

**Milena Figueiredo:** já ia fazer exatamente esse processo aqui.

**Guilherme Silva:** É isso daí. Угу.

**Milena Figueiredo:** É, eu até mandei aqui pro pro menino que eu acho que é o Vinícius Vinícius alguma coisa aqui que a marcou. Perguntei para ele se ele consegue emitir hoje, mas ele ainda não me respondeu. Eh, o Caio já sabe, né? Então ali já fica mais fácil, mas aí eu não sei como é que é o cronograma dele. Enfim, eh, vamos ver se ele me responde então aqui. OK. Eu já vou então mandar para Lick esse esse complemento aqui, essa retificação e já avisa ali a acho que a Ágata tá aqui. Enfim, uma dúvida. Eu mandei hoje,

**Guilherme Silva:** M.

**Milena Figueiredo:** eu tive que pedir a liberação até da quarentena, que eu mandei todas as bases juntas da canastra.

  
  

### **01:14:48**

  

**Milena Figueiredo:** Eu não lembro se porque eu fui tentar mandar, falei: "Ah, deu para mandar num único e-mail de não extrapolou o tamanho." Eh, você, eu não lembro, você quebra ele justamente para não ir parar na quarentena ou é

**Guilherme Silva:** Não,

**Milena Figueiredo:** indiferente?

**Guilherme Silva:** eu não sei qual que tá sendo o critério do da canastra para ir pra quarentena. Acho que vale ver, porque eu tirei justamente já de assim de todos que eu enviava, acho que o bbank e o critro que não entrava em quarentena do jeito que enviava antes. Aí eu tirei eh antes até de passar para vocês todos os CPFs dados sensíveis do do da planilha,

**Milena Figueiredo:** Mhm.

**Guilherme Silva:** né, que a gente envia para eles. É justamente para não entrar. Então você viu que acho que de todos que você enviou só o Canastro que voltou,

**Milena Figueiredo:** Só foi o único,

**Guilherme Silva:** né?

**Milena Figueiredo:** só o canastro,

**Guilherme Silva:** Então não sei qual que tá sendo o critério deles entrarem pra quarentena.

**Milena Figueiredo:** tá?

**Guilherme Silva:** Antes entrava bastante justamente por conta do CPF, aí eu tirei, aí melhorou, mas o da Canastro permaneceu.

  
  

### **01:15:45**

  

**Guilherme Silva:** Mas sempre eu não, cara, de quarentena, eu sempre mandava o e-mail lá pra quarentena e normalmente em seguida o pessoal já já via já.

**Milena Figueiredo:** Não, não, eu abri o chamado que eles pediam para chamar, eles já já liberaram. Mas é porque às vezes, né, vai que dia,

**Guilherme Silva:** Uhum.

**Milena Figueiredo:** coisa do gênero, porque na semana teve coisa que a Jéssica teve que mandar pro bank e aí entra em quarentena. Aí eu, primeira coisa do dia, eu falei, eu queria liberar para mim, por favor. Aí o liberou, tal. Ah, não estou vendo. Eu falei: "Você pode atualizar?" Ah, agora eu atualizei. Vitor para Não, beleza. Mas então, OK. Eu vou mandar aqui o e-mail para eles aqui retificando. Eu realmente eu tô tentando conseguir o contato porque não sei, né? Enfim, a Rag não existe mais. Empírica foi comprada, trocou ali a SRM agora, mas aí tem que atualizar os os e-mails, né?

**Guilherme Silva:** Uhum.

**Milena Figueiredo:** E eu porque eu não sei necessariamente se é o mesmo exatamente o mesmo e-mail só trocando domínio.

  
  

### **01:16:47**

  

**Guilherme Silva:** Sim, sim.

**Milena Figueiredo:** Então temos um problema,

**Guilherme Silva:** É, não, eu não sei também até

**Milena Figueiredo:** né, já que estamos falando sobre pagamentos e prazos, mesmo que eles não aprovem, mas aí tem a nota fiscal que precisa mandar, né? Então, se a se eles não receberem, a gente não recebe.

**Guilherme Silva:** é qualquer coisa pergunta pro pro Pedro,

**Milena Figueiredo:** Então,

**Guilherme Silva:** pro pessoal da OT, com quem que eles estão falando aí. Dá para você ter o Norte, pelo menos.

**Milena Figueiredo:** eh, se você puder, eu agradeço. Eu tô esperando o pessoal me responder aqui porque eu tive que caçar a Laí.

**Rodrigo Soares:** Rafael não sabe não.

**Milena Figueiredo:** Eh,

**Guilherme Silva:** Então é que a gente mal tem contato com com o T.

**Milena Figueiredo:** então que aí é tinha que aí eu tô caçando aqui as informações porque normalmente

**Guilherme Silva:** Угу.

**Milena Figueiredo:** quando muda assim eles mandam um e-mail de comunicado falando, até porque que aconteceu? a gente teve o atraso no no pagamento dos seguros, coisa que nunca aconteceu com a OT. E aí veio um e-mail dessa srm eh, quando o Rô mandou da inadimplência.

  
  

### **01:17:57**

  

**Milena Figueiredo:** Aí eu falei, Opa, temos essa coisa, mas aí eu não sei quais são, porque são, enfim, e eu tô tentando ligar como uma jovem senhora que sou e não consigo. Ninguém tá assim, é um caos, mas enfim, né? Você conseguir aí eu agradeço? Então eu acho que é isso, né? Por hoje. Ou tem mais alguma coisa para ser feita?

**Guilherme Silva:** Por hoje é isso mesmo, acho.

**Milena Figueiredo:** Tá.

**Guilherme Silva:** Aí os outros também seguem o mesmo modelo. Se for aparecendo alguma coisa ali, aí a gente volta.

**Milena Figueiredo:** Uh, pera aí que ele disse que já mandou a nota, ó, garoto. Calma aí. Vamos lá. Deixa eu atualizar aqui. Vou ver se tá me ó, garoto. Entendido. Ah, aonde que ele mandou a not? Você respondeu o chamado, querida? Ой. Eu fiquei com eu eu qu eu queria ver a questão de como eles devolvem, eh, porque tinha aquela questão da seleção das pastas, né, de notas, que no mês, no último mês você que fez acho que a separação ali, mas enfim,

**Guilherme Silva:** Feix.

**Milena Figueiredo:** deixa ele me confirmar aqui que ele disse que ele mandou as notas para quem Não sei, mas ele tem ticket. Deixa ele me responder, eu te aviso. Aí eu te chamo. Qualquer coisa a gente faz um mitzinho aqui rápido. Pode ser.

**Guilherme Silva:** Beleza.

**Milena Figueiredo:** Beleza. Obrigada, viu?

**Guilherme Silva:** Fechou então aí. Valeu. Valeu.

**Milena Figueiredo:** Valeu.

**Guilherme Silva:** R.

**Milena Figueiredo:** Bom final de semana. R. M.

  
  

### **A transcrição foi encerrada após 01:20:14**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr