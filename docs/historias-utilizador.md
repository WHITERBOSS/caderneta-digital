# Histórias de Utilizador — Caderneta Digital

**Projecto:** Caderneta Digital do Coordenador de Turno  
**Unidade Curricular:** Engenharia de Software I  
**Instituição:** ISPTEC  
**Product Owner:** Sabino Gaspar  
**Sprint:** 2

## 1. Introdução

Este documento apresenta as histórias de utilizador da Caderneta Digital do Coordenador de Turno.

As histórias descrevem as principais funcionalidades do sistema na perspectiva dos seus utilizadores, permitindo compreender as necessidades e definir critérios de aceitação para orientar o desenvolvimento e os testes.

## 2. Histórias de Utilizador

### HU01 — Autenticação e controlo de acesso

**Como** utilizador do sistema,  
**quero** iniciar sessão com as minhas credenciais,  
**para** aceder às funcionalidades autorizadas de acordo com o meu perfil.

**Critérios de aceitação:**
- O sistema deve permitir inserir nome de utilizador e palavra-passe.
- As credenciais devem ser validadas.
- O acesso deve respeitar o perfil do utilizador.
- Credenciais incorrectas devem apresentar uma mensagem de erro.
- Deve ser possível terminar a sessão.

### HU02 — Gestão de alunos

**Como** coordenador de turno,  
**quero** registar e gerir alunos,  
**para** manter os dados escolares organizados.

**Critérios de aceitação:**
- Deve ser possível registar novos alunos.
- Deve ser possível consultar os alunos registados.
- Deve ser possível actualizar os dados dos alunos.
- Os campos obrigatórios devem ser validados.
- O sistema deve impedir a duplicação de identificadores.

### HU03 — Gestão de turmas

**Como** coordenador de turno,  
**quero** gerir turmas,  
**para** organizar os alunos por classe e turno.

**Critérios de aceitação:**
- Deve ser possível criar novas turmas.
- Deve ser possível consultar as turmas existentes.
- Deve ser possível associar alunos às turmas.
- Deve ser possível actualizar os dados das turmas.
- Deve ser possível consultar os alunos de cada turma.

### HU04 — Registo de ocorrências

**Como** coordenador de turno,  
**quero** registar ocorrências escolares,  
**para** documentar situações disciplinares.

**Critérios de aceitação:**
- Deve ser possível registar uma ocorrência.
- A ocorrência deve possuir data e descrição.
- Deve ser possível identificar os alunos envolvidos.
- Deve ser possível associar testemunhas, quando aplicável.
- Deve ser possível consultar as ocorrências registadas.

### HU05 — Gestão de medidas aplicadas

**Como** coordenador de turno,  
**quero** registar medidas aplicadas aos alunos,  
**para** acompanhar as decisões tomadas relativamente às ocorrências.

**Critérios de aceitação:**
- Deve ser possível registar uma medida.
- Cada medida deve estar associada à ocorrência correspondente.
- Deve ser possível identificar o aluno abrangido.
- Deve ser possível registar o estado de cumprimento.
- Deve ser possível consultar as medidas aplicadas.

### HU06 — Consulta do histórico individual

**Como** coordenador de turno,  
**quero** consultar o histórico individual de um aluno,  
**para** acompanhar o seu percurso disciplinar.

**Critérios de aceitação:**
- Deve ser possível pesquisar um aluno.
- Devem ser apresentadas as ocorrências associadas.
- Devem ser apresentadas as medidas aplicadas.
- Deve ser apresentado o estado de cumprimento das medidas.
- O histórico deve estar organizado para facilitar a consulta.

## 3. Priorização

| História | Funcionalidade | Prioridade |
|---|---|---|
| HU01 | Autenticação | Alta |
| HU02 | Gestão de alunos | Alta |
| HU03 | Gestão de turmas | Alta |
| HU04 | Registo de ocorrências | Alta |
| HU05 | Medidas aplicadas | Alta |
| HU06 | Histórico individual | Alta |

## 4. Relação com os requisitos

As histórias de utilizador complementam os requisitos funcionais e não funcionais definidos no documento `docs/requisitos.md`.

Servem como referência para o planeamento do desenvolvimento, implementação das funcionalidades e elaboração dos respectivos testes.

## 5. Observações

As histórias apresentadas devem ser validadas pela equipa antes da implementação. Qualquer alteração nas necessidades do produto deverá ser reflectida no Product Backlog.
