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


###Sistema de Gestão de configuração (GCO 1)
O próprio Git foi escolhido como o sistema de gestão de configuração. É um sistema de controle de versões distribuído, Open Source e inicialmente desenvolvido para manter o Kernel do Linux.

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
13| Ferramentas de produção de software (IDEs, compiladoresadores)
 

###Baseline (GCO 3)

Uma Linha de Referência (baseline) é um conceito de Gerenciamento de Configuração de Software que ajuda a controlar as mudanças sem impedir seriamente as mudanças justificáveis.
Um item de configuração de software passou por um baseline possui as seguintes
características:
* Foi revisto formalmente e teve o acordo das partes
* Serve como base para trabalho futuro
* É armazenado em um Repositório de Itens de Configuração
* Pode ser alterado somente através de procedimentos formais de controle de mudança


###Metodologia
Descrever metodologias e políticas que serão usadas para realizar a gestão de configuração como, por exemplo, gitflow, rastreabilidade de requisitos e mudanças. É necessário descrever em detalhes os procedimentos.


###Arquitetura
Descrever ferramentas e a integração dessas para a arquitetura. 