###Propósito

O propósito do processo Gerência de Configuração é estabelecer e manter a integridade de todos os produtos de trabalho de um processo ou projeto e disponibilizá-los a todos os envolvidos. 

###Resultados esperados

Esse tópico encontra-se no nível F do padrão MPS.BR, gerenciado, possuindo os seguintes resultados esperados:

* **GCO 1.** Um Sistema de Gerência de Configuração é estabelecido e mantido;
* **GCO 2.** Os itens de configuração são identificados com base em critérios estabelecidos;
* **GCO 3.** Os itens de configuração sujeitos a um controle formal são colocados sob baseline;
* **GCO 4.** A situação dos itens de configuração e das baselines é registrada ao longo do tempo e disponibilizada;
* **GCO 5.** Modificações em itens de configuração são controladas;
* **GCO 6.** O armazenamento, o manuseio e a liberação de itens de configuração e baselines são controlados;
* **GCO 7.** Auditorias de configuração são realizadas objetivamente para assegurar que as baselines e os itens de configuração estejam íntegros, completos e consistentes. 


###Sistema de Gestão de Configuração (GCO 1)
Sob a perspectiva de desenvolvimento, a Gerência de Configuração de Software abrange três sistemas principais:

* O **sistema de controle de versões** permite que os artefatos sob Gerência de Configuração evoluam de forma distribuída, concorrente e disciplinada, evitando perdas ou sobreposições durante o desenvolvimento e a manutenção do artefato. 

* O **sistema de controle de modificações** armazena todas as informações geradas durante o andamento das solicitações de modificação e relata essas informações aos participantes interessados e autorizados.

* O **sistema de gerenciamento de construção** automatiza o processo de transformação dos diversos artefatos do software que compõem um projeto em um sistema executável propriamente dito. Este processo é nomeado construção do software que, por exemplo, testa e empacota a aplicação java como um arquivo jar. Este processo ocorre de forma aderente às normas, procedimentos, políticas e padrões definidos para o projeto. 

Visto isso, concluímos que o Git permite que a equipe desenvolva o projeto de forma concorrente, evitando perdas, além de armazenar todas as modificações dos participantes. Por isso, ele foi escolhido e atende aos dois primeiros sistemas descritos acima: o de controle de versões e o de modificações. Para uma melhor gerência de configuração, aliado ao Git, foi escolhida a ferramenta Slack, sendo que toda modificação feita é automaticamente enviada a todos os membros da equipe.

Já para o sistema de gerenciamento de construção será utilizado o Apache Ant, uma ferramenta para automação de compilação na costrução do software.

###Itens de configuração - IC (GCO 2)

É qualquer componente que necessita ser configurado com o objetivo de se entregar um serviço de TI.

ID | Descrição |
---|------------
1 | Especificação do Sistema
2 | Especificação de Requisitos do Software
3 | Especificação do Projeto
4 | Descrição do Projeto de Interface
5 | Descrição dos Objetos 
6 | Funções e procedimentos
7 | Casos de Testes e Resultados Registrados
8 | Manuais Operacionais e de Instalação
9 | Descrição do Banco de Dados
10| Manual do Usuário
11| Documentos de Mundança e Manutenção
12| Relatórios de problemas de software
13| Ferramentas de produção de software (IDEs, compiladores)
 

###Baseline (GCO 3 e GCO 4)

Uma Linha de Referência (baseline) é um conceito de Gerenciamento de Configuração de Software que ajuda a controlar as mudanças sem impedir seriamente as mudanças justificáveis.
Um item de configuração de software que passou por um baseline possui as seguintes
características:
* Foi revisto formalmente e teve o acordo das partes
* Serve como base para trabalho futuro
* É armazenado em um Repositório de Itens de Configuração
* Pode ser alterado somente através de procedimentos formais de controle de mudança

A figura abaixo representa a baseline criada ao final da fase de codificação, considerando quatro itens de configuração. Cada item de configuração apresenta seu respectivo histórico de versões no repositório.

![](https://github.com/gabrielapontesb/horario/blob/master/Documents/baseline.png)

Com a criação e disponibilização da baseline para todos os usuários, é possível acompanhar o status de todos os itens de configuração, cumprindo também o requisito da GCO 4.


###Modificações em itens de configuração (CGO 5 e GCO 6)

As modificações de itens de configuração, assim como as modificações de requisitos, também devem ser controladas. Esse controle segue a tabela a seguir:

ID |Tipo | Modificação | Prioridade | Solicitante | Status | Data
---|-----|-------------|------------|-------------|--------|-------
14 |Inclusão | Diagrama de sequência | Alta | Michelle | Aprovado | 02/10/2016
15 |Inclusão | Manual do usuário | Média | Mateus | Aprovado | 02/10/2016
11 |Modificação | Relatórios de problemas de software e soluções | Baixa | Gabriela | Esperando aprovação | 30/09/2016


###Auditorias de configuração (GCO 7)

Para garantir que os itens de configuração estejam sempre íntegros, as auditorias serão realizadas semanalmente por um membro especialista da equipe em gestão de configuração. Elas deverão sofrer as seguintes avaliações:
* O IC é relevante/necessário para a entrega do serviço?
* O IC é mensurável, tem escopo definido e é possível de ser feito?
* O IC pode ser feito dentro do prazo?
* O IC não prejudica outros itens?
* O IC não impacta drasticamente no custo do projeto?
* O IC é algo que agregará valor ao produto?

Caso todas essas perguntas sejam positivas, a auditoria sucede e garante que um novo item de configuração ou uma mudança poderá ser feita, garantindo a qualidade do serviço.

###Metodologia
Para organizar as versões do trabalho termos 3 Branchs:
* Branch Master: Que contém o código em nível de produção. É o código mais maduro, que já foi testado e está funcionando corretamente
* Branch de desenvolvimento: contém códigos que estão em nível de desenvolvimento para serem implantados.
* Branches local: São branches para o desenvolvimento de recursos novos do projeto.

A Branch Master contém o código da última entrega, que já foi testado e está funcionando corretamente. Quando um sprint começa, é feito o clone da Master para a Branch de desenvolvimento, onde as tarefa descritas no Sprint serão desenvolvidas.

Cada desenvolvedor terá uma tarefa registrada no Taiga com um número associado a ela e, para começar a desenvolver sua tarefa, terá que baixar as atualização da Branch de desenvolvimento para sua branch local (pull) e começar a desenvolver nela.

Quando terminar, é necessário fazer um commit, contendo uma descrição do que foi feito e número da tarefa (dev01-descição), dar um pull para garantir que tenha a versão atualizada e adicionar sua mudanças na branch de desenvolvimento (push). Por fim, quando todas as tarefa do sprint tiverem terminadas e testadas, serão adicionadas na branch Master.  

###Arquitetura
Conforme foi descrito na parte de Projeto detalhado, faremos a utilização de várias ferramentas diferentes para integrar as tarefas do projeto e auxiliar nossa produtividade. Nesse contexto, o projeto gira em torno principalmente do Git, que contém o repositório com versionamento de arquivos e as Wikis de relatório, e Slack, que provê integração com várias outras aplicações que também serão utilizadas, como o Travis.

![slack_git](https://github.com/gabrielapontesb/horario/blob/master/Documents/slack%2Bgit.jpg)

Como podemos ver acima, as mudanças no github são enviadas na hora para que todos os membros do slack fiquem sabendo.

![](https://github.com/gabrielapontesb/horario/blob/master/Documents/slack.png) 

As [Tecnologias para utilização](https://github.com/gabrielapontesb/horario/wiki/Projeto-detalhado#descri%C3%A7%C3%A3o-da-tecnologia-utilizada) estão aprofundadas no Projeto Detalhado.