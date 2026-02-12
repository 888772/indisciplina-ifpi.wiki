# 1. Visão Geral
O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. A estrutura utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão.

# 2. Diagrama de Classes
O diagrama abaixo oferece uma representação visual do modelo.

![Diagrama Classes INF (2)](https://github.com/user-attachments/assets/f418232e-647b-4241-bb8a-c204e89a3fc7)



# 3. Catálogo de Classes
A seguir, uma descrição detalhada de cada classe, suas responsabilidades e atributos principais.

| Classe                | Descrição                                                                                                        | Atributos Principais                                    |
| --------------------- | ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| **Pessoa (Abstract)** | Superclasse abstrata que representa qualquer pessoa que interage com o sistema.                                  | nome, email, whatsapp, status                           |
| **Aluno**             | Subclasse de Pessoa. Representa o aluno que pode cometer infrações e possuir histórico disciplinar.              | id, matricula, curso                                        |
| **Responsável**       | Subclasse de Pessoa. Representa o responsável legal pelo aluno.                                                  | id, parentesco                                              |
| **Servidor**          | Subclasse de Pessoa. Representa funcionários responsáveis por cadastrar alunos, infrações e aplicar penalidades. | id, siape, cargo                                            |
| **Curso**             | Representa um curso acadêmico da instituição.                                                                    | id, nome, coordenador                                       |
| **Infração**          | Representa uma infração cometida por um aluno.                                                                   | id, data, tipo, descrição, ciênciaAluno, ciênciaResponsável |
| **Histórico**         | Armazena e gerencia o histórico de infrações do aluno.                                                           | id, infração                                                |
| **ValidadorCiencia**  | Classe responsável por validar a ciência do aluno e do responsável sobre a infração.                             | id, dataCienciaAluno, dataCienciaResponsavel                |
| **Penalidade**        | Representa a penalidade aplicada a uma infração após validação.                                                  | id, tipo, dataAplicacao                                     |


# 4. Dicionário de Dados
Esta seção detalha os atributos de cada classe, incluindo tipo de dado, descrição e regras de negócio.
| Classe           | Atributo               | Tipo        | Descrição                                          | Regras/Restrições      |
| ---------------- | ---------------------- | ----------- | -------------------------------------------------- | ---------------------- |
| Pessoa           | id                     | Int         | ID da pessoa.                                      | Chave primária         |
|                  | nome                   | String(100) | Nome completo da pessoa.                           | Obrigatório            |
|                  | email                  | String(100) | Email para login e notificações.                   | Obrigatório, Único     |
|                  | whatsapp               | String(20)  | Número de telefone WhatsApp.                       | Opcional               |
|                  | status                 | Enum        | Situação da pessoa no sistema (ativo/inativo).     | Obrigatório            |
|                  |                        |             |                                                    |                        |
| Aluno            | id                     | Int         | ID do aluno.                                       | Obrigatório, Único     |
|                  | matricula              | String(50)  | Matrícula única do aluno.                          | Chave primária         |
|                  | curso                  | String(100) | Curso em que o aluno está matriculado.             | Obrigatório            |
|                  |                        |             |                                                    |                        |
| Responsável      | id                     | Int         | ID do responsável.                                 | Chave primária         |
|                  | parentesco             | String(50)  | Grau de parentesco com o aluno.                    | Obrigatório            |
|                  |                        |             |                                                    |                        |
| Servidor         | id                     | Int         | ID do Servidor.                                    | Obrigatório, Único     |
|                  | siape                  | String(20)  | Identificação funcional do servidor.               | Chave Primaria         |
|                  | cargo                  | String(50)  | Cargo exercido pelo servidor.                      | Obrigatório            |
|                  |                        |             |                                                    |                        |
| Curso            | id                     | Int         | ID do Curso.                                       | Chave Primaria         |
|                  | nome                   | String(100) | Nome do curso.                                     | Obrigatório            |
|                  | coordenador            | String(100) | Nome do coordenador do curso.                      | Obrigatório            |
|                  |                        |             |                                                    |                        |
| Infração         | id                     | Int         | ID da Infraçãos.                                   | Chave Primaria         |
|                  | data                   | Date        | Data em que a infração ocorreu.                    | Obrigatório            |
|                  | tipo                   | Enum        | Tipo da infração cometida.                         | Obrigatório            |
|                  | descrição              | String(255) | Descrição detalhada da infração.                   | Obrigatório            |
|                  | cienciaAluno           | Boolean     | Indica se o aluno tomou ciência da infração.       | Padrão: false          |
|                  | cienciaResponsavel     | Boolean     | Indica se o responsável tomou ciência da infração. | Padrão: false          |
|                  |                        |             |                                                    |                        |
| Histórico        | id                     | Int         | ID do Histórico.                                   | Chave Primaria         |
|                  | infracao               | String      | Registro da infração no histórico do aluno.        | Gerado automaticamente |
|                  |                        |             |                                                    |                        |
| ValidadorCiencia | id                     | Int         | ID do validador de ciência.                        | Chave Primaria         |
|                  | dataCienciaAluno       | Date        | Data da ciência do aluno.                          | Opcional               |
|                  | dataCienciaResponsavel | Date        | Data da ciência do responsável.                    | Opcional               |
|                  |                        |             |                                                    |                        |
| Penalidade       | id                     | Int         | ID da Penalidade.                                  | Chave Primaria         |
|                  | tipo                   | String(50)  | Tipo de penalidade aplicada.                       | Obrigatório            |
|                  | dataAplicacao          | Date        | Data de aplicação da penalidade.                   | Obrigatório            |
