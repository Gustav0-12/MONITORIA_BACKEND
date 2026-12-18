# Sistema de Gestão de Monitoria Acadêmica (Backend)

API REST desenvolvida em **Java 17** com **Spring Boot** para o **gerenciamento completo de programas de monitoria acadêmica** em Instituições de Ensino Superior (IES).

O sistema organiza toda a hierarquia acadêmica (**IES → Centros Acadêmicos → Cursos → Disciplinas**), gerencia **Docentes** e **Discentes**, controla o ciclo de vida das **Monitorias** e seus **Relatórios**, protege todas as rotas com **autenticação JWT e controle de acesso por perfis (RBAC)** e mantém um **histórico de auditoria** de todas as operações realizadas.

---

## Para que serve

- **Estruturar a hierarquia acadêmica**: cadastro, edição, inativação (exclusão lógica) e consulta de Instituições de Ensino Superior (IES), Centros Acadêmicos (CAs), Cursos e Disciplinas, incluindo vinculação de Reitor (IES) e Coordenadores (CA e Curso).
- **Gerenciar usuários e papéis**: cadastro de Docentes (com perfil automático de colaborador) e Discentes (com perfil automático de usuário/monitor), com autenticação segura via JWT e senhas criptografadas com BCrypt.
- **Controlar monitorias acadêmicas**: registro de monitorias vinculando docente orientador, discente monitor e disciplina, com validações de período, carga horária diária e vínculo institucional, além de acompanhamento, finalização e cancelamento.
- **Emitir relatórios de monitoria**: permite ao discente autenticado criar, editar e consultar o relatório da sua monitoria ativa (ocorrências, modalidade presencial/remota, local, frequência e considerações).
- **Auditar ações do sistema**: registra automaticamente em histórico quem realizou cada cadastro, edição ou inativação, em qual entidade, quando e por qual motivo.

---

## Como funciona

### Hierarquia e fluxo do domínio

```mermaid
flowchart TD
    ADMIN["ADMINISTRADOR<br/>(seed inicial)"] --> IES["IES<br/>(+ Reitor)"]
    IES --> CA["Centro Acadêmico<br/>(+ Coordenador)"]
    CA --> DOC["Docente<br/>(ROLE_COLABORADOR)"]
    CA --> CUR["Curso<br/>(+ Coordenador e Turnos)"]
    CUR --> DISC["Disciplina"]
    CUR --> DIS["Discente<br/>(ROLE_USUARIO)"]
    DOC --> MON["Monitoria<br/>(ATIVA / FINALIZADA / CANCELADA)"]
    DIS --> MON
    DISC --> MON
    MON --> REL["Relatório de Monitoria<br/>(1:1 com Monitoria)"]
    HIST[("Histórico / Auditoria<br/>CADASTRO · EDICAO · INATIVACAO")]
```

### Autenticação e Controle de Acesso (JWT + RBAC)

1. Ao iniciar a aplicação, `AdminInicialConfig` cria automaticamente os três perfis na tabela `tb_roles` (`ROLE_ADMINISTRADOR`, `ROLE_COLABORADOR`, `ROLE_USUARIO`) e, caso ainda não exista, cria o usuário administrador padrão:
   - **E-mail:** `admin@monitoria.com`
   - **Senha:** `123`
2. O usuário realiza login em `POST /auth/login` com e-mail e senha e recebe um **token JWT** (`TokenResponseDto`) assinado com HMAC-SHA e tempo de expiração configurável (`JWT_EXPIRATION`, padrão de 15 minutos).
3. Nas requisições seguintes, o cliente envia o cabeçalho:
   ```http
   Authorization: Bearer <seu_token_jwt>
   ```
4. O filtro `JwtAuthenticationFilter` valida o token e carrega o usuário no contexto do Spring Security (`STATELESS`). Cada endpoint valida a permissão via `@PreAuthorize`:

| Perfil (`TipoPerfil`) | Quem recebe | O que pode fazer |
| :--- | :--- | :--- |
| **`ROLE_ADMINISTRADOR`** | Criado no seed inicial | Gerencia IES (e reitor), Centros Acadêmicos (e coordenador), Cursos, Disciplinas, Docentes e consulta o Histórico de auditoria |
| **`ROLE_COLABORADOR`** | Atribuído ao cadastrar **Docente** | Consulta Cursos; gerencia Disciplinas, Discentes e Monitorias (criar, listar, buscar por ID, finalizar e cancelar) |
| **`ROLE_USUARIO`** | Atribuído ao cadastrar **Discente** | Consulta sua própria monitoria ativa e cria, edita e emite o Relatório da sua monitoria |

### Principais regras de negócio

- **Exclusão lógica com justificativa**: IES, Centros Acadêmicos, Cursos, Disciplinas, Docentes e Discentes não são removidos fisicamente — passam para `Status.INATIVO` exigindo um `motivo`, que é salvo no histórico. Entidades inativas não podem ser editadas nem receber novos vínculos.
- **Unicidade**: siglas de IES e Cursos são normalizadas (`trim().toUpperCase()`) e únicas; e-mails de usuários e matrículas de docentes/discentes não podem se repetir.
- **Reitor e Coordenadores**:
  - O Reitor de uma IES deve ser um docente ativo pertencente a um Centro Acadêmico dessa mesma IES (e a IES não pode já possuir reitor).
  - O Coordenador de um Centro Acadêmico deve ser um docente ativo pertencente a esse mesmo CA (e o CA não pode já possuir coordenador).
- **Regras da Monitoria**:
  - Um discente só pode ter **uma monitoria por semestre**.
  - O docente orientador deve pertencer ao **mesmo Centro Acadêmico** do curso da disciplina.
  - O `horarioFim` deve ser posterior ao `horarioInicio` e a **duração diária não pode ultrapassar 50 minutos**.
  - A `dataFim` deve ser posterior ou igual à `dataInicio`.
  - Apenas monitorias com status `ATIVA` podem ser `CANCELADA` ou `FINALIZADA`.
- **Regras do Relatório de Monitoria**:
  - Identifica automaticamente o discente e sua monitoria `ATIVA` a partir do usuário autenticado (`@AuthenticationPrincipal`).
  - Cada monitoria pode possuir **no máximo um relatório** (`1:1`).
- **Auditoria automática (`HistoricoService`)**:
  - Toda operação de `CADASTRO`, `EDICAO` e `INATIVACAO` registra automaticamente em `tb_historico` o tipo da ação, entidade, ID da entidade, motivo, data/hora e o usuário responsável extraído do `SecurityContextHolder`.

---

## Tecnologias utilizadas

| Tecnologia | Versão / Detalhe | Finalidade |
| :--- | :--- | :--- |
| **Java** | 17 | Linguagem principal |
| **Spring Boot** | 4.1.1 | Framework base (`webmvc`, `data-jpa`, `security`, `flyway`, `devtools`) |
| **Spring Security + JJWT** | `jjwt` 0.12.6 | Autenticação stateless via JWT e RBAC por `@PreAuthorize` |
| **PostgreSQL** | Driver `org.postgresql` | Banco de dados relacional |
| **Flyway** | `flyway-database-postgresql` | Suporte a versionamento de banco de dados |
| **Springdoc OpenAPI** | 3.1.0 | Documentação interativa da API (Swagger UI) |
| **Lombok** | Gerenciado pelo Spring Boot | Redução de boilerplate nas entidades e serviços |
| **Maven Wrapper** | Maven 3.9.16 | Build e gerenciamento de dependências |

---

## Estrutura do projeto

```text
src/main/
├── java/com/example/demo/
│   ├── DemoApplication.java                  # Classe principal Spring Boot
│   ├── config/
│   │   ├── AdminInicialConfig.java           # Seed inicial de roles e admin@monitoria.com
│   │   ├── SecurityConfiguration.java        # Cadeia de segurança, rotas públicas e BCrypt
│   │   ├── JwtAuthenticationFilter.java      # Filtro de autenticação Bearer JWT
│   │   └── TokenProvider.java                # Geração, assinatura e validação de tokens JWT
│   ├── controller/                           # 10 Controllers REST (Auth, IES, CA, Curso, Disciplina,
│   │                                         # Docente, Discente, Monitoria, Relatório e Histórico)
│   ├── dto/                                  # Java Records de entrada (Registrar/Atualizar/Login)
│   │                                         # e saída (Response/Resumo/Token)
│   ├── model/
│   │   ├── InstitutoEnsinoSuperior.java      # tb_ies
│   │   ├── CentroAcademico.java              # tb_ca
│   │   ├── Curso.java                        # tb_curso
│   │   ├── Disciplina.java                   # tb_disciplina
│   │   ├── Docente.java                      # tb_docente
│   │   ├── Discente.java                     # tb_discente
│   │   ├── Monitoria.java                    # tb_monitoria
│   │   ├── RelatorioMonitoria.java           # tb_relatorio_monitoria
│   │   ├── Usuario.java                      # tb_usuario (UserDetails)
│   │   ├── Roles.java                        # tb_roles (GrantedAuthority)
│   │   ├── Historico.java                    # tb_historico
│   │   └── enums/                            # Status, StatusMonitoria, ModalidadeMonitoria,
│   │                                         # DiaSemana, Turno, TipoAcao, TipoPerfil
│   ├── repository/                           # Repositórios Spring Data JPA
│   └── service/                              # Regras de negócio, autenticação e auditoria
└── resources/
    └── application.properties                # Configurações de PostgreSQL, JPA e JWT
```

---

## Modelo de dados

Principais tabelas gerenciadas pelo JPA/Hibernate (`spring.jpa.hibernate.ddl-auto=update`):

```mermaid
erDiagram
    tb_usuario }o--o{ tb_roles : "usuario_perfil"
    tb_usuario ||--o| tb_docente : "possui"
    tb_usuario ||--o| tb_discente : "possui"
    tb_usuario ||--o{ tb_historico : "responsavel"

    tb_ies ||--o{ tb_ca : "possui"
    tb_ies |o--o| tb_docente : "reitor"

    tb_ca ||--o{ tb_docente : "vincula"
    tb_ca ||--o{ tb_curso : "possui"
    tb_ca |o--o| tb_docente : "coordenador"

    tb_curso ||--o{ tb_disciplina : "possui"
    tb_curso ||--o{ tb_discente : "matricula"
    tb_curso ||--|| tb_docente : "coordenador"

    tb_docente ||--o{ tb_monitoria : "orienta"
    tb_discente ||--o{ tb_monitoria : "atua"
    tb_disciplina ||--o{ tb_monitoria : "referente"
    tb_monitoria ||--o| tb_relatorio_monitoria : "possui"
```

---

## Endpoints da API

Base URL padrão: `http://localhost:8080`
Documentação interativa (Swagger UI): `http://localhost:8080/swagger-ui.html`

### Autenticação (Público)

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| `POST` | `/auth/login` | Autentica usuário por e-mail e senha e retorna `{ token, expiresIn }` |

### IES — `/ies` (`ADMINISTRADOR`)

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| `POST` | `/ies/criar` | Cadastra nova IES |
| `PUT` | `/ies/{id}/editar` | Atualiza sigla, nome, e-mail e telefone central |
| `PATCH` | `/ies/{id}/inativar` | Inativa a IES (body: texto com o motivo) |
| `PATCH` | `/ies/{id}/reitor/{docenteId}` | Define o docente reitor da IES |
| `GET` | `/ies` | Lista todas as IES |
| `GET` | `/ies/{id}` | Busca uma IES por ID |

### Centros Acadêmicos — `/centros-academicos` (`ADMINISTRADOR`)

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| `POST` | `/centros-academicos/criar` | Cadastra novo Centro Acadêmico vinculado a uma IES |
| `PUT` | `/centros-academicos/{id}/editar` | Atualiza dados do Centro Acadêmico |
| `PATCH` | `/centros-academicos/{id}/inativar` | Inativa o Centro Acadêmico (body: motivo) |
| `PATCH` | `/centros-academicos/{id}/coordenador/{docenteId}` | Define o docente coordenador do CA |
| `GET` | `/centros-academicos` | Lista todos os Centros Acadêmicos |
| `GET` | `/centros-academicos/{id}` | Busca um Centro Acadêmico por ID |

### Cursos — `/cursos`

| Método | Rota | Perfis permitidos | Descrição |
| :--- | :--- | :--- | :--- |
| `POST` | `/cursos/criar` | `ADMINISTRADOR` | Cadastra novo curso (sigla, descrição, turnos, CA, coordenador) |
| `PUT` | `/cursos/{cursoId}/editar` | `ADMINISTRADOR` | Atualiza dados do curso |
| `PATCH` | `/cursos/{cursoId}/inativar` | `ADMINISTRADOR` | Inativa o curso (body: motivo) |
| `GET` | `/cursos` | `ADMINISTRADOR`, `COLABORADOR` | Lista todos os cursos |
| `GET` | `/cursos/{cursoId}` | `ADMINISTRADOR`, `COLABORADOR` | Busca um curso por ID |

### Disciplinas — `/disciplinas` (`ADMINISTRADOR`, `COLABORADOR`)

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| `POST` | `/disciplinas/criar` | Cadastra disciplina vinculada a um curso |
| `PUT` | `/disciplinas/{disciplinaId}/editar` | Atualiza dados da disciplina |
| `PUT` | `/disciplinas/{disciplinaId}/inativar` | Inativa a disciplina (body: motivo) |
| `GET` | `/disciplinas` | Lista todas as disciplinas |

### Docentes — `/docentes` (`ADMINISTRADOR`)

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| `POST` | `/docentes/criar` | Cadastra docente + usuário (`ROLE_COLABORADOR`) vinculado a um CA |
| `PATCH` | `/docentes/{docenteId}/inativar` | Inativa o docente (body: motivo) |
| `GET` | `/docentes` | Lista todos os docentes |
| `GET` | `/docentes/{docenteId}` | Busca um docente por ID |

### Discentes — `/discentes` (`COLABORADOR`)

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| `POST` | `/discentes/criar` | Cadastra discente + usuário (`ROLE_USUARIO`) vinculado a um curso |
| `PUT` | `/discentes/{id}/inativar` | Inativa o discente (body: motivo) |
| `GET` | `/discentes` | Lista todos os discentes |

### Monitorias — `/monitorias`

| Método | Rota | Perfis permitidos | Descrição |
| :--- | :--- | :--- | :--- |
| `POST` | `/monitorias/criar` | `COLABORADOR` | Cadastra monitoria (docente, discente, disciplina, semestre, dias, datas e horários) |
| `PUT` | `/monitorias/{id}/cancelar` | `COLABORADOR` | Cancela uma monitoria ativa (body: motivo) |
| `PUT` | `/monitorias/{id}/finalizar` | `COLABORADOR` | Finaliza uma monitoria ativa (body: motivo) |
| `GET` | `/monitorias` | `COLABORADOR` | Lista todas as monitorias |
| `GET` | `/monitorias/{id}` | `COLABORADOR` | Busca uma monitoria por ID |
| `GET` | `/monitorias/discente` | `USUARIO` | Retorna a monitoria ativa do discente autenticado |

### Relatório de Monitoria — `/relatorio-monitoria` (`USUARIO`)

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| `POST` | `/relatorio-monitoria/criar` | Cria o relatório da monitoria ativa do discente autenticado |
| `PUT` | `/relatorio-monitoria/editar` | Edita o relatório da monitoria ativa do discente autenticado |
| `GET` | `/relatorio-monitoria` | Emite o relatório completo com dados da monitoria e do docente |

### Histórico / Auditoria — `/historico` (`ADMINISTRADOR`)

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| `GET` | `/historico` | Lista todos os registros de auditoria com ação, entidade, motivo, data/hora e responsável |

---

### Exemplos de requisições

#### 1. Login como administrador inicial
```bash
curl -X POST http://localhost:8080/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@monitoria.com",
    "senha": "123"
  }'
```

Resposta (`200 OK`):
```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "expiresIn": 900000
}
```

#### 2. Cadastrar uma monitoria (autenticado como `COLABORADOR`)
```bash
curl -X POST http://localhost:8080/monitorias/criar \
  -H "Authorization: Bearer <TOKEN_COLABORADOR>" \
  -H "Content-Type: application/json" \
  -d '{
    "docenteId": 1,
    "discenteId": 1,
    "semestre": "2026.1",
    "disciplinaId": 1,
    "dias": ["SEGUNDA_FEIRA", "QUARTA_FEIRA"],
    "dataInicio": "2026-03-01",
    "dataFim": "2026-06-30",
    "horarioInicio": "14:00:00",
    "horarioFim": "14:50:00"
  }'
```

#### 3. Criar relatório de monitoria (autenticado como `USUARIO`)
```bash
curl -X POST http://localhost:8080/relatorio-monitoria/criar \
  -H "Authorization: Bearer <TOKEN_DISCENTE>" \
  -H "Content-Type: application/json" \
  -d '{
    "ocorrencias": "Atendimento de dúvidas sobre listas de exercícios.",
    "modalidade": "PRESENCIAL",
    "local": "Laboratório 03",
    "frequencia": "2 encontros semanais com média de 8 alunos.",
    "consideracoes": "Bom aproveitamento da turma durante o semestre."
  }'
```

---

## Como executar localmente

### Pré-requisitos

- **Java 17** ou superior (`java -version`)
- **PostgreSQL** em execução na porta `5432`

### 1. Clonar o repositório
```bash
git clone https://github.com/Gustav0-12/MONITORIA_BACKEND.git
cd MONITORIA_BACKEND
```

### 2. Criar o banco de dados no PostgreSQL
A aplicação conecta em `jdbc:postgresql://localhost:5432/monitoria`. Crie o banco antes de iniciar:

```sql
CREATE DATABASE monitoria;
```

### 3. Configurar as variáveis de ambiente
Defina as variáveis utilizadas em `src/main/resources/application.properties`:

- `DATABASE_USERNAME` — usuário do PostgreSQL
- `DATABASE_PASSWORD` — senha do PostgreSQL
- `JWT_KEY` — chave secreta para assinatura HMAC-SHA dos tokens JWT (**mínimo de 32 caracteres / 256 bits**)
- `JWT_EXPIRATION` *(opcional)* — tempo de expiração do token em milissegundos (padrão: `900000` = 15 minutos)

**No Windows (PowerShell):**
```powershell
$env:DATABASE_USERNAME="postgres"
$env:DATABASE_PASSWORD="sua_senha"
$env:JWT_KEY="chave-secreta-super-segura-com-pelo-menos-32-caracteres"
```

**No Linux / macOS:**
```bash
export DATABASE_USERNAME=postgres
export DATABASE_PASSWORD=sua_senha
export JWT_KEY="chave-secreta-super-segura-com-pelo-menos-32-caracteres"
```

### 4. Executar a aplicação

**No Windows:**
```powershell
.\mvnw.cmd spring-boot:run
```

**No Linux / macOS:**
```bash
./mvnw spring-boot:run
```

Após subir a aplicação:
- **API:** `http://localhost:8080`
- **Swagger UI:** `http://localhost:8080/swagger-ui.html`
- **Admin inicial:** `admin@monitoria.com` / senha `123`

---

## Enums aceitos pela API

- **`DiaSemana`**: `SEGUNDA_FEIRA`, `TERCA_FEIRA`, `QUARTA_FEIRA`, `QUINTA_FEIRA`, `SEXTA_FEIRA`, `SABADO`, `DOMINGO`
- **`Turno`**: `MATUTINO`, `VESPERTINO`, `NOTURNO`
- **`ModalidadeMonitoria`**: `PRESENCIAL`, `REMOTO`
- **`Status`**: `ATIVO`, `INATIVO`
- **`StatusMonitoria`**: `ATIVA`, `FINALIZADA`, `CANCELADA`
- **`TipoAcao`**: `CADASTRO`, `INATIVACAO`, `EDICAO`, `EXCLUSAO`
- **`TipoPerfil`**: `ROLE_ADMINISTRADOR`, `ROLE_COLABORADOR`, `ROLE_USUARIO`
