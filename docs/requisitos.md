# Requisitos da Caderneta Digital (issue #5)

Os perfis de utilizador estão em `actores-e-perfis.md`.

## Requisitos funcionais
| ID | O sistema deve permitir | Perfil | Prioridade |
|---|---|---|---|
| RF01 | Iniciar e terminar sessão com e-mail e palavra-passe | Todos | Alta (mínimo) |
| RF02 | Gerir utilizadores, perfis e permissões | Administrador | Alta (mínimo) |
| RF03 | Gerir turnos, cursos, classes e turmas | Coordenador | Alta (mínimo) |
| RF04 | Registar, pesquisar e consultar alunos | Coordenador | Alta (mínimo) |
| RF05 | Registar ocorrências com data, local e descrição detalhada | Coordenador | Alta (mínimo) |
| RF06 | Associar um ou mais alunos a uma ocorrência | Coordenador | Alta (mínimo) |
| RF07 | Registar as medidas e decisões aplicadas | Coordenador | Alta (mínimo) |
| RF08 | Consultar o histórico individual do aluno | Coordenador | Alta (mínimo) |
| RF09 | Registar testemunhas e intervenientes | Coordenador | Média |
| RF10 | Acompanhar o cumprimento das medidas | Coordenador | Média |
| RF11 | Registar encarregados de educação e associá-los a alunos | Coordenador | Média |
| RF12 | Registar contactos com encarregados | Coordenador | Média |
| RF13 | Agendar reuniões | Coordenador | Baixa |
| RF14 | Gerar relatórios e indicadores, incluindo ocorrências por turma | Coordenador e Direcção | Baixa |
| RF15 | Enviar notificações e lembretes | Coordenador | Baixa |

## Requisitos não funcionais
| ID | Categoria | Requisito |
|---|---|---|
| RNF01 | Usabilidade | Seguir as heurísticas de Nielsen; as mensagens de erro explicam como corrigir o problema. |
| RNF02 | Acessibilidade | Seguir as WCAG 2.2: contraste mínimo de 4,5:1 no texto normal, uso só com teclado, etiquetas em todos os campos e texto alternativo nas imagens informativas. |
| RNF03 | Responsividade | Funcionar em computador e telemóvel, sem deslocação horizontal a partir de 360 px de largura. |
| RNF04 | Segurança | Autenticação por palavra-passe e controlo de acesso por perfil, aplicado também na base de dados. |
| RNF05 | Privacidade | Usar apenas dados fictícios (Lei n.º 22/11, de 17 de Junho). |
| RNF06 | Integridade | Não aceitar números de processo repetidos nem ocorrências sem aluno. |
| RNF07 | Desempenho | Listas e pesquisas respondem em menos de 3 segundos com os dados de demonstração. |
| RNF08 | Portabilidade | Executar localmente a partir do repositório, seguindo o README. |

## Justificação da ordem
Primeiro vem o produto mínimo exigido (autenticação, turmas e alunos, ocorrências, medidas e histórico). Depois vem o acompanhamento de cada caso e o contacto com os encarregados. Relatórios, reuniões e notificações dependem de dados já registados e ficam para o fim.
