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


### 2. Especificação dos requisitos e regras de negócio, utilizando histórias de usuário (GRE 1)

####Funcionais

* Como um usuário, quero fazer login no site
* Como um usuário, quero me cadastrar no site
* Como um usuário, quero cadastrar, atualizar e remover professores
* Como um usuário, quero cadastrar, atualizar e remover matérias
* Como um usuário, quero cadastrar, atualizar e remover slots de tempo
* Como um usuário, quero cadastrar, atualizar e remover restrições
* Como um usuário, quero cadastrar, atualizar e remover salas
* Como um usuário, quero cadastrar, atualizar e remover laboratórios
* Como um usuário, quero que todas as restrições sejam atendidas
* Como um usuário, quero que a grade não dê conflitos


####Não-Funcionais
* Como um usuário, quero que seja um sistema web para não ocupar espaço em disco
* Como um usuário, quero que o site não trave
* Como um usuário, quero que o site seja seguro
* Como um usuário, quero uma interface simples e amigável

####Regras de negócio
* O sitema é gratuito
* O sistema deve funcionar 24h
* O suporte deverá ser feito pelo telefone
* Um usuário pode montar quantas grades de horário quiser


### 3. Diagramas para exemplificar o domínio (GRE 2)

#### Diagrama de classes
![](https://github.com/gabrielapontesb/horario/blob/master/Documents/diagrama_dominio-v2.jpg)


#### Diagrama de casos de uso
![](https://github.com/gabrielapontesb/horario/blob/master/Documents/casodeuso.jpg)

### 4. Rastreabilidade de requisitos (GRE 3)

####Matriz de rastreabilidade entre requisitos e entidades geradas no processo de desenvolvimento

ID | Classificação | Requisito | Prioridade | Status
---|---------------|-----------|------------|--------
1 | RF | Como um usuário, quero fazer login no site | Alta | Em andamento
2 | RF | Como um usuário, quero me cadastrar no site | Alta | Em andamento
3 | RF | Como um usuário, quero cadastrar, atualizar e remover professores | Alta | Aprovado
4 | RF | Como um usuário, quero cadastrar, atualizar e remover matérias | Alta | Aprovado
5 | RF | Como um usuário, quero cadastrar, atualizar e remover slots de tempo | Alta | Aprovado
6 | RF | Como um usuário, quero cadastrar, atualizar e remover restrições | Alta | Aprovado
7 | RF | Como um usuário, quero cadastrar, atualizar e remover salas | Alta | Aprovado
8 | RF | Como um usuário, quero cadastrar, atualizar e remover laboratórios | Alta | Aprovado
9 | RF | Como um usuário, quero que todas as restrições sejam atendidas | Média | Aprovado
10 | RF | Como um usuário, quero que a grade não dê conflitos | Alta | Aguardando aprovação
11 | RNF | Como um usuário, quero que seja um sistema web para não ocupar espaço em disco | Média | Aguardando aprovação
12 | RNF | Como um usuário, quero que o site não trave | Baixa | Aguardando aprovação
13 | RNF | Como um usuário, quero que o site seja seguro | Baixa | Aguardando aprovação
14 | RNF | Como um usuário, quero uma interface simples e amigável | Baixa | Aguardando aprovação


####Matriz de rastreabilidade entre requisitos funcionais e não-funcionais

|        | **RNF 1 - Sistema web** | **RNF 2 - Site sem travar**  | **RNF 3 - Site seguro**  | **RNF 4 - Interface simples e amigável**  
|--------|---------|---------|---------|---------
**RF 1 - Fazer login no site**  |       |         | x       | x        
**RF 2 - Cadastrar no site** |       |         | x       | x
**RF 3 - Cadastrar, atualizar e remover professores**  |       |    x     |         | x       
**RF 4 - Cadastrar, atualizar e remover matérias**  |       |    x     |         | x        
**RF 5 - Cadastrar, atualizar e remover slots de tempo**  |       |    x     |         |x         
**RF 6 - Cadastrar, atualizar e remover restrições**  |       |    x     |         | x        
**RF 7 - Cadastrar, atualizar e remover salas**  |       |   x      |         |  x       
**RF 8 - Cadastrar, atualizar e remover laboratórios**  |       |    x     |         |  x       
**RF 9 - Atender à todas as restrições**  |       |         |         |        
**RF 10 - Não permitir conflitos na grade** |       |         |         |            


### 5. Revisões em planos e produtos de trabalho do projeto (GRE 4)
Descrição | Periodicidade | Responsável | Prioridade 
----------|---------------|-------------|------------
Verificar alteração de requisitos | Semanal   | Michelle | Alta
Verificar alteração nos diagramas | Semanal   | Gabriela | Média
Verificar alteração de prazos     | Semanal   | Mateus   | Alta
Manutenção dos documentos         | Quinzenal | Mateus   | Baixa
Revisão das tarefas diárias       | Diária    | Michelle | Alta


### 6. Mudanças nos requisitos (GRE 5)

####Controle de modificações
ID | Requisito | Modificação | Prioridade | Solicitante | Status | Data 
---|-----------|-------------|------------|-------------|--------|-------
11 | Como um usuário, quero iniciar uma aplicação na última edição | Inclusão de um novo requisito| alta | Gabriela | em andamento | 30/09/16
14 | Como um usuário, quero uma interface simples, amigável e leve | Inclusão do requisito leve | média | Michelle | esperando aprovação | 01/10/16
17 | O suporte deverá ser feito pelo telefone ou email | Inclusão do requisito suporte por email | baixa | Mateus | aprovado | 01/10/16