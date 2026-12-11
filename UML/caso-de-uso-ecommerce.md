# Especificação e Diagrama UML de Casos de Uso — E-commerce

## 1. Visão Geral e Diagrama UML

O diagrama abaixo representa o limite do sistema (**Sistema de E-commerce**), os atores envolvidos e as relações de dependência (`<<include>>` e `<<extend>>`) entre os casos de uso.

```mermaid
flowchart LR
    Cliente(["👤 Cliente"])
    Gateway(["⚙️ Gateway de Pagamento"])

    subgraph Sistema["Sistema de E-commerce"]
        UC01(["UC01: Realizar Pedido"])
        UC02(["UC02: Autenticar Usuário"])
        UC03(["UC03: Processar Pagamento"])
        UC04(["UC04: Cadastrar Novo Endereço"])

        UC01 -. "«include»" .-> UC02
        UC01 -. "«include»" .-> UC03
        UC04 -. "«extend»" .-> UC01
    end

    Cliente --- UC01
    UC03 --- Gateway
```

### Como interpretar o diagrama
* **Limite do Sistema (`Sistema de E-commerce`):** Separa o escopo interno do software das entidades externas.
* **Atores (`Cliente` e `Gateway de Pagamento`):** Ficam fora do limite do sistema. O **Cliente** inicia a ação principal, enquanto o **Gateway de Pagamento** atua como sistema externo de apoio.
* **`<<include>>` (Inclusão obrigatória):** Concluir um pedido sempre exige executar *Autenticar Usuário* e *Processar Pagamento*.
* **`<<extend>>` (Extensão opcional):** *Cadastrar Novo Endereço* estende *Realizar Pedido* apenas quando o cliente opta por informar um novo endereço durante a compra.

---

## 2. Especificação Textual: UC01 – Realizar Pedido

* **Ator Principal:** Cliente
* **Atores Secundários:** Gateway de Pagamento (sistema externo)
* **Objetivo:** Permitir que o cliente finalize a compra dos itens adicionados ao seu carrinho.
* **Pré-condições:** O cliente deve estar autenticado no sistema e ter pelo menos um item no carrinho.
* **Pós-condições:** O pedido é registrado como pago, o estoque dos produtos é reduzido e o cliente recebe a confirmação.

### Fluxo Principal (Caminho Feliz)
1. O **Cliente** acessa o carrinho e seleciona a opção "Finalizar Compra".
2. O sistema exibe o resumo dos itens, o valor total e solicita o endereço de entrega.
3. O **Cliente** confirma o endereço e escolhe a forma de pagamento (ex.: Cartão de Crédito ou Pix).
4. O **Cliente** informa os dados de pagamento e confirma o pedido.
5. O sistema envia os dados da transação para o **Gateway de Pagamento**.
6. O **Gateway de Pagamento** aprova a transação e retorna a confirmação.
7. O sistema registra o pedido, dá baixa no estoque e exibe o número do protocolo na tela.

### Fluxos Alternativos
* **FA01 – Cadastrar novo endereço (Passo 3):**
  1. O **Cliente** opta por cadastrar um novo endereço de entrega.
  2. O sistema exibe o formulário de endereço.
  3. O **Cliente** preenche os dados (CEP, rua, número) e salva.
  4. O fluxo retorna ao **Passo 3** do fluxo principal com o novo endereço selecionado.

### Fluxos de Exceção
* **FE01 – Pagamento recusado (Passo 6):**
  1. O **Gateway de Pagamento** recusa a transação (ex.: saldo insuficiente ou dados inválidos).
  2. O sistema informa ao **Cliente** que o pagamento não foi aprovado e solicita outra forma de pagamento.
  3. O fluxo retorna ao **Passo 3** do fluxo principal.
* **FE02 – Produto sem estoque no fechamento (Passo 7):**
  1. Durante o fechamento, o sistema identifica que um dos itens ficou indisponível no estoque.
  2. O sistema cancela a cobrança, alerta o **Cliente** e remove o item indisponível do carrinho.
  3. O caso de uso é encerrado.

---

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
