# Modelo de dados

## Permissões

As Permissões existentes no sistema deverão ser registradas em uma tabela fixa. (Não gerenciável)

Opções:
* Admin
* Professor
* Aluno

Modelo:
* ID
* Nome


## Sistema de Usuários

Descrição: Gerenciamento de Usuários (criação, edição e deleção).

Quem gerencia?
* Se Professor ou Admin: Admin.
* Se Aluno: Professor ou Admin.

Modelo:
* ID
* Nome
* Email
* Matrícula
* Cpf
* Telefone
* Senha
* Permissão

Relacionamentos:
* Pode pertencer à 1 ou mais Grupo.
* Pode pertencer à 1 mais Disciplina.
* Terá 1 ou mais Respostas à Tarefas.
* Terá 1 ou mais Notas.
* Terá 1 ou mais postagem em 1 ou mais Fóruns.
* Poderá fazer parte de uma ou mais Permissão.


Comportamentos:

**Todos:**
* Uma vez relacionado à uma disciplina, o mesmo não poderá ser excluído.
* Durante o login, deverá informar com qual permissão será logado, assumindo as capacidades relacionadas à essa permissão.

**Aluno:**
* Só receberá convite para disciplinas as quais for relacionado.
* O aluno só poderá visualizar as disciplinas relacionadas à ele.
* O Aluno só poderá editar/realizar Tarefas abertas.
* O Aluno só poderá visualizar status de sua própria tarefa.
* Será capaz de criar Grupos.


**Professor:**
* Será capaz de criar Disciplina, Tarefas, Grupos.

**Admin:**
* Poderá acessar qualquer funcionalidade do sistema.



## Sistema de Grupo

Quem gerencia?
* Qualquer usuário pode criar um grupo.

Relacionamentos:
* Pode ter 1 ou mais Usuários
* Terá um Criador

Descrição:
* Grupo deverá agrupar usuários para usos diversos em benefício de seu criador. Ex: exportar alunos de um grupo para um turma criada.


## Sistema Período Letivo


Quem gerencia?
* Admin.

Modelo:
* ID
* Nome
* Data de início
* Data de expiração

Relacionamentos:
* Um ou mais Turmas relacionadas.
* Terá um Usuário criador.

Comportamento:
* Apenas usuário Admin pode criar período letivo.
* Uma vez criado, o período estará disponível para professores relacioná-lo à suas respectivas disciplinas.


## Sistema Disciplina

Quem gerencia?
* Admin ou Professor

Modelo:
* ID
* Nome
* Descrição
* Capa

Relacionamento:
* Terá 1 ou mais Professores relacionados.
* Terá uma ou mais Turmas.

Comportamento:
* Disciplina estará disponível para ser relacionadas à turmas
* Uma vez relacionada à uma Turma, a disciplina não poderá ser Excluída.



## Sistema de Turma

Quem gerencia?
* Admin ou Professor

Relacionamento:
* Terá uma ou mais Unidades.
* Terá zero ou mais Tutores (Alunos ou Professores).
* Terá 1 ou mais Alunos.
* Pertencerá à um período letivo.
* Pertencerá à uma Disciplina.
* Pertencerá a um Professor pertencente à mesma disciplina.

Modelo:
* ID
* Título
* Descrição
* Data de Entrada
* Data de Expiração

Comportamento:
* Um tutor não poderá ser um aluno da mesma turma.
* Poderá ser clonada, para facilitar o processo de criação.
* A clonagem não contemplará as interações de Alunos.
* Poderá exportar alunos de um Grupo ou mais previamente criados.
* Após ter interações de alunos, a mesma não poderá ser excluída.
* Uma vez arquivada, a mesma não poderá ser alterada/editada.
* Uma vez arquiva, a mesma só estará disponível via filtros avançados.


## Sistema Unidades

Quem gerencia?
* Admin ou Professor

Modelo:
* ID
* Nome
* Descrição
* Status
* Data de Entrada
* Data de Expiração

Relacionamento:
* Terá 1 ou mais Entidades (Atividades, Fóruns, Conteúdos, etc).
* Pertencerá à uma Turma.



Comportamento:
* Após ter interações de alunos, a mesma não poderá ser excluída.
* Uma vez arquivada, a mesma não poderá ser alterada/editada.
* Status se refere ao progresso do Aluno dentro desta Unidade.



## Sistema Entidades 

Quem Gerencia?
* Admin ou Professor

Modelo:
* ID.
* Título.
* Descrição.
* Tipo (Atividade, Fórum, Conteúdo) *Entidades adicionais poderão ser criadas posteriormente
* Data de Entrada.
* Data de Expiração.
* Status.

Relacionamento:
* Pertencerá à uma Unidade.
* Conterá Tipos específicos de entidades (Atividade, Fórum ou Conteúdo)

Comportamento:
* Após ter interações de alunos, a mesma não poderá ser excluída.
* Antes ou depois do range de datas não poderá ter respostas entregues.
* Alunos ou Sistema poderá indicar o status como ‘feito’.
* Entidade do tipo Conteúdo poderá pertencer a mais de um Período.
* Entidade pertencentes à mais de um período não poderá ser editado. Caso necessário customização, a mesma deverá ser clonada.


## Entidade Atividade

Quem Gerencia?
* Admin ou Professor

Modelo
* ID
* Enunciado


Relacionamentos
* Terá Respostas
* Pertencerá à uma Unidade

## Resposta da Atividade

Quem Gerencia?
* Os Alunos

Modelo
* ID
* Resposta (Texto, Arquivo, Google Apps)
* Criador
* Data de Entrega
* Nota
* Status

Comportamento:
* Ela só será disponibilizada pro aluno, quando a entidade pai entrar no range de data configurada.
* A atividade poderá ser editada pelo aluno até uma dada data de expiração, a ser definida pelo professor.

## Entidade Fórum

Quem Gerencia?
* Admin ou Professor

Modelo
* ID
* Níveis


Relacionamento
* Terá Respostas
* Terá Criador


## Resposta Fórum

Quem Gerencia?
* Qualquer usuário

Modelo:
* ID
* Resposta

Relacionamento
* Terá Respostas
* Pertencerá à um Criador.


Comportamento:
* Deverá ter um número limitado de réplicas, à ser definida na criação.
* Usuário poderá marcar por meio de @ um usuário destino. (Gerará notificação)



## Entidade Conteúdo

Quem Gerencia?
* Admin ou Professor

Modelo:
* ID
* Corpo (Texto Rico, Upload ou Google Apps)

Comportamento
* Conteúdo é um tipo de entidade passível de pertencer a mais de uma unidade, desde que este seja inalterável. A partir do momento que uma unidade pai faça alguma alteração, um clone será criado.




## Sistemas de mídia

Quem Gerencia?
* Todos os Usuários

Modelo
* ID
* Descrição
* Binário

Comportamento
* O usuário só terá acesso a lista e gerenciamento de arquivos de própria autoria.
* Um arquivo é inalterável quando estiver atrelado à alguma outra entidade.


## Sistema de Canais

Quem Gerencia?
* Qualquer usuário

Modelo
* ID
* Título
* Status
* Tipo

Relacionamento
* Vai ter Criador
* Vai ter Participantes
* Terá Mensagens

Comportamento:
* O Criador de um chat poderá convidar participantes (os quais só poderão interagir após aceitar o convite).
* Uma sala de chat poderá ser fechada, e seus participantes moderados.
* Poderá ser criado como tipo canal ou chat.


## Sistema Biblioteca

Quem gerencia?
* Admin (Professor deverá ser moderado)


Modelo:
* ID
* Nome
* Descrição
* Status
* Binário

Relacionamento:
* Terá Categoria
* Terá Tag

Comportamento:
* Aberto ao público logado, com sistema de busca rebuscado.
* Poderá ser referenciado por Entidades das disciplinas.
* Uma vez referenciado, o item é inalterável.



## Features

* Sistema de Notificação (nível de aplicação)
* Sistema de Calendário (nível de aplicação)
* Sistema de Backup por e-mail (nível de aplicação)


* Aulas ao vivo com chat
* Certificado
* Pagamento
* Homepage personalizável
















Especificações Técnicas

Controle de acesso

Especificações:
Sistema baseado em web token (JWT).
Controle de número tentativas falhas.
Login habilitado apenas confirmação de e-mail.
Sessões inativas deverão expirar.
Login deverá ser renovado em intervalos de tempos específico.


Tecnologias

Python / Flask
MVC

Webservice (JSON)
Postman, Swagger, Restful API

Front-end Web 
React

MySQL





Etapa 2
Mobile -> React Native





