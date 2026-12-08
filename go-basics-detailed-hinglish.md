# Go Language – Phase 1: Basics

A detailed, example-driven introduction to Go (Golang), starting from installation and moving through core language concepts and a small project.

---

## 1. Introduction to Go

Go is a general-purpose, statically typed, compiled programming language developed at Google. It is designed for simplicity, performance, and scalable software.

Common use cases:

- Backend development and REST APIs
- Microservices
- Cloud-native applications
- CLI tools
- Distributed systems
- Concurrent applications

### Key features

| Feature | Meaning |
|---|---|
| Statically typed | Types are checked at compile time |
| Compiled | Source code is compiled into an executable |
| Garbage collected | Memory is automatically managed |
| Concurrent | Goroutines and channels support concurrent execution |
| Simple syntax | Relatively small language with straightforward constructs |
| Standard library | Common functionality is available without external dependencies |

### Go vs JavaScript vs Python

| Feature | Go | JavaScript | Python |
|---|---|---|---|
| Typing | Static | Dynamic | Dynamic |
| Execution | Compiled | JIT/interpreted runtimes | Interpreted |
| Concurrency | Goroutines | Event loop, workers | Threads, async, processes |
| Performance | Generally high | Varies by runtime | Generally lower |
| Memory management | Garbage collection | Garbage collection | Reference counting + GC in CPython |

**Short note (Hinglish):** Go ka main focus hai simple syntax ke saath fast aur scalable applications banana. Backend development ke liye Go ek strong choice hai.

## 2. Installing Go and Setting Up Your Environment

Download Go from the [official Go downloads page](https://go.dev/dl/).

Verify installation:

```bash
go version
```

Create a project:

```bash
mkdir go-learning
cd go-learning
go mod init example.com/go-learning
```

Project structure:

```text
go-learning/
├── go.mod
└── main.go
```

Common commands:

| Command | Purpose |
|---|---|
| `go version` | Check installed version |
| `go help` | Show Go command help |
| `go run .` | Compile and run current package |
| `go build .` | Build executable |
| `go mod init` | Create a module |
| `go mod tidy` | Clean up dependencies |
| `go fmt ./...` | Format Go code |
| `go test ./...` | Run tests |

**Short note (Hinglish):** Go install karne ke baad `go version` se verify karo. Har project ke liye `go mod init` se module initialize karo.

## 3. Your First Go Program

Create `main.go`:

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, World!")
}
```

Run it:

```bash
go run .
```

Output:

```text
Hello, World!
```

### Understanding the program

**`package main`**

Every Go source file belongs to a package. `package main` is used for executable programs.

**`import`**

Imports functionality from another package. Here, `fmt` provides formatted input and output.

```go
import (
    "fmt"
    "math"
    "strings"
)
```

**`func main()`**

`func` declares a function. `main()` is the entry point of an executable program.

**`fmt.Println()`**

Prints values followed by a newline.

```go
fmt.Print("Hello")
fmt.Println("Hello")
fmt.Printf("Age: %d\n", 23)
```

**Short note (Hinglish):** Go program ka execution `main()` se start hota hai. `package main` batata hai ki hum executable application bana rahe hain.

## 4. Variables in Go

A variable is a named storage location used to hold a value. Every Go variable has a type.

### 4.1 Using `var`

```go
package main

import "fmt"

func main() {
    var name string = "Ayush"
    var age int = 23

    fmt.Println(name)
    fmt.Println(age)
}
```

Syntax:

```go
var variableName dataType = value
```

You can omit the initial value:

```go
var name string
var age int

fmt.Println(name) // ""
fmt.Println(age)  // 0
```

Go assigns the type's zero value.

### 4.2 Type inference

```go
var name = "Ayush"
var age = 23
var salary = 50000.50
```

Go infers the types from the initial values.

### 4.3 Short variable declaration: `:=`

```go
func main() {
    name := "Ayush"
    age := 23
    isWorking := true

    fmt.Println(name, age, isWorking)
}
```

Rules:

- `:=` can only be used inside functions.
- `var` can be used at package level.
- Unused local variables cause compilation errors.
- A variable's type does not change after declaration.

### 4.4 Multiple declarations

```go
var (
    name   string = "Ayush"
    age    int    = 23
    active bool   = true
)

city, country := "Pune", "India"
```

### 4.5 Reassignment

```go
age := 23
age = 24

fmt.Println(age)
```

`:=` declares; `=` assigns a new value.

### 4.6 Blank identifier

Use `_` to ignore a value:

```go
name, _ := getUser()
fmt.Println(name)
```

**Short note (Hinglish):** `var` traditional declaration hai, jabki `:=` short declaration hai. Go type infer kar sakta hai, lekin variable ka type statically fixed rehta hai.

## 5. Data Types in Go

Go is statically typed. Every variable has a defined type.

### 5.1 Basic types

| Category | Types | Example |
|---|---|---|
| Boolean | `bool` | `true` |
| String | `string` | `"Hello"` |
| Integer | `int`, `int8`, `int16`, `int32`, `int64` | `100` |
| Unsigned integer | `uint`, `uint8`, `uint16`, `uint32`, `uint64` | `100` |
| Floating point | `float32`, `float64` | `10.5` |
| Complex | `complex64`, `complex128` | `2 + 3i` |
| Byte | `byte` | `65` |
| Rune | `rune` | `'A'` |

### 5.2 Integer types

```go
var age int = 23
var count int8 = 100
var population int64 = 1000000
```

- `int` is generally 32-bit or 64-bit depending on the architecture.
- `int8` ranges from -128 to 127.
- `int16` ranges from -32,768 to 32,767.
- `int32` ranges from approximately -2.1 billion to 2.1 billion.
- `int64` supports larger integer values.

### 5.3 Floating-point types

```go
var price float32 = 99.50
var salary float64 = 50000.75
```

Prefer `float64` for most general floating-point calculations.

### 5.4 Boolean

```go
isActive := true
isAdmin := false

fmt.Println(isActive && isAdmin)
```

A boolean can only be `true` or `false`.

### 5.5 Strings

```go
name := "Ayush"

fmt.Println(len(name))
fmt.Println(name[0])
```

`len(name)` returns the number of bytes. `name[0]` returns the first byte.

Strings are immutable in Go.

### 5.6 Byte vs rune

A `byte` is an alias for `uint8`. A `rune` is an alias for `int32` and represents a Unicode code point.

```go
package main

import "fmt"

func main() {
    text := "A界"

    fmt.Println(len(text))

    for index, char := range text {
        fmt.Println(index, char, string(char))
    }

    runes := []rune(text)
    fmt.Println(len(runes))
}
```

`A` occupies one UTF-8 byte; `界` occupies three. The string has four bytes but two Unicode code points.

**Short note (Hinglish):** `len(string)` bytes count karta hai, necessarily characters nahi. Unicode text handle karte waqt `rune` samajhna important hai.

## 6. Constants in Go

A constant is a value that cannot be changed after declaration.

```go
package main

import "fmt"

func main() {
    const pi = 3.14159
    const appName = "Go Learning"

    fmt.Println(pi)
    fmt.Println(appName)
}
```

### 6.1 Typed and untyped constants

```go
const age int = 23 // typed
const number = 23  // untyped
```

Untyped constants can be used in different compatible contexts:

```go
const number = 10

var x int = number
var y float64 = number

fmt.Println(x, y)
```

### 6.2 Multiple constants

```go
const (
    Monday    = 1
    Tuesday   = 2
    Wednesday = 3
)
```

### 6.3 `iota`

`iota` generates successive integer constants within a constant declaration.

```go
const (
    Sunday = iota
    Monday
    Tuesday
    Wednesday
)
```

Values are `0`, `1`, `2`, and `3`.

**Short note (Hinglish):** `const` fixed values ke liye use hota hai. `iota` sequential values generate karta hai, jo enum-like values define karne mein useful hai.

## 7. Type Conversion in Go

Go does not automatically convert one numeric type into another. Convert explicitly.

### 7.1 Integer to float

```go
var a int = 10
var b float64 = float64(a)

fmt.Println(b)
```

### 7.2 Float to integer

```go
var price float64 = 99.99
var result int = int(price)

fmt.Println(result) // 99
```

The fractional part is truncated, not rounded.

### 7.3 String to integer

Use `strconv.Atoi`:

```go
package main

import (
    "fmt"
    "strconv"
)

func main() {
    age := "23"

    number, err := strconv.Atoi(age)
    if err != nil {
        fmt.Println("Invalid number:", err)
        return
    }

    fmt.Println(number)
}
```

### 7.4 Integer to string

```go
age := 23
result := strconv.Itoa(age)

fmt.Println(result)
fmt.Printf("%T\n", result) // string
```

### 7.5 String to float

```go
price := "99.50"

value, err := strconv.ParseFloat(price, 64)
if err != nil {
    fmt.Println(err)
    return
}

fmt.Println(value)
```

**Short note (Hinglish):** Go mein automatic numeric type conversion nahi hota. Ek type ko doosre type mein convert karne ke liye explicitly conversion karna padta hai.

## 8. Operators in Go

Operators perform operations on values and variables.

### 8.1 Arithmetic operators

| Operator | Meaning |
|---|---|
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |
| `%` | Remainder |

```go
a := 10
b := 3

fmt.Println(a + b) // 13
fmt.Println(a - b) // 7
fmt.Println(a * b) // 30
fmt.Println(a / b) // 3
fmt.Println(a % b) // 1
```

Integer division truncates the fractional part:

```go
fmt.Println(10 / 3)       // 3
fmt.Println(10.0 / 3.0)   // approximately 3.333
```

### 8.2 Comparison operators

```go
a := 10
b := 20

fmt.Println(a == b)
fmt.Println(a != b)
fmt.Println(a > b)
fmt.Println(a < b)
fmt.Println(a >= b)
fmt.Println(a <= b)
```

Comparison expressions return a boolean.

### 8.3 Logical operators

| Operator | Meaning |
|---|---|
| `&&` | AND |
| `\|\|` | OR |
| `!` | NOT |

```go
age := 23
hasID := true

if age >= 18 && hasID {
    fmt.Println("Allowed")
}
```

### 8.4 Assignment operators

```go
x := 10

x += 5
x -= 2
x *= 2
x /= 2
```

### 8.5 Increment and decrement

```go
x := 10
x++
x--

fmt.Println(x)
```

`x++` is valid; `++x` is invalid. In Go, `++` and `--` are statements, not expressions.

### 8.6 Bitwise operators

| Operator | Meaning |
|---|---|
| `&` | Bitwise AND |
| `\|` | Bitwise OR |
| `^` | Bitwise XOR |
| `&^` | Bit clear |
| `<<` | Left shift |
| `>>` | Right shift |

```go
a := 5 // 0101
b := 3 // 0011

fmt.Println(a & b)  // 1
fmt.Println(a | b)  // 7
fmt.Println(a ^ b)  // 6
fmt.Println(a << 1) // 10
fmt.Println(a >> 1) // 2
```

**Short note (Hinglish):** Arithmetic operators calculations ke liye, comparison operators conditions ke liye aur logical operators multiple conditions combine karne ke liye use hote hain.

## 9. Input and Output

Go provides the `fmt` package for basic input and output.

### 9.1 Print functions

```go
fmt.Print("Hello")
fmt.Println("Hello")
fmt.Printf("Hello %s", "Ayush")
```

- `Print`: prints without automatically adding a newline.
- `Println`: adds spaces between arguments and ends with a newline.
- `Printf`: prints using formatting verbs.

### 9.2 Formatting verbs

| Verb | Purpose |
|---|---|
| `%v` | Default value format |
| `%T` | Value type |
| `%d` | Integer |
| `%f` | Floating-point |
| `%.2f` | Float with two decimal places |
| `%s` | String |
| `%t` | Boolean |
| `%q` | Quoted string |
| `%p` | Pointer address |

```go
name := "Ayush"
age := 23
salary := 50000.75

fmt.Printf("Name: %s\n", name)
fmt.Printf("Age: %d\n", age)
fmt.Printf("Salary: %.2f\n", salary)
fmt.Printf("Type: %T\n", age)
```

### 9.3 Input using `fmt.Scan`

```go
package main

import "fmt"

func main() {
    var name string
    var age int

    fmt.Print("Enter name: ")
    fmt.Scan(&name)

    fmt.Print("Enter age: ")
    fmt.Scan(&age)

    fmt.Printf("Hello %s, your age is %d\n", name, age)
}
```

`Scan` receives pointers because it needs to write the input into the variables.

### 9.4 Reading a full line

`fmt.Scan` separates input using whitespace. Use `bufio` to read a full line.

```go
package main

import (
    "bufio"
    "fmt"
    "os"
    "strings"
)

func main() {
    reader := bufio.NewReader(os.Stdin)

    fmt.Print("Enter your full name: ")

    name, err := reader.ReadString('\n')
    if err != nil {
        fmt.Println(err)
        return
    }

    name = strings.TrimSpace(name)
    fmt.Println("Hello", name)
}
```

**Short note (Hinglish):** `fmt.Scan()` basic input ke liye useful hai. Spaces ke saath full line read karne ke liye `bufio.Reader` use karo.

## 10. Conditional Statements

Conditional statements execute code based on conditions.

### 10.1 Basic `if`

```go
age := 23

if age >= 18 {
    fmt.Println("Adult")
}
```

### 10.2 `if-else`

```go
age := 16

if age >= 18 {
    fmt.Println("Eligible to vote")
} else {
    fmt.Println("Not eligible")
}
```

### 10.3 `else if`

```go
marks := 85

if marks >= 90 {
    fmt.Println("Grade A")
} else if marks >= 75 {
    fmt.Println("Grade B")
} else if marks >= 60 {
    fmt.Println("Grade C")
} else {
    fmt.Println("Fail")
}
```

### 10.4 Initialization in `if`

```go
if number := 10; number%2 == 0 {
    fmt.Println("Even")
} else {
    fmt.Println("Odd")
}
```

`number` is scoped to the `if` statement and its associated `else` block.

### 10.5 Nested `if`

```go
age := 23
hasID := true

if age >= 18 {
    if hasID {
        fmt.Println("Entry allowed")
    } else {
        fmt.Println("ID required")
    }
}
```

**Short note (Hinglish):** `if-else` conditions ke basis par execution control karta hai. Go mein condition ke around parentheses required nahi hain.

## 11. Switch Statements

`switch` makes multiple comparisons easier to read.

### 11.1 Basic switch

```go
day := 2

switch day {
case 1:
    fmt.Println("Monday")
case 2:
    fmt.Println("Tuesday")
case 3:
    fmt.Println("Wednesday")
default:
    fmt.Println("Invalid day")
}
```

Go automatically stops after a matching case. You generally do not need `break`.

### 11.2 Multiple values in one case

```go
day := "Saturday"

switch day {
case "Saturday", "Sunday":
    fmt.Println("Weekend")
default:
    fmt.Println("Weekday")
}
```

### 11.3 Expressionless switch

```go
age := 23

switch {
case age < 18:
    fmt.Println("Minor")
case age >= 18 && age < 60:
    fmt.Println("Adult")
default:
    fmt.Println("Senior")
}
```

### 11.4 Type switch preview

```go
var value any = "Hello"

switch v := value.(type) {
case int:
    fmt.Println("Integer:", v)
case string:
    fmt.Println("String:", v)
default:
    fmt.Println("Unknown type")
}
```

**Short note (Hinglish):** Multiple conditions check karni ho toh `switch` code ko readable banata hai. Go matching case ke baad automatically exit karta hai.

## 12. Loops in Go

Go uses the `for` keyword for all loop forms.

### 12.1 Traditional loop

```go
for i := 0; i < 5; i++ {
    fmt.Println(i)
}
```

Execution:

1. Initialize `i`.
2. Check the condition.
3. Execute the loop body.
4. Execute the post statement.
5. Repeat until the condition is false.

### 12.2 While-style loop

```go
i := 0

for i < 5 {
    fmt.Println(i)
    i++
}
```

### 12.3 Infinite loop

```go
for {
    fmt.Println("Running")
    break
}
```

### 12.4 `break`

`break` terminates the nearest enclosing loop or switch.

```go
for i := 0; i < 10; i++ {
    if i == 5 {
        break
    }

    fmt.Println(i)
}
```

### 12.5 `continue`

`continue` skips the remaining body of the current iteration.

```go
for i := 1; i <= 10; i++ {
    if i%2 == 0 {
        continue
    }

    fmt.Println(i)
}
```

Output: `1 3 5 7 9`

### 12.6 Nested loops

```go
for i := 1; i <= 3; i++ {
    for j := 1; j <= 3; j++ {
        fmt.Print("* ")
    }
    fmt.Println()
}
```

### 12.7 `range`

`range` iterates over arrays, slices, maps, strings, and channels.

```go
numbers := []int{10, 20, 30, 40}

for index, value := range numbers {
    fmt.Println(index, value)
}
```

Only values:

```go
for _, value := range numbers {
    fmt.Println(value)
}
```

Only indexes:

```go
for index := range numbers {
    fmt.Println(index)
}
```

### 12.8 Iterating over strings

```go
text := "Go界"

for index, char := range text {
    fmt.Println(index, string(char))
}
```

The index is a byte offset, while `char` is a rune.

**Short note (Hinglish):** Go mein `for` traditional loop, while-style loop aur infinite loop sab handle karta hai. `range` collections iterate karne ke liye useful hai.

## 13. Functions in Go

Functions are reusable blocks of code that perform a particular task.

### 13.1 Basic function

```go
package main

import "fmt"

func greet() {
    fmt.Println("Hello, Ayush")
}

func main() {
    greet()
}
```

### 13.2 Function parameters

```go
func greet(name string) {
    fmt.Println("Hello", name)
}

func main() {
    greet("Ayush")
    greet("Rahul")
}
```

### 13.3 Return value

```go
func add(a int, b int) int {
    return a + b
}

func main() {
    result := add(10, 20)
    fmt.Println(result)
}
```

### 13.4 Multiple return values

```go
func calculate(a, b int) (int, int) {
    sum := a + b
    difference := a - b

    return sum, difference
}

func main() {
    sum, difference := calculate(20, 10)
    fmt.Println(sum, difference)
}
```

### 13.5 Ignoring a return value

```go
sum, _ := calculate(20, 10)
fmt.Println(sum)
```

### 13.6 Named return values

```go
func calculate(a, b int) (sum int, difference int) {
    sum = a + b
    difference = a - b
    return
}
```

A bare `return` returns the named result variables. Explicit return values are often clearer in larger functions.

### 13.7 Variadic functions

A variadic function accepts a variable number of arguments.

```go
func sum(numbers ...int) int {
    total := 0

    for _, number := range numbers {
        total += number
    }

    return total
}

func main() {
    fmt.Println(sum(10, 20))
    fmt.Println(sum(10, 20, 30))
    fmt.Println(sum(1, 2, 3, 4, 5))
}
```

Pass a slice using `...`:

```go
numbers := []int{10, 20, 30}
result := sum(numbers...)
```

### 13.8 Functions as values

Functions are first-class values. They can be assigned to variables and passed as arguments.

```go
func add(a, b int) int {
    return a + b
}

func main() {
    operation := add
    result := operation(10, 20)
    fmt.Println(result)
}
```

### 13.9 Anonymous functions

```go
func main() {
    result := func(a, b int) int {
        return a * b
    }(5, 4)

    fmt.Println(result)
}
```

### 13.10 Closures

A closure can access variables from its surrounding scope.

```go
func counter() func() int {
    count := 0

    return func() int {
        count++
        return count
    }
}

func main() {
    next := counter()

    fmt.Println(next()) // 1
    fmt.Println(next()) // 2
    fmt.Println(next()) // 3
}
```

The returned function retains access to `count` after `counter()` has returned.

### 13.11 Recursion

A recursive function calls itself.

```go
func factorial(n int) int {
    if n <= 1 {
        return 1
    }

    return n * factorial(n-1)
}

func main() {
    fmt.Println(factorial(5)) // 120
}
```

Always define a base case to stop recursion.

**Short note (Hinglish):** Go functions multiple values return kar sakte hain. `...` variadic arguments ke liye hota hai, aur closure outer function ke variables ko retain kar sakta hai.

## 14. Arrays in Go

An array is a collection of elements of the same type with a fixed length.

### 14.1 Declaration

```go
var numbers [5]int
fmt.Println(numbers) // [0 0 0 0 0]
```

### 14.2 Initialization

```go
numbers := [5]int{10, 20, 30, 40, 50}
fmt.Println(numbers)
```

### 14.3 Let Go determine the length

```go
numbers := [...]int{10, 20, 30}
fmt.Println(len(numbers)) // 3
```

### 14.4 Access and update

```go
numbers := [4]int{10, 20, 30, 40}

fmt.Println(numbers[0])
numbers[1] = 100
fmt.Println(numbers)
```

### 14.5 Iteration

```go
numbers := [4]int{10, 20, 30, 40}

for index, value := range numbers {
    fmt.Println(index, value)
}
```

### 14.6 Arrays are values

Assigning an array copies its elements.

```go
a := [3]int{10, 20, 30}
b := a

b[0] = 100

fmt.Println(a) // [10 20 30]
fmt.Println(b) // [100 20 30]
```

**Short note (Hinglish):** Array ka size fixed hota hai. Ek array doosre variable ko assign karne par complete array copy hota hai.

## 15. Slices in Go

A slice is a flexible view over an underlying array. Slices are used more frequently than arrays in everyday Go programming.

### 15.1 Declaring a slice

```go
var numbers []int

fmt.Println(numbers == nil) // true
fmt.Println(len(numbers))   // 0
```

### 15.2 Initializing a slice

```go
numbers := []int{10, 20, 30, 40, 50}
fmt.Println(numbers)
```

Array: `[3]int{10, 20, 30}`  
Slice: `[]int{10, 20, 30}`

### 15.3 Access and update

```go
numbers := []int{10, 20, 30}
fmt.Println(numbers[0])

numbers[0] = 100
fmt.Println(numbers)
```

### 15.4 `append`

```go
numbers := []int{10, 20, 30}

numbers = append(numbers, 40)
numbers = append(numbers, 50)

fmt.Println(numbers)
```

Append multiple values:

```go
numbers = append(numbers, 60, 70, 80)
```

Append another slice:

```go
a := []int{1, 2, 3}
b := []int{4, 5, 6}

a = append(a, b...)
fmt.Println(a)
```

### 15.5 Length and capacity

- `len()`: number of elements in the slice.
- `cap()`: capacity from the slice's starting position to the end of its underlying array.

```go
numbers := make([]int, 3, 5)

fmt.Println(len(numbers)) // 3
fmt.Println(cap(numbers)) // 5
```

### 15.6 Creating slices with `make`

Syntax:

```go
make([]dataType, length, capacity)
```

Example:

```go
numbers := make([]int, 3, 5)

numbers[0] = 10
numbers[1] = 20
numbers[2] = 30
```

If capacity is omitted, it defaults to the length.

### 15.7 Slicing an existing slice

```go
numbers := []int{10, 20, 30, 40, 50}

fmt.Println(numbers[1:4]) // [20 30 40]
fmt.Println(numbers[:3]) // [10 20 30]
fmt.Println(numbers[2:]) // [30 40 50]
fmt.Println(numbers[:])  // entire slice
```

The start index is included; the end index is excluded.

### 15.8 Shared underlying array

```go
a := []int{10, 20, 30, 40}
b := a[1:3]

b[0] = 100

fmt.Println(a) // [10 100 30 40]
fmt.Println(b) // [100 30]
```

`b` is a view over the same underlying array, so the change is visible through `a`.

### 15.9 Copying slices

```go
a := []int{10, 20, 30}
b := make([]int, len(a))

copy(b, a)

b[0] = 100

fmt.Println(a) // [10 20 30]
fmt.Println(b) // [100 20 30]
```

### 15.10 Removing an element

```go
numbers := []int{10, 20, 30, 40, 50}
index := 2

numbers = append(numbers[:index], numbers[index+1:]...)

fmt.Println(numbers) // [10 20 40 50]
```

**Short note (Hinglish):** Slice Go ka important data structure hai. Isme length aur capacity hoti hai. Slice copy karne par underlying array automatically copy nahi hota, isliye shared-memory behavior samajhna zaroori hai.

## 16. Maps in Go

A map is a collection of key-value pairs. It is similar to a Python dictionary or Java HashMap.

### 16.1 Creating a map

```go
package main

import "fmt"

func main() {
    ages := map[string]int{
        "Ayush": 23,
        "Rahul": 24,
        "Aman":  22,
    }

    fmt.Println(ages)
}
```

### 16.2 Accessing values

```go
fmt.Println(ages["Ayush"])
```

### 16.3 Adding and updating elements

```go
ages["Aman"] = 22
ages["Ayush"] = 24
```

### 16.4 Deleting elements

```go
delete(ages, "Rahul")
```

### 16.5 Checking whether a key exists

This is called the comma-ok idiom.

```go
age, exists := ages["Ayush"]

if exists {
    fmt.Println("Age:", age)
} else {
    fmt.Println("User not found")
}
```

A missing key returns the zero value of the map's value type. The boolean distinguishes a missing key from a key holding that zero value.

### 16.6 Iterating over maps

```go
for name, age := range ages {
    fmt.Println(name, age)
}
```

Map iteration order is unspecified; do not rely on it being sorted.

### 16.7 Creating an empty map

```go
scores := make(map[string]int)

scores["Math"] = 90
scores["Science"] = 85
```

### 16.8 Map assignment

Maps are reference-like data structures. Assigning a map to another variable does not copy all its entries.

```go
a := map[string]int{"Math": 90}
b := a

b["Math"] = 100

fmt.Println(a["Math"]) // 100
```

**Short note (Hinglish):** Map key-value data store karta hai. Lookup, frequency counting aur caching mein maps useful hain. Missing key check karne ke liye comma-ok pattern use karo.

## 17. Pointers in Go

A pointer stores the memory address of another variable.

### 17.1 Getting a memory address

```go
package main

import "fmt"

func main() {
    number := 10

    fmt.Println(number)
    fmt.Println(&number)
}
```

The printed address varies between executions.

### 17.2 Creating a pointer

```go
number := 10
var ptr *int = &number

fmt.Println(ptr)
```

`*int` means pointer to an integer.

### 17.3 Dereferencing

```go
number := 10
ptr := &number

fmt.Println(*ptr) // 10
```

`*ptr` accesses the value stored at the address.

### 17.4 Modifying through a pointer

```go
number := 10
ptr := &number

*ptr = 100

fmt.Println(number) // 100
```

### 17.5 Pointer as a function parameter

Passing a normal integer passes a copy:

```go
func changeValue(x int) {
    x = 100
}

func main() {
    number := 10
    changeValue(number)

    fmt.Println(number) // 10
}
```

Passing a pointer allows the function to modify the original variable:

```go
func changeValue(x *int) {
    *x = 100
}

func main() {
    number := 10
    changeValue(&number)

    fmt.Println(number) // 100
}
```

### 17.6 Nil pointers

```go
var ptr *int

fmt.Println(ptr) // <nil>

if ptr != nil {
    fmt.Println(*ptr)
}
```

Check a pointer before dereferencing it if it might be nil.

### Pointer operators

| Expression | Meaning |
|---|---|
| `&x` | Get the address of `x` |
| `*p` | Access the value at pointer `p` |
| `*int` | Pointer to an integer |

**Short note (Hinglish):** Pointer variable ka memory address store karta hai. Function ke andar original variable modify karna ho toh pointer pass kar sakte ho. Go ka garbage collector memory manage karta hai.

## 18. Structs in Go

A struct is a user-defined type that groups related fields.

```go
package main

import "fmt"

type User struct {
    Name  string
    Age   int
    Email string
}

func main() {
    user := User{
        Name:  "Ayush",
        Age:   23,
        Email: "ayush@example.com",
    }

    fmt.Println(user)
}
```

### 18.1 Accessing fields

```go
fmt.Println(user.Name)
fmt.Println(user.Age)
```

### 18.2 Updating fields

```go
user.Age = 24
```

### 18.3 Positional initialization

```go
user := User{
    "Ayush",
    23,
    "ayush@example.com",
}
```

Named fields are generally more readable and safer when a struct has multiple fields.

### 18.4 Zero values

```go
type User struct {
    Name string
    Age  int
}

var user User

fmt.Println(user.Name) // ""
fmt.Println(user.Age)  // 0
```

### 18.5 Nested structs

```go
type Address struct {
    City    string
    Country string
}

type User struct {
    Name    string
    Age     int
    Address Address
}

func main() {
    user := User{
        Name: "Ayush",
        Age:  23,
        Address: Address{
            City:    "Pune",
            Country: "India",
        },
    }

    fmt.Println(user.Address.City)
}
```

### 18.6 Struct pointers

```go
type User struct {
    Name string
    Age  int
}

func main() {
    user := &User{
        Name: "Ayush",
        Age:  23,
    }

    user.Age = 24
    fmt.Println(user.Age)
}
```

Go automatically allows field access through a pointer to a struct.

**Short note (Hinglish):** Struct related data ko ek custom type mein organize karta hai. Backend applications mein User, Product, Order aur Employee jaise models banane ke liye structs useful hain.

## 19. Methods in Go

A method is a function associated with a particular type. Go does not have classes in the traditional object-oriented sense; it uses structs, methods, and interfaces.

### 19.1 Creating a method

```go
package main

import "fmt"

type Rectangle struct {
    Width  float64
    Height float64
}

func (r Rectangle) Area() float64 {
    return r.Width * r.Height
}

func main() {
    rectangle := Rectangle{
        Width:  10,
        Height: 5,
    }

    fmt.Println(rectangle.Area()) // 50
}
```

In `func (r Rectangle) Area() float64`:

- `r` is the receiver variable.
- `Rectangle` is the receiver type.
- `Area` is the method name.
- `float64` is the return type.

### 19.2 Value receiver

```go
func (r Rectangle) Scale(factor float64) {
    r.Width *= factor
    r.Height *= factor
}
```

A value receiver receives a copy. Changes do not modify the original struct.

### 19.3 Pointer receiver

```go
func (r *Rectangle) Scale(factor float64) {
    r.Width *= factor
    r.Height *= factor
}
```

Now the original struct can be modified.

```go
func main() {
    r := Rectangle{Width: 10, Height: 5}
    r.Scale(2)

    fmt.Println(r) // {20 10}
}
```

Go automatically takes the address of an addressable variable when calling a pointer-receiver method.

### Value receiver vs pointer receiver

| Value receiver | Pointer receiver |
|---|---|
| Receives a copy | Receives a pointer |
| Does not modify original value | Can modify original value |
| Useful for small immutable values | Useful for mutation or avoiding large copies |

**Short note (Hinglish):** Struct data define karta hai, method us data ka behavior define karta hai. Original struct modify karna ho toh pointer receiver use karo.

## 20. Packages in Go

A package is a collection of Go source files that belong together. Packages organize code into reusable components.

Example structure:

```text
myapp/
├── go.mod
├── main.go
├── calculator/
│   └── calculator.go
└── user/
    └── user.go
```

### 20.1 Creating a package

`calculator/calculator.go`:

```go
package calculator

func Add(a, b int) int {
    return a + b
}

func Subtract(a, b int) int {
    return a - b
}
```

Names beginning with uppercase letters are exported. Names beginning with lowercase letters are unexported.

### 20.2 Importing your package

Assume `go.mod` contains:

```go
module example.com/myapp

go 1.25.0
```

In `main.go`:

```go
package main

import (
    "fmt"

    "example.com/myapp/calculator"
)

func main() {
    result := calculator.Add(10, 20)
    fmt.Println(result)
}
```

Output:

```text
30
```

### 20.3 Package-level variables

```go
package calculator

var Version = "1.0"
var internalValue = 100
```

`Version` can be accessed by other packages; `internalValue` cannot.

**Short note (Hinglish):** Package code ko logically divide karta hai. Go mein uppercase names export hote hain, aur lowercase names package ke andar unexported rehte hain.

## 21. Modules in Go

A module is a collection of Go packages managed together. It defines the module path, Go version, and dependencies.

### 21.1 Creating a module

```bash
mkdir myapp
cd myapp
go mod init example.com/myapp
```

This creates `go.mod`.

### 21.2 Understanding go.mod

```go
module example.com/myapp

go 1.25.0

require github.com/google/uuid v1.6.0
```

- `module`: identifies the module.
- `go`: specifies the Go version requirement.
- `require`: declares a dependency.

### 21.3 Installing a dependency

```bash
go get github.com/google/uuid
```

Use it:

```go
package main

import (
    "fmt"

    "github.com/google/uuid"
)

func main() {
    id := uuid.New()
    fmt.Println(id)
}
```

### 21.4 Module commands

| Command | Purpose |
|---|---|
| `go mod init` | Initialize a module |
| `go get` | Add or update a dependency |
| `go mod tidy` | Add missing and remove unused dependencies |
| `go mod download` | Download dependencies |
| `go list -m all` | List module dependencies |
| `go mod graph` | Display dependency graph |

**Short note (Hinglish):** Module poore Go project ka dependency management handle karta hai. `go.mod` aur `go.sum` important files hain.

## 22. Error Handling in Go

Go commonly returns errors as values instead of relying on exceptions for ordinary error handling.

A function may return a value and an error:

```go
(value, error)
```

### 22.1 The error interface

Conceptually, the built-in `error` interface is:

```go
type error interface {
    Error() string
}
```

An error is a value that implements the `Error()` method.

### 22.2 Returning an error

```go
package main

import (
    "errors"
    "fmt"
)

func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }

    return a / b, nil
}

func main() {
    result, err := divide(10, 0)

    if err != nil {
        fmt.Println("Error:", err)
        return
    }

    fmt.Println(result)
}
```

`nil` indicates that no error occurred.

### 22.3 Creating errors

```go
err := errors.New("something went wrong")
```

Or:

```go
err := fmt.Errorf("user with ID %d not found", 101)
```

### 22.4 Wrapping errors

```go
func getUser() error {
    err := errors.New("database connection failed")
    return fmt.Errorf("get user: %w", err)
}
```

`%w` wraps the original error.

### 22.5 Checking with `errors.Is`

```go
var ErrNotFound = errors.New("not found")

func findUser() error {
    return fmt.Errorf("user lookup: %w", ErrNotFound)
}

func main() {
    err := findUser()

    if errors.Is(err, ErrNotFound) {
        fmt.Println("User does not exist")
    }
}
```

### 22.6 Checking types with `errors.As`

```go
type ValidationError struct {
    Message string
}

func (e ValidationError) Error() string {
    return e.Message
}

func main() {
    var err error = ValidationError{
        Message: "Invalid email",
    }

    var validationErr ValidationError

    if errors.As(err, &validationErr) {
        fmt.Println(validationErr.Message)
    }
}
```

### 22.7 Best practices

- Don't ignore errors without a reason.
- Return errors when the caller needs to handle them.
- Add meaningful context to errors.
- Use `errors.Is` and `errors.As` to inspect wrapped errors.
- Don't use `panic` for ordinary application errors.

**Short note (Hinglish):** Go mein error ek normal return value hota hai. `if err != nil` pattern almost har backend application mein dikhega.

## 23. Defer in Go

`defer` schedules a function call to execute when the surrounding function returns. It is commonly used for cleanup.

Typical uses:

- Closing files
- Closing response bodies
- Releasing resources
- Unlocking mutexes

### 23.1 Basic defer

```go
package main

import "fmt"

func main() {
    defer fmt.Println("Third")

    fmt.Println("First")
    fmt.Println("Second")
}
```

Output:

```text
First
Second
Third
```

### 23.2 Multiple defer statements

Deferred calls execute in Last In, First Out (LIFO) order.

```go
func main() {
    defer fmt.Println("First")
    defer fmt.Println("Second")
    defer fmt.Println("Third")

    fmt.Println("Main function")
}
```

Output:

```text
Main function
Third
Second
First
```

### 23.3 Defer with files

```go
package main

import (
    "fmt"
    "os"
)

func main() {
    file, err := os.Open("data.txt")
    if err != nil {
        fmt.Println(err)
        return
    }

    defer file.Close()

    fmt.Println("File opened successfully")
}
```

### 23.4 Defer and argument evaluation

Arguments to a deferred function are evaluated when the `defer` statement executes.

```go
func main() {
    x := 10

    defer fmt.Println(x)

    x = 20
    fmt.Println(x)
}
```

Output:

```text
20
10
```

### 23.5 Defer with an anonymous function

```go
func main() {
    x := 10

    defer func() {
        fmt.Println(x)
    }()

    x = 20
}
```

Output:

```text
20
```

The closure reads `x` when it executes.

**Short note (Hinglish):** `defer` cleanup ke liye useful hai. Ye function ke return par execute hota hai, aur multiple deferred calls reverse order mein execute hote hain.

## 24. File Handling in Go

Go provides the `os`, `io`, and `bufio` packages for file operations.

### 24.1 Creating and writing a file

```go
package main

import (
    "fmt"
    "os"
)

func main() {
    data := []byte("Hello, Go!")

    err := os.WriteFile("data.txt", data, 0644)
    if err != nil {
        fmt.Println(err)
        return
    }

    fmt.Println("File written successfully")
}
```

`0644` specifies file permissions on supported operating systems.

### 24.2 Reading a file

```go
package main

import (
    "fmt"
    "os"
)

func main() {
    data, err := os.ReadFile("data.txt")
    if err != nil {
        fmt.Println(err)
        return
    }

    fmt.Println(string(data))
}
```

`os.ReadFile()` returns a byte slice. `string(data)` converts it to a string.

### 24.3 Appending to a file

```go
file, err := os.OpenFile(
    "data.txt",
    os.O_APPEND|os.O_CREATE|os.O_WRONLY,
    0644,
)

if err != nil {
    fmt.Println(err)
    return
}

defer file.Close()

_, err = file.WriteString("\nLearning Go")
if err != nil {
    fmt.Println(err)
}
```

### 24.4 Checking whether a file exists

```go
_, err := os.Stat("data.txt")

if err == nil {
    fmt.Println("File exists")
} else if errors.Is(err, os.ErrNotExist) {
    fmt.Println("File does not exist")
} else {
    fmt.Println("Unable to check file:", err)
}
```

**Short note (Hinglish):** `os` package file create, read aur write karne ke liye use hota hai. `defer file.Close()` resource cleanup ke liye important hai.

## 25. Variable Scope in Go

Scope defines where a variable can be accessed.

### 25.1 Local scope

```go
func main() {
    name := "Ayush"
    fmt.Println(name)
}
```

`name` is accessible only within its scope.

### 25.2 Block scope

```go
func main() {
    if true {
        message := "Hello"
        fmt.Println(message)
    }

    // fmt.Println(message) // Compilation error
}
```

### 25.3 Package-level scope

```go
package main

import "fmt"

var appName = "Go Learning"

func main() {
    fmt.Println(appName)
}
```

### 25.4 Variable shadowing

```go
func main() {
    name := "Ayush"

    if true {
        name := "Rahul"
        fmt.Println(name)
    }

    fmt.Println(name)
}
```

Output:

```text
Rahul
Ayush
```

The inner `name` is a different variable that shadows the outer variable inside the block.

**Short note (Hinglish):** Scope decide karta hai variable kahan accessible hoga. Shadowing mein inner variable same naam ke outer variable ko temporarily hide karta hai.

## 26. Zero Values in Go

Every declared variable receives a default value if it is not explicitly initialized. These are called zero values.

| Data type | Zero value |
|---|---|
| Integer | `0` |
| Floating point | `0` |
| Boolean | `false` |
| String | `""` |
| Pointer | `nil` |
| Slice | `nil` |
| Map | `nil` |
| Channel | `nil` |
| Interface | `nil` |
| Function | `nil` |

Example:

```go
package main

import "fmt"

func main() {
    var age int
    var name string
    var active bool

    fmt.Println(age)
    fmt.Println(name)
    fmt.Println(active)
}
```

Important distinction:

```go
var numbers []int       // nil slice
empty := []int{}        // non-nil empty slice
```

Both have length zero, but they are not identical.

**Short note (Hinglish):** Go mein uninitialized variables garbage values nahi rakhte. Har type ki ek predefined zero value hoti hai.

## 27. Basic Go Project – Student Management System

Combine the concepts learned so far:

- Structs
- Slices
- Functions
- Loops
- Conditional statements
- Pointers
- Error handling

```go
package main

import (
    "errors"
    "fmt"
)

type Student struct {
    ID    int
    Name  string
    Marks float64
}

var students []Student

func addStudent(id int, name string, marks float64) {
    student := Student{
        ID:    id,
        Name:  name,
        Marks: marks,
    }

    students = append(students, student)
}

func getStudent(id int) (*Student, error) {
    for i := range students {
        if students[i].ID == id {
            return &students[i], nil
        }
    }

    return nil, errors.New("student not found")
}

func displayStudents() {
    for _, student := range students {
        fmt.Printf(
            "ID: %d | Name: %s | Marks: %.2f\n",
            student.ID,
            student.Name,
            student.Marks,
        )
    }
}

func updateMarks(id int, marks float64) error {
    student, err := getStudent(id)
    if err != nil {
        return err
    }

    student.Marks = marks
    return nil
}

func main() {
    addStudent(1, "Ayush", 85.5)
    addStudent(2, "Rahul", 90.0)
    addStudent(3, "Aman", 78.5)

    fmt.Println("All Students:")
    displayStudents()

    fmt.Println("\nUpdating student marks:")

    if err := updateMarks(1, 95); err != nil {
        fmt.Println(err)
        return
    }

    displayStudents()

    student, err := getStudent(2)
    if err != nil {
        fmt.Println(err)
        return
    }

    fmt.Println("\nFound Student:", student.Name)
}
```

### Concepts used

| Concept | Implementation |
|---|---|
| Struct | `Student` |
| Slice | `students` |
| Function | `addStudent()` |
| Pointer | `getStudent()` |
| Error handling | `getStudent()` and `updateMarks()` |
| Loop | `displayStudents()` |
| Conditional | `if err != nil` |

`getStudent()` returns a pointer to an element in the slice. Therefore, `updateMarks()` modifies the original student.

## 28. Basic Phase – Practice Exercises

Try solving these without looking up solutions immediately.

1. **Variables and types:** Declare variables for name, age, salary, and employment status. Print their values and types.
2. **Conditions:** Write a program to check whether a number is positive, negative, or zero.
3. **Loops:** Print all even numbers between 1 and 100.
4. **Functions:** Create a function that returns the largest of three integers.
5. **Arrays:** Find the maximum and minimum element in an integer array.
6. **Slices:** Remove a given element from a slice by index.
7. **Maps:** Count the frequency of each character in a string using a map.
8. **Pointers:** Write a function that swaps two integer values using pointers.
9. **Structs:** Create an `Employee` struct with name, ID, and salary fields.
10. **Error handling:** Write a division function that returns an error when the denominator is zero.
11. **Combined project:** Build a simple bank account system supporting deposit, withdrawal, and balance checking.

## 29. Basic Phase – Important Concepts to Remember

| Concept | What you should know |
|---|---|
| Variables | `var`, `:=`, reassignment |
| Data types | `int`, `float64`, `bool`, `string`, `rune` |
| Constants | `const`, `iota` |
| Operators | Arithmetic, logical, comparison, bitwise |
| Conditions | `if`, `else`, `switch` |
| Loops | `for`, `range`, `break`, `continue` |
| Functions | Parameters, return values, variadic functions |
| Arrays | Fixed-size collections |
| Slices | Dynamic collections, `append`, `copy`, `len`, `cap` |
| Maps | Key-value storage |
| Pointers | Addresses and dereferencing |
| Structs | Custom data types |
| Methods | Value and pointer receivers |
| Packages | Code organization and exports |
| Modules | Dependency management |
| Errors | Explicit error handling |
| Defer | Cleanup and execution order |
| File handling | Read, write, and close |
| Scope | Local, block, and package scope |

## References

- [Official Go Documentation](https://go.dev/doc/)
- [A Tour of Go](https://go.dev/tour/)
- [Go Downloads](https://go.dev/dl/)

---

**Learning recommendation:** Don't rush through these topics. In particular, understand slices, pointers, structs, methods, functions, and error handling. These concepts form the foundation for writing real Go backend applications.
