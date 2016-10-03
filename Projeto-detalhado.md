##Personas: 
Para este projeto, selecionamos três papéis principais, que acreditamos serem os mais interessados e envolvidos pelo sistema.
São eles, o papel do coordenador de curso, que precisa gerar o quadro de horários dos semestres, o papel do professor, que precisa de alocações adequadas à seus horários, e o aluno, que gosta de se planejar antes do período de matrícula para, quem sabe, discutir eventuais mudanças. 

Vamos às personas:
![Personas](https://github.com/gabrielapontesb/horario/blob/a4a61b386a0220c4e777e2415c4a007a456a7ee6/Documents/Personas.png)

##Definição da arquitetura de software (e.g., arquitetura de camadas): 

Para este projeto será utilizado o padrão arquitetural MVC (Model-View-Controller) por ser um sistema de interface interativa, ou seja, dominado por interações com agentes externos, os usuários. Como os agentes externos são independentes do sistema, este não pode controlá-los, ainda que possa solicitar respostas deles. Para sistemas desta natureza, recomenda-se isolar as classes de interface das classes de aplicação. Temos então, a primeira divisão em camadas, que é a camada de interface com usuário. 

Além disso, temos o fato deste ser um sistema baseado em regras, que vai atuar provendo uma escala de alocações que será restringida pelas limitações de professores e salas de aula, tendo que contornar estes obstáculos. Sendo assim, é necessário prover uma base de conhecimento de regras a serem atendidas, diretamente relacionada com o domínio do problema. Aqui temos a camada de modelo, que além de guardar as informações gerais de cadastro, precisa armazenar as restrições definidas.

E por fim, temos a camada de controle, que será responsável por gerenciar o acesso à base de dados e fornecer as informações ao usuário na interface. 

A arquitetura a ser seguida no software é a seguinte:

![arquitetura](https://github.com/gabrielapontesb/horario/blob/master/Documents/arquitetura-software.png)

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
Nesta seção serão apresentados os protótipos das telas do sistema, vamos a eles.
![Home](https://github.com/gabrielapontesb/horario/blob/master/Telas/Home%20Page.png)

Esta é a tela inicial, onde temos uma breve descrição do sistema e os botões para cadastrar ou fazer login, que irão redirecionar para as telas a seguir:

Login

![Login](https://github.com/gabrielapontesb/horario/blob/master/Telas/Tela%20Login.png)

Cadastro

![Cadastro](https://github.com/gabrielapontesb/horario/blob/master/Telas/Tela%20Cadastro.png)

Após entrar no sistema, o usuário será redirecionado para o painel de acordo com seu tipo de conta.
Por exemplo, para o coordenador, o painel será o seguinte:

![Coord](https://github.com/gabrielapontesb/horario/blob/master/Telas/Land%20Page%20Coordenador.png)

Aqui ele é responsável por cadastrar as disciplinas e professores, ex:

![coord disc](https://github.com/gabrielapontesb/horario/blob/master/Telas/Land%20Page%20Coordenador%20(Cadastrando%20Disciplina).png)

Bem como adicionar as restrições de cada professor, de maneira bem simples e prática:

![coord restricao](https://github.com/gabrielapontesb/horario/blob/master/Telas/Land%20Page%20Coordenador%20(Cadastrando%20restri%C3%A7%C3%B5es).png)

Por fim, a funcionalidade principal, em que o coordenador gera a grade de horários:

![coord grade](https://github.com/gabrielapontesb/horario/blob/master/Telas/Land%20Page%20Coordenador%20(Quadro%20de%20Hor%C3%A1rios).png)

Caso o tipo de usuário seja um aluno, deverá ver a seguinte tela:

![Land Page Aluno](https://github.com/gabrielapontesb/horario/blob/master/Telas/Land%20Page%20Aluno.png)

Então, o aluno pode escolher as matérias em que gostaria de se matricular, da grade já gerada pelo coordenador:

![Aluno Disciplina](https://github.com/gabrielapontesb/horario/blob/master/Telas/Land%20Page%20Aluno%20(Cadastrando%20Disciplina).png)

E assim, obter uma prévia do seu horário para aquele semestre:

![Aluno horario](https://github.com/gabrielapontesb/horario/blob/master/Telas/Land%20Page%20Aluno%20(Quadro%20de%20Hor%C3%A1rios).png)

Este seção apresentou algumas das telas do sistema, mostrando as funcionalidades mais diversas e abstraindo muitas telas de cadastro.

##Descrição dos padrões de projeto a serem utilizados: 
Padrões de projetos que serão implementados:

* Data Access Object (DAO) - A implementação do padrão DAO será feita para isolar as operações de acesso
aos dados da aplicação, definir as operações a serem implementadas em uma classe concreta e realizar o acesso ao armazenamento de dados.

* Composite - Teremos no projeto a utilização de objetos do mesmo tipo (subclasses) em uma estrutura hierárquica, como por exemplo, Pessoa, Aluno e Professor. Com esse padrão poderemos nos referir a esses objetos como Pessoa.

* Singleton - É necessário garantir que o acesso de uma conta seja único, principalmente para usuários com papel de coordenador, para garantir a integridade dos dados. Sendo assim, esse padrão vai verificar se, ao fazer login, uma instância daquele objeto está logada.

* Observer - Com este padrão vamos garantir que os professores sejam notificados sempre que houver mudanças nas suas escalas de aulas.

##Diagramas para exemplificar a solução

Para exemplificar uma solução abstraída para o sistema proposto, apresentamos o seuginte diagrama:

![solucao](https://github.com/gabrielapontesb/horario/blob/master/Documents/DiagramaSolucao.png)