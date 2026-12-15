# NutriApp API — multi-tenant

Back-end do sistema de gestão nutricional: API REST em Java + Spring Boot + PostgreSQL, **multi-tenant**, sem front-end.

**Tenant:** uma clínica/conta, com uma ou mais nutricionistas dentro.
**Cliente:** qualquer coisa que fale HTTP (Insomnia, app, site futuro). Este repositório não entrega tela.
**Status:** em construção (etapa 0).
**Backlog:** [Kanban público](https://github.com/users/Eu-Lucas-Hickmann/projects/3) — 9 epics (#1 a #9) quebrados em **63 cards de 1 a 2 h**, um por sub-issue.

> ⚠️ **Dados de saúde são dados pessoais sensíveis (LGPD).** Repositório público **nunca** recebe dado real: nem paciente, nem `.env`, nem dump. O ambiente de demonstração roda com dados sintéticos; o ambiente real é privado.

---

## Sumário

1. [O que este repositório é](#1-o-que-este-repositório-é)
2. [Multi-tenancy: a decisão](#2-multi-tenancy-a-decisão)
3. [Arquitetura](#3-arquitetura)
4. [Stack](#4-stack)
5. [Modelo de dados](#5-modelo-de-dados)
6. [Regras de negócio](#6-regras-de-negócio)
7. [API REST](#7-api-rest)
8. [Segurança e LGPD](#8-segurança-e-lgpd)
9. [Organização do código](#9-organização-do-código)
10. [Plano de execução por etapas](#10-plano-de-execução-por-etapas)
11. [Fluxo de trabalho](#11-fluxo-de-trabalho)
12. [Como rodar](#12-como-rodar)
13. [Fora de escopo](#13-fora-de-escopo)
14. [Como falar deste projeto](#14-como-falar-deste-projeto)

---

## 1. O que este repositório é

Uma API que resolve o fluxo clínico de uma nutricionista: cadastrar pacientes, registrar anamnese, acompanhar medidas e evolução, calcular gasto energético e montar plano alimentar.

**Só back-end.** Não existe tela, template, React, PDF renderizado ou arquivo estático. Toda interação é JSON sobre HTTP, e todo comportamento é verificável por `curl`, Insomnia ou teste automatizado.

**Por que isso importa:** sem front, o projeto inteiro cabe na cabeça. Você não gasta três semanas em CSS e pode dedicar o tempo ao que a vaga pede — Java, modelagem, banco, regra de negócio e multi-tenancy. A tela pode ser feita depois, por outra pessoa ou por outro projeto.

---

## 2. Multi-tenancy: a decisão

**Modelo:** uma conta = uma clínica = **um tenant**. Dentro do tenant existem usuários (nutricionistas). O paciente pertence ao **tenant**, e opcionalmente tem um profissional responsável.

```
TENANT (clínica)
  └── USUARIO (nutricionista, admin da clínica, etc.)
  └── PACIENTE ──< ANAMNESE, MEDIDA, CONSULTA, PLANO...
```

### 2.1 Estratégia: banco único, schema único, discriminador

| Estratégia | Isolamento | Custo | Migração | Quando usar |
|---|---|---|---|---|
| **Shared schema + `tenant_id`** ✅ | lógico | baixo | uma vez | padrão SaaS, milhares de tenants |
| Schema por tenant | médio | médio | N vezes | dezenas de tenants, exigência contratual |
| Banco por tenant | alto | alto | N vezes | poucos tenants, dado muito sensível |

Escolhemos **shared schema**: uma coluna `tenant_id` em toda tabela de negócio, mais filtro obrigatório. É o modelo que escala para muitos tenants com o menor custo operacional, e é o que a maioria dos SaaS usa.

### 2.2 O tenant vem do token, nunca do cliente

Esta é a regra que sustenta todo o resto:

- O `tenant_id` viaja **dentro do JWT**, como claim `tid`.
- Nenhum endpoint aceita `tenantId` em query string, path ou corpo para o usuário comum.
- Um filtro lê o token uma vez, coloca o tenant em um contexto de requisição, e o service lê dali.
- Se o token não tem `tid` válido, a requisição morre em **401** antes de chegar ao controller.

Aceitar `tenantId` do cliente é o erro que transforma multi-tenancy em "cada um escolhe qual cliente quer ler".

### 2.3 Quem pode atravessar tenants

Só o `SUPER_ADMIN` (dono do SaaS), por rotas separadas em `/api/admin/**`, com o tenant **explícito no path** e **todo acesso gravado em auditoria**. É a única exceção — e ela é autorizada e registrada, não silenciosa.

`ADMIN` de clínica e `NUTRICIONISTA` nunca saem do próprio tenant.

### 2.4 As seis armadilhas

**1. Unicidade sem o tenant.** Se `alimento.nome` fosse `UNIQUE` global, a clínica A impediria a B de cadastrar "Arroz integral". Toda unicidade de negócio inclui o dono:

```sql
UNIQUE (tenant_id, nome)   -- certo
UNIQUE (nome)              -- errado
```

Exceção deliberada: `usuario.email` é único **global**, porque é o login. Se um dia a mesma pessoa puder ter conta em duas clínicas, isso vira `(tenant_id, email)` e o login passa a exigir o slug da clínica.

**2. `findById` puro.** `findById(id)` não sabe de tenant. Em entidade de negócio, o padrão é `findByIdAndTenantId(id, tenantAtual)`. E o retorno quando não acha é **404**, nunca 403 — 403 confirma que o recurso existe em outra conta.

**3. Recurso filho sem passar pelo pai.** `GET /medidas/{id}` precisa resolver a medida **através** do paciente: carrega o paciente com `(id, tenant)` e só então a medida daquele paciente. Sem isso, o ID do filho vira porta de entrada.

**4. `@Async`, `@Scheduled` e threads novas.** `ThreadLocal` não atravessa thread. Um job que envia mensagens precisa receber o tenant explicitamente e reestabelecer o contexto antes de consultar. Esse é o bug clássico de multi-tenant em produção.

**5. `findAll`, contagem e paginação.** `count()` e `findAll()` também vazam. Toda query de listagem carrega o tenant, inclusive as que só contam.

**6. Cache e logs.** Cache de entidade precisa da chave composta `(tenant, id)`. Log precisa do tenant no MDC, senão você não consegue investigar incidente por clínica.

### 2.5 Evolução possível

Quando o volume justificar, o próximo passo é **RLS no PostgreSQL**: a aplicação faz `SET LOCAL app.tenant_id = ...` no início da transação e o próprio banco filtra as linhas por política. Aí o isolamento deixa de depender do desenvolvedor lembrar do `WHERE`. Vale citar na entrevista como caminho — não implementar agora.

---

## 3. Arquitetura

```mermaid
flowchart LR
    C[Cliente HTTP: Insomnia, app, site futuro] -->|HTTPS + JWT| A[API Spring Boot]
    A --> DB[(PostgreSQL)]
    A -.fase futura.-> E[Evolution API]
    E -.-> W[WhatsApp]
```

**Caminho de uma requisição:**

```mermaid
flowchart TD
    R[Requisição HTTP] --> J[Filtro JWT: valida assinatura e expiração]
    J --> T[Extrai tid e popula TenantContext]
    T --> C[Controller: DTO de entrada validado]
    C --> S[Service: regra de negócio + tenant do contexto]
    S --> RP[Repository: findByIdAndTenantId]
    RP --> DB[(PostgreSQL)]
    S --> X[TenantContext.clear no finally]
```

**Princípios:**

1. `tenant_id` só entra pelo token. Nunca pelo corpo.
2. Controller só recebe e devolve DTO. Entidade JPA nunca aparece no JSON.
3. Regra de negócio no Service; Controller não decide nada.
4. Toda consulta de dado clínico filtra pelo tenant **e** pelo pai do recurso.
5. Integração externa atrás de interface (`MensagemService`), para trocar de provedor.
6. API stateless: nenhuma sessão no servidor.

---

## 4. Stack

| Item | Uso |
|---|---|
| **Java 21 (LTS)** | Linguagem |
| **Spring Boot** (última estável, sem SNAPSHOT/RC) | Framework |
| Spring Web | API REST |
| Spring Data JPA (Hibernate) | Persistência |
| PostgreSQL Driver | Conexão |
| Validation (Bean Validation) | Validação de entrada |
| **Flyway** | Migrations — schema só por SQL versionado |
| **Spring Security** | Autenticação e autorização |
| **jjwt** (`io.jsonwebtoken`) | Geração e validação do JWT |
| **springdoc-openapi** | Swagger (ligado no demo, desligado em produção) |
| Actuator | Apenas `health` exposto |
| JUnit 5 + Mockito | Testes |

**Deliberadamente fora:** React, Thymeleaf, templates, PDF, CORS amplo, Lombok, MapStruct, Bucket4j, Docker para a aplicação.

- **Lombok**: esconde justamente o que você precisa saber explicar (`equals`/`hashCode` gerados quebram JPA). Getter na mão.
- **Docker**: só para o PostgreSQL. A aplicação roda com `mvnw`.
- **PDF**: geração de arquivo é responsabilidade de apresentação; entra depois, como endpoint separado, se ainda fizer sentido.
- **CORS**: sem front neste repositório, não há origem a liberar. Quando existir cliente web, libera-se a origem exata — nunca `*` com credenciais.

---

## 5. Modelo de dados

### 5.1 Convenções

- PK **UUID** (`gen_random_uuid()`), para não expor ID sequencial.
- `snake_case`, tabelas no singular.
- Enums em `VARCHAR` com `CHECK`.
- Datas com hora em **`TIMESTAMPTZ`**; no Java, `OffsetDateTime`. Guarde UTC, converta na borda.
- Dinheiro e medidas em `DECIMAL` / `BigDecimal`.
- **IMC não é armazenado.**
- `tenant_id NOT NULL` em toda tabela de negócio.
- Chave estrangeira **composta** com o tenant quando a tabela tem pai (ver 5.4).

### 5.2 Tenant e usuário

```mermaid
erDiagram
    TENANT ||--o{ USUARIO : "tem"
    TENANT ||--o{ PACIENTE : "atende"

    TENANT {
        uuid id PK
        string nome
        string slug UK
        boolean ativo
        timestamp criado_em
    }
    USUARIO {
        uuid id PK
        uuid tenant_id FK
        string nome
        string email UK "global, é o login"
        string senha_hash
        string perfil "SUPER_ADMIN | ADMIN | NUTRICIONISTA"
        string crn
        string telefone
        boolean ativo
        int tentativas_falhas
        timestamp bloqueado_ate
        timestamp criado_em
    }
```

- O tenant da plataforma é uma linha normal (`slug = 'plataforma'`), dona dos `SUPER_ADMIN`. Assim `usuario.tenant_id` é sempre `NOT NULL` e não existe caso especial no schema.
- `slug` existe para o dia em que o login precisar de contexto (`nutriclinica.nutriapp.com` ou `?clinica=nutriclinica`). Hoje não é usado.

### 5.3 Núcleo clínico

```mermaid
erDiagram
    PACIENTE ||--o{ ANAMNESE : "tem"
    PACIENTE ||--o{ MEDIDA : "tem"
    MEDIDA ||--o{ MEDIDA_ITEM : "detalha"
    PACIENTE ||--o{ BIOIMPEDANCIA : "tem"
    PACIENTE ||--o{ CONSULTA : "tem"
    PACIENTE ||--o{ CALCULO_ENERGETICO : "tem"

    PACIENTE {
        uuid id PK
        uuid tenant_id FK
        uuid responsavel_id FK "opcional"
        string nome
        date data_nascimento
        string sexo "FEMININO | MASCULINO | OUTRO"
        string telefone
        string email
        string objetivo
        text observacoes
        boolean ativo
        timestamp criado_em
    }
    ANAMNESE {
        uuid id PK
        uuid paciente_id FK
        uuid tenant_id FK
        date data_registro
        text historico_saude
        text medicamentos
        text alergias
        text intolerancias
        text habitos_alimentares
        text rotina_exercicios
        string sono
        string hidratacao
        text observacoes
    }
    MEDIDA {
        uuid id PK
        uuid paciente_id FK
        uuid tenant_id FK
        date data_medicao
        decimal peso_kg
        decimal altura_cm
        text observacoes
    }
    MEDIDA_ITEM {
        uuid id PK
        uuid medida_id FK
        string categoria "DOBRA | CIRCUNFERENCIA"
        string nome
        decimal valor
    }
    CONSULTA {
        uuid id PK
        uuid paciente_id FK
        uuid tenant_id FK
        uuid profissional_id FK
        timestamp data_hora
        int duracao_min
        string tipo "PRIMEIRA_CONSULTA | RETORNO"
        string status "AGENDADA | REALIZADA | CANCELADA | FALTOU"
        text anotacoes
    }
    CALCULO_ENERGETICO {
        uuid id PK
        uuid paciente_id FK
        uuid tenant_id FK
        date data_calculo
        string formula
        decimal peso_kg
        decimal altura_cm
        int idade
        string sexo
        decimal fator_atividade
        decimal tmb_kcal
        decimal get_kcal
    }
```

**Decisões que valem explicação:**

**`paciente.tenant_id` é a fronteira; `responsavel_id` é atribuição.** O paciente é da clínica, não do profissional. Se amanhã outro nutricionista da mesma clínica atender, o histórico continua dele. Confundir os dois é o que faz clínica perder prontuário.

**`tenant_id` repetido nas tabelas filhas.** É desnormalização consciente: evita join para checar tenant em toda consulta e permite índice composto. O risco é divergência, e ele é eliminado pela FK composta da seção 5.4.

**`MEDIDA_ITEM` em vez de colunas fixas.** Protocolos de dobras mudam; categoria + nome + valor guarda qualquer conjunto sem alterar o schema.

**`CALCULO_ENERGETICO` é retrato, não cálculo.** Guarda entradas e saídas, para o histórico continuar reproduzível quando a fórmula mudar.

### 5.4 A FK composta (o detalhe que quase ninguém faz)

Para garantir que uma medida nunca aponte para paciente de outro tenant:

```sql
ALTER TABLE paciente ADD CONSTRAINT uk_paciente_id_tenant UNIQUE (id, tenant_id);

ALTER TABLE medida
  ADD CONSTRAINT fk_medida_paciente
  FOREIGN KEY (paciente_id, tenant_id)
  REFERENCES paciente (id, tenant_id);
```

O banco passa a **impedir fisicamente** o cruzamento. Se o código errar, o `INSERT` falha em vez de vazar dado.

### 5.5 Plano alimentar (fase futura)

```mermaid
erDiagram
    ALIMENTO ||--o{ MEDIDA_CASEIRA : "tem"
    PACIENTE ||--o{ PLANO_ALIMENTAR : "tem"
    PLANO_ALIMENTAR ||--o{ REFEICAO : "contém"
    REFEICAO ||--o{ ITEM_REFEICAO : "contém"
    ALIMENTO ||--o{ ITEM_REFEICAO : "usado em"

    ALIMENTO {
        uuid id PK
        uuid tenant_id FK "NULL = TACO global"
        string nome
        string grupo
        string fonte "TACO | PERSONALIZADO"
        decimal energia_kcal "por 100 g"
        decimal proteina_g
        decimal carboidrato_g
        decimal lipidio_g
        decimal fibra_g
    }
    PLANO_ALIMENTAR {
        uuid id PK
        uuid paciente_id FK
        uuid tenant_id FK
        int versao
        string titulo
        date data_inicio
        date data_fim
        decimal meta_kcal
        decimal meta_proteina_g
        decimal meta_carboidrato_g
        decimal meta_lipidio_g
        text orientacoes
        string status "RASCUNHO | ATIVO | ARQUIVADO"
    }
```

- Nutrientes sempre **por 100 g**; quem multiplica é o item.
- `alimento.tenant_id IS NULL` = TACO, catálogo global somente leitura. Preenchido = personalizado da clínica.
- Unicidade de alimento personalizado: `UNIQUE (tenant_id, nome)`. Em PostgreSQL, `NULL` não conflita com `NULL`, então a TACO precisa de índice parcial (`WHERE tenant_id IS NULL`) ou `UNIQUE NULLS NOT DISTINCT` (PG 15+).

### 5.6 Módulos futuros

| Tabela | Para quê |
|---|---|
| `servico_preco` | preços e pacotes por clínica |
| `pagamento` | cobranças e status |
| `mensagem_template` | texto base das mensagens |
| `mensagem_agendada` | fila de envio com tentativas e erro |
| `audit_log` | quem acessou o quê, com tenant e IP |
| `refresh_token` | hash do refresh, expiração e revogação |

---

## 6. Regras de negócio

1. **Fronteira de tenant.** Toda leitura e escrita de dado clínico é limitada ao tenant do token. Recurso de outro tenant = **404**.
2. **Paciente é da clínica.** `responsavel_id` é atribuição, não dono.
3. **Inativar, não apagar.** `ativo = false`. Exclusão/anonimização só a pedido do titular.
4. **Agenda.** A clínica não pode ter duas consultas sobrepostas com o mesmo profissional: `inicio1 < fim2 && fim1 > inicio2`.
5. **Plano versionado.** Editar plano ativo cria nova versão; a anterior vira `ARQUIVADO`.
6. **Totais recalculados.** Calorias e macros sempre somados dos itens, nunca digitados.
7. **TACO somente leitura.** Alimento personalizado é visível só no tenant que o criou.
8. **Consentimento antes de mensagem.** Sem consentimento ativo, nada é enviado; opt-out vale na hora.
9. **Cálculo é histórico.** Todo cálculo energético guarda as entradas que o geraram.

### 6.1 Fórmulas

- **IMC** = peso (kg) ÷ altura (m)² — na leitura, não armazenado.
- **TMB (Mifflin-St Jeor)**: homem `10×peso + 6,25×altura − 5×idade + 5`; mulher `10×peso + 6,25×altura − 5×idade − 161`.
- **GET** = TMB × fator de atividade (1,2 a 1,9).
- **Energia por grama**: carboidrato 4 kcal · proteína 4 kcal · lipídio 9 kcal.
- **Macros em gramas** = `kcal_meta × percentual ÷ kcal_por_grama`.

> A fórmula é decisão clínica da profissional. O enum `FormulaEnergetica` existe para trocar sem alterar schema.

---

## 7. API REST

Base `/api`. Tudo exige JWT, exceto `auth/registro` e `auth/login`.

| Área | Endpoints | Escopo |
|---|---|---|
| Auth | `POST /auth/registro` (cria tenant + admin), `POST /auth/login`, `POST /auth/refresh`, `GET /auth/me` | etapa 2 |
| Pacientes | `GET/POST /pacientes`, `GET/PUT /pacientes/{id}`, `PATCH /pacientes/{id}/inativar` | etapa 3 |
| Anamnese | `GET/POST /pacientes/{id}/anamneses` | etapa 4 |
| Medidas | `GET/POST /pacientes/{id}/medidas` | etapa 5 |
| Evolução | `GET /pacientes/{id}/evolucao` | etapa 5 |
| Cálculos | `POST /pacientes/{id}/calculos-energeticos` | etapa 6 |
| Consultas | `GET /consultas?inicio=&fim=`, `POST /consultas`, `PATCH /consultas/{id}/status` | fase futura |
| Alimentos | `GET /alimentos?busca=` | fase futura |
| Planos | `GET/POST /pacientes/{id}/planos`, `POST /planos/{id}/nova-versao` | fase futura |
| Financeiro | `GET/POST /servicos`, `GET/POST /pacientes/{id}/pagamentos` | fase futura |
| Admin | `GET/POST /admin/tenants`, `GET /admin/tenants/{tenantId}/pacientes` | fase futura |
| LGPD | `GET /pacientes/{id}/exportacao`, `POST /pacientes/{id}/anonimizar` | fase futura |

**Erros** (`ProblemDetail`, RFC 9457): 400 validação · 401 não autenticado · 403 papel insuficiente · 404 não encontrado **ou de outro tenant** · 409 conflito · 500 sem stack trace.

**Paginação** em toda listagem: `?page=0&size=20&sort=nome`.

**Regra de rota:** recurso filho sempre aninhado no pai (`/pacientes/{id}/medidas`). Rota solta de filho (`/medidas/{id}`) só se o service resolver o tenant pelo paciente — e é aí que nasce o vazamento.

---

## 8. Segurança e LGPD

**1. Token.** `HS256` com segredo de 32+ bytes em variável de ambiente. Claims: `sub` (usuário), `tid` (tenant), `perfil`, `iat`, `exp`. Acesso de ~15 min. Refresh com alguns dias, **hash no banco**, rotacionado e revogável.

**2. Senha.** BCrypt custo 12, mínimo 10 caracteres, e-mail normalizado. Login com mensagem genérica ("e-mail ou senha inválidos") e bloqueio após 5 tentativas.

**3. Contexto.** `TenantContext` populado no filtro e limpo em `finally`. Nenhum método público de service recebe `tenantId` do controller.

**4. Isolamento testado.** Teste de integração obrigatório: tenant A cria paciente; token de B recebe **404**. Um teste por recurso, incluindo listagem e contagem.

**5. Entrada.** Bean Validation em todo DTO, `@Valid` no controller. Nunca confiar no cliente.

**6. Erro.** Handler global; `include-stacktrace: never`. Log com ID, nunca com nome, telefone ou dado clínico.

**7. Segredos.** `.env` fora do Git, `.env.example` versionado com valores falsos.

**8. LGPD.** Demo público só com dados sintéticos. Ambiente real: HTTPS, backup criptografado, disco criptografado. Consentimento antes de contato; exportação e anonimização a pedido; retenção confirmada com o CRN.

---

## 9. Organização do código

```
nutri-app/
├── docs/
│   ├── adr/                # decisões registradas
│   └── BACKLOG.md
├── docker-compose.yml      # só o PostgreSQL
├── .env.example
└── README.md
```

Back-end por funcionalidade:

```
br.com.nutri/
├── config/          # segurança, beans
├── shared/
│   ├── tenant/      # TenantContext, filtro, provider
│   ├── erro/        # exceções e handler global
│   └── dto/         # PageResponse, ProblemDetail
├── auth/
├── usuario/
├── paciente/
├── anamnese/
├── medida/
├── evolucao/
├── calculo/
├── consulta/
├── alimento/
├── plano/
├── financeiro/
├── mensagem/
├── auditoria/
└── admin/
```

Dentro de cada pacote: `Controller`, `Service`, `Repository`, `Entity`, `dto/`.

**Regras de ouro:**

1. DTO no controller, entidade só dentro do service/repository.
2. Regra no Service.
3. Toda query de negócio carrega `tenant_id`.
4. Segredo só em variável de ambiente.

---

## 10. Plano de execução por etapas

A ordem não é negociável: **tenant e autenticação vêm antes do primeiro cadastro**, porque o tenant nasce no token. Fazer paciente antes de auth obriga a reescrever tudo depois.

**Como ler os prazos.** As horas abaixo são de **código e depuração**, não de calendário. "1 semana"
pressupõe 10 a 12 horas. Quem estuda à noite e estagia de dia tem, realisticamente, 8 a 10 horas
por semana — então o recorte de portfólio (etapas 0 a 8) leva de **9 a 12 semanas**, não 6.
Com 15 h/semana, encolhe para ~6.

| Ritmo | Horas/semana | Etapas 0–8 (~90,5 h) |
|---|---|---|
| 1 h por dia útil + sábado | ~8 h | ~12 semanas |
| 1,5 h por dia útil + fim de semana | ~12 h | ~8 semanas |
| Férias / dedicação alta | ~18 h | ~5 semanas |

**Calibragem:** registre as horas reais na etapa 1. Se você levou 16 h onde eu estimei 10,
multiplique o resto por 1,6 em vez de se culpar. A estimativa de quem já fez é melhor que a minha.

**Corte de emergência**, se o prazo apertar: etapas 0, 1, 2, 3 e 7 = ~54 h. Você perde o cálculo
energético e a auditoria, mas mantém o que a entrevista cobra: multi-tenancy provado, deploy público
e uma regra de negócio testada. Corte a etapa 6 e a 8 — nunca a 3 nem a 7.

Cada etapa termina com: migration aplicada, endpoint documentado, teste da regra principal, commit e card fechado.

**Granularidade:** cada etapa está quebrada em **cards de 1 a 2 h** no [board](https://github.com/users/Eu-Lucas-Hickmann/projects/3), um por sub-issue. São 63 cards, 90,5 h no total. Em semana com estágio e faculdade cabem **1 a 2 cards por dia útil** — 6 a 8 por semana, 8 a 12 h; as 63 sub-issues fecham em 9 a 12 semanas. Três cards por dia é ritmo de férias: 2 a 3 por dia, todo dia, dá 2 a 6 h/dia, o dobro do que cabe numa semana normal. A etapa fecha quando todas as sub-issues estiverem em `Pronto`.

### Etapa 0 — Decisões (2 h)

- [ ] Escrever `docs/adr/001-multi-tenant-shared-schema.md`: contexto, decisão, consequências.
- [ ] Escrever `docs/adr/002-tenant-vem-do-token.md`.
- [ ] Definir os três perfis: `SUPER_ADMIN`, `ADMIN`, `NUTRICIONISTA`.

**Aceite:** você explica em voz alta por que shared schema e por que o tenant não vem do corpo.

---

### Etapa 1 — Fundação (~10 h)

- [ ] Criar repositório público `nutri-app`, vazio, com `.gitignore` (`target/`, `.idea/`, `.env`, `*.dump`).
- [ ] `docker-compose.yml` com PostgreSQL 16 e volume.
- [ ] Spring Initializr: Web, Data JPA, PostgreSQL, Validation, Flyway, DevTools. **Sem Security ainda.**
- [ ] `application.yml` com `ddl-auto: validate`, `open-in-view: false` e env vars.
- [ ] `V1__cria_tenant.sql`, `V2__cria_usuario.sql` (com `tenant_id NOT NULL` e FK).
- [ ] Seed de desenvolvimento: tenant `demo` + um `SUPER_ADMIN` + um `ADMIN`, com hash BCrypt **pré-calculado** (constante no código). A dependência do Spring Security só entra na etapa 2 — não tente gerar hash com um encoder que ainda não existe.
- [ ] `GET /api/ping`.

**Aceite:** `docker compose up -d`, app sobe, log do Flyway aplica 2 migrations, `/api/ping` devolve `{"status":"ok"}`, `\dt` lista `tenant` e `usuario`.

---

### Etapa 2 — Autenticação e contexto de tenant (~20 h)

- [ ] Adicionar Spring Security + jjwt.
- [ ] `POST /api/auth/registro`: cria **tenant + primeiro ADMIN** na mesma transação.
- [ ] `POST /api/auth/login`: valida senha, devolve access + refresh.
- [ ] `JwtAuthenticationFilter`: valida token, extrai `tid`, popula `SecurityContext` **e** `TenantContext`.
- [ ] `TenantContext` com `ThreadLocal`, limpo em `finally`.
- [ ] `V3__cria_refresh_token.sql` (hash, expiração e revogação).
- [ ] `POST /api/auth/refresh` com hash no banco e rotação.
- [ ] `GET /api/auth/me`: devolve usuário e tenant do token.
- [ ] `SecurityFilterChain` stateless, `permitAll` só em `/auth/**` e `/ping`.

**Aceite:** registro cria tenant e usuário; login devolve token; `/me` com token válido mostra o tenant; sem token → 401; token de outro tenant não altera nada (ainda não há recurso).

**Commits:** `feat: registra tenant e admin`, `feat: autentica com jwt`, `feat: propaga tenant no contexto`.

---

### Etapa 3 — Paciente com isolamento provado (~13 h)

- [ ] `V4__cria_paciente.sql` com `tenant_id NOT NULL`, `responsavel_id` opcional e **unique composta `(id, tenant_id)`**.
- [ ] Entidade, repositório com `findByIdAndTenantId`, DTOs e service.
- [ ] `POST/GET/GET{id}/PUT` e `PATCH /inativar`.
- [ ] Service lê o tenant **do contexto**, nunca do controller.
- [ ] `PacienteNaoEncontradoException` → 404.
- [ ] **Teste de isolamento**: dois tenants, A cria, B recebe 404. Também na listagem e na contagem.

**Aceite:** `.\mvnw.cmd test` verde, incluindo o teste de isolamento. Postman: paciente criado com token A não aparece na listagem de B.

**Commits:** `feat: cria paciente por tenant`, `test: prova isolamento entre tenants`.

> Esta é a etapa que você leva para a entrevista. Todo o resto é repetição dela.

---

### Etapa 4 — Anamnese (~8 h)

- [ ] `V5__cria_anamnese.sql` com FK composta `(paciente_id, tenant_id)`.
- [ ] Rotas aninhadas `/pacientes/{id}/anamneses`.
- [ ] Service resolve o paciente **pelo tenant** antes de tocar na anamnese.

**Aceite:** tentar criar anamnese em paciente de outro tenant → 404; anamnese de outro tenant não aparece na listagem.

**Commit:** `feat: adiciona anamnese ao paciente`.

---

### Etapa 5 — Medidas, IMC e evolução (~11 h)

- [ ] `V6__cria_medida.sql` + `medida_item` (FK composta).
- [ ] CRUD de medida dentro do paciente.
- [ ] `GET /pacientes/{id}/evolucao`: série de peso e IMC por data, pronta para gráfico.
- [ ] Teste de cálculo de IMC (unidade, sem banco).

**Aceite:** duas medidas em datas diferentes devolvem série ordenada; IMC confere com cálculo manual.

**Commit:** `feat: registra medidas e serie de evolucao`.

---

### Etapa 6 — Cálculo energético (~8 h)

- [ ] `V7__cria_calculo_energetico.sql` com `tenant_id` e FK composta para `paciente`.
- [ ] `POST /pacientes/{id}/calculos-energeticos`: recebe peso, altura, idade, sexo, fator de atividade e fórmula.
- [ ] `CalculoEnergeticoService` isolado — **sem repositório**, recebe números e devolve números.
- [ ] Persistir o retrato (entradas + TMB + GET) e `GET /pacientes/{id}/calculos-energeticos`.
- [ ] Teste de unidade: Mifflin para homem e para mulher, com valores conferidos à mão.

**Aceite:** o teste passa sem subir banco; dois cálculos em datas diferentes aparecem no histórico.

**Por que essa etapa existe:** é a primeira regra puramente de domínio, sem CRUD em volta. Separar o cálculo do service do controller é o que permite testar sem Spring — e é a resposta para "por que não colocou tudo no controller".

**Commit:** `feat: calcula tmb e get por paciente`.

---

### Etapa 7 — Deploy do demo (~9 h)

- [ ] `Dockerfile` multi-stage.
- [ ] Neon (PostgreSQL gratuito) + Render (Docker gratuito).
- [ ] Variáveis: `DB_URL`, `DB_USER`, `DB_PASSWORD`, `JWT_SECRET`, `SPRING_PROFILES_ACTIVE=demo`.
- [ ] Perfil `demo`: Swagger **ligado**, seed com dois tenants fictícios e pacientes sintéticos.
- [ ] Perfil `prod`: Swagger desligado, Actuator só `health`.
- [ ] Smoke test com `curl`: registro → login → criar paciente → listar.

**Aceite:** URL pública responde; dois tenants de demonstração não se enxergam; dados persistem após restart.

**Commit:** `chore: publica demo com dados sinteticos`.

---

### Etapa 8 — Admin e auditoria (~11 h)

- [ ] `V8__cria_audit_log.sql`.
- [ ] `/api/admin/**` só para `SUPER_ADMIN`.
- [ ] Toda leitura cross-tenant grava `audit_log` (quem, qual tenant, quando, IP).
- [ ] Endpoint de listagem de tenants.

**Aceite:** `ADMIN` de clínica recebe 403 em `/admin/**`; acesso do `SUPER_ADMIN` aparece na auditoria.

**Commit:** `feat: adiciona admin com auditoria`.

---

### Depois do portfólio

| Fase | Entrega |
|---|---|
| Plano alimentar | TACO, refeições, itens, substituições, versionamento |
| Consultas | agenda com a regra de sobreposição |
| Financeiro | serviços e pagamentos por tenant |
| Mensagens | fila, `@Scheduled`, consentimento, retentativa (**atenção ao item 4 da seção 2.4**) |
| LGPD | exportação e anonimização por paciente |

---

## 11. Fluxo de trabalho

- `main` estável; nada de commit direto.
- Um card = uma branch = um PR. Exemplo: card #38 → `feat/38-paciente-service`.
- Commit no padrão: `feat:`, `fix:`, `test:`, `docs:`, `chore:`.
- PR mesmo sozinho, com `Closes #38` no corpo.
- Kanban: **Backlog → Fazendo → Revisão/Teste → Pronto**, com no máximo 2 cards em "Fazendo".
  Puxe o próximo card só quando fechar o anterior.
- Card fechado = código na `main` + teste passando + sub-issue em `Pronto`.
- Uma decisão por etapa em `docs/adr/`, meia página: contexto, decisão, consequência.

Passo a passo dos comandos, do branch ao merge (e o que fazer quando dá errado): [`docs/GIT-FLUXO.md`](docs/GIT-FLUXO.md).

---

## 12. Como rodar

### 12.1 Pré-requisitos

JDK 21+ · Docker · Git · IntelliJ IDEA Community ou VS Code · Insomnia/Postman · DBeaver.

### 12.2 Banco

```yaml
services:
  postgres:
    image: postgres:16
    container_name: nutri-pg
    environment:
      POSTGRES_DB: nutri
      POSTGRES_USER: nutri_app
      POSTGRES_PASSWORD: nutri_app
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

```bash
docker compose up -d
docker exec -it nutri-pg createdb -U nutri_app nutri_test
```

### 12.3 Configuração

```yaml
spring:
  application:
    name: nutri-app
  datasource:
    url: jdbc:postgresql://${DB_HOST:localhost}:${DB_PORT:5432}/${DB_NAME:nutri}
    username: ${DB_USER}
    password: ${DB_PASSWORD}
  jpa:
    open-in-view: false
    hibernate:
      ddl-auto: validate
  flyway:
    enabled: true

server:
  error:
    include-stacktrace: never
    include-message: never
```

`.env.example`:

```properties
DB_HOST=localhost
DB_PORT=5432
DB_NAME=nutri
DB_USER=nutri_app
DB_PASSWORD=troque-esta-senha
JWT_SECRET=gere-um-valor-aleatorio-com-pelo-menos-32-bytes
```

### 12.4 Migrations

`V2__cria_usuario.sql` (trecho):

```sql
CREATE TABLE usuario (
    id                UUID         PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id         UUID         NOT NULL REFERENCES tenant(id),
    nome              VARCHAR(150) NOT NULL,
    email             VARCHAR(150) NOT NULL UNIQUE,
    senha_hash        VARCHAR(100) NOT NULL,
    perfil            VARCHAR(20)  NOT NULL DEFAULT 'NUTRICIONISTA'
                      CHECK (perfil IN ('SUPER_ADMIN', 'ADMIN', 'NUTRICIONISTA')),
    crn               VARCHAR(30),
    telefone          VARCHAR(20),
    ativo             BOOLEAN      NOT NULL DEFAULT TRUE,
    tentativas_falhas INT          NOT NULL DEFAULT 0,
    bloqueado_ate     TIMESTAMPTZ,
    criado_em         TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_usuario_tenant ON usuario (tenant_id);
```

> **Nunca edite migration aplicada.** Mudou? `V9__...`.
> `Unsupported Database: PostgreSQL` → falta `org.flywaydb:flyway-database-postgresql`.
> Seed só em perfil `dev`/`demo` (`CommandLineRunner`), nunca em `prod`.

---

## 13. Fora de escopo

- **Front-end**: nenhuma tela, template, arquivo estático ou CORS liberado.
- PDF do plano (fica para depois, como endpoint próprio).
- Fotos de paciente (upload é superfície de ataque; fase futura).
- Login de paciente, app mobile.
- Schema por tenant ou banco por tenant.
- RLS no PostgreSQL (evolução citada em 2.5).
- Microsserviços, mensageria, cache distribuído.
- API oficial do WhatsApp.

---

## 14. Como falar deste projeto

**"O sistema é multi-tenant?"**
> "É. Uma conta é uma clínica, e o tenant é a fronteira dos dados. O `tenant_id` viaja no JWT e é aplicado no service; nenhum endpoint aceita tenant do cliente. A exceção é o super admin, que atravessa tenants por rotas separadas e com auditoria."

**"Como você garante que um cliente não vê o dado do outro?"**
> "Três camadas: o tenant só vem do token, todo repository de negócio usa `findByIdAndTenantId`, e o banco tem FK composta `(paciente_id, tenant_id)`, então nem um insert errado consegue cruzar. Além disso, um teste de integração com dois tenants prova o 404."

**"Por que shared schema e não schema por tenant?"**
> "Custo operacional. Com schema por tenant, cada migration roda N vezes e cada tenant novo é um provisionamento. Shared schema resolve com uma coluna e um filtro. Se um dia houver exigência contratual de isolamento físico, aí sim banco por tenant."

**"E se alguém esquecer o filtro?"**
> "É o risco real desse modelo. Por isso a FK composta no banco, o teste de isolamento por recurso, e o caminho de evolução é RLS no PostgreSQL, onde o próprio banco aplica a política."

**"Por que o paciente pertence ao tenant e não ao usuário?"**
> "Porque clínica não perde prontuário quando um profissional sai. O `responsavel_id` é atribuição; o dono do dado é a clínica."

**"O que você faria diferente?"**
> Resposta real, tirada do seu diário de bordo — não de manual.
