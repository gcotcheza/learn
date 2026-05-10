# OOP in 2 Hours — The 20% That Drives 80%

A timeboxed, hands-on plan. Use Python (or your language of choice). Type the code, don't copy-paste. If you finish a section early, move on.

## The 20% you must own

1. **Class & object** — bundle state + behavior
2. **Encapsulation** — keep internals private, expose intent
3. **Inheritance** — share behavior via "is-a"
4. **Polymorphism** — same call, different behavior
5. **Composition** — build complex objects from simple ones (prefer over inheritance)
6. **SRP + DIP** — the two SOLID rules that prevent 80% of bad designs

Skip for now: metaclasses, multiple inheritance, abstract metaprogramming, design pattern catalogs. Come back after you've shipped real code.

---

## Block 1 — Classes, objects, encapsulation (25 min)

**Concept (5 min):** A class is a blueprint; an object is an instance. Methods are functions that operate on the object's state via `self`.

**Code along (15 min):** `01_bank_account.py`

```python
class BankAccount:
    def __init__(self, owner: str, balance: float = 0):
        self.owner = owner
        self._balance = balance  # underscore = "don't touch from outside"

    def deposit(self, amount: float) -> None:
        if amount <= 0:
            raise ValueError("amount must be positive")
        self._balance += amount

    def withdraw(self, amount: float) -> None:
        if amount > self._balance:
            raise ValueError("insufficient funds")
        self._balance -= amount

    @property
    def balance(self) -> float:
        return self._balance

acc = BankAccount("Alice", 100)
acc.deposit(50)
acc.withdraw(30)
print(acc.balance)  # 120
```

**Drill (5 min):** Add a `transfer(other, amount)` method. Why is it better as a method than a function outside the class? *(Answer: it lives next to the data it touches and enforces the invariants.)*

**Takeaway:** Encapsulation = state changes only through methods that enforce invariants. The `_balance` convention signals "internal".

---

## Block 2 — Inheritance & polymorphism (30 min)

**Concept (5 min):** Inheritance = "is-a". Polymorphism = caller doesn't care which subclass it has, just that the method exists.

**Code along (20 min):** `02_shapes.py`

```python
from math import pi

class Shape:
    def area(self) -> float:
        raise NotImplementedError

    def describe(self) -> str:
        return f"{type(self).__name__} with area {self.area():.2f}"

class Rectangle(Shape):
    def __init__(self, w, h):
        self.w, self.h = w, h
    def area(self):
        return self.w * self.h

class Circle(Shape):
    def __init__(self, r):
        self.r = r
    def area(self):
        return pi * self.r ** 2

shapes = [Rectangle(3, 4), Circle(5)]
for s in shapes:
    print(s.describe())  # works for both — that's polymorphism
```

**Drill (5 min):** Add `Triangle`. The loop above must work without modification. *(That's the win: open for extension, closed for modification.)*

**Trap to avoid:** Don't inherit "for code reuse alone." Inherit only when the subclass truly **is-a** parent and can be substituted (Liskov). If you find yourself overriding to *disable* parent behavior, you want composition.

---

## Block 3 — Composition over inheritance (25 min)

**Concept (5 min):** "Has-a" beats "is-a" most of the time. Inject collaborators; don't inherit them.

**Refactor exercise (20 min):** `03_report.py`

Bad (inheritance abused):
```python
class FileWriter:
    def write(self, data): ...

class ReportFileWriter(FileWriter):
    def generate_report(self): ...
    # tightly coupled — can't swap to S3, email, stdout
```

Good (composition):
```python
class Writer:
    def write(self, data: str) -> None: ...

class ConsoleWriter(Writer):
    def write(self, data): print(data)

class FileWriter(Writer):
    def __init__(self, path): self.path = path
    def write(self, data):
        with open(self.path, "w") as f: f.write(data)

class Report:
    def __init__(self, writer: Writer):
        self.writer = writer  # injected — swap freely
    def generate(self, rows):
        self.writer.write("\n".join(rows))

Report(ConsoleWriter()).generate(["a", "b"])
Report(FileWriter("/tmp/r.txt")).generate(["a", "b"])
```

**Takeaway:** When you can swap a piece without rewriting the container, you've composed correctly. This is also DIP (depend on the `Writer` abstraction, not a concrete class).

---

## Block 4 — SRP + DIP (the two SOLID rules that matter most) (20 min)

**SRP — Single Responsibility:** A class should have one reason to change. If you describe it with "and", split it.

**DIP — Dependency Inversion:** High-level code depends on abstractions, not concrete details. (You already did this in Block 3.)

**Drill (15 min):** `04_user_service.py` — refactor this smell:

```python
# BAD: one class doing 3 jobs
class UserService:
    def create(self, name, email):
        # validates, saves to sqlite, sends email
        ...
```

Split into `UserValidator`, `UserRepository`, `EmailSender`, and a thin `UserService` that wires them together. Each has one reason to change. `UserService` takes them in `__init__` (DI).

**Sniff test:** Can you unit-test `UserService` without a real database or SMTP server? If yes — SRP + DIP done right.

---

## Block 5 — Mini project: a tiny game loop (20 min)

Build `05_game.py`. Pull together everything:

- `Entity` base class with `update()` and `render()`
- `Player(Entity)`, `Enemy(Entity)` — polymorphism
- `Game` class composes a list of entities and a `Renderer` (composition + DIP)
- One method per responsibility (SRP)

```python
class Entity:
    def update(self): ...
    def render(self, renderer): ...

class Player(Entity):
    def __init__(self, name): self.name = name; self.hp = 100
    def update(self): self.hp -= 1
    def render(self, r): r.draw(f"Player {self.name} hp={self.hp}")

class Enemy(Entity):
    def __init__(self, kind): self.kind = kind
    def update(self): pass
    def render(self, r): r.draw(f"Enemy {self.kind}")

class ConsoleRenderer:
    def draw(self, s): print(s)

class Game:
    def __init__(self, entities, renderer):
        self.entities, self.renderer = entities, renderer
    def tick(self):
        for e in self.entities: e.update()
        for e in self.entities: e.render(self.renderer)

Game([Player("Ash"), Enemy("slime")], ConsoleRenderer()).tick()
```

If this feels natural, you've got the 20%.

---

## Final 10 min — Self-check

Answer out loud (no peeking):

1. Why does `BankAccount` use `_balance` instead of `balance`?
2. What's the difference between inheritance and composition? Default choice?
3. What's polymorphism in one sentence?
4. What does SRP say? What does DIP say?
5. Given a class that "validates input AND saves to DB AND sends email" — what do you do?

If you stumble on any: re-read that block. Don't move on until all 5 are reflexive.

---

## What to do tomorrow

- Build a small CLI app (todo list, expense tracker) using these patterns.
- Read someone else's small OOP codebase. Identify SRP/DIP violations.
- Skip "design patterns" books until you've shipped 2-3 OOP projects — patterns make sense in retrospect, not as a starting curriculum.
