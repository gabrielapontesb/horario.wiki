### Propósito

O propósito do processo Gestão de Requisitos, como o nome informa, é gerenciar os requisitos do produto e dos componentes do produto do projeto, além identificar inconsistências entre os requisitos, os planos do projeto e os produtos de trabalho do projeto. 

### Resultados esperados

Esse tópico encontra-se no nível G do padrão MPS.BR, parcialmente gerenciado, possuindo os seguintes resultados esperados:
* **GRE 1.** O entendimento dos requisitos é obtido junto aos fornecedores
de requisitos;
* **GRE 2.** Os requisitos são avaliados com base em critérios objetivos e um
comprometimento da equipe técnica com estes requisitos é obtido;
* **GRE 3.** A rastreabilidade bidirecional entre os requisitos e os produtos de
trabalho é estabelecida e mantida;
* **GRE 4.** Revisões em planos e produtos de trabalho do projeto são realizadas
visando identificar e corrigir inconsistências em relação aos requisitos;
* **GRE 5.** Mudanças nos requisitos são gerenciadas ao longo do projeto. 


### 1. Contextualização e apresentação da necessidade do projeto

_Scheduling_, como é conhecido o problema de alocação de recursos em espaço de tempo, engloba um amplo contexto, nas mais diversas áreas. O UCTTP Problem, do inglês University _Course Timetabling Problem_ é um desses ramos e está inserido dentro deste primeiro. A ilustração a seguir mostra o diagrama e a hierarquia entre os dois problemas:

![](https://github.com/gabrielapontesb/horario/blob/master/Documents/diagram.jpg)

_Timetabling_ pode ser entendido como o processo de montar grades de horário, no caso deste trabalho, em Instituições de Ensino. Como um processo frequente, a criação dessa grade precisa ser feita geralmente a cada semestre e exige tempo e esforço de diretores e coordenadores. A alocação de todos os eventos em espaços de tempo e salas, realizada pelas Universidades, considera uma lista de restrições denominadas _hard and soft constraints_. As primeiras, são restrições obrigatórias inseridas pelo usuário: um professor não pode dar aula em duas salas ao mesmo tempo, ou, a capacidade das salas de aula tem que ser proporcional ao número de estudantes matriculados. Já as outras, são restrições desejáveis e não precisam ser necessariamente atendidas, mas, a quantidade de restrições desejáveis que conseguirmos atender implica diretamente na qualidade do software. São exemplos desse tipo: Um professor pode requerer uma sala especial para determinado curso, ou, o intervalo do lanche é de 9:00 a 9:20 ou 9:20 a 9:40, normalmente.

Além de demandar tempo e esforço, como dito acima, a necessidade do projeto também vem do fato de que os softwares existentes hoje em dia, e que auxiliam na montagem de uma grade, não são gratuitos. O propósito deste trabalho é disponibilizar gratuitamente um sistema web que não só resolva a criação do horário, mas considere nesse processo os fatores obrigatórios, relevantes e eventuais desejos dos envolvidos na atividade educacional. A maior preocupação é com o bem-estar de todos os afetados direta ou indiretamente pela grade de horário da Instituição, sejam alunos, professores, coordenadores ou diretores. Assim, a intenção deste trabalho resulta, enfim, em utilizar a tecnologia para preservar o ambiente educacional e contribuir também para que ele se dê da melhor forma possível. 


### 2. Especificação dos requisitos e regras de negócio, utilizando histórias de usuário


Classificação do requisito | Título
---------------------------|---------
RF (Funcional) | Como um usuário, quero fazer login no site
RF | Como um usuário, quero me cadastrar no site
RF | Como um usuário, quero cadastrar, atualizar e remover professores
RF | Como um usuário, quero cadastrar, atualizar e remover matérias
RF | Como um usuário, quero cadastrar, atualizar e remover slots de tempo
RF | Como um usuário, quero cadastrar, atualizar e remover restrições
RF | Como um usuário, quero cadastrar, atualizar e remover salas
RF | Como um usuário, quero cadastrar, atualizar e remover laboratórios
RF | Como um usuário, quero que todas as restrições sejam atendidas
RF | Como um usuário, quero que a grade não dê conflitos
RF | Como um usuário, quero iniciar uma aplicação na última edição
RNF (Não-funcional) | Como um usuário, quero que seja um sistema web para não ocupar espaço em disco
RNF | Como um usuário, quero que o site não trave
RNF | Como um usuário, quero que o site seja seguro
RNF | Como um usuário, quero uma interface simples e amigável
RN (Regra de negócio) | O sitema é gratuito
RN | O sistema deve funcionar 24h
RN | O suporte deverá ser feito pelo telefone ou por email
RN | Um usuário pode montar quantas grades de horário quiser


### 3. Diagramas para exemplificar o domínio


### 4. Rastreabilidade de requisitos

*Termo de abertura*

####Matriz de rastreabilidade entre requisitos e entidades

ID | Requisito | Descrição | Prioridade | Status
---|-----------|-----------|------------|--------
1 | balbala | balballba | alta | em andamento


####Matriz de rastreabilidade entre requisitos funcionais e não-funcionais