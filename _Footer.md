# 🏠 Wiki Consolidada — Central de Manutenção 4.0 (SGM)

Bem-vindo à documentação unificada do **Sistema de Gerenciamento de Manutenção (SGM)** desenvolvido para a empresa **Dilly Sports** como parte do Projeto Integrador do 1º Semestre de ADS — SENAI.

---

## 📌 Sobre o Projeto

O SGM é uma plataforma web que **centraliza e digitaliza** todo o ciclo de manutenção industrial, substituindo o processo manual e descentralizado por um fluxo organizado, rastreável e baseado em dados. O sistema foi projetado para atender quatro áreas da fábrica:

- 🏭 **Operação Industrial** — Abertura de chamados pelo operador
- 🔧 **Manutenção** — Execução e registro técnico das intervenções
- 📦 **Almoxarifado** — Controle de estoque, materiais e ferramentas
- 📊 **Administração** — Indicadores, auditoria e gestão de cadastros

---

## 📚 Índice da Wiki

### Documentação Funcional

| Seção | Descrição |
| :--- | :--- |
| [Manual do Usuário](#-manual-do-usuário) | Guia prático completo separado por perfil de acesso (Operador, Técnico, Almoxarife, Administrador) |

### Documentação Técnica

| Seção | Descrição |
| :--- | :--- |
| [Arquitetura e Dados](#-arquitetura-e-dados) | Arquitetura da aplicação, modelo de persistência (LocalStorage + PostgreSQL) e fluxograma de processos |
| [Guia de Instalação](#-guia-de-instalação) | Passo a passo para configurar o ambiente de desenvolvimento e execução |

### Documentos de Engenharia

| Documento | Localização |
| :--- | :--- |
| [PRD — Product Requirements Document](../PRD.md) | Visão do produto, personas, escopo funcional, restrições e KPIs |
| [Levantamento de Requisitos](../Levantamento_Requisitos.md) | Requisitos funcionais, não-funcionais, regras de negócio e matriz de permissões |
| [Documentação do Banco de Dados](../../database/Documentacao-Banco.md) | Dicionário de dados, DDL, relacionamentos e consultas SQL |

---

## 🔄 Fluxo Resumido do Sistema

```
Operador                    Sistema                     Técnico
   │                           │                           │
   ├── Identifica falha ──────▶│                           │
   ├── Abre OS ───────────────▶│── Calcula criticidade     │
   │                           │── Salva OS (Aberta) ─────▶│
   │                           │                           ├── Visualiza fila
   │                           │                           ├── Assume OS
   │                           │                           ├── Solicita materiais ──┐
   │                           │                           │                        │
   │                           │   Almoxarife ◀────────────┘                        │
   │                           │      │                                             │
   │                           │      ├── Libera materiais                          │
   │                           │      ├── Gera cautela                              │
   │                           │      └── Controla devoluções                       │
   │                           │                           │                        │
   │                           │                           ├── Finaliza manutenção  │
   │                           │── Gera log automático ◀───┤                        │
   │                           │                           │                        │
   │   Administrador           │                           │                        │
   │      │                    │                           │                        │
   │      ├── Dashboard KPIs ◀─┤                           │                        │
   │      ├── Histórico ◀──────┤                           │                        │
   │      └── Gestão cadastros │                           │                        │
```

---

## 👥 Equipe

| Nome | GitHub | Função |
| :--- | :--- | :--- |
| Gustavo Tucci | [@GustavoTucci](https://github.com/GustavoTucci) | Front-End, Documentação |
| Vitor Fazano | [@vfazano](https://github.com/vfazano) | Banco de Dados, Documentação |
| Paulo Poppes | [@paulopoppes-hash](https://github.com/paulopoppes-hash) | Front-End |
| Samuel Cardia | [@ScardiaSam34](https://github.com/ScardiaSam34) | Front-End |

---

## 🎓 Informações Acadêmicas

- **Curso:** Análise e Desenvolvimento de Sistemas (ADS)
- **Instituição:** SENAI
- **Semestre:** 1º Semestre — 2026
- **Empresa Parceira:** Dilly Sports — Brejo Santo, CE
- **Vigência:** 02/03/2026 a 02/03/2028

<div style="page-break-after: always;"></div>
<br>

---

# 📖 Manual do Usuário

## Sistema de Gerenciamento de Manutenção (SGM) — Central de Manutenção 4.0

Este manual descreve as funcionalidades do SGM de forma prática, organizado pelos quatro perfis de acesso do sistema.

---

## Sumário

- [1. Acesso ao Sistema (Login)](#1-acesso-ao-sistema-login)
- [2. Perfil: Operador (Chão de Fábrica)](#2-perfil-operador-chão-de-fábrica)
- [3. Perfil: Técnico de Manutenção](#3-perfil-técnico-de-manutenção)
- [4. Perfil: Almoxarife (Estoque)](#4-perfil-almoxarife-estoque)
- [5. Perfil: Administrador Geral](#5-perfil-administrador-geral)

---

## 1. Acesso ao Sistema (Login)

**Tela:** `login.html`

### Como acessar

1. Abra o arquivo `login.html` no navegador.
2. Na tela inicial, são exibidos **quatro cards de perfil**:
   - 🛡️ Administrador
   - 🔧 Técnico
   - 📦 Almoxarifado
   - 👤 Usuário (Operador)
3. Clique no card correspondente ao seu perfil de acesso.
4. Preencha o campo **Matrícula ou E-mail** e a **Senha**.
5. Clique em **Entrar**.

### Credenciais de teste

| Perfil | Matrícula | Email | Senha |
| :--- | :--- | :--- | :--- |
| Administrador | 1001 | admin@fabrica.com | 123456 |
| Técnico | 2001 | carlos@fabrica.com | senha123 |
| Almoxarife | 3001 | marcos@fabrica.com | senha123 |
| Operador | 4001 | wanderillo@fabrica.com | senha123 |

> **Nota:** O botão **Voltar** (←) retorna à tela de seleção de perfil sem perder dados.

---

## 2. Perfil: Operador (Chão de Fábrica)

O operador é o funcionário que opera máquinas nos setores produtivos. Suas telas permitem **abrir chamados** e **acompanhar o andamento**.

---

### 2.1 Abertura de Ordem de Serviço

**Tela:** `Usuario/U_AberturaOS.html`

Esta é a tela principal do operador, onde ele reporta problemas encontrados nas máquinas.

#### Passo a passo

1. **Selecionar Ativo/Equipamento:** Escolha a máquina com defeito na lista suspensa. Os equipamentos são identificados por uma **Tag** (ex: MQ-01) e nome descritivo.

2. **Selecionar Setor:** O setor é preenchido automaticamente com base no equipamento selecionado (ex: Costura, Montagem, Corte).

3. **Informar Tipo de Falha:** Selecione o tipo de problema identificado:
   - Elétrica
   - Mecânica
   - Hidráulica
   - Pneumática
   - Outra

4. **Informar Condição da Máquina:** Selecione o estado atual da máquina:
   - **Parada Total** → Criticidade **Alta** (automática)
   - **Funcionando com Restrição** → Criticidade **Média** (automática)
   - **Operando com Ruído/Vibração** → Criticidade **Baixa** (automática)

5. **Descrever o Problema:** Preencha o campo de texto livre com detalhes sobre o defeito observado.

6. **Clique em "Abrir OS":** O sistema registra a OS com:
   - Status: **Aberta**
   - Data/hora: momento do registro
   - Criticidade: calculada automaticamente
   - Código: gerado automaticamente (ex: OS-2026-104)

> **⚠️ Atenção:** A criticidade é calculada automaticamente pelo sistema com base na condição da máquina e na classificação do equipamento. Equipamentos marcados como **críticos** pelo administrador terão criticidade elevada mesmo com falhas menores.

---

### 2.2 Acompanhamento de Chamados

**Tela:** `Usuario/U_Chamados.html`

Nesta tela, o operador visualiza todas as OS que ele abriu e acompanha o progresso.

#### Informações exibidas

Para cada chamado, são exibidos:
- **Código da OS** (ex: OS-2026-102)
- **Equipamento** (ex: Prensa Hidráulica de Solado)
- **Tipo de Falha** (ex: Elétrica)
- **Criticidade** (Alta / Média / Baixa) com indicação visual por cor
- **Status atual:**
  - 🟡 **Aberta** — Aguardando técnico
  - 🔵 **Em Andamento** — Técnico trabalhando
  - 🟢 **Concluído** — Manutenção finalizada
- **Data de abertura**
- **Técnico responsável** (se já atribuído)

---

## 3. Perfil: Técnico de Manutenção

O técnico é o profissional responsável pela execução dos reparos. Ele possui duas telas principais: a fila geral de chamados e o gerenciamento de suas OS.

---

### 3.1 Painel do Técnico (Fila de Chamados)

**Tela:** `Tecnico/T_Painel.html`

O painel exibe todas as Ordens de Serviço abertas na fábrica, organizadas por prioridade.

#### Funcionalidades

1. **Visualizar Fila Priorizada:**
   - As OS são ordenadas automaticamente por criticidade (Alta → Média → Baixa).
   - Cards de OS exibem: código, equipamento, setor, tipo de falha, criticidade, data e descrição resumida.

2. **Assumir OS:**
   - Clique no botão **"Assumir OS"** no card desejado.
   - O sistema altera o status para **"Em Andamento"** e registra a data/hora de início.
   - A OS passa a aparecer na tela "Minhas OS" do técnico.

3. **Filtros disponíveis:**
   - Por tipo de falha (Elétrica, Mecânica, etc.)
   - Por setor (Costura, Montagem, etc.)
   - Por criticidade (Alta, Média, Baixa)

---

### 3.2 Minhas Ordens de Serviço

**Tela:** `Tecnico/T_MinhasOS.html`

Painel exclusivo com as OS atribuídas ao técnico logado.

#### Funcionalidades

1. **Visualizar detalhes da OS:**
   - Código, equipamento, tipo de falha, criticidade, data de abertura, descrição do problema.

2. **Solicitar Material/Ferramenta:**
   - Clique em **"Solicitar Material"**.
   - Escolha entre:
     - **Item Avulso** — Selecione o item do estoque individualmente.
     - **Kit Completo** — Selecione um kit padrão pré-montado (ex: Kit Mecânica Avançada #01).
   - A requisição é enviada ao almoxarife com status **"Pendente"**.

3. **Finalizar Manutenção:**
   - Preencha o campo **"Diagnóstico Técnico / Parecer"** com:
     - Causa raiz identificada
     - Ações realizadas
     - Peças substituídas
   - Clique em **"Encerrar Manutenção"**.
   - O sistema:
     - Altera o status da OS para **"Concluído"**
     - Registra a data de fechamento
     - Gera automaticamente um log no histórico da máquina

> **⚠️ Importante:** Não é possível encerrar uma manutenção sem preencher o diagnóstico técnico (Regra de Negócio RN-02).

---

## 4. Perfil: Almoxarife (Estoque)

O almoxarife é responsável pelo controle de peças, materiais e ferramentas utilizadas na manutenção.

---

### 4.1 Painel do Almoxarifado

**Tela:** `Almoxarifado/Alm_Painel.html`

Esta é a tela principal do almoxarife, concentrando todas as funcionalidades em um único painel com seções organizadas.

#### Seção: Fila de Requisições

Exibe as requisições de materiais feitas pelos técnicos, com status e detalhes:

| Informação | Descrição |
| :--- | :--- |
| OS vinculada | Código da OS que originou a requisição |
| Técnico solicitante | Nome do técnico que pediu o material |
| Tipo | Item Avulso ou Kit Completo |
| Item solicitado | Nome do item ou kit |
| Status | Pendente → Liberado |

**Ações disponíveis:**
- **Baixar e Entregar:** Aprova a requisição. O sistema:
  - Decrementa o estoque dos itens liberados
  - Gera uma **cautela de retorno** (código #RET-XXX) para ferramentas
  - Altera o status da requisição para "Liberado"

#### Seção: Cautelas Ativas (Ferramentas em Campo)

Lista todas as ferramentas emprestadas que ainda não foram devolvidas:

| Informação | Descrição |
| :--- | :--- |
| Código de retorno | Identificador único da cautela (ex: #RET-849) |
| Ferramenta/Item | Nome do item emprestado |
| Técnico em campo | Nome do técnico que retirou |
| Data da retirada | Quando o item foi liberado |
| Status | "Em campo com técnico" / "Devolvido" |

**Ações disponíveis:**
- **Confirmar Recebimento (Devolução):**
  - O almoxarife clica ao receber fisicamente a ferramenta.
  - O sistema incrementa o estoque e marca a cautela como "Devolvido".

#### Seção: Inventário e Alertas

Visão completa do estoque de itens:

- **Quantidade atual** e **quantidade mínima** de cada item
- **Localização** no almoxarifado (ex: Prateleira A1, Gaveta 3)
- **Alerta visual** (ícone/cor vermelha) para itens com estoque abaixo do mínimo
- **Categoria:** Peça de Reposição, Ferramenta Avulsa, Kit Ferramentas

#### Seção: Cadastro e Entrada de Itens

- **Cadastrar novo item:** Permite registrar novos materiais no sistema com código, nome, categoria, localização e quantidades.
- **Registrar entrada:** Registra novas entradas de estoque associando a nota fiscal de compra (chave NF-e).

---

## 5. Perfil: Administrador Geral

O administrador possui visão gerencial completa e permissões para configurar o sistema.

---

### 5.1 Dashboard Administrativo

**Tela:** `Administrador/Adm_Painel.html`

Painel principal com indicadores consolidados da manutenção.

#### Indicadores exibidos

- **Total de OS** por status (Abertas, Em Andamento, Concluídas)
- **Distribuição por criticidade** (Alta, Média, Baixa)
- **OS por técnico** (carga de trabalho de cada profissional)
- **OS por setor** (setores com mais demanda)

#### Funcionalidades adicionais

1. **Reatribuir Técnico:**
   - No card de uma OS, o administrador pode alterar o técnico responsável diretamente (reatribuição inline).
   - Útil para redistribuir carga ou designar especialista.

2. **Filtros Avançados:**
   - Por data (período de abertura)
   - Por status (Aberta, Em Andamento, Concluída)
   - Por técnico
   - Por equipamento
   - Por criticidade/prioridade

---

### 5.2 Gestão de Usuários

**Tela:** `Administrador/Adm_Usuarios.html`

CRUD completo de usuários do sistema.

#### Operações

| Operação | Descrição |
| :--- | :--- |
| **Criar** | Cadastra um novo usuário com nome, email, matrícula, senha, cargo (perfil) e status |
| **Consultar** | Lista todos os usuários com filtro por cargo e status |
| **Atualizar** | Permite editar nome, email, cargo e status de um usuário existente |
| **Excluir/Inativar** | Altera o status do usuário para "Inativo" (exclusão lógica) |

**Perfis de cargo disponíveis:**
- Administrador
- Técnico
- Almoxarife
- Operador

---

### 5.3 Histórico de Manutenções por Máquina

**Tela:** `Administrador/Adm_Historico.html`

Consulta cronológica de todas as intervenções realizadas em cada equipamento.

#### Informações disponíveis por intervenção

- Data e hora da manutenção
- Tipo de falha (Elétrica, Mecânica, etc.)
- Técnico responsável
- Peças utilizadas
- Diagnóstico técnico / relato da intervenção

#### Utilidade

- **Análise de falhas recorrentes:** Identificar máquinas que apresentam o mesmo tipo de problema repetidamente.
- **Planejamento de manutenção preventiva:** Usar o histórico para antecipar intervenções.
- **Auditoria:** Rastrear todas as ações realizadas em um equipamento específico.

---

### 5.4 Gestão de Kits de Ferramentas Padrão

**Tela:** `Administrador/Adm_Kits.html`

Gerenciamento de conjuntos pré-montados de ferramentas utilizados pelos técnicos.

#### Funcionalidades

- **Visualizar kits existentes:** Lista com nome, descrição, máquina vinculada e status.
- **Criar novo kit:** Define um nome, descrição, e seleciona os itens do estoque que compõem o kit com as quantidades necessárias.
- **Editar composição:** Adicionar ou remover itens de um kit existente.

#### Exemplos de kits padrão

| Kit | Composição | Máquina Vinculada |
| :--- | :--- | :--- |
| Kit Mecânica Avançada #01 | Jogo Chaves Allen, Chave Inglesa 10", Martelo de Retrocesso | Prensa MQ-02 |
| Kit Mecânica Avançada #02 | Jogo Chaves Allen, Chave Inglesa 10", Alicate de Pressão | Prensa MQ-02 |
| Kit Calibração Elétrica Flash | Multímetro Fluke 179, Alicate Amperímetro, Chaves Isoladas | Injetora MQ-09 |

---

## Dicas Gerais de Uso

> **💡 Dica 1:** O sistema funciona 100% offline. Todos os dados são salvos no navegador (LocalStorage). Limpar os dados do navegador irá apagar todas as informações do sistema.

> **💡 Dica 2:** Ao acessar o sistema pela primeira vez, os dados de demonstração (usuários, equipamentos, OS de exemplo) são carregados automaticamente.

> **💡 Dica 3:** Utilize os filtros disponíveis em cada tela para localizar rapidamente a informação desejada.

> **⚠️ Atenção:** Este sistema foi desenvolvido como protótipo acadêmico. Em um ambiente de produção, recomenda-se a migração para o banco de dados PostgreSQL (scripts SQL já disponíveis na pasta `database/`).

<div style="page-break-after: always;"></div>
<br>

---

# 🏗️ Arquitetura e Dados

## Sistema de Gerenciamento de Manutenção (SGM)

Este documento descreve a arquitetura técnica do SGM, o modelo de persistência (dual: LocalStorage e PostgreSQL), a estrutura do banco de dados e o fluxograma completo de processos.

---

## 1. Visão Geral da Arquitetura

O SGM adota uma arquitetura de **aplicação web estática (client-side)** com persistência dual:

```
┌─────────────────────────────────────────────────────────────────────┐
│                        NAVEGADOR WEB                                │
│                                                                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐  │
│  │  login.html  │  │  Telas por   │  │      mockDb.js           │  │
│  │  login.css   │  │  Perfil      │  │  (Camada de Dados)       │  │
│  │  login.js    │  │  (.html/.css) │  │                          │  │
│  └──────────────┘  └──────┬───────┘  │  • CRUD genérico         │  │
│                           │          │  • Normalização           │  │
│                           │          │  • Regras de negócio      │  │
│                           ▼          │  • Seed de dados iniciais │  │
│                    ┌──────────────┐  └────────────┬───────────────┘  │
│                    │  JavaScript  │               │                  │
│                    │  por tela    │◀──────────────┘                  │
│                    │  (.js)       │                                  │
│                    └──────┬───────┘                                  │
│                           │                                         │
│                           ▼                                         │
│                    ┌──────────────┐                                  │
│                    │ LocalStorage │  ← Persistência offline          │
│                    │ (sgm_*)     │                                  │
│                    └──────────────┘                                  │
└─────────────────────────────────────────────────────────────────────┘

                    ─ ─ ─ ─ ─ ─ ─ ─ ─ ─
                    Alternativa Produção
                    ─ ─ ─ ─ ─ ─ ─ ─ ─ ─

┌─────────────────────────────────────────────────────────────────────┐
│                     DOCKER (docker-compose.yml)                     │
│                                                                     │
│  ┌─────────────────────┐       ┌─────────────────────┐             │
│  │  PostgreSQL 15       │       │  pgAdmin 4           │             │
│  │  (porta 5432)        │◀─────│  (porta 8080)        │             │
│  │                      │       │                      │             │
│  │  DB: pi_primeiro_    │       │  Interface web para  │             │
│  │      semestre        │       │  administração SQL   │             │
│  │                      │       │                      │             │
│  │  Scripts:            │       └─────────────────────┘             │
│  │  • create_table.sql  │                                           │
│  │  • views.sql         │                                           │
│  └─────────────────────┘                                           │
└─────────────────────────────────────────────────────────────────────┘
```

### 1.1 Por que arquitetura dual?

| Modo | Quando Usar | Vantagem |
| :--- | :--- | :--- |
| **LocalStorage (Simulação)** | Desenvolvimento, demonstrações, chão de fábrica sem servidor | Funciona 100% offline, sem instalação |
| **PostgreSQL (Produção)** | Ambiente de produção com servidor dedicado | Integridade referencial real, multi-usuário, consultas complexas |

---

## 2. Camada de Dados: mockDb.js

O arquivo `mockDb.js` é o **coração da persistência local** do sistema. Ele simula um banco de dados relacional usando o `LocalStorage` do navegador.

### 2.1 Chaves de Armazenamento

Todas as tabelas utilizam o prefixo `sgm_` para evitar conflitos com outros dados do navegador:

| Chave LocalStorage | Tabela Equivalente (PostgreSQL) | Descrição |
| :--- | :--- | :--- |
| `sgm_usuarios` | `usuarios` | Cadastro de todos os usuários do sistema |
| `sgm_equipamentos` | `equipamentos` | Ativos industriais monitorados |
| `sgm_itens_almoxarifado` | `itens_almoxarifado` | Estoque de peças e ferramentas |
| `sgm_kits_padrao` | `kits_padrao` | Kits pré-montados de ferramentas |
| `sgm_ordens_servico` | `ordens_servico` | Ordens de Serviço de manutenção |
| `sgm_requisicoes_materiais` | `requisicoes_materiais` | Solicitações de materiais/ferramentas |
| `sgm_controle_ferramental` | `controle_ferramental` | Cautelas de empréstimos de ferramentas |
| `sgm_historico_maquinas` | — (gerado a partir de logs) | Histórico cronológico por equipamento |
| `sgm_logged_user` | — (sessão) | Usuário autenticado na sessão atual |

### 2.2 Funcionalidades Principais

| Função | Descrição |
| :--- | :--- |
| `init()` | Inicializa o banco com dados padrão (seed) se estiver vazio |
| `migrate()` | Normaliza todos os registros existentes para o esquema mais recente |
| `normalizarUsuario()` | Garante campos obrigatórios em registros de usuários |
| `normalizarEquipamento()` | Padroniza campos como `status_operacional` e `critico` |
| `normalizarCriticidade()` | Calcula a criticidade da OS com base na condição e no equipamento |
| `normalizarRequisicao()` | Garante estrutura consistente dos itens solicitados |
| `getUsuarios()` / `setLoggedUser()` | Leitura/escrita de sessão e dados de usuários |

### 2.3 Dados Iniciais (Seed)

Ao acessar o sistema pela primeira vez, o `mockDb.init()` carrega automaticamente:

| Entidade | Quantidade | Exemplos |
| :--- | :--- | :--- |
| Usuários | 4 | Admin SGM, Carlos Silva (Técnico), Marcos Souza (Almoxarife), Wanderillo (Operador) |
| Equipamentos | 6 | Máquina de Costura (MQ-01), Prensa Hidráulica (MQ-02), Chanfradora (MQ-03), etc. |
| Itens de Estoque | 30+ | Ferramentas avulsas (chaves, alicates, furadeira) e peças de reposição (rolamentos, correias, sensores) |
| Kits Padrão | 3 | Kit Mecânica Avançada #01/#02, Kit Calibração Elétrica Flash |
| Ordens de Serviço | 3 | OS-2026-102 (Em Andamento), OS-2026-099 (Aberta), OS-2026-101 (Aberta) |
| Requisições | 2 | Kit para OS-102, Multímetro para OS-102 |
| Cautelas | 1 | Kit Mecânica #02 em campo com Carlos Silva |

---

## 3. Banco de Dados PostgreSQL

### 3.1 Informações Gerais

| Atributo | Valor |
| :--- | :--- |
| **SGBD** | PostgreSQL 15 (Alpine) |
| **Modelo** | Relacional |
| **Normalização** | Até a 3ª Forma Normal (3FN) |
| **Quantidade de Tabelas** | 12 |
| **Nome do Banco** | `pi_primeiro_semestre` |

### 3.2 Modelo Entidade-Relacionamento

```mermaid
erDiagram
    USUARIOS ||--o{ ORDENS_SERVICO : "solicita (solicitante_id)"
    USUARIOS ||--o{ ORDENS_SERVICO : "atende (tecnico_id)"
    USUARIOS ||--o{ REQUISICOES_MATERIAIS : "solicita"
    USUARIOS ||--o{ CONTROLE_FERRAMENTAL : "retira"
    USUARIOS ||--o{ CONTROLE_FERRAMENTAL : "recebe como almoxarife"
    USUARIOS ||--o{ ENTRADAS_ESTOQUE : "registra"

    EQUIPAMENTOS ||--o{ ORDENS_SERVICO : "possui"

    ORDENS_SERVICO ||--o{ REQUISICOES_MATERIAIS : "gera"

    REQUISICOES_MATERIAIS ||--o{ ITENS_REQUISICAO : "contém"
    REQUISICOES_MATERIAIS ||--o{ CONTROLE_FERRAMENTAL : "origina"

    ITENS_ALMOXARIFADO ||--o{ ITENS_REQUISICAO : "referencia"
    ITENS_ALMOXARIFADO ||--o{ CONTROLE_FERRAMENTAL : "empresta"
    ITENS_ALMOXARIFADO ||--o{ ITENS_COMPOSICAO_KIT : "compõe"
    ITENS_ALMOXARIFADO ||--o{ ITENS_ENTRADA_ESTOQUE : "recebe"

    KITS_PADRAO ||--o{ ITENS_COMPOSICAO_KIT : "formado por"

    ENTRADAS_ESTOQUE ||--o{ ITENS_ENTRADA_ESTOQUE : "registra itens"

    USUARIOS {
        int id PK
        varchar nome
        varchar email
        varchar senha
        varchar cargo
        varchar status_usuario
        timestamp data_cadastro
    }

    EQUIPAMENTOS {
        varchar tag PK
        varchar nome
        varchar setor
        boolean critico
        varchar status_equipamento
    }

    MAQUINAS {
        varchar codigo PK
        varchar nome
        boolean ativa
        timestamp data_cadastro
    }

    ORDENS_SERVICO {
        int id PK
        varchar codigo_os
        varchar equipamento_tag FK
        varchar tipo_falha
        text descricao_problema
        int solicitante_id FK
        int tecnico_id FK
        varchar status_os
        timestamp data_abertura
        timestamp data_inicio_manutencao
        timestamp data_fechamento
        text diagnostico_tecnico
    }

    REQUISICOES_MATERIAIS {
        int id PK
        int os_id FK
        int tecnico_id FK
        varchar status_requisicao
        timestamp data_solicitacao
    }

    ITENS_REQUISICAO {
        int id PK
        int requisicao_id FK
        varchar item_codigo FK
        int quantidade_solicitada
        varchar tipo_solicitacao
    }

    ITENS_ALMOXARIFADO {
        varchar codigo PK
        varchar nome
        varchar categoria
        int qtd_atual
        int qtd_minima
        varchar localizacao
        timestamp data_atualizacao
    }

    CONTROLE_FERRAMENTAL {
        int id PK
        varchar codigo_retorno
        int requisicao_id FK
        int tecnico_id FK
        varchar item_codigo FK
        varchar status_ativo
        timestamp data_retirada
        timestamp data_devolucao
        int almoxarife_id FK
    }

    KITS_PADRAO {
        int id PK
        varchar nome_kit
        text descricao
    }

    ITENS_COMPOSICAO_KIT {
        int id PK
        int kit_id FK
        varchar item_codigo FK
        int quantidade_necessaria
    }

    ENTRADAS_ESTOQUE {
        int id PK
        varchar tipo_entrada
        varchar chave_nfe
        timestamp data_entrada
        int almoxarife_id FK
    }

    ITENS_ENTRADA_ESTOQUE {
        int id PK
        int entrada_id FK
        varchar item_codigo FK
        int quantidade
    }
```

### 3.3 Relacionamentos Principais

| Origem | Destino | Cardinalidade | Descrição |
| :--- | :--- | :---: | :--- |
| `usuarios` | `ordens_servico` | 1:N | Um usuário pode abrir ou atender várias OS |
| `equipamentos` | `ordens_servico` | 1:N | Um equipamento pode ter várias intervenções |
| `ordens_servico` | `requisicoes_materiais` | 1:N | Uma OS pode gerar várias requisições |
| `requisicoes_materiais` | `itens_requisicao` | 1:N | Uma requisição pode ter vários itens |
| `kits_padrao` | `itens_composicao_kit` | 1:N | Um kit é composto por vários itens |
| `entradas_estoque` | `itens_entrada_estoque` | 1:N | Uma entrada pode conter vários itens |
| `requisicoes_materiais` | `controle_ferramental` | 1:N | Uma requisição pode gerar várias cautelas |

### 3.4 Views Analíticas

O banco PostgreSQL possui quatro views pré-definidas para consultas gerenciais:

| View | Finalidade |
| :--- | :--- |
| `view_painel_geral_os` | Relatório unificado de todas as OS com nomes de equipamento, solicitante e técnico (substituindo IDs) |
| `view_alerta_reposicao_estoque` | Lista automatizada de itens com estoque abaixo do mínimo, calculando a necessidade de compra |
| `view_ranking_defeitos_equipamentos` | Ranking de máquinas por total de falhas, identificando equipamentos que precisam de manutenção preventiva |
| `view_ferramentas_atrasadas_tecnico` | Auditoria de ferramentas em campo há mais de 48 horas sem devolução |

---

## 4. Fluxograma de Processos

O fluxo completo de uma Ordem de Serviço envolve quatro atores e passa por etapas de registro, execução, suprimentos e auditoria:

```mermaid
flowchart TD
    classDef operator fill:#EBF8FF,stroke:#3182CE,stroke-width:2px,color:#2B6CB0;
    classDef tech fill:#F0FFF4,stroke:#38A169,stroke-width:2px,color:#276749;
    classDef warehouse fill:#FFFAF0,stroke:#DD6B20,stroke-width:2px,color:#7B341E;
    classDef system fill:#EDF2F7,stroke:#4A5568,stroke-width:2px,color:#2D3748;
    classDef admin fill:#FAF5FF,stroke:#805AD5,stroke-width:2px,color:#553C9A;

    subgraph OPERATOR ["Operador (Chão de Fábrica)"]
        A[Início: Identifica falha na máquina]
        B[Acessa U_AberturaOS.html]
        C[Preenche Ativo, Setor, Falha e Condição]
        D{Condição da Máquina?}
    end

    subgraph SYSTEM ["Processamento (mockDb.js / LocalStorage)"]
        E1[Define Criticidade: Alta / Crítica]
        E2[Define Criticidade: Média / Alerta]
        F[Salva OS com status 'Aberta' em sgm_ordens_servico]
    end

    subgraph TECH ["Técnico de Manutenção"]
        G[Acessa T_Painel.html]
        H[Visualiza Fila de OS priorizada]
        I[Clica em 'Assumir OS']
        J[Status da OS muda para 'Em Andamento']
        K[Acessa T_MinhasOS.html]
        L{Necessita de Material / Ferramenta?}
        M[Cria Requisição em sgm_requisicoes_materiais]
        N[Preenche parecer e clica em 'Encerrar Manutenção']
    end

    subgraph WAREHOUSE ["Almoxarifado (Estoque)"]
        O[Acessa Alm_Painel.html - Fila de Requisições]
        P{Tem estoque disponível?}
        Q1[Baixar e Entregar: Decrementa estoque]
        Q2[Gera Cautela ativa em sgm_controle_ferramental]
        R[Itens liberados para o Técnico]
        S[Acessa Fila de Devoluções / Cautelas]
        T[Recebe ferramentas físicas e clica em 'Confirmar Recebimento']
        U[Atualiza estoque + Marca Cautela como 'Devolvido']
    end

    subgraph ADMIN ["Administrador / Relatórios"]
        V[Status da OS muda para 'Concluído']
        W[Gera Log automático na tabela sgm_historico_maquinas]
        X[Acessa Adm_Historico.html para Auditoria e Indicadores]
    end

    A --> B --> C --> D
    D -- Parada Total --> E1
    D -- Funcionando com Restrição --> E2
    E1 & E2 --> F
    F --> G --> H --> I
    I --> J --> K
    K --> L
    L -- Sim --> M
    M --> O
    O --> P
    P -- Sim --> Q1 & Q2
    P -- Não --> M
    Q1 & Q2 --> R --> N
    L -- Não --> N
    N --> S
    S --> T --> U --> V
    V --> W --> X

    class A,B,C,D operator;
    class E1,E2,F,J,V,W system;
    class G,H,I,K,L,M,N tech;
    class O,P,Q1,Q2,R,S,T,U warehouse;
    class X admin;
```

---

## 5. Estrutura de Arquivos por Módulo

### 5.1 Telas do Front-End

| Módulo | Arquivo HTML | Arquivo CSS | Arquivo JS | Descrição |
| :--- | :--- | :--- | :--- | :--- |
| **Login** | login.html | login.css | login.js | Autenticação e seleção de perfil |
| **Operador** | U_AberturaOS.html | U_AberturaOS.css | U_AberturaOS.js | Abertura de OS |
| | U_Chamados.html | U_Chamados.css | U_Chamados.js | Acompanhamento de chamados |
| **Técnico** | T_Painel.html | T_Painel.css | T_Painel.js | Fila geral de chamados |
| | T_MinhasOS.html | T_MinhasOS.css | T_MinhasOS.js | OS atribuídas ao técnico |
| **Almoxarifado** | Alm_Painel.html | Alm_Painel.css | Alm_Painel.js | Painel completo do almoxarife |
| **Administrador** | Adm_Painel.html | Adm_Painel.css | Adm_Painel.js | Dashboard administrativo |
| | Adm_Usuarios.html | Adm_Usuarios.css | Adm_Usuarios.js | CRUD de usuários |
| | Adm_Historico.html | Adm_Historico.css | Adm_Historico.js | Histórico por máquina |
| | Adm_Kits.html | Adm_Kits.css | Adm_Kits.js | Gestão de kits |

### 5.2 Banco de Dados

| Arquivo | Descrição |
| :--- | :--- |
| `database/create_table.sql` | Script DDL com CREATE TABLE de todas as 12 tabelas e suas constraints |
| `database/views.sql` | 4 views analíticas (painel geral, alerta reposição, ranking defeitos, ferramentas atrasadas) |
| `database/docker-compose.yml` | Orquestração de containers PostgreSQL 15 + pgAdmin 4 |
| `database/Documentacao-Banco.md` | Documentação completa do dicionário de dados |

---

## 6. Considerações Técnicas

### 6.1 Trade-offs da Arquitetura

| Decisão | Justificativa |
| :--- | :--- |
| **HTML/CSS/JS puro (sem framework)** | Simplicidade de deploy, sem dependências externas, compatível com infra limitada da fábrica |
| **LocalStorage como DB primário** | Funciona 100% offline, sem servidor, ideal para demonstração e ambientes sem rede |
| **PostgreSQL como alternativa** | Integridade referencial real, suporte a consultas complexas, escalável para produção |
| **Separação de telas por perfil** | Isolamento de responsabilidades, facilita controle de acesso e manutenção do código |
| **mockDb.js centralizado** | Única fonte de verdade para lógica de dados, facilita migração futura para API/backend |

### 6.2 Limitações Conhecidas

- **LocalStorage:** Limite de ~5MB por domínio; sem suporte a consultas SQL reais; dados vinculados ao navegador/dispositivo específico.
- **Sem backend:** Não há API REST; a lógica de negócio está toda no client-side, o que impede uso multi-dispositivo simultâneo com sincronização.
- **Sem autenticação segura:** Senhas armazenadas em texto plano no LocalStorage (aceitável apenas para protótipo acadêmico).

<div style="page-break-after: always;"></div>
<br>

---

# 🔧 Guia de Instalação

## Sistema de Gerenciamento de Manutenção (SGM) — Central de Manutenção 4.0

Este guia explica como configurar o ambiente de desenvolvimento e execução do SGM, cobrindo tanto o modo offline (LocalStorage) quanto o modo com banco de dados PostgreSQL via Docker.

---

## Sumário

- [1. Pré-requisitos](#1-pré-requisitos-1)
- [2. Clonando o Repositório](#2-clonando-o-repositório-1)
- [3. Modo Offline (LocalStorage)](#3-modo-offline-localstorage-1)
- [4. Modo com Banco de Dados (Docker + PostgreSQL)](#4-modo-com-banco-de-dados-docker--postgresql-1)
- [5. Credenciais de Teste](#5-credenciais-de-teste-1)
- [6. Estrutura de Pastas](#6-estrutura-de-pastas-1)
- [7. Solução de Problemas](#7-solução-de-problemas-1)

---

## 1. Pré-requisitos

### Para o Modo Offline (mínimo)

| Requisito | Versão Mínima |
| :--- | :--- |
| Navegador Web Moderno | Chrome 100+, Firefox 100+, ou Edge 100+ |
| Git | 2.30+ (para clonar o repositório) |

### Para o Modo com Banco de Dados (completo)

| Requisito | Versão Mínima | Link para Download |
| :--- | :--- | :--- |
| Docker Desktop | 4.0+ | [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop) |
| Docker Compose | 2.0+ (incluído no Docker Desktop) | — |
| Git | 2.30+ | [git-scm.com](https://git-scm.com/) |

---

## 2. Clonando o Repositório

Abra o terminal e execute:

```bash
git clone https://github.com/gabrielcamargogsilva/Projeto-Integrador-1Sem.git
cd Projeto-Integrador-1Sem
```

---

## 3. Modo Offline (LocalStorage)

Este é o modo mais simples. Não requer instalação de servidor, banco de dados ou qualquer dependência adicional.

### Passo a passo

1. **Navegue até a pasta do front-end:**
   ```bash
   cd "front end"
   ```

2. **Abra o arquivo `login.html` no navegador:**

   **Opção A — Arrastar e soltar:**
   - Localize o arquivo `login.html` no explorador de arquivos.
   - Arraste-o para a janela do navegador.

   **Opção B — Via terminal (Windows):**
   ```bash
   start login.html
   ```

   **Opção C — Via terminal (Linux/Mac):**
   ```bash
   open login.html    # macOS
   xdg-open login.html  # Linux
   ```

3. **O sistema inicializa automaticamente:**
   - Na primeira execução, o `mockDb.js` cria os dados de demonstração no LocalStorage.
   - Selecione um perfil de acesso e insira as credenciais de teste (veja a [seção 5](#5-credenciais-de-teste-1)).

### Como funciona

- Todos os dados são persistidos no **LocalStorage** do navegador.
- Os dados sobrevivem ao fechamento e reabertura do navegador.
- ⚠️ **Limpar dados do navegador** (Ctrl+Shift+Del → "Dados de sites") irá **apagar todos os dados** do SGM.

### Resetar dados de demonstração

Se precisar voltar ao estado inicial (dados de fábrica):

1. Abra o **Console do Navegador** (F12 → Aba Console).
2. Execute:
   ```javascript
   localStorage.clear();
   location.reload();
   ```
3. O sistema recarregará com os dados originais de demonstração.

---

## 4. Modo com Banco de Dados (Docker + PostgreSQL)

Este modo utiliza um banco PostgreSQL real, ideal para ambientes de produção ou testes mais robustos.

### 4.1 Subindo os Containers

1. **Navegue até a pasta do banco de dados:**
   ```bash
   cd database
   ```

2. **Suba os containers com Docker Compose:**
   ```bash
   docker-compose up -d
   ```

3. **Verifique se os containers estão rodando:**
   ```bash
   docker ps
   ```

   Você deve ver dois containers:
   | Container | Porta | Descrição |
   | :--- | :--- | :--- |
   | `dilly_sports` | 5432 | PostgreSQL 15 |
   | `meu_pgadmin` | 8080 | pgAdmin 4 (interface web) |

### 4.2 Acessando o pgAdmin

1. Abra o navegador e acesse: **http://localhost:8080**

2. Faça login com as credenciais:
   | Campo | Valor |
   | :--- | :--- |
   | Email | `admin@admin.com` |
   | Senha | `senha_segura` |

3. **Registre o servidor PostgreSQL no pgAdmin:**
   - Clique em **"Add New Server"**
   - Aba **General:** Nome = `SGM Dilly Sports`
   - Aba **Connection:**
     | Campo | Valor |
     | :--- | :--- |
     | Host name/address | `postgres-db` |
     | Port | `5432` |
     | Maintenance database | `pi_primeiro_semestre` |
     | Username | `admin` |
     | Password | `senha_segura` |
   - Clique em **Save**

### 4.3 Executando os Scripts SQL

1. No pgAdmin, expanda a árvore: **SGM Dilly Sports → Databases → pi_primeiro_semestre**

2. Clique com o botão direito em **pi_primeiro_semestre** → **Query Tool**

3. **Execute o script de criação das tabelas:**
   - Abra o arquivo `database/create_table.sql`
   - Copie todo o conteúdo e cole no Query Tool
   - Clique em **▶ Execute** (ou pressione F5)

4. **Execute o script de criação das views:**
   - Abra o arquivo `database/views.sql`
   - Copie o conteúdo e cole no Query Tool
   - Execute (F5)

5. **Verifique a criação:**
   - Expanda **Schemas → public → Tables** — devem aparecer 12 tabelas
   - Expanda **Schemas → public → Views** — devem aparecer 4 views

### 4.4 Parando os Containers

```bash
cd database
docker-compose down
```

Para parar **e remover os volumes** (dados):
```bash
docker-compose down -v
```

---

## 5. Credenciais de Teste

### Front-End (LocalStorage)

| Perfil | Nome | Matrícula | Email | Senha |
| :--- | :--- | :--- | :--- | :--- |
| **Administrador** | Admin SGM | 1001 | admin@fabrica.com | `123456` |
| **Técnico** | Carlos Silva | 2001 | carlos@fabrica.com | `senha123` |
| **Almoxarife** | Marcos Souza | 3001 | marcos@fabrica.com | `senha123` |
| **Operador** | Wanderillo de Castro | 4001 | wanderillo@fabrica.com | `senha123` |

> **Nota:** No login, você pode usar a **matrícula**, o **email** ou o **nome** como identificador.

### PostgreSQL (Docker)

| Serviço | Usuário | Senha |
| :--- | :--- | :--- |
| PostgreSQL | `admin` | `senha_segura` |
| pgAdmin | `admin@admin.com` | `senha_segura` |

---

## 6. Estrutura de Pastas

```
Projeto-Integrador-1Sem/
│
├── front end/              ← Abrir login.html aqui
│   ├── login.html          ← Ponto de entrada da aplicação
│   ├── mockDb.js           ← Banco simulado (LocalStorage)
│   ├── Administrador/      ← Telas do admin
│   ├── Tecnico/            ← Telas do técnico
│   ├── Almoxarifado/       ← Telas do almoxarife
│   └── Usuario/            ← Telas do operador
│
├── database/               ← Configuração do PostgreSQL
│   ├── docker-compose.yml  ← Docker Compose
│   ├── create_table.sql    ← DDL (12 tabelas)
│   └── views.sql           ← Views analíticas (4)
│
├── docs/                   ← Documentação
│   ├── PRD.md
│   ├── Levantamento_Requisitos.md
│   └── wiki/
│       ├── Home.md
│       ├── Manual_do_Usuario.md
│       ├── Arquitetura_e_Dados.md
│       └── Guia_de_Instalacao.md
│
├── diagramaCasoUso/        ← Diagramas UML
├── prototipo/              ← Capturas de tela
└── README.md               ← Página principal do projeto
```

---

## 7. Solução de Problemas

### "Credenciais incorretas" ao fazer login

- Verifique se está usando a matrícula, email ou nome **exatamente** como cadastrado.
- As senhas são sensíveis a maiúsculas/minúsculas.
- Certifique-se de ter selecionado o **perfil correto** na tela inicial (ex: selecionar "Técnico" e usar credenciais de Técnico).

### Dados desapareceram após limpar o navegador

- O modo offline armazena tudo no LocalStorage. Limpar dados do navegador remove os dados do SGM.
- **Solução:** Recarregue a página — os dados de demonstração serão recriados automaticamente.

### Docker Compose não sobe

- Verifique se o Docker Desktop está **rodando**.
- Verifique se a porta **5432** não está em uso por outro PostgreSQL:
  ```bash
  # Windows
  netstat -ano | findstr :5432
  
  # Linux/Mac
  lsof -i :5432
  ```
- Verifique se a porta **8080** não está em uso:
  ```bash
  # Windows
  netstat -ano | findstr :8080
  ```

### pgAdmin não conecta ao PostgreSQL

- Use `postgres-db` (nome do serviço no Docker Compose) como hostname, **não** `localhost`.
- Se estiver acessando fora do Docker, use `localhost` com a porta `5432`.

### Telas não carregam dados

- Abra o Console do navegador (F12) e verifique erros JavaScript.
- Certifique-se de que o `mockDb.js` está sendo carregado corretamente (verifique o `<script>` no HTML).
- Tente recarregar com Ctrl+Shift+R (ignora cache).

---

## Links Úteis

| Recurso | Link |
| :--- | :--- |
| Repositório do Projeto | [GitHub](https://github.com/gabrielcamargogsilva/Projeto-Integrador-1Sem) |
| Docker Desktop | [docker.com](https://www.docker.com/products/docker-desktop) |
| PostgreSQL Docs | [postgresql.org/docs](https://www.postgresql.org/docs/) |
| pgAdmin Docs | [pgadmin.org/docs](https://www.pgadmin.org/docs/) |
