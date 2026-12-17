# Padrões de Projeto OO com exemplos em Python

Dec 17, 2026 · @Jean

Padrões de projeto são soluções reutilizáveis para problemas recorrentes de design orientado a objetos, catalogadas pela “Gangue dos Quatro” (GoF) em 1994. Este texto apresenta os padrões mais usados, cada um com um exemplo curto e executável em Python 3.10+.

## Introdução

Os 23 padrões do GoF se dividem em três categorias, conforme o problema que resolvem.

| Categoria | Foco | Padrões apresentados |
| --- | --- | --- |
| Criacionais | Como objetos são criados | Singleton, Factory Method, Abstract Factory, Builder, Prototype |
| Estruturais | Como objetos se compõem | Adapter, Composite, Decorator, Facade, Proxy |
| Comportamentais | Como objetos se comunicam | Chain of Responsibility, Command, Strategy, Observer, State, Template Method |

Python é dinâmico: funções são objetos, há duck typing e módulos já se comportam como singletons. Por isso, alguns padrões ficam mais simples do que em Java ou C++, e os exemplos abaixo aproveitam isso (por exemplo, `abc.ABC` para interfaces e `Callable` no lugar de classes de estratégia).

## Padrões criacionais

Esses padrões isolam o código cliente dos detalhes de como os objetos são instanciados.

### Singleton

Garante uma única instância de uma classe e um ponto global de acesso. Use para configuração, pool de conexões ou logger.

```python
class Config:
    _instance = None

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
            cls._instance.settings = {"debug": True}
        return cls._instance


a, b = Config(), Config()
print(a is b)  # True
```

Em Python, um módulo importado uma vez já funciona como singleton; a classe acima é útil quando você precisa de inicialização preguiçosa.

### Factory Method

Define uma interface para criar objetos, deixando a subclasse (ou uma função) decidir qual classe concreta instanciar.

```python
from abc import ABC, abstractmethod


class Notificacao(ABC):
    @abstractmethod
    def enviar(self, msg: str) -> None: ...


class Email(Notificacao):
    def enviar(self, msg): print(f"Email: {msg}")


class SMS(Notificacao):
    def enviar(self, msg): print(f"SMS: {msg}")


def criar_notificacao(canal: str) -> Notificacao:
    canais = {"email": Email, "sms": SMS}
    return canais[canal]()


criar_notificacao("sms").enviar("Pedido enviado")
```

### Abstract Factory

Cria famílias de objetos relacionados sem especificar suas classes concretas.

```python
from abc import ABC, abstractmethod


class Botao(ABC):
    @abstractmethod
    def desenhar(self) -> str: ...


class Janela(ABC):
    @abstractmethod
    def desenhar(self) -> str: ...


class BotaoClaro(Botao):
    def desenhar(self): return "[botão claro]"


class JanelaClara(Janela):
    def desenhar(self): return "[janela clara]"


class BotaoEscuro(Botao):
    def desenhar(self): return "[botão escuro]"


class JanelaEscura(Janela):
    def desenhar(self): return "[janela escura]"


class TemaFactory(ABC):
    @abstractmethod
    def botao(self) -> Botao: ...
    @abstractmethod
    def janela(self) -> Janela: ...


class TemaClaro(TemaFactory):
    def botao(self): return BotaoClaro()
    def janela(self): return JanelaClara()


class TemaEscuro(TemaFactory):
    def botao(self): return BotaoEscuro()
    def janela(self): return JanelaEscura()


def renderizar(tema: TemaFactory):
    print(tema.janela().desenhar(), tema.botao().desenhar())


renderizar(TemaEscuro())
```

### Builder

Separa a construção de um objeto complexo da sua representação, permitindo montá-lo passo a passo.

```python
from dataclasses import dataclass, field


@dataclass
class Pizza:
    tamanho: str = "média"
    ingredientes: list[str] = field(default_factory=list)
    borda_recheada: bool = False


class PizzaBuilder:
    def __init__(self):
        self._pizza = Pizza()

    def tamanho(self, t: str):
        self._pizza.tamanho = t
        return self

    def ingrediente(self, i: str):
        self._pizza.ingredientes.append(i)
        return self

    def borda_recheada(self):
        self._pizza.borda_recheada = True
        return self

    def build(self) -> Pizza:
        return self._pizza


pizza = (PizzaBuilder().tamanho("grande")
         .ingrediente("queijo").ingrediente("tomate")
         .borda_recheada().build())
print(pizza)
```

### Prototype

Cria novos objetos copiando uma instância existente, em vez de construí-los do zero.

```python
import copy


class Documento:
    def __init__(self, titulo, secoes):
        self.titulo = titulo
        self.secoes = secoes

    def clonar(self):
        return copy.deepcopy(self)


modelo = Documento("Relatório", ["Resumo", "Conclusão"])
copia = modelo.clonar()
copia.secoes.append("Anexos")
print(modelo.secoes)  # ['Resumo', 'Conclusão'] (original intacto)
```

## Padrões estruturais

Esses padrões organizam classes e objetos em estruturas maiores, mantendo-as flexíveis.

### Adapter

Converte a interface de uma classe na interface que o cliente espera. Útil para integrar bibliotecas legadas ou de terceiros.

```python
class GatewayAntigo:
    def pagar_em_centavos(self, centavos: int) -> str:
        return f"Pago {centavos} centavos"


class PagamentoAdapter:
    """Expõe a interface `pagar(valor_em_reais)` esperada pelo sistema."""

    def __init__(self, gateway: GatewayAntigo):
        self._gateway = gateway

    def pagar(self, reais: float) -> str:
        return self._gateway.pagar_em_centavos(round(reais * 100))


print(PagamentoAdapter(GatewayAntigo()).pagar(19.90))
```

### Decorator

Acrescenta responsabilidades a um objeto dinamicamente, sem alterar sua classe. Python tem sintaxe nativa (`@`) para o caso de funções.

```python
import time
from functools import wraps


def cronometrar(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        inicio = time.perf_counter()
        resultado = func(*args, **kwargs)
        print(f"{func.__name__} levou {time.perf_counter() - inicio:.4f}s")
        return resultado
    return wrapper


@cronometrar
def somar_ate(n: int) -> int:
    return sum(range(n))


somar_ate(1_000_000)
```

O padrão também vale para objetos, empilhando comportamento por composição:

```python
class Cafe:
    def custo(self): return 5.0


class ComLeite:
    def __init__(self, bebida): self._bebida = bebida
    def custo(self): return self._bebida.custo() + 1.5


class ComChantilly:
    def __init__(self, bebida): self._bebida = bebida
    def custo(self): return self._bebida.custo() + 2.0


print(ComChantilly(ComLeite(Cafe())).custo())  # 8.5
```

### Facade

Oferece uma interface simples para um subsistema complexo.

```python
class Estoque:
    def reservar(self, item): print(f"Estoque: {item} reservado")


class Pagamento:
    def cobrar(self, valor): print(f"Pagamento: R$ {valor:.2f} cobrado")


class Entrega:
    def agendar(self, item): print(f"Entrega: {item} agendada")


class PedidoFacade:
    def __init__(self):
        self._estoque, self._pagamento, self._entrega = Estoque(), Pagamento(), Entrega()

    def comprar(self, item, valor):
        self._estoque.reservar(item)
        self._pagamento.cobrar(valor)
        self._entrega.agendar(item)


PedidoFacade().comprar("Livro", 59.9)
```

### Composite

Trata objetos individuais e composições de objetos de maneira uniforme, formando estruturas em árvore.

```python
from abc import ABC, abstractmethod


class Item(ABC):
    @abstractmethod
    def tamanho(self) -> int: ...


class Arquivo(Item):
    def __init__(self, nome, kb): self.nome, self.kb = nome, kb
    def tamanho(self): return self.kb


class Pasta(Item):
    def __init__(self, nome): self.nome, self.filhos = nome, []
    def adicionar(self, item): self.filhos.append(item); return self
    def tamanho(self): return sum(f.tamanho() for f in self.filhos)


raiz = Pasta("raiz").adicionar(Arquivo("a.txt", 10)).adicionar(
    Pasta("docs").adicionar(Arquivo("b.pdf", 200)))
print(raiz.tamanho())  # 210
```

### Proxy

Substitui outro objeto para controlar o acesso a ele (carregamento preguiçoso, cache, permissões).

```python
class ImagemReal:
    def __init__(self, caminho):
        self.caminho = caminho
        print(f"Carregando {caminho} do disco...")

    def exibir(self): print(f"Exibindo {self.caminho}")


class ImagemProxy:
    def __init__(self, caminho):
        self.caminho, self._real = caminho, None

    def exibir(self):
        if self._real is None:  # carrega só na primeira vez
            self._real = ImagemReal(self.caminho)
        self._real.exibir()


img = ImagemProxy("foto.png")  # nada carregado ainda
img.exibir()
img.exibir()  # reutiliza a instância
```

## Padrões comportamentais

Esses padrões tratam de algoritmos e da distribuição de responsabilidades entre objetos.

### Strategy

Encapsula uma família de algoritmos intercambiáveis. Em Python, funções de primeira classe dispensam uma classe por estratégia.

```python
from typing import Callable

Desconto = Callable[[float], float]


def sem_desconto(valor): return valor
def black_friday(valor): return valor * 0.7
def cupom_10(valor): return valor - 10


class Carrinho:
    def __init__(self, estrategia: Desconto = sem_desconto):
        self.estrategia = estrategia

    def total(self, valor: float) -> float:
        return self.estrategia(valor)


print(Carrinho(black_friday).total(100))  # 70.0
```

### Observer

Define uma dependência um-para-muitos: quando o sujeito muda de estado, todos os observadores são notificados.

```python
class Sujeito:
    def __init__(self):
        self._observadores = []

    def inscrever(self, obs): self._observadores.append(obs)

    def notificar(self, evento):
        for obs in self._observadores:
            obs(evento)


class Loja(Sujeito):
    def lancar_produto(self, nome):
        self.notificar(f"Novo produto: {nome}")


loja = Loja()
loja.inscrever(lambda e: print(f"[Email] {e}"))
loja.inscrever(lambda e: print(f"[App] {e}"))
loja.lancar_produto("Teclado mecânico")
```

### Command

Transforma uma ação em objeto, permitindo enfileirar, registrar e desfazer operações.

```python
from abc import ABC, abstractmethod


class Comando(ABC):
    @abstractmethod
    def executar(self): ...
    @abstractmethod
    def desfazer(self): ...


class Editor:
    def __init__(self): self.texto = ""


class Escrever(Comando):
    def __init__(self, editor, trecho):
        self.editor, self.trecho = editor, trecho

    def executar(self): self.editor.texto += self.trecho
    def desfazer(self): self.editor.texto = self.editor.texto[:-len(self.trecho)]


editor, historico = Editor(), []
for t in ["Olá, ", "mundo!"]:
    cmd = Escrever(editor, t)
    cmd.executar()
    historico.append(cmd)

print(editor.texto)       # Olá, mundo!
historico.pop().desfazer()
print(editor.texto)       # Olá,
```

### State

Permite que um objeto altere seu comportamento quando seu estado interno muda, evitando longas cadeias de `if`/`elif`.

```python
from abc import ABC, abstractmethod


class Estado(ABC):
    @abstractmethod
    def avancar(self, pedido): ...


class Novo(Estado):
    def avancar(self, pedido):
        print("Novo -> Pago")
        pedido.estado = Pago()


class Pago(Estado):
    def avancar(self, pedido):
        print("Pago -> Enviado")
        pedido.estado = Enviado()


class Enviado(Estado):
    def avancar(self, pedido):
        print("Pedido já enviado")


class Pedido:
    def __init__(self): self.estado = Novo()
    def avancar(self): self.estado.avancar(self)


p = Pedido()
p.avancar(); p.avancar(); p.avancar()
```

### Template Method

Define o esqueleto de um algoritmo na classe base e deixa as subclasses preencherem passos específicos.

```python
from abc import ABC, abstractmethod


class Relatorio(ABC):
    def gerar(self):  # método-template
        dados = self.coletar()
        print(self.formatar(dados))

    @abstractmethod
    def coletar(self): ...
    @abstractmethod
    def formatar(self, dados): ...


class RelatorioCSV(Relatorio):
    def coletar(self): return [("Ana", 30), ("Bia", 25)]
    def formatar(self, dados): return "\n".join(f"{n},{i}" for n, i in dados)


RelatorioCSV().gerar()
```

### Chain of Responsibility

Passa uma requisição por uma cadeia de manipuladores até que um deles a trate.

```python
class Manipulador:
    def __init__(self, proximo=None):
        self.proximo = proximo

    def tratar(self, valor):
        if self.pode_aprovar(valor):
            return self.aprovar(valor)
        if self.proximo:
            return self.proximo.tratar(valor)
        return f"R$ {valor} rejeitado"


class Gerente(Manipulador):
    def pode_aprovar(self, v): return v <= 1_000
    def aprovar(self, v): return f"Gerente aprovou R$ {v}"


class Diretor(Manipulador):
    def pode_aprovar(self, v): return v <= 10_000
    def aprovar(self, v): return f"Diretor aprovou R$ {v}"


cadeia = Gerente(Diretor())
print(cadeia.tratar(500))     # Gerente aprovou R$ 500
print(cadeia.tratar(5_000))   # Diretor aprovou R$ 5000
print(cadeia.tratar(50_000))  # R$ 50000 rejeitado
```

## Conclusão e boas práticas

Um padrão é um vocabulário comum e um ponto de partida, não uma meta: aplique-o quando o problema correspondente aparecer, não antes.

- Prefira composição a herança; Strategy, Decorator e Observer se apoiam nisso.
- Use recursos nativos de Python (funções como objetos, decoradores, módulos, `dataclass`) antes de recriar classes pesadas.
- Evite Singleton para estado mutável global; ele dificulta testes. Prefira injetar a dependência.
- Comece pelo código simples e refatore para um padrão quando a duplicação ou a rigidez aparecerem.

Para aprofundar, a referência clássica é *Design Patterns: Elements of Reusable Object-Oriented Software* (Gamma, Helm, Johnson, Vlissides, 1994).
