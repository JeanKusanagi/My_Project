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
