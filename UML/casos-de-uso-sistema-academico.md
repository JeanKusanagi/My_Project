# Casos de Uso — Sistema Acadêmico

## Atores
* **Aluno:** Acessa boletins e se matricula em turmas disponíveis.
* **Professor:** Lança e atualiza notas das turmas que leciona.

---

## Diagrama de Casos de Uso (Mermaid)

```mermaid
flowchart LR
    Aluno([Aluno])
    Professor([Professor])

    subgraph Sistema_Academico ["Sistema Acadêmico"]
        UC01(["UC-01: Consultar Notas"])
        UC02(["UC-02: Realizar Matrícula"])
        UC03(["UC-03: Cadastrar Notas"])
        UC04(["Autenticar Usuário"])
        UC05(["Gerar Comprovante"])
    end

    Aluno --> UC01
    Aluno --> UC02
    Professor --> UC03

    UC01 -.->|«include»| UC04
    UC02 -.->|«include»| UC04
    UC03 -.->|«include»| UC04
    UC05 -.->|«extend»| UC02
```

## Diagrama de Casos de Uso (PlantUML)

```plantuml
@startuml
left to right direction
actor Aluno
actor Professor

rectangle "Sistema Acadêmico" {
  usecase "UC-01: Consultar Notas" as UC01
  usecase "UC-02: Realizar Matrícula" as UC02
  usecase "UC-03: Cadastrar Notas" as UC03
  usecase "Autenticar Usuário" as UC04
  usecase "Gerar Comprovante" as UC05
}

Aluno --> UC01
Aluno --> UC02
Professor --> UC03

UC01 ..> UC04 : <<include>>
UC02 ..> UC04 : <<include>>
UC03 ..> UC04 : <<include>>
UC05 ..> UC02 : <<extend>>
@enduml
```

---

## Especificação dos Casos de Uso

### UC-01 — Consultar Notas
* **Ator principal:** Aluno
* **Objetivo:** Permitir que o aluno visualize suas notas por disciplina e período letivo.
* **Pré-condições:** Aluno autenticado no sistema e vinculado a pelo menos uma turma.
* **Fluxo principal:**
  1. Aluno acessa a área de notas/boletim.
  2. Sistema exibe os períodos letivos disponíveis.
  3. Aluno seleciona o período desejado.
  4. Sistema lista as disciplinas, avaliações e notas lançadas.
* **Fluxos alternativos:**
  * *Sem notas lançadas:* Sistema exibe a disciplina com status pendente ou em andamento.
  * *Sem matrícula no período:* Sistema informa que não há registros para o período selecionado.

### UC-02 — Realizar Matrícula
* **Ator principal:** Aluno
* **Objetivo:** Permitir que o aluno se inscreva em turmas abertas dentro do prazo acadêmico.
* **Pré-condições:** Aluno autenticado, situação regular e período de matrícula ativo.
* **Fluxo principal:**
  1. Aluno acessa o módulo de matrícula.
  2. Sistema exibe as disciplinas e turmas disponíveis para o curso/semestre.
  3. Aluno seleciona as turmas desejadas e confirma a solicitação.
  4. Sistema valida pré-requisitos, choque de horário e vagas disponíveis.
  5. Sistema registra a matrícula e exibe o comprovante.
* **Fluxos alternativos:**
  * *Sem vagas:* Sistema bloqueia a turma específica e sugere outras opções ou lista de espera.
  * *Choque de horário ou pré-requisito pendente:* Sistema destaca o conflito e impede a confirmação da turma afetada.

### UC-03 — Cadastrar Notas
* **Ator principal:** Professor
* **Objetivo:** Permitir que o professor registre ou edite as notas dos alunos nas turmas sob sua responsabilidade.
* **Pré-condições:** Professor autenticado, alocado na turma e período de lançamento de notas aberto.
* **Fluxo principal:**
  1. Professor acessa o diário/lançamento de notas.
  2. Sistema exibe as turmas atribuídas ao professor.
  3. Professor escolhe uma turma e avaliação.
  4. Sistema apresenta a lista de alunos matriculados e campos de nota.
  5. Professor preenche as notas e clica em salvar.
  6. Sistema valida o intervalo de valores e grava as notas.
* **Fluxos alternativos:**
  * *Nota fora do limite permitido:* Sistema exibe mensagem de erro e solicita correção antes de salvar.
  * *Prazo encerrado:* Sistema exibe as notas em modo somente leitura e bloqueia alterações.
