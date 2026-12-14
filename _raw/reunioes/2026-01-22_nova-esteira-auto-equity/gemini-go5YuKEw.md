# ð Anotações  

 22 de jan. de 2026

## Nova Esteira Auto Equity

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Igor Oliveira](mailto:igor.oliveira@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com)

Anexos [Nova Esteira Auto Equity](https://www.google.com/calendar/event?eid=NmhlbmMxaXVoZm9lMXJmam90MnM0a3JqYm0gZWR1YXJkby5tYWNhbkBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.nw4ry8cxu0d4) 

  

### Resumo

Renan Santos expressou preocupações sobre a política e o cálculo do Perfil Ouro, questionando sua relação com a análise de crédito, ao que Marcelo Rodrigues (Marcelinho) e Aurelio Saraiva esclareceram que o objetivo é aumentar a probabilidade de clientes ouro no topo do funil, reduzindo atritos sem depender inicialmente da análise de crédito completa. O grupo, incluindo Ronaldo Dias e Eduardo Maçan, discutiu a complexidade da estratégia de construção da nova esteira e a migração de clientes entre as esteiras, citando desafios de retrocompatibilidade, sincronização de componentes e a importância da Performance da Política de Qualificação. Aurelio Saraiva e Igor Oliveira propuseram um design híbrido com teste AB e uma mini política, e a equipe concordou que a validação de e-mail e telefone é crucial para segurança, discutindo alternativas como Login Social, Passkey e Open Finance para reduzir a fricção para novos e existentes clientes.

### Detalhes

  - **Discussão da Política de Perfil Ouro** Renan Santos expressou preocupação com o Perfil Ouro, questionando se ele depende das análises de crédito existentes e como é calculado. Marcelo Rodrigues (Marcelinho) esclareceu que a política de Perfil Ouro não é totalmente eficaz antes da análise de crédito devido à possibilidade de fraude, pois buscam reduzir atritos solicitando o mínimo de informação inicial. Aurelio Saraiva explicou que a análise para identificar um cliente ouro não será perfeita, mas executará políticas, como verificar a propriedade do veículo, para aumentar a probabilidade ([00:01:18](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.gn80at3acnt5)). Caso um cliente mandado para a nova esteira não seja ouro, ele será descartado ("sinto muito, obrigado, volte daqui a um mês") ([00:02:05](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.vgr7i5qxt0lk)).
  - **Análise de Crédito e Perfil Ouro** Renan Santos perguntou se a verificação do Perfil Ouro ocorreria antes da análise de crédito, já que a análise de crédito faz parte das esteiras verde e vermelha. Aurelio Saraiva confirmou que a seleção visa aumentar a probabilidade de um cliente ser ouro, mas informações concretas só virão mais adiante ([00:03:02](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.lq2tkcss8fp9)). O objetivo principal é reduzir o tráfego de clientes que seriam perdidos na nova esteira simplificada ([00:03:49](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.gb4mtc2dwi4t)).
  - **Comparação entre Perfil Ouro e Perfil Turbo** Renan Santos questionou a diferença entre o Perfil Ouro e o Perfil Turbo existente, pois o turbo já era considerado um perfil de alta qualidade. Aurelio Saraiva não soube a diferença de nome, mencionando que no passado a esteira de alta qualidade era chamada de esteira verde. Ronaldo Dias notou que já viu os termos como sinônimos ([00:04:48](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.ljtkvu8c0bjt)).
  - **Estratégia de Construção da Esteira Nova** Eduardo Maçan sugeriu construir a esteira nova do fim para o começo, permitindo que clientes já qualificados concluíssem a jornada nela, preenchendo-a progressivamente ([00:05:34](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.pdxi23r92auc)). Aurelio Saraiva e Ronaldo Dias alertaram que essa abordagem aumentaria a complexidade devido à retrocompatibilidade com o *core* e a necessidade de sincronização de componentes de plataforma. Aurelio Saraiva mencionou restrições como a necessidade do *token* do cliente para escrever em *person* ([00:06:47](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.xo92bn2rrwj8)).
  - **Complexidades do Transbordo entre Esteiras** Marcelo Rodrigues (Marcelinho) concordou que a migração é complexa, citando a experiência anterior na migração de *person* e o desafio de enxugar informações desnecessárias na esteira. Eduardo Maçan confirmou que qualquer transbordo entre as esteiras apresenta complexidades de adaptação ([00:07:43](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.nyf66l5w70z1)).
  - **Fontes de Consulta de Dívida** Ronaldo Dias questionou as fontes usadas para consultar dívidas, mencionando BASEN e Molicar. Marcelo Rodrigues (Marcelinho) indicou que eles usam BASEN, mas não tinha certeza se o novo *score* o substituiria. Renan Santos explicou que o BASEN será usado para cálculo de comprometimento de renda, não para trazer o valor exato da dívida, que vem de outras fontes ([00:08:39](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.3trbxjhmjx6i)). Ronaldo Dias observou que o BASEN não especificaria o débito de um veículo em particular. Marcelo Rodrigues (Marcelinho) mencionou que o BASEN estava sendo considerado para substituição por ser um desejo da equipe ([00:10:20](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.i513msvya384)).
  - **Definição de Perfil Ouro e Análise Manual** Marcelo Rodrigues (Marcelinho) destacou que as validações manuais hoje são realizadas para clientes que não são Perfil Ouro, pois a diferença do Perfil Ouro é a possibilidade de análise automática ([00:11:07](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.q3j8fn6zglyz)). Itens como documentoscopia, que ainda não estão totalmente automatizados (ACR pronto), impedem que alguns perfis entrem no ouro ([00:12:06](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.mb2js9j4f2tn)).
  - **Sugestões para Filtro Inicial de Dívidas** Ronaldo Dias sugeriu antecipar a consulta de dívidas usando o BASEN, que é de baixo custo, para o topo do funil como um critério de eliminação ([00:12:06](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.mb2js9j4f2tn)). Renan Santos mencionou que para a esteira de *auto* eles perguntam sobre o IQ (o que falta pagar do veículo) e dívidas de IPVA, mas não sobre dívidas em geral, que é diferente da esteira de *home* ([00:13:06](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.hndowg7w6e56)).
  - **Performance da Política de Qualificação (PQ) e Tempo de Execução** Ronaldo Dias levantou a preocupação com o tempo de execução no topo do funil, mencionando que a PQ rodava em paralelo à criação do *lead*. Marcelo Rodrigues (Marcelinho) corrigiu que a PQ é sequencial, e se não for aprovada, a aplicação não é criada no *core* ([00:14:03](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.z5vn27qbwhr4)). Renan Santos destacou que a análise de crédito é considerada lenta (média de 20 segundos) e que ter que confirmar as mesmas informações para definir se é ouro pode levar a uma análise lenta, impactando o tempo total e a experiência do usuário ([00:15:50](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.azxjaoqxpuqc)).
  - **Estratégia de Aumento de Probabilidade do Perfil Ouro** Aurelio Saraiva enfatizou que a antecipação da análise deve aumentar a probabilidade de ser ouro sem prejudicar a experiência, evitando análises lentas, como uma reconsulta que leve dois minutos. Marcelo Rodrigues (Marcelinho) concordou que mesmo um aumento de poucos segundos no tempo de análise pode levar à perda de *leads* ([00:16:38](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.tf3551ovw2ac)). Renan Santos ressaltou que, na fase de teste AB, a lentidão afetará apenas uma pequena porcentagem, mas o aumento dessa porcentagem pode elevar a perda de *leads* ([00:17:24](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.2xcrp1j4spon)).
  - **Desenvolvimento da Esteira e Desidratação da PQ** Aurelio Saraiva propôs que, à medida que a esteira nova for suportando novos perfis de clientes (ex: não proprietários de veículos ou casos com IQ), as regras correspondentes na PQ inicial deverão ser removidas, desidratando a PQ, que ele considera temporária ([00:19:14](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.z86x318sb0au)). O objetivo é que, ao suportar a maioria dos casos de uso da esteira antiga, a PQ possa ser eliminada ([00:20:06](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.2gn9t3q66mwg)). Renan Santos e Marcelo Rodrigues (Marcelinho) notaram que a PQ já é relativamente rápida e atualmente descarta 60% dos *leads* ([00:21:03](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.tkvvrr43xorq)).
  - **Mudança no Uso do Serasa e do ASA V5** Renan Santos e Marcelo Rodrigues (Marcelinho) mencionaram que o índice de rejeição da PQ diminuiu após a migração para o ASA V5, que deixou de depender do Serasa para compor o *score* ([00:21:39](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.k79cv6g7nvi7)). O ASA V5 é um cálculo interno usado em toda a esteira, o que dá à empresa maior controle sobre o *score* e o *rating* ([00:22:28](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.jf3il2p2ooh5)).
  - **Próximos Passos e Estimativa de Esforço** O próximo passo é estimar o esforço de desenvolvimento, incluindo *frontend*, *backend* e *backoffice*. Aurelio Saraiva explicou que a nova esteira inicialmente não terá telas de edição no *backoffice*, sendo primariamente consultiva para o time de CX ([00:23:25](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.lwilxkuy2jj9)). A premissa é o *self-service*, com atividades manuais criadas apenas se o *self-service* não resolver ([00:24:39](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.r1c9o6jmajd4)).
  - **Desafios do Retorno e Top-up de Clientes** Marcelo Rodrigues (Marcelinho) levantou a questão de como o *backoffice* antigo (MDO) lidaria com clientes da nova esteira que retornam ou solicitam *top-up*, devido à falta de sincronização e o risco de associação incorreta de *leads* e contratos ([00:25:18](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.gs7r7o7fbdz3)) ([00:28:41](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.bwzpopsrrsl)). Aurelio Saraiva reiterou que a nova esteira deve ser apenas para novos clientes e que, se houver *top-up* ou *return* de um cliente da nova esteira, eles devem ser direcionados de volta para a nova esteira ([00:26:09](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.bmzxrk3m9n3j)) ([00:28:41](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.bwzpopsrrsl)). Renan Santos e Marcelo Rodrigues (Marcelinho) concordaram que a premissa de *self-service* deve mitigar a necessidade de consultores tratando problemas via *top-up* ([00:30:06](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.d1kc2ji5hkt2)).
  - **Iniciativa de Reestruturação em FINOPS** Aurelio Saraiva mencionou que existe uma iniciativa de reestruturação em FINOPS que deve abranger *top-up* e outras alterações em contratos existentes, idealmente tratando esses casos fora da BU de *auto*, com um componente de interface que reconheça o cliente e ofereça opções de reestruturação ([00:30:48](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.id1hfwje8mjy)). Marcelo Rodrigues (Marcelinho) expressou preocupação com o sincronismo de entrega desse componente ([00:31:39](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.i6yvq0prxo5)).
  - **Visão de Design da Nova Esteira** Eduardo Maçan informou que a área de *Contract* estará na mesma tribo, facilitando a sincronização de agendas ([00:33:15](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.ltoaj0v81978)). Igor Oliveira, ao entrar na reunião, recapitulou as perguntas pendentes: o esforço de desenvolvimento adicional para interfaces se a separação fosse randômica, a performance do motor com o aumento de consultas no topo do funil e o esforço de antecipação dessas consultas ([00:34:04](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.ewv5ps9tz3jf)).
  - **Proposta de Estrutura Híbrida e Transbordo** Aurelio Saraiva propôs um design híbrido: o *Lead Form* (LDF) seria o mesmo ([00:35:20](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.5ftfh8ua7zm9)), seguido pela PQ e um teste AB que pode ser randômico, mas inteligente (filtrando por critérios básicos como propriedade do veículo) ([00:36:22](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.k2syubblcicf)). O 1% selecionado passaria por uma segunda política reduzida e otimizada. Se o cliente fosse reprovado nesta segunda política, ele seria enviado de volta para a esteira antiga sem perceber a transição ([00:39:50](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.bgw7juqxrz9o)).
  - **Viabilidade do Transbordo e Performance** Aurelio Saraiva enfatizou que o transbordo para a esteira antiga só seria viável se o cliente voltasse para o começo, pois a esteira antiga é muito complexa para reaproveitar etapas intermediárias ([00:41:46](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.sa3onepqjm6p)). Igor Oliveira concordou que o recorte preciso, eliminando todos os refluxos, seria inviável devido ao impacto na performance e custo. A política inicial deve aumentar a *probabilidade* de ser cliente ouro, não garanti-lo ([00:47:26](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.dya9ew1yho7k)) ([00:50:29](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.11f3wd6pk38l)).
  - **Necessidade de Definição de Política pelo Time de Motores** Aurelio Saraiva afirmou que o time de motores é quem deve listar as informações necessárias para ser cliente ouro, estimar o tempo de execução das consultas (que pode variar de 15 segundos a 1 minuto, dependendo do fornecedor) e calcular o custo da política ([00:50:29](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.11f3wd6pk38l)). Marcelo Rodrigues (Marcelinho) notou que o perfil ouro está atualmente associado a 57 itens e que é necessário revisar o que é chamado de Perfil Ouro para diferentes produtos ([00:51:34](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.ydftaz3dbee)).
  - **Visão de Futuro e Pulverização de Consultas** Igor Oliveira e Aurelio Saraiva concordaram que, para ter automação completa e prever refluxos futuros (objetivo final), as consultas devem ser concentradas no topo do funil ou pulverizadas ao longo da esteira ([00:52:20](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.752mvz8bhkz2)). Essa capacidade de pulverização precisa ser prevista desde o início ([00:53:25](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.dd9phqy669s0)). Marcelo Rodrigues (Marcelinho) reiterou que a política é transitória e não será necessária a longo prazo ([00:54:33](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.rx9updmlk82q)).
  - **Mecanismo de Congelamento do Lead** Aurelio Saraiva detalhou um mecanismo de transbordo no qual o *lead*, após a PQ, seria criado e "congelado" na esteira antiga. Se o cliente fosse reprovado na nova esteira, o *lead* congelado seria reativado no ponto de congelamento para seguir o fluxo na esteira antiga, o que ainda resultaria em atrito (refazer análises e pedir documentos) ([00:55:35](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.o1z7v9jvypa0)).
  - **Esforço Adicional e Prazo** Igor Oliveira levantou a preocupação sobre o gap de esforço e como isso pode afetar o prazo do projeto. Marcelo Rodrigues (Marcelinho) acrescentou a importância de ter no radar a dependência com várias iniciativas em andamento, citando a premissa de BSP Contracts como um requisito para que a equipe consiga se integrar ([00:58:19](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.ovm9aisw58xh)).
  - **Top-up e Esteira Nova** Marcelo Rodrigues (Marcelinho) identificou que a questão do *top-up* é um risco que pode aumentar o escopo se não for resolvido, já que se ele for pago pela esteira nova, terá que ser na esteira nova ([00:58:19](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.ovm9aisw58xh)). Aurelio Saraiva afirmou que o componente de top-up precisa ser suportado, mas não será desenvolvido, pois estará encapsulado em uma estrutura, e que a nova estrutura do top-up não será compatível com a esteira antiga ([00:59:20](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.dp90bxgi8o87)).
  - **Compatibilidade com Cartão de Crédito** Igor Oliveira informou que a esteira nova também precisa ser compatível com cartão de crédito, o que adiciona escopo. Aurelio Saraiva esclareceu que, embora deva ser compatível, o cartão de crédito começará na esteira antiga, com planos de migrar para a nova posteriormente, mas está no radar ([01:00:00](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.29eowb5atvaq)).
  - **Preocupação com BSP Contracts** Igor Oliveira expressou preocupação com o BSP Contracts, sugerindo que ele deveria estar completo e não limitado ao perfil ouro, para evitar que o cliente seja transbordado no final, o que seria complexo. Marcelo Rodrigues (Marcelinho) explicou que a construção do BSP ainda está em andamento, com uma limitação prevista até Q1 na esteira antiga, e Aurelio Saraiva reforçou que a frente de reestruturação exige que o BSP Contracts esteja funcionando, o que amarra várias iniciativas, incluindo cartão e a nova esteira ([01:00:44](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.9zrmihlxoly3)).
  - **Estratégia de Transbordo e Mini Política** Igor Oliveira pediu a Aurelio Saraiva que ajude a desenhar o transbordo e uma mini política para mitigar a necessidade de transbordo, afirmando que a estratégia já está definida e o desenho do transbordo é o que falta. Aurelio Saraiva concordou, mencionando que a mini política e o teste A/B para o transbordo são questões de parametrização que precisarão de otimização após o início da operação ([01:02:30](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.elqj7aw5c4lf)).
  - **Implementação de Teste A/B e Políticas** Ronaldo Dias indicou que, para o teste A/B inicial e a implementação de políticas, seria necessário criar algo para rodar o teste e enviar parâmetros para as ferramentas ([01:03:25](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.kz9zbyvjc80w)). Renan Santos sugeriu que o teste A/B e a política podem ser executados na estrutura atual antes do PQ (pré-qualificação), aproveitando a análise de titularidade que já existe, economizando tempo e permitindo que a análise seja armazenada em cache em caso de transbordo ([01:04:34](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.v68p3u6o3uwy)).
  - **Adição de Campos e Experiência do Usuário** Eduardo Maçan considerou a possibilidade de adicionar perguntas extras para decidir o transbordo entre as esteiras, o que Renan Santos e Ronaldo Dias identificaram como um componente pequeno, mas complexo de implementar, envolvendo mudanças de interface, backend e o lado da BU. Aurelio Saraiva alertou que a parte mais difícil é convencer a área de marketing a colocar campos adicionais ([01:03:25](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.kz9zbyvjc80w)) ([01:05:34](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.p7dpb0njcpsr)).
  - **Fricção e o Lead Form** Igor Oliveira e Marcelo Rodrigues (Marcelinho) discutiram que qualquer adição de perguntas, mesmo que pequena, pode causar *drop* na conversão, comparável à fricção do *Lead Form* ([01:06:37](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.37o4fyaibpn)). Aurelio Saraiva mencionou que a batalha para incluir a Validação de E-mail e Telefone (OTP) será grande, e preferem essa briga a incluir um campo extra ([01:07:29](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.8hebi5yho812)).
  - **Validação de E-mail e Telefone (OTP)** Igor Oliveira expressou preocupação de que a implementação de OTP causa *drop* de leads, citando um contexto diferente em benefícios ([01:08:12](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.aps1gkqaapsj)). Aurelio Saraiva e Ronaldo Dias defenderam que a autenticação é crucial para a segurança e a consistência dos dados do cliente ([01:08:58](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.344m538le44j)). Eduardo Maçan alertou que exigir um cadastro no início do fluxo seria problemático e poderia levar a rejeição pela empresa ([01:09:55](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.v8o5a5tu1mzg)).
  - **Problemas Sistêmicos da Não Validação** Aurelio Saraiva detalhou que a falta de validação de e-mail e telefone permite que clientes avancem com dados falsos, causando problemas na cobrança, assinatura de contrato (token da Click Sign), recuperação de conta, e biometria, além de afetar o CX e o *affair return* ([01:11:05](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.82y0b7udireq)). Renan Santos reforçou que a não validação afeta diversos pontos, especialmente comunicação e biometria, e a evolução do *account* para validar telefone é um ponto válido ([01:12:42](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.wzmdiu4kjasb)) ([01:14:58](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.erqnyhccauw3)).
  - **Conflito de Dados no Account** Renan Santos e Marcelo Rodrigues (Marcelinho) apontaram que hoje é possível criar vários *leads* com o mesmo número de telefone, o que leva a uma experiência ruim onde o cliente não sabe qual telefone está registrado. Igor Oliveira questionou quando esse problema será resolvido, e Aurelio Saraiva respondeu que isso precisa ser abordado na nova esteira ([01:15:47](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.7ukkvj3nyea8)) ([01:17:01](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.57tks366gcr1)).
  - **Fricção Necessária para Autenticação** Igor Oliveira argumentou que a fricção deve ser inserida de forma alternativa para casos fora do "caminho feliz" e focada na experiência de recuperação e alteração de telefone ([01:13:40](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.a8910xy08s39)) ([01:18:07](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.y0qhrq7ayov0)). Aurelio Saraiva concordou que a fricção é inevitável em algum momento, mas enfatizou que é preciso garantir que o e-mail e o telefone sejam válidos ([01:17:35](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.lh5kq91c2rd4)).
  - **Login para Clientes Existentes** Renan Santos propôs que, se um CPF, e-mail e telefone já tiverem sido usados em outra conta, o usuário deveria ser obrigado a fazer login ([01:19:00](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.nwsqm1thnxr3)). Aurelio Saraiva explicou que, se a pessoa não estiver autenticada e tentar editar e-mail ou telefone, precisará passar por biometria e política de risco, pois dados não validados podem levar a falhas de segurança e vazamento de dados ([01:23:20](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.vadnw4vjfmcm)) ([01:25:40](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.j4qo4jjecqhb)).
  - **Nova Jornada e Luta pela Autenticação** Eduardo Maçan sugeriu que a equipe se concentre em criar a nova jornada com os problemas atuais, mapeando-os para serem corrigidos posteriormente, evitando travar a discussão ([01:20:41](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.mdexg2g2wfif)). Aurelio Saraiva e Ronaldo Dias lembraram que um grupo de trabalho anterior sobre imutabilidade de dados de contato não gerou resultados ([01:21:36](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.crfih8sf5fby)).
  - **Risco de Segurança e Vazamento de Dados** Aurelio Saraiva enfatizou que unificar os produtos da Creditas usando os mesmos componentes de dados, sem o mínimo de validação e autenticação, resultará em falhas de segurança graves, expondo a marca a vazamentos e fraudes ([01:22:23](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.klr1jvt0blpp)). A validação é essencial e precisa ser resolvida ([01:23:20](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.vadnw4vjfmcm)).
  - **Validação e Edição de Dados** Marcelo Rodrigues (Marcelinho) sugeriu processos manuais para a validação, pelo menos inicialmente, dado o histórico de problemas de cadastro ([01:24:09](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.vai0soe2wfdx)). Renan Santos propôs permitir a edição de e-mail e telefone no final do fluxo, com biometria e política de risco para autenticação, para garantir que o cliente não esteja usando dados inválidos ([01:24:55](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.hyacjt1f75ed)).
  - **Uso de Passkey e Login Social** Igor Oliveira levantou a possibilidade de usar *Passkey* (biometria para login) como alternativa para reduzir a fricção ([01:32:55](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.j4wpcxbmosau)). Ronaldo Dias e Aurelio Saraiva defenderam o uso de login social (Google, Facebook) para produtos de uso esporádico, como sendo o melhor cenário para resolver problemas de *return* ([01:35:23](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.l2vz2nap1m6f)).
  - **Implementação de Login Social** Igor Oliveira sugeriu que a implementação de login social na nova esteira seria muito interessante, principalmente Google e Apple ([01:37:12](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.dc5rh66a82y9)). Ronaldo Dias alertou sobre a exigência da Apple de incluir o login da empresa se houver login social ([01:37:56](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.wv7ubsaimvvm)). Eduardo Maçan apontou a questão da anonimização do login da Apple, que pode gerar e-mails aleatórios e duplicar cadastros ([01:38:49](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.nxf7z11socv7)).
  - **Opções de Autenticação para Reduzir Fricção** Igor Oliveira defendeu que a fricção não deve ser colocada no topo do funil ([01:23:20](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.vadnw4vjfmcm)). Aurelio Saraiva enfatizou a necessidade de explorar mecanismos de segurança adequados sem gerar fricção. Renan Santos sugeriu o Login Social como uma boa alternativa para a *Landing Page*, mas destacou que não pode ser a única opção ([01:40:24](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.lny01ichl02k)) ([01:46:52](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.bix48i4di9jx)).
  - **Open Finance para Autenticação** Igor Oliveira sugeriu o uso do Open Finance como uma opção de login ([01:41:12](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.7i9f91xy5f0e)). Aurelio Saraiva explicou que a autenticação via banco é quase instantânea e permite coletar e-mail validado ([01:41:46](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.mo3nb282qtd)) ([01:44:57](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.kwy9j474qt3n)). Eduardo Maçan esclareceu que o login via Open Finance não implica necessariamente em compartilhar movimentações bancárias, mas permite solicitar esse escopo na próxima tela, o que pode ser vendido como uma oportunidade para obter crédito melhor ([01:43:24](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.96vm05jp1h8)).
  - **Próximos Passos e Prazo** Igor Oliveira fez um *wrap-up*, definindo que o desenho de Aurelio Saraiva sobre a nova arquitetura e a exploração do transbordo serão levados para a próxima discussão ([01:47:35](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.14800i1az85p)). Renan Santos questionou o prazo, e Igor Oliveira alertou que o início do projeto está atrasado e o prazo Q1 pode estar apertado, sugerindo a necessidade de comunicar o *delay* ([01:49:18](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.4co9pskxj0ol)). Aurelio Saraiva informou que as lideranças já estão definidas e um *kickoff* técnico será agendado para estruturar o trabalho, avançando com o que já pode ser construído ([01:48:30](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.djsskahglvov)).
  - **Transição de Times e Entregas** Renan Santos perguntou sobre o prazo de transição dos times para a nova estrutura para garantir que as entregas atuais sejam concluídas. Eduardo Maçan esclareceu que o prazo para a conclusão do que precisa ser entregue pelos times é 13 de fevereiro, marcando o período de transição entre a estrutura atual e a nova ([01:50:27](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.6cy0uheltsjh)). Renan Santos sugeriu que conversassem com Igor Oliveira para detalhar o que deve ser entregue até 13 de fevereiro ([01:51:20](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.ek7c064m9hug)).
  - **Prioridades de Entrega antes da Transição** Igor Oliveira informou que a frente de IA (Inteligência Artificial) segue sendo priorizada e permanece na squad até um momento oportuno para Iactor, com o restante das entregas sendo suspenso, exceto as que estão em fase finalização. As entregas quase concluídas são a performance do motor e o "perfil ouro" do lado do Gui, após o qual o foco será em "cató", que atualmente consome 45% da energia de trabalho ([01:51:20](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.ek7c064m9hug)). Igor Oliveira também confirmou que a frente de cartões está priorizada e em desenvolvimento, com a equipe já realizando refinamentos e definições ([01:52:20](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.gc34auuk1tet)).
  - **Alocação de Desenvolvedor de Autoectões para Cartões** Marcelo Rodrigues (Marcelinho) levantou uma preocupação sobre o time de cartões, perguntando se ele ficaria sem alguém de Autoectões, já que ele tinha sido envolvido em uma daily para tirar dúvidas ([01:52:20](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.gc34auuk1tet)). Igor Oliveira reiterou que o desenvolvimento de produto na BU é catado, e o desenvolvimento deveria ser feito via *in-sourcing* lá no Cartão. Eduardo Maçan explicou que a ideia é alocar um desenvolvedor de Autoectões para a iniciativa de cartões para fornecer contexto. Renan Santos e Eduardo Maçan confirmaram que uma pessoa com contexto relevante de Autoectões deve ir para Cartões, e Eduardo Maçan aceitou sugestões de nomes, mencionando que a primeira indicação preferiu permanecer na equipe ([01:53:08](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.fmiagwd5521t)).
  - **Discussão sobre Indicação de Desenvolvedor para Cartões** Renan Santos sugeriu o nome de Gustavo Bertolino e André Júnior, considerando que eles possuem mais contexto histórico na empresa. Ronaldo Dias mencionou que André Neri, um desenvolvedor pleno, poderia ser um desafio interessante, argumentando que priorizar a preservação da senioridade na equipe atual e levar contexto para Cartões tornaria André um nome mais adequado, visto que Gustavo e Luquinhas são seniors ([01:54:02](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.nvypqqndt0yp)). Aurelio Saraiva perguntou quem era André e, após esclarecimentos, discutiu que a nova estrutura de Auto deve manter alguns especialistas, mas também trazer um novo especialista de fora do contexto de Auto para a frente do novo Wcket, além de devs plenos e seniores com contexto de Autoectões ([01:54:56](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.ylykm1tzxxsy)). Ronaldo Dias confirmou a indicação de André Neri para a lista de sugestões de Eduardo Maçan ([01:55:36](https://docs.google.com/document/d/1lZ3r9vVruzugix-Lezc1yAz-F5mbB7ykpmUgo5YuKEw/edit?ouid=108913238464406425154#heading=h.n5zb42a5egp7)).

### Próximas etapas sugeridas

  - Aurelio Saraiva vai desenhar o fluxo de congelamento e transbordo do lead na esteira antiga para (1) exemplificar onde que entra atrito e (2) discutir com outros fóruns.
  - Aurelio Saraiva vai propor mudanças de redução de complexidade ao time de motores, quando estiver desenhando a esteira, para garantir que a esteira nova com autoatendimento esteja pronta até o Q1.
  - Eduardo Maçan vai estimar o esforço de desenvolvimento e o tempo para implementar a nova esteira.
  - Igor Oliveira levará o custo do transbordo para chancelar a história.
  - Aurelio Saraiva marcará um kickoff com a liderança técnica dos times para estruturar o início do trabalho na nova esteira.
  - Ronaldo Dias revisará as gravações e convites das discussões durante suas férias para retomar o contexto do projeto.
  - Eduardo Maçan vai levantar e repassar as indicações de desenvolvedores para a iniciativa de ter um dev de auto para cartões.
  - Ronaldo Dias vai preencher as sugestões de indicação para o time de cartões, incluindo o André.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=fuFOhAFuSQPQv6cV971EDxIWOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 22 de jan. de 2026

## Nova Esteira Auto Equity - Transcrição

### 00:00:00

   
**Aurelio Saraiva:** que eles vão definir de novo, né? E aí, eh, vai ser uma política. Por isso que a mudar de um lado pro outro é muito complexo. Por quê? Porque eu rodei uma política aqui, vou ter que rodar novamente aqui, porque a política aqui vai ser diferente.  
**Renan Santos:** Boa. Perfeito. E a segunda dúvida é sobre o desculpa, só complementando, tá? Eu perguntei das análises porque na nossa divisão eu entendi a questão da Lformer, nossa divisão litform é uma coisa, a análise de crash já é nossa. L Farmer existe um scratch nosso, tipo ele vem por iso que eu fiquei na dúvida, mas o a outra dúvida é o perfil ouro. Eu tô um pouco por fora, não sei se Marcelinho acompanhou muito também porque Marcelinho já tá em outro time, mas ele ele depende ele não depende hoje dessas análises que a gente já faz, análise de crédito, inclui mais coisas ali, análise deidade, várias outras políticas que a gente tem. Como é que é calcular dois?  
**Marcelo Rodrigues (Marcelinho):** É, hoje não, hoje acontece mais lá paraa frente, né, na lá na no fechamento da pasta lá já quando entra em formalização, porque aí tem assim, aí a gente tem que envolver só acho que um ponto de atenção também, não sei quanto que tá envolvido isso, o time antifraude lá, o time antifraude falou numa numa reunião porque a gente tá participando de cartões e tá tudo meio misturado o assunto e aí ele comentou que uma das restrições pra gente não antecipar essa política aí  
   
 

### 00:01:18

   
**Marcelo Rodrigues (Marcelinho):** de perfil ouro é que ela fica não fica tão efetiva por causa do da possibilidade de fraudes,  
**Ronaldo Dias:** M.  
**Marcelo Rodrigues (Marcelinho):** porque a gente só vai ter mais informações sobre o cliente depois da análise de crédito, porque a gente para reduzir fricções pede o mínimo, né? Então, depois da análise de crédito,  
**Aurelio Saraiva:** Uhum.  
**Marcelo Rodrigues (Marcelinho):** que é possível rodar essa política de fato hoje, mas acho que é mais tipo questão de assertividade por causa disso, mas envolve também essa questão de  
**Aurelio Saraiva:** Tá. Mas assim, eh,  
**Marcelo Rodrigues (Marcelinho):** fraude.  
**Aurelio Saraiva:** a, o que a gente vai executar para identificar que é cliente ouro,  
**Ronaldo Dias:** Ja.  
**Aurelio Saraiva:** tá? Ele não é uma análise perfeita, tá? É assim,  
**Marcelo Rodrigues (Marcelinho):** Show.  
**Aurelio Saraiva:** o que o que acontece é a gente vai executar algumas coisas,  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Aurelio Saraiva:** né, para reduzir eh a possibilidade de mandar a gente para cá com menos capacidade,  
**Ronaldo Dias:** Eh  
**Aurelio Saraiva:** por exemplo, tá? O que que tá incluído um perfil ouro? A pessoa é proprietária do veículo, tá?  
   
 

### 00:02:05

   
**Aurelio Saraiva:** Então, eh, se a pessoa é proprietário do veículo, vou executar a política aqui que verifica se a pessoa é proprietária do veículo, tá? Eh, em vez de deixar isso paraa frente, mas aí pode ser que eu descubra lá na frente que eu a, sei lá, o carro tem uma dívida, tem um IQ. Eu só vou descobrir um pouco mais para frente. Não tem como executar isso aqui, aqui. Ou se eu executar isso, eu vou acabar aumentando muito o custo, né? E tá tudo bem. A gente vai chegar aqui no momento na esteira, tá? Eh, e vai descobrir que aquele cliente não é um cliente ouro. O que que a gente vai fazer? A gente vai, eh, sinto muito, obrigado, volte daqui ao mês, tá?  
**Marcelo Rodrigues (Marcelinho):** Ah, entendi.  
**Aurelio Saraiva:** Eh,  
**Renan Santos:** Вот.  
**Aurelio Saraiva:** então vai vai descartar o cliente, tá? Então assim, quando a gente mandar aqui é eh para pra nova esteira, é existe uma probabilidade maior de que seja um cliente ouro, não significa que é um cliente ouro, tá? E aí a gente tá sabendo que a gente vai perder cliente ao longo da da das políticas, porque as políticas vão ficando mais restritivas, né?  
   
 

### 00:03:02

   
**Aurelio Saraiva:** Eh,  
**Ronaldo Dias:** Eh  
**Aurelio Saraiva:** mais precisas, né? E vai chegar um momento que, beleza,  
**Ronaldo Dias:** M.  
**Aurelio Saraiva:** não posso avançar porque é um IQ, né?  
**Renan Santos:** Ah, então só eh finalizando aqui, amarrando minhas duas perguntas, por que que eu perguntei, tá? Tipo, nesse desenho, a gente tá verificando seu perfil ouro antes de verificar se foi aprovado em crédito, porque veja, ele pode ser PQ, mas eu não fiz análise de crédito dele ainda, porque a análise de crédito tá dentro do verdinho e dentro do vermelhinho nesse desenho,  
**Aurelio Saraiva:** Sim.  
**Renan Santos:** aí acho que entra um pouquinho do que falou, né? a gente tem menos informação de crédito, a gente talvez ainda não bateu em pricing, talvez tem que ter esse cuidado para não ser repetitivo, se caso a gente tenha que fazer isso para definir que ele é ouro. E enfim, mas entendi ali a ideia,  
**Aurelio Saraiva:** É, é, é assim, é, é, é,  
**Renan Santos:** tá?  
**Aurelio Saraiva:** é uma maior probabilidade de ser ouro, né? Não necessariamente ele vai ser ouro que cair nessa esteira, né?  
**Eduardo Maçan:** Ja.  
**Aurelio Saraiva:** Porque a gente só vai ter informações concretas mais paraa frente, né?  
   
 

### 00:03:49

   
**Aurelio Saraiva:** O ponto é que a gente reduzir só o tráfico, né, de possibilidades que de cliente que a gente perderia no caminho, sabe? Porque a gente não vai conseguir atender na esteira nova, né?  
**Ronaldo Dias:** Tem alguns  
**Aurelio Saraiva:** Que a ideia é que a esteira ela seja mais simplificada, né?  
**Eduardo Maçan:** Так.  
**Aurelio Saraiva:** Tipo, é um lead novo, né? Eh, o cara é proprietário, é proprietário do veículo, não tem IQ, né? Eh, e aí eu acho que tem uma outro ponto que é não precisa de vistoria, mas eu não lembro qual é o cenário que não precisa de vistoria, né?  
**Marcelo Rodrigues (Marcelinho):** É, as isenções.  
**Aurelio Saraiva:** Tem algumas algumas questões assim, sabe?  
**Renan Santos:** É, hoje tudo isso é calculado em sequência ali, quase tudo, né? Não sei se o que daqui, eu não lembro qual política retorna, mas a maior parte disso tem sequência hoje. Então a gente tem, vou resumir, né, a parte da análise de crédito, mas é PQ AC,  
**Aurelio Saraiva:** Угуm.  
**Renan Santos:** né? Então fiz análise de crédito, aprovado, faz titularidade, identifica se é titular e já faz essas verificações de isenção, se é se é isento para residência, isento para renda e o outro que você comentou a vistoria, né?  
   
 

### 00:04:48

   
**Renan Santos:** centoria e que é o que a gente chama de turbo até hoje. A gente faz a segmentação, a gente tem um perfil turbo que eu fico um pouco na dúvida dissop.  
**Ronaldo Dias:** Eu  
**Renan Santos:** A gente já tinha o perfil turbo, o que que é o ouro além do turbo, sabe? Porque o turbo já era alguém tipo,  
**Aurelio Saraiva:** É, não sei. Inventar esse nome aí,  
**Renan Santos:** é,  
**Aurelio Saraiva:** a gente pegou.  
**Renan Santos:** entendeu?  
**Ronaldo Dias:** já vi como sinônimos até, tá? Eu não tenho certeza se é exatamente igual,  
**Renan Santos:** É,  
**Aurelio Saraiva:** É,  
**Ronaldo Dias:** mas eu já vi dado de forma equivalente.  
**Aurelio Saraiva:** no passado também é chamado no passado também é chamado esteira verde,  
**Renan Santos:** mas eu mas é que eu  
**Aurelio Saraiva:** tá?  
**Renan Santos:** não é que eu não acompanhei mesmo, mano. Eu tava com frecções, eu não acompanhei mesmo, tipo, o como começou. Eu sei que eles já estão quase entregando já o a parte de perfil ouro que eles estão fazendo, só que eu não acompanho. Mas o por isso que eu falo, por isso que eu perguntei, né? Se a gente esperar as análises de creche fazer uma nova, que talvez para uma primeira para uma primeira entrega a gente poderia aproveitar esse esse fluxo de entrada ali, que pro usuário não muda nada.  
   
 

### 00:05:34

   
**Renan Santos:** Entre a a entre PQ e C, tá? Entre PQ e C, o usuário não tem ação hoje,  
**Aurelio Saraiva:** Угу.  
**Renan Santos:** a não ser que a gente queira colocar ações para ele também na nossa esteira ali, daria para aproveitar isso pelo menos como inicial, tá? facilitaria essa questão de saber se é turbo, ouro, enfim, para para desviar para  
**Eduardo Maçan:** Or, agora uma uma outra questão aqui. Eh, tô perguntando assim, eh, sem pensar muito, tá? Então eu vou, tô terceirizando o raciocínio para vocês. Eu entendo que pular da esteira nova para velha eh no meio do caminho não seria aceitável e nem e nem factível. Mas e se a gente construir a esteira nova do fim pro começo e a gente eh jogar as pessoas que estão qualificadas para concluir na na esteira nova e a gente vai preenchendo ela com mais coisas e e vai podendo fazer essa esse transbordo  
**Ronaldo Dias:** M.  
**Eduardo Maçan:** antecipadamente até a gente poder fazer no começo. Não seria um caminho também, porque aí a gente, eu tô entendendo que as pessoas que chegam no final da esteira antiga, elas já estão bem qualificadas, né?  
**Aurelio Saraiva:** Eh,  
   
 

### 00:06:47

   
**Ronaldo Dias:** Eh,  
**Aurelio Saraiva:** isso aumenta a complexidade porque a gente tem um monte de retrocompatibilidade com o core, né? Ou seja, eu vou ter que construir essa essa esteira compatível com o core, né? Eh,  
**Ronaldo Dias:** Eh, Eh, Eh,  
**Aurelio Saraiva:** e garantir que todos os componentes de plataforma estejam sincronizados corretamente para poder chegar na esteira nova, sabe? Eh, além disso, né, a gente tem algumas restrições aí, né, da nova estrutura, onde eu para eu escrever, por exemplo, em person, eu vou ter que estar com o token do cliente, né? Eh, então eu não consigo chegar lá na esteira antiga, né? Às vezes eu não tenho o token, eu vou ter que mudar o lead forming aqui para poder suportar os novos componentes de plataformas, né? Então, assim, vai aumentar muita complexidade aqui, né? Eh, de retrocompatibilidade entre as duas esteiras, né?  
**Eduardo Maçan:** Tá?  
**Ronaldo Dias:** Eh,  
**Eduardo Maçan:** Eh,  
**Aurelio Saraiva:** mesmo mesmo sendo só o final,  
**Eduardo Maçan:** então qualquer tipo de transbordo,  
**Aurelio Saraiva:** né?  
**Eduardo Maçan:** eu eu tava considerando só o transbordo para a esteira antiga como complexo, mas realmente qualquer tipo de transbordo de uma esteira para outra acaba tendo esse tipo  
   
 

### 00:07:43

   
**Ronaldo Dias:** você tem um trabalho de de adaptação, né, de uma para outra, não importa para qual lado que seja, né?  
**Marcelo Rodrigues (Marcelinho):** Isso e a gente já eh experimentou um pouquinho na quando foi fazer a migração de person lá, né, no core migration. E a gente vê que não depara também simples. Às vezes às vezes é um é um mundo diferente e a gente tenta encaixar assim umas é meio complicado de encaixar e tem dados que não tem plataforma na esteira nova, antiga, a gente tem que ver exatamente. Acho que isso bate também com o POR ele falou da gente enxugar a esteira. Eu acho que as informações também tem que a gente precisa enxugar porque tinha um monte de informação que a gente não sabe  
**Eduardo Maçan:** Ja.  
**Marcelo Rodrigues (Marcelinho):** exatamente se precisa ou não, né?  
**Aurelio Saraiva:** É, foram teste teste de features no passado que ficou até hoje lá, tá sendo preenchido,  
**Marcelo Rodrigues (Marcelinho):** É.  
**Aurelio Saraiva:** alguém tá num processo, não sabe nem por, tá, mas tá lá fazendo a mesma coisa todo dia.  
**Marcelo Rodrigues (Marcelinho):** Não.  
**Ronaldo Dias:** E e gente, tem uma dúvida. A gente falou de dívida aqui, tá como um critério forte.  
   
 

### 00:08:39

   
**Ronaldo Dias:** A gente consulta a dívida de qual fonte é bassen e molar para isso ou qual que é o zapei?  
**Marcelo Rodrigues (Marcelinho):** Não,  
**Ronaldo Dias:** Eu já vi é data do veículo,  
**Eduardo Maçan:** Molicar é dados de veículo.  
**Aurelio Saraiva:** F.  
**Ronaldo Dias:** tá?  
**Marcelo Rodrigues (Marcelinho):** é, eu pelo que eu lembro assim, a gente usa Ben, eu não sei se agora vai ficar uma indireção por causa do novo rating lá, né? O o novo o score, né, do cliente. O a gente tá trocando, acho que a o Serasa, né, Renan? Acho que você tem mais contexto aí.  
**Eduardo Maçan:** Tinam serviços da B3,  
**Renan Santos:** É, o é o o Ben,  
**Eduardo Maçan:** não era também.  
**Renan Santos:** ele vai retornar vai ser ele vai ser usado para cálculo de comprometimento de renda. Ele não diz se a pessoa tem dívidas. Eh, não que ele não diz, mas ele não traz o valor, se eu não me engano, o valor mesmo da dívida, esse tipo de coisa, a gente pega de alguma outra fonte. Eh, eu eu não lembro se é durante a análise de crédito,  
**Eduardo Maçan:** M.  
**Renan Santos:** tá?  
   
 

### 00:09:31

   
**Renan Santos:** ou ser uma política adjacente depois que já é aprovada em crédito que a gente faz para buscar porque é muito muito ligado com formalização, essa questão da dívida, formalizar a dívida ali, eu fico um pouco na dúvida se não é alguma política manual que roda, tá? Só que aí eu passou da análise de crédito, eu perguntei, Marcelinho,  
**Aurelio Saraiva:** É,  
**Renan Santos:** não sei se quais serasa não,  
**Aurelio Saraiva:** mas não é a Serasa que a gente roda.  
**Renan Santos:** não. O isso aí é para score, score e rate,  
**Marcelo Rodrigues (Marcelinho):** Isso Discord  
**Renan Santos:** né? O CASA a gente deixou de usar agora e dentro,  
**Aurelio Saraiva:** Z  
**Renan Santos:** acho que dentro do ASA V5 já não tem CERASA mais eles não consultam serasa e a gente também não consulta para outras coisa aqui. O o ASA consulta outras fontes, o ASA interno, né? Eh, e ele define um rating, um score e um rating, é o que a gente tem ali, o a questão do valor que a pessoa tem de dívida, débitos que ela tem, esse tipo de coisa. São são outras fontes.  
**Ronaldo Dias:** O o débito de um veículo específico não deve vir no Bassen, porque o Bassem ele traz as dívidas baseadas num tipo,  
   
 

### 00:10:20

   
**Renan Santos:** Não,  
**Ronaldo Dias:** né? Então sei lá, vai falar que tem dívida, pode ser que sei lá, um empréstimo pessoal, uma alienação de alguma coisa,  
**Renan Santos:** exato.  
**Ronaldo Dias:** mas você não consegue saber se aquela dívida é exatamente daquele veículo que tá na operação. Então,  
**Renan Santos:** Isso é pensando em dívida que a pessoa tem que pagar para seguir ou IQ do  
**Ronaldo Dias:** por isso que eu imaginei que consultasse de outra fonte.  
**Renan Santos:** veículo, que é o que importa pra gente ali, tipo dívidas do carro mesmo que ela tá e IQ. Aí são fases  
**Marcelo Rodrigues (Marcelinho):** Mas eu entendi que o Bassen também ele tava para ser substituído,  
**Ronaldo Dias:** Era  
**Renan Santos:** diferentes.  
**Marcelo Rodrigues (Marcelinho):** né? Porque a gente tava falando em não pegar mais autorização do Bassin com PAC, pelo que eu tinha  
**Ronaldo Dias:** um era um desejo o pessoal de não sei como é que tá exatamente alto,  
**Marcelo Rodrigues (Marcelinho):** entendido.  
**Ronaldo Dias:** mas falando que eu ouvi para home,  
**Renan Santos:** Ainda dou uma nova azul.  
**Ronaldo Dias:** era um desejo, mas ainda não tava materializado, tá?  
**Renan Santos:** Isso. Mesma coisa aqui.  
**Ronaldo Dias:** definição.  
**Renan Santos:** Eles ainda querem tipo não depender do Bassen,  
**Eduardo Maçan:** Ne.  
   
 

### 00:11:07

   
**Renan Santos:** mas hoje a gente ainda depende. Então ainda tá na esteira o comprimento usado.  
**Marcelo Rodrigues (Marcelinho):** É, é, é que tem várias vários pontos, né? Então a gente tem que ver, ah, tem bloqueio judicial, tem um monte de coisas, né, relacionado a isso daí e e cliente, acho que o crédito olha mais esse mundo mesmo. Realmente veículo, ele é mais esmiuçado ali na parte de contrato, na na política de contrato que acontece quando tá para fechar a pasta, que a gente já tem vários dados do veículo, ele roda lá dentro e alguns são feitos na mão,  
**Ronaldo Dias:** Eu  
**Marcelo Rodrigues (Marcelinho):** né? Algumas validações são feitas na mão hoje, os que não são perfil ouro, a gente tá falando muito do perfil ouro, porque a diferença é que o perfil ouro não precisa dessa análise. A gente conseguiria atingir ver a análise automática. As coisas que a gente precisa analisar manualmente hoje, que a gente não tem, eh, são esses itens que estão fora do perfil OR. Acho que essa é a principal marcação desse perfil OR que a gente tem na esteira, por exemplo, ah, a documentoscopia, a gente tava iniciando a document tá em andamento ainda, né?  
   
 

### 00:12:06

   
**Marcelo Rodrigues (Marcelinho):** Então, alguns documentos a gente não consegue validar, a gente não tem o ACR pronto para validar isso. Então, automaticamente, esses perfis aí não entram no ouro, né?  
**Ronaldo Dias:** eu levantei a questão da dívida porque, por exemplo, se se a gente consegu conseguisse pelo menos inferir, por exemplo, pelo meio, por meio do Bassen, o Bassen não tem custo,  
**Marcelo Rodrigues (Marcelinho):** Eu  
**Ronaldo Dias:** até onde eu sei, é muito barato, porque todo mundo consulta o Bassen, eu acho. já mais em topo de funil assim que tem o aceite.  
**Marcelo Rodrigues (Marcelinho):** acho que o Sudas API, não é? Que era, o, eu não lembro se tá na política de contratos, já não tava acompanhando essa evolução lá pelo time de motores, mas ainda que eles estavam plugando aos poucos as consultas, mas isso é feito manualmente por formalização eh o não perfil ouro, né? Ele é feito lá pelas API. Eu acho que essa já deve estar automatizada inclusive, porque acho que é um requisito pra gente ter o perfil ouro, senão a gente não consegue saber se realmente  
**Ronaldo Dias:** É porque aí eu minha sugestão era colocar isso mais pro topo do funil como um dos critérios  
**Aurelio Saraiva:** Угуm.  
   
 

### 00:13:06

   
**Ronaldo Dias:** pra gente eliminar a parte da dívida, porque eu eu não sei se a gente pergunta pro cliente se existe alienação no Lform e o quanto esse essa resposta do cliente é de fato confiável,  
**Eduardo Maçan:** confiável.  
**Ronaldo Dias:** né? Eh, em home não é tanto, então a gente até percebe, mas é mais para um filtro inicial ali de PQ, um filtro barato. Eh, mas na hora de fazer a análise de crédito, a gente pega o valor que vem do birô, né? Não dá para confiar no que o cliente fornece.  
**Renan Santos:** É, para alto a gente não nem pergunta dívida, na verdade, a gente pergunta o IQ, né, que é o que falta pagar do veículo. Se tem alguma dívida PVA,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Renan Santos:** alguma coisa,  
**Ronaldo Dias:** Ah,  
**Renan Santos:** a gente nem  
**Ronaldo Dias:** não é isso, é isso. É em home.  
**Marcelo Rodrigues (Marcelinho):** Italian.  
**Ronaldo Dias:** É isso também.  
**Renan Santos:** pergunta.  
**Ronaldo Dias:** Só que planos em home só para PQ a gente usa ali dali paraa frente já não tem o mesmo, não tem peso essa informação, né? Vale o que a gente encontrou, porque geralmente o cliente vai não sabe muito bem o saldo devedor dele, né? Eh, e isso é super relevante ali pra gente, mas aqui a gente precisa saber se tem ou não tem.  
   
 

### 00:14:03

   
**Ronaldo Dias:** Então, dá para tentar confiar no que ele disse no no momento da entrada ou consultar um Ben e vê se tem um tipo de dívida de de alienação de veículo, que já pode ser um dos critérios pra gente já fazer o transbordo pro paraa esteira antiga. E aí um ponto que acho que a gente precisa ter em mente também é com relação ao tempo de execução, porque a gente também não pode sobrecarregar tanto esse processo. Até a gente tava citando a PQ, pelo que me explicaram, a PQ ela roda em em paralelo, ela não é sequencial à criação do leado. Você cria o lead, roda PQ, tá rodando uma série de coisas e isso agrega ali pro pra gente ter o processamento automático, né, que é o o submission aqui, né? Acho que o pelo não é  
**Marcelo Rodrigues (Marcelinho):** Então é sequencial, é sequencial. Eh, você cria o lead ali,  
**Ronaldo Dias:** sequencial.  
**Marcelo Rodrigues (Marcelinho):** ele roda PQ. Se não aprovou na APQ, ele nem cria a ele cria o lead no core lá, né? Quando é criado tal,  
**Ronaldo Dias:** Aham.  
**Marcelo Rodrigues (Marcelinho):** ele roda PQ, só que ele nem cria application no core e nem a application hoje,  
**Ronaldo Dias:** Ah,  
   
 

### 00:15:06

   
**Marcelo Rodrigues (Marcelinho):** né?  
**Ronaldo Dias:** eu tinha entendido diferente. Eu quando os meninos estavam explicando ali o a parte de orquestração do submich, eu tinha entendido que era tudo em paralelo e ele agregava essas respostas no processo submich,  
**Marcelo Rodrigues (Marcelinho):** Não tem alguns eventos que realmente são em paralelo,  
**Ronaldo Dias:** mas não.  
**Marcelo Rodrigues (Marcelinho):** mas é logo depois disso. Então a PQ tá aprovada,  
**Ronaldo Dias:** Ah,  
**Marcelo Rodrigues (Marcelinho):** aí sim ele vai rodar,  
**Ronaldo Dias:** tá.  
**Marcelo Rodrigues (Marcelinho):** tipo aí a parte de baixofonado. E aí esse ponto que eu falei lá era: "Ah, por que que eu comentei até, pô, seria legal se a gente não tivesse BACEN? Porque a gente tiraria essa complexidade toda porque aí Bassem Bassem for nada nem conta, né? Acho que já seria fora, mas tipo Bassen, autorização de Bassenha ali de que a gente roda uma validação para ver se é não é fraude, se é ele mesmo dados votos e tudo mais.  
**Aurelio Saraiva:** Mas a gente pode ajustar, né? Então,  
**Marcelo Rodrigues (Marcelinho):** Então,  
**Aurelio Saraiva:** quando a gente tiver desenhando a esteira ali junto com motor, a gente pode propor essas mudanças aí, né, de redução de complexidade,  
   
 

### 00:15:50

   
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Ronaldo Dias:** Eh,  
**Renan Santos:** Mas, mas esse essa questão do tempo é é um bom ponto,  
**Aurelio Saraiva:** né?  
**Marcelo Rodrigues (Marcelinho):** Isso,  
**Renan Santos:** tá? Porque a nossa análise de crédito hoje ela é considerada lenta.  
**Marcelo Rodrigues (Marcelinho):** isso.  
**Renan Santos:** A média acho que tá em 20 segundos depois das últimas coisas que a gente fez. E ela não roda ainda. Isso sem contar, tá? Hoje a titularidade essa de contratos que o Marcelinho falou outras coisas que precisa pro perfil outro. Eh, então beleza, a gente vai criar uma política nova de crédito que vai ser otimizada, mas se ela precisar confirmar basicamente as mesmas afirmações, não vai mudar muito ali quais são as pontas que o que o time vai puxar.  
**Marcelo Rodrigues (Marcelinho):** Verdade.  
**Renan Santos:** Então pode ser que a gente tenha uma análise lenta ainda para saber se é ouro. Então isso isso é um ponto porque se a gente vai tomar essa decisão antes de decidir se ele vai para antiga ou paraa nova, a gente podear mais ainda o tempo de análise que que o usuário já tem ali, tá? Tem mais um cuidado.  
**Aurelio Saraiva:** Isso aí.  
**Marcelo Rodrigues (Marcelinho):** Isso. Mas vai ser o personal  
   
 

### 00:16:38

   
**Aurelio Saraiva:** Aí aí a gente tem que considerar o que que o que que faz sentido a gente colocar ali, né? Como disse, né? Eh eh a gente vai antecipar a análise,  
**Marcelo Rodrigues (Marcelinho):** pequeno.  
**Aurelio Saraiva:** né? Beleza, que não prejudique, né? E que permite com que eu aumente a probabilidade de ser um ouro, né? E aí a gente vai olhar se, ah, tá levando 2 minutos para reconsultar, por exemplo, no cara, provavelmente isso não vai entrar nessa PQ, né? Vai ficar para  
**Ronaldo Dias:** É aí. Aí a gente vai ter que  
**Marcelo Rodrigues (Marcelinho):** É porque o problema também a gente meio que tá perdendo esses ladivando.  
**Aurelio Saraiva:** depois.  
**Ronaldo Dias:** controlar.  
**Marcelo Rodrigues (Marcelinho):** Eu acho que na real a gente tá praticamente perdendo mesmo que a gente jogue na esteira, porque por causa desse tempo que aumentou mesmo ali pro Renan, tá? Acho que um ponto de atenção tomar cuidado. Na verdade a esteira a gente fala que é lento, mas assim é coisa de alguns segundos, né?  
**Renan Santos:** Isso.  
**Marcelo Rodrigues (Marcelinho):** Então um segundo a mais já é muito impactante porque a tela fica carregando lá, ó.  
   
 

### 00:17:24

   
**Marcelo Rodrigues (Marcelinho):** Estamos analisando seu crédito. É por isso que é a percepção ali do cliente é muito complicada e o cliente vai embora e não volta, mesmo ele recebendo comunicação por e-mail. Aí em teoria a gente fazendo esse processamento aí, se a gente aumenta, vai se 5 segundos para reconhecer, ah, não é, a gente joga pra esteira anterior, ela vai rodar todo o resto. Então são 5 segundos a mais daquele lá. Então, praticamente a gente perdeu esses leads que a gente tá puxando até para avaliar se é perfil ouro ou não. Tipo, grande parte a gente vai perder,  
**Renan Santos:** Boa.  
**Marcelo Rodrigues (Marcelinho):** né? Tem um drop.  
**Renan Santos:** Mas eh são são coisas mais práticas a gente ter o cuidado dele,  
**Ronaldo Dias:** Será que a gente vai?  
**Renan Santos:** tipo quando for fazer essa análise, cuidar bem ali com o tempo pra derivação,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Renan Santos:** porque realmente a gente vai ter que esperar derivar. Uma coisa que reduz um pouco isso que eu vi no desenho ali que você fez, acho que você tinha comentado, a gente primeiro vai rodar o AB e numa porcentagem pequena vai ter essa lentidão, né?  
   
 

### 00:18:15

   
**Renan Santos:** Então vai depender muito dessa porcentagem. Joguei 1%, putz, 1% que vai ficar mais lento, OK, eh, a gente releva, mas conforme a gente for aumentando isso, vai aumentando possibilidade da gente perder esses dias,  
**Aurelio Saraiva:** Sim,  
**Renan Santos:** né?  
**Aurelio Saraiva:** é isso mesmo. Mas aí o ponto é que assim, eh, vamos supor um cenário hipoteca, tá? Ah, esteira ouro tá funcionando perfeitamente e teoricamente a gente poderia fazer rolout 100% e todo mundo quer esteira ouro, né? Eh, não, não, não roda porque senão eu vou aumentar essa política aí, né, demais, né? Eh, e vai ficar muito caro. Que que muito provavelmente a gente deve fazer, tá? Eh, isso eu tô imaginando de termo de estratégia, tá? Eh, a gente deve manter talvez 1 ou 2%, tá? Eh,  
**Ronaldo Dias:** Eh,  
**Aurelio Saraiva:** paraa nova esteira, mesmo que ela esteja OK. Aí a gente deve incrementar na esteira uma nova, um novo perfil de cliente. Então, agora eu vou suportar ali na esteira eh eh não donos, tá?  
   
 

### 00:19:14

   
**Aurelio Saraiva:** Eu vou suportar as pessoas que não são donas de veículo, tá? Se eu tô inserindo pessoas que não é dono do veículo na esteira nova, significa que eu consigo tirar essa análise da PQ inicial, entendeu? Então eu consigo aumentar o custo,  
**Eduardo Maçan:** Mhm.  
**Aurelio Saraiva:** eu consigo aumentar percentual ali, né? Eh, sem aumentar o custo da PQ.  
**Ronaldo Dias:** p\*\*\*.  
**Aurelio Saraiva:** Aí, beleza, tá funcionando.  
**Ronaldo Dias:** Так.  
**Aurelio Saraiva:** Perfeito. Agora eu tenho esteira ouro e mais e não donos. Aí agora eu vou colocar ali uma nova habilidade na na esteira nova, que é lidar com IQ. Se eu vou lidar com IQ, beleza, agora eu posso tirar mais algumas regras da da PQ inicial, né, e aumentar o percentual dela. Então assim, quando a gente for tombar 100%, na verdade essa PQ ela é temporária. Essa PQ ela não deveria existir, entende? A medida que que a que que a esteira ela vai suportando novo novas eh capabilities aí, né, a gente deve desidratar essa PQ, né, ou deixar ela mais barata para poder aumentar o percentual de processamento dela,  
   
 

### 00:20:06

   
**Ronaldo Dias:** M.  
**Aurelio Saraiva:** tá?  
**Marcelo Rodrigues (Marcelinho):** Show. Acho que funciona bem  
**Aurelio Saraiva:** Então vai meio que nesse modelo. Então uma vez que a esteira inteira ela esteja eh suporta todos os uses da ou pelo menos  
**Marcelo Rodrigues (Marcelinho):** mesmo.  
**Renan Santos:** Oi, M.  
**Aurelio Saraiva:** 90% us case da esteira antiga, né, significa que eu consigo tirar essa talvez saq e começar a fazer o percentual via testa B direto já.  
**Marcelo Rodrigues (Marcelinho):** Chegou muito bom. É, se o cálculo compensar realmente, mas assim, o ponto só é que a gente tem que ter tentar meio traçar um plano para considerar que talvez a gente esteja perdendo esses 1% que a gente tá derivando, sabe? Acho que um cálculo um pouco mais assim conservador ali, porque esse tempo conta também no drop, né? Mas aí talvez time de Analix é muito bom nisso, né? Acho que ele poder ajudar a gente.  
**Aurelio Saraiva:** É, aí a galera galera faz os cálculos lá.  
**Marcelo Rodrigues (Marcelinho):** É.  
**Ronaldo Dias:** E eventualmente a gente, sei lá, no pior cenário otimiza o APQ, que acho que tinha uns mato alto lá,  
   
 

### 00:21:03

   
**Aurelio Saraiva:** Eh,  
**Ronaldo Dias:** né?  
**Marcelo Rodrigues (Marcelinho):** É, tem muita coisa,  
**Ronaldo Dias:** o pior cenário para não  
**Renan Santos:** Ah, PQ hoje ela é relativamente rápida,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Renan Santos:** assim, tipo, ela não é o maior ofensor ali da análise de crédito, mas ela faz bastante análise mesmo para, enfim,  
**Marcelo Rodrigues (Marcelinho):** É, ela dropa 60% dos leaders hoje.  
**Renan Santos:** o acho que essa que é  
**Marcelo Rodrigues (Marcelinho):** É impressionante, né? Ela bloqueia aqui,  
**Renan Santos:** importante.  
**Marcelo Rodrigues (Marcelinho):** porque aí são é muito leíd que entra aqui que não, tipo, ah, já pedi empréstimo, mas tá recusado, não faz sentido. Eh,  
**Renan Santos:** E era era maior, né,  
**Marcelo Rodrigues (Marcelinho):** enf.  
**Renan Santos:** Marcelin? Isso aí mudou por causa do ASA. 60%, era uns 80%,  
**Marcelo Rodrigues (Marcelinho):** Ah, é.  
**Renan Santos:** 75,  
**Marcelo Rodrigues (Marcelinho):** Ah, é verdade. É verdade.  
**Renan Santos:** 80 era bastante drop era bem maior.  
**Marcelo Rodrigues (Marcelinho):** Por causa do  
**Eduardo Maçan:** Каза  
**Renan Santos:** Depois do ASA,  
   
 

### 00:21:39

   
**Ronaldo Dias:** Caraca.  
**Marcelo Rodrigues (Marcelinho):** as  
**Renan Santos:** depois da migração pro ASA V5 que a gente deixou de usar o Serasa e trocou o score, a gente passou a provar mais na pequena.  
**Marcelo Rodrigues (Marcelinho):** é.  
**Renan Santos:** Não, não foi de propósito. O pessoal percebeu e foi estudando, mas meio que se manteve. Eles entenderam que tava funcionando bem assim.  
**Marcelo Rodrigues (Marcelinho):** cara apavorado, né, que falou: "Nossa,  
**Ronaldo Dias:** É o modelo de AS é um modelo de  
**Marcelo Rodrigues (Marcelinho):** aumentou muito a origem, a gente aumentou sem querer  
**Ronaldo Dias:** risco bastante alto em nome é o que significa sigla.  
**Marcelo Rodrigues (Marcelinho):** assim".  
**Renan Santos:** Eh  
**Eduardo Maçan:** Ja.  
**Ronaldo Dias:** Exatamente. Eu acho que é ser é score alto ou alguma coisa. O começo eu não sei.  
**Renan Santos:** é asa, não sei se é uma sigla, imagino o que seja também. Ou se eles pegaram tipo do ser asa, uma coisa assim para fazer um apelido.  
**Eduardo Maçan:** É, é do é o Serasa que oferece esse score.  
**Renan Santos:** Não, o asa é interno calculado.  
**Ronaldo Dias:** Não.  
**Renan Santos:** Não acreditas hoje.  
**Eduardo Maçan:** Ah,  
**Renan Santos:** Isso a gente já tinha ele antes,  
   
 

### 00:22:28

   
**Eduardo Maçan:** é nossa.  
**Renan Santos:** versão V4 que eles falam, né? Aa V4, mas o ASA V4 dependia do Serasa. Ele consultava o Serasa para compor o score dele. O Aa V5 deixou de depender do Serasa. Então ele pega outras fontes ali. Essa aqui foi a maior mudança. E é um cálculo interno, então a gente tem um controle maior assim sobre e só falando, tipo, hoje ele é usado na esteira toda, tipo, a gente vai até o funding lá com esse square asa. A gente fez até uma medicação recente para queimar mesmo o serasa do do esto.  
**Ronaldo Dias:** é que pro por questões de funding, a gente tem que fornecer um tem um score mínimo que você tem que respeitar, né? Eh, e aí eu houve uma negociação para não usar o Serasa e usar esses scores internos. Só que aí cada produto tem o seu, né? Acho que aí tem nuances, né? Então, em alta é o asa e em home é o por isso que eu acho que é uma sigla,  
**Eduardo Maçan:** M.  
**Ronaldo Dias:** porque o o h do é de homem começo,  
**Renan Santos:** Ah, boa.  
**Aurelio Saraiva:** Uhum.  
**Renan Santos:** O A deve ser de alto,  
   
 

### 00:23:25

   
**Ronaldo Dias:** eu não sei que é.  
**Renan Santos:** né? O S de score alto, alguma coisa.  
**Ronaldo Dias:** É.  
**Renan Santos:** Score alto também.  
**Aurelio Saraiva:** Beleza. Só pra gente definir então os próximos passos aqui.  
**Renan Santos:** Вот  
**Eduardo Maçan:** É, a gente precisava, o que eu fiquei com com o dever de casa foi estimar o desenvolvimento dessas coisas, achar um o encontrar um design aqui que a gente concorda e estimar Qual seria o esforço? quanto tempo, quantos desenvolvedores, sei lá, pra gente implementar isso.  
**Renan Santos:** Aqui a gente tá falando de esse nova esteira ali envolve front, back end backofice laural tem algum desenvolvimento a mais ou a gente já consegue montar o back end plugado nele, por exemplo, o consultor vai atender esse lead, ele já logaria lá no backofice nosso ou a gente ainda tem que fazer alguma coisa em relação a  
**Aurelio Saraiva:** E isso, ele vai logar lá,  
**Renan Santos:** isso?  
**Aurelio Saraiva:** mas é não existe telas de autoet lá, né? Então tem que construir telas, tá? Então,  
**Renan Santos:** Ah,  
**Aurelio Saraiva:** por exemplo,  
**Renan Santos:** tá.  
**Aurelio Saraiva:** teria que construir a, sei lá, uma ficha do cliente, coisas assim, tá?  
   
 

### 00:24:39

   
**Aurelio Saraiva:** Mas a inicialmente, tá, não é para ter backoffice, tá? Assim, se a gente for, a gente vai ter o backoffice, tá? Mas não atividade de backoffice, tá?  
**Eduardo Maçan:** Так.  
**Aurelio Saraiva:** Então,  
**Marcelo Rodrigues (Marcelinho):** A gente vai rejeitar,  
**Aurelio Saraiva:** o backoffice inicialmente ele vai ser muito consultivo,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** tá? pro time de CX ou para começar. Então, eu vou talvez ter uma opção para digitar o CPF de cliente, alguma proposta, eu vou ver o status on tá os dados pro cliente, mas eu não vou ter opção de editar, aprovar crédito, coisas assim. Tô dando exemplo,  
**Renan Santos:** calculadora,  
**Aurelio Saraiva:** tá?  
**Renan Santos:** todas as complexidades que a gente tem na MDO hoje não vai ter  
**Aurelio Saraiva:** Calculadora, não, não, nada disso aí. A gente começa com o básico, né?  
**Renan Santos:** nada.  
**Aurelio Saraiva:** E aí a gente deve inserir as coisas no backoffice, né, conforme a necessidade. Por quê? Porque a premissa é self service. Então,  
   
 

### 00:25:18

   
**Renan Santos:** Perfetto.  
**Aurelio Saraiva:** se a gente estressou estressou as possibilidades self service, não conseguimos resolver. Então aí sim a gente deve criar uma atividade manual, uma tarefa manual pro consultor fazer, sabe? Então não é a gente não vai replicar a esteira do jeito que ela tá hoje,  
**Marcelo Rodrigues (Marcelinho):** Mas eu acho que a gente vai precisar desenvolvimento na esteira antiga também na parte de assim,  
**Aurelio Saraiva:** tá?  
**Marcelo Rodrigues (Marcelinho):** porque não dá pra gente simplesmente ignorar. O pessoal quando consulta, olha o histórico dos leads e vê as criações. A gente acho que tem que no mínimo colocar um cardzinho a mais consultando eh a parte nova, o sistema novo para saber que a pessoa pegou empréstimo,  
**Aurelio Saraiva:** Ah,  
**Marcelo Rodrigues (Marcelinho):** por exemplo.  
**Aurelio Saraiva:** tá. Isso já tá disponível no backofice já tá. Eh, dá para ser constado internamente lá  
**Marcelo Rodrigues (Marcelinho):** Mas isso,  
**Aurelio Saraiva:** dentro.  
**Marcelo Rodrigues (Marcelinho):** o problema é que hoje como funciona com os consultores, a gente só precisa revisitar isso pelo menos. Eles botam CPF na tela do MDO ali e olham ali pelo MDO.  
   
 

### 00:26:09

   
**Marcelo Rodrigues (Marcelinho):** Aí seria um sistema mais para eles olharem o histórico do cliente. Não estaria ali na mão.  
**Renan Santos:** É,  
**Marcelo Rodrigues (Marcelinho):** Vai ter que consultar ali e consultar  
**Renan Santos:** em relação a isso,  
**Aurelio Saraiva:** Não,  
**Renan Santos:** tem tem até o ponto da Eu vou eu vou mostrar a tela aqui,  
**Aurelio Saraiva:** não, mas não entendi não.  
**Renan Santos:** mas acho  
**Marcelo Rodrigues (Marcelinho):** backofice.  
**Aurelio Saraiva:** Sim, mas é que é que assim, se a gente for criar uma esteira nova, tá? Eh, o mesmo consultor, ele não vai estar olhando a esteira antiga e nem e esteira nova ao mesmo tempo, tá? Ou ele vai estar na esteira antiga ou ele vai estar na nova, se a gente tiver o consultório trabalhando, tá?  
**Ronaldo Dias:** Mas olha, acho que esse cenário é o cenário do client return,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Ronaldo Dias:** por exemplo,  
**Marcelo Rodrigues (Marcelinho):** Return.  
**Ronaldo Dias:** ele veio, entrou na esteira nova, ele não tinha um lead até então  
**Aurelio Saraiva:** É, é que é que a esteira nova é só cliente,  
**Ronaldo Dias:** alto novo isso  
**Aurelio Saraiva:** eh, é só cliente nova, né?  
**Ronaldo Dias:** aí caiu esse cliente, aí ele voltou pela velha.  
   
 

### 00:26:47

   
**Aurelio Saraiva:** Tá.  
**Ronaldo Dias:** Nesse cenário é o cenário que o Marcelinho tá comentando de que eles consultam, né, o a operação anterior. Aqui pode ser um ponto que a gente aceite que não vai consultar, por exemplo, que não vai ter, não vai ser visto ali, pode ser um tradeof que a gente assuma,  
**Aurelio Saraiva:** Tá, entendi.  
**Renan Santos:** é que o o return assim,  
**Ronaldo Dias:** né?  
**Renan Santos:** o return dentro de 30 dias que a gente fala que é o proposta válida, ele até faz sentido a a mesma pessoa que atua no anterior atuar, a gente manter ali e tal. Passou de 30 dias, é uma criação de um lead novo. Eh, até o se a operação nem consulta a ficha anterior, tá? O consultar ficha anterior é top. Quando é top faz sentido saber da ficha anterior, mas um return que já passou alguns dias, eles eles tratam como líder novo,  
**Marcelo Rodrigues (Marcelinho):** Ah,  
**Renan Santos:** então não não faz não faz diferença ele ter acesso anterior, tá? E aí eu entendo que se um se alguém na esteira nova tiver com uma proposta válida,  
**Marcelo Rodrigues (Marcelinho):** Так.  
**Renan Santos:** deveria de ser continuar sendo direcionado para pra esteira nova. Só tem que cuidar se a nossa segmentação de AB vai saber diferenciar ali,  
   
 

### 00:27:47

   
**Eduardo Maçan:** M.  
**Renan Santos:** porque os dados são estranhos, né? Pessoal pode entrar com e-mail diferente, tem que fechar bem certinho ali.  
**Aurelio Saraiva:** Eh, ela vai ter que autenticar, né? Porque assim, se ela botar em um CPF, o mesmo CPF, ela ela vai passar pela nova esteira e a nova esteira vai precisar de autenticação, tá? Então assim, vai ter eh,  
**Ronaldo Dias:** Eh  
**Aurelio Saraiva:** tipo, não dá para não vai dar para ela seguir na esteira nova se ela não fizer o TP de email e telefone, por exemplo, algumas validações básicas, sabe? Então deve inserir alguma alguns atritos na nas teiras aí,  
**Renan Santos:** Boa.  
**Marcelo Rodrigues (Marcelinho):** É, é,  
**Aurelio Saraiva:** tá?  
**Marcelo Rodrigues (Marcelinho):** não quer falar tipo, não, não só returning, tá? O próprio top mesmo. Como é que a gente vai lidar com top, por exemplo, porque eu imagino assim, pensando já lá na frente, a pessoa tá vai pedir um, isso aí vai sair hoje. Se a gente for olhar como é top hoje, ele é baseado no tabelão. Essa pessoa vai ganhar limite lá na frente, o pessoal vai calcular que, olha, esse CPF tem limite porque ele foi originado na Playira nova, mas ele tem limite aqui, acho que é um bolsão só.  
   
 

### 00:28:41

   
**Marcelo Rodrigues (Marcelinho):** E aí vai exibir o card de top. Então a pessoa vai entrar em top pela esteira antiga e aí vai dar problema porque se eu não tenho esse cadastro no MDO, na hora que eu buscar lá como que ele fica? Ele vai associar o lead errado, falando que o lead anterior é o outro, vai pegar número errado de CCB. Eu acho que vai dar complicações ali. Acho que a gente precisa estudar também esse mecanismo, como que fica a top ali. Ou se a gente bloqueia e falar: "Não, olha, filtra dessa lista aí, não traz top aqui". Quando  
**Aurelio Saraiva:** É o que a gente o que a gente tinha a conversado, por exemplo, em outros fóruns aí, tá? Ele não bater o martelo, mas seria que se rolar um topup e esse topup ele foi da esteira nova, ele vai pra esteira nova, ele não vai pra esteira antiga. Se o return, se ele rolar o return, ele vai pra esteira nova, ele não vai pra esteira antiga, sabe?  
**Marcelo Rodrigues (Marcelinho):** O problema é que o perfil ouro,  
**Aurelio Saraiva:** Claro,  
**Marcelo Rodrigues (Marcelinho):** top não é perfil ouro,  
   
 

### 00:29:30

   
**Aurelio Saraiva:** tem tem hã não não não perfil ouro,  
**Marcelo Rodrigues (Marcelinho):** né? Top não é perfil ouro. Esse  
**Aurelio Saraiva:** né? O o ponto é que eh a questão é de aumentar o capability ali,  
**Ronaldo Dias:** Eh, Eh,  
**Marcelo Rodrigues (Marcelinho):** problema.  
**Aurelio Saraiva:** sabe? Então assim, eu vou aumentar a esteira de esteira de alto, tá? E vou vou começar com esteira de esteira ouro.  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Aurelio Saraiva:** O que vai vir em seguida a gente não definiu ainda. Pode ser que eu coloque top,  
**Marcelo Rodrigues (Marcelinho):** Entendi.  
**Aurelio Saraiva:** pode ser que eu coloque return, pode ser que eu coloque eh eh perfil não dono,  
**Ronaldo Dias:** Eh Eh  
**Aurelio Saraiva:** pode ser que coloque, sabe? Então assim, tem esses pontos aí, tá? E aí tem que analisar os tradeoff, por exemplo, o que que a gente vai perder no caminho, né? Então pode ser, pode ser que chegue algum caso ali,  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Aurelio Saraiva:** ah, cara quer fazer um topup,  
   
 

### 00:30:06

   
**Eduardo Maçan:** M.  
**Aurelio Saraiva:** né? E só que ele foi pela esteira nova. Que que eu faço, né?  
**Marcelo Rodrigues (Marcelinho):** É,  
**Aurelio Saraiva:** Tem que se virar nos 30  
**Marcelo Rodrigues (Marcelinho):** não entendi o ponto.  
**Aurelio Saraiva:** aí.  
**Marcelo Rodrigues (Marcelinho):** É, a gente expandi. Só que aí tem esse ponto do Renan também, mas acho que tem outro mais agressivo, Renan, que é tipo, o pessoal hoje faz top para corrigir besteiras na esteira assim que rolaram, tipo, ah, o cliente entendeu errado, eu queria ajustar. Ele reclama, cai na ouvidoria.  
**Aurelio Saraiva:** É  
**Renan Santos:** É,  
**Marcelo Rodrigues (Marcelinho):** Aí eles fazem top papir porque a taxa é errada aqui.  
**Renan Santos:** mas daí não não vai.  
**Aurelio Saraiva:** sério?  
**Marcelo Rodrigues (Marcelinho):** Entendi errado.  
**Renan Santos:** É, mas pela premissa do auto serviço que aurélio comentou, tipo, ah, o mínimo necessário de ter um consultor atendendo, acho que é dá para relevar, isso não aconteceria. O ponto do top também seguir para cena nova, eu concordo até assim, a gente pode até simplificar já esse top ali,  
   
 

### 00:30:48

   
**Marcelo Rodrigues (Marcelinho):** Угу.  
**Renan Santos:** mas para mim já seria o segundo perfil que ele falou, a gente vai aumentar. Então, cara, tem que ser perfil ouro. Segunda coisa que a gente vai olhar, top. Top, quem veio por aqui, tipo, se alguém que já passou para uma foi pago, solicitar de novo e eu ter esse direcionamento de pô, vou manter ele aqui porque vai simplificar mesmo mantendo nova, que que eu tenho que fazer para tratar ele aqui? É até mais simples, tá? Top muitas amarras, Marcelinho sabe bem de histórico assim, né? que a gente pode se desvincilhar agora no novo. Então já talvez não seja tão complexo  
**Aurelio Saraiva:** É, muito provavelmente vai desfiliar, tá, Renan? Porque assim, tem uma, não sei o quanto que vocês estão acompanhando,  
**Renan Santos:** ali.  
**Aurelio Saraiva:** mas tem uma iniciativa chamada reestruturação em FINOPS, tá? Essa estrutura de reestruração, ela deve abarcar top também, tá? Eh,  
**Ronaldo Dias:** Eh,  
**Aurelio Saraiva:** topup e outras alterações no contrato existente aqui, tá?  
**Marcelo Rodrigues (Marcelinho):** e vai nascer por lá,  
**Renan Santos:** nem passaria, nem passaria pela BU,  
   
 

### 00:31:39

   
**Aurelio Saraiva:** Então a ideia isso nem nem nem de chegar na bo  
**Renan Santos:** por exemplo,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Renan Santos:** Já.  
**Aurelio Saraiva:** assim eh deveria ter um componente de interface onde eu reconheço que é o  
**Ronaldo Dias:** Eh  
**Aurelio Saraiva:** cliente tem um contrato já e eu já dou as opções ali se ele quer fazer um topup ou que vai fazer a reestruturação. E esse próprio componente já vai criar long dados do contrato anterior, o que que ele quer modificar pra gente seguir na esteira nova aqui de fazer o restante do dos dados, né? tipo rodar análise de crédito, rodar biometria, rodar dooscopia, se precisar gerar o contrato e fazer um board. Teoricamente a esteira, né, de auto, né, ela não deveria eh se preocupar com o topup e nem as alterações de contrato, né? Ah, meio que vai ficar toda minha camarrada,  
**Marcelo Rodrigues (Marcelinho):** É um ponto.  
**Aurelio Saraiva:** tá?  
**Marcelo Rodrigues (Marcelinho):** Eu tinha esquecido disso mesmo. Aí o único ponto é alinhar isso.  
**Ronaldo Dias:** อ  
**Renan Santos:** Boa.  
**Marcelo Rodrigues (Marcelinho):** Eu não sei quanto que tá entrega lá porque me parece ser gigantesco. Eles vão conseguir entregar no mesmo tempo que a gente?  
   
 

### 00:32:36

   
**Aurelio Saraiva:** Eh,  
**Marcelo Rodrigues (Marcelinho):** Eu não  
**Aurelio Saraiva:** a gente vai ter que fazer isso dá certo.  
**Renan Santos:** Mas a nossa premissa é que não tem top,  
**Marcelo Rodrigues (Marcelinho):** entendi.  
**Aurelio Saraiva:** Vai ter que fazer certo.  
**Renan Santos:** então que vai passar para estira nova.  
**Aurelio Saraiva:** É, dá tempo, dá tempo de de fazer o componente, né?  
**Marcelo Rodrigues (Marcelinho):** É, é que assim,  
**Ronaldo Dias:** อ  
**Marcelo Rodrigues (Marcelinho):** o que me preocupa também é que a gente tem muita coisa rolando ao mesmo tempo. A, em paralelo a isso, a gente tem a questão de BSP compra rolando lá, que eles estão preparando também algumas questões lá para fazer pagamentos tudo. Então, BSP também tá fazendo, né? Mas eu acho que isso é mais pro início do, talvez até meio do ano, né? Acho que eles concluam, né? Isso é mais brando. Mas também é uma coisa que a gente tem que alinhar,  
**Aurelio Saraiva:** no meio do ano. Não,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** a gente tem que terminar agora em que em Q1 esse negócio.  
   
 

### 00:33:15

   
**Marcelo Rodrigues (Marcelinho):** Então eles estavam falando o Q1. Ah, entendi. Q1 é o fix. É, então enfim. É exato. Tem tem muita coisa eh para ser encaixada aí.  
**Eduardo Maçan:** Ja.  
**Marcelo Rodrigues (Marcelinho):** Tem tomar  
**Eduardo Maçan:** Eh,  
**Marcelo Rodrigues (Marcelinho):** cuidado.  
**Eduardo Maçan:** uma coisa que eu não comentei com você dentro da daquela introdução ali, é que contract vai estar na mesma tribo que a gente,  
**Marcelo Rodrigues (Marcelinho):** Ah, show.  
**Eduardo Maçan:** então a gente vai tá vai ter uma proximidade para sincronizar os nossas nossas agendas, não é?  
**Marcelo Rodrigues (Marcelinho):** Se eu facilitar bastante aí.  
**Eduardo Maçan:** Não, não resolve,  
**Marcelo Rodrigues (Marcelinho):** Sim,  
**Eduardo Maçan:** facilita.  
**Marcelo Rodrigues (Marcelinho):** com  
**Eduardo Maçan:** Mas a gente tem um problema aí,  
**Marcelo Rodrigues (Marcelinho):** certeza.  
**Eduardo Maçan:** Igor. Eh, não tinha visto que você tinha tinha entrado já. A gente tá aqui debatendo aquela questão de como fazer. A gente tem uma, acho que a gente chegou uma proposta macro aqui. Aurélio, quiser compartilhar ali o desenhinho de novo, só para explicar rápido pro pro Igor.  
   
 

### 00:34:04

   
**Aurelio Saraiva:** Aha. Sì.  
**Eduardo Maçan:** E a gente tava agora aqui no no momento em que a gente tava realizando a complexidade das coisas para para ver ali qual que seria a complexidade pra gente construir. Mas dá um dá uma revisada aí. Diga, IG.  
**Igor Oliveira:** aquelas perguntas ali que a gente tinha deixado na mesa também abordamos aqui, né?  
**Eduardo Maçan:** Então, eu eu não sei se eu você tem a a listinha aí,  
**Igor Oliveira:** Eu  
**Eduardo Maçan:** só pra gente repassar que eu procurei no documento lá, eu não me vi marcado, só vi ele compartilhado lá. Eu tinha impressão que você tinha me marcado em algumas coisas, mas não achei.  
**Igor Oliveira:** acho que não, acho que eu botei seu nome, só escrevant o aqui no slide cinco, ó, tem duas dúvidas com o teu nominho. Três. Se a gente for para um, se a gente for para um esforço randômico de separação randômica, eh, qual que é o esforço a mais de desenvolvimento em relação às interfaces novas que deveríamos construir? Porque o randômico não é o perfil mais limpo, então ele teria, por exemplo, vistoria, eh tem aqueles outros negócios que o perfil ouro não tem. Eh, então o que que a mais, quanto custa esse a mais para desenvolver?  
   
 

### 00:35:20

   
**Igor Oliveira:** E do outro lado, se a gente for pro recorte, que era o primeiro ideia, inclusive, eh, o motor vai conseguir manter uma performance boa com aumento de consultas no topo de funil. E a outra pergunta era se sim ou ou se não, eh, qual o esforço desenvolvimento para antecipação das consultas que a gente entendeu que seria necessário antecipá-las, algumas consultas para que o perfil ouro, se fosse o caso, tivesse como ser identificado no topo de funil. Então, e aí outra coisa era o curso da consulta que a Tati vai atrás. Não sei se eu consegui explicar, mas eram essas três  
**Aurelio Saraiva:** Tá? Eh,  
**Igor Oliveira:** dúvidazinhas.  
**Aurelio Saraiva:** eu fiz uma proposta aqui, eh, combinando duas duas das propostas aí, tá, Igor? Tá. Ah, você consegue ver o desenho aí, tá vendo, né? Tá. Eh, bom, assim, a gente tem o leadform, tá? Que a gente não deve modificar inicialmente, tá? Deve ser o mesmo tanto paraa esteira antiga quanto pra nova, tá? Então, uma vez que eu preenchi o LDF no eh, atual, tá? Eh, eu caio numa estrutura testa B, tá?  
   
 

### 00:36:22

   
**Aurelio Saraiva:** Essa estrutura testa B, ela pode trabalhar com cenário randômico que você comentou aí, tá? Ou seja, eu vou pegar 1% do tráfego aqui, tá? Eh, e vou jogar para esteira nova e 99 para esteira antiga, tá? Esse é o primeiro caso. Eh, não precisa ser exatamente randômico aqui, tá? A gente pode aplicar alguns critérios básicos aqui do dados que a gente já utilizou e a gente já coletou. Por exemplo, se a pessoa já falou lá que ela é proprietário do veículo,  
**Eduardo Maçan:** M.  
**Aurelio Saraiva:** né? Eu sei que eu já posso mandar para cá. Se ela falou que ela não é proprietária, eu já posso mandar para lá, né? Eu posso já fazer uma um teste AB um pouco mais inteligente aqui, tá? Mas beleza.  
**Eduardo Maçan:** Eu  
**Aurelio Saraiva:** Supondo que eu caí aqui no 1%.  
**Igor Oliveira:** Travei para caramba.  
**Aurelio Saraiva:** Oi.  
**Eduardo Maçan:** acho que ele disse que tava travando para caramba.  
**Aurelio Saraiva:** Eh,  
**Ronaldo Dias:** E ele  
**Aurelio Saraiva:** eu acho que ele tá travando,  
   
 

### 00:37:07

   
**Ronaldo Dias:** travou.  
**Eduardo Maçan:** Eu só escutei o para caramba.  
**Aurelio Saraiva:** ó. Pelo menos não sou eu. Vocês estão me escutando bem, né?  
**Eduardo Maçan:** Perfeito. Enquanto ele volta,  
**Ronaldo Dias:** Sei.  
**Eduardo Maçan:** eu vou cair rapidinho  
**Igor Oliveira:** Fiquei uns 5  
**Ronaldo Dias:** É, o Igor tava dando um sinal de vida.  
**Aurelio Saraiva:** Sei, me parece que ele tá falando e não percebeu que tá lento.  
**Ronaldo Dias:** É,  
**Igor Oliveira:** segundos travado. Eu fiquei 5 segundos travados aqui.  
**Marcelo Rodrigues (Marcelinho):** Agora  
**Ronaldo Dias:** acho que você voltou, Igor, só que sem vídeo.  
**Aurelio Saraiva:** Acho que só morreu. Deixa eu colocar aqui. Vou botar a PQ aqui que não, senão vai ficar claro. Eu tenho uma PQ com a gente roda também aqui. Calma que pra gente tá mais fácil de entender esse cenário. Igor, você voltou ou não?  
**Renan Santos:** Tá, parece que tá congelado aqui.  
**Marcelo Rodrigues (Marcelinho):** Vou pegar uma água, então.  
**Ronaldo Dias:** Boa. Mas do dos pontos que o que o Igor tinha comentado ali, né, de Ah, tá voltando.  
   
 

### 00:38:52

   
**Ronaldo Dias:** Voltou.  
**Igor Oliveira:** Passou um, eu parei, tipo, ficava ouvindo vocês falando ao longe assim, travou tudo. Enfim,  
**Ronaldo Dias:** Ah.  
**Igor Oliveira:** eu parei no teste  
**Aurelio Saraiva:** Tá bom.  
**Igor Oliveira:** AB.  
**Aurelio Saraiva:** Deixa eu, eu até fiz uma pequena mudança aqui só para ficar um pouco mais claro aqui, tá? Lead form, tá? É igual, tá? Eh, para produto A, produto B, a gente roda PQ também, tá? A PQ a gente continua rodando tanto paraa esteira antiga quanto pra nova, que é exatamente igual. Uma vez que passou na PQ, a gente deve rodar uma análise de teste AB, tá? para distribuir os leads para esteira antiga, esteira nova. Aqui o que eu comentei antes, né? Eh, a gente não precisa ser exatamente randômico, tá? A gente pode aplicar algumas regras aqui assim mais básicas, né? E aí sim eh aplicar um um processo randômico. Por exemplo, se a pessoa já respondeu aqui que ela é proprietária do veículo, né? Beleza, eu vou mandar ela por 1%.  
   
 

### 00:39:50

   
**Aurelio Saraiva:** Se ela falou que não é a proprietária do veículo, pô, por que que eu vou mandar ela por 1% se eu sei que ela não vai não vai cair? Eu vou mandar ela para paranti antiga já, tá? Então eu consigo fazer essa distinção aqui. Uma vez que eu caí nesse 1% aqui, tá? A gente pode ter uma segunda política, tá? Específica aqui, reduzida, tá? para analisar coisas se é perfil ouro. Por exemplo, pessoa falou que ela é proprietária do veículo. Eu posso rodar aqui uma política que verifique realmente se ela é proprietária do veículo, tá? Eh, ou seja, eu vou executar somente essa política. Se ela for proprietária do veículo, né, eu vou mandar ela para esteira nova. Se ela for, se ela não for proprietário do veículo, como ela diz que é, eu já mando ela de volta pra esteira antiga e já bifoca novamente. Eu não perco esse cliente, ela nem percebe que ficou nessa transição aqui, tá? Então assim, eu acho que esse modelo aqui ele é eh é um híbrido do que você tinha comentado, ou seja, eu tenho randômico aqui no processo, tá?  
   
 

### 00:40:49

   
**Aurelio Saraiva:** E uma vez que eu faço a bifocação para esteira nova, eu rodo uma segunda política, né, reduzida, né, com custo muito mais reduzido, otimizado, né, para esteira nova, antes de eu tomar a decisão se eu vou paraa esteira nova ou antiga, tá? Eh, não significa que a gente vai ser saber 100% se a pessoa é um cliente ouro. Significa eu vou rodar aquilo que é viável, né, em termos de custo, em termos de tempo, para aumentar a probabilidade de que o cliente que caiu aqui seja um cliente ouro, tá?  
**Igor Oliveira:** Aí se ele não for e ele precisar tratar de refluxo, ele não pode ir pro outro lado.  
**Aurelio Saraiva:** Então, se eu identificar nesse começo aqui que ele não é um cliente ouro,  
**Igor Oliveira:** Depois não,  
**Aurelio Saraiva:** eu já tô mandando ele presteira antiga e ele não tá tudo bem, segue o fluxo igual.  
**Igor Oliveira:** mas se depois se for depois não.  
**Aurelio Saraiva:** Aí depois, por exemplo, aqui eu tenho um exemplo que eu citei, tá? Eh, chegou lá na etapa de crédito, né? Ele foi rejeitado na etapa de crédito porque ele tem IQ, né? Ele tem uma dívida no veículo.  
   
 

### 00:41:46

   
**Aurelio Saraiva:** Eu não consigo pegar agora esse cliente e mover para est  
**Igor Oliveira:** Então é isso que é, na verdade isso não é híbrido,  
**Aurelio Saraiva:** antiga.  
**Igor Oliveira:** porque era essa a proposição da turma. Eu nem acredito tanto, tá? Mas era essa, a quando eles falavam de randômico era passar qualquer um, mas que ele pudesse transbordar para outro esteira. Então,  
**Aurelio Saraiva:** Isso não.  
**Eduardo Maçan:** Да.  
**Aurelio Saraiva:** Em em nenhum momento dá para transbordar a esteira se já passou,  
**Igor Oliveira:** M.  
**Aurelio Saraiva:** tá? Eh, a esteira de alto ali, é, cara, ela é muito complexa pra gente transbordar um cliente de uma esteira para outra, né? Por, né? Eh, eu posso até mandar esse cliente de volta paraa esteira antiga, mas ele vai ter que voltar pro começo, tá? Ele vai ter que voltar pro começo, ele vai ter que, provavelmente, às vezes, preencher o mesmo documento novamente, ele vai ter que rodar a a política de de crédito e outras coisas novamente, né? Ele vai ter que rodar tudo novamente, tá? Eu posso chegar aqui na etapa. Chegou lá na ETAPA para assinar o contrato, descobrir que tem dívida, passou a esteira inteira.  
   
 

### 00:42:41

   
**Aurelio Saraiva:** Vou mandar pra esteira, para esteira antiga. Ele vai ter que voltar pro começo. Por quê? Porque tem tanta coisa dentro da estrutura lá de para para manter sincronizado que assim é é inviável a  
**Igor Oliveira:** No.  
**Aurelio Saraiva:** gente sincronizar, tá? Assim, se o se a turma se a turma disser eh não tá tudo bem, a gente aceita que o cliente volte para ela pro começo da esteira, até aí tá tá tudo bem, tá? a gente isso segue  
**Igor Oliveira:** é que eu que eu acho que era uma das hipóteses que poderia,  
**Aurelio Saraiva:** tranquilamente.  
**Igor Oliveira:** eu não gosto, tá, professor, na minha opinião aqui já, eu não gosto, mas era uma das hipóteses que estavam na mesa assim, tipo, beleza,  
**Aurelio Saraiva:** Uhum.  
**Igor Oliveira:** se a gente achar que deve ser randômico,  
**Eduardo Maçan:** Ja.  
**Igor Oliveira:** o cara volta, eu passo ele manualmente ou eu faço qualquer coisa aqui no no le e e tá tá claro. Eh,  
**Aurelio Saraiva:** Não, beleza. Aí é se se todo mundo concordar, beleza. Eh, volta pro começo, né? Então,  
**Igor Oliveira:** mais  
   
 

### 00:43:28

   
**Aurelio Saraiva:** aí aí volta pro começo e aí tá tudo bem.  
**Eduardo Maçan:** É porque senão a gente acaba tendo que  
**Aurelio Saraiva:** Tá.  
**Eduardo Maçan:** replicar no na nova esteira as regras, tudo que existe da esteira antiga. A gente quer revisar isso.  
**Igor Oliveira:** é loucura. Mas só pra gente ajudar na discussão,  
**Eduardo Maçan:** Угуm.  
**Igor Oliveira:** eu quero tendenciar pro recorte igual tá aqui na no caixinha verde, tá? Eu gosto mais dessa versão, acho que entrega uma experiência melhor. É melhor em todos os sentidos, mas acho que a discussão é válida. Então, paraa discussão, acho que a primeira pergunta que talvez a gente tenha clareza, Julio  
**Aurelio Saraiva:** Mas ô ô ô Igor, só um minutinho, tá? Mas independente se ele se a gente manda para esteira o começo ou não, tá? Para mim a gente pode seguir com ainda com essa aqui, tá? Para mim é é um híbrido, tá? A gente poderia seguir, né? Eh, de qualquer jeito, essa esse filtro que a gente faz aqui inicial,  
**Eduardo Maçan:** Ja.  
**Aurelio Saraiva:** né, do testa B com alguns dados, mais uma política, tá?  
   
 

### 00:44:18

   
**Aurelio Saraiva:** Independente se eu vou mandar pro começo da esteira ou se eu não vou mandar, tá? Para mim faz sentido a gente seguir com essa com essa abordagem aqui, tá?  
**Igor Oliveira:** Não. Sim, sim,  
**Aurelio Saraiva:** F  
**Igor Oliveira:** sim, sim. A mecânica, sim. Tá, acho que é mais a discussão se vai se vai ser o transbordo, se vai ter experiência ruim ou não. E aí,  
**Aurelio Saraiva:** iso.  
**Igor Oliveira:** para isso, eh, a primeira pergunta que eu acho que olhando pro, se a gente escolhesse trabalhar com recorte dessa política azulzinha aqui, eh, o, com essa política a mais, o motor ainda entrega uma boa performance com a revisão que a gente vai fazer ou a inserção dessa nova política pode comprometer muito eh a experiência ali naquele pedaço do funil? Acho que essa é a primeira dúvida. para discutir essa versão.  
**Eduardo Maçan:** O meu chute seria o seguinte. Se a gente fizer essa pré-filtragem de X% ali, a probabilidade é que a gente não aumente tanto o tráfego se for essa a preocupação. Agora, se a gente colocar ele na cabeça e e jogar todas as leads de autoecit para pro  
**Igor Oliveira:** Eu  
**Eduardo Maçan:** motor avaliar, aí pode temos uma chance de piorar mesmo para todo mundo.  
   
 

### 00:45:36

   
**Aurelio Saraiva:** É, é que o tempo, é que o tempo aí,  
**Igor Oliveira:** não sei Sì.  
**Aurelio Saraiva:** ô Igor, vai eh a a experiência que você tá comentando que possa piorar, tá? Eh, isso depende do time de motores, né, da decisão de regra, sabe? O que que vai ter aqui dentro, sabe? Eu posso verificar aqui dentro eh, por exemplo, se a pessoa tem dívidas, mas aí para eu considerar tem dívida, eu vou rodar uma política, uma um fornecedor que me retorna isso em dois minutos, sabe?  
**Igor Oliveira:** Então é isso que a gente quer  
**Aurelio Saraiva:** Ou eu posso, então, só que aí eu tenho várias regras,  
**Igor Oliveira:** saber.  
**Aurelio Saraiva:** sabe? Então, eh, rodar dívida, eu tenho rodar se a pessoa é proprietária do veículo ou não e outras coisas assim. ou eu posso pegar o que roda rápido, né, e saber que eu vou ter alguma coisa que eu passo, por exemplo, né, eh, descobrir se a pessoa é propriedário, propriedária do veículo ou não, né, de fato, leva, sei lá, 15 segundos para rodar, descobrir se tem dívida, leva 1 minuto. Put, talvez eu talvez eu coloque aqui só o que é ser proprietário, porque é o que me entrega uma resposta rápida.  
   
 

### 00:46:38

   
**Aurelio Saraiva:** o IQ, né? Se eu vou descobrir que se ela tem dívida, eu não vale a pena eu rodar aqui dentro. Vou descobrir aqui no caminho. Aí se eu descobrir aqui no caminho, né,  
**Igor Oliveira:** Mas então,  
**Aurelio Saraiva:** durante a esteira, eu vou mandar ela de volta para pra esteira antiga.  
**Igor Oliveira:** mas é isso que a gente quer saber. Se a  
**Aurelio Saraiva:** Isso. Só que aí eu tive motores, é o time de notores que vai ter que decidir isso. A gente não não tem essa informação.  
**Igor Oliveira:** gente  
**Marcelo Rodrigues (Marcelinho):** É, existe a possibilidade, de repente a gente mexer na experiência, Igor, tipo, o quanto o que mais dropa cliente, a demora nesse processo ou perguntar um pouquinho mais de coisa? Porque talvez perguntar um pouco mais pro cliente, pega esse 1%, pergunta algumas coisas a mais, eu evito de rodar um motor, por  
**Igor Oliveira:** não é que eu entendo, mas perguntar não garante.  
**Marcelo Rodrigues (Marcelinho):** exemplo.  
**Igor Oliveira:** O não refluxo,  
**Ronaldo Dias:** Ele minimiza,  
**Igor Oliveira:** esse é o problema.  
**Ronaldo Dias:** mas não garante.  
**Igor Oliveira:** Eh,  
**Marcelo Rodrigues (Marcelinho):** Isso é sim.  
   
 

### 00:47:26

   
**Marcelo Rodrigues (Marcelinho):** Não, não garante. Mas aí é aquela questão, né?  
**Igor Oliveira:** e é,  
**Marcelo Rodrigues (Marcelinho):** Se ele responder certo, ele consegue avançar lá, né?  
**Igor Oliveira:** mas eu acho que a preocupação aqui é o é o se a se há possibilidade do não transbordo. Essa que é a a premissa. Se há a possibilidade da gente seguir pelo recorte, sabendo que eu vou ter exatamente as pessoas que conseguem passar esteira ponta a ponta sem refluxo, eu tô entendendo que pode ser que seja inviável  
**Aurelio Saraiva:** Não, eu acho que esse esse cenário para mim é inviável,  
**Igor Oliveira:** isso.  
**Aurelio Saraiva:** tá? Porque aí essa política aqui ela vai se tornar lenta, tá? É lenta pro cara, tá?  
**Igor Oliveira:** É, então esse que é o ponto. Esse aqui é o ponto  
**Aurelio Saraiva:** Esse que é o ponto. Ou seja, para mim, essa política aqui,  
**Igor Oliveira:** que  
**Aurelio Saraiva:** ela tem que analisar, é, ela tem que aumentar a probabilidade, né, desse cliente passar nessa esteira. Ele não garante que o cliente é é ouro para entrar nessa esteira.  
**Igor Oliveira:** então.  
**Aurelio Saraiva:** Ele garante que, ó,  
   
 

### 00:48:17

   
**Igor Oliveira:** Então,  
**Aurelio Saraiva:** a existe uma probabilidade muito maior desse cliente ser um cliente ouro e não que ele é um cliente ouro.  
**Igor Oliveira:** eu acho que nesse caminho tá meio decidido assim a jornada. É meio que o randômico, entre aspas, tá? É o não recorte preciso, vou dizer, é um recorte mínimo. Se é que a gente vai achar que tem alguma política que faz sentido colocar em cima. Pode ser que a gente simplesmente fala: "p\*\*\*, todas são lerdas, todas são caras.  
**Aurelio Saraiva:** É, pode ser aqui  
**Igor Oliveira:** Eu não vou pôr nenhuma aqui. f\*\*\*-se. O cara que cair,  
**Aurelio Saraiva:** sim.  
**Igor Oliveira:** ele vai voltar, vai se virar. Deus vai olhar para ele, vai falar para ele preench de novo.  
**Ronaldo Dias:** ou a gente se baseia no que o usuário forneceu lá,  
**Igor Oliveira:** Eh,  
**Ronaldo Dias:** né? Se ele falou que, se ele declarou que o carro tem dívida, a gente deduz esse ponto que ele tem ou não tem,  
**Aurelio Saraiva:** É,  
**Ronaldo Dias:** que é baseado nisso.  
**Aurelio Saraiva:** então aí a gente usa aqui, a gente usa aqui no teste AB,  
**Igor Oliveira:** é um jeito,  
**Aurelio Saraiva:** né?  
**Eduardo Maçan:** Ja.  
**Aurelio Saraiva:** Mas o teste AB já usa essa informação para filtrar,  
   
 

### 00:49:05

   
**Igor Oliveira:** tá? Eu acho que a gente  
**Aurelio Saraiva:** né?  
**Marcelo Rodrigues (Marcelinho):** Né, é que o ponto é que hoje não tem eh o o grande ponto aqui é que hoje a gente não pergunta muito para evitar  
**Igor Oliveira:** pode  
**Marcelo Rodrigues (Marcelinho):** fricção. Eu acho que seria colocar um passinho depois do teste AB. Beleza, selecionei esse cara para esse eu pergunto també para não alerar todo mundo, porque senão vou perguntar todo mundo, fazer um drop  
**Igor Oliveira:** tudo.  
**Marcelo Rodrigues (Marcelinho):** grande.  
**Igor Oliveira:** Ô Marcelinho, o óe dono, a gente pergunta, não pergunta se tá  
**Aurelio Saraiva:** Se ele é dono  
**Marcelo Rodrigues (Marcelinho):** Ah, não. Sim, dono sim,  
**Aurelio Saraiva:** sim.  
**Marcelo Rodrigues (Marcelinho):** mas a gente não pergunta de dívida.  
**Igor Oliveira:** quitado. Mas ele pergunta se tá quitado.  
**Marcelo Rodrigues (Marcelinho):** Só se tá quitado lá, mas não pergunta se tem multa.  
**Igor Oliveira:** Ah, se tem multa não. Você tem razão. Tem muita  
**Aurelio Saraiva:** É,  
**Marcelo Rodrigues (Marcelinho):** É,  
**Aurelio Saraiva:** as pessoas às vezes nem sabem se tem  
**Marcelo Rodrigues (Marcelinho):** não tem algumas perguntas, mas é,  
   
 

### 00:49:44

   
**Igor Oliveira:** eh  
**Marcelo Rodrigues (Marcelinho):** às vezes ele nem sabe. É verdade.  
**Aurelio Saraiva:** muta.  
**Marcelo Rodrigues (Marcelinho):** É,  
**Renan Santos:** a gente vai acabar caindo na mesma dinâmica do tipo,  
**Igor Oliveira:** o  
**Marcelo Rodrigues (Marcelinho):** é.  
**Renan Santos:** o cara pode mentir ou não e boa parte mente ali ou não não mentir, tipo forçado, né? Mas sei lá, não tem informação, por exemplo, não vai dar uma informação correta. M.  
**Igor Oliveira:** seguro que a mã  
**Aurelio Saraiva:** É, é porque tem dívida, é muito subjetivo,  
**Marcelo Rodrigues (Marcelinho):** Então,  
**Aurelio Saraiva:** sabe? Eu posso ter dívida porque eu atrasei o financiamento do carro. Você lá, Bi. Eu posso ter dívida porque eu não eu não paguei alguma coisa específica lá que não tem nada a ver com a documentação do  
**Marcelo Rodrigues (Marcelinho):** é  
**Aurelio Saraiva:** carro às vezes, sabe? É, é subjetivo a compreensão.  
**Marcelo Rodrigues (Marcelinho):** difícil. É,  
**Igor Oliveira:** Mas o,  
**Marcelo Rodrigues (Marcelinho):** é isso.  
**Igor Oliveira:** olha, eu acho que na verdade você já matou a discussão quando você falou, cara, colocar a política do recorte exato ali em cima é inviável por performance, quem e de e também possivelmente por custo.  
   
 

### 00:50:29

   
**Igor Oliveira:** Por custo é uma avaliação mais de negócio, né? que eles podem querer eh pagar mais caro porque sei lá por quê, mas a performance ela é mandatória aqui, se se vai prejudicar muito a performance e a gente tá trabalhando para reduzir o tempo de latência ali  
**Ronaldo Dias:** M.  
**Igor Oliveira:** da da espera do do motor, então acho que necessariamente a gente vai ter que discutir uma estratégia muito parecida com essa de transbordo aqui, onde o cara vai voltar paraa esteira, tentando mitigar o máximo as possibilidades de de cliente com refluxo que vai para cisto. Eu acho que o desenho tá aqui. Eh,  
**Aurelio Saraiva:** Uhum.  
**Igor Oliveira:** o ponto central é a  
**Aurelio Saraiva:** É, é, mas esse esse é um ponto aqui,  
**Igor Oliveira:** performance.  
**Eduardo Maçan:** Ja.  
**Aurelio Saraiva:** ó. Ô, Igor,  
**Ronaldo Dias:** No.  
**Aurelio Saraiva:** eh, acho que assim, eu acho que só para bater um martelo aqui, né? Eh, o time, só o time de política vai saber responder isso aqui, tá? Eles têm que, beleza, o, quais são as informações que eu preciso consultar para ser cliente ouro, né? Eles têm que listar isso aí e eles vão ter que dizer: "Olha só, eh, esse aqui vai levar 15 segundos, ele vai levar um minuto pra gente saber quanto tempo essa política rodaria, tá? E não só isso,  
   
 

### 00:51:34

   
**Aurelio Saraiva:** né? Para eles conseguir estimar quanto custaria essa política".  
**Igor Oliveira:** política  
**Aurelio Saraiva:** Então, assim, o time de motores precisa precisa estimar isso aqui, tá? A gente não,  
**Igor Oliveira:** os itens,  
**Aurelio Saraiva:** a gente não tem essa informação pra gente  
**Igor Oliveira:** os itens a gente até tem porque a gente tá trabalhando agora com a política eh do perfil,  
**Aurelio Saraiva:** calcular.  
**Igor Oliveira:** então acho que ali no é você, Marcelinho, ou é o Malvar que tá ali com o Gu Malvar?  
**Marcelo Rodrigues (Marcelinho):** O Mal.  
**Igor Oliveira:** Eh, a gente tá com isso ali na ponta da língua,  
**Ronaldo Dias:** Ja.  
**Igor Oliveira:** porque eles estão implementando exatamente isso. A, o custo não, né? O custo aí sim eu acho, a gente tem que envolver a turma.  
**Aurelio Saraiva:** Mhm.  
**Igor Oliveira:** Eh,  
**Marcelo Rodrigues (Marcelinho):** É que o perfil ouro, a gente precisa revisar isso, que que a gente chama de perfil ouro, tá? Porque, por exemplo, são 50 e poucos itens,  
**Igor Oliveira:** mas  
**Marcelo Rodrigues (Marcelinho):** 57 itens, cara, não faz sentido tudo. A gente tá chamando múltiplas coisas de perfil ouro, mas na verdade a são perfis diferentes para cada coisa.  
   
 

### 00:52:20

   
**Marcelo Rodrigues (Marcelinho):** Bpc é um. Esse aqui talvez seja outro. A gente precisa olhar caso a caso, talvez até a gente mudar essa nomenclatura.  
**Igor Oliveira:** é,  
**Aurelio Saraiva:** É,  
**Igor Oliveira:** acho que eu tava em outra reunião agora do cartão de crédito, n que tava falando de perfil ouro. Calma,  
**Marcelo Rodrigues (Marcelinho):** Exato. Justamente de cartão que a gente tava falando, vale fazer 54 análises pro cartão também?  
**Igor Oliveira:** gente.  
**Marcelo Rodrigues (Marcelinho):** Será que não é um outro perfilado?  
**Aurelio Saraiva:** então é, aí eu tornei esse negócio lento.  
**Marcelo Rodrigues (Marcelinho):** M.  
**Aurelio Saraiva:** Eu tornei esse negócio lento para um monte de análise que não tem não tem sentido porque a gente tá considerando com pecho ouro,  
**Igor Oliveira:** Agora,  
**Aurelio Saraiva:** sabe?  
**Igor Oliveira:** um ponto que é importante falar aqui, que é uma coisa pra gente quebrar a cabeça. a gente quer que essa esteira na completude dela, quando a gente acabar ela todas as jornadas, tudo que a gente precisa, que ela seja eh auto serviço para todos os perfis e que não tenham refluxos. Para isso necessariamente a gente vai ter que antecipar consultas para saber dos refluxos antes. Então, numa visão de futuro, as consultas deverão estar concentradas no topo de funil se a gente quiser esse caminho.  
   
 

### 00:53:25

   
**Igor Oliveira:** Senão a gente não sabe que que tem refluxo, a gente não sabe que tem a jornada do refluxo, fica uma coisa eh, né, o ovo é galinha. Então é um problema nosso essa política lenta e porque ela vai ter que existir de certa maneira aqui em cima. Como que a gente vai aplicar? Qual é ass, quais são as consultas? Qual é a mecânica de de interação com F risk lá com com Decis Joini? Não sei, mas que quando a gente quiser ter os refluxos automatizados e previstos, necessariamente vai ter que ter uma consulta anterior aqui.  
**Ronaldo Dias:** Mas ela não precisa ser blocante na experiência da forma como ela tá agora também,  
**Igor Oliveira:** Sim.  
**Ronaldo Dias:** né, Igor?  
**Igor Oliveira:** Exato.  
**Ronaldo Dias:** Tipo,  
**Aurelio Saraiva:** É,  
**Ronaldo Dias:** agora ela tá travando jornada.  
**Igor Oliveira:** Exato.  
**Aurelio Saraiva:** e eu posso eu posso executar ela ao longo da esteira também. Eu posso executar ela ao longo da esteira em fases eh eh anteriores,  
**Igor Oliveira:** É.  
**Ronaldo Dias:** É.  
**Aurelio Saraiva:** né? Eu não preciso executar exatamente aqui, sabe?  
**Igor Oliveira:** Eh, então  
**Aurelio Saraiva:** Eu posso executar aqui em pontos específicos que me permite com que eu não tenho refluxo.  
**Igor Oliveira:** essa é isso. Então, essa capacidade de pulverização dos consultas é importante estar prevista no no produto do zero, mesmo que a gente não use totalmente agora no primeira versão, que é uma coisa que a gente não consegue hoje,  
   
 

### 00:54:33

   
**Marcelo Rodrigues (Marcelinho):** É,  
**Igor Oliveira:** né?  
**Marcelo Rodrigues (Marcelinho):** mas o o ponto da acho que é bem interessante que ele falou aqui um pouco antes, que é assim, Eh, quando a gente tombar tudo, a ideia a gente ter isso tudo tombado, né? Então não tem esse necessidade realmente de política. Isso é só um suporte mesmo pra gente fazer essa transição, né? Mas a gente não precisa realmente dessa política a longo prazo ali na frente, porque a gente vai atender todo mundo depois, né? Então, realmente é só transitório.  
**Igor Oliveira:** É isso. Bom, eu acho que a gente pode levar esse desenho com a análise do ou essa apontamento do da política necessariamente sendo sendo mais custosa aqui, não só de dinheiro, mas de tempo. E a gente discute mais as estratégias de transbordo, que que dá para fazer na estratégia de transbordo. p\*\*\*, mas tem que ser mesmo pro litform, dá para mandar pro consultor fazer o cadastro do cara e ele entrar na esteira,  
**Aurelio Saraiva:** É, o que a gente eh a gente até discutiu alguma,  
**Igor Oliveira:** sei lá.  
**Aurelio Saraiva:** algumas opções aí, eh, com mínima flexão, tá? Eh, não com fórum aqui, tá?  
   
 

### 00:55:35

   
**Aurelio Saraiva:** Mas eu discuti com Edu isso, tá? Eh, porque é o seguinte, né? Quando a gente a ideia é passou a PQ, né? A gente cria aqui e a gente deixaria o lead aqui na na esteira antiga, ele congelado, né? A gente fica bloqueado lá dentro da esteira, tá? Então assim, ele vai criar tudo, cria na esteira anterior igual, né, tudo que acontece, só que ele fica bloqueado, não aparece pro consultor, não aparece priorização, não aparece nada, sabe? E aí eu sigo na esteira nova e se eu precisar fazer a o transpordo paraa antiga, né, eu vou aqui, eu reativo esse lead aqui, aí ele volta para ser pro costur, prioriza e segue o fluxo normalmente, tá? Só que é o começo do do começo do fluxo, né? Ele vai começar da onde eu congelei, né? Esse que é o ponto. Eu não consigo simplesmente chegar o cara e jogar para cá direto da da esteira e reaproveitar a coisa da esteira antiga,  
**Igor Oliveira:** Provavelmente aprovação,  
**Aurelio Saraiva:** né?  
**Igor Oliveira:** provavelmente ele volta na aprovação de crédito.  
   
 

### 00:56:26

   
**Igor Oliveira:** É isso que você tá falando.  
**Aurelio Saraiva:** Isso. Ele vai botando na aprovação de crédito por aí,  
**Igor Oliveira:** Ele mandou o documento,  
**Aurelio Saraiva:** tá?  
**Igor Oliveira:** perdeu.  
**Aurelio Saraiva:** Eh, eu posso desenhar o fluxo mais ou menos aqui,  
**Igor Oliveira:** ПS.  
**Aurelio Saraiva:** como é que com essa proposta aqui, né? Eh, pra gente discutir em com outros fóruns aí, né? E eu levo esse ponto também do congelamento do lead lá na esteira antiga para exemplificar onde que que entra, tá? assim, atrito, atrito vai ter, tá?  
**Igor Oliveira:** Ja.  
**Aurelio Saraiva:** Atrito vai ter, porque são duas experiências de frontend diferente. Eh,  
**Eduardo Maçan:** M.  
**Aurelio Saraiva:** eu vou ter que rodar às vezes as mesma análise que eu já rodei na esteira antiga na outra, né? Vou ter que pedir mesmo documento. E assim, se deixando claro essa essas coisas aqui que vai acontecer, tudo bem? Tá todo mundo concordando, a gente faz isso.  
**Igor Oliveira:** É, e eu acho que assim, e aí a essa política é o que você falou lá no começo, essa política aí que a gente coloca é para tentar aumentar a chance do cara completar o outro  
   
 

### 00:57:04

   
**Aurelio Saraiva:** Угуm.  
**Igor Oliveira:** serviço na na esteira nova. Então a gente pode usar o dado do litform se for o caso, porque se for transbord, se ele mentiu, ele transborda, ele se ferrou, ou se ele deu informação errada e tá tudo bem. Tem 1%.  
**Eduardo Maçan:** Ja.  
**Igor Oliveira:** Oa, o legal é a gente colocar o mais, o máximo desse 1% de gente que conseguiria acabar. Eh, e aí beleza, aí o que não der vai transbordar. E mas aí agora vamos focar na estratégia de transbordo, então o que que dá para fazer, que que não dá. E a política a gente define, a gente define juntos. Tá, p\*\*\*, vamos já pegar o cara que não tem Q, o cara que é flex residência, o cara que é não sei que, não sei o que, não sei quê, porque esse cara ele vai passar mais liso aqui na na esteira nova e não vou precisar transbordar ele. Agora isso faz com que a gente tenha que construir necessariamente a esteira com todos os documentos necessários. É porque eu não vou, eu vou ter gente ali que não vai ser flex residência, não vai ser eh, como é que chama outro lá? Flex renda, né? renditas, eh, não vai ser renditas e tudo mais, então tem que ter onde subir o documento.  
   
 

### 00:58:19

   
**Igor Oliveira:** Ou seja, a gente tem que ver esse gap de esforço aqui, se não vai prejudicar nosso prazo. Esse esse pouquinho é mais que a gente vai ter que fazer, mas acho que não é tanta coisa.  
**Ronaldo Dias:** Interveniente quitante.  
**Renan Santos:** Eu sempre esqueço o Ica, né?  
**Ronaldo Dias:** é interveniente quitante.  
**Aurelio Saraiva:** Ah, eu tava moder Eh,  
**Igor Oliveira:** é o famoso  
**Eduardo Maçan:** Vale  
**Marcelo Rodrigues (Marcelinho):** Aí, Igor, só um outro ponto assim, só pra gente também ter no radar,  
**Eduardo Maçan:** Так.  
**Marcelo Rodrigues (Marcelinho):** é que a gente tem dependência com várias iniciativas rolando, né? Então, por exemplo, o que eu entendo aqui, a gente tem a premissa BSP Contracts. Então, BSP Contracts tem que estar funcionando pra gente conseguir plugar. Aí outro ponto que não é premissa, mas é um risco que aí a gente talvez tenha que fazer aumentar nosso escopo se não rolar, é aquela questão que a gente tava discutindo mais cedo aqui de como fica a top. A gente entende que tá na esteira nova. Se ele foi pago pela esteira nova, se fizer top, tem que ser na esteira nova.  
**Igor Oliveira:** Para mim tua pap tá  
   
 

### 00:59:20

   
**Ronaldo Dias:** Não,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Igor Oliveira:** fora.  
**Ronaldo Dias:** mas o top,  
**Marcelo Rodrigues (Marcelinho):** A princípio tá fora, mas como a gente  
**Ronaldo Dias:** o top que já é top na hora que chegar ali na no teste AB,  
**Marcelo Rodrigues (Marcelinho):** faz?  
**Ronaldo Dias:** a gente vai derivar pra antiga, mas daqui a pouco a gente vai ter o lead que fechou pela esteira  
**Igor Oliveira:** Isso aí é o problema do Aurélio na estruturação e  
**Ronaldo Dias:** nova.  
**Igor Oliveira:** reestruturação lá.  
**Aurelio Saraiva:** Isso aí é o componente, é o que eu comentei vocês, né? O outro componente que a gente tem que suportar ali, né, para suportar a o top ali,  
**Igor Oliveira:** Esse ponto é  
**Aurelio Saraiva:** né? O topup não vai,  
**Igor Oliveira:** importante,  
**Aurelio Saraiva:** a gente não vai desenvolver nada de top, o topup vai est encapsulado numa estrutura,  
**Igor Oliveira:** mas é importante você levar para lá, ô Laurelo,  
**Aurelio Saraiva:** né?  
**Igor Oliveira:** tipo, essa preocupação de que tem que ser compatível com a esteira nova de de  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Aurelio Saraiva:** É, mas eu acho que se a gente for fazer,  
**Igor Oliveira:** auto,  
**Aurelio Saraiva:** a gente vai fazer com essa premissa, tá?  
   
 

### 01:00:00

   
**Aurelio Saraiva:** já o Igor, porque assim, eh, o nova estrutura do top, ele não vai ficar compatível com a esteira antiga,  
**Igor Oliveira:** tá? Então,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Aurelio Saraiva:** porque ele vai é,  
**Igor Oliveira:** perfeito.  
**Aurelio Saraiva:** ele vai ele vai tá totalmente amarrado a a novas estruturas de componentes ali,  
**Igor Oliveira:** Então, perfeito. Agora, o outro ponto que eu queria já aproveitar, adiantar para vocês,  
**Aurelio Saraiva:** né?  
**Igor Oliveira:** o AR também vai saber, mas essa esteira também tem que ser compatível com cartão de crédito. Então, ganhamos um escopo adicional aqui,  
**Marcelo Rodrigues (Marcelinho):** Eh,  
**Igor Oliveira:** tá?  
**Marcelo Rodrigues (Marcelinho):** sim.  
**Aurelio Saraiva:** Isso. O único ponto, a gente até discutiu esse ponto, tá? em outro fórum ali, não sei, o Marcelinho também tava ali. Eh, assim, ah, sim, tá? Eh, vai ter que tá compatível,  
**Igor Oliveira:** Ja.  
**Aurelio Saraiva:** mas eh o cartão de crédito ele vai começar na esteira antiga, né? Não vai começar nessa esteira aqui, né? Em algum momento, né? A gente deve migrar para essa aqui, né?  
   
 

### 01:00:44

   
**Igor Oliveira:** Não,  
**Aurelio Saraiva:** Mas não nesse momento, tá? Para Mas tá no radar isso, tá?  
**Igor Oliveira:** perfeito.  
**Eduardo Maçan:** M.  
**Marcelo Rodrigues (Marcelinho):** É, de certa forma eles já estão caminhando junto, tá? Os dois trabalham sp acho que já tá meio caminhandado, mas realmente a experiência apartada,  
**Ronaldo Dias:** M.  
**Marcelo Rodrigues (Marcelinho):** né?  
**Igor Oliveira:** É, agora me preocupa bem o PSP Conx. Eh, tipo, era bom ele estar completo, né? ele não ser limitado ao perfil ouro. Mas vamos ver o que a gente consegue, porque se tiver que transbordar o cara lá no final vai ser mais complexo. Mas enfim, vamos  
**Marcelo Rodrigues (Marcelinho):** É, é que BSP aí,  
**Igor Oliveira:** ver.  
**Marcelo Rodrigues (Marcelinho):** aí aqui tá, né? É que é difícil porque esse assunto tá rolando até na esteira antiga, né? Hoje BSP, por exemplo,  
**Aurelio Saraiva:** Угуm.  
**Marcelo Rodrigues (Marcelinho):** a o próprio time de BSP ainda tá construindo, parece que até Q1, né, que você falou, né? É uma limitação que eles têm lá também. Aí eu não sei na esteira nova se a gente já para guia.  
   
 

### 01:01:37

   
**Ronaldo Dias:** por exemplo, e eles não estariam prontos para receber, por exemplo, topap assim, estaria talvez, sei lá, muito mais próximo para um para um caso de de qu de dívida do que, sei lá, um topup, que é um mundo completamente diferente, né?  
**Aurelio Saraiva:** É,  
**Marcelo Rodrigues (Marcelinho):** É hoje.  
**Aurelio Saraiva:** mas eles vão ter que tá,  
**Marcelo Rodrigues (Marcelinho):** hoje, né?  
**Aurelio Saraiva:** eles vão ter que estar por causa do do da frente de reestruturação, tá? Eh, eh, então assim, tem muita coisa amarrada aqui que meio que junta, tá?  
**Igor Oliveira:** Não  
**Aurelio Saraiva:** Por isso que é o que o Marcelinho comentou, né? Assim, reestruturação, né?  
**Igor Oliveira:** é,  
**Aurelio Saraiva:** Tá amarrado com essa com contract eh eh que tá amarrado com a nova esteira também. Aí tem cartão também envolvido. Tem que acasar os timings das coisas aqui, né?  
**Igor Oliveira:** nós estamos enrolado. Esse primeiro semestre aqui o negócio tá meio  
**Marcelo Rodrigues (Marcelinho):** É,  
**Igor Oliveira:** amarrado,  
**Marcelo Rodrigues (Marcelinho):** é isso.  
**Ronaldo Dias:** Так.  
**Igor Oliveira:** mas tá bom. Mas eu acho que beleza.  
   
 

### 01:02:30

   
**Igor Oliveira:** Vamos levar esses desenhos. ajuda a gente aí a desenhar esse transbord também, Aurélio. Acho que tá com a discussão meio pronta. Aí eu levo o custo ali só para chancelar a história, mas acho não tem muita discussão. É, a estratégia é essa. Só resta saber como vai ser o transbordo e qual que são, qual vou ser a qual vai ser essa mini política que a gente vai colocar para tentar mitigar a necessidade de transbordo.  
**Aurelio Saraiva:** Isso. E e aí que tá, sabe? E essa minha mini política que a gente vai colocar, tá? E até o teste AB, cara, isso é parametrização. A gente vai rodar, isso vai ver resultado e a gente vai otimizando, né? Então,  
**Eduardo Maçan:** Acho que tem,  
**Aurelio Saraiva:** né?  
**Eduardo Maçan:** não tem  
**Aurelio Saraiva:** Dá para estimar mais ou menos alguma coisa agora,  
**Eduardo Maçan:** eh mas assim  
**Aurelio Saraiva:** mas a gente só vai azeitar esse negócio quando tiver rodando, né?  
**Eduardo Maçan:** da eh você diz que é só parametrização, a gente não precisa nenhum componente novo de software para poder fazer essa  
**Ronaldo Dias:** de de início teria que criar teria que criar alguma coisa para  
   
 

### 01:03:25

   
**Aurelio Saraiva:** De  
**Ronaldo Dias:** poder teria que criar algum um teste AB,  
**Aurelio Saraiva:** quê?  
**Ronaldo Dias:** né? E aí mandar para, sei lá, para ferramentas, os parâmetros e tudo mais. Mas aí uma vez construído fica mais parametrização, né? E mesmo se for chamar alguma política aí, se tiver alguma mudança maior pode ser que seja fique do lado de motores e não necessariamente do nosso lado aqui, né? Aí também poderia carar como parametrização.  
**Eduardo Maçan:** Porque entendi que uma das coisas que a gente poderia fazer de repente era acrescentar algumas perguntas extras e e com base na resposta dessas perguntas transbordar ou não e tal. Aí seria um componente pequeno, novo que a gente colocaria no meio do caminho,  
**Aurelio Saraiva:** Essa é a treta,  
**Eduardo Maçan:** né?  
**Aurelio Saraiva:** cara. Colocar perguntas novas. Tenta fazer, tenta fazer essa proposta aí pro, pro time de marketing e vamos ver se você sai vivo.  
**Igor Oliveira:** Nem para mim  
**Renan Santos:** Mas, mas eu comentar que acho,  
**Igor Oliveira:** assim.  
**Renan Santos:** eu acho que nem é tão mais performático, tá? Porque para você colocar a pergunta nova, vou ter que fazer um componente front novo, vou ter que fazer o componente de back para guardar essa informação, vou ter que saber se vai ficar no core ou não.  
   
 

### 01:04:34

   
**Renan Santos:** Tipo, e talvez a política ali seja até mais OK pra gente fazer assim, para ela ser melhor, né? Tipo, o resultado dela. Eu ia comentar é s é bom tempo tem, tipo, conta também. Eu ia comentar duas coisas ali. O vocês comentaram já para poder rodar políticas a gente tem que criar algo novo. Talvez não, porque dá para deixar na estrutura atual. A estrutura atual pode já fazer ela, a gente já vai ter que congelar o pós PQ para ser antiga.  
**Ronaldo Dias:** Eh M.  
**Renan Santos:** Eu já posso ali nesse AB r pod rodar a política. Eh, depois do resultado da política, eu decido se eu reinicio ou se daí sim eu jogo paraa estrutura nova. Então essa toda essa essa análise do AB talvez pode ficar na estrutura atual lá. não precisa, não depende de criação de novo. Em outro ponto sobre o exemplo da política que o Aurelli trouxe, por exemplo, ah, para saber se é não dono, a gente já tem hoje uma política que é de titularidade. Então, o fato da gente adiantar ela ali, vai honerar um pouco tempo, mas não é perdido. Eu já sei que é titular, eu não preciso rodar lá depois. E tem a questão do cash, se por acaso eu transbordar de volta a pessoa, essa análise pelo menos tá cacheado, né?  
   
 

### 01:05:34

   
**Renan Santos:** Tipo, não vai refazer esses pontos. M.  
**Ronaldo Dias:** Boa, bom ponto. E acho que só trazendo experiência aqui de quem adicionou há não muito tempo Campos no Neidform, não é tão passeio no parque assim, não, tá? O projeto não é tão fácil de mexer e tem todo esse trabalho, né? você tem a mudança a nível de interface, a nível de back end de aquisition, que é um backend mais cross e do lado da BU também para poder receber esse parâmetro a mais, né?  
**Aurelio Saraiva:** Ai, para mim,  
**Ronaldo Dias:** Então,  
**Aurelio Saraiva:** a parte mais fácil é a parte técnica. A parte mais difícil é convencer o pessoal a colocar um campo um campo  
**Ronaldo Dias:** é, comecei e tem isso também e tem todo o  
**Eduardo Maçan:** Não,  
**Aurelio Saraiva:** adicional.  
**Eduardo Maçan:** mas é é que é que é  
**Ronaldo Dias:** acompanhamento teste AB aí.  
**Marcelo Rodrigues (Marcelinho):** Mas eu entendi que não é nem a tela, até já é quartos e perto da tela de oferta já.  
**Eduardo Maçan:** é coloca o desenhinho ali de novo.  
**Marcelo Rodrigues (Marcelinho):** Isso aí, né?  
**Aurelio Saraiva:** Aham. Pera aí. Ah.  
**Ronaldo Dias:** Poderia ser pósleform e  
   
 

### 01:06:37

   
**Marcelo Rodrigues (Marcelinho):** É pós 1%. É isso,  
**Ronaldo Dias:** préqal.  
**Marcelo Rodrigues (Marcelinho):** é pós seleção de 1%,  
**Eduardo Maçan:** É,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Eduardo Maçan:** eu eu imaginei que fosse um elementozinho, não no lead, etc., Mas o que a gente a gente considerou, né, que em algum momento ali seria alguma coisa, sei lá, antes na na flechinha do 1% aqui.  
**Igor Oliveira:** É, mas é aqui pro cliente que é o  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Aurelio Saraiva:** aqui,  
**Eduardo Maçan:** É porque aí,  
**Aurelio Saraiva:** né?  
**Eduardo Maçan:** tipo assim, se a gente precisa eh se eh rodar políticas, fosse caro demais e demorado demais, talvez eh fazer uma uma mais umas duas ou três perguntas para decidir aí se ele continua na esteira antiga ou na esteira nova. também  
**Igor Oliveira:** É que a gente pode chamar do que quiser, mas pro cliente é o L de forma, porque ele vai ter respondido cinco perguntas,  
**Eduardo Maçan:** podente  
**Igor Oliveira:** 10 perguntas e a gente vai fazer mais uma para ele. Não tem, ele não tá vendo que tô política,  
**Marcelo Rodrigues (Marcelinho):** Ah, sim.  
**Igor Oliveira:** que  
**Renan Santos:** Mas a parte a parte técnica que reduz, tipo, se eu não fiz, se eu fizer lá no Lform,  
   
 

### 01:07:29

   
**Igor Oliveira:** não.  
**Renan Santos:** é mais coisas que eu tenho que fazer. Se eu fizer aqui é menos,  
**Igor Oliveira:** Ah,  
**Renan Santos:** mas eu entendo que pro cliente  
**Igor Oliveira:** não é tipo e é e pra gente pensando em  
**Eduardo Maçan:** não faz diferença.  
**Marcelo Rodrigues (Marcelinho):** É,  
**Igor Oliveira:** conversão é tão ruim quanto pelo canal de forma.  
**Marcelo Rodrigues (Marcelinho):** é isso.  
**Igor Oliveira:** muda pouco,  
**Marcelo Rodrigues (Marcelinho):** É,  
**Igor Oliveira:** né?  
**Marcelo Rodrigues (Marcelinho):** tem drop, né? Uhum. É, é aquele ponto que a gente falou, o que que dropar mais, demorar um pouco mais ou perguntar mais coisa,  
**Eduardo Maçan:** É,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Igor Oliveira:** É.  
**Aurelio Saraiva:** É aí aí entre pedir uma informação extra e pedir OTP, por exemplo, que a gente já vai ter alguns atritos acho que a gente vai precisar, sabe? Eu prefiro que eu prefiro a briga para botar o ATP do que botar um campo extra, porque o ATP já vai ser uma briga grande.  
**Igor Oliveira:** Que é o ATP?  
**Aurelio Saraiva:** A validação de e-mail e telefone,  
**Igor Oliveira:** Ah, tá bom. É,  
**Aurelio Saraiva:** é a validação de e-mail e telefone ao longo da esteira ali,  
   
 

### 01:08:12

   
**Igor Oliveira:** então  
**Aurelio Saraiva:** né? É, isso já vai gerar uma uma dor de cabeça.  
**Igor Oliveira:** é isso eu obrigar para não colocar.  
**Aurelio Saraiva:** Hã,  
**Igor Oliveira:** Isso dropa demais, cara.  
**Aurelio Saraiva:** então  
**Igor Oliveira:** Isso é isso é isso aí é uma máquina moedora de  
**Ronaldo Dias:** É,  
**Aurelio Saraiva:** Yeah.  
**Ronaldo Dias:** me surpreendeu,  
**Igor Oliveira:** leitades.  
**Ronaldo Dias:** me surpreendeu ter ter se passado em benefícios,  
**Eduardo Maçan:** Mais  
**Igor Oliveira:** É que lá é diferente,  
**Ronaldo Dias:** porque eu imagino os dinheiros de comunidade rodando as tamanca por conta  
**Igor Oliveira:** né? Não, mas lá lá é diferente.  
**Ronaldo Dias:** disso.  
**Igor Oliveira:** Lá é volume muito alto,  
**Marcelo Rodrigues (Marcelinho):** a volumetria,  
**Ronaldo Dias:** É.  
**Igor Oliveira:** é muito risco,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Igor Oliveira:** é é outro contexto. Lá lá acho que faz todo sentido  
**Renan Santos:** Mas o problema não é necessariamente o pedir,  
**Igor Oliveira:** aqui.  
**Renan Santos:** né? O problema é que você pede isso e mais 50 informações da pessoa. Acho que esse que é o ponto, né? É a soma ali, né? Porque o logar hoje é muito comum para várias coisas que você faz, fazer um login.  
   
 

### 01:08:58

   
**Igor Oliveira:** Mouse.  
**Renan Santos:** Só cara, você dá e-mail, CPF, talvez o endereço, dependendo do que você vai fazer, que é raro ainda, a gente não pede tudo, né? Outras coisas. M.  
**Igor Oliveira:** Mau cidadão não vai no e-mail ver a porcaria do toco, cara. Ou não abre a porcaria do WhatsApp para ver. Não abre. Quer dizer,  
**Aurelio Saraiva:** Ah, se não se não abre,  
**Eduardo Maçan:** E aí?  
**Igor Oliveira:** a parte abre.  
**Aurelio Saraiva:** a gente manda manda ele pro concorrente.  
**Eduardo Maçan:** Mas eh,  
**Igor Oliveira:** falou pro teu chefe.  
**Eduardo Maçan:** mas eh, Aurélio, de onde é que tá surgindo essa do do OTP? Porque realmente idealmente ele deveria fazer tudo isso daí logado, deslogado. Eh, se a gente e a gente só falar para ele se logar depois. se ele já tem uma conta em algum momento do fluxo, a gente deveria a descobrir isso e sair vinculando as informações sem o login. Eu entendo que não é uma não é a melhor prática ali,  
**Ronaldo Dias:** Eh, eu eu até tiraria  
**Aurelio Saraiva:** é a autenticação.  
**Eduardo Maçan:** M.  
**Aurelio Saraiva:** A autenticação ela é parte importante de quase todos os componentes que a gente tem de de estruturas aqui.  
   
 

### 01:09:55

   
**Ronaldo Dias:** o  
**Aurelio Saraiva:** Eu preciso de autenticação, né? Porque assim, mesmo que eh mesmo que eu eh se, por exemplo, se o cliente volta para cá, eu preciso que ele volte na naquela estrutura, sabe? Eh, recuperar os dados e tudo mais, porque assim, os dados ele já cria autenticação automaticamente, já tem acesso à já.  
**Ronaldo Dias:** อ  
**Aurelio Saraiva:** Então, eh, se eu permitir com que ele edite os dados e ele reflita automaticamente no app, eh, isso é complexo, né? A gente tem algumas camadas de de segurança aí que a gente precisa  
**Eduardo Maçan:** Sim,  
**Aurelio Saraiva:** resolver.  
**Marcelo Rodrigues (Marcelinho):** Так.  
**Eduardo Maçan:** mas se a gente exigir um cadastro e pro sei lá, pro cara começar a fazer isso ou num estágio eh inicial da da do fluxo aqui, acho que o o isso não vai pra frente,  
**Igor Oliveira:** É,  
**Eduardo Maçan:** cara. A gente vai, a empresa inteira, inclusive o Sérgio, vai vir com porrete em cima da da nossa cabeça.  
**Igor Oliveira:** vai ter motinho, vai ter motinho.  
**Aurelio Saraiva:** Ah, é, tem, é que assim, tem forma de resolver isso aí de outras formas em nível de interface, sabe? Dá para resolver.  
   
 

### 01:11:05

   
**Aurelio Saraiva:** Não precisa ser um OTP. A gente pode validar outras formas de garantir que o e-mail telefone é válido, sabe? O problema hoje é que a gente permite com que a pessoa avance eh o fluxo inteiro com e-mail  
**Eduardo Maçan:** Так.  
**Aurelio Saraiva:** gerado num gerador de lixo de e-mail, né, aleatório, um telefone de qualquer jeito, né, e a pessoa chega lá e aí chega na hora, eu não consigo nem cobrar esse cliente, né? Ou ou pior, né, eu chego lá na etapa, esse cliente não consegue nem assinar o contrato dele porque não consegue receber o token da Click Sign. Então assim, tem várias tem vários problemas com relação à validação de e-mail, né? Eh, e telefone. Por quê? Porque eu posso, beleza, eu não coloquei o atrito aqui, mas eu joguei o atrito na assinatura do contrato que eu vou que oite não vai conseguir nem assinar o contrato dele,  
**Igor Oliveira:** Mas às vezes tudo  
**Aurelio Saraiva:** né?  
**Ronaldo Dias:** Mas é o momento que ele tá mais engajado já,  
**Aurelio Saraiva:** É,  
**Igor Oliveira:** bem.  
**Aurelio Saraiva:** é o momento que me engajado,  
**Ronaldo Dias:** né?  
   
 

### 01:11:53

   
**Aurelio Saraiva:** só que a gente tem que ver como é que a gente faz essa essa validação. Em algum momento eu tenho que pedir,  
**Marcelo Rodrigues (Marcelinho):** É, e outro ponto,  
**Igor Oliveira:** Sim.  
**Aurelio Saraiva:** sabe?  
**Marcelo Rodrigues (Marcelinho):** a gente honera a CX, vai na ouvidoria lá, na hora que cair, vai aumentar o número lá de cliente se batendo lá.  
**Aurelio Saraiva:** aumenta o número lá, aumenta o processo de recuperação de conta,  
**Marcelo Rodrigues (Marcelinho):** M.  
**Aurelio Saraiva:** eu tenho que rodar mais biometria novamente. Eu não consigo cobrar esse cliente porque ele não recebe cobrança. Esse cliente depois reclama que não consegue logar no app para pegar o boleto dele que venceu, já tá correndo juros. Assim, tem tanto problema relacionado à validação de e-mail e telefone que é é sistêmico,  
**Ronaldo Dias:** e a fet return também,  
**Aurelio Saraiva:** sabe?  
**Ronaldo Dias:** tá? A gente tava até  
**Aurelio Saraiva:** Tá aferto returno. Aí o cliente não consegue retornar porque ele colocou e-mail lá eh eh minha mãe achou@gmail e assim não nem meio válido,  
**Renan Santos:** Esse é um bom ponto,  
**Aurelio Saraiva:** né?  
   
 

### 01:12:42

   
**Renan Santos:** cara. Eu acho que seria legal até a gente buscar talvez conseguir número, enfim, informação, porque é um problema que realmente afeta vários pontos descer e fica tão espalhado que às vezes a gente não consegue perceber. No fluxo de comunication, cara, comunicação com o cliente, eh, a gente tem vários problemas para pessoa poder ter telefones diferentes, porque hoje Comunication usa o número do WhatsApp como padrão, não é mais fichas como a gente tinha no ERMS, né? Então é um problema que a gente tem pro telefone não ser validado, não sou um telefone por pessoa. Eh, biometria, pessoal, acontece muito da pessoa ter que trocar o telefone para fazer biometria, porque, sei lá, o telefone dela não, não sei, não tem câmera de certo, porque não pode fazer biometria naquele, tem que fazer no outro, não sei qual que é o critério, mas o pessoal troca muito de telefone na hora de fazer biometria e essas coisinhas vão ficando, a gente não consegue agrupar, né, para culpar, vamos dizer assim, o problema disso é justamente a gente não validar,  
**Aurelio Saraiva:** Mhm.  
**Renan Santos:** principalmente telefone, meio também entendo que tem problemas, mas principalmente telefone, né?  
**Igor Oliveira:** Mas acho que pensar assim,  
**Renan Santos:** Mas é, mas sobre o ponto da esteira, eu concordo que talvez no começo não seja ideal.  
   
 

### 01:13:40

   
**Renan Santos:** a gente pode fazer essa validação em algum momento. Eu acho absurdo a pessoa fechar o contrato sem ter uma validação de telefone, isso acho que é é exagero, mas talvez no começo realmente a gente vai ter que controlar esse drop,  
**Aurelio Saraiva:** M.  
**Renan Santos:** né, de onde pedir isso, né?  
**Ronaldo Dias:** Mas tem o ponto da criação do account,  
**Renan Santos:** M.  
**Ronaldo Dias:** né?  
**Eduardo Maçan:** A minha a minha intuição é que antes da assinatura do contrato seria o o não digo o menos pior momento pra gente pedir isso.  
**Igor Oliveira:** É esse assim, eu acho que tem tem que pensar com bastante calma sobre isso e e refletir sobre sobre as alternativas e os e os consequências das alternativas, porque é drop, eh, e a experiência pode ficar friccionada e tem jeitos de contornar, que a gente não tem esses jeitos preparados, mas existem jeitos de contornar o não telefone que não funciona, a câmera, você pode ter um jeito de alterar o telefone fácil e aí sim tem a validação. eh do telefone. Então acho que tem tem maneiras de fazer sem inserir uma uma fricção obrigatória. Você pode inserir uma fricção alternativa pros casos eh que saem do do caminho feliz, por exemplo, né? Mas acho que vale o carinho na na iniciativa, só para não tentar também botar no mesmo quadrado de benefício que não é o mesmo o mesmo contexto aqui.  
   
 

### 01:14:58

   
**Igor Oliveira:** É diferente.  
**Aurelio Saraiva:** Ah, não é, a gente vai ter que ver em algum momento ali,  
**Marcelo Rodrigues (Marcelinho):** Exato.  
**Aurelio Saraiva:** algum momento ter que fazer, não necessariamente no começo,  
**Marcelo Rodrigues (Marcelinho):** Ah.  
**Aurelio Saraiva:** mas algum momento vai ter que fazer, sabe? De qualquer jeito, é, é, a gente já gera, já gera problema mesmo, se a gente joga pro final, né, a gente já criou uma conta pro cliente e aí a gente já vai gerar problema de return. Então, assim,  
**Marcelo Rodrigues (Marcelinho):** Ja.  
**Aurelio Saraiva:** tem várias coisas para analisar nesse fluxo aí,  
**Igor Oliveira:** Aí no return tem que tá preparado para esses caras que vão estar com o telefone errado.  
**Aurelio Saraiva:** né?  
**Igor Oliveira:** O login tem que estar preparado para ser fácil de recuperar,  
**Aurelio Saraiva:** Sim, sim.  
**Igor Oliveira:** ter tudo essa história para trabalhar alternativa.  
**Renan Santos:** Mas, mas eu acho que uma uma evolução do account nesse cenário, ela é válida pra questão de se hoje a gente o account só valida CPF, né? Eu consigo criar um account novo com CPF diferente com o mesmo telefone a meio meio meio CPF, né? Ele não deixa repetir, mas o telefone ele deixa, eu consigo criar  
**Aurelio Saraiva:** repetir.  
   
 

### 01:15:47

   
**Aurelio Saraiva:** Não,  
**Ronaldo Dias:** Fíj.  
**Renan Santos:** um  
**Aurelio Saraiva:** não deixa  
**Marcelo Rodrigues (Marcelinho):** Na este atual o telefone,  
**Aurelio Saraiva:** repetir.  
**Marcelo Rodrigues (Marcelinho):** eu crio vários leads em teste no mesmo  
**Renan Santos:** com com o mesmo telefone, telefone diferente com o mesmo telefone.  
**Marcelo Rodrigues (Marcelinho):** telefone.  
**Aurelio Saraiva:** Ah, não, não, não. lead,  
**Renan Santos:** Isso é não muda  
**Aurelio Saraiva:** mas ele não cria account.  
**Marcelo Rodrigues (Marcelinho):** Ah, sim. Account. Não,  
**Ronaldo Dias:** você eh não,  
**Aurelio Saraiva:** Account não.  
**Marcelo Rodrigues (Marcelinho):** account também, porque CPF diferente.  
**Ronaldo Dias:** não,  
**Renan Santos:** con  
**Aurelio Saraiva:** Ah, não. Beleza.  
**Marcelo Rodrigues (Marcelinho):** Crio isso.  
**Aurelio Saraiva:** Se o CP se o CPF for diferente,  
**Ronaldo Dias:** Ja.  
**Aurelio Saraiva:** tá? Eh, mas eu não posso usar o mesmo e-mail e o mesmo telefone em dois CPFs diferentes.  
**Renan Santos:** telefone é o mesmo,  
**Aurelio Saraiva:** Ele é restrito.  
**Renan Santos:** o mês e meio é restrito. Telefone acho que não, cara.  
   
 

### 01:16:17

   
**Renan Santos:** o telefone, a  
**Aurelio Saraiva:** Telefone também não.  
**Eduardo Maçan:** M.  
**Ronaldo Dias:** Eu  
**Aurelio Saraiva:** Telefone também é uma CLI,  
**Renan Santos:** gente  
**Aurelio Saraiva:** é uma chave de segurança gravíssima. Ou seja, eu não posso permitir que uma que um telefone esteja em dois vinculado dois CPF.  
**Renan Santos:** foi recente essa operação ou  
**Marcelo Rodrigues (Marcelinho):** Mas hoje não,  
**Ronaldo Dias:** não,  
**Marcelo Rodrigues (Marcelinho):** hoje não tem.  
**Ronaldo Dias:** eu e não  
**Aurelio Saraiva:** Não,  
**Marcelo Rodrigues (Marcelinho):** Eu crio em stagion,  
**Aurelio Saraiva:** isso existe,  
**Marcelo Rodrigues (Marcelinho):** eu crio com o mesmo número para vários CPFs.  
**Aurelio Saraiva:** não.  
**Ronaldo Dias:** não, mas pera aí,  
**Aurelio Saraiva:** Beleza, pode ser que esteja alguma coisa agora.  
**Ronaldo Dias:** pera aí.  
**Aurelio Saraiva:** produção.  
**Ronaldo Dias:** Não,  
**Aurelio Saraiva:** Você não consegue fazer  
**Ronaldo Dias:** não, não. Se for o cená igual funciona em home, que eu acredito que seja, porque o comportamento do quar é meio estrutural nesse ponto,  
**Aurelio Saraiva:** isso.  
**Ronaldo Dias:** eh, a gente consegue criar, só que ele ignora o telefone que foi preenchido no lead formar application, né, e criar person, eh, do core, ele se baseia no que tá no customer, que é o que vende account.  
   
 

### 01:17:01

   
**Marcelo Rodrigues (Marcelinho):** M.  
**Ronaldo Dias:** Então você cria, só que o telefone que você preencheu foi completamente ignorado.  
**Renan Santos:** Certo?  
**Aurelio Saraiva:** Ele é. E vai ficar.  
**Ronaldo Dias:** Ele usa o que tá em  
**Aurelio Saraiva:** e vai ficar sempre o primeiro telefone que foi criado na no account da  
**Renan Santos:** É,  
**Ronaldo Dias:** Exato.  
**Renan Santos:** é uma experiência tão ruim quanto não validar o telefone,  
**Aurelio Saraiva:** pessoa.  
**Marcelo Rodrigues (Marcelinho):** É,  
**Renan Santos:** porque o o cliente nem sabe o telefone,  
**Ronaldo Dias:** É.  
**Renan Santos:** ele tá botando telefone,  
**Marcelo Rodrigues (Marcelinho):** entendi.  
**Renan Santos:** ele nem sabe qual que é. Talvez até explique porque a gente tem tanto problema de biometria, tipo, não chega pra pessoa porque a gente tá mandando talvez lá de um lugar que não é ali,  
**Aurelio Saraiva:** Sim.  
**Eduardo Maçan:** M.  
**Aurelio Saraiva:** Não,  
**Igor Oliveira:** Não,  
**Aurelio Saraiva:** não chega.  
**Renan Santos:** mas enfim.  
**Aurelio Saraiva:** A biometria é mandado com telefone que vem da que vem da  
**Igor Oliveira:** esse quando que a gente vai resolver isso, hein?  
**Aurelio Saraiva:** count.  
**Igor Oliveira:** Que eu já tentei botar esse assunto na mesa 1000 vezes e sempre fui fui ignorado solenemente.  
   
 

### 01:17:35

   
**Renan Santos:** Mas,  
**Igor Oliveira:** A gente vai para isso em algum  
**Renan Santos:** mas meu boa,  
**Igor Oliveira:** momento?  
**Renan Santos:** não sei aí qual é.  
**Aurelio Saraiva:** É, não,  
**Marcelo Rodrigues (Marcelinho):** Então tinha um processo lá em formalização,  
**Aurelio Saraiva:** a gente vai ter que resolver. A gente vai ter que resolver agora na na na nova esteira.  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** Ô, Igor,  
**Ronaldo Dias:** Eh  
**Aurelio Saraiva:** é agora que a gente precisa resolver, sabe?  
**Igor Oliveira:** Tá bom.  
**Marcelo Rodrigues (Marcelinho):** Ja.  
**Renan Santos:** É,  
**Aurelio Saraiva:** Então,  
**Renan Santos:** mas  
**Aurelio Saraiva:** assim, eh, a gente vai precisar resolver esse ponto,  
**Renan Santos:** porque  
**Aurelio Saraiva:** né? E e aí que tá, eh, algum nível de atrito a gente vai ter que criar, tá? Sabe?  
**Renan Santos:** é, então  
**Aurelio Saraiva:** Se beleza, se eu não vou criar no começo, eu vou criar no final,  
**Renan Santos:** Oh.  
**Aurelio Saraiva:** eu vou criar algum lugar, algum nível de atrito eu vou ter que ter,  
**Igor Oliveira:** Ou eu vou ter que ter uma jornada boa de recuperação de de alteração de telefone,  
**Aurelio Saraiva:** né?  
**Igor Oliveira:** porque se eu penso assim, eu tô tô cone, p\*\*\*,  
   
 

### 01:18:07

   
**Marcelo Rodrigues (Marcelinho):** M.  
**Igor Oliveira:** errei o número às vezes, né?  
**Eduardo Maçan:** Так.  
**Igor Oliveira:** Bati o dedãozão grosso lá e botei um oito ao invés de 1 no acontece. Eu tô tentando vir lá que não tá entrando. Falei: "Ah, beleza, meu telefone tá errado." Aí tem que ter uma experiência de trocar o telefone, não de, igual o Ronaldo falou, eu ponho lá e eu ignoro. Não. Dada uma validação aí, pode ser um token, pode ser uma biometria, pode ser o que for, eu faço a troca do número de telefone do cadastro. Aí eu tenho uma fricção, mas fricção boa, né? Porque é uma fricção usada no momento oportuno, não lá em cima, né?  
**Aurelio Saraiva:** Sim. Não. E aí que tá.  
**Marcelo Rodrigues (Marcelinho):** É sim.  
**Igor Oliveira:** Então aí é isso.  
**Aurelio Saraiva:** Em algum momento a gente vai ter que ter a a fricção. A fricção, ela vai existir.  
**Marcelo Rodrigues (Marcelinho):** É, é  
**Renan Santos:** É o que eu o que eu ia, desculpa, o que eu ia comentar é complementar que o Igor falou,  
**Marcelo Rodrigues (Marcelinho):** assim.  
**Renan Santos:** assim, tipo, eu acho que dá para ter uma fricção de topo, mas com essa validação de telefone.  
   
 

### 01:19:00

   
**Renan Santos:** Se a pessoa colocar um CPF, seja lader, enfim, por onde ela tiver entrando, CPF, e-mail e telefone que já foi usado em alguma outra conta anterior, ela não segue sem login. Ela obrigatoriamente teria que fazer login, não deixa criar uma ficha, sabe? que daí é é algo que funciona bem.  
**Aurelio Saraiva:** Então, auto já acontece isso hoje, se eu não me  
**Renan Santos:** Telefone a gente consegue passar,  
**Aurelio Saraiva:** engano.  
**Renan Santos:** cara.  
**Ronaldo Dias:** O aquisition gerencia o conflito.  
**Renan Santos:** A,  
**Aurelio Saraiva:** Ah, tá.  
**Ronaldo Dias:** Tem um tem um lá,  
**Renan Santos:** acho que é deve ser alguma coisa assim.  
**Aurelio Saraiva:** Ah, é,  
**Ronaldo Dias:** tá?  
**Aurelio Saraiva:** acaba ignorando account e acaba ignorando account e passa o lead direto,  
**Renan Santos:** É isso.  
**Aurelio Saraiva:** né? Então, cara,  
**Renan Santos:** A gente  
**Aurelio Saraiva:** é esse esse esse que esse que é f\*\*\*, sabe? Porque essa essa é a parte que a gente por isso que a colocou LD novo só no nova esteiro,  
**Eduardo Maçan:** M.  
**Aurelio Saraiva:** tá? Por quê, né? Porque a pessoa começa a preencher os dados, validação ali, cara, tudo isso aí vai escrevendo em person, vai escrevendo nos outros componentes aí que são os dados da pessoa.  
   
 

### 01:19:49

   
**Aurelio Saraiva:** E aí eu preciso da autenticação. Aí a pessoa colocou, eu pego lá o CPF, eh, CPF do Maçã. Maçã já tem um cadastro aqui. Eu comecei um leador ali com CPF do Maçã,  
**Eduardo Maçan:** M.  
**Aurelio Saraiva:** coloquei o meu e-mail, meu telefone, consegui seguir, modifiquei todos os dados do maçã internamente modifiquei um monte de estrutura. né? Porque eh sendo que o maçã tem uma conta, já sabe, o Maçã tem uma conta, tem um contrato, só que eu consegui segui-lo na esteira dele, né,  
**Marcelo Rodrigues (Marcelinho):** Ja.  
**Aurelio Saraiva:** e fazer todo o processo usando CPF dele, porque eu não fiz nenhuma validação eh que o maçã era cliente e deixei ele seguir. Eu nem testei se é o Maçã que tava rolando ou se é o Ronaldo, por exemplo,  
**Renan Santos:** Ah, mas mas pelo CPF esse cenário acho que hoje não acontece,  
**Aurelio Saraiva:** validando.  
**Renan Santos:** né? Pelo CPF é validado ali, tipo, não dá para você seguir, mas o telefone, sim, telefone consegue cadastrar um diferente e esse cadastro vai ficar  
   
 

### 01:20:41

   
**Aurelio Saraiva:** Não, mas eu coloco mais CPF. Mas aí que tá, eu coloco o mesmo CPF do Maçã,  
**Renan Santos:** incorreto.  
**Aurelio Saraiva:** sabe? Mesmo ele tendo contrato com telefone meio diferente,  
**Renan Santos:** Ah,  
**Aurelio Saraiva:** eu sigo nesteira.  
**Renan Santos:** mas acho que eles não fazem essa essa normalização só para telefone. E-mail eles bloqueiam também,  
**Ronaldo Dias:** É,  
**Renan Santos:** tem que ser CP.  
**Ronaldo Dias:** mas acho que não muda tanto, né? No fim do dia, se eu colocar um um e-mail e um CPF de alguém, eu consigo trocar os dados da pessoa.  
**Aurelio Saraiva:** Sim. É, é esse que é o ponto, sabe?  
**Marcelo Rodrigues (Marcelinho):** Ja.  
**Aurelio Saraiva:** Se eu não conseguir fazer o mínimo de autenticação.  
**Marcelo Rodrigues (Marcelinho):** É, a gente precisa olhar com cuidado  
**Eduardo Maçan:** Mas eu tô pensando aqui, né,  
**Marcelo Rodrigues (Marcelinho):** desculpa.  
**Eduardo Maçan:** porque acho que talvez a gente esteja colocando muitas batalhas pra gente lutar ao mesmo tempo. Acho que essa é uma importante que a gente precisa ter mapeada, mas eu focaria muito mais em criar uma nova jornada com os defeitos assim, vai ficar feio o que eu vou dizer, mas com os defeitos, esse tipo de defeito que a gente tem hoje, porque eles são muito grandes pra gente incluir na mesma briga.  
   
 

### 01:21:36

   
**Eduardo Maçan:** Então, e aí a gente já começaria a discutir esses porque fala: "Olha,  
**Marcelo Rodrigues (Marcelinho):** Is  
**Eduardo Maçan:** a gente tá fazendo uma jornada nova e a gente tá levantando esses problemas que a gente tá trazendo da jornada antiga. Vamos discutir esses problemas e como a gente corrige eles, mas porque senão acho que a gente vai acabar travando a discussão da nova  
**Ronaldo Dias:** E gente,  
**Eduardo Maçan:** jornada.  
**Ronaldo Dias:** já teve um grupo de trabalho puxado por PPMA. Acho que eu, o Aurélio, o Igor tava também, né, Igor? Imutabilidade dos dados de contato,  
**Igor Oliveira:** Nossa, mas isso aí não virou nada,  
**Ronaldo Dias:** não virou nada.  
**Aurelio Saraiva:** Mhm.  
**Ronaldo Dias:** É, em teoria, o único output que saímos foi ter na web a opção de poder trocar os dados  
**Igor Oliveira:** né?  
**Ronaldo Dias:** de de autenticação, só que ainda assim não foi priorizado, né?  
**Aurelio Saraiva:** Tá,  
**Ronaldo Dias:** E já  
**Aurelio Saraiva:** tá priorizado,  
**Marcelo Rodrigues (Marcelinho):** Eu  
**Aurelio Saraiva:** tá? Tá, tem tem uma parte priorizada,  
**Ronaldo Dias:** foi.  
**Aurelio Saraiva:** tá, Ronaldo? Lá com o time de Count, eles estão querendo um modelo lá de recuperação de conta lá para simplificar um pouco esse o processo de return,  
   
 

### 01:22:23

   
**Ronaldo Dias:** Legal,  
**Aurelio Saraiva:** né, também.  
**Ronaldo Dias:** legal. Mas assim, já foi uma batalha enorme ali pra gente  
**Igor Oliveira:** Ah. Estamos ano falando disso.  
**Ronaldo Dias:** chegar e ainda assim acho que não foi a solução, sei lá,  
**Aurelio Saraiva:** Sì.  
**Ronaldo Dias:** perfeita, foi uma evolução em relação ao problema. Então, acho que talvez eu tô na linha do maçã. Eh, vamos ter que tratar com calma.  
**Aurelio Saraiva:** Não tem que trazer com calma,  
**Marcelo Rodrigues (Marcelinho):** concordo muito.  
**Aurelio Saraiva:** sabe? Mas é é beleza. A gente pode simplificar ali, sabe? Mas a gente vai ter que colocar, não dá para deixar esse negócio, ah, vamos fazer do mesmo jeito que tá c\*\*\*\*\* ali, sabe?  
**Marcelo Rodrigues (Marcelinho):** เฮ  
**Aurelio Saraiva:** Porque a gente vai gerar falhas de segurança, porque assim, como a gente tá unificando, é que assim, esse modelo que funciona aí, né, ele funciona porque cada produto tá distribuído na acredita de qualquer jeito, sabe? Aí a partir do momento que eu tenho todos os produtos da Credito utilizando os mesmos componentes de dados, né? Eh, se eu não faço o mínimo de validação da auticação, eu vou afetar um cliente que tá num contrato lá.  
   
 

### 01:23:20

   
**Aurelio Saraiva:** Ou seja, eu vou vazar, eu vou vazar dados do cliente lá de de Finops, sabe? Eu vou vazar, por exemplo, a renda do cliente, eu vou vazar os documentos do cliente. Por quê? Porque eu vou dar acesso a pessoa, uma pessoa que ela não tem validação, sabe? Então assim, não é um negócio que dá para deixar tão para depois assim, a gente pode simplificar, a gente pode resolver, tá? Para reduzir a a fricção, tá? Mas a partir do momento que eu quero, eu tô pensando em unificar acreditas como to como produto, tá? Eh, deixar isso aqui para depois, eu vou gerar uma falha de segurança que pode expor a marca de acreditas em termos de vazamento de dados. e fraude, tá? Eh, então assim, não dá para deixar tão tão para depois assim, não,  
**Igor Oliveira:** É,  
**Aurelio Saraiva:** tá?  
**Igor Oliveira:** isso não quer dizer que a gente tem que colocar fricção no topo de funil, quer dizer que a gente tem que ter uma validação.  
**Aurelio Saraiva:** Que tem que ter uma validação, sabe? E aí que tem que pensar em como resolver esse ponto aí, né?  
   
 

### 01:24:09

   
**Aurelio Saraiva:** Se a gente vai colocar no começo funil algum lugar, alguma coisa tem que fazer. Eu não posso deixar eh igual,  
**Eduardo Maçan:** M.  
**Aurelio Saraiva:** né? Igual significa que eu vou vazar dados.  
**Marcelo Rodrigues (Marcelinho):** É, eu acho que o único ponto de atenção assim é é que eu concordo com esse ponto no Maçã, a gente vai assim, a gente tem um período curto para resolver isso também. A gente tem que olhar dessa forma. E se a gente colocasse processos manuais ali no no caminho?  
**Ronaldo Dias:** Угу.  
**Marcelo Rodrigues (Marcelinho):** Porque assim, eu não vejo como a gente resolver sem ter pelo menos uma parte manual, porque vai dar problema de cadastro. Cadastro é um problema grande na Creditas. Hoje a galera liga lá para CX: "Ah, tá errado, eu coloquei o o meu nome CPF da minha mãe." Cara, é muito muito tem muito caso assim. E aí, pô, a gente vai dropar só porque ele fez essa besteira aí e tal. E aí, enfim,  
**Aurelio Saraiva:** Não é que tá não,  
**Marcelo Rodrigues (Marcelinho):** e é um bolo,  
   
 

### 01:24:55

   
**Aurelio Saraiva:** assim, a gente tem que pensar em estratégias aqui,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** sabe? Não, eh,  
**Marcelo Rodrigues (Marcelinho):** É.  
**Aurelio Saraiva:** assim, eh, tem que pensar alguma estratégia para para rodar, nem que seja manual, alguma, ou no começo do funil ou no meio do funil ou no final do funil, em algum momento tem que começar a ter essa essas validações,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Aurelio Saraiva:** sabe?  
**Renan Santos:** Mas acho que dá para dá para prever também,  
**Marcelo Rodrigues (Marcelinho):** ز  
**Renan Santos:** cara, porque assim, ó, o validar é beleza. Lá no Form você deu, colocou e-mail, telefone, CPF, incorreto, de uma pessoa, telefone de outra e CPF de outra. A hora que eu for confirmar CPF, a gente vai saber em algum momento pelas análises automáticas, tá tá tá usando de pessoa, né? Mas essa valer se o telefone tá certo, é só a gente permitir que edite. Tipo, pô, aqui ó, vou valida teu e-mail e teu telefone. Ah, não é esse, é outro. Eh, então me informa que qualquer e você tem que validar. E o tem tem um tem um risco associado com isso que acho ainda,  
   
 

### 01:25:40

   
**Marcelo Rodrigues (Marcelinho):** Então isso,  
**Aurelio Saraiva:** É, é que aí eu peço biometria nesse caso, tá? Eu peço biometria e rodo uma  
**Marcelo Rodrigues (Marcelinho):** exato.  
**Renan Santos:** mas  
**Marcelo Rodrigues (Marcelinho):** Pede biometria.  
**Aurelio Saraiva:** política.  
**Marcelo Rodrigues (Marcelinho):** Por isso que ia falar, porque cara, tem muito caso de fraude que o filho pega o celular da mãe e pega o empréstimo o nome dela. Não dá para confiar. Ah, é só porque tá o e-mail ali aberto, vai. Entendeu?  
**Renan Santos:** aí você diz que eu não posso permitir que ele edite e-mail, telefone no final desse  
**Marcelo Rodrigues (Marcelinho):** Não,  
**Aurelio Saraiva:** Não,  
**Marcelo Rodrigues (Marcelinho):** eu tenho pelo menos biometria também,  
**Aurelio Saraiva:** você não, você não, não pode, não pode também não pode.  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** Ô, Renan, é aí que tá. Para ele editar o e-mail,  
**Ronaldo Dias:** О.  
**Aurelio Saraiva:** telefone sem tá autenticado, tá? Ele obrigatoriamente precisa de biometria e passar para uma política de de risco,  
   
 

### 01:26:16

   
**Marcelo Rodrigues (Marcelinho):** Isso é para saber se são os dados hot,  
**Ronaldo Dias:** M.  
**Aurelio Saraiva:** tá?  
**Marcelo Rodrigues (Marcelinho):** né? Isso aí,  
**Aurelio Saraiva:** Sim.  
**Marcelo Rodrigues (Marcelinho):** tipo,  
**Renan Santos:** que é uma política que a gente roda no topo de  
**Aurelio Saraiva:** Seus dados derrot,  
**Marcelo Rodrigues (Marcelinho):** vai,  
**Aurelio Saraiva:** se o CPF bate com os dados da do face da pessoa,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Renan Santos:** funil.  
**Aurelio Saraiva:** aí que tá, tem várias coisas envolvidas aí, sabe? Então é nesse processo,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Aurelio Saraiva:** não é tão simples a vo editar o dado,  
**Marcelo Rodrigues (Marcelinho):** Exato. Exatamente.  
**Aurelio Saraiva:** né?  
**Marcelo Rodrigues (Marcelinho):** Por isso que eu falo que às vezes é melhor a gente fazer um processo manual, que nem a gente tava fazendo lá com formalização, que eles solicitam biometria,  
**Aurelio Saraiva:** Uhum.  
**Igor Oliveira:** Ah.  
**Marcelo Rodrigues (Marcelinho):** confere e tal. De repente, se a gente não consegue automatizar isso na largada, vamos pegar um públicozinho ali só para fazer essa parada enquanto a gente reestrutura isso,  
   
 

### 01:26:45

   
**Aurelio Saraiva:** Sim,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** sim. Ó, por exemplo, no aplicativo a gente tem a opção lá de ele permite ele editar o telefone e o e-mail dele, né, sem biometria, sem nada, sabe? Mas por que que ele permite isso, né? Porque a pessoa já autenticou, ou seja, ela ela ela já provou que é ela que é ela, ela tem ela tem acesso a um e-mail ou um telefone, pelo menos, então ela consegue entrar e logar. Ou seja, eu autenticado consigo editar meus dados, eu não autenticado eu preciso de biometria e rodar uma política. Porque eu tô fechado para fora. Imagina o seguinte, né? Você tem tua casa ali, você perdeu as chaves, sabe? Aí você chama o chaveiro lá, ah, abre a porta para mim aqui. É aqui no Brasil acontece isso, né? Vai lá, o chaveiro acaba abrindo, né? Mas aqui na Espanha o cara assim: "Me beleza, me prova que você é proprietário dessa casa". Eu acho que deu abrir.  
**Renan Santos:** Boa.  
   
 

### 01:27:43

   
**Ronaldo Dias:** A dura que você tá lá dentro,  
**Renan Santos:** Acho que Mas é,  
**Ronaldo Dias:** né?  
**Marcelo Rodrigues (Marcelinho):** Vi até uma pegadinha  
**Aurelio Saraiva:** Hã?  
**Renan Santos:** mas é algo então para é é algo para verificar sobre a questão do que o Marcelinho falou, se a gente vai colocar alguma ação manual nesses cenários. Eh, talvez identificar se vai ter tanto cenário desse, né, tipo desse tipo, eh, se vai ter alteração manual ou se a gente vai ter que jogar pro início da esteira, que é aquele desvio que tava no desenho lá, tipo qualquer qualquer atrito a gente jogar pro início da esteira. Esse seria um dos atritos, né? A pessoa no telefone, email no validor, por exemplo.  
**Aurelio Saraiva:** Não. E assim, gente, e tem outra e tem outra situação, tá? Eh, aí o Igor vai me perdoar aí,  
**Eduardo Maçan:** Вот.  
**Aurelio Saraiva:** tá? Mas assim, ah, cara, a anos que a gente vem falando de de colocar OTP, né, validação de de dados, telefone, e-mail na esteira, né, e todas as vezes, né, o argumento é vai ter drop, vai ter drop, vai ter drop, né?  
   
 

### 01:28:33

   
**Aurelio Saraiva:** Só que cara,  
**Igor Oliveira:** Ah.  
**Aurelio Saraiva:** em 9 anos que eu tô aqui na Creditas, tá? O time de marketing nunca fez uma análise, tá? Para saber qual que é o percentual de drop, quanto que isso vai realmente drop, sabe? Nunca nunca foi feito, nunca foi feito um teste AB de análise, nunca foi colocado. Eita\!  
**Igor Oliveira:** a gente tem  
**Aurelio Saraiva:** Eh, existe uma suposição,  
**Igor Oliveira:** um,  
**Aurelio Saraiva:** claro, o drop vai existir, isso é fato, mas ninguém sabe, por exemplo, qual que é o percentual, qual que é realmente a percentual do drop.  
**Igor Oliveira:** mas a gente sabe mais ou menos pelo login, não é a mesma coisa, mas o login tem que uma recuperação de token e eu não lembro, o Ronaldo vai lembrar talvez quando a gente colocou o Fresh Token, foi de 20%, não foi?  
**Ronaldo Dias:** É.  
**Igor Oliveira:** Eh, então tem um cheiro sim.  
**Aurelio Saraiva:** É,  
**Igor Oliveira:** Eh,  
**Aurelio Saraiva:** a galera é que é uma uma é que é que aí que tá,  
**Igor Oliveira:** não éí,  
**Aurelio Saraiva:** é que aí eu ten que ajeitar a experiência, ter que colocar algumas coisas lá, tem que é assim,  
   
 

### 01:29:21

   
**Igor Oliveira:** é exato.  
**Renan Santos:** eu ia falar isso.  
**Aurelio Saraiva:** primeiro colocar ali o negócio,  
**Renan Santos:** Será que não é como a gente vende essa autenticação, né? Tipo, você falar assim,  
**Aurelio Saraiva:** é como vem de autenticação,  
**Renan Santos:** pô,  
**Aurelio Saraiva:** né? É.  
**Renan Santos:** a gente a gente precisa disso para tratar dos seus dados, LGPD, sei lá, tipo, falar que é por segurança para ninguém roubar comas informações, cara, dá  
**Aurelio Saraiva:** E porque fluxo na internet hoje perde validação do TP, né,  
**Renan Santos:** um  
**Aurelio Saraiva:** gente? Hoje em dia qualquer coisa que você fazer ali,  
**Marcelo Rodrigues (Marcelinho):** Verdade.  
**Aurelio Saraiva:** você perde validação da OTP. Quase cenário cenário  
**Igor Oliveira:** Mais ou menos.  
**Renan Santos:** é que a gente, eu acho que a gente se apega muito  
**Eduardo Maçan:** M.  
**Aurelio Saraiva:** financeiro. Me me mostra um cenário financeiro de alguma alguma instituição financeira que não pede validação.  
**Renan Santos:** Ah.  
**Marcelo Rodrigues (Marcelinho):** Так.  
**Igor Oliveira:** Ah,  
**Marcelo Rodrigues (Marcelinho):** Yeah.  
**Igor Oliveira:** mas aí eu não, aí para você consumir uma conta ou fazer alguma coisa, obviamente que sim, mas eu eu falo o que o meu a minha crítica a esse tipo de estratégia é ela tem que ser usada no momento adequado, aonde tem risco efetivo de vazamento de dado, onde tem risco efetivo.  
   
 

### 01:30:10

   
**Igor Oliveira:** Pro cara criar uma conta, gente, é um absurdo minha opinião. Agora, pro cara entrar para ver os dados dele, entrar para eh gerir o empréstimo dele, aí é outra história.  
**Ronaldo Dias:** M.  
**Igor Oliveira:** Agora o cara tá lá no topo de funil fazendo um lead form para simulação.  
**Aurelio Saraiva:** Ah,  
**Renan Santos:** Mas um ponto,  
**Aurelio Saraiva:** eu concordo.  
**Renan Santos:** Igor, eu eu acho que esse é o nosso apego com a simulação, que acho que é o problema. Hoje a gente não tem essa simulação mais,  
**Igor Oliveira:** É,  
**Renan Santos:** cara. A gente chama de simulação, não é simulação. Eu já tô rodando várias análises para confirmar se aquele dado aquele dado,  
**Igor Oliveira:** não que seja, mas que seja. Mesmo assim, tipo,  
**Renan Santos:** tá?  
**Igor Oliveira:** o topo de funil ele é ele é livre, ele deveria ser mais mais permissivo. Uma vez que eu sei que ele tem contrato,  
**Ronaldo Dias:** É,  
**Igor Oliveira:** aí eu concordo 100% com vocês. Aí bota uma na cara dele aí para ele não  
**Ronaldo Dias:** é porque na,  
**Igor Oliveira:** entrar.  
**Ronaldo Dias:** é porque na na acreditas o LD é LD até, a gente chama de LD até o cara que assinou o contrato, né?  
   
 

### 01:31:02

   
**Ronaldo Dias:** Eh,  
**Igor Oliveira:** É,  
**Ronaldo Dias:** para mim conceitualmente o lead era uma prospecção bem topo de funil.  
**Igor Oliveira:** é esse que é o problema.  
**Ronaldo Dias:** Depois ele vira um cliente, né? Pra gente esse conceito ele mistura,  
**Eduardo Maçan:** Yeah.  
**Aurelio Saraiva:** É bem isso.  
**Ronaldo Dias:** né?  
**Aurelio Saraiva:** É, e não não só isso,  
**Ronaldo Dias:** Cara ali,  
**Aurelio Saraiva:** né? Quando ele preenche o Lform,  
**Ronaldo Dias:** gente.  
**Aurelio Saraiva:** não só isso, né? Mas quando ele preenche o LF, né? Hoje não acredita, ele cria uma conta de autenticação sem que ele saiba.  
**Igor Oliveira:** Então isso aí é bizarro, entendeu? Tipo, esse cara ele tem que ter uma conta permissiva, porque esse cara tá pesquisando, ele não vai botar o número de telefone dele lá, ele não vai pegar o token. Agora o cara que origina, aí sim é um outro, é mais sério, aí ele tem que ter uma uma segurança maior. Acho que é esse que é o negócio. Deve ser um uma login ou uma uma conta por camada, sabe? Tem a camada permissiva,  
**Renan Santos:** M.  
**Igor Oliveira:** tem a camada com maior segurança, tem a camada meor aqui é black belt, ninguém  
   
 

### 01:31:54

   
**Marcelo Rodrigues (Marcelinho):** É, o problema é o quê?  
**Eduardo Maçan:** Ja.  
**Igor Oliveira:** passa.  
**Marcelo Rodrigues (Marcelinho):** Aí, como é que a gente vai falar para ele? Ah, você tem top aqui, a gente já tá vazando que ele tem uma operação. Então, gera outros problemas. A gente tem que estudar com cuidado isso mesmo, porque a gente degrada outras outras experiências,  
**Igor Oliveira:** Да.  
**Marcelo Rodrigues (Marcelinho):** né?  
**Eduardo Maçan:** é quando é que a gente ultrapassa essa linha, né?  
**Marcelo Rodrigues (Marcelinho):** É.  
**Eduardo Maçan:** A questão porque eh eu entendo que assim eh quando uma pessoa ela eh entregou dados pessoais pra gente,  
**Aurelio Saraiva:** M.  
**Eduardo Maçan:** a gente já tem que dar uma maneira dela solicitar a exclusão desses dados.  
**Marcelo Rodrigues (Marcelinho):** M.  
**Eduardo Maçan:** Eh, então assim, de alguma maneira a gente tem que ter a guarda desses dados desde o início. E paraa pessoa poder se identificar depois de solicitar uma exclusão, eu vejo o a fricção do login como necessária. Então, a partir de que ponto a gente tá em a gente tá falhando com LGPD de não pedir a identificação das pessoas? Acho que tem esse um ponto também que merece ser colocado.  
   
 

### 01:32:55

   
**Aurelio Saraiva:** Não, só isso, né? Se ela não consegue lembrar o login dela, né? Ah, assim, ah, você quer, você quer remover dados,  
**Renan Santos:** Ja.  
**Aurelio Saraiva:** então beleza, eu preciso que você me forneça mais dados. Eu preciso que você faça uma biometria agora e rode política em todos os birô aqui de risco para então eu incrementar mais os dados, para eu então liberar acesso para você solicitar a remoção dos dados.  
**Igor Oliveira:** fazer uma pergunta aqui com curiosidade mesmo. Como é que é o uso de PESK? É uma implementação do nosso lado ou é uma coisa que o próprio celular se vira  
**Eduardo Maçan:** P que o que você quer dizer,  
**Igor Oliveira:** ou é biometria?  
**Eduardo Maçan:** tipo biometria, essas  
**Igor Oliveira:** Hoje eu tô fazendo login em vários bancos,  
**Eduardo Maçan:** coisas.  
**Igor Oliveira:** vários lugares com PSQ, tipo, eu não é o dedo aqui no no computador e a biometria no celular.  
**Eduardo Maçan:** Mas primeiro você passa para  
**Renan Santos:** Se eu não me engano, é navegador não faz.  
**Eduardo Maçan:** um  
**Renan Santos:** Navegador do celular não tem essa opção de você logar com biometria. Tem que ser um aplicativo,  
**Igor Oliveira:** Será?  
**Renan Santos:** se eu não me engano.  
   
 

### 01:33:47

   
**Igor Oliveira:** Ah, eu não percebi, não percebi,  
**Eduardo Maçan:** Não tem,  
**Igor Oliveira:** não percebi essa  
**Ronaldo Dias:** Cep.  
**Marcelo Rodrigues (Marcelinho):** Não,  
**Eduardo Maçan:** tem, acho que tem sim.  
**Igor Oliveira:** distinção.  
**Marcelo Rodrigues (Marcelinho):** acho que  
**Eduardo Maçan:** tem aquele protocolo lá que que que é implementado pela na web também. Só que assim, de todo jeito, você tem que criar uma conta e depois o que acontece é que ele salva o seu token de autenticação, sua senha, quer que seja, no seu celular e a chave do cofre de senhas é a sua biometria. Então, no fluxo parece que você autenticou com a sua biometria, mas você abriu o cofre para pegar a sua chavinha de autenticação e entregar pro site ou pro aplicativo.  
**Aurelio Saraiva:** É, a gente usa isso aí, tá? No aplicativo hoje da Credit, tá? Eh, a gente usa, por exemplo, se você entrar no aplicativo e tentar editar seus dados lá do nome, telefone, endereço, né, eh, ele vai pedir eh tua digital, né,  
**Ronaldo Dias:** M.  
**Igor Oliveira:** É, eu tô falando curiosidade é mais que pode ser uma boa alternativa para para reduzir fricção dessas coisas que a gente tá falando, porque é isso isso tá já bem divulgado,  
**Marcelo Rodrigues (Marcelinho):** Verdade.  
   
 

### 01:34:41

   
**Igor Oliveira:** bem popularizado. Eh,  
**Marcelo Rodrigues (Marcelinho):** Ч.  
**Igor Oliveira:** tô bem que nós estamos com foto nossa por aí por todos os lados, mas todo mundo usa e tá muito fácil, né? Aí você tira bastante da flexão, é melhor que o  
**Renan Santos:** Mas acho que é é pós autenticação, Igor, se eu não me engano,  
**Igor Oliveira:** token.  
**Renan Santos:** porque você tem que estar autenticado para fazer isso. Ele não substitui  
**Ronaldo Dias:** É,  
**Aurelio Saraiva:** Eh, precisa  
**Ronaldo Dias:** você habilita você habilita autenticar usando esse esse  
**Renan Santos:** autenticação.  
**Eduardo Maçan:** É,  
**Ronaldo Dias:** processo,  
**Renan Santos:** Isso normalmente não.  
**Igor Oliveira:** Não, mas hoje eu consigo  
**Ronaldo Dias:** não.  
**Igor Oliveira:** logar.  
**Renan Santos:** Sim,  
**Ronaldo Dias:** Sim,  
**Renan Santos:** mas antes você cadastrou,  
**Ronaldo Dias:** mas você cadastrou um login  
**Eduardo Maçan:** mas não se você não consegue apertar  
**Igor Oliveira:** Ah,  
**Renan Santos:** né?  
**Igor Oliveira:** sim, sim, sim,  
**Ronaldo Dias:** senha.  
**Igor Oliveira:** sim, sim.  
**Eduardo Maçan:** o botão e usar isso como novo cadastro.  
**Aurelio Saraiva:** É,  
**Igor Oliveira:** Não.  
**Aurelio Saraiva:** e é e você e você precisa e você precisa de outros acessos,  
**Igor Oliveira:** Depois  
**Aurelio Saraiva:** por exemplo, acesso ao e-mail, acesso ao telefone, né?  
   
 

### 01:35:23

   
**Aurelio Saraiva:** Por quê? Tá, se você se você recadastrar um novo dedo na sua digital aí no celular, tá? Eh, todos o o todos os sites que você tem configurado vai perder a configuração. Você vou ter que reconfigurar tudo novamente, sabe? Porque é baseado isso aí. Então, para você entrar na sua conta para cadastrar novamente e habilitar, você vai ter que ter acesso ao e-mail, telefone para logar, né?  
**Igor Oliveira:** Mas é isso.  
**Aurelio Saraiva:** Então é aí que tá tudo envolve na parte de autenticação. Autenticação ela sempre precisa, eu preciso saber voltar paraa minha conta, né? Esse que é o  
**Ronaldo Dias:** Gente, eu defendo muito, eu sei que não resolve tudo,  
**Aurelio Saraiva:** ponto.  
**Ronaldo Dias:** mas login social para produto de uso esporádico, como é a característica do nosso, é o, na minha opinião, o melhor cenário,  
**Aurelio Saraiva:** Sim,  
**Ronaldo Dias:** porque,  
**Aurelio Saraiva:** sim.  
**Ronaldo Dias:** sei lá, conta Google, conta Facebook, conta qualquer coisa aí, eh, a pessoa vai usar em vários outros lugares, provavelmente ela já acessa regularmente, provavelmente já tá logado no no celular dela, que é o dispositivo mais comum.  
   
 

### 01:36:22

   
**Igor Oliveira:** para sempre.  
**Ronaldo Dias:** Eh,  
**Renan Santos:** M.  
**Ronaldo Dias:** eu trabalhava na Catu antes, então era o site de empregos para quem não não tá familiarizado.  
**Igor Oliveira:** Para quem não é novo,  
**Ronaldo Dias:** Ninguém fica procurando emprego. É, ninguém fica procurando emprego infinitamente. A pessoa usa,  
**Igor Oliveira:** Eu  
**Ronaldo Dias:** arruma emprego, cancela e ela vai voltar depois de um ano, dois anos, o cara não vai lembrar a senha mais dela, não vai lembrar o e-mail que ela usou. Então assim, era o divisor de águas. Aí foi pelo game social,  
**Aurelio Saraiva:** Eu concordo 100%,  
**Ronaldo Dias:** gente, que eu acho que é o nosso aqui também,  
**Aurelio Saraiva:** tá?  
**Ronaldo Dias:** né?  
**Aurelio Saraiva:** Concordo 100%. assim,  
**Igor Oliveira:** também.  
**Aurelio Saraiva:** habilitar um Facebook e um Google aí,  
**Eduardo Maçan:** Google e Apple.  
**Aurelio Saraiva:** cara, resolveria 99% do nosso problema de return, por exemplo.  
**Eduardo Maçan:** Acho que Google e e Apple mais do que Facebook. Eu lembro que na Globo, por exemplo,  
**Igor Oliveira:** que  
**Eduardo Maçan:** eh o Facebook era predominante para login social até o Android se popularizar. Aí ele meio que estabilizou com o Facebook,  
   
 

### 01:37:12

   
**Aurelio Saraiva:** M.  
**Eduardo Maçan:** ficou estagnado ali e quase todo 80% dos novos cadastros eram Gmail e usando Google.  
**Renan Santos:** Hoje em dia,  
**Igor Oliveira:** é esse cara já,  
**Renan Santos:** provavelmente, ainda mais,  
**Igor Oliveira:** hein?  
**Eduardo Maçan:** Oi,  
**Renan Santos:** né?  
**Igor Oliveira:** botar o social já nessa nova história aqui seria bem interessante,  
**Eduardo Maçan:** M.  
**Renan Santos:** Hoje em dia,  
**Igor Oliveira:** né?  
**Renan Santos:** hoje em dia eu nem vejo Facebook mais, cara. É mais Google,  
**Aurelio Saraiva:** Eh,  
**Renan Santos:** o pessoal acaba adaptando, tipo, sei lá, para nós faz sentido, né? mais hub para quando faz sentido coisa do técnico, o pessoal outras coisas, mas o Google é o principal obviamente para  
**Ronaldo Dias:** Só  
**Aurelio Saraiva:** é porque se eu façoicação por esse caso aí eu consigo pegar o e-mail da pessoa,  
**Ronaldo Dias:** teria  
**Renan Santos:** tudo.  
**Aurelio Saraiva:** inclusive e o email tá validado já.  
**Igor Oliveira:** Ele tá validado. Exato.  
**Eduardo Maçan:** Так.  
**Igor Oliveira:** Você resolveu até o telefone porque faz telefone.  
**Aurelio Saraiva:** É, é, em alguns casos,  
**Ronaldo Dias:** depende da permissão que a pessoa libera,  
**Aurelio Saraiva:** sim, nem sempre,  
**Ronaldo Dias:** você consegue pegar sempre.  
   
 

### 01:37:56

   
**Igor Oliveira:** M.  
**Aurelio Saraiva:** mas mais  
**Renan Santos:** Você pode pedir, né?  
**Aurelio Saraiva:** funcionaria.  
**Ronaldo Dias:** O,  
**Renan Santos:** Você pode escolher o dado que você quer liberar e a pessoa decide se ela quer oferecer telefone e e-mail, uma coisa assim, né?  
**Ronaldo Dias:** o único desafio disso,  
**Marcelo Rodrigues (Marcelinho):** C'est vot.  
**Ronaldo Dias:** gente, eh é que teria que ter no site para nossa nova jornada aqui, mas teria que tá refletido no app. E a gente, eu não sei se a Cato sofria bastante com isso, eu cuidava do um dos times que eu cuidava lá era o time de Apple. A Apple cobrou a gente de forma bem incisiva de que se a gente tinha login social via Google e Facebook, a gente tinha que ter o login da Apple também.  
**Aurelio Saraiva:** Ah, mas aí que tá,  
**Igor Oliveira:** Ah,  
**Aurelio Saraiva:** mas aí o fluxo é é o mesmo pro para para todos eles.  
**Ronaldo Dias:** Eu que o nosso fornecedor  
**Aurelio Saraiva:** Eh,  
**Igor Oliveira:** por isso,  
**Aurelio Saraiva:** o protocol o protocolo protocolo,  
**Ronaldo Dias:** não  
**Marcelo Rodrigues (Marcelinho):** Segu  
**Aurelio Saraiva:** o protocolo é o  
**Eduardo Maçan:** Mais ou menos. A Apple tem uma coisa muito chata para quem implementa e boa para quem é,  
**Aurelio Saraiva:** mesmo.  
   
 

### 01:38:49

   
**Eduardo Maçan:** que é o anonimização do login. Ela pode gerar um e-mail aleatório para cada lugar que você cadastra e isso  
**Marcelo Rodrigues (Marcelinho):** Verdade.  
**Eduardo Maçan:** duplica para caramba o cadastro.  
**Aurelio Saraiva:** Tá. Então a gente f\*\*\*-se  
**Marcelo Rodrigues (Marcelinho):** Lá pelo Cláudia.  
**Eduardo Maçan:** É, não,  
**Igor Oliveira:** É, f\*\*\*-se. Peno, né? O  
**Aurelio Saraiva:** aí  
**Eduardo Maçan:** eu acho também, só que aí você não pode colocar na sua na sua versão Apple do da app login do  
**Igor Oliveira:** share.  
**Eduardo Maçan:** Google.  
**Ronaldo Dias:** E aí você tem que ter a opção do usuário definir uma senha para ele poder logar no app. É meio traumático ali pro usuário.  
**Aurelio Saraiva:** a gente vai pro fase, né, cara?  
**Renan Santos:** Ja.  
**Aurelio Saraiva:** Coloca lá o Google para quem é Android.  
**Ronaldo Dias:** É.  
**Aurelio Saraiva:** Beleza. Quem é Android? Quem é Apple? Beleza.  
**Renan Santos:** E e aí nesse fluxo de a solicitação de crédito, isso aí já é login p, cara. O cara no meio da solicitação, ele não vai, ah, agora vou ver, vou baixar o aplicativo da Creditos agora para seguir.  
   
 

### 01:39:36

   
**Renan Santos:** E se ele for baixar o aplicativo, que já é uma uma fção a mais que ele tá criando para ele mesmo ali, porque ele já tava na web, por exemplo, no no navegador, OK? Ele fazer login lá, criar uma senha. Acho que sai um pouquinho do contexto do que o Igor trouxe ali de drop, né? O cara tá interessado em baixar o aplicativo, ele já não é um possível dropper  
**Igor Oliveira:** É, não, aí sim.  
**Renan Santos:** aqui.  
**Igor Oliveira:** É aplicativo outro histório, cara. Tá ali. Aí é normal mesmo, cara.  
**Renan Santos:** É, mas eu eu acho legal,  
**Igor Oliveira:** Tá no celular.  
**Renan Santos:** só que realmente é não é tão simples. Se eu colocar na esteira agora, eu tenho que colocar no app. Se eu colocar no app, eu tenho que fazer uma divisão para não ir para quando for no aplicativo da Apple. Tem várias coisinhas.  
**Igor Oliveira:** Pô, mas esse ano que é um ano de arrumar a casinha, limpar os cômodo, os esqueletos do armário, tudo, esse assunto é um assunto que a gente tem que abordar. Eu concordo com vocês,  
**Aurelio Saraiva:** Sim.  
**Igor Oliveira:** né? Tem que olhar.  
**Aurelio Saraiva:** Não é, pode ser, pode ser que a gente, é, acho que é, eh, a gente tem que a gente tem que pensar, sabe?  
   
 

### 01:40:24

   
**Aurelio Saraiva:** Porque assim, se a gente vai unificar, como eu comentei, né, cara, os componentes de benefício são os mesmos, os componentes de alto vão ser os mesmos, componentes de ROM vão ser o mesmo, componentes seguros vão ser o mesmo, sabe? a gente tá falando de todos os produtos aqui, né, usando a mesma base. Então a gente precisa ter uma camada de autenticação garantir aqui, né, para não evitar vazar dados. Onde a gente vai botar fricção, a gente tem que decidir melhor e se é no começo, da esteira, final, a gente pode pensar, saiu a ideia do do login social aqui. Eu acho fantástico, porque eh por mais é um botão, a pessoa tá logada, geralmente deveria ser rápido, sabe? Então tem forma de pensar.  
**Renan Santos:** Mas é que não  
**Aurelio Saraiva:** a gente a gente tem que explorar mais como que a gente coloca os mecanismos adequados de  
**Renan Santos:** dá.  
**Igor Oliveira:** para cadastro.  
**Aurelio Saraiva:** segurança sem gerar fricção.  
**Igor Oliveira:** É  
**Renan Santos:** Eu acho, eu acho boa a ideia, mas não dá para ser só social,  
**Aurelio Saraiva:** Hum.  
**Igor Oliveira:** isso.  
**Renan Santos:** né?  
**Ronaldo Dias:** Não.  
**Renan Santos:** Eu não posso obrigar a pessoa a usar só social.  
   
 

### 01:41:12

   
**Renan Santos:** A gente volta pro problema ainda reduz ele um pouco, mas ainda volta pro problema de que  
**Aurelio Saraiva:** Ah, eu coloco como alternativa, né? Eu coloco como uma alternativa, né? процес  
**Renan Santos:** isso.  
**Igor Oliveira:** O que seria mais legal é logar com Open F. Aí a gente mata 55 coelhos com uma carada só.  
**Renan Santos:** Nossa,  
**Ronaldo Dias:** Mas acho que aí aí é o atrito.  
**Renan Santos:** mas esse mas esse é um drop bem é um drop bem maior do que os outros,  
**Igor Oliveira:** Não,  
**Renan Santos:** né?  
**Igor Oliveira:** a possibilidade vai que o cara quer botar o senha do banco dele ali. Vai me dá  
**Aurelio Saraiva:** Tá,  
**Renan Santos:** Você tem que tá logado no  
**Aurelio Saraiva:** mas é que não é que não é senha aí, né, nesse caso, né,  
**Igor Oliveira:** tudo.  
**Aurelio Saraiva:** por exemplo, vai aparecer um botão ali logar com no bank,  
**Renan Santos:** ban  
**Aurelio Saraiva:** por exemplo, eh, e aí vai um processo, aí vai lá no bank, loga, depois volta e autentica,  
**Igor Oliveira:** É modo.  
**Renan Santos:** e não é não é instantâneo também,  
**Aurelio Saraiva:** né?  
**Renan Santos:** né?  
**Igor Oliveira:** Não,  
**Renan Santos:** Se eu não me engano,  
   
 

### 01:41:46

   
**Igor Oliveira:** não é.  
**Aurelio Saraiva:** Não é, é instantâneo, tá? a autenticação com banco.  
**Renan Santos:** pelo Open F, se eu consigo fazer instantâneo? Tipo o volo do bem  
**Marcelo Rodrigues (Marcelinho):** para Obter.  
**Igor Oliveira:** Tem um tem uma jornada que você tem que fazer,  
**Aurelio Saraiva:** Sim,  
**Igor Oliveira:** você tem que entrar no app, ele vai te mandar pro app,  
**Renan Santos:** que  
**Igor Oliveira:** você vai logar no app,  
**Aurelio Saraiva:** isso não.  
**Igor Oliveira:** você  
**Aurelio Saraiva:** Você n Isso é é só que é meio que automático, né? Você clica no botão, ele vai lá, autentica, vai e volta, né? Vai o volta desse fluxo aí é meio que transparente quase,  
**Renan Santos:** ah, não, não é ruim.  
**Aurelio Saraiva:** né?  
**Renan Santos:** Então eu achei que era tipo, ah, agora vou analisar com o banco e em 24 horas eu te respondo se você pode usar o  
**Eduardo Maçan:** Ja.  
**Aurelio Saraiva:** Não, não, não, não. Por exemplo, você pode eh,  
**Renan Santos:** payf.  
**Aurelio Saraiva:** por exemplo, eu fiz esses dias, cara, eu tinha um Mercado Pago, né? Tinha um mercado, tem uma conta lá no Mercado Pago e aí eu tenho uma conta no bank, né?  
   
 

### 01:42:25

   
**Aurelio Saraiva:** Eu fui lá no Mercado Pago e sincronizar a conta do no bank, né? Eu cliquei lá, autentiquei, validei instantaneamente lá uma hora já tava sabendo tal. Se eu vou no bank, a mesma coisa no bank, vou lá, eu quero autenticar com o mercado pago, beleza? Ele vai lá, autentica e sincroniza os dados.  
**Renan Santos:** Boa. É um processinho  
**Igor Oliveira:** E aí você já deu pro cara e pra gente imagina você ter acesso à conta principal do cara no topo do  
**Renan Santos:** diferente.  
**Igor Oliveira:** funil.  
**Renan Santos:** É,  
**Igor Oliveira:** faz a que você quiser para ele.  
**Renan Santos:** é, eu, eu não acho ruim como opção também ter essa opção lá, né? social, Open Finance e terceiro login manual, tipo autenticação  
**Eduardo Maçan:** Mas o o Open Finance, eh,  
**Renan Santos:** manual.  
**Eduardo Maçan:** acho que são duas coisas aí, né? Porque, por exemplo,  
**Igor Oliveira:** Você  
**Eduardo Maçan:** o o GOVR também permite fazer login com o banco, mas não, eu não entendo, eu entendo que o GOVBR nesse momento ele não tá pedindo acesso às minhas movimentações bancárias, por exemplo, que é muito mais ali o a parte de de permissionamento do Alf da do do Open Edend Connect do do banco, né?  
   
 

### 01:43:24

   
**Eduardo Maçan:** Eh, logar com Open Finance necessariamente significa compartilhar essas informações. Acho que não.  
**Aurelio Saraiva:** Eh,  
**Igor Oliveira:** pode pedir essas informações, a pessoa pode dar ou não.  
**Eduardo Maçan:** Você tem que chegar e falar assim,  
**Aurelio Saraiva:** sim.  
**Eduardo Maçan:** ó, você pode logar com o seu login do banco e na próxima tela vai dizer assim: "Creditas quer ter acesso suas movimentações bancárias". Mas isso é uma um escopo que você pede na hora desse fluxo,  
**Igor Oliveira:** Exatamente.  
**Ronaldo Dias:** M.  
**Eduardo Maçan:** né?  
**Aurelio Saraiva:** É a mesma coisa do login do Gmail.  
**Igor Oliveira:** Se eu não me engano,  
**Aurelio Saraiva:** Maçã,  
**Igor Oliveira:** é isso.  
**Eduardo Maçan:** Sim.  
**Aurelio Saraiva:** você fala os você fala os escopos,  
**Igor Oliveira:** Ja.  
**Aurelio Saraiva:** tá? Então assim, vai aparecer um checkbox ali, né? Compartilhar movimentação de bancárias, compartilhar saldo, compartilhar investimento, compartilhar isso. Aí você dá um checkbox no que que você quer, né? Liberar e vai, né? É a mesma coisa do Gmail, sabe? O Alf,  
**Igor Oliveira:** É, e aí o que o Renan falou é vender bem, tipo,  
   
 

### 01:44:07

   
**Aurelio Saraiva:** né?  
**Eduardo Maçan:** Sì.  
**Igor Oliveira:** a gente vai fazer você eh libere as suas movimentações bancárias e tenha muito mais chances de de aprovação.  
**Renan Santos:** É, o Nob faz isso no app. Eu até perguntei se era instantâneo, porque o doc para eu, por exemplo, buscar os dados de Itaú,  
**Eduardo Maçan:** M.  
**Renan Santos:** buscar os dados Bradesco lá que ele que ele oferece, que eu me lembro, a vez que eu fiz, teve um delayzinho até ele conseguir ter acesso a esses dados aí, mas imagina que para autenticação, uma vez que eu liberei, autenticação, OK,  
**Aurelio Saraiva:** Ah, tá.  
**Renan Santos:** talvez para buscar dados.  
**Aurelio Saraiva:** coletar os dados.  
**Renan Santos:** É boa. Acho que é por isso. E o Mas realmente o Bake fez isso que o Igor falou. Ele fala: "Pô, ele não vai, tipo, clica aqui já vai direto para liberar no banco." Ele fala: "Qual é essa informação? Eu consigo te oferecer um crédito melhor, alguma coisa melhor, blá blá blá blá blá blá". Você pode vender isso a questão de taxa. Aí entra aí, Igor, entra até antes da oferta para eu teria que logar antes da oferta para poder vender essa ideia de que  
   
 

### 01:44:57

   
**Igor Oliveira:** Sim. É no no leador,  
**Renan Santos:** eu posso dar taxas melhores.  
**Igor Oliveira:** pode ser um botão do leador, cadastro assim com Openf, você pega o nome da mãe, o nome do cara, o telefone. Você tem uma coisa que o banco tem, o teu telefone. Ele te enche o saco para pegar o teu telefone. É, é muito, o banco e o Gmail, a mesma história. Eles vão, eles vão fazer, eles fazem o esforço de autenticação dos dados. Então a gente pode usar esse  
**Aurelio Saraiva:** Eu por isso que é banco, cara. Olha só,  
**Igor Oliveira:** esforço,  
**Aurelio Saraiva:** a gente é um banco também, por isso que a gente tem que pedir validação de dados  
**Renan Santos:** Mas pensando,  
**Igor Oliveira:** mas não,  
**Renan Santos:** pensando no caminho,  
**Aurelio Saraiva:** também.  
**Renan Santos:** desculpa, pode falar.  
**Igor Oliveira:** não é isso aí. Concordam? É, é isso. Você no fluxo do banco, a gente tem que ter essas  
**Renan Santos:** Mas eu ia comentar, pensando num caminho realista,  
**Igor Oliveira:** coisas.  
**Renan Santos:** então que a gente tá com ideias muito boas,  
**Eduardo Maçan:** M.  
**Renan Santos:** mas muito grandes, eh login seria o primeiro login, autenticação, e-mail, ATP, né, que a gente falou isso, a gente pode incrementar com social open finance depois, mas precisaria ter.  
   
 

### 01:45:52

   
**Renan Santos:** Só teria que entender se antes da oferta, depois da oferta, talvez seja melhor  
**Igor Oliveira:** É, eu acho que é uma discussão de visão de praia, a gente tem que olhar o assunto com de frente mesmo, assim, o que é o login, quais são os problemas e aonde a gente quer chegar. E aí, beleza, o começo vai ser, ah, a gente vai pôr o open, o o login social, vai ser a implementação inicial que vai resolver tantos problemas. Aí depois a gente vai construindo em cima, sabe? Só não dá para, concordo com vocês, não dá para deixar fitác. Verdade que a gente vai não vai dar certo.  
**Renan Santos:** É, eu sugeriria, agora não é hora de decidir, né? Mas o pós oferta, porque aí vocês vocês fica um pouco com essa semelhança de simulação, né? Porque eu não eu não considero hoje que a gente tem simulação, tá? Hoje a gente oferece o crédito pra pessoa já com base nos dados dela e tudo. Então não é necessariamente uma simulação como a gente tinha antes ou como é a simulação assertiva,  
**Ronaldo Dias:** É uma proposta,  
**Renan Santos:** mas o é uma proposta já já tô te oferecendo o valor que você vai querer ali.  
**Ronaldo Dias:** né?  
**Renan Santos:** Acho que o a pessoa interagiu até ali é onde a gente deveria evitar ficções, talvez.  
   
 

### 01:46:52

   
**Renan Santos:** Uma vez depois  
**Igor Oliveira:** Mas sabe o que eu faria?  
**Aurelio Saraiva:** A a oferta eh antes ou depois daquela da PQ do L deform?  
**Renan Santos:** depois de tudo depois dessa na área de crédito.  
**Marcelo Rodrigues (Marcelinho):** Bem,  
**Igor Oliveira:** Pois.  
**Marcelo Rodrigues (Marcelinho):** depois  
**Aurelio Saraiva:** Ah,  
**Igor Oliveira:** Sabe o que eu faria?  
**Renan Santos:** Depois de Ah,  
**Aurelio Saraiva:** tá.  
**Igor Oliveira:** Eu colocaria o login social na landing page.  
**Renan Santos:** não.  
**Igor Oliveira:** Sabe aquele login que vem log com Gmail?  
**Renan Santos:** Social o social  
**Igor Oliveira:** Cara, a turma ela clica,  
**Renan Santos:** com  
**Igor Oliveira:** aparece aquela bagaça e pô, beleza, já clica.  
**Marcelo Rodrigues (Marcelinho):** nem lê,  
**Igor Oliveira:** Então,  
**Marcelo Rodrigues (Marcelinho):** né? É verdade.  
**Igor Oliveira:** 50% vai logar já.  
**Marcelo Rodrigues (Marcelinho):** Automático.  
**Igor Oliveira:** É  
**Renan Santos:** o social. Eu concordo pro ID,  
**Igor Oliveira:** aí isso  
**Renan Santos:** pra L page, para todos eles ali. O o ponto é tipo, ah, se eu não autentiquei, aí eu tenho que escolher o lugar da esteira,  
**Igor Oliveira:** aí.  
**Renan Santos:** que acho que é o ponto. Mas é uma boa forma de vender, tá, essa autenticação do TP ali para somado ao social, né?  
   
 

### 01:47:35

   
**Igor Oliveira:** Certo?  
**Ronaldo Dias:** Boa gente. Pessoal, eu preciso fugir para outra. A nossa reunião de uma hora virou duas. Eu preciso ir para outra  
**Igor Oliveira:** Mas,  
**Ronaldo Dias:** aí.  
**Igor Oliveira:** ó, só para fazer um wrapup para pra próxima discussão de de nova arquitetura,  
**Aurelio Saraiva:** M.  
**Igor Oliveira:** então acho que o Aurélio, o desenho do Aurélio ficou bom para demonstrar. a gente leva ele e leva a exploração de como seria esse transbordo. E aí acho que a conversa já tá feita, a gente faz em cima disso,  
**Renan Santos:** Boa.  
**Eduardo Maçan:** Beleza.  
**Renan Santos:** Como é que a gente tá em relação a prazo para essas coisas assim,  
**Igor Oliveira:** né?  
**Renan Santos:** tipo definir? O tinha até comentado que a gente até pulou lá na de definir tamanho de scope e time, quantas pessoas vai precisar e tal. Eh,  
**Eduardo Maçan:** É, tamanho e tamanho do time, essas coisas, já tá definido pela gente. A gente só precisa montar o time que eu acho que na semana que vem a gente já começa a acelerar nessa direção.  
**Aurelio Saraiva:** Tá, mas uma,  
**Eduardo Maçan:** Então eu preciso contar.  
**Aurelio Saraiva:** mas eu acho que um ponto importante é até, desculpa, Mar quiser terminar,  
   
 

### 01:48:30

   
**Eduardo Maçan:** Pode falar,  
**Aurelio Saraiva:** desculpa.  
**Eduardo Maçan:** não fala.  
**Aurelio Saraiva:** Eh,  
**Ronaldo Dias:** Eh,  
**Aurelio Saraiva:** assim, as lideranças dos times a gente já sabe, tá, Renan? Então assim, eh, eu vou marcar um kickoff, né, com a liderança do time, pelo menos técnico, tá? Eh, não sei se eu vou consegu envolver todo mundo aqui de outras áreas, tá? Mas pelo menos a técnica pro inverso, tá? Então aí a gente deve meio que começar a estruturar por onde que a gente vai começar tecnicamente,  
**Renan Santos:** Так.  
**Aurelio Saraiva:** qual que vai ser a ideia, qual que vai ser a estratégia, o que que a gente precisa construir, o que que a gente não precisa construir, tá? Porque independente do que da tomada de decisão, por exemplo, da bifurcação da esteira aqui, tá? eh, que a gente tem e outros detalhes, a gente já tem muita coisa para fazer em termos for nacional, independente de muitas coisas, tá? Então, dá pra gente avançar enquanto a gente tá avançando com algumas definições específicas, tá? Então, a ideia é a gente fazer um kickof, né,  
   
 

### 01:49:18

   
**Igor Oliveira:** Eu  
**Aurelio Saraiva:** pra gente começar a startar isso aí,  
**Renan Santos:** No.  
**Aurelio Saraiva:** cara, logo depois de pressa, já tem um time já trabalhando  
**Igor Oliveira:** só um parênteses aqui,  
**Aurelio Saraiva:** já.  
**Igor Oliveira:** Ronaldo, rapidinho, pedido para vocês. Eu vou ficar mais de stakeholder do que comandando o projeto aqui, porque eu vou est em outros desafios. de invisibilidade já do impacto desse atraso. Atraso entre aspas, porque atrasou, porque a gente ficou se planejando e dividindo o time e a gente vai começar no final de janeiro. Então, eh, levantem a mão e já falam: "Gente, devido ao mês de delay de começo do projeto, não é mais Q1, é Q1 mais um mês ou ou se for Q1 é Q1, porque senão a turma tá achando que a gente vai entregar no final de Q1 e eu tô achando apertado." Eh, não começamos, né? Então fica, eu acho difícil a gente conseguir cumprir o prazo inicial.  
**Ronaldo Dias:** Boa. Bom ponto. Gente, eu vou estar de férias a partir de segunda, então meu pedido é todas essas discussões que vocês forem fazendo, me botem nos invites e gravem se possível, porque aí quando eu voltar eu consigo ir pegando o fio da meada de tudo que foi discutido, do que foi definido, vai facilitar a minha volta aí.  
   
 

### 01:50:27

   
**Ronaldo Dias:** Então, se vocês puderem, eu agradeço, tá bom?  
**Renan Santos:** Boa. É, eu perguntei mais para pensar em transição, tá? Dos times que a gente tem hoje, eh, que momento a gente vai apresentar pras pessoas e tal e questão do que a gente tá entregando hoje para não deixar  
**Ronaldo Dias:** M.  
**Renan Santos:** coisa sem sem terminar, sabe? Era mais por isso assim, tipo, eu perguntei do prazo, mas entendi que pós in person seria pra segunda semana de fevereiro a gente já quer começar com os times, então a gente tem meio que tem que eh ir fechando as pontas do que tá sendo entregue agora pelos times até esse prazo, né? Seria mais ou menos isso, tá? Não  
**Ronaldo Dias:** Band  
**Renan Santos:** mudo.  
**Eduardo Maçan:** vai, o que precisa ser entregue pelos times, vai ter o prazo até 13 de fevereiro para ser concluído. Então isso já tá definido também.  
**Renan Santos:** Pera, deixa eu  
**Eduardo Maçan:** E então a gente vai ter esse período de transição que a gente tá chamando,  
**Renan Santos:** ver.  
**Eduardo Maçan:** né, entre as nova estrutura e a estrutura atual e as entregues que que tem que ser feitas e tal.  
**Renan Santos:** Boa. Acho que depois, Igor,  
   
 

### 01:51:20

   
**Eduardo Maçan:** Ok.  
**Renan Santos:** então vale a gente conversar só para ver o que que a gente espera entregar até o dia 13 ali, tá? eh, de finalizar,  
**Igor Oliveira:** Eu  
**Renan Santos:** porque a gente tá com algumas frentes, pelo menos do lado de convencimento, flexões, não sei como é que tá lá, mas a gente tá com IA, tá com motor de convencimento, tá com motores,  
**Igor Oliveira:** alinhei com a Tati esse ontem, mas eu adianto para vocês assim, IA segue o jogo normal, IA segue priorizado e dentro da squad por enquanto, até que no momento oportuno vá para Iactor. Então Ia nem tem muita discussão, segue o baile. É, o resto não. O resto a gente segura, eh,  
**Ronaldo Dias:** No.  
**Igor Oliveira:** acaba o que tá acabando. E o que tá acabando, se eu não me engano, é a performance do motor,  
**Renan Santos:** algumas coisinhas ali de performance de motor.  
**Igor Oliveira:** as coisinhas.  
**Renan Santos:** tem al serviço de andamento que eventualmente eles trazem alguma coisinha, uma melhoria, mas é dá para considerar  
**Igor Oliveira:** É, mas aí é beleza. E do lado do Gui lá é o perfil ouro. Depois disso fechou a porta. É só cató. Aí você eu lá com com o chapéu de cató.  
   
 

### 01:52:20

   
**Igor Oliveira:** Vai ser interessante que a gente vai tentar matar os catelhos assim, ó. Sabe quantos por cento a gente usa de energia de catelhor? Não acreditasse? 45%. É muita coisa, velho. É muita coisa. É andar com a bigorna no na na nas costas assim. É bizarro.  
**Marcelo Rodrigues (Marcelinho):** E e cartões, Igor,  
**Igor Oliveira:** Vai cartões tá priorizado.  
**Marcelo Rodrigues (Marcelinho):** como que vai ficar?  
**Igor Oliveira:** E isso segue já desenvolvimento já. A turma tá lá fazendo os refinamentos, os a as definições. Tava com eles mais cedo até falando do momento da esteira que vai sair. Então segue a todo valor.  
**Marcelo Rodrigues (Marcelinho):** em auto tá em qual tí?  
**Igor Oliveira:** Não tá no time de cartões  
**Marcelo Rodrigues (Marcelinho):** Ah,  
**Renan Santos:** Cões é  
**Marcelo Rodrigues (Marcelinho):** vai ficar só lá porque acho que precisa de alguém de auto, né?  
**Renan Santos:** M.  
**Marcelo Rodrigues (Marcelinho):** Porque assim,  
**Igor Oliveira:** não. Aí lá no time de cartões dentro da BU não vai ter nada.  
**Marcelo Rodrigues (Marcelinho):** fa coisa de esteira só internalizar.  
**Eduardo Maçan:** Eh Ja.  
**Marcelo Rodrigues (Marcelinho):** Ah, entendi. Porque eles me envolveram de novo aqui num,  
   
 

### 01:53:08

   
**Igor Oliveira:** É,  
**Marcelo Rodrigues (Marcelinho):** por exemplo, numa numa daily que eles têm hoje para tirar dúvida, tal.  
**Igor Oliveira:** eu até já falei para Malu, falei BU é catal desenvolvimento de produto aqui na BU, quer desenvolver iner sourcing lá no no cartão.  
**Marcelo Rodrigues (Marcelinho):** É, eu só acho perigoso pro pessoal não tem contexto de  
**Eduardo Maçan:** H,  
**Ronaldo Dias:** Eh,  
**Eduardo Maçan:** a ideia, Marcelinho, a gente deve,  
**Marcelo Rodrigues (Marcelinho):** autoeit.  
**Eduardo Maçan:** eh,  
**Igor Oliveira:** de  
**Eduardo Maçan:** a gente tava conversando, a ideia é ser de um desenvolvedor para pra iniciativa. A gente, aliás,  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Eduardo Maçan:** até é uma boa pra gente levantar boas indicações para para isso, porque a gente tinha uma,  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Eduardo Maçan:** eh, mas a pessoa eh preferiu ficar conosco e eu tô devendo agora uma nova indicação.  
**Renan Santos:** é uma pessoa que vai sair de autoectões,  
**Marcelo Rodrigues (Marcelinho):** Show.  
**Renan Santos:** mas que tem um contexto relevante de autoec para ajudar lá.  
**Eduardo Maçan:** Exatamente. Se eu aceito sugestões ali.  
**Renan Santos:** Isso  
**Eduardo Maçan:** Eh, não era o tópico aqui, mas já aproveito para para pedido.  
   
 

### 01:54:02

   
**Renan Santos:** é desculpa, quem que era a pessoa que a gente que já não tá não tá na lista,  
**Ronaldo Dias:** É o Vini.  
**Renan Santos:** tá? O Vini já não rola. Acho que é, a gente tem o Gustavo aqui, né, Marcelinho? pensando de histórico, quem tem contexto de empresa, o Gustavo e o André, são quem tem mais contexto histórico. O André Júnior ainda a gente considera pleno, tá? Eu acho que já funcionaria, mas o Gustavo, se for só um dev, se for ele funciona melhor com essa questão queão acho que ele até mais, eh, talvez ele aceite melhor do que o André,  
**Eduardo Maçan:** Gustavo, qual que era  
**Renan Santos:** Gustavo Bertolino.  
**Ronaldo Dias:** Bertolino, os estão todos comigo, Mar?  
**Renan Santos:** É, é, desculpa, tô jogando, não deve ter Ronaldo,  
**Ronaldo Dias:** Mas,  
**Marcelo Rodrigues (Marcelinho):** Ô louco,  
**Eduardo Maçan:** Ah.  
**Renan Santos:** mas eh mas com a mudança imagina que não tem tanto  
**Ronaldo Dias:** mas é a galera que tá comigo é quem tem contexto.  
**Marcelo Rodrigues (Marcelinho):** hein?  
**Renan Santos:** problema.  
**Ronaldo Dias:** Não, não. Mas eu acho que o pensando talvez até em divisão ali, eu acho que o o André pode ser um desafio legal, viu?  
   
 

### 01:54:56

   
**Marcelo Rodrigues (Marcelinho):** É.  
**Renan Santos:** É, a meu ver é Gustavo, André e o Luquinhas, que eu tinha esquecido, mas o Luquinhas também tem um contexto histórico bom, só que são novo são deves bons também para continuar aqui,  
**Igor Oliveira:** Uma  
**Renan Santos:** né? A gente tem que escolher bem  
**Ronaldo Dias:** É,  
**Eduardo Maçan:** Não é isso? A gente vai  
**Renan Santos:** aqui.  
**Ronaldo Dias:** então é isso que eu tô pensando,  
**Igor Oliveira:** turma boa aqui,  
**Eduardo Maçan:** ter,  
**Igor Oliveira:** gente. Vocês não vão levar todo mundo  
**Ronaldo Dias:** talvez em preservar mais senioridade aqui com a gente e levar contexto.  
**Eduardo Maçan:** pessoal.  
**Renan Santos:** Esse é para cartão.  
**Igor Oliveira:** não.  
**Ronaldo Dias:** Por isso que nesse caso acho que o André poderia ser um nome mais interessante, porque os outros nomes que a gente citou aqui são sniors, né?  
**Marcelo Rodrigues (Marcelinho):** Так.  
**Ronaldo Dias:** Eh, então se a ideia é contexto,  
**Eduardo Maçan:** Ja.  
**Aurelio Saraiva:** Quem quem que é o André?  
**Ronaldo Dias:** o André tem André Neri,  
**Aurelio Saraiva:** André do quê?  
**Ronaldo Dias:** menino muito bom também,  
**Marcelo Rodrigues (Marcelinho):** Muito bom,  
**Ronaldo Dias:** tá gente?  
**Igor Oliveira:** M.  
**Ronaldo Dias:** Não, não tô vouentar ele não por isso,  
**Aurelio Saraiva:** Ah, tá.  
   
 

### 01:55:36

   
**Marcelo Rodrigues (Marcelinho):** muito bom  
**Ronaldo Dias:** mas é cartões.  
**Aurelio Saraiva:** Para vir pro time de novo Auto?  
**Renan Santos:** Não, de cartão.  
**Marcelo Rodrigues (Marcelinho):** de de cartões.  
**Aurelio Saraiva:** Ah,  
**Renan Santos:** De cartão.  
**Aurelio Saraiva:** tá. Do time de cartão. Ah, tá. Desculpa.  
**Marcelo Rodrigues (Marcelinho):** Ne.  
**Renan Santos:** É, é um, um dev,  
**Marcelo Rodrigues (Marcelinho):** M.  
**Aurelio Saraiva:** Tava.  
**Renan Santos:** um dev daqui que ficaria no time de cartões para ajudar lá com contexto.  
**Aurelio Saraiva:** Tá. Eh,  
**Renan Santos:** M.  
**Aurelio Saraiva:** a gente provavelmente deve deixar os mais alguns especialistas ali no time, não sei como é que vai ficar, né, mas a a gente deve trazer um outro especialista de fora do contexto de de auto paraa frente de do Wcket novo, né? E aí trazer as outras pessoas, os devenior, né, alguns deb si senior para pra estrutura com contexto de autoet, né? E aí o aí a gente tem os especialistas que estão lá,  
**Eduardo Maçan:** Ла  
**Aurelio Saraiva:** né, tirando o Marcelin que vai vir para cá, né? Eh, e aí o vai sobrar um especialista para ficar lá no contexto lá também, né, si, né?  
   
 

### A transcrição foi encerrada após 01:57:06

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr