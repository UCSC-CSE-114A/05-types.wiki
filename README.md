# Assignment 5: Type inference and constraint solving (240 points)

In [Assignment 4](https://github.com/UCSC-CSE-114A/04-nano/wiki/README), you wrote a *runtime interpreter* for a small programming language called Nano that resembles a very small, very limited cousin of Haskell. This interpreter allows you to *execute* Nano programs and see what their results are. However, some Nano programs don't really make sense: for example, what should `"vaporeon" && True` mean? Should it even *have* a meaning? In fact, our Nano interpreter will probably throw an error for such a program. Wouldn't it be great if we could tell if a Nano program was going to fail before we ran it?

By now, you will have seen Haskell report *type errors* for this kind of situation. For instance, here's what Haskell tells us about `"vaporeon" && True`:

```haskell
ghci> :t "vaporeon" && True

<interactive>:1:1: error:
    • Couldn't match type ‘[Char]’ with ‘Bool’
      Expected: Bool
        Actual: String
    • In the first argument of ‘(&&)’, namely ‘"vaporeon"’
      In the expression: "vaporeon" && True
```

Haskell knows that the `&&` operator expects two booleans (and returns another); but we've passed it a list, and lists aren't booleans! This is called type checking, and it's a form of *static analysis*: static, because it occurs before runtime, and analysis, because we are studying a program to obtain some information about it. Type checking can't catch *all* errors; but if your program type-checks, then you're *guaranteed* that it won't exhibit the kinds of errors that your *type system* is meant to catch.

In this assignment, you will implement a type checker for Nano, just like the `:t` command in GHCi. If a program fails to type-check, you will be able to identify the types that failed to "match", as Haskell put it above; and if a program *does* type-check, you will be able to say what its type actually is. As a bonus, your checker will support *type polymorphism*, so that generic functions like `id` and `map` can be defined without having to write down specialized copies for every type of data you want to invoke them on.

**Note:** Start early! Type inference has many subtle points that can take a while to get right.


## Environment and Setup

To complete this assignment, you will need the following tools installed. You can either install these on your own system, or use the [CSE 114A Dev Container](https://github.com/UCSC-CSE-114A/cs114a-devcontainer), which has everything you need preinstalled.

* Haskell's [Stack](https://docs.haskellstack.org/en/stable/) toolchain
    - The Stack website has specific instructions for each operating system (e.g. Windows, MacOS).
* The UCSC [autograder](https://github.com/edulinq/autograder-py) command-line interface
    - This can be installed using `python3 -m pip install autograder-py`.
    - You will need to have Python installed on your system to use the autograder client.


## Submission Instructions

**This assignment may be done either individually, or as a team of two.** When you accept the assignment on GitHub Classroom, you'll be asked to create a team or join an existing team.  If you want to work individually, just create a new team for yourself (and name your team however you like).  If you want to work together with another student, then decide which person will create the team, and then have the other person join the newly created team.  Both of you will need to accept the assignment on GitHub Classroom, but the first person will create the team and the second person will join the team.  The team will then work together in a single repository. **Do not join someone's team without getting their permission first!**

When you are ready to submit your solutions to the autograder, follow these instructions step-by-step:

1. You **must** create a file `INTEGRITY.md` at the top level of your assignment repository in which you give credit to all sources you used while working on the assignment. Thorough citation is the way to avoid running afoul of accusations of misconduct.
    - So that you have an idea of the level of detail that is expected, there is an [example `INTEGRITY.md` file](https://ucsc-cse-114a.github.io/spring24/static_files/INTEGRITY.example.md) that you can reference.
    - If you didn't reference any external sources, just say so in `INTEGRITY.md`.
    - **If you work as a team, then your team's `INTEGRITY.md` file should include the names of both teammates, and should explain how you collaborated on all the assignment problems.**
2. Commit your changes and push your Git repository. (You should be doing this regularly anyway!)
3. Submit your solutions using the autograder client:
    ```shell
    python3 -m autograder.cli.submission.submit \
        --user "YOUR UCSC EMAIL HERE" \
        --pass "YOUR AUTOGRADER PASSWORD HERE" \
        INTEGRITY.md \
        src/Language/Nano/Unify.hs \
        src/Language/Nano/TypeCheck.hs
    ```
    This command will submit your code for evaluation and print out the autograding results.
    - **WARNING:** The "autograder password" is not the same as your UCSC Blue or Gold password! You should have received an email from the autograder system near the start of the academic term; that's the password you should be using.

If you worked on a team, then **each teammate still needs to individually submit the assignment to the autograder** and will individually receive a grade.

**Important:** If you choose to work as a team of two, **both teammates will still be expected to understand and explain all of the team's submitted code during code walks**. So you need to **work on all the problems collaboratively (e.g., Alice and Bob pair program on all problems), rather than splitting it up** (e.g., Alice does problem 1 alone, Bob does problem 2 alone, ...). As a result, working on a team may actually be *harder* than working alone (e.g., if your teammate isn't great at communication and collaboration). We recommend working alone *unless* you have already identified a teammate who you know well and are confident that you can communicate and collaborate well with.

You can submit as many times as you like before the deadline, and only the last submission will be counted.

The autograder client has several other commands that you might find useful.
* To see the results of your last submission, use `python3 -m autograder.cli.submission.peek` with the same `--user` and `--pass` parameters as above.
* To see the results of all of your previous submissions, use `python3 -m autograder.cli.submission.history` with the same `--user` and `--pass` parameters as above.

The [autograder client documentation](https://github.com/edulinq/autograder-py/blob/main/README.md#commands-for-students) has a fuller list of commands and their uses.

If you cannot get your implementation of a function to compile by the time you submit your solutions, leave the broken function defined as `error ...`, with your partial solution enclosed below as a comment. Since all of your solutions are are compiled together, a compile-time error with one solution would prevent **all** of them from being graded!


## Solving the Problems

In this assignment, you will edit the [src/Language/Nano/Unify.hs](../blob/main/src/Language/Nano/Unify.hs) and [src/Language/Nano/TypeCheck.hs](../blob/main/src/Language/Nano/TypeCheck.hs) files. These files contains a set of functions with bodies that simply throw an error (`error "TBD: "`); your mission is to complete those functions according to the problem descriptions below. You should only need to modify the parts of the files that say `error "TBD: ..."` with suitable Haskell implementations. However, you may define your own helper functions if it helps you; and if you're asked to fill in a function definition, such as:

```haskell
f xs = error "TBD: ..."
```

you are also allowed to split this definition into multiple equations, like so:

```haskell
f []     = ...
f (x:xs) = ...
```

Most problems require relatively little code ranging from 2 to 10 lines. Some functions, particularly `unify` and `check`, will have many clauses due to pattern matching; then each clause should individually require relatively little code. If any clause requires more than that, you can be sure that you need to rethink your solution.

For this assignment, you are welcome to use most standard library functions. We may even recommend specific library functions in the problem descriptions. The purpose of this assignment is not to test you on your knowledge of basic Haskell knowledge -- it's to learn about type inference and constraint solving!


## Checking your Solutions

As you complete each problem, you should run `stack test` to check for various possible issues with your solution. If any tests fail, you will not get full credit. Conversely, you should assume that the autograder may run some additional tests that are not included with the assignment; so having a clean `stack test` does not necessarily mean that your assignment will get full points. You should only trust the numbers reported by the autograder when you [submit your assignment](https://github.com/UCSC-CSE-114A/05-nano/wiki/README/_edit#submission-instructions).

When you run `stack test`, the end of the output should include the lines

```
All N tests passed (...)
OVERALL SCORE = ... / ...
```

**or**

```
K out of N tests failed
OVERALL SCORE = ... / ...
```

**If your output does not have one of the above, your code will receive a zero.**

The other lines will give you a readout for each test. You are encouraged to try to understand the testing code, but you will not be graded on this.

You may also find it useful to use the Haskell interpreter, GHCi, to test your code by hand. To do this, run the `stack ghci` command, which should wait for further input on a `ghci> ` prompt. You can enter Haskell expressions at this prompt to evaluate them, including expressions that use functions defined in the assignment. The [`ghci` documentation](https://downloads.haskell.org/ghc/latest/docs/users_guide/ghci.html) has a fuller introduction to GHCi.


# Problem descriptions

## Part 1: Unification and constraint solving (`Unify.hs`)

In this part, we will implement [a classic algorithm](https://en.wikipedia.org/wiki/Unification_(computer_science)#Unification_algorithms) for solving systems of equality constraints. Later, in Part 2, we use this algorithm to solve for the type of a Nano expression. Your Haskell implementation will have one or more clauses for each rule in the Wikipedia article, so you should reference the linked section carefully!

The types of Nano are modeled as values of the following Haskell type:
```haskell
data Type
  = TInt             -- Int
  | TBool            -- Bool
  | Type :=> Type    -- function type: T1 -> T2
  | TList Type       -- list type: [T]
  | TVar String      -- type variable: a, b, c
```
For example, the type we would call `[Int]` would be represented within Haskell as the *value* `TList TInt`. (A *value*, because the Haskell algorithm we're developing needs to *operate on* descriptions of Nano types!)

While most of these Nano types correspond to concrete Haskell types, the `TVar` type is different: as a variable, it represents an *unknown* type. These are essential to solving equality constraints: if we know that `a = Int` then we can substitute `Int` everywhere we find `a`! The entire purpose of the unification algorithm we'll be building is to eliminate as many variables as we can, by finding as many `a = T` constraints as we can.

When we find such a constraint, we'll want to keep track of it in a *typing environment*. Just like the runtime environments we worked with in Assignment 4, a typing environment keeps track of which types each type variable is *bound* to. If a variable isn't in the type environment, it's *unbound* -- we still don't know what it has to be. Type environments are modeled by the following Haskell type:

```haskell
type TypeEnv = [(TVar, Type)]
```

For instance, the type environment `[("a", TList (TVar "b")), ("b", TInt)]` says that `a = [b]` and `b = Int`. If we happen to have a program whose type is `a`, then we can apply the typing environment in sequence to discover that, in fact, its type is specifically `[Int]`. Since we'll be replacing variables with types a lot, substitution will be an important building block for this part. In fact, that's just about where we'll begin!


### Problem (a): Finding free type variables

In order to *substitute* for type variables, we'll need to be able to *find* those type variables. As a warm-up, implement the function `occursIn :: String -> Type -> Bool`, which returns `True` if a given type variable appears free in the given type.

This function is convenient to use as [an infix operator](https://wiki.haskell.org/Infix_operator), as in the examples below; this reads more like English ("does this variable occur in this type?"). If we used it as a regular function (as in `occursIn "a" TInt`, it doesn't read quite as directly. Nonetheless, both forms behave the same -- infix functions are just syntax sugar that sometimes make code more pleasant to read.

```haskell
ghci> "a" `occursIn` TInt
False

ghci> "b" `occursIn` TList (TVar "a") :=> TVar "b"
True

ghci> "c" `occursIn` TList (TVar "a") :=> TVar "b"
False
```


### Problem (b): Applying one substitution

It turns out that we'll have cause to substitute into more than just types: we'll also want to substitute within type constraints, and lists of constraints besides. It will be convenient to have just one function, `substitute`, to invoke in all cases, so we've defined a typeclass for things-that-can-be-substituted-within:

```haskell
class Substitutable a where
  substitute :: (String, Type) -> a -> a
```

Implement this class for `Type`. Your `substitute` implementation will have type `(String, Type) -> Type -> Type`.

```haskell
ghci> substitute ("a", TVar "b") (TVar "a" => TVar "a")
(b) -> b

ghci> substitute ("a", TList TInt) (TList [TVar "a"])
[[Int]]

ghci> substitute ("a", TInt) (TVar "b")
b
```


### Problem (c): Applying many substitutions

As noted earlier, we'll want to be able to apply *many* substitutions in sequence. Implement a function `substituteAll :: (Substitutable a) => TypeEnv -> a -> a` that applies a typing environment from left to right.

```haskell
ghci> substituteAll [("a", TList (TVar "b")), ("b", TInt)] (TList (TVar "a" :=> TVar b))
[([Int]) -> Int]

ghci> substituteAll [] (TVar "a" => TInt)
(a) -> Int
```


### Problem (d): Unification

It's time to solve some typing constraints! For us, a type equation like `a = [b]` will be written as `TVar "a" :~ TList [T]`, where the `:~` means "should match". We model constraints with the following Haskell type:

```haskell
data Constraint = Type :~ Type
```

The `solve` function will take a system of constraints and either yield an error (if the system of constraints contains a contradiction, like `TInt :~ TBool`) or a `TypeEnv` with all of the variables it was able to solve for. Its type, therefore, is `[Constraint] -> Either Error TypeEnv`. We've implemented `solve` in terms of a helper function `unify`, which takes as an additional argument the `TypeEnv` of variables solved so far. It's your job to implement `unify`.

**Your solution should be tail-recursive!** There are many ways to implement unification; the one you should aim for is the one described [in this article](https://en.wikipedia.org/wiki/Unification_(computer_science)#Unification_algorithms), attributed to Martelli and Montanari. Every step of of `unify` should either simplify a constraint (e.g. the complex constraint `a :=> b :~ c :=> d` should break down into simpler constraints `a :~ c` and `b :~ d`), identify a variable definition, or fail out. In the failure case, use the function `unifyFail` to make sure the right error message is generated.

There's no good way to break this implementation into separate subproblems -- you're going to have to spend some time on this one!

## Part 2: Type inference and constraint generation (`TypeCheck.hs`)

(to be written)