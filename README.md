# 🚀 Go (Golang) — Zero to Pro Backend Developer

> A complete, beginner-friendly roadmap. Start at the very top with zero knowledge.
> Finish able to build and ship real production backend APIs.
>
> **How to use this:** Read top to bottom. Type out every code example yourself (don't copy-paste). Build the projects at the end of each part before moving on.

---

## 📑 Table of Contents

1. [Why Go for Backend](#1-why-go-for-backend)
2. [Setup & Your First Program](#2-setup--your-first-program)
3. [Go Fundamentals](#3-go-fundamentals)
4. [Functions, Structs & Methods](#4-functions-structs--methods)
5. [Interfaces (The Go Way)](#5-interfaces-the-go-way)
6. [Error Handling](#6-error-handling)
7. [Slices, Maps & Pointers](#7-slices-maps--pointers)
8. [Concurrency: Goroutines & Channels](#8-concurrency-goroutines--channels)
9. [Packages & Modules](#9-packages--modules)
10. [Building Your First Web Server](#10-building-your-first-web-server)
11. [Building a REST API](#11-building-a-rest-api)
12. [Working with Databases](#12-working-with-databases)
13. [Middleware, Auth & Security](#13-middleware-auth--security)
14. [Testing Your Code](#14-testing-your-code)
15. [Project Structure (Clean Architecture)](#15-project-structure-clean-architecture)
16. [Deployment with Docker](#16-deployment-with-docker)
17. [Advanced Topics](#17-advanced-topics)
18. [Projects to Build (Portfolio)](#18-projects-to-build-portfolio)
19. [Best Practices Cheat Sheet](#19-best-practices-cheat-sheet)
20. [Resources](#20-resources)

---

## 1. Why Go for Backend

Go (also called Golang) was made at Google in 2009. It's a favorite for backend work because:

- **Simple** — small language, you can learn the whole thing. No magic.
- **Fast** — compiles to a single native binary, runs close to C speed.
- **Built for concurrency** — handling thousands of requests at once is easy.
- **Great standard library** — you can build a web server with zero external packages.
- **Easy deployment** — one binary, no runtime to install on the server.

Companies using Go: Google, Uber, Netflix, Cloudflare, Docker, Kubernetes, Twitch.

**Mindset:** Go values clarity over cleverness. There is usually one obvious way to do things. Embrace it.

---

## 2. Setup & Your First Program

### Install Go

1. Download from **https://go.dev/dl/**
2. Install it for your OS.
3. Verify in your terminal:

```bash
go version
# should print something like: go version go1.22.0 linux/amd64
```

### Editor

Use **VS Code** + the official **Go extension** (by the Go Team). It gives you autocomplete, formatting on save, and error checking.

### Your First Program

Make a folder, then create `main.go`:

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, backend world!")
}
```

Run it:

```bash
go run main.go
```

**What each line means:**
- `package main` — every Go file belongs to a package. `main` means "this is a runnable program."
- `import "fmt"` — bring in the `fmt` (format) package for printing.
- `func main()` — the entry point. Execution starts here.
- `fmt.Println(...)` — print a line to the screen.

### Build a binary

```bash
go build main.go   # creates an executable file
./main             # run it (or main.exe on Windows)
```

---

## 3. Go Fundamentals

### Variables

```go
var name string = "Alice"   // explicit type
var age = 30                // type inferred
city := "London"            // short form — only inside functions

const Pi = 3.14159          // constant, can't change
```

> 💡 Use `:=` most of the time inside functions. Use `var` when you need a zero value or it's at package level.

### Basic Types

```go
var i int = 42          // integer
var f float64 = 3.14    // decimal
var b bool = true       // true / false
var s string = "hello"  // text
```

**Zero values** (what you get if you don't assign): `0` for numbers, `""` for strings, `false` for bools, `nil` for pointers/slices/maps.

### Control Flow

```go
// if / else
if age >= 18 {
    fmt.Println("adult")
} else {
    fmt.Println("minor")
}

// if with a short statement
if err := doSomething(); err != nil {
    fmt.Println("failed:", err)
}

// switch
switch day {
case "Sat", "Sun":
    fmt.Println("weekend")
default:
    fmt.Println("weekday")
}
```

### Loops

Go has only ONE loop keyword: `for`. It does everything.

```go
// classic
for i := 0; i < 5; i++ {
    fmt.Println(i)
}

// while-style
n := 0
for n < 5 {
    n++
}

// infinite (use break to exit)
for {
    break
}

// loop over a collection
nums := []int{10, 20, 30}
for index, value := range nums {
    fmt.Println(index, value)
}
```

> Use `_` to ignore a value: `for _, value := range nums { ... }`

---

## 4. Functions, Structs & Methods

### Functions

```go
func add(a int, b int) int {
    return a + b
}

// multiple return values — VERY common in Go
func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, fmt.Errorf("cannot divide by zero")
    }
    return a / b, nil
}

result, err := divide(10, 2)
```

### Structs (Go's version of objects/data models)

```go
type User struct {
    ID    int
    Name  string
    Email string
}

// create one
u := User{ID: 1, Name: "Alice", Email: "alice@mail.com"}
fmt.Println(u.Name)  // access fields with a dot
```

### Methods (functions attached to a struct)

```go
// "receiver" (u User) attaches this method to User
func (u User) Greeting() string {
    return "Hi, I'm " + u.Name
}

fmt.Println(u.Greeting())   // Hi, I'm Alice
```

**Pointer receivers** — use when the method must change the struct:

```go
func (u *User) ChangeName(newName string) {
    u.Name = newName   // modifies the real struct, not a copy
}
```

> Rule of thumb: if a method modifies the struct, use a pointer receiver `(u *User)`.

---

## 5. Interfaces (The Go Way)

An interface is a **list of method names**. Any type that has those methods automatically satisfies the interface — no "implements" keyword needed. This is called **duck typing**.

```go
type Animal interface {
    Sound() string
}

type Dog struct{}
func (d Dog) Sound() string { return "Woof" }

type Cat struct{}
func (c Cat) Sound() string { return "Meow" }

// This function works for ANY Animal
func describe(a Animal) {
    fmt.Println("This animal says", a.Sound())
}

describe(Dog{})  // works
describe(Cat{})  // works too
```

**Why this matters for backend:** interfaces let you swap implementations. For example, a `UserStore` interface lets you use a real database in production and a fake one in tests, without changing your code.

---

## 6. Error Handling

Go does NOT use try/catch. Errors are values you return and check.

```go
func readConfig(path string) (string, error) {
    if path == "" {
        return "", fmt.Errorf("path is empty")
    }
    return "config data", nil
}

// Always check the error right away
data, err := readConfig("")
if err != nil {
    fmt.Println("Error:", err)
    return
}
fmt.Println(data)
```

### Wrapping errors (add context)

```go
if err != nil {
    return fmt.Errorf("loading config failed: %w", err)
}
```

The `%w` keeps the original error so callers can inspect it with `errors.Is` and `errors.As`.

### Panic & Recover

`panic` crashes the program. Only use it for truly unrecoverable situations. For normal flow, **always return errors**.

> 🔑 The single most important Go habit: `if err != nil { ... }`. You'll write it thousands of times. It's the language's heartbeat.

---

## 7. Slices, Maps & Pointers

### Slices (dynamic arrays — you'll use these constantly)

```go
nums := []int{1, 2, 3}
nums = append(nums, 4)        // add an item
fmt.Println(nums[0])          // first item
fmt.Println(len(nums))        // length
sub := nums[1:3]              // slice from index 1 up to (not including) 3
```

### Maps (key → value, like a dictionary)

```go
ages := map[string]int{
    "Alice": 30,
    "Bob":   25,
}
ages["Carol"] = 28           // add / update
delete(ages, "Bob")          // remove

age, exists := ages["Alice"] // check if a key exists
if exists {
    fmt.Println(age)
}
```

### Pointers (a reference to a value's memory address)

```go
x := 10
p := &x        // p holds the address of x
fmt.Println(*p) // *p reads the value at that address → 10
*p = 20         // change x through the pointer
fmt.Println(x)  // 20
```

You mostly meet pointers through struct method receivers and when passing big structs around to avoid copying.

---

## 8. Concurrency: Goroutines & Channels

This is Go's superpower. It lets a backend handle many tasks at the same time.

### Goroutines (lightweight threads)

```go
go doWork()   // runs doWork() concurrently, doesn't wait

// example
func main() {
    go fmt.Println("running in background")
    time.Sleep(time.Second) // give it time to run
}
```

A goroutine is extremely cheap — you can run thousands at once.

### Channels (safe communication between goroutines)

```go
ch := make(chan string)

go func() {
    ch <- "hello"   // send into the channel
}()

msg := <-ch         // receive from the channel (waits until something arrives)
fmt.Println(msg)
```

### WaitGroup (wait for many goroutines to finish)

```go
var wg sync.WaitGroup

for i := 0; i < 3; i++ {
    wg.Add(1)
    go func(id int) {
        defer wg.Done()
        fmt.Println("worker", id)
    }(i)
}

wg.Wait()  // blocks until all 3 are done
```

> ⚠️ Concurrency is powerful but tricky. Beginner rule: **don't share memory between goroutines — communicate through channels.** Learn the basics now, go deep later.

---

## 9. Packages & Modules

### Modules

A module is your project. Initialize it once:

```bash
go mod init github.com/yourname/myapp
```

This creates `go.mod`, which tracks your project's name and dependencies.

### Adding a dependency

```bash
go get github.com/gin-gonic/gin
```

Then import and use it. Go records the version in `go.mod` and checksums in `go.sum`.

### Useful commands

```bash
go mod tidy     # clean up unused dependencies
go run .        # run the whole package
go build .      # build the project
go test ./...   # run all tests
go fmt ./...    # auto-format all code
```

### Organizing your own packages

```
myapp/
├── go.mod
├── main.go
└── internal/
    └── user/
        └── user.go    // package user
```

```go
// user.go
package user

func New(name string) string {
    return "User: " + name
}
```

```go
// main.go
import "github.com/yourname/myapp/internal/user"
```

> `internal/` is special: only your own module can import code inside it. Great for private logic.

---

## 10. Building Your First Web Server

Go's standard library alone can build a real server. No framework needed.

```go
package main

import (
    "fmt"
    "net/http"
)

func handler(w http.ResponseWriter, r *http.Request) {
    fmt.Fprintln(w, "Hello from my Go server!")
}

func main() {
    http.HandleFunc("/", handler)
    fmt.Println("Server running on http://localhost:8080")
    http.ListenAndServe(":8080", nil)
}
```

Run it, then open `http://localhost:8080` in a browser.

**Breakdown:**
- `http.HandleFunc("/", handler)` — when someone visits `/`, run `handler`.
- `w http.ResponseWriter` — you write your response into `w`.
- `r *http.Request` — info about the incoming request (URL, headers, body).
- `http.ListenAndServe(":8080", nil)` — start listening on port 8080.

---

## 11. Building a REST API

A REST API sends and receives **JSON**. Let's build a small in-memory "tasks" API.

### Encoding & decoding JSON

```go
type Task struct {
    ID    int    `json:"id"`
    Title string `json:"title"`
    Done  bool   `json:"done"`
}
```

Those backtick parts (`` `json:"id"` ``) are **struct tags** — they control the JSON field names.

### A full mini API (standard library)

```go
package main

import (
    "encoding/json"
    "net/http"
    "strconv"
    "sync"
)

type Task struct {
    ID    int    `json:"id"`
    Title string `json:"title"`
    Done  bool   `json:"done"`
}

var (
    tasks  = []Task{}
    nextID = 1
    mu     sync.Mutex // protect shared data from concurrent access
)

func tasksHandler(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")

    switch r.Method {
    case http.MethodGet:
        mu.Lock()
        json.NewEncoder(w).Encode(tasks)
        mu.Unlock()

    case http.MethodPost:
        var t Task
        if err := json.NewDecoder(r.Body).Decode(&t); err != nil {
            http.Error(w, "bad request", http.StatusBadRequest)
            return
        }
        mu.Lock()
        t.ID = nextID
        nextID++
        tasks = append(tasks, t)
        mu.Unlock()
        w.WriteHeader(http.StatusCreated)
        json.NewEncoder(w).Encode(t)

    default:
        http.Error(w, "method not allowed", http.StatusMethodNotAllowed)
    }
}

func main() {
    http.HandleFunc("/tasks", tasksHandler)
    http.ListenAndServe(":8080", nil)
}
```

Test it from another terminal:

```bash
# add a task
curl -X POST localhost:8080/tasks -d '{"title":"Learn Go","done":false}'

# list tasks
curl localhost:8080/tasks
```

### Using a framework (Gin) — faster for real projects

Most teams use a router/framework. **Gin** is the most popular.

```bash
go get github.com/gin-gonic/gin
```

```go
package main

import "github.com/gin-gonic/gin"

func main() {
    r := gin.Default()

    r.GET("/ping", func(c *gin.Context) {
        c.JSON(200, gin.H{"message": "pong"})
    })

    r.POST("/tasks", func(c *gin.Context) {
        var t struct {
            Title string `json:"title"`
        }
        if err := c.ShouldBindJSON(&t); err != nil {
            c.JSON(400, gin.H{"error": err.Error()})
            return
        }
        c.JSON(201, gin.H{"created": t.Title})
    })

    r.Run(":8080")
}
```

Gin gives you easy routing, JSON binding, validation, and middleware. Other popular choices: **Echo**, **Fiber**, **Chi**.

---

## 12. Working with Databases

Real backends store data in a database. Let's use **PostgreSQL** (the most popular for Go).

### Option A: Standard `database/sql` (raw, full control)

```bash
go get github.com/lib/pq    # PostgreSQL driver
```

```go
package main

import (
    "database/sql"
    "log"

    _ "github.com/lib/pq"
)

func main() {
    db, err := sql.Open("postgres",
        "host=localhost user=me password=secret dbname=app sslmode=disable")
    if err != nil {
        log.Fatal(err)
    }
    defer db.Close()

    // INSERT
    _, err = db.Exec(
        "INSERT INTO users (name, email) VALUES ($1, $2)",
        "Alice", "alice@mail.com",
    )

    // SELECT
    rows, err := db.Query("SELECT id, name FROM users")
    defer rows.Close()
    for rows.Next() {
        var id int
        var name string
        rows.Scan(&id, &name)
        log.Println(id, name)
    }
}
```

> Always use `$1`, `$2` placeholders — never build SQL strings by hand. This prevents **SQL injection**.

### Option B: GORM (ORM — less SQL, faster development)

```bash
go get gorm.io/gorm gorm.io/driver/postgres
```

```go
type User struct {
    ID    uint   `gorm:"primaryKey"`
    Name  string
    Email string `gorm:"unique"`
}

db, _ := gorm.Open(postgres.Open(dsn), &gorm.Config{})
db.AutoMigrate(&User{})              // creates the table automatically

db.Create(&User{Name: "Alice", Email: "alice@mail.com"})  // INSERT

var user User
db.First(&user, "name = ?", "Alice") // SELECT one

db.Model(&user).Update("Name", "Alicia") // UPDATE
db.Delete(&user)                          // DELETE
```

**Which to use?** Learn raw `database/sql` first so you understand what's happening. Use GORM (or `sqlc`, `sqlx`) when you want to move faster on bigger projects.

---

## 13. Middleware, Auth & Security

### Middleware

Middleware is code that runs **before/after** your handlers — for logging, auth, etc.

```go
func loggingMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        log.Println(r.Method, r.URL.Path)
        next.ServeHTTP(w, r) // pass control to the next handler
    })
}
```

In Gin:

```go
r.Use(func(c *gin.Context) {
    log.Println(c.Request.Method, c.Request.URL.Path)
    c.Next()
})
```

### Password hashing (NEVER store plain passwords)

```bash
go get golang.org/x/crypto/bcrypt
```

```go
hash, _ := bcrypt.GenerateFromPassword([]byte("mypassword"), bcrypt.DefaultCost)

// later, to check a login:
err := bcrypt.CompareHashAndPassword(hash, []byte("mypassword"))
if err == nil {
    // password correct
}
```

### JWT authentication (token-based login)

```bash
go get github.com/golang-jwt/jwt/v5
```

```go
// create a token after a successful login
token := jwt.NewWithClaims(jwt.SigningMethodHS256, jwt.MapClaims{
    "user_id": 42,
    "exp":     time.Now().Add(24 * time.Hour).Unix(),
})
signed, _ := token.SignedString([]byte("your-secret-key"))
```

The client sends this token in the `Authorization: Bearer <token>` header on future requests. Your auth middleware verifies it.

### Security basics checklist

- ✅ Hash passwords with bcrypt.
- ✅ Use parameterized SQL queries.
- ✅ Validate all user input.
- ✅ Keep secrets in environment variables, never in code.
- ✅ Use HTTPS in production.
- ✅ Set request timeouts and body size limits.

---

## 14. Testing Your Code

Go has testing built in. Test files end in `_test.go`.

```go
// math.go
package math

func Add(a, b int) int { return a + b }
```

```go
// math_test.go
package math

import "testing"

func TestAdd(t *testing.T) {
    got := Add(2, 3)
    want := 5
    if got != want {
        t.Errorf("Add(2,3) = %d; want %d", got, want)
    }
}
```

Run tests:

```bash
go test ./...           # run all tests
go test -v ./...        # verbose
go test -cover ./...    # show coverage
```

### Table-driven tests (the idiomatic Go style)

```go
func TestAdd(t *testing.T) {
    cases := []struct {
        name     string
        a, b     int
        want     int
    }{
        {"positives", 2, 3, 5},
        {"with zero", 0, 7, 7},
        {"negatives", -1, -1, -2},
    }

    for _, c := range cases {
        t.Run(c.name, func(t *testing.T) {
            if got := Add(c.a, c.b); got != c.want {
                t.Errorf("got %d, want %d", got, c.want)
            }
        })
    }
}
```

For HTTP handlers, use the `net/http/httptest` package to test without starting a real server.

---

## 15. Project Structure (Clean Architecture)

As projects grow, organize them in layers. A common, sane layout:

```
myapp/
├── go.mod
├── cmd/
│   └── api/
│       └── main.go          # entry point — wires everything together
├── internal/
│   ├── handler/             # HTTP layer (reads requests, writes responses)
│   │   └── user_handler.go
│   ├── service/             # business logic (the rules)
│   │   └── user_service.go
│   ├── repository/          # database layer (storage)
│   │   └── user_repo.go
│   └── model/               # data structures
│       └── user.go
├── pkg/                     # reusable code safe to share
├── config/                  # configuration loading
└── migrations/              # database schema files
```

**The idea (layered / "clean" architecture):**
- **Handler** → talks HTTP, knows nothing about the database.
- **Service** → contains business rules, knows nothing about HTTP.
- **Repository** → talks to the database, knows nothing about business rules.

Each layer depends on the one below it through **interfaces**, so you can swap or test each piece independently.

```go
// repository defines an interface
type UserRepository interface {
    Save(u model.User) error
    FindByID(id int) (model.User, error)
}

// service uses the interface, not a concrete database
type UserService struct {
    repo UserRepository
}
```

> Start simple. Don't over-engineer a small project. Add layers as complexity grows.

---

## 16. Deployment with Docker

Go produces a single binary, which makes Docker images tiny and fast.

### Dockerfile (multi-stage build)

```dockerfile
# --- Build stage ---
FROM golang:1.22 AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o server ./cmd/api

# --- Run stage (tiny final image) ---
FROM alpine:latest
WORKDIR /app
COPY --from=builder /app/server .
EXPOSE 8080
CMD ["./server"]
```

Build and run:

```bash
docker build -t myapp .
docker run -p 8080:8080 myapp
```

### Configuration via environment variables

```go
import "os"

port := os.Getenv("PORT")
if port == "" {
    port = "8080"
}
```

Never hardcode database passwords or API keys — read them from the environment.

### Where to deploy

- **Railway / Render / Fly.io** — easiest for beginners.
- **AWS / Google Cloud / DigitalOcean** — more control.
- Any platform that runs Docker containers will run your Go app.

---

## 17. Advanced Topics

Once you're comfortable, level up with these:

### `context` package
Used to carry deadlines, cancellation, and request-scoped values across function calls. Essential for real backends — every database call and HTTP request should accept a `context.Context`.

```go
func GetUser(ctx context.Context, id int) (User, error) {
    // pass ctx down to the DB query so it can be cancelled/timed-out
}
```

### Graceful shutdown
Let in-flight requests finish before the server stops.

### Structured logging
Use `log/slog` (built into Go 1.21+) for JSON logs that monitoring tools can read.

### Configuration management
Use **Viper** or env files to manage settings across dev/staging/production.

### gRPC
A fast, typed alternative to REST for service-to-service communication.

### Message queues
**Kafka**, **RabbitMQ**, or **NATS** for handling background jobs and events.

### Caching
**Redis** for fast, in-memory caching of frequent data.

### Observability
Metrics (**Prometheus**), tracing (**OpenTelemetry**), and dashboards (**Grafana**).

### Rate limiting & circuit breakers
Protect your service from overload and cascading failures.

---

## 18. Projects to Build (Portfolio)

Building is how you actually learn. Do these in order:

| Level | Project | What you'll practice |
|-------|---------|----------------------|
| 🟢 Beginner | CLI to-do list | structs, slices, file I/O |
| 🟢 Beginner | URL shortener | HTTP server, maps, JSON |
| 🟡 Intermediate | REST API for a blog | routing, PostgreSQL, CRUD |
| 🟡 Intermediate | Auth system | JWT, bcrypt, middleware |
| 🟡 Intermediate | Weather API proxy | calling external APIs, caching |
| 🔴 Advanced | E-commerce backend | clean architecture, payments, orders |
| 🔴 Advanced | Real-time chat | WebSockets, goroutines, channels |
| 🔴 Advanced | Microservices + gRPC | service communication, Docker Compose |

**Tip:** Put each project on GitHub with a clear README. This becomes your portfolio when applying for jobs.

---

## 19. Best Practices Cheat Sheet

```
✅ Always check errors — if err != nil { ... }
✅ Run go fmt (or format on save) — never argue about style
✅ Keep functions small and focused
✅ Accept interfaces, return structs
✅ Use context.Context for anything that talks to the network/DB
✅ Don't panic in normal flow — return errors
✅ Name things clearly; Go favors short but meaningful names
✅ Write tests as you go, not at the end
✅ Use go vet and a linter (golangci-lint) to catch bugs early
✅ Keep secrets in env vars, never in code
✅ Prefer the standard library before reaching for a dependency
✅ Document exported functions with comments
```

### The Go philosophy in one line

> **Clear is better than clever.** Write code your teammate (and future you) can read at 2 AM.

---

## 20. Resources

### Official (start here, they're excellent)
- **A Tour of Go** — https://go.dev/tour/ (interactive, do this first)
- **Effective Go** — https://go.dev/doc/effective_go
- **Go by Example** — https://gobyexample.com/ (bite-sized, practical)
- **Standard library docs** — https://pkg.go.dev/std

### Books
- *The Go Programming Language* (Donovan & Kernighan) — the classic.
- *Let's Go* & *Let's Go Further* (Alex Edwards) — best for web/backend, highly recommended.
- *100 Go Mistakes and How to Avoid Them* (Teiva Harsanyi).

### Practice
- **Exercism Go track** — https://exercism.org/tracks/go (free mentored exercises)
- **Gophercises** — https://gophercises.com/

### Community
- r/golang on Reddit
- Gophers Slack (https://invite.slack.golangbridge.org/)
- The official Go blog — https://go.dev/blog/

---

## 🎯 Suggested 12-Week Plan

| Weeks | Focus |
|-------|-------|
| 1–2 | Fundamentals (sections 3–7) + Tour of Go |
| 3 | Concurrency basics (section 8) |
| 4 | Packages, modules, build a CLI project |
| 5–6 | Web server + REST API (sections 10–11) |
| 7–8 | Databases (section 12), build a blog API |
| 9 | Auth, middleware, security (section 13) |
| 10 | Testing (section 14) + clean architecture (section 15) |
| 11 | Docker + deploy a real project (section 16) |
| 12 | Pick one advanced topic + polish a portfolio project |

---

**You've got this. Go is one of the most approachable backend languages out there.**
**Type code every day, build real things, and in a few months you'll be shipping production backends.** 🚀

*Happy coding!*
