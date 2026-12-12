# rust-parser

## C++ vs Rust using the example of a simple parser for arithmetic expressions

The Rust parser is based on the C++ parser project from the software project
in the 2nd semester and serves to show the differences between the object-oriented
implementation in C++ and the data-oriented design in Rust.
A main focus is placed on Rust's particular ownership rules.

As an introduction to the Rust programming language I mainly used the following
[literature source](https://doc.rust-lang.org/book/)
to familiarize myself with the fundamental particularities and differences.
All further sources and references are listed by topic under [Sources](#quellen).

### The source files:
+ **ast.rs:** uses the pretty-printing function to represent the parsed expression in simplified form
+ **tokenizer.rs:** splits the input string into logically coherent units, the tokens
+ **parser.rs:** takes the tokens from the tokenizer as input and generates the AST syntax tree according to the defined grammar
+ **main.rs:** general test class
---------
### Contents
1. [Fundamentals](#grundlagen)
    1. [Header and source files](#header-und-source-files)
    2. [Modules](#modules)
    3. [Crates](#crates)
    4. [Namespace](#namensraum)
    5. [Package manager](#package-manager)

2. [Implementation](#implementierung)
    1. [Rust structs](#rust-structs)
        1. [self parameter](#self)
        2. [Associated functions](#assoziierte-funktionen)

    2. [Inheritance](#vererbung)
        1. [Traits](#traits)
        2. [Branch-based inheritance](#branch-based-inheritance)

    3. [Pattern matching](#pattern-matching)

    4. [Constructors](#konstruktoren)

    5. [Rust ownership](#rust-ownership)
        1. [Stack and heap](#stack-und-heap)
        2. [Ownership rules](#ownership-rules)
        3. [Binding](#binding)
        4. [Shallow and deep copy in C++](#shallow-and-deep-copy-in-c)
        5. [Move in Rust](#move-in-rust)
        6. [Borrow](#borrow)
        7. [Passing by ...](#passing-by-)
        8. [Mutability](#mutability)
            1. [Mutable reference ](#mutable-reference)
            2. [The 4 variants](#die-4-varianten)
        9. [Ownership in rust-parser](#ownership-in-rust_parser)
            1. [parser.rs](#parserrs)
            2. [Tokenizer instance inside the Parser instance](#tokenizer-instanz-innerhalb-parser-instanz)
            3. [tokenizer.rs](#tokenizerrs)
            4. [ref in pattern matching](#ref-im-pattern-matching)

    6. [Option vs Optional](#option-vs-optional)
       1. [Optional in C++](#optional-in-c)
       2. [Option in Rust](#option-in-rust)
       3. [Methods](#methoden)
       
    7.[String indexing](#string-indexing)
    

4. [Sources](#quellen)
____
<a id="grundlagen"></a>
# Fundamentals
First I will cover the basic structures of Rust files, and beyond that the
package management system Cargo, and compare these with the functionalities C++ provides.

<a id="header-und-source-files"></a>
## Header and source files
The first difference between C++ and Rust lies in how files are structured.
In C++, as well as in C, the header files (.h and .hpp) declare and define classes,
and set the signatures for functions as well as macros:
```c++
typedef std::shared_ptr<Exp> EXP;

EXP newInt(int i);
EXP newPlus(EXP l, EXP r);
EXP newMult(EXP l, EXP r);
```

The source files (.c and .cpp) can pull in the declarations they need from the header
files via #include.

In C++, classes can make their functions and fields visible to other classes that inherit
from them, or hide them, using the keywords public, protected and private.

* ```public``` can be used internally and by anyone outside the class
* ```protected``` can be used class-internally and by subclasses
* ```private``` can only be used within the class

There is also the option to allow another class as a "friend" to access all
private and protected members of the class.


In contrast, in Rust both structs (compare: C++ classes), functions
and their implementation can be contained in a single .rs file.

The access modifiers in Rust are also a bit simpler.
If a struct should be visible outside the module, you use the keyword ```pub```.
If not, by default they are only visible within the module and to submodules.

```Rust
pub struct Tokenizer{
    pos: usize,
    s: String,
    pub token: Token
}
```
Here, as an example, the equivalent of the Tokenizer class in C++.
The fields ```pos``` and ```s``` are private. The field ```token``` however is not, because the file parser.rs in its parse_ functions
has to access the ```token```:
```rust
fn parse_e2(&mut self, left: Box<Exp>) -> Option<Box<Exp>>{
    return match self.t.token  //token must be public
    //...
```

<a id="modules"></a>
## Modules
Modules are a collection of functions, structs, traits and implementations.
The module system helps to structure the code into groups,
as well as to organize scopes and privacy.
Other .rs files can include these modules via ```use``` in their file to use their functionality.

```Rust
mod ast;
mod tokenizer;
mod parser;
```
For the further structuring of the project it is worth mentioning
that several modules of a project can form a crate.

<a id="crates"></a>
## Crates
Rust crates are comparable to the libraries or packages
one knows from C++.
Depending on the project they can be a shared library or an executable
program, compiled by the Rust compiler
**rustc.** Every crate implicitly has a root module
in which the
compiler starts executing the code.
The root module can in turn be divided into sub-modules,
by which the project can be structured and organized.
In our rust_parser the **root** is the main.rs file with the
modules ast, parser and tokenizer.
For illustration Rust offers a helpful feature that creates
documentation for the project.
```
cargo doc --open
```
<p float="left">
    <img src="images/cargo_doc_crate_index.jpg" width=50% alt="cargo doc crate index">
    <img src="images/cargo_doc_tokenizer.png" width=50% alt="cargo doc Tokenizer struct">
</p>

Here all components of the project, including all structs, enums,
functions and their implementation, can be seen.

In addition, cargo also offers the possibility to publish your
implementations with the command:
```
cargo publish
```

For this, however, an account at [crates.io](https://crates.io/)
is needed (as well as a GitHub account),
with which an own crate can then be published using a unique API token.

If you want to use an external crate, or only certain modules or functions of it,
you can likewise include these with the keyword ```use```:
```rust
use std::any::type_name; //Returns the name of a type as a string slice
```

Here ```std``` is the crate, any the module and
[type_name](https://doc.rust-lang.org/std/any/fn.type_name.html) the function.

<img src="images/use_external_crate.jpg" width=50% alt="using an external crate">

<a id="namensraum"></a>
## Namespace
C++ namespaces are used to group functions, variables and classes
so that the compiler can distinguish them from other signatures of the same name.
In Rust this is handled by the modules,
where every .rs file is implicitly a module with the same name as the file.

The file parser.rs needs many of the functionalities of tokenizer.rs:
to define the Parser struct,
access to the helper() function to assign a new tokenizer,
and to the Token enum to be able to perform pattern matching.
The Tokenizer (with its implementation) and the Token enum can be
included as follows:
```
use crate::tokenizer::{Tokenizer, Token};
```
However, the whole module tokenizer.rs consists solely of the Tokenizer and the Token enum.
That is why it is sensible and shorter to simply add the whole module, which is possible with the star operator:
```
use crate::tokenizer::*;
```

From ast.rs, parser.rs only needs the enum Exp, in order to create the
respective arithmetic expressions.
```
use crate::ast::Exp;
```

Explicit modules are also possible, but are not used in this project.
You mostly need them when it does not make sense for the entire functionality of a module
to be packed into its own .rs file.


**Crates**, "Kisten" in German, are, as mentioned, libraries or packages and can be distributed as "freight"
with the help of Rust's package manager **Cargo**.


<a id="package-manager"></a>
## Package manager
[Cargo](https://doc.rust-lang.org/cargo/) is the official package management system
for Rust, and even though there are many good package managers for C++ such as
[Conan](https://conan.io/) and
[Vcpkg](https://vcpkg.io/en/index.html), Cargo handles most things for the user,
whereas in C++ most configurations have to be done yourself in the CMakeFile.
```cargo install``` downloads the libraries,
```cargo new rust_parser``` creates the project and
```cargo build``` builds the project.

--------
<a id="implementierung"></a>
# Implementation
In this section I will first cover the Rust structs and their implementation in general,
which are used in every .rs file, and afterwards the source files individually.

<a id="rust-structs"></a>
## Rust structs
In C++ there are both classes and structs with fields and functions.
The difference between them is not very large. The inheritance principle applies to both.
By default fields are public in structs and private in classes, but both can have fields and functions with
various access restrictions.

Rust only has structures (structs). These consist of a definition
that sets the fields along with their access rights, and for which functions can then be
implemented with the keyword
```impl ```.

<a id="self"></a>
### self
When implementing structs via ```impl```, ```self``` is the first parameter used in functions.
The keyword ```self``` resembles, in its use, the keyword ```this``` in C++.
Through the dot operator we can use [self](https://doc.rust-lang.org/std/keyword.self.html) to access the fields of the struct.

<a id="assoziierte-funktionen"></a>
### Associated functions
All functions contained within the ```impl``` block are associated,
since they are assigned to the type named after the ```impl``` block.

In C++ a base class was defined for the expressions Exp, from which
IntExp, PlusExp and MultExp then inherit and extend by their fields val, or e1 and e2 respectively.

These user-defined data types could each be grouped as a struct in Rust:

```rust
pub struct Int {
    pub val: i32
}

pub struct Plus<T:Exp> {
    pub e1: T,
    pub e2: T
}

pub struct Mult<T:Exp> {
    pub e1: T,
    pub e2: T
}
```
<a id="vererbung"></a>
## "Inheritance"
To simulate the inheritance of the Tokenizer class in C++ from the class Tokenize, and in turn the inheritance
of the Parser class from the Tokenizer class, there are various options.
"Simulate" and the quotation marks because in Rust there is no inheritance as one knows it from C++ or Java.
It is not possible to extend the fields of a struct.

<a id="traits"></a>
### Traits
The next thing that can simulate inheritance as in the object-oriented languages are
the so-called traits, which however resemble more the interfaces found in Java.

With traits, functions for certain behaviour can be defined.
In the rust-parser one could group the functions for evaluating ```eval()``` and
pretty-printing ```pretty()``` in a trait Exp.

The structs Int, Plus and Mult can take on this behaviour or "inherit" it
and adapt it through ```impl ... for```.

```rust
pub trait Exp {
    fn eval(&self) -> i32;
}

pub struct Int {
    pub val: i32
}

pub struct Plus<T:Exp> {
    pub e1: T,
    pub e2: T

}

impl Exp for Int {
    fn eval(&self) -> i32 {
        return self.val
    }
}

impl<T:Exp> Exp for Plus<T> {
    fn eval(&self) -> i32 {
      return self.e1.eval() + self.e2.eval()
    }

    //...
    
}
```
Rust is a statically typed language
in which the type of every variable must be known at compile time.

Normally all values are allocated on the stack. To nonetheless realize returns
that are unknown at runtime, there is the "boxed"
model. ```Box<T>``` is a kind of smart pointer that allocates heap memory for the
generic type ```T```.
For the parse_ functions, the return type would thus be the Exp trait: ```Option<Box<dyn Exp>>```
The keyword ```dyn``` stands for **dynamic** and is not strictly necessary.
However, the
[RFC-2113 standard](https://github.com/rust-lang/rfcs/blob/master/text/2113-dyn-trait-syntax.md)
gives the following reason for its necessity:

> "impl Trait is going to require a significant shift in idioms
and teaching materials all on its own, and “dyn Trait vs impl Trait”
is much nicer for teaching and ergonomics than “bare trait vs impl Trait”"

The memory is automatically freed again by the destructor
when the scope in which the box was defined is left.

<a id="branch-based-inheritance"></a>
### Branch-based "inheritance"
The use of ```enum``` is another,
simpler variant for simulating inheritance in Rust.
In Rust, as in C++, there are enumerations. If an enum is now
set as the return type, it is still unknown which of the enum variants will in the end
be returned, but it is
clear that one of them will be returned (branch-based).
Since as much memory is allocated as the
largest enum variant needs, the return type no longer has to be wrapped in ```Box```.

#### Recap: Boxed
A box is a smart
pointer to a heap-allocated value of type T.
All values in Rust are stored on the stack by default.
Through Box<T>, values can be allocated nested on the heap.
When a box leaves the scope, its destructor is called, the inner
object is destroyed and the memory on the heap is freed.

```rust
pub enum Exp {
    Int {
        val: i32,
        b: bool
    },
    Plus {
        e1: Box<Exp>,
        e2: Box<Exp>,
        b: bool
    },
    Mult{
        e1: Box<Exp>,
        e2: Box<Exp>,
        b: bool
    },
}
```
The instantiation of the expressions takes place in the following places:
```rust
fn parse_e2(&mut self, left: Box<Exp>) -> Option<Exp> {
    //...
    Parser::parse_e2(self, Exp::Plus{ e1: Box::from(left), e2: Box::from(right.unwrap()), b: false })
    //... create Plus instance
}
fn parse_t2(&mut self, left: Box<Exp>) -> Option<Exp> {
    //...
    Parser::parse_t2(self, Exp::Mult { e1: Box::from(left), e2: Box::from(right.unwrap()), b: false })
    //... create Mult instance
}
fn parse_f(& mut self) -> Option<Exp> {
    return match &self.t.token {
        Token::ZERO => {
            //... create Int instance
            Some(Exp::Int{val: 0, b: false })
        }
        //... same for Token::ONE and Token::TWO
    }
}
```
When instantiating Plus and Mult, ```Box``` is however necessary, because
if you were to construct the structs as follows:
```rust
pub enum Exp {
    Int {
        val: i32,
        b: bool
    },
    Plus {
        e1: Exp,
        e2: Exp,
        b: bool
    },
    Mult{
        e1: Exp,
        e2: Exp,
        b: bool
    },
}
```
that would work in theory if you had unlimited memory.
But the compiler rightly warns us:

<img src="images/error_recursive_type.jpg" width=50% alt="recursive type has infinite size error">

To determine how much memory is needed for an Exp expression, Rust goes through
every possibility and follows the variant that needs the most memory.
For Int this is no problem, because we define that we only need as much space for
the largest possible 32-bit integer.
For Plus and Mult it looks different.
Because with this definition you would need memory for every possible combination.
Since you can have endless expressions within expressions,
Exp would, due to the recursion, need an infinite size.

Fortunately a helpful hint is given to us:

<img src="images/error_recursive_help.jpg" width=50% alt="compiler help: insert indirection">

It is suggested to use an "indirection". That means we store
the value not directly, but store a pointer. Since the size of a pointer
is independent of the size of the data it points to,
Box solves the problem of infinite, recursive memory.

The implementation of the eval() and pretty() functions changes slightly.
Since the return can now be one of the three enum variants Int, Plus or Mult,
a pattern matching is performed to find out which of the eval() and pretty() functions
is needed:

```rust
impl Exp {
    pub fn eval(self: &Exp) -> i32 {
        return match self {
            Exp::Int { val } => *val,
            
            Exp::Plus { e1, e2 } => {
                e1.eval() + e2.eval()
            },
            
            Exp::Mult { e1, e2 } => {
                e1.eval() * e2.eval()
            }
        }
    }
    //...pretty
}
```
<a id="pattern-matching"></a>
### Pattern matching
```Match``` resembles the switch-case statement of C++. Just like with switch-case,
a variable is compared with a set of known possible values
and, depending on the result, specific code is executed. Both have a default case.
In C++ marked with ```default:``` and in Rust with ```__ => {}```
The return can be factored out in pattern matching.

Rust's pattern match, however, goes even further. **switch** statements can only
compare numeric or boolean values, but **match** works with
integers and boolean values as well as with further enums, tuples, arrays and
your own structs.

In this case there is an eval() function with an Exp reference as input parameter,
which is compared with all cases and delivers the matching return.

In parser.rs the pattern match is initiated by the call of pretty() in main.rs:
```rust
fn display(e: Option<Exp>){
    if e.is_none() {
        println!("nothing \n");
    }
    else{
        let str: String = e.unwrap().pretty() + "\n"; // e determines the pretty() return
        println!("{}", str);
    }
}
```
The display() function gets the ast from the parser. pretty() takes ```self``` as a parameter.
```rust
fn display_parsing(to_parse: &str) {
    let parser = parser::Parser::new(to_parse).parse();
    display(parser);
}
```

Every function that has a (mut) self or &(mut) self as a parameter can be called from the variable
bound to the structure with the dot operator.
The variable ```e``` therefore corresponds to the
```self``` in pattern matching and returns the matching bracketed or non-bracketed expression.

<a id="konstruktoren"></a>
## Constructors
In C++ there are two classes: on the one hand the Tokenize class with the fields ```pos``` for the position and ```s``` for
the string that is to be split into tokens. On the other hand the Tokenizer class, which inherits from Tokenize
and extends it by the field token.
In Rust these two classes can be grouped into one struct:

```rust
pub struct Tokenizer{
    pos: usize,
    s: String,
    pub token: Token
}
```
Afterwards, through ```impl```, a code block follows in which you can bind the associated functions.
As mentioned before, all functions within the block are associated and typically have as their first parameter
the keyword ```self```. There can however also be functions within it without a self parameter. These are then only functions
and not methods.

+ **Functions:** code that is called by its name
+ **Methods:** code that is called by its name and associated with an object (here the struct).

Associated functions without a self parameter are often used as constructors that return a new instance of the struct:
```rust
impl Tokenizer {
    pub fn new(text: &str) -> Tokenizer { //
        Tokenizer {
            pos: 0,
            s: text.parse().unwrap(),
            token: Token::DEFAULT
        }
    }
    
    //...
}
```
This new() function is mostly optional and rather meant to simplify the instantiation.
In Rust, in fact, no constructor has to be defined.
If you want to create a new tokenizer, you could also do that directly without a method call,
by assigning a value to the fields of the tokenizer.

Here for example the tokenizer is instantiated directly in the helper() function.
The function will be covered in more detail later.
```rust
    pub fn helper(text: &str)->Tokenizer {
    let mut t = Tokenizer {
        pos: 0,
        s: text.to_string(),
        token: Token::DEFAULT
    };
    //...
}
```

With that there is in Rust a kind of implicit constructor for every struct with fields.
A difference to C++ is, however, that the constructor cannot be overloaded.
If you need several constructors (e.g. once without and once with (several) parameters)
it is necessary to also have several new()
functions that differ in name.


Let us look at the C++ code:
```c++
class Tokenizer : Tokenize {
public:
    Token_t token;
    Tokenizer(string s) : Tokenize(s) { token = next(); }
    void nextToken() {
        token = next();
    }
};
```
The variable ```token``` already gets its first assignment in the constructor
through the next() function.
In Rust this is not so easy to implement, because the principle of ownership
requires special consideration.

<a id="rust-ownership"></a>
## Rust ownership
The so-called ownership is probably **the** feature of Rust
that sets the programming language apart from others.
Because of this feature Rust is also called
a "type-safe" language. That means the compiler ensures
that every program has well-defined behaviour. What is special about it is
that for this Rust needs neither a garbage collector like Java nor
manual memory management as in C/C++.

<a id="stack-und-heap"></a>
### Stack and heap
In Rust, memory can, as in C++, be allocated on the heap or stack.
As a short recap, here the difference between stack and heap:

**Stack:**
* LIFO (Last in First Out) principle
* Stores data that is known at compile time

**Heap:**
* Dynamic storage of mutable data
* Less organized memory
* Stores data that is unknown at compile time

<a id="ownership-rules"></a>
### Ownership rules
Here an overview of the three main rules:
1. When a value is assigned to a variable, that variable is the owner of the value
2. A value can only have one owner (exceptions with shared ownership std::Rc)
3. If the owner leaves the scope {}, the value is deleted

<a id="binding"></a>
### Binding
Assigning a value to a variable is called "binding". The
value is bound to the variable and it now "owns" it, and that for as long as
the variable stays in scope. Then the memory of the variable is
freed.

Rule 2 therefore means that two variables may not point to the same value.
Because otherwise there would be several owners.
If you try it anyway, you could (depending on the data type) get a compiler error.

This only applies to variables that do not implement the Copy trait.
Through Copy an exact copy of the value is made and bound to the other (newly defined)
variable. Numeric values implement Copy implicitly.
```rust
pub fn eval(self: &Exp) -> i32 {
    return match self {
        Exp::Plus { e1, e2 } => {
            let x = e1.eval() + e2.eval();
            let y = x;
            x;
        }
        //...
    }
}
```
This is why x can be used further, since the value in x was merely copied to y
and both variables are owners of their respective value.

Data types such as vectors, strings or your own structs would have to implement the Copy trait
explicitly.
If you nonetheless try to assign one variable to another, only the
new variable can still be used, since the ownership was transferred.

```rust
Exp::Plus { e1, e2 } => {
                let s = format!("{} + {}", e1.pretty(), e2.pretty());
                let t = s;
                s.to_string()
            }
```
Although visually the same as above is applied in the code, this error occurs:

<img src="images/error_string_move.jpg" width=50% alt="String move error">

<a id="shallow-and-deep-copy-in-c"></a>
### Shallow and deep copy in C++
In C++ this assignment would work, since a **shallow copy** would be performed.
The variables s and t initially refer to different memory areas.
When s is assigned to the variable t, the two variables refer to
the same memory area, since only the pointer was copied.
Changes to one of the two variables would affect the contents of the respective other variable,
since they point to the same memory location.

The **deep copy** would correspond to the implementation of the Copy trait in Rust.
The variables s and t point to different memory areas. When s is assigned to the variable t,
the values are copied from the memory area that s points to into the memory area that t points to.
Later changes to one of the two variables remain distinct, since the memory
is not shared.

<a id="move-in-rust"></a>
### Move in Rust
Due to ownership in Rust, two variables cannot point to the same memory.
After the assignment, the new variable t is now the owner of the value that was originally in s.
A compiler error occurs, because you are trying to return a value
that was moved into another variable (t). That is why one speaks of a ```move```.

This also avoids the problem in C++ of accidentally freeing the same memory twice.
If only one variable is valid, the memory is freed only once, when that variable
leaves the scope.


It gets more difficult when the move is no longer so obvious.
Especially with function calls one must take care not to accidentally
give away ownership, when you still want to use the variable later or when it has to be consumed.

It is also not always sensible to implement the Copy trait for vectors, strings or your own structs,
because copying memory is resource-intensive.
For this Rust offers to borrow ownership.

<a id="borrow"></a>
### Borrow
As seen above, a value (that does not implement Copy) cannot be assigned to another
variable and then used further.
However, with ```&``` you can lend the value to a variable or as an argument to a
function as a **reference**.
A variable that now contains a reference to a value can in turn be passed to functions without
a preceding ```&``` operator, or to
other variables. These assignments work because references also
[implement](https://stackoverflow.com/questions/41413336/do-all-primitive-types-implement-the-copy-trait) the Copy trait.

<a id="passing-by-"></a>
### Passing by ...
Here again an overview of the possible ways of passing:

**Passing by value**
* Value implements the Copy trait and is not borrowed
* Value is a reference that implements the Copy trait

**Passing by reference**
* Value implements the Copy trait and is borrowed
* Value does not implement the Copy trait and has to be borrowed

In the signatures of the parse_ functions you always see at the start the parameter
```& mut self```. So a reference ```&``` to the
data structure of the parser ```self``` is passed.
Without the keyword ```mut``` you would pass such a reference in order to
read the data in the struct.

<a id="mutability"></a>
### Mutability
However, you often want to reassign or overwrite the data of the struct.
In Rust it is not possible to make such a simple overwrite as here:
```rust
let x = 5;
x = 6;
```
In Rust, variables are immutable by default.
To make a variable or data in the struct mutable, this must be stated explicitly with ```mut```.
```rust
let mut x = 5;
x = 6;
```

<a id="mutable-reference"></a>
#### Mutable reference
The mutability of variables has to do with ownership in so far
that you allow a function to change the borrowed value (the reference).
```& mut self``` as a parameter in the parse_ functions therefore means:
you pass the function a reference that is allowed to change the fields of the data structure Parser
without giving up ownership.
```& mut self``` is the short form for ```self: & mut Self```.
```Self``` in turn is an alias for the type that is implemented by the ```impl``` block.

<a id="die-4-varianten"></a>
#### The 4 variants
* ```self:``` immutable move
* ```mut self:``` mutable move
* ```&self:``` immutable borrow
* ```&mut self:``` mutable borrow

<a id="ownership-in-rust_parser"></a>
### Ownership in rust_parser
Now that the fundamentals of ownership are clarified, I will in the following cover the
particularities of the implementation in the files parser.rs and tokenizer.rs.

<a id="parserrs"></a>
#### parser.rs
First of all, the parse_f function definitely has to get a mutable reference to
the Parser instance, since it has to read the field t, which contains the tokenizer, for
the current token.

The functions parse_e2 and parse_t2 likewise need ```& mut self``` as a parameter,
since in the case "token was a Plus" (parse_e2) or "token was a Mult" (parse_t2),
the ```token``` field of the Tokenizer instance has to be read for the pattern matching
and the next token is determined through ```self.t.next_token();```.

Since at compile time you do not know which path through the recursive calls
to build the ast structure will be taken, all other parse_ functions
also have to contain ```&mut self``` as the first parameter.
The ownership of the instance is, so to speak, passed down all the way to the parse_f function.

<a id="tokenizer-instanz-innerhalb-parser-instanz"></a>
#### Tokenizer instance inside the Parser instance
It got complicated with ownership in the constructor-like
new() function in tokenizer.rs.
The Parser data structure has as its only field a tokenizer.
```rust
pub struct Parser {
    t: Tokenizer
}
```
If you try to instantiate the tokenizer directly, you first run into the problem
that the fields of the tokenizer have to be public. That is quickly solved by
simply prefixing the tokenizer fields with a ```pub```.

In addition, however, the ```token``` field of the data structure Tokenizer gets its
first token through the next() function.
Since next() accesses the data fields both reading (for the string ```s```)
and writing (for the position ```pos```), ```self``` has to be borrowed
mutably.

```rust
impl Parser {
    pub fn new(string_to_parse: &str) -> Parser {
        Parser {
            t: Tokenizer {
                pos: 0,
                s: string_to_parse.to_string(),
                token: Tokenizer::next(&mut self.t)
            }
        }
    }
    //...
}
```
That means, however, that the new function itself needs a mutable self reference
in order to be able to lend it to next(). The signature would change to:
```rust
pub fn new(&mut self, string_to_parse: &str) -> Parser{ //...}
```

And now the problem would shift into main.rs, since now at
every instantiation of a parser a self is needed.

So at the display_parsing() function a
```&mut self``` parameter has to be added again, so that it can be
borrowed when calling the new() function.
```rust
fn display_parsing(&mut self,to_parse: &str) {
    let parser = parser::Parser::new(self,to_parse).parse();
    display(parser);
}
```
Here you already get the warning:
"The keyword self was used in a static method"

And on execution the error message [E0424](https://doc.rust-lang.org/error-index.html#E0424):

<img src="images/error_self_in_static.jpg" width=50% alt="self in static method error (E0424)">

self can in fact only be used in methods (associated functions) that refer within an
```impl``` block to the type being implemented.
In main.rs there is nothing that ```self``` can refer to.

<a id="tokenizerrs"></a>
#### tokenizer.rs
To get around this problem, there is the **helper()** function in tokenizer.rs.
This is likewise not a method, since it only takes the string to be parsed and no ```self```.

It instantiates a tokenizer ```t``` for us
with the string to be parsed and the default values for the position ```pos``` and the token ```token```. For this reason I also added a DEFAULT token, which was not present in the C++ variant.

```rust
pub fn helper(text: &str)->Tokenizer{
    let mut t = Tokenizer{
        pos: 0,
        s: text.to_string(),
        token: Token::DEFAULT
    };
    t.token = Tokenizer::next(&mut t);
    return t;
}
```
This tokenizer ```t``` can then simply be lent mutably to the next() function,
in order to then assign the first token afterwards.

Thus it ensures that the parser does not have to instantiate the tokenizer directly and
thereby the ownership conflicts for the parameter self arise.

<a id="ref-im-pattern-matching"></a>
#### ref in pattern matching
To set the brackets correctly, the pretty() function always remembers
when an expression visits the multiplication, by calling the set method
for the expressions involved in the multiplication:

```rust
 pub fn pretty(self) -> String {
    return match self {
        //...

        Exp::Mult { mut e1, mut e2, .. } => {
            e1.set(true);
            e2.set(true);

            let s = format!("{} * {}", e1.pretty(), e2.pretty());
            s.to_string()
        }
    }
}
```

Just as in the eval() and pretty() method, a pattern matching is performed again.

```rust
impl Exp {
    pub fn set(&mut self, set_to: bool) -> () {
        return match self {
            Exp::Int { ref mut b, .. } => {
                *b = set_to
            }
            Exp::Plus { ref mut b, .. } => {
                *b = set_to
            }

            _ => {}
        }
    }
}
```
Here first of all a reference for the variable ```b``` has to be passed, since
the expression passed as a parameter has to change its boolean variable ```b``` to the
value passed in ```set_to``` (or rather to ```true```).

Since ```b``` is a reference, the value it points to can (just as in C++) be changed with the star operator ```*```.

Unlike in the eval() and pretty() method, the keyword ```ref``` is now present.
The match statement in fact uses up / [consumes](https://doc.rust-lang.org/std/keyword.ref.html)
its input.
With the pretty() function this led to no error, because this is the function that produces our
final output and may therefore use up everything available to it.

The set() function, however, still changes the variable ```b``` while the pretty() function is running.
If it were to consume the expression passed to it, that would lead to an
error, since pretty() still needs it for the return.

Through ```ref``` it is said explicitly that the pattern binding is not moved (i.e. consumed)
by a move, but only borrowed.

```&``` cannot be used at this point,
because it would state that the pattern expects a reference to an object and is seen as part
of the pattern.

```ref``` in contrast is **not** part of the pattern and is therefore also not used up.
Since the values bound with the ```ref``` keyword are only borrowed and not "moved",
they are still valid after the ```match```.


<a id="string-indexing"></a>
### String indexing
As an aside, a small difference of the next() method in C++ and
Rust is picked up here.
In C++ it is possible to index a string,
which is used within the next() method
to increase the position of the current character in the input string.
```c++
Token_t Tokenize::next() {
    //...
    while(1) {
        //...
        switch(s[pos]) {
            //...
        }
    }
}
```
In Rust this simple notation is [not transferable](https://stackoverflow.com/questions/24542115/how-to-index-a-string-in-rust/44081208),
since the indexing of strings is not possible.
The reason for this lies in the fact that internally Rust strings are encoded in UTF-8 and not in ASCII.
UTF-8 is a variable-length encoding for Unicode characters.
Since it is variable, the memory position
of the n-th character cannot be determined without traversing the entire string.

As a workaround in Rust you could therefore copy the string into a vector
and then use it for indexing:
```rust
    pub fn next(&mut self) -> Token {
    //...
    let my_vec: Vec<char> = self.s.chars().collect(); //Rust doesn't allow String indexing

    loop {
        match my_vec[self.pos] {
            //...
        }
    }
}
```

<a id="option-vs-optional"></a>
### Option vs Optional
Sometimes it is sensible to catch non-working parts of the program
instead of stopping the program directly after an error.
With the parser it can for example be that you want to make several calls with different strings.
To then see directly why a particular input led to an error
and others did not, the failures can be made visible.
For example by returning "nothing".

<a id="optional-in-c"></a>
#### Optional in C++
In the C++ project a class Optional was created in the utility.h file,
which can store a generic value in the field ```val``` and a boolean variable
```bool```.

```c++
template<typename T>
class Optional {
    bool b;
    T val;
    
    //...
}
```
There are 2 constructors:
```c++
public:
    Optional() : b(false) {}
    Optional(T v) : val(v), b(true) {}
```
One without input parameters and one with a generic value.
If a value is contained on the call, the field ```val``` is set with
the respective passed value and the field ```bool``` to ```true```,
since a value is present.
If the constructor is called without parameters, there was no value.
```bool``` therefore stays ```false```.
The class thus implements the functionality that a value may be "optional".

<a id="option-in-rust"></a>
#### Option in Rust
In Rust this class does not have to be ported, since the crate ```std::```
provides the module ```std::option```, which implements exactly the same functions
(and even more).
The type ```Option``` is an enumeration and represents an optional value that either
contains some value ```Some``` or none ```None```:
```rust
pub enum Option<T> {
    None,
    Some(T),
}
```
<a id="methoden"></a>
#### Methods
The methods nothing() and just(T v) from the C++ project drop out completely in Rust,
since the instantiation with an existing value happens directly with ```Some(value)```.

In parser.rs ```Some``` is used in the parse_f function to return the Int expressions.
```rust
fn parse_f(& mut self) -> Option<Exp> {
    return match &self.t.token {
        Token::ZERO => {
            self.t.next_token();
            Some(Exp::Int { val: 0 })
        },
        Token::ONE => {
            self.t.next_token();
            Some(Exp::Int { val: 1 })
        },
        Token::TWO => {
            self.t.next_token();
            Some(Exp::Int { val: 2 })
        },
        //...
    }
}
```
And if in parse_e2 or parse_t2 the current token does not correspond to Plus (in parse_e2)
or Mult (in parse_t2), ```Some(left)``` is returned, since there is no
right expression.

```None``` is always returned when something did not work, as a
kind of error message.
For example when the string is empty or a bracket is opened but never closed.

```rust
 Token::OPEN => {
                self.t.next_token();
                let e: Option<Exp> = Parser::parse_e(self);
                if e.is_none() {
                    return e;
                }

                return match self.t.token {
                    Token::CLOSE => {
                        self.t.next_token();
                        e
                    }
                    _ => {
                        let x: Option<Exp>  = None;
                        x
                    }
                }
```
Here it is first checked whether the current token corresponds to OPEN, i.e. a bracket
was opened. Because this must at some point also be closed.
On the call of ```Parser::parse_e(self)``` all the expressions coming in between
are gone through and the ast is built up accordingly. When these have then all been processed,
the program jumps back in at the if-check ```e.is_none()```.
If the bracket was now empty, you would get "nothing" as output,
since this is not a valid expression:
<img src="images/output_nothing.jpg" width=50% alt="output: nothing">

If the bracket contained valid tokens, it now still has to be checked
whether the token CLOSE appeared. If not, nothing is returned again.
Likewise if any other character that does not correspond to the variants in the Token enum
occurs in the string.

The C++ method ```bool isJust()``` returns ```true``` if the variable contains a value
and ```bool isNothing()``` returns ```true``` if it contains no value.

In Rust that would correspond to the methods ```is_some()->bool``` for ```bool isJust()```
and ```is_none()->bool``` for ```bool isNothing()```.

The ```fromJust()``` method in the C++ project returns the value stored in the field ```val```
respectively.
In Rust this is done by the method ```unwrap()->T```.

____
<a id="quellen"></a>
## Sources
All sources were last accessed on 20 Nov 2021.

### Books:
+ [Installation Rust](https://doc.rust-lang.org/book/ch01-01-installation.html)
+ [Cargo Book](https://doc.rust-lang.org/cargo/)
+ [Rust Book](https://doc.rust-lang.org/book/title-page.html)
+ [Rust Reference](https://doc.rust-lang.org/beta/reference/introduction.html)
+ [Guide to Porting C/C++ to Rust](https://locka99.gitbooks.io/a-guide-to-porting-c-to-rust/content/)

### Fundamentals:
+ [Source Layout and Other General Points](https://locka99.gitbooks.io/a-guide-to-porting-c-to-rust/content/source_layout/)
+ [Packages and Crates](https://doc.rust-lang.org/book/ch07-01-packages-and-crates.html)
+ [Crates and Modules](https://www.cs.brandeis.edu/~cs146a/rust/doc-02-21-2015/book/crates-and-modules.html)
+ [crates.io](https://crates.io/)
+ [Module Kontrollumfang und Datenschutz](https://rust-lang-de.github.io/rustbook-de/ch07-02-defining-modules-to-control-scope-and-privacy.html)
+ [Namespacing with Modules](https://locka99.gitbooks.io/a-guide-to-porting-c-to-rust/content/namespacing_with_modules/)
+ [Why Cargo Exists](https://doc.rust-lang.org/cargo/guide/why-cargo-exists.html#preliminaries)
+ [FAQ Cargo Book](https://doc.rust-lang.org/cargo/faq.html)
+ [Rust vs C++](https://www.incredibuild.com/blog/rust-vs-c-and-is-it-good-for-enterprise)

### Implementation:
#### Box:
+ [Box, stack and Heap](https://doc.rust-lang.org/rust-by-example/std/box.html)
+ [Box<T> to Point to Data on the Heap](https://doc.rust-lang.org/book/ch15-01-box.html)

#### Option:
+ [enum Option](https://doc.rust-lang.org/core/option/enum.Option.html#variant.None)
+ [Modul Option](https://doc.rust-lang.org/std/option/)

#### Ownership:
+ [Rust Ownership Stack and Heap](https://www.tutorialspoint.com/rust/rust_ownership.htm)
+ [When to use self, &self, &mut self in methods?](https://stackoverflow.com/questions/59018413/when-to-use-self-self-mut-self-in-methods)
+ [Rust Ownership by Example](https://depth-first.com/articles/2020/01/27/rust-ownership-by-example/)
+ [What is Ownership?](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html)
+ [Lifetimes, References and Borrowing](https://locka99.gitbooks.io/a-guide-to-porting-c-to-rust/content/features_of_rust/references_and_borrowing.html)

#### Other:
+ [String Indexing](https://stackoverflow.com/questions/24542115/how-to-index-a-string-in-rust/44081208)
+ [Virtual Function Equivalent](https://stackoverflow.com/questions/44783925/what-is-the-rust-equivalent-to-cs-virtual-functions)
+ [Rust Traits and Trait Objects](https://joshleeb.com/posts/rust-traits-and-trait-objects/)
+ [Method Syntax](https://doc.rust-lang.org/book/ch05-03-method-syntax.html)
