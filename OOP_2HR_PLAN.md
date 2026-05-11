# OOP in 2 Hours — Hybrid Plan (PHP)

Concept → micro-exercise → concept → micro-exercise → block drill. ~20 tiny exercises across 5 blocks, then a mini project.

**How to use this:** read the concept, then **stop and do the micro-exercise before reading on**. Type code in a single file (`scratch.php`) and run with `php scratch.php`. Each `<details>` block is the answer — peek only after you've tried.

Setup once:
```bash
echo '<?php declare(strict_types=1);' > scratch.php
php -v   # need 8.1+ for readonly
```

---

## Block 1 — Classes, objects, encapsulation (25 min)

### 1.1 Concept: class = blueprint, object = instance (2 min)

A class defines structure and behavior. `new ClassName()` creates an object. Properties hold state; methods act on `$this`.

```php
class Dog {
    public string $name;
}
$d = new Dog();
$d->name = "Rex";
echo $d->name;
```

### 1.1 Micro-exercise (3 min)

Make a `Book` class with `$title` and `$pages`. Create two books and print their titles.

<details><summary>Answer</summary>

```php
class Book {
    public string $title;
    public int $pages;
}
$a = new Book(); $a->title = "Dune"; $a->pages = 600;
$b = new Book(); $b->title = "1984"; $b->pages = 300;
echo $a->title, " ", $b->title, PHP_EOL;
```
</details>

---

### 1.2 Concept: constructors + property promotion (2 min)

Boilerplate-free PHP 8 constructor: declare and assign in one go.

```php
class Book {
    public function __construct(
        public string $title,
        public int $pages,
    ) {}
}
$b = new Book("Dune", 600);
```

### 1.2 Micro-exercise (3 min)

Rewrite your `Book` class using property promotion. Add a method `summary(): string` that returns `"Dune (600 pages)"`.

<details><summary>Answer</summary>

```php
class Book {
    public function __construct(
        public string $title,
        public int $pages,
    ) {}
    public function summary(): string {
        return "{$this->title} ({$this->pages} pages)";
    }
}
echo (new Book("Dune", 600))->summary();
```
</details>

---

### 1.3 Concept: visibility — public, private, protected (2 min)

`private` blocks outside access. Use it for state that must only change through methods.

```php
class Counter {
    private int $n = 0;
    public function inc(): void { $this->n++; }
    public function value(): int { return $this->n; }
}
```

### 1.3 Micro-exercise (3 min)

Make `$n` `private`, then try `$c = new Counter(); $c->n = 999;` outside the class. What error do you get? Why does this matter?

<details><summary>Answer</summary>

```
Fatal error: Uncaught Error: Cannot access private property Counter::$n
```
It matters because external code can't bypass your invariants. The only way to change `$n` is `inc()`, which you control.
</details>

---

### 1.4 Concept: enforce invariants in methods (3 min)

The point of encapsulation: state only changes through methods that **validate**.

```php
public function withdraw(float $amt): void {
    if ($amt > $this->balance) throw new RuntimeException("insufficient funds");
    $this->balance -= $amt;
}
```

### 1.4 Block drill — BankAccount (7 min)

Build `BankAccount` with `$owner` (readonly), private `$balance`, and methods `deposit`, `withdraw`, `balance()`, and `transfer(BankAccount $other, float $amount)`. `transfer` must be atomic — if `withdraw` throws, no money is added to `$other`.

<details><summary>Answer</summary>

```php
class BankAccount {
    public function __construct(
        public readonly string $owner,
        private float $balance = 0.0,
    ) {}
    public function deposit(float $a): void {
        if ($a <= 0) throw new InvalidArgumentException("positive only");
        $this->balance += $a;
    }
    public function withdraw(float $a): void {
        if ($a > $this->balance) throw new RuntimeException("insufficient");
        $this->balance -= $a;
    }
    public function balance(): float { return $this->balance; }
    public function transfer(BankAccount $other, float $a): void {
        $this->withdraw($a);     // if this throws, no deposit happens — atomic
        $other->deposit($a);
    }
}
```
</details>

---

## Block 2 — Inheritance & polymorphism (30 min)

### 2.1 Concept: `extends` (2 min)

A subclass gets the parent's properties and methods.

```php
class Animal { public function eat(): void { echo "nom\n"; } }
class Dog extends Animal {}
(new Dog())->eat(); // "nom"
```

### 2.1 Micro-exercise (3 min)

Make `Vehicle` with `start()` echoing "vroom". Make `Car extends Vehicle`. Call `start()` on a `Car`.

<details><summary>Answer</summary>

```php
class Vehicle { public function start(): void { echo "vroom\n"; } }
class Car extends Vehicle {}
(new Car())->start();
```
</details>

---

### 2.2 Concept: abstract class + abstract method (3 min)

`abstract` classes can't be instantiated. `abstract` methods must be implemented by subclasses. Use them when subclasses share *some* code but each must provide its own version of *something*.

```php
abstract class Shape {
    abstract public function area(): float;
    public function label(): string { return static::class . " area=" . $this->area(); }
}
```

### 2.2 Micro-exercise (3 min)

Try `new Shape()`. What happens? Then make `Square extends Shape` with `__construct(private float $side)` and implement `area()`.

<details><summary>Answer</summary>

```
Fatal error: Cannot instantiate abstract class Shape
```
```php
class Square extends Shape {
    public function __construct(private float $side) {}
    public function area(): float { return $this->side ** 2; }
}
echo (new Square(5))->label();
```
</details>

---

### 2.3 Concept: override + `parent::` (2 min)

A subclass can override a parent method. Use `parent::method()` to call the original.

```php
class Cat extends Animal {
    public function eat(): void {
        parent::eat();
        echo "purr\n";
    }
}
```

### 2.3 Micro-exercise (3 min)

Override `label()` in `Square` to prefix `"Sq: "` while reusing the parent's output via `parent::label()`.

<details><summary>Answer</summary>

```php
class Square extends Shape {
    public function __construct(private float $side) {}
    public function area(): float { return $this->side ** 2; }
    public function label(): string { return "Sq: " . parent::label(); }
}
```
</details>

---

### 2.4 Concept: polymorphism (3 min)

Same call, different behavior. The caller only knows the parent type.

```php
/** @param Shape[] $shapes */
function totalArea(array $shapes): float {
    $t = 0; foreach ($shapes as $s) $t += $s->area(); return $t;
}
```

### 2.4 Micro-exercise (3 min)

Add `Circle extends Shape` (use `M_PI`). Pass `[new Square(3), new Circle(2)]` to `totalArea`. The function should not need any change.

<details><summary>Answer</summary>

```php
class Circle extends Shape {
    public function __construct(private float $r) {}
    public function area(): float { return M_PI * $this->r ** 2; }
}
echo totalArea([new Square(3), new Circle(2)]); // ≈ 21.566
```
That's the win — `totalArea` is closed for modification, open for extension.
</details>

---

### 2.5 Concept: interfaces (3 min)

A pure contract — no implementation. A class can implement many interfaces (unlike `extends`, which is single-parent).

```php
interface Drawable { public function draw(): void; }
class Square extends Shape implements Drawable {
    public function draw(): void { echo "■\n"; }
    // ...
}
```

### 2.5 Block drill — Triangle without touching the loop (5 min)

Add `Triangle extends Shape` (constructor takes base & height, area = `0.5 * b * h`). Run `totalArea([new Square(3), new Circle(2), new Triangle(4, 5)])`. Did `totalArea` need to change? *(No — that's why polymorphism wins.)*

<details><summary>Answer</summary>

```php
class Triangle extends Shape {
    public function __construct(private float $b, private float $h) {}
    public function area(): float { return 0.5 * $this->b * $this->h; }
}
echo totalArea([new Square(3), new Circle(2), new Triangle(4, 5)]);
```
</details>

---

## Block 3 — Composition over inheritance (25 min)

### 3.1 Concept: has-a vs is-a (3 min)

- "A `Car` **is a** `Vehicle`" → inheritance candidate.
- "A `Car` **has an** `Engine`" → composition. The `Car` *holds* an `Engine`; it isn't one.

Default to composition. Use inheritance only when substitutability holds.

### 3.1 Micro-exercise (2 min)

Mark each as IS-A or HAS-A:
1. `Manager` / `Employee`
2. `Order` / `LineItem`
3. `PdfReport` / `Report`
4. `HttpClient` / `Logger`

<details><summary>Answer</summary>

1. IS-A (Manager is an Employee)
2. HAS-A (Order has LineItems)
3. IS-A (PdfReport is a Report)
4. HAS-A (HttpClient has a Logger — it uses one, isn't one)
</details>

---

### 3.2 Concept: constructor injection (3 min)

Pass collaborators in via the constructor instead of `new`-ing them inside.

```php
class OrderProcessor {
    public function __construct(private Logger $logger) {} // inject
}
```
Bad:
```php
class OrderProcessor {
    private Logger $logger;
    public function __construct() { $this->logger = new FileLogger(); } // hard-coded
}
```

### 3.2 Micro-exercise (3 min)

Given `interface Logger { public function log(string $m): void; }` and `class ConsoleLogger implements Logger`, write a `Greeter` class that takes a `Logger` in its constructor and logs `"hello $name"` from `greet(string $name)`.

<details><summary>Answer</summary>

```php
interface Logger { public function log(string $m): void; }
class ConsoleLogger implements Logger {
    public function log(string $m): void { echo "[log] $m\n"; }
}
class Greeter {
    public function __construct(private Logger $logger) {}
    public function greet(string $name): void { $this->logger->log("hello $name"); }
}
(new Greeter(new ConsoleLogger()))->greet("Ada");
```
</details>

---

### 3.3 Concept: depend on the interface, not the concrete class (3 min)

Type-hint `Logger` in the constructor, not `ConsoleLogger`. Now you can swap implementations without changing `Greeter`.

### 3.3 Micro-exercise (3 min)

Add `class NullLogger implements Logger { public function log(string $m): void {} }`. Pass it to `Greeter`. No call to `greet` should print anything. Did `Greeter` change? *(No.)*

<details><summary>Answer</summary>

```php
class NullLogger implements Logger { public function log(string $m): void {} }
(new Greeter(new NullLogger()))->greet("Ada"); // silent
```
</details>

---

### 3.4 Block drill — Report (8 min)

Build:

- `interface Writer { public function write(string $data): void; }`
- `ConsoleWriter implements Writer` (echoes)
- `FileWriter implements Writer` (writes to a path passed in constructor)
- `class Report` that takes a `Writer`, has `generate(array $rows): void` joining rows with `\n` and calling `$writer->write(...)`

Use it both ways:
```php
(new Report(new ConsoleWriter()))->generate(["a", "b"]);
(new Report(new FileWriter("/tmp/r.txt")))->generate(["a", "b"]);
```

<details><summary>Answer</summary>

```php
interface Writer { public function write(string $data): void; }

class ConsoleWriter implements Writer {
    public function write(string $data): void { echo $data, PHP_EOL; }
}

class FileWriter implements Writer {
    public function __construct(private string $path) {}
    public function write(string $data): void { file_put_contents($this->path, $data); }
}

class Report {
    public function __construct(private Writer $writer) {}
    public function generate(array $rows): void {
        $this->writer->write(implode("\n", $rows));
    }
}
```
</details>

---

## Block 4 — SRP + DIP (20 min)

### 4.1 Concept: SRP — one reason to change (3 min)

If you describe a class with "AND", split it. A class that "validates input AND saves to DB AND sends email" has three reasons to change.

### 4.1 Micro-exercise (3 min)

Spot the SRP violations:
```php
class Invoice {
    public function calculateTotal(): float { /* ... */ }
    public function saveToDatabase(): void { /* ... */ }
    public function renderHtml(): string { /* ... */ }
    public function emailToCustomer(): void { /* ... */ }
}
```
Which methods belong elsewhere? Where would you put them?

<details><summary>Answer</summary>

`calculateTotal` belongs on `Invoice` (it's about invoice data).
The other three each have their own reason to change:
- `saveToDatabase` → `InvoiceRepository`
- `renderHtml` → `InvoiceRenderer`
- `emailToCustomer` → `EmailSender` (or an `InvoiceMailer` that uses one)
</details>

---

### 4.2 Concept: DIP — depend on abstractions (3 min)

High-level code depends on **interfaces**, not concrete classes. You did this already with `Writer` and `Logger`. The benefit: testability and swap-ability.

### 4.2 Micro-exercise (3 min)

Which is DIP-friendly?
```php
// A
class Checkout {
    public function __construct(private StripeGateway $g) {}
}
// B
class Checkout {
    public function __construct(private PaymentGateway $g) {}
}
```

<details><summary>Answer</summary>

**B**. `PaymentGateway` is an interface; `Checkout` doesn't care if it's Stripe, PayPal, or a fake for tests. **A** locks you to Stripe forever.
</details>

---

### 4.3 Block drill — refactor UserService (8 min)

Refactor:
```php
class UserService {
    public function create(string $name, string $email): void {
        // imagine: validates name+email, INSERTs to DB, sends a welcome email
    }
}
```

Into a thin `UserService` that depends on three interfaces (`UserValidator`, `UserRepository`, `EmailSender`) and orchestrates them.

<details><summary>Answer</summary>

```php
interface UserValidator  { public function validate(string $name, string $email): void; }
interface UserRepository { public function save(string $name, string $email): int; }
interface EmailSender    { public function send(string $to, string $subj, string $body): void; }

class UserService {
    public function __construct(
        private UserValidator $validator,
        private UserRepository $repo,
        private EmailSender $mailer,
    ) {}

    public function create(string $name, string $email): int {
        $this->validator->validate($name, $email);
        $id = $this->repo->save($name, $email);
        $this->mailer->send($email, "Welcome", "Hi $name");
        return $id;
    }
}
```
**Sniff test:** can you test `UserService` without a DB or SMTP? Yes — pass fakes implementing the interfaces. SRP + DIP done right.
</details>

---

## Block 5 — Mini project: tiny game loop (20 min)

No micro-exercises here — just build and see if it feels natural.

**Spec:**
- `interface Renderer { public function draw(string $s): void; }`
- `ConsoleRenderer implements Renderer`
- `abstract class Entity` with `abstract update(): void` and `abstract render(Renderer $r): void`
- `Player extends Entity` (has `$name`, `$hp = 100`; `update()` decrements hp)
- `Enemy extends Entity` (has `$kind`)
- `class Game` that takes `Entity[]` + `Renderer`, with `tick()` calling update on all then render on all

Run a few ticks and verify hp decreases.

<details><summary>Answer</summary>

```php
interface Renderer { public function draw(string $s): void; }
class ConsoleRenderer implements Renderer {
    public function draw(string $s): void { echo $s, PHP_EOL; }
}

abstract class Entity {
    abstract public function update(): void;
    abstract public function render(Renderer $r): void;
}

class Player extends Entity {
    public int $hp = 100;
    public function __construct(public string $name) {}
    public function update(): void { $this->hp -= 1; }
    public function render(Renderer $r): void {
        $r->draw("Player {$this->name} hp={$this->hp}");
    }
}

class Enemy extends Entity {
    public function __construct(public string $kind) {}
    public function update(): void {}
    public function render(Renderer $r): void { $r->draw("Enemy {$this->kind}"); }
}

class Game {
    /** @param Entity[] $entities */
    public function __construct(private array $entities, private Renderer $renderer) {}
    public function tick(): void {
        foreach ($this->entities as $e) $e->update();
        foreach ($this->entities as $e) $e->render($this->renderer);
    }
}

$g = new Game([new Player("Ash"), new Enemy("slime")], new ConsoleRenderer());
$g->tick(); $g->tick(); $g->tick();
```
</details>

If you can do this without looking at hints, you've internalized the 20%.

---

## Final 10 min — Self-check (no peeking)

1. Why is `$balance` `private`? What breaks if it's `public`?
2. Inheritance vs composition — default choice and why?
3. Polymorphism in one sentence. How do interfaces enable it in PHP?
4. SRP and DIP — state each rule and give one example of a violation.
5. A class "validates AND saves AND emails" — your move?

Stumble on any → re-read that block.

---

## PHP-specific cheat sheet

- `declare(strict_types=1);` at top of every file — stops silent type coercion.
- **Constructor property promotion** (PHP 8): `public function __construct(public string $x) {}`
- **`readonly`** (PHP 8.1+): immutable after construction. Use for value objects.
- **Interfaces > abstract classes** when you only need a contract.
- **`static::class`** vs `self::class`: `static` resolves at runtime (late static binding) — usually what you want.
- A class can `implement` many interfaces but `extend` only one class.

## What to do tomorrow

- Build a CLI app (todo list, expense tracker) using these patterns. Add Composer + PSR-4 autoloading.
- Read a small Laravel/Symfony service class — frameworks live and die by DIP via the service container.
- Write tests by passing fake implementations of your interfaces. If that's painful, your design has too many concrete dependencies.
- Skip "design patterns" books until you've shipped 2–3 OOP projects.
