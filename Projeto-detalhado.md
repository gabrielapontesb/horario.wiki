##Diagramas para exemplificar a solução
 pode ser utilizado a linguagem UML.
##Personas: 
Para este projeto, selecionamos três papéis principais, que acreditamos serem os mais interessados e envolvidos pelo sistema.
São eles, o papel do coordenador de curso, que precisa gerar o quadro de horários dos semestres, o papel do professor, que precisa de alocações adequadas à seus horários, e o aluno, que gosta de se planejar antes do período de matrícula para, quem sabe, discutir eventuais mudanças. 

Vamos às personas:
![Personas](https://github.com/gabrielapontesb/horario/blob/a4a61b386a0220c4e777e2415c4a007a456a7ee6/Documents/Personas.png)

##Definição da arquitetura de software (e.g., arquitetura de camadas): 
justificar a decisão
##Descrição da tecnologia utilizada: 
O sistema Grade Escolar será de uso gratuito, sendo assim, apenas ferramentas gratuitas foram escolhidas para utilização durante o desenvolvimento.

|         Tecnologia          |               Tipo                |         Justificativa        |
| :-------------------------: |:---------------------------------:| :----------------------------|
| Java      | Linguagem de Programação | É uma linguagem de maior domínio do grupo e será objeto de estudo em outra disciplina |
| JSF | Framework de aplicação web | Ferramenta para construção de interfaces com usuário baseadas em componentes para aplicações web |
| PostgreSQL      | Banco de dados relacional   |  O trabalho requer utilização de armazenamento robusto de dados.                                    PostgreSQL, é uma ferramenta que já temos conhecimento e fácil de trabalhar com java |
| PgAdmin 3 | SGBD | Sistema de gerencimento de banco de dados, para tornar mais visual e simples o gerenciamento do banco de dados |
| Hibernate | Framework ORM | Ferramenta para gerenciar o acesso ao banco pelo sistema, tornando as chamadas e operações mais objetivas |
| Drools | Framework para gerenciar regras de negócio | Como este sistema deverá atender às restrições de horário de professores e instituições, o framework Drools será utilizado para facilitar o atendimento à estas regras |
| OptaPlanner | Framework para satisfazer restrições | Utilizado em conjunto com o Drools, essa ferramenta auxilia no planejamento de recursos do negócio, para atender às escalas de trabalho e reserva de salas |
| Apache Tomcat 9 |Servidor de aplicação|Como este será um sistema web, é necessário a utilização de um servidor de aplicação. Sendo assim, optamos por utilizar o Apache Tomcat, que é um servidor leve e de fácil gerenciamento|
| Bootstrap | Framework CSS | Ferramenta para facilitar a construção de web site com layout amigável e responsivo |
| GitHub | Sistema web para controle de versões | Ferramenta para gerenciar o versionamento de código, armazenar documentos do projeto e apresentar o relatório |
| Slack | Plataforma web para comunicação de grupo | Ferramenta web para comunicação do projeto, que permite integração com diversas aplicações relacionadas ao gerenciamento de projeto |
| Taiga | Plataforma web para gerenciar backlog | Ferramenta web para gerenciamento de atividades a serem realizadas, divisão de tarefas entre os membros e acompanhamento por sprints |

##Telas do sistema: 
explicações detalhadas do seu funcionamento e relação com as funcionalidades.
##Descrição dos padrões de projeto utilizados: 
 justificativa da utilização do padrão e não utilização;