# OOP in 2 Hours — The 20% That Drives 80% (PHP)

A timeboxed, hands-on plan in PHP. Type the code, don't copy-paste. If you finish a section early, move on. Run each file with `php 0X_name.php`.

## The 20% you must own

1. **Class & object** — bundle state + behavior
2. **Encapsulation** — keep internals private, expose intent
3. **Inheritance** — share behavior via "is-a"
4. **Polymorphism** — same call, different behavior (interfaces!)
5. **Composition** — build complex objects from simple ones (prefer over inheritance)
6. **SRP + DIP** — the two SOLID rules that prevent 80% of bad designs

Skip for now: traits beyond basics, magic methods past `__construct`, reflection, design pattern catalogs. Come back after you've shipped real code.

---

## Block 1 — Classes, objects, encapsulation (25 min)

**Concept (5 min):** A class is a blueprint; an object is an instance. Methods are functions that operate on the object's state via `$this`. PHP gives you real visibility keywords: `public`, `protected`, `private` — use them.

**Code along (15 min):** `01_bank_account.php`

```php
<?php
declare(strict_types=1);

class BankAccount
{
    public function __construct(
        public readonly string $owner,
        private float $balance = 0.0,
    ) {}

    public function deposit(float $amount): void
    {
        if ($amount <= 0) {
            throw new InvalidArgumentException("amount must be positive");
        }
        $this->balance += $amount;
    }

    public function withdraw(float $amount): void
    {
        if ($amount > $this->balance) {
            throw new RuntimeException("insufficient funds");
        }
        $this->balance -= $amount;
    }

    public function balance(): float
    {
        return $this->balance;
    }
}

$acc = new BankAccount("Alice", 100);
$acc->deposit(50);
$acc->withdraw(30);
echo $acc->balance(), PHP_EOL; // 120
```

**Drill (5 min):** Add `transfer(BankAccount $other, float $amount)`. Why is it better as a method than a free function? *(Lives next to the data, enforces invariants, can't be bypassed.)*

**Takeaway:** Encapsulation = state changes only through methods that enforce invariants. `private` actually prevents access — unlike Python's underscore convention.

---

## Block 2 — Inheritance & polymorphism (30 min)

**Concept (5 min):** Inheritance = "is-a". Polymorphism = caller doesn't care which subclass it has, just that the method exists. In PHP, **interfaces** and **abstract classes** make polymorphism explicit and type-checkable.

**Code along (20 min):** `02_shapes.php`

```php
<?php
declare(strict_types=1);

abstract class Shape
{
    abstract public function area(): float;

    public function describe(): string
    {
        return sprintf("%s with area %.2f", static::class, $this->area());
    }
}

class Rectangle extends Shape
{
    public function __construct(private float $w, private float $h) {}
    public function area(): float { return $this->w * $this->h; }
}

class Circle extends Shape
{
    public function __construct(private float $r) {}
    public function area(): float { return M_PI * $this->r ** 2; }
}

/** @var Shape[] $shapes */
$shapes = [new Rectangle(3, 4), new Circle(5)];
foreach ($shapes as $s) {
    echo $s->describe(), PHP_EOL; // works for both — that's polymorphism
}
```

**Drill (5 min):** Add `Triangle extends Shape`. The loop must work without modification. *(Open for extension, closed for modification.)*

**Trap to avoid:** Don't inherit "for code reuse alone." Inherit only when the subclass truly **is-a** parent and is substitutable (Liskov). If you find yourself overriding to *disable* parent behavior, you want composition.

---

## Block 3 — Composition over inheritance (25 min)

**Concept (5 min):** "Has-a" beats "is-a" most of the time. Inject collaborators via the constructor; depend on **interfaces**, not concrete classes.

**Refactor exercise (20 min):** `03_report.php`

Bad (inheritance abused):
```php
class FileWriter {
    public function write(string $data): void { /* ... */ }
}
class ReportFileWriter extends FileWriter {
    public function generate(): void { /* ... */ }
    // tightly coupled — can't swap to S3, email, stdout
}
```

Good (composition + interface):
```php
<?php
declare(strict_types=1);

interface Writer
{
    public function write(string $data): void;
}

class ConsoleWriter implements Writer
{
    public function write(string $data): void { echo $data, PHP_EOL; }
}

class FileWriter implements Writer
{
    public function __construct(private string $path) {}
    public function write(string $data): void
    {
        file_put_contents($this->path, $data);
    }
}

class Report
{
    public function __construct(private Writer $writer) {} // injected — swap freely

    public function generate(array $rows): void
    {
        $this->writer->write(implode("\n", $rows));
    }
}

(new Report(new ConsoleWriter()))->generate(["a", "b"]);
(new Report(new FileWriter("/tmp/r.txt")))->generate(["a", "b"]);
```

**Takeaway:** When you can swap a piece without rewriting the container, you've composed correctly. This is also DIP — `Report` depends on the `Writer` interface, not a concrete class.

---

## Block 4 — SRP + DIP (the two SOLID rules that matter most) (20 min)

**SRP — Single Responsibility:** A class should have one reason to change. If you describe it with "and", split it.

**DIP — Dependency Inversion:** High-level code depends on abstractions (interfaces), not concrete details. You already did this in Block 3.

**Drill (15 min):** `04_user_service.php` — refactor this smell:

```php
// BAD: one class doing 3 jobs
class UserService {
    public function create(string $name, string $email): void {
        // validates, saves to MySQL, sends email
    }
}
```

Split into:
```php
interface UserValidator { public function validate(string $name, string $email): void; }
interface UserRepository { public function save(string $name, string $email): int; }
interface EmailSender { public function send(string $to, string $subject, string $body): void; }

class UserService
{
    public function __construct(
        private UserValidator $validator,
        private UserRepository $repo,
        private EmailSender $mailer,
    ) {}

    public function create(string $name, string $email): int
    {
        $this->validator->validate($name, $email);
        $id = $this->repo->save($name, $email);
        $this->mailer->send($email, "Welcome", "Hi $name");
        return $id;
    }
}
```

Each collaborator has one reason to change. `UserService` only orchestrates.

**Sniff test:** Can you unit-test `UserService` without a real database or SMTP server? (Yes — pass mock implementations of the interfaces.) That's SRP + DIP done right.

---

## Block 5 — Mini project: a tiny game loop (20 min)

Build `05_game.php`. Pull together everything:

```php
<?php
declare(strict_types=1);

interface Renderer
{
    public function draw(string $s): void;
}

class ConsoleRenderer implements Renderer
{
    public function draw(string $s): void { echo $s, PHP_EOL; }
}

abstract class Entity
{
    abstract public function update(): void;
    abstract public function render(Renderer $r): void;
}

class Player extends Entity
{
    public int $hp = 100;
    public function __construct(public string $name) {}
    public function update(): void { $this->hp -= 1; }
    public function render(Renderer $r): void
    {
        $r->draw("Player {$this->name} hp={$this->hp}");
    }
}

class Enemy extends Entity
{
    public function __construct(public string $kind) {}
    public function update(): void {}
    public function render(Renderer $r): void
    {
        $r->draw("Enemy {$this->kind}");
    }
}

class Game
{
    /** @param Entity[] $entities */
    public function __construct(
        private array $entities,
        private Renderer $renderer,
    ) {}

    public function tick(): void
    {
        foreach ($this->entities as $e) $e->update();
        foreach ($this->entities as $e) $e->render($this->renderer);
    }
}

(new Game(
    [new Player("Ash"), new Enemy("slime")],
    new ConsoleRenderer(),
))->tick();
```

If this feels natural, you've got the 20%.

---

## Final 10 min — Self-check

Answer out loud (no peeking):

1. Why is `$balance` `private` and not `public`?
2. Difference between inheritance and composition? Default choice?
3. What's polymorphism in one sentence? How do PHP interfaces help?
4. What does SRP say? What does DIP say?
5. Given a class that "validates AND saves AND emails" — what do you do?

If you stumble on any: re-read that block. Don't move on until all 5 are reflexive.

---

## PHP-specific notes worth knowing

- **`declare(strict_types=1);`** — put it at the top of every file. PHP will stop silently coercing types.
- **Constructor property promotion** (PHP 8+): declare and assign properties in the signature. Less boilerplate.
- **`readonly`** (PHP 8.1+): immutable after construction. Use it for value objects.
- **Interfaces > abstract classes** when you only need a contract. Reach for abstract classes only when sharing implementation.
- **`static::class`** vs `self::class`: `static` resolves to the runtime class (late static binding) — what you usually want.

## What to do tomorrow

- Build a small CLI app (todo list, expense tracker) using these patterns. Use Composer + PSR-4 autoloading.
- Read a small Laravel/Symfony service class. Identify SRP/DIP — frameworks rely heavily on DIP via the service container.
- Skip "design patterns" books until you've shipped 2–3 OOP projects.
