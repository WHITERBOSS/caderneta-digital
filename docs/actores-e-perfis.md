# Actores e perfis de acesso (issue #4)

## Utilizadores do sistema
| Actor / perfil | Quem é | O que pode fazer |
|---|---|---|
| Coordenador de turno | Acompanha os alunos do seu turno. | Gerir alunos, turmas e encarregados; registar ocorrências, medidas e contactos; acompanhar o cumprimento das medidas; consultar o histórico; agendar reuniões; enviar notificações; consultar relatórios. |
| Direcção | Responsável da instituição. | Consultar relatórios e indicadores. Não altera dados. |
| Administrador do sistema | Responsável pelas contas. | Gerir utilizadores, criar e actualizar contas, atribuir perfis e permissões. |

## Intervenientes sem acesso ao sistema
| Interveniente | Relação com o sistema |
|---|---|
| Aluno | Os seus dados e ocorrências são registados pelo coordenador. |
| Encarregado de educação | É contactado e convocado para reuniões. |
| Professor e funcionário | Podem constar como testemunhas ou intervenientes numa ocorrência. |

## Regras de acesso
1. Todos os casos de uso, excepto «Iniciar sessão», exigem sessão iniciada.
2. Cada perfil só vê e faz o que lhe é permitido.
3. São usados apenas dados fictícios (Lei n.º 22/11, de 17 de Junho).

## Decisão do grupo
Encarregados, alunos, professores e funcionários não têm conta nesta versão, para limitar o âmbito ao trabalho do coordenador e reduzir o acesso a dados pessoais.
