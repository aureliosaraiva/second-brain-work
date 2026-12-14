# ð Observações  

 mai. 7, 2026

## \[Contracts\] Daily

convidado [Core Components Contracts](mailto:core-components-contracts@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA1MDdUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1vbIUUmkhYezbLZPZhcMy1P1kF0IwJhdl6xE2MYyYH4E/edit?usp=drive_web&tab=t.iy1i5wwp68qm) 

  
  

### Resumo

Revisão técnica de migrações e fluxos com foco na padronização da jornada de novos produtos.  
  
**Status de migração pendente**  
A migração da tabela signatures falhou em produção e será recriada. O recurso de invalidation do dashboard aguarda revisão final.  
  
**Ajustes no fluxo MFA**  
A equipe revisa endpoints e payloads para assegurar a compatibilidade do MFA. O redesenho do fluxo segue em implementação gradual.  
  
**Arquitetura da jornada cliente**  
A nova arquitetura foca em auto equity e servirá para produtos futuros. Nenhum contrato de cliente foi processado até o momento.

  
  

### Próximas etapas

  - \[Maicon Barbosa Fiuza\] Incluir Verificação: Adicionar verificação na API para documentação. Incluir esta verificação dentro da atividade de documentação.
  - \[Gu\] Revisar Invalidação: Olhar a invalidação do dashboard. Analisar a replicação para produção.
  - \[Natan Rodrigues De Oliveira\] Revisar Ajustes: Revisar ajustes do Watch Dog. Prosseguir com outros ajustes identificados nas implementações.

  
  

### Detalhes

  - **Status de Migração e Deploy**: Maicon Barbosa Fiuza relatou que a migração para atualizar o status da tabela \`signatures\` havia sido testada com sucesso, mas não rodou em produção, o que travou o deploy. Maicon Barbosa Fiuza planeja apagar a migração e criar uma nova para não interromper o deploy ([00:00:00](https://docs.google.com/document/d/1vbIUUmkhYezbLZPZhcMy1P1kF0IwJhdl6xE2MYyYH4E/edit?ouid=108913238464406425154#heading=h.yk6yhna0aaql)).
  - **Evoluções Pendentes e Revisões**: Maicon Barbosa Fiuza mencionou que o recurso de \`invalidation\` do dashboard foi replicado para a produção e está aguardando a revisão de 'Gu'. O recurso \`indu\` está sendo implementado para automatizar a documentação dos pontos, uma solicitação anterior de Aurélio. Natan Rodrigues De Oliveira sugeriu adicionar uma verificação à API nesta atividade de documentação ([00:06:56](https://docs.google.com/document/d/1vbIUUmkhYezbLZPZhcMy1P1kF0IwJhdl6xE2MYyYH4E/edit?ouid=108913238464406425154#heading=h.odwyujpdk7pj)).
  - **Adequação do M-F-A (Autenticação Multifator)**: Renata Dias Batista informou que conversaram sobre a adequação do MFA e que estão revisando os \*endpoints\* e \*payloads\* para garantir a compatibilidade e evitar quebras. Renata Dias Batista mencionou que adicionou e depois removeu uma parte, e está revisando cada um novamente ([00:06:56](https://docs.google.com/document/d/1vbIUUmkhYezbLZPZhcMy1P1kF0IwJhdl6xE2MYyYH4E/edit?ouid=108913238464406425154#heading=h.odwyujpdk7pj)).
  - **Redesenho do Fluxo de Trabalho**: Maicon Barbosa Fiuza confirmou que alguns itens do redesenho do fluxo subiram, com outros ainda em andamento (\*in DU\*). Natan Rodrigues De Oliveira se comprometeu a revisar o item do \*Watch Dog\* antes de avançar para outros ajustes identificados durante as implementações ([00:08:17](https://docs.google.com/document/d/1vbIUUmkhYezbLZPZhcMy1P1kF0IwJhdl6xE2MYyYH4E/edit?ouid=108913238464406425154#heading=h.vclhu1d9is0d)).
  - **Contratos de Auto Equity**: Natan Rodrigues De Oliveira questionou Renato Filippelli sobre o status dos contratos de \*auto equity\* e se algum havia chegado. Renato Filippelli respondeu que não chegou nenhum contrato de cliente ainda, e que estão revisando políticas e perfis, mas a jornada não alcançou a tela de contrato ([00:08:17](https://docs.google.com/document/d/1vbIUUmkhYezbLZPZhcMy1P1kF0IwJhdl6xE2MYyYH4E/edit?ouid=108913238464406425154#heading=h.vclhu1d9is0d)).
  - **Jornada do Cliente e Nova Arquitetura**: Renato Filippelli compartilhou um painel (\*dash\*) criado para a esteira, que detalha a jornada na nova arquitetura, atualmente focada apenas em \*auto equity\*. O objetivo é que essa arquitetura sirva para todos os produtos futuros. Renato Filippelli explicou que a jornada inclui a autorização inicial e a verificação de políticas, mas ainda não atingiu o ponto de \*contract onboard\* onde a API é chamada para o \*onboard\* em BSP ([00:09:25](https://docs.google.com/document/d/1vbIUUmkhYezbLZPZhcMy1P1kF0IwJhdl6xE2MYyYH4E/edit?ouid=108913238464406425154#heading=h.ci7tnqpxu9k8)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Yjyn1gNMqATlziWu8ERGDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 7 de mai. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Renato Filippelli:** Tudo bom?  
**Natan Rodrigues De Oliveira:** E Renato bom certinho,  
**Renato Filippelli:** Beleza.  
**Natan Rodrigues De Oliveira:** mano. M.  
**Renato Filippelli:** Ho. О.  
**Natan Rodrigues De Oliveira:** О. Mael, a a tua migration é sobre o quê,  
**Maicon Barbosa Fiuza:** Opa, cara.  
**Natan Rodrigues De Oliveira:** cara?  
**Maicon Barbosa Fiuza:** É aquela para atualizar o status lá daquela tabela signatures. Aí eu tinha testado, ela deu bom,  
**Natan Rodrigues De Oliveira:** Uhum.  
**Maicon Barbosa Fiuza:** mas a pro vi lá que ela não rodou. Aí tá, travou o de vou apagar ela, depois eu entro uma outra só para não travar o esse deploy aqui.  
**Renata Dias Batista:** Bom dia, gente.  
**Maicon Barbosa Fiuza:** Bom  
**Natan Rodrigues De Oliveira:** Bom dia,  
**Renato Filippelli:** Bom dia, Ja.  
**Maicon Barbosa Fiuza:** dia,  
**Natan Rodrigues De Oliveira:** Ja. Ou bora lá então. Acho que o Gui não vai conseguir entrar. Alguém compartil hoje?  
**Maicon Barbosa Fiuza:** Posso mandar aqui só um segundo? Boa. Começar aqui no pequenas evoluções.  
   
 

### 00:06:56

   
**Maicon Barbosa Fiuza:** Tem esse invalidation que é do dashboard. Eu repliquei ele paraa produção. Agora eu mandei o link aqui também. Aí eu tô esperando o Gu dar uma olhada nesse cara aqui. Tem esse indu que é de deixar a documentação dos pontos de forma automática. Essa é uma solicitação que o Aurélio tinha feito pra gente um tempo atrás ali, que é para deixar do jeito que tá o rap de person, por exemplo. Aí eu tô implementando esse cara. Aí o Natan até deixou um uma sugestão aqui da gente colocar uma verificação na PAI ali também essa parte de doc. Aí eu vou deixar colocar dentro dessa atividade também. Esse cara da adequação do MF tá em pular ele implementarame sign com Renato.  
**Renata Dias Batista:** Eh, esse aí a gente conversou ontem, eh, e aí eu tô voltando ali conferindo os ends, os payloads de cada um para poder garantir que vai tá igual, que não vai quebrar nada. Eu tinha adicionado, depois eu acabei tirando. Aí eu tô voltando de novo cada um.  
**Maicon Barbosa Fiuza:** Esse daqui acho que ele vai depois deste, né?  
   
 

### 00:08:17

   
**Maicon Barbosa Fiuza:** Tem o redesenho do fluxo. Subiu alguns já, né? Tem outros aqui em DU.  
**Natan Rodrigues De Oliveira:** Boa. Subiram alguns. Eh, eu vou revisar aquele ali do Watch Dog e aí eu vou partir pros outros que foram foram ajustes que eu que eu notei que precisavam ser feitos ao longo aí da das implementações. E aí eu vou fazê-los depois que eu puxar esse do Watch Dog, tá?  
**Maicon Barbosa Fiuza:** Perfeito, mano. Ai, sem época aqui já foi, né? Esse tempo já de quadro. Acho que é isso,  
**Natan Rodrigues De Oliveira:** Beleza. Ô Renato, aproveitando que tu tá aqui, eh,  
**Maicon Barbosa Fiuza:** gente.  
**Natan Rodrigues De Oliveira:** como é que estão os contratos de autoecity? Eles estão chegando aqui? Já chegou algum?  
**Renato Filippelli:** zero. A gente ainda não conseguiu um cliente bom ali.  
**Natan Rodrigues De Oliveira:** Zero.  
**Renato Filippelli:** a gente tá revisando algumas políticas, algumas alguns perfis, mas a gente não passou ainda, não chegou na na tela de contrato.  
   
 

### 00:09:25

   
**Natan Rodrigues De Oliveira:** Tá beleza. Fechou.  
**Renato Filippelli:** Eh, até para compartilhar tem um data, eu vou mostrar um dash que a gente criou da da esteira, só para vocês terem uma ideia. Deixa eu aproveitar, pera aí. Aqui é a jornada que a gente tá construindo na nova arquitetura, né? Por enquanto a gente tem só auto equity, mas a ideia é que sirva para todos os produtos que a gente for incluindo nessa  
**Natan Rodrigues De Oliveira:** M.  
**Renato Filippelli:** arquitetura. Eh, trazendo aqui, tem cada step de fato que acontece na jornada, né? Então tem o Bassin Autorization, algumas políticas, algumas informações que o cliente digita em tela e a gente não chegou ainda em contract onboard, que é justamente quando a gente chama a PI eh para fazer o onboard em BSP.  
**Natan Rodrigues De Oliveira:** Ja,  
**Renato Filippelli:** Só para compartilhar com vocês.  
**Natan Rodrigues De Oliveira:** não pode de.  
**Renato Filippelli:** Eu vou tô mandando o link aqui.  
**Natan Rodrigues De Oliveira:** Vou até salvar aqui. Valeu,  
**Renato Filippelli:** É isso.  
**Natan Rodrigues De Oliveira:** mano.  
**Renato Filippelli:** Assim que chegar vocês vão ficar sabendo por bem ou por mal.  
**Natan Rodrigues De Oliveira:** Espera que por mim. Ah, Ftech, né? Tem.  
**Renato Filippelli:** Oi. É Fintec.  
**Natan Rodrigues De Oliveira:** Beleza, gente, é isso. Então, bom trabalho para vocês. Bom dia.  
**Renato Filippelli:** Valeu,  
**Natan Rodrigues De Oliveira:** Valeu,  
**Erika Miwa Takahama:** Olha o pessoal.  
**Renata Dias Batista:** Cadê gente?  
**Erika Miwa Takahama:** No.  
   
 

### A transcrição foi encerrada após 00:11:31

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr