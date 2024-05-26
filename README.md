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

In this assignment, you will edit the [src/Language/Nano/Unify.hs](../blob/main/src/Language/Nano/Unify.hs) and [src/Language/Nano/TypeCheck.hs](../blob/main/src/Language/Nano/TypeCheck.hs) files. These files contain a set of functions with bodies that simply throw an error (`error "TBD: "`); your mission is to complete those functions according to the problem descriptions below. You should only need to modify the parts of the files that say `error "TBD: ..."` with suitable Haskell implementations. However, you may define your own helper functions if it helps you; and if you're asked to fill in a function definition, such as:

```haskell
f xs = error "TBD: ..."
```

you are also allowed to split this definition into multiple equations, like so:

```haskell
f []     = ...
f (x:xs) = ...
```

Most problems require relatively little code ranging from 2 to 10 lines. Some functions, particularly `unify` and `check`, will have many clauses due to pattern matching; then each clause should individually require relatively little code. If any clause requires more than that, you can be sure that you need to rethink your solution.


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

In this part, we will implement [a classic algorithm](https://en.wikipedia.org/wiki/Unification_(computer_science)#Unification_algorithms) for inferring types that meet a given list of requirements, or *constraints*. Our goal in Part 2 will be to generate a list of constraints for the type of a Nano program, so that we can use the algorithm in *this* part to infer to correct type for that program.

The types of Nano are modeled as values of the `Type` type in Haskell:
```haskell
data Type
  = TInt           -- Int
  | TBool          -- Bool
  | Type :=> Type  -- function type: T1 -> T2
  | TList Type     -- list type: [T]
  | TVar TyVar     -- type variable: a, b, c

type TyVar = String
```
For example, the type we would call `[Int]` would be represented within Haskell as the *value* `TList TInt`. (A *value*, because the Haskell algorithm we're developing needs to *operate on* descriptions of Nano types!)

While most of these Nano types correspond to concrete Haskell types, the `TVar` type is different: as a variable, it represents an *unknown* type. These are essential to solving equality constraints: if we discover that `a = Int` -- that `a` is *defined* to be `Int` -- then we can substitute `Int` everywhere we find `a`! The entire purpose of the unification algorithm we'll be building is to eliminate as many variables as we can, by finding as many definitions `a = T` as we can.

When we find such a definition, we'll want to keep track of it. Just like how the environments we worked with in Assignments 3 and 4 kept track of the value each variable was bound to, a *type definition* environment keeps track of what type each type variable is defined as. If a type variable isn't in the type environment, it's *undefined* -- we still don't know what it has to be. Type definition environments are modeled by the following Haskell type:

```haskell
type TypeDefs = [(TyVar, Type)]
```

For instance, the type environment `[("a", TList (TVar "b")), ("b", TInt)]` says that `a = [b]` and `b = Int`. If we happen to have a program whose type is `a`, then we can apply the typing environment in sequence to discover that, in fact, its type is specifically `[Int]`. Since we'll be replacing variables with types a lot, substitution will be an important building block for this part. In fact, that's just about where we'll begin!


### Problem 1(a): Finding type variables

In order to *substitute* for type variables, we'll need to be able to *find* those type variables. As a warm-up, implement the function `occursIn :: TyVar -> Type -> Bool`, which returns `True` if a given type variable is used in the given type.

This function is convenient to use as [an infix operator](https://wiki.haskell.org/Infix_operator), as in the examples below; this reads more like English ("does this variable occur in this type?"). If we used it as a regular function (as in `occursIn "a" TInt`, it doesn't read quite as directly. Nonetheless, both forms behave the same -- infix functions are just syntax sugar that sometimes make code more pleasant to read.

```haskell
ghci> "a" `occursIn` TInt
False

ghci> "b" `occursIn` TList (TVar "a") :=> TVar "b"
True

ghci> "c" `occursIn` TList (TVar "a") :=> TVar "b"
False
```


### Problem 1(b): Performing one substitution

*Substitution* is the operation of replacing all occurrences of some variable with its definition. For instance, if we have a type `TList (TVar "x") :=> TVar "x"`, and we know that the type variable `x` is defined as `TInt`, then substituting for that definition gives `TList TInt :=> TInt`.

Implement a function `substituteOne :: (TyVar, Type) -> Type -> Type`.

```haskell
ghci> substituteOne ("a", TVar "b") (TVar "a" => TVar "a")
(b) -> b

ghci> substituteOne ("a", TList TInt) (TList [TVar "a"])
[[Int]]

ghci> substituteOne ("a", TInt) (TVar "b")
b
```


### Problem 1(c): Performing many substitutions

As noted earlier, we'll want to be able to perform *many* substitutions in sequence. Implement a function `substituteAll :: TypeDefs -> Type -> Type` that applies a sequence of type definitions from left to right.

```haskell
ghci> substituteAll [("a", TList (TVar "b")), ("b", TInt)] (TList (TVar "a" :=> TVar "b"))
[([Int]) -> Int]

ghci> substituteAll [] (TVar "a" :=> TInt)
(a) -> Int
```


### Problem 1(d): Unification

It's time to solve some typing constraints! For us, a type equation like `T1 = T2` will be written as `T1 :~ T2`, where the `:~` means "should be the same as". We model constraints with the following Haskell type:

```haskell
data Constraint = Type :~ Type
```

For example, a constraint `(TVar "a" :=> TInt) :~ (TBool :=> TVar "b")` says that the function type `(a) -> Int` ought to be the same type as `(Bool) -> b`. More generally, the only way two function types can be the same is if their input types are the same and if their output types are the same. The same goes for lists: two list types (`[A]`, `[B]`) are the same if and only if their element types (`A`, `B`) are the same. So, if we see constraints between similar types like these, we can simplify those constraints:

* `x1 :=> y1` is the same as `x2 :=> y2` if `x1` is the same as `x2` and `y1` is the same as `y2`.
* `TList x` is the same as `TList y` if `x` is the same as `y`.
* `TInt` is the same as `TInt`, no matter what.
* `TBool` is the same as `TBool`, no matter what.
* `TVar x` is the same as `TVar y` if the variable names `x` and `y` are equal.

On the other hand, if a constraint says that a variable should be the same as some *other* type, then this constraint is a *type definition*, and we should add that definition to our type definitions environment. Not only that, but any other constraint involving this variable can be simplified: we can substitute that variable by its definition, completely eliminating this variable from any other constraints.

There's one catch: a constraint like `TVar "x" :~ (TInt :=> TVar "x")` says that type `x` is defined in terms of *itself*. It's a function that takes an integer and returns a function that takes an integer and returns a function that takes an integer (...), and on and on. Such types are nonsense, so we say that this constraint is a contradiction; we can't make these types be the same!

If we want to solve a list of constraints and find the type definitions that make them true, we need to account for the possibility of error. We will *either* return a type definitions environment, if we succeed, *or* return an error message. In Haskell, we can model this kind of either-or type as an [`Either`](https://hackage.haskell.org/package/base-4.20.0.0/docs/Prelude.html#t:Either):

```haskell
data Either a b
  = Left a
  | Right b
```

`Either` looks a lot like `Maybe`: if you squint, `Right` looks a lot like `Just`. The difference is that `Either`'s version of `Nothing`, called `Left`, also carries a value. By using either, we can give our constraint solving function, `solve`, an appropriate type: `solve :: [Constraint] -> Either Error TypeDefs` will take a list of constraints and either yield an `Error` (if the list of constraints includes a contradiction, like `TInt :~ TBool`) or a `TypeDefs` with definitions for all of the type variables it was able to solve for.

We've implemented `solve` in terms of a **tail-recursive** helper function `unify`, which takes as an additional argument the `TypeDefs` of variables solved so far. It's your job to implement `unify`. Following what we described above, every step of `unify` should either break a constraint into simpler constraints, identify a variable definition, succeed by running out of constraints to solve, or fail due to a contradictory constraint. In the failure case, you should the helper function `unifyFail` to make sure the right error message is generated. We've also provided a helper function `substitute` that you can use to eliminate a variable from the rest of the constraints.

You should add a separate clause for every non-failure case, plus  a final catch-all clause that fails if you couldn't find a way to simplify or solve a constraint. You should expect to have about nine clauses; and every clause should take *at most* three lines to implement. If any clause is getting too complicated, take a step back and reconsider your approach!

```haskell
ghci> solve [TVar "a" :~ TInt, (TVar "a" :=> TBool) :~ TVar "b"]
Right [("a",Int),("b",(Int) -> Bool)]

ghci> solve [(TVar "a" :=> TBool) :~ TVar "b", TVar "a" :~ TInt]
Right [("b",(a) -> Bool),("a",Int)]

ghci> solve [TVar "a" :~ TList (TVar "b"), TVar "b" :~ (TInt :=> TVar "a")]
Left (Error {errMsg = "cannot unify `b` and `(Int) -> [b]`"})

ghci> solve [(TVar "a" :=> TBool) :~ (TInt :=> TVar "a")]
Left (Error {errMsg = "cannot unify `Bool` and `Int`"})
```


## Part 2: Type inference and constraint generation (`TypeCheck.hs`)

In this part, we will implement a *type inference* algorithm for Nano programs. Type inference allows us to take any program and figure out what its type should be -- or yield an error if the program tries to do something that doesn't make sense, like add a boolean to an integer. We will be mostly following another [classic algorithm](https://en.wikipedia.org/wiki/Hindley%E2%80%93Milner_type_system#Typing_rules), though with a few small differences.

<details><summary>Aside: What small differences?</summary>
  This part *mostly* following the "Declarative Rule System" in [this Wikipedia article](https://en.wikipedia.org/wiki/Hindley%E2%80%93Milner_type_system#Typing_rules). The main difference is how we're handling type polymorphism, which is what allows us to use a single function (like `id = \x -> x` with completely different types of argument (like in `(2 == id 3) && id False`). Instead of having special rules for "generalizing" the type of a definition and then "instantiating" it wherever it is used, we will just store the definition itself in our type-checking environment, then inline that definition wherever it is used.
</details>

As a worked example, let's figure out the type of the program `\f -> [f True, "venusaur"]`. It probably isn't immediately obvious what the type of this function should be, so let's look at each piece of syntax individually.

* The outermost syntax of this program is a lambda, `\f -> ???`. We know that the type `t` of any lambda expression will be a function type `a -> b`, but we don't know what `a` or `b` are yet. However, we *do* know that the argument of the lambda, bound to the variable `f`, must have type `a`; and the body of the lambda, which we've hidden under `???`, must have type `b`.
    * The body of the lambda is a list `[???, ???]`. We know that the type `b` of any literal list will be `[c]`, but we don't know what `c` is. However, we *do* know that each of the elements of the lambda, which we've hidden under `???`, must have type `c`.
        * The first element of the list is a function application, `??? ???`. We don't know anything about what type `c` of data will be returned. However, we *do* know that the function being applied must have type `d -> c`, and the argument it is being applied to must have type `d`.
            * The function being applied is just a variable `f`. But we *do* know something about the type `d -> c` of `f`: it's `a`!
            * The argument being applied to is just a boolean `True`. Of course, we know what type `d` a boolean has: it's `Bool`!
        * The second element of the list is just a string `"venusaur"`. Of course, we know what type `c` the type of a string: it's `String`!

Putting all of this together, here's what we've discovered:

* `t` should be the same as `a -> b`.
* `b` should be the same as `[c]`.
* `d -> c` should be the same as `a`.
* `d` should be the same as `Bool`.
* `c` should be the same as `String`.

This is "just" a list of type constraints, which we've built a solver for in Part 1! If we run `solve` on this list of constraints, we will find that in the end, `t` must have type `(Bool -> String) -> [String]`.

Let's look back at what we did to conjure this list of constraints.

* We recursed over the structure of the Nano expression, and looked at each individual piece of syntax to figure out what its type and the types of its children must be. When you're working with trees, you can usually expect to be doing some kind of recursion!
* In each recursive call, we passed along the parent expression's expectation of what the child expression's type must be. For instance, in the step for function application, we knew that the left-hand side must be a function `d -> c`; in the step for variables, we took that type `d -> c` and realized that it must be the same as the type for the variable `f`, namely `a`.
* We constantly had to come up with new names for types that we didn't know yet. We started off saying that `t` was the type of our program, but immediately had to come up with new types `a` and `b` . Overall, we had to come up with four *fresh* type variables: `a`, `b`, `c`, and `d`.

A "fresh type variable" is a type variable that hasn't been used yet. If we accidentally used the same type variable in too many places -- for instance, if we had used `c` instead of `d` -- then we might not be able to find a solution. (In the example above, we would have ended up asking that `Bool` and `String` are the same type -- which they very much are not!) In order to deal with freshness, we need two things: (1) a way to acquire guaranteed-fresh type variables, and (2) a way to prevent ourselves from accidentally acquiring the same fresh type variable twice.

The first three problems in this part will implement the infrastructure for managing fresh type variables. The remaining problems will then implement our constraint generation algorithm on top of that infrastructure. Make sure each problem is solved before moving on to the next one!


### Problem 2(a): Producing constraints

Our algorithm needs a way to get fresh type variables. We'll use the following data type, which is a lot like Haskell's lists except that there is no "empty" case -- you can never run out of fresh type variables! We call this kind of infinite list a "stream".

```haskell
data FreshNames = Next Type FreshNames
```

Whenever we pull fresh names off of such a stream, we need to make sure we use only the *rest* of the stream in the rest of our algorithm. (If we used the first element of the stream, then passed the whole stream onwards, the next time we need a fresh name we would find one we've already used!) So, not only do we need to take a stream of fresh names as an argument, we'll also need to return one. We'll model algorithms that make use of fresh names using the following type:

```haskell
type Fresh a = FreshNames -> (a, FreshNames)
```

For instance, if we have a function `f :: Fresh [Constraint]`, then `f` is an algorithm that takes a source of fresh names, and returns a list of constraints together with any remaining, unused fresh names.

As a warm-up, implement the function `(~) :: Type -> Type -> Fresh [Constraint]`. This function will not use any fresh names; it will only yield a list with a single constraint between the two given types. You might find it helpful to unpack the definition of `Fresh [Constraint]` here:

```haskell
(~) :: Type -> Type -> FreshNames -> ([Constraint], FreshNames)
(a ~ b) freshes = error "TBD: (~)"
```

Your implementation should be one line. In the examples and tests, we use a helper function `runFresh` to provide the initial stream of names. You shouldn't use this in any of your solutions, but you may find it useful for testing your code.

```haskell
ghci> runFresh (TInt ~ TVar "a")
[Int :~ a]

ghci> runFresh (TBool ~ TInt)
[Bool :~ Int]
```


### Problem 2(b): Acquiring fresh type variables

Next, we will implement a function `exists :: (Type -> Fresh [Constraint]) -> Fresh [Constraint]`. This function lets us get a fresh type variable as a lambda argument, without having to manage the source of fresh names ourselves. The argument to `exists` is a function that takes just one fresh type variable explicitly.

The examples below show how `exists` can be used together with `~` to build more interesting constraints. For instance, the second example says "there should be *some* types `a` and `b` such that `a :=> TInt` is the same as `TInt :=> b`".

```haskell
ghci> runFresh (exists (\a -> a ~ TInt))
[a0 :~ Int]

ghci> runFresh (exists (\a -> exists (\b -> (a :=> TInt) ~ (TInt :=> b))))
[(a0) -> Int :~ (Int) -> a1]
```

Your implementation should be one line. Remember that you can pattern-match on `freshes`, since it is a `data`-type with a constructor `Next`. You might find it helpful to unpack the definition of `Fresh [Constraint]` here:

```haskell
exists :: (Type -> FreshNames -> ([Constraint, FreshNames])) -> FreshNames -> ([Constraint], FreshNames)
exists f freshes = error "TBD: exists"
```


### Problem 2(c): Combining lists of contraints

Up to this point, we can only build singleton lists with `~` and `exists`: we don't have a way to produce *multiple* constraints using just those functions. Next, we'll build the last function we need: `and :: Fresh [Constraint] -> Fresh [Constraint] -> Fresh [Constraint]`. This function takes two lists of constraints and concatenates them, with the extra (yet important!) detail that these lists depend on fresh type variables. We need to make sure that the fresh type variables used by the first list are not also used by the second list!

Remember that a `Fresh [Constraint]` is really a function `FreshNames -> ([Constraint], FreshNames)`: it will return the fresh names it *didn't* use, which is to say the ones that are still legal to be used elsewhere. You'll need to thread the remaining names from the first computation into the second one using `where` clauses or `let` expressions.

```haskell
ghci> runFresh (exists (\a -> a ~ TInt `and` a ~ TBool))
[a0 :~ Int,a0 :~ Bool]

ghci> runFresh (exists (\a -> TInt ~ a `and` exists (\b -> b ~ TList a)))
[Int :~ a0,a1 :~ [a0]]
```

You might find it helpful to unpack the definition of `Fresh [Constraint]` here:

```haskell
and :: (FreshNames -> ([Constraint, FreshNames]))
    -> (FreshNames -> ([Constraint, FreshNames]))
    -> (FreshNames -> ([Constraint, FreshNames]))
(fc1 `and` fc2) freshes = error "TBD: and"
```


### Problem 2(d): Type-checking primitive operations

Now that we have the three functions `(~)`, `exists`, and `and`, we won't need to worry about managing the source of fresh names anymore. We can just use those functions and trust that they'll take care of it for us.

It's time to type-check some Nano programs! We'll start with the primitive operations of Nano itself, such as addtion `+` and equality comparison `==`. The type-checking rules for these operations are given in the `preludeTypes` list, and it's your job to fill in these rules.

Remember how we broke down our problem at the start of this part:

> In each recursive call, we passed along the parent expression's expectation of what the child expression's type must be.

When we're type-checking, we're given the *expected type* of the expression, and we must return a list of constraints that must be true if the expression is to have that type. For instance, we type-check `+` with the following function:

```haskell
\t -> t ~ TInt :=> TInt :=> TInt
```

This says that, if `+` is expected to have type `t`, then `t` had better be exactly `(Int) -> (Int) -> Int`. Likewise, we type-check `==` with the following function:

```haskell
\t -> exists (\a -> t ~ a :=> a :=> TBool)
```

This says that, if `==` is expected to have type `t`, then `t` had better be `(a) -> (a) -> Bool` for *some* type `a`. This is less restrictive than with `+`: we can use `==` to compare integers, booleans, strings, and lists, so `a` doesn't have to be one fixed type. All we ask is that, if you use `==`, you'd better be comparing two pieces of data that have the same type.

As a warm-up, fill out the remaining rules of `preludeTypes`. You can follow the examples of `+` and `==` in every case.  In the examples and tests, we use a helper function `getPrimitive` to look up a specific primitive by name. You shouldn't use this in any of your solutions, but you may find it useful for testing your code.

```haskell
ghci> runFresh (getPrimitive "+" preludeTypes (TVar "p"))
[p :~ (Int) -> (Int) -> Int]

ghci> runFresh (getPrimitive "==" preludeTypes (TVar "p"))
[p :~ (a0) -> (a0) -> Bool]

ghci> runFresh (getPrimitive ":" preludeTypes (TVar "p"))
[p :~ (a0) -> ([a0]) -> [a0]]
```


### Problem 2(e): Constraints for literals

```haskell
ghci> runFresh (check (EInt 42) [] (TVar "p"))
[p :~ Int]

ghci> runFresh (check (EBool True) [] (TVar "p"))
[p :~ Bool]
```


### Problem 2(f): Constraints for variables

```haskell
ghci> let env = [("x", BoundVar (TVar "a")), ("y", BoundLet (EVar ":") preludeTypes)]

ghci> runFresh (check (EVar "x") env (TVar "p"))
[p :~ a]

ghci> runFresh (check (EVar "+") preludeTypes (TVar "p"))
[p :~ (Int) -> (Int) -> Int]

ghci> runFresh (check (EVar "y") env (TVar "p"))
[p :~ (a0) -> ([a0]) -> [a0]]
```


### Problem 2(g): Constraints for function application

```haskell
ghci> runFresh (check (parseString "42 + x") (("x", BoundVar (TVar "tx")) : preludeTypes) (TVar "p"))
[(a1) -> (a0) -> p :~ (Int) -> (Int) -> Int,a1 :~ Int,a0 :~ tx]

ghci> runFresh (check (parseString "1 == 2") preludeTypes (TVar "p"))
[(a1) -> (a0) -> p :~ (a2) -> (a2) -> Bool,a1 :~ Int,a0 :~ Int]
```


### Problem 2(h): Constraints for lambda abstraction

```haskell
ghci> runFresh (check (parseString "\\x -> x") preludeTypes (TVar "p"))
[a1 :~ a0,p :~ (a0) -> a1]

ghci> runFresh (check (parseString "\\x -> 42") preludeTypes (TVar "p"))
[a1 :~ Int,p :~ (a0) -> a1]

ghci> runFresh (check (parseString "\\f -> [f 42, True]") preludeTypes (TVar "p"))
[ p :~ (a0) -> a1,
    (a3) -> (a2) -> a1 :~ (a4) -> ([a4]) -> [a4],
      (a5) -> a3 :~ a0,
        a5 :~ Int,
      (a7) -> (a6) -> a2 :~ (a8) -> ([a8]) -> [a8],
        a7 :~ Bool,
        a6 :~ [a9] ]
```


### Problem 2(i): Constraints for let-expressions

```haskell
```


### Problem 2(j): Constraints for recursive functions

```haskell
```
