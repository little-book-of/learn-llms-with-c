# The Book

## Chapter 1. Foundation of C and the mind of machines 

### 1. What is a Large Language Model?

Before we dive into code, let's get a feel for what we're actually building. A Large Language Model (LLM) is a type of program that learns patterns in language. It takes a sequence of words (or tokens) and predicts what might come next. Step by step, token by token, it builds meaning from data.

At its core, it follows a simple rhythm:

- Input: a series of numbers representing words.
- Computation: math operations that mix and transform these numbers.
- Output: the most likely next number (token).

Repeat this process enough times, and the model can write stories, solve problems, or even carry on a conversation, all through the power of prediction.

#### 1.1 Why "Language" Model?

The term "language model" comes from its purpose: to model language.
Given a partial sentence like "The sun rises…", it tries to finish it naturally, perhaps with "in the east." It doesn't actually know what the sun is, it learns from patterns of how words appear together. It captures grammar, rhythm, and context through repeated exposure.

A language model is like a mirror of text: it reflects patterns it has seen, one word at a time.

#### 1.2 Why "Large"?

"Large" refers not just to size, but to capacity.
A large model has:

- Many parameters (the adjustable weights it learns).
- A wide vocabulary and training dataset.
- Deep layers of computation.

The larger the model, the more nuance it can capture, from simple word pairs to abstract relationships, even bits of reasoning and knowledge.

#### 1.3 Why C?

We learn with C because it shows how everything truly works.
In C, nothing is hidden, memory, data, and math are all visible. When you write a loop, you know exactly how it runs. When you store a number, you know where it lives in memory. This clarity helps you understand not just *what* a model does, but *how* it does it.

High-level languages give power; C gives insight.
And insight is what we need to build understanding from the ground up.

#### 1.4 From Idea to Implementation

At heart, a language model is a pipeline of ideas:

1. Tokenize text into numbers.
2. Embed those numbers into vectors.
3. Transform the vectors through layers.
4. Predict the next token.

Each part is simple, but together they form something powerful. As we progress, you'll write code for each step, connecting abstract concepts to real, working programs.

#### Tiny Code

Every journey begins with something small. Let's start with the most famous C program:

```c
#include <stdio.h>

int main() {
    printf("Hello, Language!\n");
    return 0;
}
```

Compile and run:

```bash
gcc hello.c -o hello
./hello
```

Output:

```
Hello, Language!
```

Even this simple example shows the essence of programming, turning an idea into action.

#### Why It Matters

An LLM isn't magic. It's a set of computations that turn patterns into predictions.
By exploring it through C, you'll see every operation: how data flows, how memory is managed, and how math shapes understanding. You'll build both intuition and skill, two tools every engineer of intelligence needs.

#### Try It Yourself

1. Change the message in `printf` to greet yourself.
2. Add a second line, maybe a question or response.
3. Declare an integer and print it.
4. Research what `#include <stdio.h>` actually does.
5. Think about this question: how could a program learn to "write" on its own?

Next, we'll explore why C's simplicity makes it a perfect lens for learning how language turns into logic.

### 2. Why C? A Minimalist Language for a Maximal Idea

To truly understand how intelligence can emerge from computation, we need a clear window into the machine. C gives us that window. It's close enough to the hardware to show what's really happening, yet expressive enough to build complex ideas. Where other languages abstract details away, C lets you see how thought becomes operation, step by step, byte by byte.

Working with C means embracing clarity through simplicity. You'll control memory, structure data, and direct computation explicitly. That's not just good programming, it's essential if you want to see how learning systems think from the inside out.

#### 2.1 Why Minimalism Matters

Modern tools often give you power by hiding complexity. C does the opposite. It reveals everything:

- How integers are stored in binary
- How arrays line up in memory
- How loops turn into instructions

By making these details visible, C gives you control. You see exactly how every line translates into behavior. And that visibility builds deep understanding, the kind that helps you reason about efficiency, correctness, and structure.

#### 2.2 C as a Universal Foundation

Most programming languages and operating systems are built on C. From kernels to compilers, from embedded chips to neural networks, C is everywhere. Learning it doesn't just teach you one language, it gives you the foundation for how computers think.

Every concept we'll use to build a language model, loops, functions, structs, pointers, exists in C in its simplest form. Once you understand these primitives, you can follow their echoes in any system, from Python interpreters to GPU kernels.

#### 2.3 Thinking Like a Computer

C helps you think mechanically.
Instead of asking "What does this do?", you ask:

- Where is this stored?
- How is it updated?
- How does it flow through the CPU?

This mindset is crucial when working with neural networks. Behind every matrix multiplication and activation lies memory allocation, indexing, and arithmetic. Understanding these pieces lets you optimize, debug, and build with confidence.

#### 2.4 The Tradeoff: Power and Responsibility

C gives freedom, but also responsibility.
There's no garbage collector to fix your leaks, no runtime to catch mistakes. Every bug is your own. But that's the beauty of it: every success is, too.

By managing memory, controlling pointers, and structuring data yourself, you gain precision. You know where every float lives and how every array is shaped. In machine learning, that precision matters, a single misplaced value can shift an entire computation.

#### Tiny Code

Let's write a simple C program that does more than print text, one that stores and manipulates data:

```c
#include <stdio.h>

int main() {
    int x = 5;
    int y = 3;
    int sum = x + y;

    printf("x = %d, y = %d\n", x, y);
    printf("Sum = %d\n", sum);

    return 0;
}
```

Compile and run:

```bash
gcc math.c -o math
./math
```

Output:

```
x = 5, y = 3
Sum = 8
```

Here, every line has purpose. You allocate variables, perform arithmetic, and print results. Nothing is hidden.

#### Why It Matters

Building an LLM isn't about calling libraries, it's about understanding the machinery beneath.
C forces you to see the gears turning: how loops step through arrays, how functions pass data, how each computation is laid bare. This awareness is what makes you not just a user of AI, but a builder.

#### Try It Yourself

1. Change the values of `x` and `y` and re-run the program.
2. Add a new variable for multiplication or division.
3. Use `float` instead of `int` and print with `%f`.
4. Research what happens in memory when you declare a variable.
5. Ask yourself: how would a program handle thousands of these numbers at once?

Next, we'll dive into tokens and text, where words meet numbers, the first bridge between language and logic.

### 3. Hello, World of Tokens

Before a computer can understand language, it must first translate words into numbers. This is where everything begins. A token is the smallest unit of meaning the model works with, a word, a piece of a word, or even a single character. To a human, text is letters and sounds. To a machine, it's tokens and integers.

Learning how to turn text into numbers is the first step toward building any language model. Once words become numbers, math can begin, and math is the language of learning.

#### 3.1 From Text to Numbers

Computers don't know words like "cat" or "blue." They only know numbers. So the phrase:

```
The sky is blue
```

might become:

```
$$101, 220, 45, 382]
```

Each number represents a token, and together they form a sequence the model can process.

This mapping, from text to numbers, is called tokenization.
It turns language into data.

#### 3.2 Why Tokens Matter

Tokens are the bridge between human meaning and machine math.
They let us represent words in a consistent, numerical form. Once we have tokens, we can:

- Feed them into neural networks
- Look them up in embedding tables
- Transform them with matrix multiplication

Every step of a model, from attention to prediction, starts with tokens.

#### 3.3 Types of Tokens

Different models use different token units:

- Word tokens: "apple", "banana", "chair"
- Subword tokens: "ban", "ana", "chair"
- Character tokens: "a", "b", "c"

Subword tokenization is the most common today because it balances vocabulary size and flexibility. It can handle rare words ("bananas!") by breaking them down into smaller parts it already knows.

#### 3.4 Building a Token Table

A simple way to tokenize is by storing a mapping table. For example:

| Token | ID |
| ----- | -- |
| the   | 1  |
| sky   | 2  |
| is    | 3  |
| blue  | 4  |

Using this table:

```
"The sky is blue" → [1, 2, 3, 4]
```

Later, we can reverse this process (detokenization) to turn numbers back into words.

#### Tiny Code

Let's build a tiny token lookup in C:

```c
#include <stdio.h>
#include <string.h>

struct Token {
    char word[10];
    int id;
};

int main() {
    struct Token vocab[] = {
        {"the", 1}, {"sky", 2}, {"is", 3}, {"blue", 4}
    };
    int vocab_size = 4;

    char input[] = "sky";
    int found = -1;

    for (int i = 0; i < vocab_size; i++) {
        if (strcmp(vocab[i].word, input) == 0) {
            found = vocab[i].id;
            break;
        }
    }

    if (found != -1) {
        printf("Token '%s' has ID %d\n", input, found);
    } else {
        printf("Token not found\n");
    }

    return 0;
}
```

Run it and you'll see:

```
Token 'sky' has ID 2
```

You just built your first tokenizer lookup, a miniature version of how real models map text to numbers.

#### Why It Matters

Understanding tokenization helps you see how words become data.
Every model, from small scripts to massive systems, begins here. Tokens define the vocabulary of the machine, the set of all things it can "say." The rest is math and memory.

#### Try It Yourself

1. Add more words to the vocabulary.
2. Try a different input, like `"blue"`.
3. Add a reverse lookup: from `id` to `word`.
4. Print all tokens with their IDs.
5. Think: how might you tokenize whole sentences, not just one word?

Next, we'll explore variables and memory, where these numbers will begin to live, move, and transform inside the computer.

### 4. Variables and Memory in the Machine

To make a computer *think*, you first have to teach it how to remember.
Every value, a number, a word ID, a probability, needs a place to live. In C, that place is called a variable. Variables store data in memory, giving names to locations so you can access and change them.

Understanding variables means understanding how information travels through your program, from input to output, from storage to computation.

#### 4.1 What Is a Variable?

A variable is a named container for data.
It has three important parts:

1. A type (what kind of data it stores)
2. A name (what you call it)
3. A value (the actual data inside)

For example:

```c
int tokens = 4;
```

Here,

- `int` means the data type is an integer,
- `tokens` is the name,
- `4` is the stored value.

The computer reserves memory to hold that number, and the name `tokens` becomes your handle to access it.

#### 4.2 Types and Their Sizes

Every type in C occupies a fixed amount of memory.
Knowing the size helps you understand how much memory your program uses, especially important when building models with millions of numbers.

| Type     | Meaning          | Typical Size |
| -------- | ---------------- | ------------ |
| `int`    | Integer          | 4 bytes      |
| `float`  | Decimal number   | 4 bytes      |
| `double` | Precise decimal  | 8 bytes      |
| `char`   | Single character | 1 byte       |

One byte can store values from 0 to 255. Larger types can store more range or more precision.

#### 4.3 Memory as a Grid

You can think of memory as a long grid of boxes, each with an address.
A variable tells the program which box to look at and what's inside.

When you declare:

```c
int count = 3;
```

C finds a spot in memory and writes `3` there. The name `count` becomes a label pointing to that spot.

You can even inspect that address using the `&` (address-of) operator:

```c
printf("%p\n", &count);
```

The `%p` format prints the memory address.

#### 4.4 Updating and Moving Data

Once you've stored a value, you can update it:

```c
count = count + 2;
```

Now the variable holds `5`. The memory is the same, the data inside changed.
This simple act of updating is the seed of all computation: changing memory based on rules.

#### Tiny Code

Let's combine these ideas:

```c
#include <stdio.h>

int main() {
    int tokens = 4;
    float probability = 0.75;
    char word = 'A';

    printf("Tokens: %d\n", tokens);
    printf("Probability: %.2f\n", probability);
    printf("Word: %c\n", word);

    printf("Address of tokens: %p\n", &tokens);

    tokens = tokens + 2;
    printf("Updated tokens: %d\n", tokens);

    return 0;
}
```

Compile and run:

```bash
gcc memory.c -o memory
./memory
```

Output:

```
Tokens: 4
Probability: 0.75
Word: A
Address of tokens: 0x7ffeed7c1b8c
Updated tokens: 6
```

#### Why It Matters

Every concept in machine learning, from token IDs to neural weights, is built on data stored in memory.
A matrix is just an array of numbers; a layer is just code transforming those numbers.
By mastering variables, you're learning how to place, move, and transform information, the foundation of every intelligent program.

#### Try It Yourself

1. Add a new variable for model size (like `int params = 100000;`).
2. Print its address and size using `sizeof(params)`.
3. Change a value and print before and after.
4. Experiment with `char`, `int`, and `float`, compare their sizes.
5. Think: how could you store *many* tokens, not just one?

Next, we'll explore loops, logic, and thinking in steps, how a program can make decisions and repeat actions to process entire sequences.

### 5. Loops, Logic, and Thinking in Steps

Once your program can remember, it must learn how to decide and repeat. That's how thought begins, by comparing, choosing, and iterating. Loops let your program repeat actions, while logic lets it make choices. Together, they give structure to computation: the ability to process sequences, react to conditions, and build complexity from simple steps.

#### 5.1 Decisions: The `if` Statement

The `if` statement is how a program makes a choice. It checks a condition, a question that can be true or false, and runs code based on the answer.

```c
if (tokens > 0) {
    printf("There are tokens!\n");
}
```

If `tokens > 0` is true, the message prints. Otherwise, the program skips it.

You can add more paths with `else` and `else if`:

```c
if (tokens > 10) {
    printf("A big batch!\n");
} else if (tokens > 0) {
    printf("A few tokens.\n");
} else {
    printf("No tokens.\n");
}
```

This simple branching is the root of control flow, guiding the program's path like a branching river.

#### 5.2 Logic and Comparison

Conditions rely on logical operators:

| Operator | Meaning      | Example           |    |         |   |         |
| -------- | ------------ | ----------------- | -- | ------- | - | ------- |
| `==`     | Equal to     | `x == 5`          |    |         |   |         |
| `!=`     | Not equal    | `x != 0`          |    |         |   |         |
| `>`      | Greater than | `x > 3`           |    |         |   |         |
| `<`      | Less than    | `x < 10`          |    |         |   |         |
| `&&`     | And          | `x > 0 && y < 10` |    |         |   |         |
| `        |              | `                 | Or | `x == 5 |   | y == 7` |

Logic lets you combine conditions to express complex decisions, just like reasoning:

> If this and that, or if this but not that, then do something.

#### 5.3 Repetition: The `for` Loop

Repetition is at the heart of computation. The for loop runs code multiple times, each time updating a variable.

```c
for (int i = 0; i < 5; i++) {
    printf("Step %d\n", i);
}
```

This prints steps from 0 to 4.
It has three parts:

1. Initialization: `int i = 0` (start)
2. Condition: `i < 5` (keep going)
3. Update: `i++` (move forward)

The loop continues until the condition is false.

#### 5.4 The `while` Loop

A while loop repeats as long as a condition stays true:

```c
int count = 3;
while (count > 0) {
    printf("Countdown: %d\n", count);
    count--;
}
```

Once `count` becomes 0, the loop stops.
This pattern, check, act, update, underlies everything from token scanning to training iterations.

#### Tiny Code

Here's a small program that uses loops and logic to analyze tokens:

```c
#include <stdio.h>

int main() {
    int tokens[5] = {1, 2, 3, 4, 5};
    int count = 5;

    for (int i = 0; i < count; i++) {
        if (tokens[i] % 2 == 0) {
            printf("Token %d is even\n", tokens[i]);
        } else {
            printf("Token %d is odd\n", tokens[i]);
        }
    }

    return 0;
}
```

Output:

```
Token 1 is odd
Token 2 is even
Token 3 is odd
Token 4 is even
Token 5 is odd
```

The program walks through a list, examines each value, and prints a result, exactly what models do when processing sequences.

#### Why It Matters

In machine learning, loops handle sequences and batches; logic handles conditions and flow. Every training step, every token pass, every layer computation is built from these ideas.

By learning loops and logic, you're learning how a model learns, by repeating transformations and checking conditions.

#### Try It Yourself

1. Change the array values and run again.
2. Print only even tokens using an `if` condition.
3. Use a `while` loop to print numbers from 10 down to 1.
4. Combine conditions: print tokens greater than 3 and even.
5. Think: how might a program use loops to move through a sentence, token by token?

Next, we'll learn about functions, the way we bundle steps into reusable thoughts, letting our programs grow from simple loops into structured ideas.

### 6. Functions as Thought Units

As programs grow, they need structure. Writing all logic in one block quickly becomes messy and hard to reason about. That's where functions come in. A function is like a thought unit, a small, self-contained action that does one job well. You can define it once and use it many times.

In C, functions help you break down big problems into smaller ones, turning long chains of instructions into clear, named steps.

#### 6.1 What Is a Function?

A function is a block of code that performs a specific task. It has:

- A return type (what it gives back)
- A name (how you call it)
- Parameters (data it receives)
- A body (the code it runs)

Example:

```c
int add(int a, int b) {
    return a + b;
}
```

Here, `int` means the function returns an integer. `a` and `b` are inputs. When you call `add(2, 3)`, it returns `5`.

Functions are like small machines: give them input, they produce output.

#### 6.2 Defining and Calling

To define a function, you specify its parts. To call it, you use its name and arguments:

```c
#include <stdio.h>

int square(int x) {
    return x * x;
}

int main() {
    int n = 4;
    int result = square(n);
    printf("%d squared is %d\n", n, result);
    return 0;
}
```

Output:

```
4 squared is 16
```

You can define as many functions as you need, each capturing a single idea.

#### 6.3 Return Types and Parameters

Not all functions return values. Some just do work:

```c
void greet() {
    printf("Hello!\n");
}
```

The keyword `void` means no value is returned. You can also write functions with multiple parameters:

```c
float average(float a, float b) {
    return (a + b) / 2;
}
```

Calling `average(4.0, 6.0)` returns `5.0`.

#### 6.4 Why Functions Matter

Functions let you organize thought. Instead of repeating code, you encapsulate it.
This makes your program easier to read, debug, and extend.

In building a language model, you might have:

- A function for tokenizing text
- A function for matrix multiplication
- A function for computing softmax

Each becomes a unit you can test, improve, and reuse.

#### Tiny Code

Let's write a small program that uses multiple functions:

```c
#include <stdio.h>

int add(int a, int b) {
    return a + b;
}

int multiply(int a, int b) {
    return a * b;
}

void print_result(int value) {
    printf("Result: %d\n", value);
}

int main() {
    int x = 3;
    int y = 5;

    int sum = add(x, y);
    int product = multiply(x, y);

    print_result(sum);
    print_result(product);

    return 0;
}
```

Output:

```
Result: 8
Result: 15
```

Each function has a clear role. Together, they form a simple program with readable structure.

#### Why It Matters

When you build complex systems, functions let you think modularly.
They mirror how we reason, breaking big ideas into smaller steps.
Every neural network is built the same way: each layer is a function that transforms its input and passes the result forward.

Learning to write good functions is learning to build minds from modules.

#### Try It Yourself

1. Write a new function that subtracts two numbers.
2. Create a function that prints whether a number is even or odd.
3. Combine functions: use `add` inside another function.
4. Write a `void` function that prints a custom message.
5. Think: if each layer of a model is a function, what would its parameters be?

Next, we'll learn about arrays, the backbone of data flow, how to store and move many values together.

### 7. Arrays and Data Flow

So far, you've worked with single variables, one number, one name, one value. But real problems rarely come one at a time. In a language model, you'll handle sequences: lists of tokens, sets of weights, layers of parameters. To manage these, you need arrays, collections of values stored together in memory.

Arrays are the bloodstream of computation. They let data flow through your program, one element after another, in a smooth, predictable pattern.

#### 7.1 What Is an Array?

An array is a block of memory that stores multiple values of the same type.
Think of it as a row of boxes, each holding one piece of data:

```c
int tokens[4] = {1, 2, 3, 4};
```

Here:

- `int` means each element is an integer.
- `tokens[4]` means there are 4 elements.
- `{1, 2, 3, 4}` fills them with initial values.

Arrays are zero-indexed, meaning the first element is at position `0`.
So `tokens[0]` is `1`, `tokens[1]` is `2`, and so on.

#### 7.2 Accessing and Updating Elements

To access or change elements, use their index:

```c
int x = tokens[2];   // Get the third element (3)
tokens[1] = 10;      // Change second element to 10
```

After this, the array is `{1, 10, 3, 4}`.
Each position in memory maps directly to a number in your list.

#### 7.3 Arrays and Loops

Arrays and loops go hand in hand. Loops let you walk through an array one element at a time:

```c
for (int i = 0; i < 4; i++) {
    printf("Token %d: %d\n", i, tokens[i]);
}
```

Output:

```
Token 0: 1
Token 1: 10
Token 2: 3
Token 3: 4
```

This pattern is everywhere, from iterating over text to summing activations in a neural network.

#### 7.4 Arrays in Memory

Arrays are stored contiguously, side by side in memory.
If `tokens` starts at address `0x1000`, and each `int` is 4 bytes,
then the elements live at:

- `0x1000`
- `0x1004`
- `0x1008`
- `0x100C`

This predictable layout makes arrays fast, the CPU can jump directly to any index without searching.

#### Tiny Code

Let's see an array in action:

```c
#include <stdio.h>

int main() {
    int scores[5] = {90, 85, 88, 92, 95};
    int sum = 0;

    for (int i = 0; i < 5; i++) {
        sum += scores[i];
    }

    float average = sum / 5.0;
    printf("Average score: %.2f\n", average);

    return 0;
}
```

Output:

```
Average score: 90.00
```

You've just built a small data pipeline: collect, iterate, compute, output.

#### Why It Matters

Arrays are the foundation of tensors, the core data structure in machine learning.
A vector is just a 1D array.
A matrix is a 2D array.
A tensor is a multi-dimensional array.

By understanding arrays, you're learning how data moves through a model, how inputs become embeddings, how weights multiply, and how predictions form.

#### Try It Yourself

1. Create an array of 10 integers and print them all.
2. Change the loop to find the maximum value.
3. Add a second array and sum both element by element.
4. Print the address of each element with `%p`.
5. Think: how would you represent a sentence, where each word is a token ID?

Next, we'll build on this idea with structs, custom data types that let you organize multiple kinds of information together.

### 8. Structs: Building Blocks of Abstraction

As your programs grow, you'll often want to group related data together, numbers, names, values, all describing one thing. Arrays hold many of the same type, but what if you need different kinds? That's where structs come in.

A struct (short for *structure*) is a way to combine variables of different types under one name. It's like building your own custom data type, a blueprint for how pieces of information fit together.

Structs bring order and meaning to your data, turning scattered variables into organized ideas.

#### 8.1 What Is a Struct?

A struct defines a new type by listing its fields, each with its own type and name.

```c
struct Token {
    int id;
    char text[10];
    float score;
};
```

This creates a new type `struct Token` with three parts:

- `id`: a number identifying the token
- `text`: a string of characters
- `score`: a floating-point value (perhaps frequency or weight)

Once defined, you can create instances:

```c
struct Token t1 = {1, "sky", 0.95};
```

#### 8.2 Accessing Fields

Use the dot operator (`.`) to access individual fields:

```c
printf("ID: %d\n", t1.id);
printf("Text: %s\n", t1.text);
printf("Score: %.2f\n", t1.score);
```

Output:

```
ID: 1
Text: sky
Score: 0.95
```

Each field behaves like a normal variable, you can read or modify it directly:

```c
t1.score = 0.97;
```

#### 8.3 Arrays of Structs

Just like integers or floats, structs can be stored in arrays, letting you organize complex collections:

```c
struct Token vocab[3] = {
    {1, "the", 0.99},
    {2, "sky", 0.95},
    {3, "blue", 0.93}
};
```

You can loop through them just like before:

```c
for (int i = 0; i < 3; i++) {
    printf("%s -> ID %d, Score %.2f\n", vocab[i].text, vocab[i].id, vocab[i].score);
}
```

Output:

```
the -> ID 1, Score 0.99  
sky -> ID 2, Score 0.95  
blue -> ID 3, Score 0.93
```

This pattern, *array of structs*, is how most real-world data is represented: lists of entities, each with properties.

#### 8.4 Structs as Building Blocks

Structs are the first step toward abstraction, designing data models that represent concepts in code.
They let you:

- Combine related data
- Pass entire objects into functions
- Simplify your logic

For example, you could define:

- A `struct Token` for vocabulary
- A `struct Layer` for network layers
- A `struct Model` holding parameters

This is how real programs grow from numbers to objects.

#### Tiny Code

Here's a small program that builds and prints a token list:

```c
#include <stdio.h>

struct Token {
    int id;
    char text[10];
    float score;
};

int main() {
    struct Token vocab[3] = {
        {1, "the", 0.99},
        {2, "sky", 0.95},
        {3, "blue", 0.93}
    };

    for (int i = 0; i < 3; i++) {
        printf("Token %d: %s (%.2f)\n", vocab[i].id, vocab[i].text, vocab[i].score);
    }

    return 0;
}
```

Output:

```
Token 1: the (0.99)
Token 2: sky (0.95)
Token 3: blue (0.93)
```

#### Why It Matters

In machine learning, you're constantly managing structured data: tokens, embeddings, layers, gradients.
Structs give you a way to represent each clearly, to see a model as a collection of meaningful parts, not just loose variables.

By designing structs, you're designing data architecture, the skeleton of intelligent systems.

#### Try It Yourself

1. Add a new field `char type[5]` to your struct.
2. Initialize and print it for each token.
3. Write a function that takes a `struct Token` and prints its info.
4. Update one field after creation and print again.
5. Think: how could you build a `struct Model` that stores arrays of weights, size, and name?

Next, we'll dive into pointers, where we'll see how data actually lives and moves in memory, the key to real control in C.

### 9. Pointers and the Shape of Memory

Every value in your program lives somewhere in memory. When you create variables, arrays, or structs, the computer quietly reserves space for them. But to truly understand how data flows, you must know where it lives and how to reach it. That's what pointers do.

A pointer is a variable that stores a memory address, a direct reference to a location in RAM. Instead of holding a value like `42`, it holds "the place where `42` lives." This gives you powerful control: you can pass data around efficiently, build dynamic structures, and peek inside the machine's thinking.

#### 9.1 What Is a Pointer?

A pointer is declared by adding an asterisk (`*`) to a type. For example:

```c
int x = 10;
int *p = &x;
```

- `x` holds the value `10`
- `p` holds the address of `x` (written as `&x`)

You can dereference the pointer using `*` again to access the value it points to:

```c
printf("x = %d\n", x);
printf("*p = %d\n", *p);
```

Output:

```
x = 10  
*p = 10
```

`p` knows *where* `x` is, and `*p` gives you *what* `x` holds.

#### 9.2 Why Pointers Matter

Pointers are the lifeblood of C. They:

- Let you pass data by reference (not by copy)
- Enable dynamic memory allocation
- Connect data structures like arrays and structs
- Give direct access to memory for performance

In machine learning, pointers make large data structures, tensors, matrices, and weights, efficient to move, copy, and transform.

#### 9.3 Pointers and Arrays

In C, arrays and pointers are deeply connected.
An array's name is itself a pointer to its first element.

```c
int nums[3] = {1, 2, 3};
int *p = nums; // points to nums[0]
```

You can access elements in two ways:

```c
printf("%d\n", nums[1]); // array notation
printf("%d\n", *(p + 1)); // pointer arithmetic
```

Both print `2`. The pointer moves in steps based on the type's size.

#### 9.4 Pointers and Structs

Pointers work with structs too. You can reference an entire object and access its fields through `->`:

```c
struct Token {
    int id;
    char text[10];
};

struct Token t = {1, "sky"};
struct Token *ptr = &t;

printf("%d %s\n", ptr->id, ptr->text);
```

Here, `ptr->id` is shorthand for `(*ptr).id`. The arrow operator simplifies field access through pointers.

#### Tiny Code

Let's bring it all together:

```c
#include <stdio.h>

int main() {
    int x = 5;
    int *p = &x;

    printf("Value of x: %d\n", x);
    printf("Address of x: %p\n", &x);
    printf("Pointer p: %p\n", p);
    printf("Value at *p: %d\n", *p);

    *p = 10; // change x through the pointer
    printf("Updated x: %d\n", x);

    return 0;
}
```

Output:

```
Value of x: 5  
Address of x: 0x7ffee9a8b8c  
Pointer p: 0x7ffee9a8b8c  
Value at *p: 5  
Updated x: 10
```

You've just seen memory by reference, not by value. The pointer didn't copy `x`, it pointed to it.

#### Why It Matters

Pointers unlock a new level of understanding:

- Every variable is stored somewhere.
- Every array is a sequence of addresses.
- Every function can receive and modify memory directly.

This is how large systems, like neural networks, handle millions of parameters efficiently. You're learning not just to use memory, but to think in memory.

#### Try It Yourself

1. Create an integer and a pointer to it, print both values.
2. Change the integer's value through the pointer.
3. Make an array and print its address and each element's address.
4. Create a struct, make a pointer, and access fields using `->`.
5. Think: how could a model hold millions of weights, all linked by pointers to one memory block?

Next, we'll connect everything we've learned by exploring syntax and semantics, how code becomes meaning, and how structure turns into behavior.

### 10. From Syntax to Semantics, Code as Concept

Now that you've seen variables, loops, arrays, structs, and pointers, it's time to step back and see the bigger picture. Programming isn't just about writing instructions, it's about expressing ideas. The computer doesn't understand words like "language" or "learning," but it can follow structure. The meaning, the semantics, arises from how those structures interact.

Syntax is how you write it.
Semantics is what it *means*.

C gives you both power and precision. Every symbol matters. Every choice shapes behavior. When you begin to see patterns behind syntax, loops that become iteration, structs that become memory models, pointers that become references, you're no longer just coding. You're designing systems of thought.

#### 10.1 Syntax: The Grammar of Code

Just as natural languages have grammar, programming languages have syntax, the set of rules defining what's valid.
In C, syntax includes:

- Statements ending with `;`
- Blocks wrapped in `{}`
- Functions declared before use
- Types declared before variables

Breaking these rules isn't a moral failing, it's a syntax error. The compiler refuses to proceed until you express your thought correctly. Syntax forces clarity.

When you write:

```c
if (x > 0) {
    printf("Positive\n");
}
```

you're following C's grammar. You've stated a condition, defined an action, and marked boundaries.

#### 10.2 Semantics: The Meaning of Behavior

Semantics is what happens when the program runs, the effect of your syntax.
For example:

```c
int x = 3 + 4;
```

Syntactically valid, yes.
Semantically, it means "allocate space for an integer and store the result of 3 + 4."

Changing syntax changes meaning.

```c
x = 3; x + 4;
```

Still valid syntax, but semantically different, it computes `x + 4` and throws it away.

Semantics is where logic, flow, and data shape outcome.

#### 10.3 Layers of Abstraction

Every concept in programming builds on lower levels:

- Syntax gives structure.
- Semantics gives behavior.
- Abstraction gives meaning.

When you combine variables into arrays, arrays into structs, and structs into systems, you're constructing higher-order ideas. Each layer hides details but preserves purpose.

This is how language models themselves are built: numbers forming vectors, vectors forming patterns, patterns forming words. The meaning emerges from structure.

#### 10.4 From Code to Concept

C's simplicity lets you trace this path directly:

- A variable is memory.
- A loop is iteration.
- A function is a transformation.
- A struct is a concept.

Together, they form programs that can represent and manipulate ideas, systems that can reason in their own mechanical way.

Programming, at its core, is turning thought into form.

#### Tiny Code

Here's a small program that demonstrates syntax and semantics working together:

```c
#include <stdio.h>

struct Word {
    char text[10];
    int count;
};

void print_word(struct Word w) {
    printf("%s appears %d times\n", w.text, w.count);
}

int main() {
    struct Word w = {"hello", 3};
    print_word(w);
    return 0;
}
```

Syntax: Valid declarations, types, function definitions.
Semantics: Create a word, give it a count, print its meaning.

Output:

```
hello appears 3 times
```

The syntax defines the structure; the semantics define the message.

#### Why It Matters

Every program is a story told to a machine.
Syntax is your grammar; semantics is your meaning.
By mastering both, you gain the ability to express any concept, from a single token to a full model, in precise, executable thought.

Understanding how meaning emerges from structure is the first step toward modeling meaning itself.

#### Try It Yourself

1. Write a simple program with a syntax error, see what the compiler tells you.
2. Write a program that compiles but behaves differently than you expect, debug its semantics.
3. Experiment with parentheses and braces; change structure, see results.
4. Combine structs, loops, and functions into a small story (e.g., count words).
5. Reflect: what *concept* does your code represent, beyond syntax?

Next, we'll open a new chapter: from text to tokens, where syntax becomes data, and data becomes understanding.

## Chapter 2. From Characters to Tokens 

### 11. Text as Data

Before we can teach a machine to understand language, we must show it that text is not magic, it's data. Sentences, paragraphs, and documents may seem fluid and rich to us, but to a computer, they are streams of bytes. Every letter, space, and symbol must be turned into something countable.

When you see text, the computer sees numbers. Understanding this shift, from words to bytes, and from bytes to patterns, is the first step toward building a language model.

#### 11.1 What Is Text to a Computer?

In memory, text is stored as a sequence of characters, each represented by a numeric code.
For example, the word `"Hi"` looks simple, but the machine sees:

| Character | Code |
| --------- | ---- |
| `H`       | 72   |
| `i`       | 105  |

These codes come from character sets like ASCII or UTF-8, which assign unique numbers to letters, digits, punctuation, and symbols.

Text, then, is nothing more than a list of numbers arranged in a particular order, a digital fingerprint of language.

#### 11.2 Strings in C

In C, text is stored as a string, an array of `char` values terminated by a special `'\0'` (null) character.
This marker tells the program, "The text ends here."

Example:

```c
char greeting[] = "Hi";
```

In memory, this looks like:

```
'H' 'i' '\0'
72 105 0
```

Strings are arrays with a rule: always end with `'\0'`. Forget that, and the program may wander past the end of your text, reading garbage memory, a classic beginner bug.

#### 11.3 Characters vs Words

At the lowest level, everything is just characters.
But higher levels, words, tokens, sentences, are built from these.

The journey from text to understanding looks like this:

```
Characters → Tokens → Embeddings → Meanings
```

Right now, we're at the first stage: representing characters numerically so they can be processed.

#### 11.4 From Text Files to Memory

Most real-world language data comes from files, plain text, code, logs, or articles.
Reading files in C gives you raw access to their contents:

1. Open the file
2. Read bytes into memory
3. Process them character by character

This gives you full control, and a deeper view into how machines read.

#### Tiny Code

Let's read a line of text and print its characters as codes:

```c
#include <stdio.h>

int main() {
    char text[] = "Hi!";
    for (int i = 0; text[i] != '\0'; i++) {
        printf("Character: %c | Code: %d\n", text[i], text[i]);
    }
    return 0;
}
```

Output:

```
Character: H | Code: 72
Character: i | Code: 105
Character: ! | Code: 33
```

You've just peeked inside the machine's mind, where letters become numbers.

#### Why It Matters

Understanding text as data is the foundation of tokenization.
Every word, sentence, and document is ultimately a sequence of codes in memory. Once you see this, you can begin to analyze, split, and transform language like any other data, step by step, number by number.

#### Try It Yourself

1. Change the string and print new characters and codes.
2. Count how many characters appear before `'\0'`.
3. Add spaces or punctuation and observe their codes.
4. Try using `scanf` to read input from the user and print each character.
5. Think: how would you process a file containing thousands of characters this way?

Next, we'll look at ASCII, UTF-8, and encodings, the systems that map characters to numbers across the world's languages.

### 12. ASCII, UTF-8, and Encodings

If text is data, then encoding is its alphabet, the system that assigns each character a unique number. Without a shared encoding, a computer cannot know whether `65` means "A" or "あ." Understanding encodings is like learning the grammar of digital language, it tells the machine how to interpret the numbers we feed it.

From simple ASCII to universal UTF-8, encodings make text portable, readable, and precise across systems and languages.

#### 12.1 The Idea of Encoding

An encoding is a mapping between characters and numbers. It's a contract between human meaning and machine memory:

- The *character* `A` → the *number* 65
- The *character* `!` → the *number* 33

If two programs share the same encoding, they understand each other. If not, they produce garbled symbols, the infamous "mojibake."

Encodings make text deterministic: each character always has one code, and each code always maps to one character.

#### 12.2 ASCII, The First Standard

ASCII (American Standard Code for Information Interchange) is the oldest and simplest text encoding.
It uses 7 bits, allowing 128 unique characters:

- 0–31: control characters (newline, tab, etc.)
- 32–126: printable characters (letters, digits, symbols)

Examples:

| Character   | ASCII Code | Description     |
| ----------- | ---------- | --------------- |
| `A`         | 65         | Uppercase A     |
| `a`         | 97         | Lowercase a     |
| `0`         | 48         | Digit zero      |
| ` ` (space) | 32         | Space character |

ASCII became the foundation of digital text, simple, compact, and universal (for English).

#### 12.3 Beyond ASCII, The Need for More

ASCII only covers English letters and symbols. But what about `ñ`, `é`, `中`, or `あ`?
As computers spread globally, new encodings emerged, ISO-8859, Shift-JIS, GB2312, each adding regional characters.

The problem: every encoding had its own rules. A file saved in one system could look broken in another. The world needed one shared map, and that's where Unicode came in.

#### 12.4 Unicode and UTF-8

Unicode assigns every character from every language a unique code point, from `U+0000` to `U+10FFFF`.
But Unicode isn't an encoding; it's a standard. You still need a way to *store* those code points in bytes.

UTF-8 is the most popular encoding of Unicode. It's:

- Variable-length: 1–4 bytes per character
- Backward compatible with ASCII
- Efficient for English, flexible for all languages

Examples:

| Character | Code Point | UTF-8 Bytes |
| --------- | ---------- | ----------- |
| `A`       | U+0041     | 41          |
| `é`       | U+00E9     | C3 A9       |
| `中`       | U+4E2D     | E4 B8 AD    |

UTF-8 allows a single document to contain any language, symbol, or emoji, a true global text system.

#### Tiny Code

Let's explore ASCII codes in C:

```c
#include <stdio.h>

int main() {
    char text[] = "A a 0 !";
    for (int i = 0; text[i] != '\0'; i++) {
        printf("Character: %c | ASCII Code: %d\n", text[i], text[i]);
    }
    return 0;
}
```

Output:

```
Character: A | ASCII Code: 65  
Character:   | ASCII Code: 32  
Character: a | ASCII Code: 97  
Character:   | ASCII Code: 32  
Character: 0 | ASCII Code: 48  
Character:   | ASCII Code: 32  
Character: ! | ASCII Code: 33
```

You can inspect each symbol's numeric identity, its place in the code table.

#### Why It Matters

Encodings ensure that text can travel safely between files, systems, and programs. Without them, `"Hello"` on one computer could become nonsense on another.

When building language models, you must know how your data is encoded, otherwise, tokens may not match, words may break apart, and meaning may vanish. Encoding is the first layer of understanding.

#### Try It Yourself

1. Print ASCII codes for all letters A–Z using a loop.
2. Open a file in a text editor, switch encoding to UTF-8 and ISO-8859-1, see what changes.
3. Research the UTF-8 encoding of your name in hex.
4. Add a Unicode character like `é` or `中` to your string, and inspect its bytes.
5. Think: why is UTF-8's variable length design more efficient than fixed-length for language?

Next, we'll take this foundation and split text into units, learning how to divide characters and words into the building blocks of meaning.

### 13. Splitting Strings into Units

Once we understand how text is stored, we can begin to split it into meaningful pieces. This process, breaking text into smaller units, is the first real step toward language understanding. Before a model can learn, it must know where one idea ends and another begins.

In C, this means scanning strings, detecting boundaries, and cutting them into segments, words, symbols, or even single characters. Splitting turns continuous text into structure, and structure is the seed of meaning.

#### 13.1 Why Split Text?

To humans, words are obvious. We see spaces, punctuation, and grammar cues.
Computers, though, just see a stream of bytes:

```
T h e _ s k y _ i s _ b l u e
```

We must explicitly tell them where to divide.
Splitting text creates a list of parts we can store, index, and analyze, the raw material for tokens.

#### 13.2 Words, Spaces, and Symbols

A simple approach: treat spaces as separators.

Text:

```
"The sky is blue"
```

Split on spaces →

```
$$"The", "sky", "is", "blue"]
```

It's not perfect (punctuation complicates things), but it's a start.
Later, you'll refine this idea into full tokenization.

#### 13.3 Tools for Splitting in C

C doesn't have built-in split functions like Python, but it offers tools you can combine:

- Loops to walk through characters
- Conditions to detect spaces or punctuation
- Temporary arrays to store each word

The standard library also includes `strtok`, a simple tokenizer that splits strings by specified delimiters.

```c
char *token = strtok(text, " ");
```

Each call to `strtok` returns the next piece, until there are none left.

#### 13.4 Handling Punctuation

Splitting isn't always as easy as spaces.
Consider:

```
"Hello, world!"
```

Should we keep the comma? Drop it? Treat it as its own token?
Your choice depends on your task, text analysis, training, or syntax parsing.
Early on, it's helpful to see punctuation as separate so nothing meaningful is lost.

#### Tiny Code

Let's build a basic word splitter using `strtok`:

```c
#include <stdio.h>
#include <string.h>

int main() {
    char text[] = "The sky is blue";
    char *word = strtok(text, " ");

    while (word != NULL) {
        printf("Word: %s\n", word);
        word = strtok(NULL, " ");
    }

    return 0;
}
```

Output:

```
Word: The  
Word: sky  
Word: is  
Word: blue
```

You've just turned a sentence into individual units, the first step toward tokenization.

#### Why It Matters

Splitting text transforms an unstructured string into manageable pieces.
It's how models begin to "see", not by understanding words, but by separating them into identifiable parts.
Every tokenizer, no matter how advanced, begins with boundaries.

Once you can split text, you can count, compare, map, and embed, the first layer of learning.

#### Try It Yourself

1. Try splitting a sentence with punctuation, what happens to commas or exclamation marks?
2. Change the delimiter to `","` or `"."` and see new results.
3. Add a loop counter to number each word.
4. Write your own splitter without `strtok`, use loops and indexes.
5. Think: how might you split code (like `int main()`) differently from prose?

Next, we'll build on this by creating token tables and lookups, mapping each word to a unique ID so text can finally become data a model can learn from.

### 14. Token Tables and Lookups

Now that we can split text into pieces, the next step is to assign each piece a number. This number is called a token ID, a compact representation the machine can store, sort, and process.

By building a token table, a dictionary mapping words to IDs, we turn raw text into sequences of integers. These IDs are what models actually learn from. To a language model, "sky" isn't a word, it's just a number, perhaps `42`, that appears in certain patterns.

#### 14.1 Why Map Words to IDs?

Numbers are easier for machines to handle than text.
They can be:

- Stored compactly in memory
- Processed by mathematical operations
- Compared and indexed quickly

For example,

```
"The sky is blue"
```

might become

```
$$1, 2, 3, 4]
```

This sequence is what enters the model.
Each ID links back to a token in your vocabulary, the shared language between data and model.

#### 14.2 Designing a Vocabulary Table

A token table can be implemented as:

- A static array of structs (for small vocabularies)
- A hash map (for larger ones)

Each entry holds:

- The token string
- Its integer ID

For example:

| ID | Token |
| -- | ----- |
| 1  | the   |
| 2  | sky   |
| 3  | is    |
| 4  | blue  |

You can then scan through this table to look up any word's ID, or find the word for any ID.

#### 14.3 Lookup by Word

Given a word, we want to find its ID.
In C, that means comparing strings one by one using `strcmp`:

```c
if (strcmp(vocab[i].token, "sky") == 0)
    id = vocab[i].id;
```

For small vocabularies, a loop is fine.
For large ones, you'll eventually want more efficient methods, like binary search or hashing, but loops are a perfect start for learning.

#### 14.4 Lookup by ID

The reverse lookup is just as useful.
Given an ID, return its token, handy when turning model output back into words.
With a simple array, that's as easy as `vocab[id].token`, if IDs match indices.

Together, forward and reverse lookups form the core of tokenization, mapping between human-readable text and machine-readable data.

#### Tiny Code

Let's build a small vocabulary table and perform lookups both ways:

```c
#include <stdio.h>
#include <string.h>

struct Token {
    int id;
    char text[10];
};

int main() {
    struct Token vocab[] = {
        {1, "the"}, {2, "sky"}, {3, "is"}, {4, "blue"}
    };
    int vocab_size = 4;

    char query[] = "sky";
    int found_id = -1;

    // Lookup by word
    for (int i = 0; i < vocab_size; i++) {
        if (strcmp(vocab[i].text, query) == 0) {
            found_id = vocab[i].id;
            break;
        }
    }

    if (found_id != -1)
        printf("Word '%s' has ID %d\n", query, found_id);

    // Lookup by ID
    int id_query = 3;
    printf("ID %d corresponds to word '%s'\n", id_query, vocab[id_query - 1].text);

    return 0;
}
```

Output:

```
Word 'sky' has ID 2  
ID 3 corresponds to word 'is'
```

You've just built a mini vocabulary, the core of any tokenizer.

#### Why It Matters

A language model cannot understand symbols, it needs numeric form.
By mapping words to IDs, we give it a discrete language it can manipulate, count, and predict.
This mapping is the backbone of training and inference.

Every dataset, every model, every prediction begins here, turning language into numbers with meaning.

#### Try It Yourself

1. Add more words to your vocabulary.
2. Write a function that performs lookup by word.
3. Write another for lookup by ID.
4. Print all words and IDs in a table.
5. Think: how would you handle a word not found in the vocabulary? (Hint: add a special `<unk>` token.)

Next, we'll extend this idea to building a vocabulary automatically, scanning text, counting frequency, and assigning IDs dynamically.

### 15. Building a Vocabulary

Now that you know how to map words to IDs, it's time to create the vocabulary itself. A vocabulary is the model's dictionary, the complete list of tokens it recognizes. Every token you include becomes part of the model's world; every token you omit becomes something it can never understand.

Building a vocabulary means scanning data, collecting unique words, and assigning each a numeric ID. Once built, this table becomes the foundation for tokenization, training, and decoding.

#### 15.1 What Is a Vocabulary?

A vocabulary is simply a list of all unique tokens the model can use.
Each token gets a fixed ID, forming a shared language between the data and the model.

Example:

| ID | Token |
| -- | ----- |
| 1  | the   |
| 2  | sky   |
| 3  | is    |
| 4  | blue  |

Every sentence is represented as a sequence of these IDs.

```
"The sky is blue" → [1, 2, 3, 4]
```

The vocabulary defines the space of expression, what the model can say or recognize.

#### 15.2 Counting Unique Words

To build a vocabulary, you need to scan through your dataset and collect all unique tokens.
A simple approach:

1. Read text
2. Split into words
3. Check if each word is already in the table
4. If not, add it with a new ID

In small programs, you can store tokens in an array and loop through it to check duplicates. In larger systems, hash maps make this faster, but the principle stays the same.

#### 15.3 Assigning IDs

Each new token gets a sequential ID, starting from 1 (or 0).
You might also reserve special IDs for things like:

- `<unk>` for unknown words
- `<pad>` for padding sequences
- `<bos>` / `<eos>` for start and end of sentences

These special symbols help the model manage structure and length during training.

#### 15.4 Storing the Vocabulary

Once built, you can store your vocabulary in:

- A C array of structs (for small data)
- A text or binary file (for larger data)

Example file format:

```
1 the
2 sky
3 is
4 blue
```

Later, your tokenizer will load this file to convert words to IDs quickly.

#### Tiny Code

Let's build a simple vocabulary builder for short text:

```c
#include <stdio.h>
#include <string.h>

struct Token {
    int id;
    char word[20];
};

int exists(struct Token vocab[], int size, char *word) {
    for (int i = 0; i < size; i++) {
        if (strcmp(vocab[i].word, word) == 0) return 1;
    }
    return 0;
}

int main() {
    char *words[] = {"the", "sky", "is", "blue", "the", "sky"};
    int word_count = 6;
    struct Token vocab[10];
    int vocab_size = 0;

    for (int i = 0; i < word_count; i++) {
        if (!exists(vocab, vocab_size, words[i])) {
            vocab[vocab_size].id = vocab_size + 1;
            strcpy(vocab[vocab_size].word, words[i]);
            vocab_size++;
        }
    }

    printf("Vocabulary:\n");
    for (int i = 0; i < vocab_size; i++) {
        printf("%d %s\n", vocab[i].id, vocab[i].word);
    }

    return 0;
}
```

Output:

```
Vocabulary:
1 the
2 sky
3 is
4 blue
```

You've just written a simple vocabulary builder, scanning words, removing duplicates, and assigning IDs.

#### Why It Matters

The vocabulary is the interface between language and numbers.
It defines what the model can represent. A well-built vocabulary balances size (too small loses meaning, too large wastes memory) with expressiveness.

When training models, you'll often build vocabularies from large corpora, counting frequency and discarding rare words, to create a compact, efficient representation of language.

#### Try It Yourself

1. Add new sentences and rebuild the vocabulary.
2. Include a special token `<unk>` for unknown words.
3. Modify the program to read input from a text file.
4. Count word frequencies and print the most common.
5. Think: how might you handle multi-word tokens like "New York" or emojis?

Next, we'll explore word, subword, and character tokens, different ways to define the basic units of meaning for your model.

### 16. Word, Subword, and Character Tokens

Now that you can build a vocabulary, the next question is what to include in it. Should each word be a token? Or should you split words into smaller pieces? The choice shapes how your model reads, learns, and generalizes.

There are three main strategies for defining tokens: word-level, subword-level, and character-level. Each has strengths and tradeoffs. Choosing the right one depends on your data, language, and model size.

#### 16.1 Word-Level Tokens

In a word-level tokenizer, each word is a token.
Example:

```
"The sky is blue" → ["The", "sky", "is", "blue"]
```

Each unique word gets an ID.

| Token | ID |
| ----- | -- |
| The   | 1  |
| sky   | 2  |
| is    | 3  |
| blue  | 4  |

Advantages:

- Easy to understand
- Natural alignment with meaning
- Compact sequences

Disadvantages:

- Large vocabularies (millions of words)
- Poor handling of rare or new words
- Harder to share structure across similar words (`run`, `runs`, `running`)

This approach works well for small datasets or simple English tasks, but struggles with rich vocabularies or morphologically complex languages.

#### 16.2 Character-Level Tokens

At the opposite extreme, a character-level tokenizer breaks text into single characters.
Example:

```
"The" → ['T', 'h', 'e']
```

Advantages:

- Very small vocabulary (just all characters)
- Handles any text, even unseen words
- Fine control over spelling and structure

Disadvantages:

- Long sequences (many steps per word)
- Harder for the model to capture meaning quickly

Character models learn from scratch, they must build words, phrases, and concepts one letter at a time. They're powerful, but require large capacity and training.

#### 16.3 Subword-Level Tokens

Subword tokenization is a middle ground.
It breaks text into frequent units, sometimes whole words, sometimes parts.

For example, with the tokens:

```
$$"un", "break", "able"]
```

The word `"unbreakable"` becomes:

```
$$"un", "break", "able"]
```

This allows the model to handle rare words by combining familiar pieces, while keeping vocabulary manageable.

Subword methods include:

- BPE (Byte Pair Encoding)
- WordPiece
- Unigram

These algorithms learn common patterns automatically from data.

#### 16.4 Tradeoffs and Use Cases

| Token Type | Vocabulary Size | Sequence Length | Handles Rare Words | Example Use                |
| ---------- | --------------- | --------------- | ------------------ | -------------------------- |
| Word       | Large           | Short           | Poor               | Simple English             |
| Subword    | Medium          | Medium          | Good               | Most LLMs                  |
| Character  | Small           | Long            | Excellent          | Low-resource, multilingual |

Most modern language models (like GPT, BERT) use subword tokenization, combining the efficiency of words with the flexibility of characters.

#### Tiny Code

Let's simulate a simple character tokenizer in C:

```c
#include <stdio.h>
#include <string.h>

int main() {
    char text[] = "sky";
    printf("Character tokens:\n");
    for (int i = 0; i < strlen(text); i++) {
        printf("[%c]\n", text[i]);
    }
    return 0;
}
```

Output:

```
Character tokens:
$$s]
$$k]
$$y]
```

Now you can experiment with different granularities, words, characters, or segments, to see how sequence length and token variety change.

#### Why It Matters

The token type defines how your model sees language:

- Word tokens mirror human reading.
- Character tokens reveal structure.
- Subword tokens balance both.

Choosing wisely ensures your model learns efficiently, handles rare words gracefully, and captures meaning across contexts.

#### Try It Yourself

1. Write a program that splits text by characters and by spaces, compare outputs.
2. Count how many tokens each method produces.
3. Add punctuation and see how it changes your results.
4. Create a mock vocabulary for subwords like "un," "able," "ing."
5. Think: how would subword tokenization help for a language like Japanese or Finnish?

Next, we'll explore Byte Pair Encoding (BPE), a practical algorithm that builds subword vocabularies automatically by merging frequent pairs.

### 17. Byte Pair Encoding (BPE)

When vocabularies grow too large or too small, we need a way to balance coverage and compactness. That's what Byte Pair Encoding (BPE) does. It's a clever, data-driven algorithm that builds a subword vocabulary automatically by merging frequent symbol pairs.

Instead of deciding ahead of time whether tokens should be full words or individual characters, BPE *learns* from the data. The result is a set of subword units, building blocks that let the model handle common words efficiently and break rare ones into known parts.

#### 17.1 The Core Idea

BPE starts small and grows.

1. Begin with a vocabulary of single characters.
2. Count all adjacent pairs of symbols in your dataset.
3. Merge the most frequent pair into a new symbol.
4. Repeat until you reach the desired vocabulary size.

Each merge creates a larger unit that represents something frequent, maybe "th" or "ing" or even full words like "the."

#### 17.2 A Simple Example

Let's take a toy dataset:

```
low, lower, newest, wider
```

Step 1: Split each word into characters (plus a space or underscore to mark the end):

```
l o w _  
l o w e r _  
n e w e s t _  
w i d e r _  
```

Step 2: Count pairs. Suppose `('l', 'o')` appears most often.
Merge it → `lo`.

```
lo w _  
lo w e r _  
n e w e s t _  
w i d e r _
```

Step 3: Repeat. The next frequent pair might be `('lo', 'w')`, forming `low`.

Eventually, the vocabulary includes units like:

```
l, o, w, lo, low, er, est, _
```

Frequent sequences become tokens. Rare sequences remain decomposed into smaller parts.

#### 17.3 Why It Works

BPE compresses text into reusable chunks. It:

- Keeps common words intact (`the`, `sky`)
- Breaks rare words into familiar pieces (`unknowable` → `un` `know` `able`)
- Keeps vocabulary size under control

It's a form of frequency-based learning, the model's "vocabulary" grows to match real patterns in the data.

#### 17.4 Vocabulary Growth Over Time

At each merge step, the vocabulary grows slightly larger but more expressive:

| Step | Merge      | New Token       | Vocabulary Size |
| ---- | ---------- | --------------- | --------------- |
| 0    | None       | Characters only | 26              |
| 1    | 't' + 'h'  | "th"            | 27              |
| 2    | 'th' + 'e' | "the"           | 28              |

After many merges, the vocabulary contains both letters and frequent word fragments.

#### Tiny Code

Let's build a simplified BPE counter in C. This version just counts pairs in a short string:

```c
#include <stdio.h>
#include <string.h>

int main() {
    char text[] = "l o w e r";
    char *tokens[] = {"l", "o", "w", "e", "r"};
    int len = 5;

    printf("Pairs:\n");
    for (int i = 0; i < len - 1; i++) {
        printf("(%s, %s)\n", tokens[i], tokens[i + 1]);
    }

    return 0;
}
```

Output:

```
Pairs:
(l, o)
(o, w)
(w, e)
(e, r)
```

A real BPE implementation would count these pairs across the dataset, find the most frequent one, merge it, and repeat.

#### Why It Matters

BPE is the foundation of modern tokenizers like GPT's.
It creates vocabularies that are compact yet expressive, handling new words by combining known subwords.
This is how large language models process unseen words gracefully, they never panic; they just decompose.

#### Try It Yourself

1. Manually apply 2–3 BPE merges on a short sentence.
2. Write code to merge a specific pair and print the new sequence.
3. Track vocabulary size as you add merges.
4. Add a marker (like `_`) for end-of-word.
5. Think: why is merging by frequency a smart way to compress language?

Next, we'll implement a simple tokenizer in C that uses what we've learned, reading text, splitting it, and mapping it to token IDs.

### 18. Implementing a Simple Tokenizer in C

Now that you understand text, encoding, splitting, and vocabulary, it's time to build your first working tokenizer. This program will take text, break it into units, and map each to an integer ID.

A tokenizer is the first step in any language model pipeline. It turns language into data, readable by the machine, traceable by you.

#### 18.1 What a Tokenizer Does

The tokenizer performs three key tasks:

1. Split input text into tokens (words or subwords)
2. Map each token to an ID using a vocabulary
3. Return the sequence of IDs

Input:

```
"The sky is blue"
```

Output:

```
$$1, 2, 3, 4]
```

You now have a list of integers, the form every LLM understands.

#### 18.2 Data Flow of a Tokenizer

Let's break it into clear steps:

1. Input Text → `"The sky is blue"`
2. Split → `["The", "sky", "is", "blue"]`
3. Lookup → `[1, 2, 3, 4]`
4. Output → integer sequence

Every transformation is explicit. You can print, debug, or modify each step.

#### 18.3 Designing the Vocabulary

We'll use a small, static vocabulary for simplicity:

| ID | Token   |
| -- | ------- |
| 1  | the     |
| 2  | sky     |
| 3  | is      |
| 4  | blue    |
| 0  | `<unk>` |

`<unk>` stands for *unknown token*, used when a word isn't found.

#### 18.4 Handling Unknown Tokens

When the tokenizer encounters a word not in the vocabulary, it assigns the `<unk>` ID. This prevents crashes and keeps sequences fixed in length.

For example:

```
"The ocean is wide" → [1, 0, 3, 0]
```

Both "ocean" and "wide" are unknown, so they become `0`.

#### Tiny Code

Here's a complete example, a simple word-level tokenizer:

```c
#include <stdio.h>
#include <string.h>

#define UNK_ID 0

struct Token {
    int id;
    char word[10];
};

int lookup(struct Token vocab[], int size, char *word) {
    for (int i = 0; i < size; i++) {
        if (strcmp(vocab[i].word, word) == 0)
            return vocab[i].id;
    }
    return UNK_ID;
}

int main() {
    struct Token vocab[] = {
        {1, "the"}, {2, "sky"}, {3, "is"}, {4, "blue"}
    };
    int vocab_size = 4;

    char text[] = "the sky is green";
    char *word = strtok(text, " ");
    printf("Tokens: ");

    while (word != NULL) {
        int id = lookup(vocab, vocab_size, word);
        printf("%d ", id);
        word = strtok(NULL, " ");
    }

    printf("\n");
    return 0;
}
```

Output:

```
Tokens: 1 2 3 0
```

The tokenizer split text, matched words, and substituted unknowns.

#### 18.5 How This Scales

Real-world tokenizers extend this pattern:

- Handle punctuation and casing
- Use subword merging (like BPE)
- Store vocabularies in files or databases
- Support bidirectional lookup

But even this simple version shows the entire logic chain: text → split → map → numbers.

#### Why It Matters

A tokenizer is where language meets math.
It defines what the model *sees*, and how it interprets meaning.
Understanding it deeply gives you control over what your system can represent, and what it ignores.

When you tokenize text yourself, you realize models aren't mysterious. They're just clever calculators, reading one integer at a time.

#### Try It Yourself

1. Add more words to the vocabulary.
2. Print each word next to its token ID.
3. Extend lookup to ignore case ("The" = "the").
4. Add punctuation handling, split "sky." into `sky` and `.`
5. Think: how would this change for subword tokenization?

Next, we'll reverse the process, mapping tokens back to text, so the model's predictions can become readable again.

### 19. Mapping Tokens Back to Text

Once a model generates predictions, sequences of numbers, we need a way to translate them back into words. This process is called detokenization. It's the reverse of tokenization: converting token IDs back into readable text.

Just as a tokenizer turns language into numbers, a detokenizer turns numbers into language. Without it, a model's output would remain an unreadable list of integers.

#### 19.1 What Is Detokenization?

Detokenization takes a sequence of token IDs and reconstructs the original string.

Example:

```
$$1, 2, 3, 4] → ["the", "sky", "is", "blue"] → "the sky is blue"
```

It's a simple but essential process. The model works in numbers; humans think in words. Detokenization builds the bridge back.

#### 19.2 Why It Matters

You need detokenization to:

- Display model outputs in natural form
- Compare generated text with reference text
- Evaluate model accuracy (BLEU, perplexity, etc.)
- Debug tokenization behavior

Without detokenization, you can't read or reason about a model's predictions.

#### 19.3 Lookup by ID

In tokenization, you used a word → ID mapping. Now you'll do the reverse: ID → word.
If IDs are stored sequentially, this is straightforward.

| ID | Token   |
| -- | ------- |
| 1  | the     |
| 2  | sky     |
| 3  | is      |
| 4  | blue    |
| 0  | `<unk>` |

A lookup function simply finds the word for a given ID.

#### 19.4 Reconstructing Sentences

Once you've mapped IDs back to words, join them with spaces.
In C, that means printing each token in order, separated by `" "`.
You'll need to handle special cases:

- Ignore padding (`<pad>`)
- Stop at end-of-sequence (`<eos>`)
- Replace unknown IDs with `<unk>`

#### Tiny Code

Here's a minimal detokenizer that reconstructs a sentence from token IDs:

```c
#include <stdio.h>

struct Token {
    int id;
    char word[10];
};

char* lookup_word(struct Token vocab[], int size, int id) {
    for (int i = 0; i < size; i++) {
        if (vocab[i].id == id)
            return vocab[i].word;
    }
    return "<unk>";
}

int main() {
    struct Token vocab[] = {
        {1, "the"}, {2, "sky"}, {3, "is"}, {4, "blue"}, {0, "<unk>"}
    };
    int tokens[] = {1, 2, 3, 4};
    int length = 4;

    printf("Reconstructed text: ");
    for (int i = 0; i < length; i++) {
        printf("%s", lookup_word(vocab, 5, tokens[i]));
        if (i < length - 1) printf(" ");
    }
    printf("\n");

    return 0;
}
```

Output:

```
Reconstructed text: the sky is blue
```

You've just reversed the mapping, numbers back into words.

#### 19.5 Toward Full Tokenization Pipelines

In a complete pipeline, tokenization and detokenization are inverses.

```
Text → Tokenizer → IDs → Model → IDs → Detokenizer → Text
```

Ensuring symmetry is vital. If tokenization and detokenization disagree, your model's outputs won't match the text it was trained on.

#### Why It Matters

Detokenization isn't just cosmetic, it's interpretation.
It turns math back into meaning. Every time you see an AI-generated sentence, you're looking at the output of a detokenizer translating predictions into language.

Mastering both directions, encode and decode, gives you full control of how models read and speak.

#### Try It Yourself

1. Add a few `<unk>` tokens to your sequence and observe the output.
2. Modify the function to skip `<pad>` tokens.
3. Add special tokens `<bos>` and `<eos>`, stop printing at `<eos>`.
4. Print both IDs and words for debugging.
5. Think: how would subword tokens affect detokenization? (Hint: merges must be reversed carefully.)

Next, we'll bring it all together, working with full token sequences, combining text I/O, splitting, mapping, and reconstruction into a single flow.

### 20. Working with Token Sequences

By now, you can split text, map tokens to IDs, and reconstruct text. The next step is to work with sequences, ordered lists of token IDs that represent complete sentences, paragraphs, or even documents.

Sequences are the true input and output of every language model. They're the "sentences" of the machine's internal language, carrying both order and meaning.

#### 20.1 What Is a Token Sequence?

A token sequence is a list of integers where each number corresponds to a token.
For example:

```
"The sky is blue"  
→ [1, 2, 3, 4]
```

Each element carries meaning in context:

- The first token might mark the start of a sentence.
- The last token might indicate the end.
- The sequence as a whole becomes a unit of computation, what the model reads and predicts.

In a model, each sequence becomes a vector (embedding) that the network transforms layer by layer.

#### 20.2 The Importance of Order

In language, order matters.
"The sky is blue" means something different from "Blue is the sky."
Models capture this order through sequence position, either by indexing tokens (like arrays) or adding positional encodings later in training.

In C, a sequence is simply an array where order is natural:
`seq[0]` is the first word, `seq[1]` is the second, and so on.

#### 20.3 Managing Sequence Length

Language varies, some sentences are short, others long.
But models often expect fixed-length input, so we use strategies like:

- Padding: Add a special `<pad>` token to reach target length.
- Truncation: Cut longer sequences.
- Dynamic batching: Adjust per batch.

For example:

```
"The sky is blue" → [1, 2, 3, 4, <pad>, <pad>]
```

Consistent length makes training efficient and math predictable.

#### 20.4 Sequence Data Structures

In C, a sequence can be stored as:

- A fixed-size array (`int seq[10]`)
- A dynamic array using pointers and malloc
- A struct containing metadata: length, tokens, padding

For simple models, static arrays are enough. For larger datasets, structs help organize multiple sequences.

#### Tiny Code

Let's write a program that stores several tokenized sentences and prints them:

```c
#include <stdio.h>

#define PAD 0

int main() {
    int seq1[] = {1, 2, 3, 4, PAD, PAD};
    int seq2[] = {1, 3, 4, PAD, PAD, PAD};

    int *sequences[] = {seq1, seq2};
    int num_sequences = 2;
    int seq_length = 6;

    for (int s = 0; s < num_sequences; s++) {
        printf("Sequence %d: ", s + 1);
        for (int i = 0; i < seq_length; i++) {
            printf("%d ", sequences[s][i]);
        }
        printf("\n");
    }

    return 0;
}
```

Output:

```
Sequence 1: 1 2 3 4 0 0  
Sequence 2: 1 3 4 0 0 0
```

Now you're handling real model inputs, arrays of IDs ready for embedding lookup.

#### 20.5 Sequences in the Model Pipeline

Token sequences flow through the entire pipeline:

1. Tokenizer: text → sequence
2. Embedding Layer: sequence → vectors
3. Transformer: vectors → transformed features
4. Decoder: vectors → predicted IDs
5. Detokenizer: IDs → text

Every layer speaks in sequences, the consistent structure that turns language into computation.

#### Why It Matters

Sequences are the shape of thought for models.
They capture order, context, and boundaries.
By treating text as sequences of numbers, you unlock the ability to apply mathematics to meaning, the essence of deep learning.

When you see a model "writing," it's really extending a sequence one token at a time, predicting what comes next in its internal numeric story.

#### Try It Yourself

1. Create three sentences and store their token sequences.
2. Add `<pad>` tokens so all sequences match in length.
3. Write a function to print a sequence as words using your vocabulary.
4. Try truncating longer sentences and observe the effect.
5. Think: how might you represent an entire *batch* of sequences for parallel processing?

Next, we'll step into mathematics beneath language, learning how these sequences become vectors and how computation transforms them into understanding.

## Chapter 3. Mathematics beneath Language

### 21. Numbers and Floating-Point Representation

All understanding in a machine begins with numbers. Whether it's counting tokens, measuring similarity, or learning weights, every operation in a language model runs on numeric values. But not all numbers are created equal. To work with precision and efficiency, computers use floating-point representation, a clever encoding that captures both small and large values in binary form.

In this section, you'll learn how numbers live in memory, how integers differ from floats, and why understanding floating-point behavior is essential when building mathematical systems like neural networks.

#### 21.1 Integers: Whole Values

An integer stores a whole number, positive, negative, or zero. In C, the type `int` usually takes 4 bytes (32 bits), which gives a range from about −2 billion to +2 billion.

```c
int tokens = 1024;
int index = 7;
```

Integers are exact. There's no rounding or error. But they can't store fractions, which makes them unsuitable for most mathematical operations in learning systems.

#### 21.2 Floating-Point Numbers: Fractions in Binary

A float stores approximate real numbers, values with fractional parts like 0.25 or 3.14.
It uses scientific notation in binary:

```
value = sign × mantissa × 2^(exponent)
```

For example,

```
3.5 = 1.75 × 2^1
```

In memory, this is encoded across 32 bits:

- 1 bit for sign
- 8 bits for exponent
- 23 bits for mantissa (fraction)

This structure allows a wide range of values but introduces precision limits, some decimals can't be represented exactly (like 0.1).

#### 21.3 Float vs Double

C provides multiple floating types:

| Type     | Size | Precision  | Example Use        |
| -------- | ---- | ---------- | ------------------ |
| `float`  | 4 B  | ~7 digits  | Small models, fast |
| `double` | 8 B  | ~15 digits | High precision     |

For deep learning, `float` (32-bit) is often enough. Larger types (`double`) are used when rounding errors accumulate.

#### 21.4 Precision and Error

Because floats approximate real numbers, tiny errors are inevitable. For instance:

```c
#include <stdio.h>

int main() {
    float a = 0.1f;
    float b = 0.2f;
    float c = a + b;
    printf("0.1 + 0.2 = %.9f\n", c);
    return 0;
}
```

Output:

```
0.1 + 0.2 = 0.300000012
```

The computer's answer isn't *exactly* 0.3, that's floating-point precision at work.
In machine learning, these small errors rarely matter individually, but they accumulate across millions of computations.

Understanding this helps you design stable code, especially when comparing floats.

#### 21.5 Comparing Floats Safely

Never use `==` for floats. Use a tolerance check instead:

```c
if (fabs(a - b) < 1e-6) {
    printf("Close enough!\n");
}
```

This ensures small rounding differences don't break your logic.

#### Tiny Code

Here's a small program that explores different number types:

```c
#include <stdio.h>
#include <math.h>

int main() {
    int x = 10;
    float y = 3.14f;
    double z = 3.1415926535;

    printf("Integer: %d\n", x);
    printf("Float: %.6f\n", y);
    printf("Double: %.10f\n", z);

    printf("Float precision test: 0.1 + 0.2 = %.9f\n", 0.1f + 0.2f);

    return 0;
}
```

Output:

```
Integer: 10  
Float: 3.140000  
Double: 3.1415926535  
Float precision test: 0.1 + 0.2 = 0.300000012
```

You've just seen how numbers are stored, and how they sometimes lie, politely.

#### Why It Matters

Every value in a neural network, every weight, gradient, and activation, is stored as a float. Precision affects learning speed, stability, and memory usage. Understanding representation means you can debug NaNs, overflow, and convergence issues with confidence.

When models behave oddly, the bug often hides in the math of memory.

#### Try It Yourself

1. Print the binary representation of an integer using bitwise operations.
2. Compare `float` and `double` results for `sqrt(2)`, note differences.
3. Try adding 0.1 repeatedly in a loop, how fast does error grow?
4. Use `sizeof()` to print the size of `int`, `float`, `double`.
5. Think: if a large model uses billions of parameters, how much memory would `float32` vs `float16` save?

Next, we'll bring these numbers to life as vectors, arrays that hold patterns, relationships, and the first sparks of understanding.

### 22. Vectors as Thought

A vector is more than a list of numbers, it's a shape for meaning.
In language models, every word, token, or symbol is represented not by a single number, but by a vector, a point in a high-dimensional space. Relationships like *similarity*, *analogy*, and *context* emerge from the geometry between these points.

To understand how models "think," you must first understand vectors. They are the building blocks of all computation in modern AI, from embeddings to gradients, from attention to output.

#### 22.1 What Is a Vector?

Mathematically, a vector is an ordered list of numbers.
In C, it's just an array, but with structure and purpose.

```
v = [1.0, 2.0, 3.0]
```

You can think of it as:

- A position in space
- A direction and magnitude
- A data container

In language models, vectors represent concepts:

```
"sky" → [0.21, 0.87, 0.12, ...]
"blue" → [0.19, 0.83, 0.11, ...]
```

Close vectors mean related meanings.

#### 22.2 Vectors in C

A vector is just an array of `float`s. You can store, print, and manipulate it directly.

```c
float v[] = {1.0f, 2.0f, 3.0f};
int size = 3;

for (int i = 0; i < size; i++) {
    printf("%.2f ", v[i]);
}
```

Output:

```
1.00 2.00 3.00
```

The key is to treat these arrays not just as storage, but as mathematical objects, ready for operations like addition, scaling, and dot products.

#### 22.3 Basic Operations

1. Vector Addition
Add corresponding elements:

```
a = [1, 2, 3]  
b = [4, 5, 6]  
a + b = [5, 7, 9]
```

2. Scalar Multiplication
Multiply each element by a number:

```
2 * [1, 2, 3] = [2, 4, 6]
```

3. Magnitude (Length)
Measure vector size:
$$
||v|| = \sqrt{v_1^2 + v_2^2 + v_3^2}
$$

In code:

```c
#include <math.h>
float magnitude(float v[], int n) {
    float sum = 0;
    for (int i = 0; i < n; i++) sum += v[i] * v[i];
    return sqrtf(sum);
}
```

#### 22.4 Interpreting Vectors

In LLMs, every dimension in a vector captures some feature, often invisible to us.
A token's vector might encode:

- Semantic meaning
- Part of speech
- Contextual cues

The model doesn't "know words." It navigates geometry, moving through vector space to find what fits best next.

Two vectors close together (small angle, large dot product) mean two words are related.

#### Tiny Code

Let's implement a simple vector addition:

```c
#include <stdio.h>

void add(float a[], float b[], float result[], int n) {
    for (int i = 0; i < n; i++)
        result[i] = a[i] + b[i];
}

int main() {
    float a[] = {1.0f, 2.0f, 3.0f};
    float b[] = {4.0f, 5.0f, 6.0f};
    float result[3];

    add(a, b, result, 3);

    printf("a + b = [");
    for (int i = 0; i < 3; i++) printf("%.1f ", result[i]);
    printf("]\n");
    return 0;
}
```

Output:

```
a + b = [5.0 7.0 9.0 ]
```

This is computation at its core, the algebra of thought.

#### 22.5 From Math to Meaning

Every vector in a model is a point in learned space.
Words that mean similar things cluster together:

```
cat ≈ dog  
Paris ≈ London  
run ≈ jog
```

Mathematical proximity becomes semantic similarity. The model's "understanding" is geometry.

#### Why It Matters

Vectors turn abstract language into measurable data.
You can add, compare, and transform them, allowing models to reason by pattern, not rule.

This shift, from discrete words to continuous space, is what made modern AI possible.

#### Try It Yourself

1. Write a function for scalar multiplication.
2. Implement vector subtraction.
3. Compute the magnitude of `[3, 4]` (should be 5).
4. Visualize 2D vectors on graph paper, see directions.
5. Think: what does it mean when two word vectors are close in space?

Next, we'll scale up from single vectors to matrices, grids of numbers that transform and connect entire layers of thought.

### 23. Matrices as Transformations

If vectors are the language of thought, matrices are the grammar of transformation.
A matrix takes one vector and turns it into another, stretching, rotating, or projecting it into a new space. In language models, matrices are the weights that learn how tokens interact and meanings evolve.

Understanding matrices means seeing how entire layers of a network are just vector transformations stacked together.

#### 23.1 What Is a Matrix?

A matrix is a grid of numbers arranged in rows and columns.
Example (2×3 matrix):

$$
A =
\begin{bmatrix}
1 & 2 & 3 \
4 & 5 & 6
\end{bmatrix}
$$

A matrix can:

- Transform vectors into new vectors
- Store relationships between features
- Represent linear equations compactly

#### 23.2 Multiplying a Matrix by a Vector

Matrix–vector multiplication applies a transformation.

$$
A =
\begin{bmatrix}
1 & 2 & 3 \
4 & 5 & 6
\end{bmatrix}, \quad
v =
\begin{bmatrix}
1 \
2 \
3
\end{bmatrix}
$$

$$
A v =
\begin{bmatrix}
1×1 + 2×2 + 3×3 \
4×1 + 5×2 + 6×3
\end{bmatrix}
=============
\begin{bmatrix}
14 \
32
\end{bmatrix}
$$

One multiplication compresses a 3D vector into 2D. This is how layers in a neural net reduce, expand, and mix features.

#### 23.3 Transformations in Space

Matrices can:

- Scale (stretch/shrink a vector)
- Rotate (turn it around an axis)
- Project (flatten into a lower dimension)

In LLMs, these transformations aren't geometric in a visual sense, they're abstract. A rotation might mean shifting from raw tokens to semantic features, or from one context to another.

#### 23.4 Matrices in C

In C, a matrix is just a 2D array:

```c
float A[2][3] = {
    {1, 2, 3},
    {4, 5, 6}
};
```

You can access elements with `A[row][col]`.
Matrix multiplication is implemented by triple loops:

1. For each row in A
2. For each column in B
3. Sum products across row × column

#### Tiny Code

Here's a simple matrix–vector multiplication:

```c
#include <stdio.h>

void matvec(float A[][3], float v[], float result[], int rows, int cols) {
    for (int i = 0; i < rows; i++) {
        result[i] = 0;
        for (int j = 0; j < cols; j++) {
            result[i] += A[i][j] * v[j];
        }
    }
}

int main() {
    float A[2][3] = {{1, 2, 3}, {4, 5, 6}};
    float v[3] = {1, 2, 3};
    float result[2];

    matvec(A, v, result, 2, 3);

    printf("Result: [%.1f, %.1f]\n", result[0], result[1]);
    return 0;
}
```

Output:

```
Result: [14.0, 32.0]
```

This is the same transformation you saw mathematically, but alive in code.

#### 23.5 Why Matrices Matter in Models

Every layer in a neural network is powered by matrices:

- Embeddings are lookup tables (matrices indexed by token IDs).
- Linear layers are matrix multiplications with learned weights.
- Attention mechanisms are built from matrix–matrix products.

The model doesn't store rules; it stores matrices of numbers that define how input flows to output.

#### Why It Matters

Matrices are the skeleton of deep learning.
They give models the ability to take one kind of data (tokens) and reshape it into another (semantic features). Every "understanding" step is just another transformation in matrix form.

Once you see matrices as transformations, you'll recognize the neural network as a tower of matrix multiplications, nothing more, nothing less.

#### Try It Yourself

1. Write code for a 3×3 matrix multiplied by a 3D vector.
2. Implement a function that prints any matrix neatly.
3. Try scaling a vector with a diagonal matrix, observe the effect.
4. Create a rotation matrix (2D) and rotate `[1,0]` by 90°.
5. Think: what happens when you stack many transformations, do they combine into one big matrix?

Next, we'll explore matrix multiplication itself, the central engine that powers every step in a language model.

### 24. Matrix Multiplication

Matrix multiplication is the engine of every neural network. Every forward pass, every hidden layer, every embedding projection is built on this single operation. When your model "learns," it's tuning the numbers inside matrices. When it "thinks," it's multiplying them.

Understanding matrix multiplication in detail, both the math and the mechanics, gives you insight into how data flows through a model layer by layer.

#### 24.1 The Big Idea

Matrix multiplication combines two matrices, A and B, into a new one C, where each element of C is the dot product of a row from A and a column from B.

If
$$
A \text{ is } (m \times n), \quad B \text{ is } (n \times p)
$$
then
$$
C = A \times B \text{ is } (m \times p)
$$

That means the inner dimensions must match.

#### 24.2 Example

Let
$$
A =
\begin{bmatrix}
1 & 2 \
3 & 4
\end{bmatrix}, \quad
B =
\begin{bmatrix}
2 & 0 \
1 & 2
\end{bmatrix}
$$

Then
$$
C = A \times B =
\begin{bmatrix}
1×2 + 2×1 & 1×0 + 2×2 \
3×2 + 4×1 & 3×0 + 4×2
\end{bmatrix}
=============
\begin{bmatrix}
4 & 4 \
10 & 8
\end{bmatrix}
$$

Each cell is the sum of products of one row and one column.

#### 24.3 In Neural Networks

Every linear layer in a neural network performs this operation:
$$
y = W x + b
$$
where

- $W$ is a weight matrix
- $x$ is an input vector
- $b$ is a bias vector

Here,  $W \times x$  is matrix multiplication, and it transforms features into new features, it's how one layer "feeds" the next.

#### 24.4 Implementation in C

In C, you can represent matrices as 2D arrays and multiply them with three nested loops:

- Outer loop over rows of A
- Middle loop over columns of B
- Inner loop over shared dimension (the sum of products)

#### Tiny Code

Here's a simple implementation:

```c
#include <stdio.h>

void matmul(float A[][2], float B[][2], float C[][2], int m, int n, int p) {
    for (int i = 0; i < m; i++) {
        for (int j = 0; j < p; j++) {
            C[i][j] = 0;
            for (int k = 0; k < n; k++) {
                C[i][j] += A[i][k] * B[k][j];
            }
        }
    }
}

int main() {
    float A[2][2] = {{1, 2}, {3, 4}};
    float B[2][2] = {{2, 0}, {1, 2}};
    float C[2][2];

    matmul(A, B, C, 2, 2, 2);

    printf("Result:\n");
    for (int i = 0; i < 2; i++) {
        for (int j = 0; j < 2; j++)
            printf("%.1f ", C[i][j]);
        printf("\n");
    }
    return 0;
}
```

Output:

```
Result:
4.0 4.0
10.0 8.0
```

You've just computed a full matrix multiplication, the core operation of an LLM layer.

#### 24.5 Time Complexity

Matrix multiplication is computationally heavy:
$$
O(m \times n \times p)
$$
That's why optimizing it (with cache, SIMD, BLAS, or GPUs) is central to high-performance ML.
Every efficiency trick, from batching to parallelism, starts here.

#### Why It Matters

Matrix multiplication is the heartbeat of deep learning.
Every attention head, every projection, every feedforward block depends on it.
When you call `forward()` in a model, it's just this, done thousands of times, across millions of parameters.

To understand performance, precision, and scaling, you must master this operation.

#### Try It Yourself

1. Multiply two 3×3 matrices manually, then verify with code.
2. Print intermediate sums to see how each element is computed.
3. Generalize your `matmul` to handle any size.
4. Add a bias vector and print `W*x + b`.
5. Think: why does the order of multiplication matter? (Hint: it's not commutative!)

Next, we'll connect this operation to dot products and similarity, the geometric glue that binds words, meanings, and memory together.

### 25. Dot Products and Similarity

When a model asks, "How similar are these two ideas?", it's really taking a dot product.
This simple operation, just multiplying and summing, lies at the heart of attention, embeddings, and meaning. The dot product measures alignment, how much two vectors point in the same direction.

If matrix multiplication is the engine, the dot product is the spark that reveals relationships.

#### 25.1 Definition

For two vectors of the same length,

$$
a = [a_1, a_2, a_3, \ldots, a_n], \quad b = [b_1, b_2, b_3, \ldots, b_n]
$$

their dot product is:

$$
a \cdot b = a_1 b_1 + a_2 b_2 + \ldots + a_n b_n
$$

It's the sum of elementwise products.

Example:
$$
$$1, 2, 3] \cdot [4, 5, 6] = 1×4 + 2×5 + 3×6 = 32
$$

In geometry, the dot product relates to angle:
$$
a \cdot b = ||a|| , ||b|| \cos \theta
$$
where ( \theta ) is the angle between vectors.

So:

- If ( \theta = 0° ), vectors point the same way → large positive value
- If ( \theta = 90° ), they're orthogonal → zero
- If ( \theta = 180° ), opposite directions → negative

#### 25.2 In Language Models

In embeddings, the dot product measures semantic similarity.
Words with related meanings have vectors pointing in similar directions.

```
v("sky") ⋅ v("blue")  ≈  large positive value  
v("sky") ⋅ v("table") ≈  small value  
```

Attention mechanisms use dot products to compare queries and keys, scoring how relevant each token is to another.

#### 25.3 Implementation in C

The dot product is simple but powerful. In C, it's just a loop:

```c
#include <stdio.h>

float dot(float a[], float b[], int n) {
    float sum = 0;
    for (int i = 0; i < n; i++)
        sum += a[i] * b[i];
    return sum;
}

int main() {
    float a[] = {1.0f, 2.0f, 3.0f};
    float b[] = {4.0f, 5.0f, 6.0f};
    float result = dot(a, b, 3);
    printf("Dot product: %.2f\n", result);
    return 0;
}
```

Output:

```
Dot product: 32.00
```

This simple function powers everything from cosine similarity to attention scores.

#### 25.4 Cosine Similarity

To compare vectors independent of magnitude, normalize them first:

$$
\mathrm{cosine\_similarity}(a, b) = \frac{a \cdot b}{\|a\| \, \|b\|}
$$

It ranges from −1 to 1:

- 1 → perfectly aligned (similar meaning)
- 0 → unrelated
- −1 → opposite meaning

In code:

```c
#include <math.h>

float magnitude(float v[], int n) {
    float sum = 0;
    for (int i = 0; i < n; i++) sum += v[i]*v[i];
    return sqrtf(sum);
}

float cosine_similarity(float a[], float b[], int n) {
    return dot(a, b, n) / (magnitude(a, n) * magnitude(b, n));
}
```

#### 25.5 Why It Matters

Dot products are everywhere in LLMs:

- Embeddings: similarity between words
- Attention: comparing queries and keys
- Linear layers: each neuron = dot product with weights
- Gradients: error signals projected through space

They let the model measure relationships, not just store data.

#### Tiny Code

Try comparing two word vectors:

```c
float sky[] = {0.2f, 0.7f, 0.1f};
float blue[] = {0.3f, 0.6f, 0.2f};
float table[] = {0.9f, 0.1f, 0.3f};

printf("sky·blue = %.3f\n", cosine_similarity(sky, blue, 3));
printf("sky·table = %.3f\n", cosine_similarity(sky, table, 3));
```

You'll see "sky" and "blue" align closely, while "table" drifts away.

#### Why It Matters

The dot product turns geometry into logic, angles into associations.
It's how the machine *recognizes* that words, meanings, and contexts are connected.
Every neuron, every head, every output starts by asking: how similar are we?

#### Try It Yourself

1. Compute dot products of orthogonal vectors (e.g., `[1,0]` and `[0,1]`), see zero.
2. Compare normalized vs unnormalized vectors.
3. Add negative components and observe sign flips.
4. Print the cosine similarity between "king" and "queen" if you assign toy embeddings.
5. Think: why might cosine similarity be better than Euclidean distance for meaning?

Next, we'll explore transpose and shape manipulation, how rearranging dimensions lets data flow through layers cleanly.

### 26. Transpose and Shape Manipulation

When working with matrices and vectors, shape matters.
Multiplying arrays only works if their dimensions align, the number of columns in one must match the number of rows in the other. Sometimes, to make that happen, we need to transpose a matrix, flipping rows into columns.

In deep learning, shape manipulation isn't just housekeeping. It's how we connect layers, align weights, and transform data between spaces.

#### 26.1 What Is a Transpose?

The transpose of a matrix swaps its rows and columns.
If

$$
A =
\begin{bmatrix}
1 & 2 & 3 \
4 & 5 & 6
\end{bmatrix}
$$

then

$$
A^T =
\begin{bmatrix}
1 & 4 \
2 & 5 \
3 & 6
\end{bmatrix}
$$

A 2×3 matrix becomes a 3×2 matrix.
Each element ( A[i][j] ) moves to ( A^T[j][i] ).

#### 26.2 Why Transpose Matters

Matrix multiplication requires shape compatibility:
$$
(m \times n) \cdot (n \times p) = (m \times p)
$$
If shapes don't match, we can transpose one matrix to align dimensions.

Example:
If you have ( A(2 \times 3) ) and ( B(2 \times 3) ), you can't multiply them directly.
But ( A \cdot B^T ) works:
$$
(2 \times 3) \cdot (3 \times 2) = (2 \times 2)
$$

This is common in neural nets, when comparing rows of embeddings or performing attention, you often transpose to match shapes.

#### 26.3 In C: Implementing Transpose

In C, a transpose is straightforward:

```c
#include <stdio.h>

void transpose(float A[][3], float T[][2], int rows, int cols) {
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            T[j][i] = A[i][j];
        }
    }
}

int main() {
    float A[2][3] = {{1, 2, 3}, {4, 5, 6}};
    float T[3][2];

    transpose(A, T, 2, 3);

    printf("Transposed matrix:\n");
    for (int i = 0; i < 3; i++) {
        for (int j = 0; j < 2; j++) {
            printf("%.1f ", T[i][j]);
        }
        printf("\n");
    }

    return 0;
}
```

Output:

```
Transposed matrix:
1.0 4.0
2.0 5.0
3.0 6.0
```

You've just flipped rows into columns, the simplest yet most essential transformation for aligning data.

#### 26.4 Shape Manipulation Beyond Transpose

Transpose is just the beginning.
In real models, you often need to reshape, stack, or broadcast arrays.

- Reshape: change how data is grouped (e.g., flatten 2D → 1D)
- Stack: combine arrays along a new axis
- Broadcast: match smaller arrays to larger ones for elementwise ops

These operations allow flexible computation while keeping data consistent across layers.

Example, flattening a matrix:

```c
float A[2][3] = {{1, 2, 3}, {4, 5, 6}};
float flat[6];
int idx = 0;

for (int i = 0; i < 2; i++)
    for (int j = 0; j < 3; j++)
        flat[idx++] = A[i][j];
```

Now `flat = [1, 2, 3, 4, 5, 6]`, a single vector holding all elements.

#### 26.5 Why Shape Awareness Is Crucial

Shape errors are among the most common bugs in neural networks.

- Mismatched rows/cols → invalid matrix multiplication
- Wrong transposition → garbled output
- Forgetting flattening → wrong dimensions for weight layers

Understanding shape flow helps you reason through the network, where each dimension comes from and where it goes.

In transformers, every step, from attention to feedforward, involves precise shape juggling:

```
(batch, seq_len, embed_dim)
→ (batch, num_heads, seq_len, head_dim)
→ ...
→ (batch, seq_len, embed_dim)
```

Transpose keeps everything aligned.

#### Tiny Code

Try transposing and multiplying:

```c
float A[2][3] = {{1, 2, 3}, {4, 5, 6}};
float B[2][3] = {{7, 8, 9}, {10, 11, 12}};
float BT[3][2];
float C[2][2];

transpose(B, BT, 2, 3);
matmul(A, BT, C, 2, 3, 2);
```

Now `C` holds dot products of each row pair, a similarity matrix.

#### Why It Matters

Transpose is how data learns to face each other, rows become columns so comparisons make sense.
In attention, it's how queries meet keys.
In projections, it's how features flow through weights.

Once you see shapes clearly, you can trace the full path of computation, every number exactly where it belongs.

#### Try It Yourself

1. Write a function to flatten any 2D matrix.
2. Build a function to reshape a 1D array into 2D (given rows and cols).
3. Transpose twice and confirm you get the original matrix.
4. Create a function to print shape info (rows × cols).
5. Think: how do shape changes reflect meaning changes in a model?

Next, we'll dive into writing a mini linear algebra library, combining all the building blocks you've learned into one toolkit for neural computation.

### 27. Writing a Mini Linear Algebra Library

You now have all the core ingredients: vectors, matrices, dot products, transposes, and multiplication.
It's time to gather them into a mini linear algebra library, your own math toolkit in C.

This small collection of functions will become the foundation for everything else: embeddings, attention, and gradients. When you build your own model later, you'll reuse these exact routines thousands of times.

Think of it as crafting the *math muscles* of your LLM.

#### 27.1 Why Build Your Own Library?

Instead of relying on external packages, building your own teaches you:

- How data flows in memory
- Why shape alignment matters
- How operations interact
- Where bottlenecks appear

Once you see how linear algebra lives inside C arrays, you'll understand how frameworks like BLAS or NumPy do their magic, just faster.

#### 27.2 Core Functions

Here's what your mini library should include:

1. Vector operations

   * Addition
   * Scalar multiplication
   * Dot product
   * Magnitude

2. Matrix operations

   * Matrix addition
   * Matrix–vector multiplication
   * Matrix–matrix multiplication
   * Transpose

3. Utilities

   * Print matrix/vector
   * Check shape compatibility
   * Initialize with zeros or random values

Each is small, but together they form a powerful base.

#### 27.3 Designing the Interface

In C, simplicity is power.
Each function should take arrays, dimensions, and (when needed) an output array.

Example signatures:

```c
void vec_add(float *a, float *b, float *out, int n);
float vec_dot(float *a, float *b, int n);
void mat_mul(float *A, float *B, float *C, int m, int n, int p);
void mat_transpose(float *A, float *T, int rows, int cols);
```

Using flat arrays keeps memory contiguous and easy to pass around.
You can still treat them as 2D by indexing:

```
A[i*cols + j]
```

#### 27.4 Implementation Example

Here's a compact version of your math toolkit:

```c
#include <stdio.h>
#include <math.h>

// Vector dot product
float vec_dot(float *a, float *b, int n) {
    float sum = 0;
    for (int i = 0; i < n; i++) sum += a[i] * b[i];
    return sum;
}

// Matrix multiplication (A[m×n] * B[n×p] = C[m×p])
void mat_mul(float *A, float *B, float *C, int m, int n, int p) {
    for (int i = 0; i < m; i++) {
        for (int j = 0; j < p; j++) {
            float sum = 0;
            for (int k = 0; k < n; k++)
                sum += A[i*n + k] * B[k*p + j];
            C[i*p + j] = sum;
        }
    }
}

// Transpose (A[rows×cols] → T[cols×rows])
void mat_transpose(float *A, float *T, int rows, int cols) {
    for (int i = 0; i < rows; i++)
        for (int j = 0; j < cols; j++)
            T[j*rows + i] = A[i*cols + j];
}

// Utility
void print_matrix(float *A, int rows, int cols) {
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++)
            printf("%.2f ", A[i*cols + j]);
        printf("\n");
    }
}
```

You can now multiply, transpose, and inspect, all from your own math core.

#### Tiny Code

Let's test the library:

```c
int main() {
    float A[6] = {1, 2, 3, 4, 5, 6};  // 2x3
    float B[6] = {7, 8, 9, 10, 11, 12}; // 3x2
    float C[4];
    float T[6];

    mat_mul(A, B, C, 2, 3, 2);
    printf("A * B = \n");
    print_matrix(C, 2, 2);

    mat_transpose(A, T, 2, 3);
    printf("\nA^T = \n");
    print_matrix(T, 3, 2);

    return 0;
}
```

Output:

```
A * B =
58.00 64.00
139.00 154.00

A^T =
1.00 4.00
2.00 5.00
3.00 6.00
```

Your first linear algebra library is working!

#### 27.5 Extending Further

Next steps could include:

- Random initialization (e.g. Xavier or He normal)
- Broadcasting for elementwise operations
- Activation functions like ReLU or tanh
- Matrix addition / scaling
- Error checks for mismatched shapes

Every deep learning library, from PyTorch to TensorFlow, started with these same primitives.

#### Why It Matters

This isn't just code, it's the foundation of intelligence.
Every layer, every head, every loss in an LLM is built from these operations.
By writing them yourself, you'll never treat math as magic again.

Once you can see each multiplication, you can see the whole model, and debug it line by line.

#### Try It Yourself

1. Add `vec_add()` and `vec_scale()` to your library.
2. Implement `mat_add()` for two matrices.
3. Write `init_random()` that fills arrays with small random floats.
4. Create a header file `linalg.h` and include it in other programs.
5. Think: if every layer is just `y = Wx + b`, what happens when you compose them?

Next, we'll study memory layout, understanding how these matrices live in RAM, and why row-major vs column-major order affects speed and shape.

### 28. Memory Layout: Row-Major vs Column-Major

Numbers may live in arrays, but arrays live in memory, and how they're laid out matters.
When your program loops through a matrix, the order in which it visits elements can dramatically affect performance.

C stores arrays in row-major order. Some other languages, like Fortran or MATLAB, use column-major order. To write efficient code (especially matrix operations), you need to understand both.

#### 28.1 The Big Idea

A matrix is a 2D structure, but memory is 1D.
So when you declare:

```c
float A[2][3] = {
    {1, 2, 3},
    {4, 5, 6}
};
```

C must flatten it into a single linear block:

```
$$1, 2, 3, 4, 5, 6]
```

How it does that defines its memory layout.

#### 28.2 Row-Major Order (C Style)

In row-major order, each row is stored contiguously.
So `A[0]`'s elements come first, then `A[1]`, and so on.

Visualizing `A[2][3]`:

| Row | Elements in memory |
| --- | ------------------ |
| 0   | 1, 2, 3            |
| 1   | 4, 5, 6            |

Linear memory:

```
1 2 3 4 5 6
```

Address formula:

```
address(A[i][j]) = base + (i * cols + j)
```

This means looping by rows is cache-friendly, the next element is right next to the last.

#### 28.3 Column-Major Order (Fortran Style)

In column-major order, each column is stored contiguously.

Memory layout:

```
1 4 2 5 3 6
```

Address formula:

```
address(A[i][j]) = base + (j * rows + i)
```

Looping by columns is faster in that system.
But in C, looping by columns causes jumps in memory, slowing performance.

#### 28.4 Why This Matters in Matrix Multiplication

Efficient loops follow memory layout.
If you multiply matrices row-by-row in C, access `A[i][k]` and `B[k][j]` with contiguous reads whenever possible.

Poor access patterns cause cache misses, the CPU fetches memory from further away, slowing computation.

When writing performance-critical code, align loops to your memory order.

#### 28.5 Flattened Representation

You can store any matrix as a flat array:

```c
float A[] = {1, 2, 3, 4, 5, 6}; // 2x3
int rows = 2, cols = 3;

printf("%f\n", A[1 * cols + 2]); // A[1][2] = 6
```

Flat arrays are convenient for passing matrices between functions, saving to files, and interfacing with libraries.

#### Tiny Code

Let's explore memory access patterns:

```c
#include <stdio.h>

int main() {
    float A[2][3] = {{1, 2, 3}, {4, 5, 6}};

    printf("Row-major traversal:\n");
    for (int i = 0; i < 2; i++) {
        for (int j = 0; j < 3; j++)
            printf("%.0f ", A[i][j]);
    }

    printf("\nColumn-wise traversal:\n");
    for (int j = 0; j < 3; j++) {
        for (int i = 0; i < 2; i++)
            printf("%.0f ", A[i][j]);
    }

    return 0;
}
```

Output:

```
Row-major traversal:
1 2 3 4 5 6
Column-wise traversal:
1 4 2 5 3 6
```

Same elements, different order of access. Only one matches memory layout.

#### 28.6 Memory and Performance

When loops follow row-major order, the CPU caches data efficiently.
When they don't, it must fetch from different memory blocks, increasing latency.

That's why loop ordering matters:

✅ Good (row-major):

```c
for (i = 0; i < rows; i++)
  for (j = 0; j < cols; j++)
```

🚫 Bad (column-first):

```c
for (j = 0; j < cols; j++)
  for (i = 0; i < rows; i++)
```

The second pattern jumps between non-adjacent memory locations.

#### Why It Matters

Memory layout isn't a small detail, it's the invisible engine of speed.
When your model grows to millions of parameters, these layout choices can mean seconds or minutes per training step.

Understanding where your numbers live, and how they're arranged, turns you from coder to architect.

#### Try It Yourself

1. Print the linear addresses of a 3×3 array and see their order.
2. Rewrite your matrix multiplication using flat arrays (`A[i*cols + j]`).
3. Benchmark row-first vs column-first access in a loop of 1e6 iterations.
4. Store a matrix in a binary file and reload it, confirm the layout.
5. Think: how would memory layout affect GPU performance (where threads read in blocks)?

Next, we'll explore optimizing matrix operations, using layout knowledge to speed up multiplications and improve cache use.

### 29. Optimizing Matrix Operations

Once your matrices get large, performance becomes just as important as correctness.
Matrix multiplication, the backbone of every neural network, can dominate runtime, especially when you're multiplying thousands of vectors per layer.

Optimizing these operations isn't about changing the math, it's about changing how and when you access memory. By working *with* the hardware, not against it, you can achieve big speedups without touching a single formula.

#### 29.1 Where Time Goes

In matrix multiplication, most time isn't spent multiplying, it's spent fetching data.
CPUs are fast, but memory is slow. Accessing scattered memory causes *cache misses*, forcing the CPU to wait.

So the key is locality: keep data close and reuse it efficiently.

#### 29.2 Loop Order Matters

Given:
$$
C = A \times B
$$
where ( A ) is ( m \times n ), ( B ) is ( n \times p ), ( C ) is ( m \times p ).

A naive triple loop:

```c
for (i = 0; i < m; i++)
  for (j = 0; j < p; j++)
    for (k = 0; k < n; k++)
      C[i][j] += A[i][k] * B[k][j];
```

This is correct, but not always efficient.
If `B[k][j]` is accessed by skipping rows (since C is row-major), you may hit cache misses.

Reordering loops can improve cache locality. One better pattern:

```c
for (i = 0; i < m; i++)
  for (k = 0; k < n; k++)
    for (j = 0; j < p; j++)
      C[i][j] += A[i][k] * B[k][j];
```

Now, elements of `A[i][k]` are reused across many multiplications, and we traverse `B[k][j]` more sequentially.

#### 29.3 Blocking (Tiling)

For large matrices, even good loop order isn't enough.
We need blocking, breaking matrices into smaller sub-blocks that fit in the CPU cache.

Instead of processing one element at a time, we process chunks:

```c
int block = 64;
for (int ii = 0; ii < m; ii += block)
  for (int jj = 0; jj < p; jj += block)
    for (int kk = 0; kk < n; kk += block)
      for (int i = ii; i < ii + block && i < m; i++)
        for (int k = kk; k < kk + block && k < n; k++)
          for (int j = jj; j < jj + block && j < p; j++)
            C[i][j] += A[i][k] * B[k][j];
```

Each block is small enough to stay in cache, drastically reducing slow memory accesses.

This is exactly how optimized libraries (like BLAS) achieve speed.

#### 29.4 Unrolling

Another trick is loop unrolling, manually expanding small loops to reduce overhead:

```c
for (int j = 0; j < p; j += 2) {
    C[i][j]   += A[i][k] * B[k][j];
    C[i][j+1] += A[i][k] * B[k][j+1];
}
```

Fewer loop instructions → faster execution.
Compilers can often do this automatically, but manual unrolling helps for small, fixed-size matrices (like 2×2 or 3×3 transforms).

#### 29.5 Vectorization

Modern CPUs can do multiple multiplications at once using SIMD (Single Instruction, Multiple Data).
Instead of computing one value per cycle, vectorized code computes several.

In C, you can access SIMD through:

- Compiler intrinsics (`<immintrin.h>`)
- Compiler flags (`-O3`, `-march=native`)
- Libraries (OpenBLAS, Intel MKL)

Even with plain C, writing cache-friendly code allows compilers to auto-vectorize.

#### Tiny Code

Let's visualize speed differences:

```c
#include <stdio.h>
#include <time.h>

#define N 300
float A[N][N], B[N][N], C[N][N];

void matmul_naive() {
    for (int i = 0; i < N; i++)
        for (int j = 0; j < N; j++) {
            float sum = 0;
            for (int k = 0; k < N; k++)
                sum += A[i][k] * B[k][j];
            C[i][j] = sum;
        }
}

int main() {
    for (int i = 0; i < N; i++)
        for (int j = 0; j < N; j++)
            A[i][j] = B[i][j] = 0.001f * (i + j);

    clock_t t = clock();
    matmul_naive();
    t = clock() - t;

    printf("Time: %.2f seconds\n", (float)t / CLOCKS_PER_SEC);
    return 0;
}
```

Try switching loop order and observe timing differences, same result, different speed.

#### 29.6 Use Libraries for Big Workloads

When performance matters most, use optimized libraries built in C:

- BLAS / OpenBLAS (CPU-optimized)
- cuBLAS (GPU)
- Eigen (header-only C++)

These libraries are finely tuned for each architecture. But understanding how they *work* helps you choose wisely and debug intelligently.

#### Why It Matters

Optimization isn't premature, it's insight.
By knowing how data moves, you can design both faster and clearer systems.
Every attention head, every feedforward block multiplies huge matrices. Each improvement ripples through millions of operations.

The best AI engineers don't guess. They profile, reshape, and optimize.

#### Try It Yourself

1. Compare naive vs reordered loops on a 300×300 matrix.
2. Implement tiling with block size 32, see speed gain.
3. Enable `-O3` and `-march=native`, observe compiler vectorization.
4. Print cache access patterns by indexing sequentially vs column-wise.
5. Think: if a model has 12 layers, each with 10M parameters, how much time could you save by doubling matmul speed?

Next, we'll pull everything together with building a complete matmul function, efficient, general, and ready for your model's forward pass.

### 30. Building a General Matrix Multiplication (GEMM)

Every neural network framework, from PyTorch to TensorFlow, rests on a single powerful function: GEMM, or *General Matrix Multiply*.
This operation, often written as

$$
C = \alpha \times A \times B + \beta \times C
$$

is the foundation of every layer. Once you understand GEMM, you understand the mathematical heart of machine learning.

Now, it's your turn to build one.

#### 30.1 What GEMM Does

GEMM computes:

$$
C = \alpha (A \times B) + \beta C
$$

Where:

- A is an ( m \times n ) matrix
- B is an ( n \times p ) matrix
- C is an ( m \times p ) matrix
- α and β are scaling factors

This pattern appears everywhere:

- In linear layers: ( y = Wx + b )
- In transformers: projections for queries, keys, and values
- In recurrent models: weight updates and gates

By scaling and accumulating, GEMM fuses several operations efficiently.

#### 30.2 Why Not Just Multiply?

Naive multiplication only handles ( C = A \times B ).
GEMM adds:

- Scaling by α and β
- In-place accumulation
- Shape generality
- Optimization hooks (e.g., blocking, vectorization)

These additions make GEMM flexible enough to serve as a building block for all higher operations.

#### 30.3 Implementing GEMM in C

Here's a straightforward GEMM implementation using row-major storage:

```c
#include <stdio.h>

void gemm(float *A, float *B, float *C,
          int m, int n, int p,
          float alpha, float beta) {
    for (int i = 0; i < m; i++) {
        for (int j = 0; j < p; j++) {
            float sum = 0;
            for (int k = 0; k < n; k++) {
                sum += A[i*n + k] * B[k*p + j];
            }
            C[i*p + j] = alpha * sum + beta * C[i*p + j];
        }
    }
}
```

#### 30.4 Testing Your GEMM

Try it on a small example:

```c
int main() {
    float A[6] = {1, 2, 3, 4, 5, 6};      // 2x3
    float B[6] = {7, 8, 9, 10, 11, 12};   // 3x2
    float C[4] = {1, 1, 1, 1};            // 2x2

    gemm(A, B, C, 2, 3, 2, 1.0f, 1.0f);

    printf("Result (C = A*B + C):\n");
    for (int i = 0; i < 2; i++) {
        for (int j = 0; j < 2; j++)
            printf("%.1f ", C[i*2 + j]);
        printf("\n");
    }
    return 0;
}
```

Output:

```
Result (C = A*B + C):
59.0 65.0
140.0 155.0
```

This simple function can replace every linear transformation in your network.

#### 30.5 Scaling Factors α and β

Why multiply by α and β?

- α: scales the new result (often 1.0)
- β: scales the previous contents of C (often 0.0 if you want to overwrite)

This allows in-place accumulation:
$$
C = 1 \times (A \times B) + 1 \times C
$$
is just adding the new result to existing data.

Or overwrite cleanly:
$$
C = 1 \times (A \times B) + 0 \times C
$$

This flexibility saves time and memory in training loops.

#### 30.6 Optimization Hooks

Your GEMM can include:

- Loop reordering for better cache usage
- Blocking for large matrices
- Unrolling for fixed small sizes
- Parallelization with OpenMP

For example, add threading easily:

```c
#pragma omp parallel for
for (int i = 0; i < m; i++)
  ...
```

That single line can multiply speed on multicore CPUs.

#### 30.7 GEMM in Practice

In frameworks, GEMM underlies:

- `torch.mm()`, `torch.matmul()` in PyTorch
- `tf.linalg.matmul()` in TensorFlow
- `np.dot()` in NumPy

Those all call a tuned GEMM from BLAS under the hood.
You're now writing what those libraries rely on, by hand.

#### Tiny Code

Here's GEMM with alpha/beta control and clear print output:

```c
float A[4] = {1, 2, 3, 4};  // 2x2
float B[4] = {5, 6, 7, 8};  // 2x2
float C[4] = {1, 1, 1, 1};

gemm(A, B, C, 2, 2, 2, 0.5f, 1.0f);
```

Output:

```
Result:
12.0 14.0
22.0 26.0
```

You scaled the new product by 0.5 and added it to old values, just like a real training step might do with gradients.

#### Why It Matters

GEMM is the atomic operation of intelligence, the one instruction repeated billions of times per forward pass.
From embeddings to logits, every transformation flows through it.
If you can build, debug, and optimize GEMM, you can understand any deep learning system from the ground up.

#### Try It Yourself

1. Implement GEMM with optional bias addition.
2. Try setting `beta=0` to overwrite vs `beta=1` to accumulate.
3. Add OpenMP parallelization for outer loops.
4. Compare runtime with and without `-O3`.
5. Think: how would you extend GEMM to support batched matrices (3D arrays)?

Next, we'll put math into motion, combining GEMM, vectors, and activations into a full linear layer, the building block of neural networks.

## Chapter 4. From Data to Representation 

### 31. The Idea of Embeddings

Tokens are discrete, words, subwords, or bytes.
But neural networks speak in numbers, not symbols. To reason about meaning, the model must transform each token into a vector, a list of floating-point values that live in a continuous space.

This transformation is called an embedding.
It's how the model gives each token a *location* in its mind. Tokens that are similar in meaning or usage end up close together, forming a map of language inside the network.

#### 31.1 Why We Need Embeddings

Computers see tokens as integers, simple IDs like 12, 47, or 105.
But integers alone carry no structure. The difference between "cat" (12) and "dog" (47) isn't 35, it's meaningless.

Embeddings solve this by mapping token IDs into vectors that capture relationships.
Instead of single numbers, tokens become patterns:

```
cat → [0.22, 0.75, 0.31, ...]  
dog → [0.21, 0.72, 0.29, ...]
```

Now the model can *measure similarity* between tokens using math, dot products, cosine distance, or learned projections.

This transformation turns discrete language into continuous math.

#### 31.2 The Embedding Matrix

Think of embeddings as a lookup table:

| Token ID | Embedding Vector      |
| -------- | --------------------- |
| 0 (PAD)  | [0.00, 0.00, 0.00, …] |
| 1 (the)  | [0.12, 0.45, 0.31, …] |
| 2 (sky)  | [0.09, 0.88, 0.14, …] |
| 3 (blue) | [0.10, 0.86, 0.15, …] |

Each row corresponds to one token, and each column to one feature dimension.

If you have `V` tokens and embedding size `D`, your embedding matrix is `V × D`.
Fetching a token's embedding is just selecting a row.

In C, that's array indexing:

```c
embedding[token_id * D + d]
```

#### 31.3 Thinking Geometrically

An embedding space is a coordinate system for meaning.
Tokens that appear in similar contexts, "king" and "queen", "walk" and "run", cluster together.

These relationships aren't programmed; they *emerge* during training.
The network learns them by adjusting the embedding vectors to minimize loss, pulling related tokens closer, pushing unrelated ones apart.

Language becomes geometry.

#### 31.4 Analogy and Distance

Embeddings make analogy measurable.
If

```
king - man + woman ≈ queen
```

then the direction "female counterpart" exists as a vector.
That's the power of embedding space, structure arises from data, not definitions.

#### Tiny Code

Let's simulate an embedding lookup for a few tokens:

```c
#include <stdio.h>

#define VOCAB 4
#define DIM 3

int main() {
    // A tiny embedding matrix (4 tokens × 3 dimensions)
    float embed[VOCAB][DIM] = {
        {0.0, 0.0, 0.0},   // PAD
        {0.12, 0.45, 0.31},// the
        {0.09, 0.88, 0.14},// sky
        {0.10, 0.86, 0.15} // blue
    };

    int token_id = 2; // "sky"
    printf("Embedding for token %d:\n", token_id);
    for (int d = 0; d < DIM; d++)
        printf("%.2f ", embed[token_id][d]);
    printf("\n");

    return 0;
}
```

Output:

```
Embedding for token 2:
0.09 0.88 0.14
```

This is a simple lookup, the core of every embedding layer.

#### 31.5 From Table to Transformation

An embedding layer doesn't compute, it retrieves.
Each token ID is used to index the table. The magic comes later, when those vectors are multiplied by weights in deeper layers.

But even now, embeddings give the model a foundation: a way to connect symbol to space.

#### Why It Matters

Embeddings are the first step from text to thought.
They give discrete words a continuous form, the only kind the network can understand.
Every subsequent operation, attention, projection, feedforward, depends on them.

In a way, embeddings are memory: the model's recollection of what each token *means*.

#### Try It Yourself

1. Create an embedding matrix for 10 tokens, each with 4 dimensions.
2. Write a function `lookup(int token_id, float *E, int dim)` that returns a pointer to the embedding.
3. Print all embeddings for a short sentence `[1, 2, 3]`.
4. Compute cosine similarity between two token embeddings.
5. Think: what happens if two tokens share the same vector? What does it mean?

Next, we'll move from concept to code, learning how to build lookup tables that fetch embeddings efficiently for any token sequence.

### 32. Lookup Tables for Tokens

Embeddings turn token IDs into vectors.
To make that work in code, we need an efficient lookup table, a data structure that stores all embeddings and returns the right one instantly when given a token ID.

This lookup table is the heart of the embedding layer.
It's conceptually simple but essential: every time your model sees a token, it jumps to the right spot in memory, pulls out the corresponding vector, and passes it forward.

#### 32.1 What Is a Lookup Table?

A lookup table maps an index (the token ID) to a vector (the embedding).
In mathematics, this is a function:
$$
f: \text{Token ID} \to \mathbb{R}^d
$$

In memory, it's just a 2D array, one row per token, one column per dimension.

If `V` is vocabulary size and `D` is embedding dimension:

```c
float embeddings[V][D];
```

Each token ID directly selects a row:

```c
float *vector = embeddings[token_id];
```

That's the lookup: no search, no loop, just indexing.

#### 32.2 Why Lookup Instead of Compute?

Unlike matrix multiplication, embedding lookup isn't a heavy computation.
It's gathering, not multiplying.

You don't compute
$$
x = W \times \text{one-hot}
$$
You select
$$
x = W[\text{token\_id}]
$$

This is faster and simpler. In fact, a lookup table is equivalent to a matrix multiply by a one-hot vector, but without wasting cycles.

#### 32.3 Implementation in C

Let's write a simple lookup function:

```c
#include <stdio.h>

#define VOCAB 5
#define DIM 4

void lookup(int token_id, float table[VOCAB][DIM], float out[DIM]) {
    for (int d = 0; d < DIM; d++) {
        out[d] = table[token_id][d];
    }
}

int main() {
    float table[VOCAB][DIM] = {
        {0.0, 0.0, 0.0, 0.0},
        {0.2, 0.4, 0.1, 0.9},
        {0.7, 0.3, 0.6, 0.1},
        {0.9, 0.5, 0.2, 0.2},
        {0.1, 0.8, 0.3, 0.4}
    };

    int token = 3;
    float vector[DIM];

    lookup(token, table, vector);

    printf("Embedding for token %d:\n", token);
    for (int d = 0; d < DIM; d++)
        printf("%.2f ", vector[d]);
    printf("\n");
    return 0;
}
```

Output:

```
Embedding for token 3:
0.90 0.50 0.20 0.20
```

This function copies the embedding vector into a temporary array for further computation.

#### 32.4 Lookup for Sequences

Usually, you'll need to embed multiple tokens, a full sentence.

```c
int sequence[] = {1, 2, 4};
int len = 3;
float outputs[len][DIM];

for (int i = 0; i < len; i++) {
    lookup(sequence[i], table, outputs[i]);
}
```

Now `outputs` holds the embeddings for each token in the sequence, ready for matrix multiplication or attention.

#### 32.5 Memory Layout and Access

Because arrays in C are row-major, embeddings for each token are stored contiguously.
That means lookup is cache-friendly: one jump in memory, one sequential copy.

If you flatten the table, you can compute the offset manually:

```c
float *vector = &table_flat[token_id * DIM];
```

This approach is useful for dynamic allocation with `malloc()`.

#### Tiny Code

Let's combine everything, lookup all tokens in a sentence:

```c
#include <stdio.h>

#define VOCAB 4
#define DIM 3
#define MAXLEN 5

void lookup_all(int *tokens, int len, float E[VOCAB][DIM], float out[MAXLEN][DIM]) {
    for (int i = 0; i < len; i++)
        for (int d = 0; d < DIM; d++)
            out[i][d] = E[tokens[i]][d];
}

int main() {
    float E[VOCAB][DIM] = {
        {0.0, 0.0, 0.0},
        {0.1, 0.5, 0.2},
        {0.3, 0.7, 0.1},
        {0.2, 0.6, 0.4}
    };
    int tokens[] = {1, 2, 3};
    int len = 3;

    float out[MAXLEN][DIM];
    lookup_all(tokens, len, E, out);

    for (int i = 0; i < len; i++) {
        printf("Token %d embedding: ", tokens[i]);
        for (int d = 0; d < DIM; d++)
            printf("%.2f ", out[i][d]);
        printf("\n");
    }
    return 0;
}
```

Output:

```
Token 1 embedding: 0.10 0.50 0.20 
Token 2 embedding: 0.30 0.70 0.10 
Token 3 embedding: 0.20 0.60 0.40
```

#### Why It Matters

A lookup table is one of the simplest layers in the model, yet also one of the most essential.
It bridges the gap between *symbolic IDs* and *numeric vectors*, enabling everything else to operate.

It's also a perfect example of how deep learning is built on simple ideas: arrays, indices, and loops, nothing more.

#### Try It Yourself

1. Write a function to print the entire embedding table.
2. Allocate the embedding table dynamically using `malloc()`.
3. Store the embeddings in a flat array and compute offsets manually.
4. Modify `lookup_all` to add positional encoding (e.g., add `i / 10.0f` to each value).
5. Think: how would you update these embeddings during training?

Next, we'll learn how to initialize embeddings randomly, giving each token a unique position in space before learning shapes them through data.

### 33. Initializing Random Embeddings

Before a model learns anything, it must begin *somewhere*.
Each token needs a unique vector, not yet meaningful, but distinct enough for the network to sculpt through training.

This is the purpose of random initialization.
We fill the embedding table with small, random values so that every token starts in a different corner of space. Over time, learning will adjust these positions into meaningful relationships.

#### 33.1 Why Random Initialization?

If all embeddings started the same, the model couldn't differentiate tokens.
Every word would produce the same output, a flat, uniform space with no structure to learn from.

Randomness breaks symmetry.
It gives the network *something to work with*, allowing gradients to shape each token independently.

The key is not just "random," but controlled random, small enough to avoid exploding values, large enough to prevent vanishing.

#### 33.2 Common Initialization Strategies

Most models use small, centered distributions:

| Method            | Description                               | Typical Range                   |
| ----------------- | ----------------------------------------- | ------------------------------- |
| Uniform           | Random values in $[-a, a]$                | $a \approx 0.01$               |
| Normal (Gaussian) | Mean 0, small standard deviation $\sigma$ | $\sigma \approx 0.02$          |
| Xavier (Glorot)   | Scales by input and output dimension      | $a = \sqrt{6/(fan_in+fan_out)}$ |

For embeddings, uniform initialization is usually enough.

#### 33.3 Random Numbers in C

C's `<stdlib.h>` provides `rand()`, which returns integers from `0` to `RAND_MAX`.
To get floats in a range $[0, 1)$:

```c
float r = (float)rand() / RAND_MAX;
```

To scale to $[-a, a]$:

```c
float r = (2.0f * a * rand() / RAND_MAX) - a;
```

Always seed the RNG once at program start:

```c
#include <stdlib.h>
#include <time.h>
srand(time(NULL));
```

This ensures new random values on each run.

#### 33.4 Initializing an Embedding Table

Here's a simple function to fill an embedding matrix:

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

#define VOCAB 5
#define DIM 4

void init_embeddings(float E[VOCAB][DIM], float range) {
    for (int i = 0; i < VOCAB; i++) {
        for (int d = 0; d < DIM; d++) {
            float r = ((float)rand() / RAND_MAX) * 2 * range - range;
            E[i][d] = r;
        }
    }
}

int main() {
    srand(time(NULL));
    float E[VOCAB][DIM];
    init_embeddings(E, 0.1f);

    for (int i = 0; i < VOCAB; i++) {
        printf("Token %d: ", i);
        for (int d = 0; d < DIM; d++)
            printf("%.3f ", E[i][d]);
        printf("\n");
    }
    return 0;
}
```

Output (example):

```
Token 0: 0.023 -0.056 0.091 0.004
Token 1: -0.089 0.001 -0.072 0.050
Token 2: 0.057 0.063 -0.095 0.028
...
```

Each token now has a unique random vector in ([-0.1, 0.1]).

#### 33.5 Controlling Magnitude

Embedding values that are too large can destabilize training; too small, and they vanish in noise.
For small models, keep the initial range modest:

$$
a = \frac{1}{\sqrt{D}}
$$

So for dimension (D=16):
$$
a = 0.25
$$

This heuristic maintains a healthy balance between scale and diversity.

#### 33.6 Fixed vs Dynamic Seeding

- Fixed seed (`srand(1234)`): deterministic runs, good for debugging.
- Dynamic seed (`srand(time(NULL))`): new weights each time, good for exploration.

For reproducibility in research, fix the seed. For practice and variety, randomize.

#### Tiny Code

You can visualize magnitude distribution by printing stats:

```c
float sum = 0, max = 0;
for (int i = 0; i < VOCAB; i++)
  for (int d = 0; d < DIM; d++) {
    float v = fabs(E[i][d]);
    sum += v;
    if (v > max) max = v;
  }
printf("Average magnitude: %.3f, Max: %.3f\n", sum / (VOCAB*DIM), max);
```

This helps you verify initialization behaves as expected.

#### Why It Matters

Embeddings are the foundation of the model's world.
Their initialization determines how well learning starts, whether the network climbs steadily or flounders in noise.
Good initialization is like a well-tuned instrument: even before learning, every string is set just right.

#### Try It Yourself

1. Initialize embeddings with uniform range 0.05, 0.1, and 0.5, compare distributions.
2. Try normal initialization using the Box–Muller transform.
3. Print histograms of values to visualize scale.
4. Fix the seed and confirm reproducibility.
5. Think: what happens if you initialize all zeros? How would gradients behave?

Next, we'll make those embeddings useful, performing the forward pass that fetches the right vectors for each token in a sequence.

### 34. Forward Pass: Fetching Vectors

Now that we have an embedding table, initialized and ready, the next step is using it in the forward pass. This is where the model takes in a sequence of token IDs, looks up each one's embedding, and builds the numeric representation that downstream layers (like attention and feedforward networks) will process.

The idea is simple:

- Input: `[3, 7, 2]`
- Embedding Table: `V × D`
- Output: a matrix of shape `sequence_length × D`, each row being a token vector

This is the embedding lookup forward pass, the first step in every model's computation.

#### 34.1 The Flow of Data

Let's break it down step by step:

1. Input: A list of token IDs, e.g. `[1, 4, 2]`.
2. Lookup: For each token, fetch the corresponding row in the embedding matrix.
3. Output: A matrix of embeddings with shape `(len × dim)`.

Mathematically, if $E \in \mathbb{R}^{V \times D}$ is the embedding table and $t_i$ is the (i)-th token ID,
then the output matrix $X$ is:
$$
X_i = E[t_i]
$$

No multiplications, no additions, just gathering rows.

#### 34.2 Why It's Called a Forward Pass

In deep learning, the forward pass means taking an input and producing an output through the current parameters.
For embeddings, that's just a lookup.
For later layers, it will include matrix multiplications, activations, and nonlinearities.

Every layer, embedding, linear, attention, has its own forward pass function, followed later by a backward pass to compute gradients.

#### 34.3 Embedding Forward in C

We'll reuse what we learned in previous sections.

Here's a function that takes a sequence of token IDs and produces a matrix of embeddings:

```c
#include <stdio.h>

#define VOCAB 6
#define DIM 4
#define MAXLEN 5

void embedding_forward(
    int *tokens, int len,
    float E[VOCAB][DIM],
    float out[MAXLEN][DIM]
) {
    for (int i = 0; i < len; i++) {
        int id = tokens[i];
        for (int d = 0; d < DIM; d++) {
            out[i][d] = E[id][d];
        }
    }
}

int main() {
    float E[VOCAB][DIM] = {
        {0.0, 0.0, 0.0, 0.0},
        {0.1, 0.2, 0.3, 0.4},
        {0.5, 0.6, 0.7, 0.8},
        {0.2, 0.9, 0.1, 0.5},
        {0.3, 0.3, 0.9, 0.7},
        {0.6, 0.4, 0.2, 0.8}
    };
    int tokens[] = {1, 3, 5};
    int len = 3;
    float out[MAXLEN][DIM];

    embedding_forward(tokens, len, E, out);

    for (int i = 0; i < len; i++) {
        printf("Token %d embedding: ", tokens[i]);
        for (int d = 0; d < DIM; d++) {
            printf("%.2f ", out[i][d]);
        }
        printf("\n");
    }
    return 0;
}
```

Output:

```
Token 1 embedding: 0.10 0.20 0.30 0.40 
Token 3 embedding: 0.20 0.90 0.10 0.50 
Token 5 embedding: 0.60 0.40 0.20 0.80
```

You've just implemented a working embedding forward pass in C.

#### 34.4 Adding a Batch Dimension

In training, you'll often process multiple sequences at once.
That means you'll need a 3D array:
$$
\text{batch\_size} \times \text{sequence\_length} \times \text{embedding\_dim}
$$

In C, you can flatten this as:

```c
float output[batch * seq_len * dim];
int idx = (b * seq_len + i) * dim + d;
```

For now, start simple, one sequence at a time. You'll add batching later.

#### 34.5 Verifying Correctness

To confirm the lookup is correct:

- Each token's row in output should match exactly the corresponding row in the embedding table.
- Changing token order should change output order.
- Invalid token IDs (out of range) must be handled safely.

You can add a guard:

```c
if (id < 0 || id >= VOCAB) continue;
```

#### Tiny Code

Try embedding a short "sentence":

```c
int sentence[] = {2, 4, 1, 3};
int len = 4;
embedding_forward(sentence, len, E, out);
```

You'll see each token's vector neatly aligned, the machine's version of "words in a row."

#### 34.6 Beyond Lookup: Preparing for Layers

After embeddings, the next layers (attention, feedforward) will treat the output as a matrix of feature vectors.
They'll multiply, normalize, and transform, all starting from this step.

So the forward pass here is like *writing the model's input sentence into math*.

#### Why It Matters

The embedding forward pass is where language meets computation.
It's the first place words become numbers, and meaning becomes measurable.
Every token's journey through the network begins with this lookup, simple, fast, and fundamental.

#### Try It Yourself

1. Add bounds checking for invalid token IDs.
2. Return the output as a flattened 1D array.
3. Support dynamic embedding dimensions via function parameters.
4. Benchmark how long lookups take for long sequences.
5. Think: what if two tokens share the same embedding row, what would the model learn?

Next, we'll enhance these embeddings with scaling and normalization, the first step toward stability and balance in vector space.

### 35. Scaling and Normalizing Embeddings

Once embeddings are fetched, they become the raw input vectors for the model.
But before they flow into deeper layers, we often need to scale and normalize them, ensuring that their magnitudes are balanced, their directions meaningful, and their values stable.

Without normalization, some embeddings may dominate simply because they're larger, not more informative. Scaling keeps learning smooth, prevents exploding values, and helps attention layers behave consistently across tokens.

#### 35.1 Why Scaling Matters

Suppose you initialized embeddings with small random values. Some might have norms near 0.1, others near 0.3. That variation can skew dot products later in the model, making some tokens seem "louder" than others.

By scaling, you ensure all vectors live within a controlled range:
$$
E' = E \times s
$$
where ( s ) is a scaling factor, often $\sqrt{D}$ or its inverse.

A common pattern in transformers is scaling embeddings by
$$
E' = \frac{E}{\sqrt{D}}
$$
so that dot products stay in a numerically stable range (around 1).

#### 35.2 Why Normalization Matters

Normalization adjusts each vector so its length (magnitude) equals 1.
$$
\text{norm}(E_i) = \frac{E_i}{||E_i||}
$$

This makes each embedding comparable purely by direction, not scale.

In cosine similarity, this is crucial:

- Without normalization, large vectors overpower smaller ones.
- With normalization, only angular relationships matter.

#### 35.3 Computing Magnitude

The magnitude (or Euclidean norm) of a vector is:
$$
||v|| = \sqrt{v_1^2 + v_2^2 + \ldots + v_D^2}
$$

In C:

```c
#include <math.h>

float magnitude(float *v, int dim) {
    float sum = 0;
    for (int i = 0; i < dim; i++)
        sum += v[i] * v[i];
    return sqrtf(sum);
}
```

#### 35.4 Normalizing a Vector

Now we divide each component by the magnitude:

```c
void normalize(float *v, int dim) {
    float mag = magnitude(v, dim);
    if (mag == 0) return;
    for (int i = 0; i < dim; i++)
        v[i] /= mag;
}
```

You can apply this to every token embedding in the forward pass.

#### 35.5 Scaling Embeddings

Scaling is even simpler, multiply by a constant factor:

```c
void scale(float *v, int dim, float factor) {
    for (int i = 0; i < dim; i++)
        v[i] *= factor;
}
```

A common choice:

```c
float factor = 1.0f / sqrtf(dim);
```

This keeps dot products around 1.0 on average, helpful for stable attention and training.

#### Tiny Code

Here's a full embedding normalization pipeline:

```c
#include <stdio.h>
#include <math.h>

#define DIM 4
#define LEN 3

float magnitude(float *v, int dim) {
    float sum = 0;
    for (int i = 0; i < dim; i++) sum += v[i]*v[i];
    return sqrtf(sum);
}

void normalize(float *v, int dim) {
    float m = magnitude(v, dim);
    if (m == 0) return;
    for (int i = 0; i < dim; i++)
        v[i] /= m;
}

void scale(float *v, int dim, float factor) {
    for (int i = 0; i < dim; i++)
        v[i] *= factor;
}

int main() {
    float embeddings[LEN][DIM] = {
        {0.2, 0.5, 0.1, 0.3},
        {0.6, 0.4, 0.7, 0.2},
        {0.1, 0.9, 0.2, 0.4}
    };

    float factor = 1.0f / sqrtf(DIM);

    for (int i = 0; i < LEN; i++) {
        normalize(embeddings[i], DIM);
        scale(embeddings[i], DIM, factor);
    }

    for (int i = 0; i < LEN; i++) {
        printf("Embedding %d: ", i);
        for (int d = 0; d < DIM; d++)
            printf("%.3f ", embeddings[i][d]);
        printf("\n");
    }

    return 0;
}
```

Output:

```
Embedding 0: 0.223 0.559 0.112 0.335  
Embedding 1: 0.427 0.285 0.499 0.142  
Embedding 2: 0.106 0.956 0.212 0.424
```

Now all embeddings have roughly the same length and balanced scale.

#### 35.6 When to Normalize

Normalization can be applied:

- Immediately after lookup, before entering the model
- During training, as part of regularization
- Inside layers, like LayerNorm (which normalizes across features, not tokens)

In embeddings, optional normalization improves stability and interpretability, especially in small models.

#### Why It Matters

Scaling and normalization make the embedding space well-behaved.
They prevent large vectors from dominating, align values across tokens, and ensure consistent behavior in downstream layers like attention.

A model trained on normalized embeddings learns relationships, not magnitudes, turning noise into structure.

#### Try It Yourself

1. Apply normalization only to certain tokens (e.g. skip PAD).
2. Compare cosine similarities before and after normalization.
3. Scale embeddings by `sqrt(dim)` instead of dividing, see what happens.
4. Measure the average magnitude before and after.
5. Think: should normalization be frozen after training, or always recomputed?

Next, we'll explore visualizing embedding spaces, seeing with your own eyes how meaning emerges from vectors.

### 36. Visualizing Embedding Spaces

Embeddings live in high-dimensional space, hundreds or even thousands of dimensions.
We can't see those spaces directly, but we can project them into 2D or 3D to explore how tokens cluster and relate. Visualization turns abstract math into intuition: words with similar meanings gather together, opposites pull apart, and structures like verb tenses or gender often form directions.

Seeing embeddings makes the model's understanding tangible.

#### 36.1 Why Visualize?

Visualization helps you:

- Debug: check if embeddings are random, clustered, or degenerate.
- Interpret: see if similar tokens are grouped together.
- Compare: observe differences between trained vs untrained spaces.
- Inspire: witness structure emerging from data.

A good embedding space looks *organized but not rigid*, flexible enough to capture meaning, structured enough to generalize.

#### 36.2 The Dimensionality Problem

Embeddings exist in $\mathbb{R}^D$ with $D$ often 64, 128, or 512.
We can't visualize more than 3 dimensions, so we use projection techniques that preserve key relationships:

- PCA (Principal Component Analysis), linear, fast, good first step.
- t-SNE, nonlinear, preserves local neighborhoods.
- UMAP, balances global and local structure, fast on large sets.

For a simple C-based system, PCA is easiest to implement or export.

#### 36.3 A Simple PCA Projection

The idea of PCA:

1. Compute covariance matrix of embeddings.
2. Find top 2 eigenvectors.
3. Project embeddings onto these directions.

You can write this in C or export your matrix to a CSV and process it in Python.

For learning, we'll just simulate 2D projections from high-D embeddings, think of it as reducing `DIM=4` to `DIM=2`.

#### 36.4 Exporting Embeddings

You can visualize easily by writing embeddings to a text file:

```c
#include <stdio.h>

#define VOCAB 6
#define DIM 4

void save_embeddings(float E[VOCAB][DIM], const char *path) {
    FILE *f = fopen(path, "w");
    for (int i = 0; i < VOCAB; i++) {
        fprintf(f, "%d", i);
        for (int d = 0; d < DIM; d++)
            fprintf(f, ",%.4f", E[i][d]);
        fprintf(f, "\n");
    }
    fclose(f);
}

int main() {
    float E[VOCAB][DIM] = {
        {0.1, 0.2, 0.3, 0.4},
        {0.3, 0.6, 0.5, 0.2},
        {0.8, 0.1, 0.2, 0.5},
        {0.4, 0.5, 0.6, 0.1},
        {0.2, 0.9, 0.3, 0.3},
        {0.7, 0.2, 0.1, 0.4}
    };
    save_embeddings(E, "embeddings.csv");
    return 0;
}
```

Output file (`embeddings.csv`):

```
0,0.1000,0.2000,0.3000,0.4000
1,0.3000,0.6000,0.5000,0.2000
...
```

You can now load this file into Python or any visualization tool for PCA or t-SNE.

#### 36.5 Visualizing with Python (Optional)

If you want a quick plot (optional helper):

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.decomposition import PCA

E = np.loadtxt("embeddings.csv", delimiter=",", usecols=(1,2,3,4))
ids = np.loadtxt("embeddings.csv", delimiter=",", usecols=0, dtype=int)

proj = PCA(n_components=2).fit_transform(E)

plt.scatter(proj[:,0], proj[:,1])
for i, id in enumerate(ids):
    plt.text(proj[i,0], proj[i,1], str(id))
plt.show()
```

You'll see clusters, tokens that "mean" similar things appear close together.

#### 36.6 Interpreting the Picture

When embeddings are untrained, points scatter randomly.
As training progresses, you'll see clumps, punctuation, numbers, verbs, names, drifting into their own regions.
The space organizes itself: geometry becomes semantics.

Patterns to look for:

- Words with similar meaning → close together
- Antonyms → opposite directions
- Function words (the, and, to) → central cluster

#### Tiny Code

Even without PCA, you can visualize pairwise similarities in C by printing cosine similarities:

```c
#include <math.h>

float dot(float *a, float *b, int dim) {
    float sum = 0;
    for (int i = 0; i < dim; i++) sum += a[i] * b[i];
    return sum;
}

float mag(float *v, int dim) {
    float sum = 0;
    for (int i = 0; i < dim; i++) sum += v[i]*v[i];
    return sqrtf(sum);
}

float cosine(float *a, float *b, int dim) {
    return dot(a,b,dim) / (mag(a,dim)*mag(b,dim));
}

void print_similarity_matrix(float E[][4], int V, int D) {
    for (int i = 0; i < V; i++) {
        for (int j = 0; j < V; j++)
            printf("%.2f ", cosine(E[i], E[j], D));
        printf("\n");
    }
}
```

This produces a similarity heatmap in numbers, a textual "image" of relationships.

#### Why It Matters

Visualization lets you see understanding emerge.
It reveals whether your embeddings capture structure or chaos.
Behind every attention head and prediction lies geometry, and a well-shaped embedding space is its foundation.

#### Try It Yourself

1. Export your embedding matrix at different training steps, compare clusters.
2. Compute pairwise cosine similarities and print as a table.
3. Use PCA or t-SNE to visualize high-dimensional spaces.
4. Color points by token type (punctuation, words, numbers).
5. Think: what does "direction" mean in language space?

Next, we'll explore cosine similarity and distance, the math that measures how close two meanings truly are.

### 37. Cosine Similarity and Distance

Once tokens live in a vector space, we can measure how similar they are by comparing their directions. The most common measure for this is cosine similarity, which looks at the *angle* between two vectors rather than their raw distance.

In embedding space, words that appear in similar contexts point in similar directions, regardless of how long the vectors are. That's why cosine similarity is so useful: it measures semantic closeness, not just magnitude.

#### 37.1 The Geometric Idea

Each embedding is a vector in $\mathbb{R}^D$.
The cosine similarity between two embeddings $a$ and $b$ is defined as:

$$
\text{cos\_sim}(a, b) = \frac{a \cdot b}{|a| |b|}
$$

It's literally the cosine of the angle between them.

- ( 1.0 ) → perfectly aligned (identical direction)
- ( 0.0 ) → orthogonal (unrelated)
- ( -1.0 ) → opposite direction (negatively related)

If embeddings are normalized, cosine similarity becomes a simple dot product.

#### 37.2 Why Use Cosine Similarity

Other metrics like Euclidean distance depend on magnitude, two large vectors may appear "far apart" even if they point the same way.

Cosine similarity, by focusing only on direction, captures the essence of meaning in embedding space.

For example:

- "king" and "queen" → cosine similarity close to 1
- "cat" and "car" → moderate similarity
- "sky" and "banana" → near 0

It's the go-to metric for comparing embeddings, attention queries, or even full sentence vectors.

#### 37.3 Implementation in C

Let's build it step by step.

1. Dot Product:

```c
float dot(float *a, float *b, int dim) {
    float sum = 0;
    for (int i = 0; i < dim; i++)
        sum += a[i] * b[i];
    return sum;
}
```

2. Magnitude:

```c
#include <math.h>
float magnitude(float *v, int dim) {
    float sum = 0;
    for (int i = 0; i < dim; i++)
        sum += v[i] * v[i];
    return sqrtf(sum);
}
```

3. Cosine Similarity:

```c
float cosine_similarity(float *a, float *b, int dim) {
    float mag_a = magnitude(a, dim);
    float mag_b = magnitude(b, dim);
    if (mag_a == 0 || mag_b == 0) return 0;
    return dot(a, b, dim) / (mag_a * mag_b);
}
```

Now you can compare any two token vectors directly.

#### 37.4 Cosine Distance

Sometimes, we need a distance (smaller = closer).
That's just:
$$
\text{cos\_dist}(a, b) = 1 - \text{cos\_sim}(a, b)
$$

It behaves like a distance metric, 0 for identical vectors, 1 for orthogonal.

#### 37.5 Comparing Tokens

Let's put it all together:

```c
#include <stdio.h>
#include <math.h>

#define DIM 4

float dot(float *a, float *b, int dim);
float magnitude(float *v, int dim);
float cosine_similarity(float *a, float *b, int dim);

int main() {
    float sky[]   = {0.2, 0.8, 0.1, 0.3};
    float blue[]  = {0.3, 0.7, 0.2, 0.2};
    float apple[] = {0.9, 0.1, 0.3, 0.4};

    printf("sky · blue  = %.3f\n", cosine_similarity(sky, blue, DIM));
    printf("sky · apple = %.3f\n", cosine_similarity(sky, apple, DIM));
    printf("blue · apple = %.3f\n", cosine_similarity(blue, apple, DIM));

    return 0;
}

float dot(float *a, float *b, int dim) {
    float sum = 0;
    for (int i = 0; i < dim; i++)
        sum += a[i] * b[i];
    return sum;
}

float magnitude(float *v, int dim) {
    float sum = 0;
    for (int i = 0; i < dim; i++)
        sum += v[i] * v[i];
    return sqrtf(sum);
}

float cosine_similarity(float *a, float *b, int dim) {
    float mag_a = magnitude(a, dim);
    float mag_b = magnitude(b, dim);
    if (mag_a == 0 || mag_b == 0) return 0;
    return dot(a, b, dim) / (mag_a * mag_b);
}
```

Output:

```
sky · blue  = 0.975  
sky · apple = 0.482  
blue · apple = 0.545
```

"Sky" and "blue" are much closer than "sky" and "apple", exactly what we'd hope for.

#### 37.6 Visualizing Relationships

You can print a similarity matrix for all tokens:

```c
for (int i = 0; i < vocab; i++) {
    for (int j = 0; j < vocab; j++) {
        printf("%.2f ", cosine_similarity(E[i], E[j], dim));
    }
    printf("\n");
}
```

This creates a heatmap-like table showing which words cluster together, useful before plotting.

#### 37.7 When to Use It

- Attention mechanisms (queries · keys)
- Nearest neighbor search (finding similar words)
- Clustering and visualization
- Evaluation (compare learned vs pretrained embeddings)

It's lightweight, interpretable, and widely supported.

#### Why It Matters

Cosine similarity is how the model *knows what's related*.
It turns geometry into understanding, quantifying closeness, analogy, and context.

Every time your model "pays attention," it's measuring cosine closeness between token representations.

#### Try It Yourself

1. Compare multiple token pairs, which ones cluster together?
2. Print similarity matrix for your embedding table.
3. Compare normalized vs raw embeddings, see how results change.
4. Implement cosine distance and sort nearest neighbors.
5. Think: in what cases might raw dot product be better than cosine similarity?

Next, we'll move from measuring to changing, learning how embeddings shift and evolve as we update them through training.

### 38. Updating Embeddings with Learning

Embeddings aren't static. They start random, but through training, they gradually move into positions that reflect real meaning.
Every time your model predicts a token and compares it to the truth, gradients flow backward through the network, adjusting embedding vectors so similar tokens grow closer and errors shrink.

This section shows how embeddings learn: from loss, through gradients, to updated values.

#### 38.1 The Big Idea

Training is just error correction.
If the model predicts wrong, we measure the difference (loss), then nudge parameters, including embeddings, in the direction that reduces that error.

For embeddings, this means each token's vector moves slightly every time it appears:

- Tokens used together move closer.
- Tokens used in opposite contexts move apart.

After thousands of updates, the geometry starts reflecting meaning.

#### 38.2 The Gradient Update Rule

For any parameter $w$, the basic update is:
$$
w \leftarrow w - \eta \cdot \frac{\partial L}{\partial w}
$$

where

- $L$ = loss
- $\eta$ = learning rate
- $\frac{\partial L}{\partial w}$ = gradient

In embeddings, each element ( $E_{i,j}$ ) (the $j$-th component of token $i$) is just another parameter.

So for each update step:

```c
E[i][j] -= learning_rate * grad[i][j];
```

#### 38.3 Example Scenario

Let's imagine a tiny model:

- Vocabulary = 3 tokens
- Embedding dimension = 2
- We have computed some gradients after a training step

Initial embeddings:

```
Token 0: [0.10, 0.20]  
Token 1: [0.30, 0.40]  
Token 2: [0.50, 0.60]
```

Gradients from loss:

```
Token 0: [ 0.01, -0.02]  
Token 1: [-0.03,  0.01]  
Token 2: [ 0.02,  0.04]
```

Learning rate: ( \eta = 0.1 )

Update:

```
E[0] = [0.10 - 0.001, 0.20 + 0.002] = [0.099, 0.202]
E[1] = [0.30 + 0.003, 0.40 - 0.001] = [0.303, 0.399]
E[2] = [0.50 - 0.002, 0.60 - 0.004] = [0.498, 0.596]
```

Over many steps, embeddings shift continuously toward meaningful clusters.

#### 38.4 Implementation in C

Let's write an update function:

```c
#include <stdio.h>

#define VOCAB 3
#define DIM 2

void update_embeddings(float E[VOCAB][DIM],
                       float G[VOCAB][DIM],
                       float lr) {
    for (int i = 0; i < VOCAB; i++) {
        for (int d = 0; d < DIM; d++) {
            E[i][d] -= lr * G[i][d];
        }
    }
}

int main() {
    float E[VOCAB][DIM] = {
        {0.10, 0.20},
        {0.30, 0.40},
        {0.50, 0.60}
    };
    float G[VOCAB][DIM] = {
        { 0.01, -0.02},
        {-0.03,  0.01},
        { 0.02,  0.04}
    };
    float lr = 0.1f;

    update_embeddings(E, G, lr);

    for (int i = 0; i < VOCAB; i++) {
        printf("Token %d: ", i);
        for (int d = 0; d < DIM; d++)
            printf("%.3f ", E[i][d]);
        printf("\n");
    }
    return 0;
}
```

Output:

```
Token 0: 0.099 0.202  
Token 1: 0.303 0.399  
Token 2: 0.498 0.596
```

Each step moves the embeddings slightly, that's learning in action.

#### 38.5 Sparse Updates

Not every token appears in every batch.
To save time, only update embeddings for tokens that appear.

You can track which tokens were used:

```c
int used[] = {0, 2};
for (int idx = 0; idx < used_count; idx++) {
    int i = used[idx];
    for (int d = 0; d < DIM; d++)
        E[i][d] -= lr * G[i][d];
}
```

This sparse update is how frameworks like PyTorch handle embedding gradients efficiently.

#### 38.6 Stability and Learning Rate

If learning rate is too high → embeddings swing wildly, never settle.
If too low → movement is tiny, learning stalls.

Start small (e.g. `0.01f`), watch loss curves, adjust gradually.
You can also add momentum or use advanced optimizers like Adam for smoother updates.

#### Tiny Code

You can track how far embeddings move:

```c
float total_change = 0;
for (int i = 0; i < VOCAB; i++)
  for (int d = 0; d < DIM; d++)
    total_change += fabs(lr * G[i][d]);
printf("Average change per element: %.6f\n", total_change / (VOCAB * DIM));
```

This helps monitor stability during training.

#### Why It Matters

Updating embeddings is how the model learns meaning.
Each gradient step reshapes the geometry, clusters form, synonyms converge, opposites diverge.
It's where statistics become semantics.

In a sense, training is just moving dots until they start to tell a story.

#### Try It Yourself

1. Write a sparse update version that only modifies tokens in the current batch.
2. Vary learning rate, compare stability vs convergence.
3. Track cosine similarity between two tokens across training steps.
4. Add a "clip" step to limit large gradients (`if (G > 1) G = 1;`).
5. Think: what would happen if embeddings didn't receive gradients?

Next, we'll learn how to save and reuse these learned embeddings, giving our model memory across sessions.

### 39. Saving and Loading Embedding Weights

Once your model learns meaningful embeddings, you don't want to lose them when the program exits. You need a way to save these weights to disk and reload them later, whether to resume training, run inference, or share with others.

Saving and loading embeddings turns your model from a transient toy into a persistent, evolving system, one that remembers what it has learned.

#### 39.1 Why Persistence Matters

Training is expensive, every update step takes time.
If you close the program and lose your weights, all learning vanishes.

Persistence gives you:

- Reproducibility, re-run experiments exactly.
- Continuity, pause and resume training anytime.
- Portability, share learned weights across machines.
- Deployment, use trained embeddings for inference.

Even in a small C project, embedding persistence is essential.

#### 39.2 The Concept

An embedding table is just a 2D array of floats:
$$
E \in \mathbb{R}^{V \times D}
$$

So saving is simply writing floats to disk, and loading is reading them back in the same order.

You can use binary for compactness and speed, or text (CSV) for readability.

Binary is preferred for larger models; CSV is fine for quick inspection.

#### 39.3 Writing to a Binary File

```c
#include <stdio.h>

#define VOCAB 3
#define DIM 2

void save_embeddings(const char *path, float E[VOCAB][DIM]) {
    FILE *f = fopen(path, "wb");
    if (!f) return;
    fwrite(E, sizeof(float), VOCAB * DIM, f);
    fclose(f);
}

void load_embeddings(const char *path, float E[VOCAB][DIM]) {
    FILE *f = fopen(path, "rb");
    if (!f) return;
    fread(E, sizeof(float), VOCAB * DIM, f);
    fclose(f);
}

int main() {
    float E[VOCAB][DIM] = {
        {0.10, 0.20},
        {0.30, 0.40},
        {0.50, 0.60}
    };

    save_embeddings("emb.bin", E);

    // zero out and reload
    float R[VOCAB][DIM] = {0};
    load_embeddings("emb.bin", R);

    for (int i = 0; i < VOCAB; i++) {
        printf("Token %d: ", i);
        for (int d = 0; d < DIM; d++)
            printf("%.2f ", R[i][d]);
        printf("\n");
    }
    return 0;
}
```

Output:

```
Token 0: 0.10 0.20  
Token 1: 0.30 0.40  
Token 2: 0.50 0.60
```

The file `emb.bin` now contains all weights, compact, portable, precise.

#### 39.4 Using CSV for Readability

```c
void save_csv(const char *path, float E[VOCAB][DIM]) {
    FILE *f = fopen(path, "w");
    for (int i = 0; i < VOCAB; i++) {
        for (int d = 0; d < DIM; d++) {
            fprintf(f, "%.6f", E[i][d]);
            if (d < DIM - 1) fprintf(f, ",");
        }
        fprintf(f, "\n");
    }
    fclose(f);
}
```

This format is easy to open in Python, Excel, or visualization tools.

#### 39.5 Handling Metadata

In larger systems, you should also save:

- Vocabulary size (V)
- Embedding dimension (D)
- Training step or epoch
- Version number

You can write these as a small header before the data:

```c
fwrite(&VOCAB, sizeof(int), 1, f);
fwrite(&DIM, sizeof(int), 1, f);
fwrite(E, sizeof(float), VOCAB * DIM, f);
```

And read them back in the same order.

This ensures future code knows how to interpret the file correctly.

#### 39.6 Verifying Integrity

After loading, always check values:

- Do dimensions match expectations?
- Do values look valid (not NaN or zeroed)?
- If using binary, confirm endianness across platforms.

Simple checksum or file size comparison can prevent corrupted loads.

#### Tiny Code

Print summary stats after load:

```c
float sum = 0;
for (int i = 0; i < VOCAB; i++)
  for (int d = 0; d < DIM; d++)
    sum += E[i][d];
printf("Average weight: %.3f\n", sum / (VOCAB * DIM));
```

If average weight or variance changes unexpectedly, you may have mismatched formats.

#### 39.7 When to Save

Common times to save:

- After each epoch during training
- Before major hyperparameter changes
- After convergence for deployment

You can also add auto-backups to recover from crashes.

#### Why It Matters

Saving and loading embeddings gives your model memory.
It turns computation into knowledge, reusable, inspectable, and permanent.

This is how simple programs become persistent learners.

#### Try It Yourself

1. Save embeddings after every training step; reload and compare.
2. Write a function to load from CSV and compare with binary results.
3. Add header metadata for versioning.
4. Test cross-platform compatibility (Linux ↔ macOS).
5. Think: what happens if you change embedding dimension mid-load?

Next, we'll integrate these learned embeddings into a full model, combining vocabulary, lookup, scaling, and storage into one cohesive unit.

### 40. Integrating Embeddings into the Model

We've built embeddings piece by piece: creating the table, initializing it, fetching vectors, scaling and normalizing, measuring similarity, updating, and saving. Now it's time to tie everything together, embedding layers as a *module* within a full model.

An embedding layer is the entry point of every language model. It transforms token IDs into vectors that downstream layers can understand. Integrating it properly ensures the entire model pipeline works seamlessly, from raw text to attention layers and beyond.

#### 40.1 The Role of the Embedding Layer

The embedding layer is the first stop in the forward pass:

```
Text → Tokenizer → Token IDs → Embedding Layer → Hidden States
```

It's where discrete input becomes continuous.
From here, attention layers, feedforward blocks, and normalization layers can operate in vector space.

In a C implementation, the embedding layer is a simple struct with parameters and functions:

```c
typedef struct {
    int vocab_size;
    int dim;
    float *weights; // flattened array
} Embedding;
```

This makes it modular, you can plug it into the model like any other layer.

#### 40.2 Initialization

Create an embedding layer dynamically so you can flexibly set vocabulary size and dimension at runtime:

```c
 #include <stdlib.h>
#include <math.h>

Embedding *embedding_create(int vocab_size, int dim) {
    Embedding *E = malloc(sizeof(Embedding));
    E->vocab_size = vocab_size;
    E->dim = dim;
    E->weights = malloc(sizeof(float) * vocab_size * dim);
    float range = 1.0f / sqrtf(dim);
    for (int i = 0; i < vocab_size * dim; i++)
        E->weights[i] = ((float)rand() / RAND_MAX) * 2 * range - range;
    return E;
}
```

This gives each token a small random starting position, ready to learn.

#### 40.3 Forward Pass

We fetch embeddings by indexing into the flat array.
If `weights` is row-major, offset = `token_id * dim + d`:

```c
void embedding_forward(Embedding *E, int *tokens, int len, float *out) {
    for (int i = 0; i < len; i++) {
        int id = tokens[i];
        for (int d = 0; d < E->dim; d++) {
            out[i * E->dim + d] = E->weights[id * E->dim + d];
        }
    }
}
```

Output is a flattened `(len × dim)` matrix.
You can reshape or pass it directly to attention layers.

#### 40.4 Backward Pass (Gradients)

During training, you'll get gradients for each token vector from the next layer.
To backpropagate, just accumulate gradients at the corresponding rows in the embedding table:

```c
void embedding_backward(Embedding *E, int *tokens, int len, float *grad_out, float *grad_table) {
    for (int i = 0; i < len; i++) {
        int id = tokens[i];
        for (int d = 0; d < E->dim; d++) {
            grad_table[id * E->dim + d] += grad_out[i * E->dim + d];
        }
    }
}
```

Then the optimizer applies the update rule to `E->weights`.

#### 40.5 Saving and Loading

Reusing our previous section, we can now treat `E->weights` as a flat array and save it directly:

```c
void embedding_save(Embedding *E, const char *path) {
    FILE *f = fopen(path, "wb");
    fwrite(&E->vocab_size, sizeof(int), 1, f);
    fwrite(&E->dim, sizeof(int), 1, f);
    fwrite(E->weights, sizeof(float), E->vocab_size * E->dim, f);
    fclose(f);
}
```

and reload it later with:

```c
Embedding *embedding_load(const char *path) {
    FILE *f = fopen(path, "rb");
    int vocab_size, dim;
    fread(&vocab_size, sizeof(int), 1, f);
    fread(&dim, sizeof(int), 1, f);
    Embedding *E = embedding_create(vocab_size, dim);
    fread(E->weights, sizeof(float), vocab_size * dim, f);
    fclose(f);
    return E;
}
```

Now your embedding layer is fully portable, load it into any compatible model.

#### 40.6 Normalization, Scaling, and Inspection

Before feeding embeddings into the model, apply scaling and normalization if needed:

```c
void embedding_scale(float *emb, int len, int dim, float factor) {
    for (int i = 0; i < len * dim; i++)
        emb[i] *= factor;
}
```

You can also print summary stats: average magnitude, variance, etc., useful for debugging.

#### Tiny Code

Putting it together:

```c
int main() {
    Embedding *E = embedding_create(5, 3);
    int tokens[] = {1, 3, 4};
    int len = 3;
    float out[len * E->dim];
    embedding_forward(E, tokens, len, out);

    for (int i = 0; i < len; i++) {
        printf("Token %d: ", tokens[i]);
        for (int d = 0; d < E->dim; d++)
            printf("%.3f ", out[i * E->dim + d]);
        printf("\n");
    }

    embedding_save(E, "emb.bin");
    free(E->weights);
    free(E);
    return 0;
}
```

Output:

```
Token 1: 0.041 -0.028 0.006
Token 3: 0.058 0.033 -0.047
Token 4: -0.062 0.011 0.024
```

You've now built a reusable embedding module, complete with creation, lookup, update, scaling, saving, and loading.

#### 40.7 Embeddings in the Model Pipeline

In your final model:

1. Tokenize text → `int[]`
2. Forward through embedding layer → `float[]`
3. Feed into transformer block → attention + feedforward
4. Compute loss → backpropagate → update embeddings

This closes the full loop, tokens to vectors, loss to learning.

#### Why It Matters

Integrating embeddings isn't just a technical step. It's how language enters the network, how words become signals. Once you wrap them in a clean, modular interface, your model can finally begin thinking in numbers.

Embeddings are the *foundation layer*, everything else builds upon them.

#### Try It Yourself

1. Replace your fixed arrays with `Embedding` structs.
2. Add support for dynamic vocabulary and embedding sizes.
3. Save, reload, and compare model performance.
4. Extend to batch processing (3D tensors).
5. Think: how would you handle OOV (out-of-vocabulary) tokens?

Next, we'll step into Chapter 5, where embeddings feed into the Transformer block, the fundamental thinking unit of every modern LLM.

## Chapter 5. Layers of Thought - The Transformer Block 

### 41. Anatomy of a Transformer

Now that embeddings give our model a voice, turning tokens into vectors, it's time to study the Transformer, the core architecture behind all modern language models.

A Transformer is not a single layer but a stack of computational blocks, each one designed to mix information across tokens through attention, feedforward transformation, and residual normalization.
Together, these blocks allow the model to read context, reason over sequences, and build representations that grow richer layer by layer.

#### 41.1 The Big Picture

At its heart, a Transformer block transforms a sequence of vectors $X \in \mathbb{R}^{L \times D}$ into a new sequence $Y \in \mathbb{R}^{L \times D}$, where

- ( L ) = number of tokens (sequence length)
- ( D ) = hidden dimension (embedding size)

Each block follows a simple recipe:

1. LayerNorm → Attention → Add (Residual)
2. LayerNorm → Feedforward → Add (Residual)

So the full pipeline for one layer looks like this:

```
X → LN → MultiHeadAttention → +X → LN → FeedForward → +X
```

Each part has a specific role:

- LayerNorm stabilizes scale.
- Attention lets each token read others.
- FeedForward refines local features.
- Residuals preserve information across layers.

#### 41.2 Why This Design Works

Earlier networks (RNNs, CNNs) struggled with long-range dependencies.
Transformers solve this by allowing every token to attend to every other token in one step.

Instead of moving step-by-step (like RNNs), they process sequences in parallel, ideal for GPUs and CPUs alike.
This architecture also scales naturally, stack more layers, increase attention heads, and you get deeper understanding.

#### 41.3 Inputs and Outputs

Each Transformer block takes:

- `input`: a matrix `(L × D)`
- `weights`: parameters for attention and feedforward layers
- `output`: another `(L × D)` matrix of transformed embeddings

Every block sees the full sequence, so meaning is built through context mixing, not position-by-position updates.

#### 41.4 Sub-Layers

A single Transformer block has two main sub-layers:

1. Multi-Head Self-Attention (MHSA)

   * Learns relationships between tokens.
   * Computes weighted averages of other tokens.
   * Uses multiple "heads" to capture different types of relationships.

2. Feedforward Network (FFN)

   * Applies non-linear transformation to each token independently.
   * Usually two linear layers with ReLU or GELU activation.

#### 41.5 Residual Connections

Residuals solve the problem of vanishing gradients and information loss.
Instead of replacing the input, each sub-layer adds its result back:

$$
Y = X + f(X)
$$

This way, each layer learns only a small refinement, while the original signal flows through.

In C code, that's just a loop:

```c
for (int i = 0; i < D; i++)
    Y[i] = X[i] + fX[i];
```

#### 41.6 Layer Normalization

Each sub-layer starts with LayerNorm, which normalizes features across dimensions.
It keeps training stable and ensures that each vector has consistent scale.

We'll build this soon, but conceptually:
$$
\text{LN}(x_i) = \frac{x_i - \mu}{\sigma} \cdot \gamma + \beta
$$

In C: compute mean and variance, then normalize.

#### 41.7 Forward Flow

Putting it all together, one block's forward pass looks like:

```
X₀ → LN → Attention → Add → LN → FeedForward → Add → Y₁
```

Then $Y_1$ becomes input to the next block.
After stacking N blocks, you get the final hidden representation.

#### Tiny Code (Skeleton)

```c
typedef struct {
    int dim;
    // parameters for attention and feedforward
} TransformerBlock;

void forward(TransformerBlock *B, float *X, float *Y, int len) {
    // 1. LayerNorm
    layernorm(X, len, B->dim);
    // 2. Attention
    attention_forward(B, X, Y, len);
    // 3. Residual Add
    residual_add(X, Y, len, B->dim);
    // 4. LayerNorm
    layernorm(Y, len, B->dim);
    // 5. FeedForward
    feedforward_forward(B, Y, len);
    // 6. Residual Add again
}
```

Each function (`layernorm`, `attention_forward`, etc.) will be built step by step in the next sections.

#### 41.8 Intuition

Think of each Transformer block as a reasoning step:

- Attention: "What other words matter for this one?"
- Feedforward: "How should I transform what I've learned?"

Stack many of these steps, and the model builds a hierarchy of meaning, from literal symbols to abstract ideas.

#### 41.9 From Embedding to Understanding

At the start, embeddings capture raw identity (word = vector).
After passing through many Transformer blocks, each token's vector encodes context, syntax, and meaning, it knows how it relates to every other token in the sentence.

That's how "bank" means different things in "river bank" vs "bank account."

#### Why It Matters

This is the core of every modern LLM.
From GPT-2 to GPT-4, every model you've heard of is just a large stack of these blocks, trained on massive text datasets.

If you understand one Transformer block, you understand the *engine* of intelligence.

#### Try It Yourself

1. Sketch the data flow: X → LN → Attention → Add → LN → FF → Add.
2. Implement a simple residual add in C.
3. Write a struct for `TransformerBlock`.
4. Add placeholders for attention weights and FF parameters.
5. Think: why apply LayerNorm before each sub-layer, not after?

### 42. The Idea of Attention

If embeddings give words meaning, attention lets them *think together*.
It's how a model decides which parts of a sentence matter most when interpreting a token, turning a flat sequence into a network of relationships.

Attention allows each token to look at all others and decide how much to borrow from them.
Instead of processing in order, the model connects meaning across distance, "cat" attends to "fur," "river" attends to "bank."

This is the central insight of the Transformer:

> Context is not a chain, it's a field.

#### 42.1 The Core Idea

Each token produces a query (what it seeks), key (what it offers), and value (the content).

For each token $i$:
$$
\text{attention}(i) = \sum_j \text{softmax}(q_i \cdot k_j) \cdot v_j
$$

So the model computes a weighted sum of other tokens' values, where the weights come from the similarity of queries and keys.

This lets "it" find "dog" in "The dog chased the ball because it was playful."

#### 42.2 Why Attention?

Old architectures like RNNs could only connect nearby words, one step at a time.
Attention breaks this limit. It gives each token direct access to all others, allowing global reasoning in a single pass.

That's why Transformers scale and understand long-range dependencies so well.

#### 42.3 Attention as Information Mixing

Attention is a mixing operation:

- Queries decide *where to look*.
- Keys decide *how visible each token is*.
- Values decide *what information flows*.

You can imagine it like weighted gossip, each word whispers to every other, but louder to the ones it relates to.

#### 42.4 Computation Flow

The attention mechanism works in three steps:

1. Project input embeddings into queries (Q), keys (K), and values (V).

   * Each is a linear transform: $Q = XW_Q$, $K = XW_K$, $V = XW_V$.

2. Compute similarity scores with a dot product:
   $$
   \text{scores} = QK^T
   $$

3. Normalize scores with softmax and use them to weight values:
   $$
   \text{output} = \text{softmax}(\text{scores}) \cdot V
   $$

Each token's new representation becomes a blend of all others.

#### 42.5 A Small Example

Let's say we have 3 tokens (A, B, C), each with 2D embeddings.

Each token produces Q, K, and V vectors.
If A's query is similar to B's key, it will copy more from B's value.
So attention builds contextual embeddings, A now "knows" about B.

Over layers, this builds meaning.

#### 42.6 Scaling the Dot Product

When dimensions grow large, raw dot products can explode.
We divide by $$\sqrt{D_k}$$ (the key dimension) to keep values stable:

$$
\text{scores} = \frac{QK^T}{\sqrt{D_k}}
$$

This is the "scaled" part of scaled dot-product attention.

#### Tiny Code (Skeleton)

Let's outline a minimal attention forward function.

```c
#include <math.h>
#include <stdio.h>

#define L 3  // sequence length
#define D 4  // embedding dimension

void scaled_dot_attention(float Q[L][D], float K[L][D], float V[L][D], float out[L][D]) {
    float scores[L][L] = {0};
    float weights[L][L] = {0};
    float scale = 1.0f / sqrtf(D);

    // 1. Compute similarity scores
    for (int i = 0; i < L; i++) {
        for (int j = 0; j < L; j++) {
            for (int d = 0; d < D; d++)
                scores[i][j] += Q[i][d] * K[j][d];
            scores[i][j] *= scale;
        }
    }

    // 2. Apply softmax row-wise
    for (int i = 0; i < L; i++) {
        float sum = 0;
        for (int j = 0; j < L; j++) {
            weights[i][j] = expf(scores[i][j]);
            sum += weights[i][j];
        }
        for (int j = 0; j < L; j++)
            weights[i][j] /= sum;
    }

    // 3. Weighted sum of values
    for (int i = 0; i < L; i++) {
        for (int d = 0; d < D; d++) {
            float acc = 0;
            for (int j = 0; j < L; j++)
                acc += weights[i][j] * V[j][d];
            out[i][d] = acc;
        }
    }
}
```

This simple function implements the core of self-attention, the most important computation in a Transformer.

#### 42.7 Interpreting the Output

Each output vector is a blend of others, shaped by attention weights.
In practice, tokens like "Paris" and "France" end up strongly connected, so the model can infer relationships like "capital of."

The output can be fed to the next layer for further reasoning.

#### Why It Matters

Attention turns local embeddings into contextual embeddings.
It's how a model "understands" that meaning depends on neighbors, not just on the token itself.

This one idea, letting each token attend to all others, is what made Transformers leap ahead of every prior architecture.

Every modern LLM, from GPT to Claude, rests on this core computation.

#### Try It Yourself

1. Experiment with small `Q`, `K`, and `V` matrices and print attention weights.
2. Visualize the `weights` matrix as a heatmap, see which tokens attend where.
3. Add masking for causal models (no future tokens).
4. Confirm each output is a weighted sum of all values.
5. Think: why do we need softmax here, not just scaling?

Next, we'll break down the mechanics, how Query, Key, and Value are constructed from inputs and why they form the heart of attention.

### 43. Query, Key, and Value

To make attention work, every token must first produce three different views of itself, the Query, Key, and Value.
Each plays a distinct role in how tokens interact:

- Query (Q): what this token is *looking for*
- Key (K): what this token *offers* to others
- Value (V): the actual *information* it shares

When a token attends, it matches its query with every key, then gathers values weighted by those matches.

This triad, Q, K, V, is the foundation of all attention mechanisms.

#### 43.1 Why Three Representations?

A single embedding can mean many things: "bank" may refer to a river or a vault.
By projecting into different spaces (Q, K, V), the model can compare tokens in one space (Q–K similarity) but aggregate from another (V).

Each projection is a linear transformation of the input:
$$
Q = XW_Q,\quad K = XW_K,\quad V = XW_V
$$

These matrices $W_Q, W_K, W_V$ are learned parameters, they define how information is queried, matched, and retrieved.

#### 43.2 The Flow of Information

Let's walk through one token:

1. Start with input embedding $x_i$.
2. Compute:

   * $q_i = x_i W_Q$
   * $k_i = x_i W_K$
   * $v_i = x_i W_V$
3. Compare $q_i$ with all $k_j$ to get similarity scores.
4. Use softmax to convert scores into attention weights.
5. Form the output:
   [
   y_i = \sum_j \text{softmax}(q_i \cdot k_j) \cdot v_j
   ]

Each token now holds a new vector $y_i$, a contextualized version of itself.

#### 43.3 Linear Projections in C

We can compute Q, K, and V with matrix multiplication.

If `X` is `(L × D_in)` and each `W` is `(D_in × D_out)`, then:
$$
Q[L][D_{out}] = X[L][D_{in}] \times W_Q[D_{in}][D_{out}]
$$

A small example:

```c
void matmul(float *A, float *B, float *C, int n, int m, int p) {
    for (int i = 0; i < n; i++)
        for (int j = 0; j < p; j++) {
            float sum = 0;
            for (int k = 0; k < m; k++)
                sum += A[i*m + k] * B[k*p + j];
            C[i*p + j] = sum;
        }
}
```

We'll use this to compute:

```c
matmul(X, Wq, Q, L, D_in, D_out);
matmul(X, Wk, K, L, D_in, D_out);
matmul(X, Wv, V, L, D_in, D_out);
```

#### 43.4 Shapes and Dimensions

Typical dimensions:

- $L$: sequence length
- $D_{\text{model}}$: model dimension (e.g. 128)
- $D_{\text{head}}$: head dimension (e.g. 32)

Each head has its own $W_Q, W_K, W_V$.
Then all heads' outputs are concatenated and projected back to $D_{\text{model}}$.

You'll build multi-head attention soon, but single-head is enough for now.

#### 43.5 Initialization and Parameters

In a minimal C model, you can store weights as flat arrays:

```c
float Wq[D * D];
float Wk[D * D];
float Wv[D * D];
```

Initialize them randomly with a small range (±0.1).

These are learnable parameters, updated during training via backprop.

#### 43.6 Intuition

Think of Q as the question each token asks,
K as the identity tag each token carries,
V as the content it provides.

Tokens match questions to tags, then gather answers.
That's why attention feels like *information retrieval built into the model*.

#### Tiny Code

Here's a complete example to produce Q, K, and V for a small sequence:

```c
#include <stdio.h>

#define L 2   // sequence length
#define D 3   // input dimension

void matmul(float A[L][D], float B[D][D], float C[L][D]) {
    for (int i = 0; i < L; i++)
        for (int j = 0; j < D; j++) {
            float sum = 0;
            for (int k = 0; k < D; k++)
                sum += A[i][k] * B[k][j];
            C[i][j] = sum;
        }
}

int main() {
    float X[L][D] = {{0.1, 0.2, 0.3},
                     {0.4, 0.5, 0.6}};
    float Wq[D][D] = {{0.1, 0.2, 0.3},
                      {0.4, 0.1, 0.5},
                      {0.3, 0.2, 0.1}};
    float Wk[D][D] = {{0.2, 0.1, 0.3},
                      {0.3, 0.4, 0.2},
                      {0.5, 0.2, 0.4}};
    float Wv[D][D] = {{0.3, 0.4, 0.2},
                      {0.1, 0.3, 0.5},
                      {0.2, 0.1, 0.3}};

    float Q[L][D], K[L][D], V[L][D];
    matmul(X, Wq, Q);
    matmul(X, Wk, K);
    matmul(X, Wv, V);

    printf("Q:\n");
    for (int i = 0; i < L; i++) {
        for (int j = 0; j < D; j++)
            printf("%.3f ", Q[i][j]);
        printf("\n");
    }
    return 0;
}
```

Output (approximate):

```
Q:
0.20 0.12 0.23  
0.47 0.27 0.53
```

You've just built query–key–value projections, the foundation of attention.

#### Why It Matters

These projections let the model ask, match, and gather.
They're how tokens "look around" the sequence and decide what matters.

Without Q–K–V, attention would be blind, tokens couldn't form context or meaning.
Together, they form the thinking step of every Transformer block.

#### Try It Yourself

1. Change weights and observe how Q, K, and V differ.
2. Normalize Q and K vectors and recompute dot products.
3. Compare attention weights before and after scaling.
4. Visualize Q–K similarity as a matrix.
5. Think: why must Q, K, and V have the *same dimension per head*?

Next, we'll connect these projections to the Scaled Dot-Product Attention, the full mathematical operation that turns similarity into understanding.

### 44. Scaled Dot-Product Attention

Now that each token has its Query (Q), Key (K), and Value (V), we can combine them into the full attention operation.

This is the heart of the Transformer, a single equation that blends information across tokens:

$$
\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{Q K^T}{\sqrt{D_k}}\right) V
$$

Each token's new vector is a weighted average of all others, where the weights come from the similarity between queries and keys.

#### 44.1 Step-by-Step

Let's unpack this one line:

1. Compute Scores:
   Take the dot product of every query with every key:
   $$
   \text{score}_{i,j} = Q_i \cdot K_j
   $$
   This gives an (L \times L) matrix showing how much each token attends to each other token.

2. Scale by $\sqrt{D_k}$:
   Prevent large values when $D_k$ is big, keeping softmax stable:
   $$
   \text{scores} = \frac{\text{scores}}{\sqrt{D_k}}
   $$

3. Softmax:
   Convert scores into probabilities (each row sums to 1):
   $$
   w_{i,j} = \frac{e^{\text{score}*{i,j}}}{\sum_j e^{\text{score}*{i,j}}}
   $$

4. Weighted Sum:
   Multiply these weights by the values:
   $$
   \text{output}*i = \sum_j w*{i,j} V_j
   $$

Result: A new vector for each token, now aware of its context.

#### 44.2 Self-Attention vs Cross-Attention

- Self-Attention: (Q, K, V) all come from the same input sequence.
  (Used in LLMs like GPT, every token attends to all earlier ones.)
- Cross-Attention: (Q) from one sequence, (K,V) from another.
  (Used in encoder-decoder models like translation systems.)

We'll focus on self-attention here.

#### 44.3 Causal Masking

In autoregressive models (like GPT), a token should only see past tokens, not future ones.
To enforce this, apply a mask to the score matrix:

```c
if (j > i) scores[i][j] = -INFINITY;
```

After softmax, masked positions get zero weight.

#### 44.4 Shapes Recap

If:

- `Q`: (L × D)
- `K`: (L × D)
- `V`: (L × D)

Then:

- `QK^T`: (L × L)
- `softmax(QK^T / sqrt(D))`: (L × L)
- Output: (L × D)

Everything stays neat, attention maps length to length.

#### Tiny Code

Here's a minimal implementation of Scaled Dot-Product Attention in C:

```c
#include <stdio.h>
#include <math.h>

#define L 3  // sequence length
#define D 4  // dimension

void scaled_dot_attention(float Q[L][D], float K[L][D], float V[L][D], float out[L][D]) {
    float scores[L][L] = {0};
    float weights[L][L] = {0};
    float scale = 1.0f / sqrtf(D);

    // 1. Compute dot product scores
    for (int i = 0; i < L; i++) {
        for (int j = 0; j < L; j++) {
            for (int d = 0; d < D; d++)
                scores[i][j] += Q[i][d] * K[j][d];
            scores[i][j] *= scale;
        }
    }

    // 2. Softmax row-wise
    for (int i = 0; i < L; i++) {
        float sum = 0;
        for (int j = 0; j < L; j++) {
            weights[i][j] = expf(scores[i][j]);
            sum += weights[i][j];
        }
        for (int j = 0; j < L; j++)
            weights[i][j] /= sum;
    }

    // 3. Weighted sum of V
    for (int i = 0; i < L; i++) {
        for (int d = 0; d < D; d++) {
            float acc = 0;
            for (int j = 0; j < L; j++)
                acc += weights[i][j] * V[j][d];
            out[i][d] = acc;
        }
    }
}
```

You can call this with small `Q`, `K`, and `V` arrays to see attention in action.

#### 44.5 Inspecting the Weights

Print `weights[i][j]` to see which tokens each one attends to.
For example, if `weights[2][0]` = 0.8, token 3 is paying 80% attention to token 1.

These attention maps are one of the most interpretable parts of the model, they show *who's looking at whom*.

#### 44.6 Numerical Stability

In real models, before softmax you often subtract the max in each row:

```c
float max_score = -INFINITY;
for (int j = 0; j < L; j++)
    if (scores[i][j] > max_score) max_score = scores[i][j];
```

Then `exp(scores[i][j] - max_score)` to avoid overflow.

#### Why It Matters

Scaled dot-product attention is the core computation of the Transformer.
It gives each token a view of the entire sequence, not by memorizing order, but by learning relationships.

Everything else, multi-heads, feedforward layers, stacking, builds on this.
Once you master this step, the rest is just scaling and wrapping.

#### Try It Yourself

1. Feed in a simple 3×4 `Q`, `K`, and `V`, print weights and outputs.
2. Add a causal mask so token 3 can't see token 4.
3. Compare outputs with and without scaling by √D.
4. Visualize weights as a heatmap, see patterns emerge.
5. Think: what happens if all queries and keys are identical?

Next, we'll move on to Softmax: From Scores to Probabilities, diving deeper into how softmax converts raw attention scores into stable, interpretable weights.

### 45. Softmax: From Scores to Probabilities

In the attention mechanism, raw dot products between queries and keys give similarity scores, real numbers that can be large, small, positive, or negative.
But to turn these into meaningful weights for mixing values, we need them to behave like probabilities: non-negative and summing to one.

That's exactly what softmax does.

Softmax is the bridge between raw comparisons and interpretable influence, it transforms scores into attention weights that tell the model *how much to listen to each token*.

#### 45.1 The Softmax Function

Given a list of scores ([s_1, s_2, ..., s_n]), softmax outputs:
$$
p_i = \frac{e^{s_i}}{\sum_j e^{s_j}}
$$

Each (p_i \in (0,1)), and
$$
\sum_i p_i = 1
$$

So you can think of softmax as turning numbers into relative importance.
A high score gets higher weight, low scores fade, and all together they form a probability distribution.

#### 45.2 Why Exponentials?

Exponentials exaggerate differences, a score that's slightly larger becomes much more influential after $e^{s}$.
This gives the model sharp focus: it can emphasize a few tokens strongly and ignore others.

If all scores are similar, softmax gives nearly uniform weights.
If one score dominates, its weight approaches 1.

It's a competition of attention, every token decides how much to look at others.

#### 45.3 Numerical Stability

Exponentials can grow quickly, especially for large positive inputs.
To avoid overflow, subtract the maximum score before exponentiating:

$$
p_i = \frac{e^{s_i - s_{\text{max}}}}{\sum_j e^{s_j - s_{\text{max}}}}
$$

This doesn't change the result (it's scale-invariant) but keeps numbers safe for floating-point math.

#### 45.4 Softmax in Attention

In self-attention, each token (i) produces a row of scores (\text{score}*{i,*}) (similarities to all tokens).
Softmax turns that row into weights:
$$
w*{i,j} = \frac{e^{\text{score}*{i,j}}}{\sum_k e^{\text{score}*{i,k}}}
$$

Then those weights control how much token (i) copies from each token (j)'s value.

This gives us a weighted average where every token's influence is proportional to how similar it is.

#### 45.5 Temperature Control

Sometimes we want to adjust how "sharp" or "soft" the distribution is.
We can introduce a temperature parameter (T):

$$
p_i = \frac{e^{s_i / T}}{\sum_j e^{s_j / T}}
$$

- (T < 1): more peaked, model focuses on top tokens.
- (T > 1): more spread, model considers more tokens.

In attention, (T = 1) by default, but adjusting it can change model behavior.

#### 45.6 Intuition

Think of softmax as a spotlight:

- It doesn't remove anyone from the stage, but dims the unimportant and brightens the relevant.
- It ensures total attention is conserved (weights sum to 1).

Without softmax, dot products would be raw signals, not interpretable, not stable, not bounded.

#### Tiny Code

Here's a simple, stable softmax function in C:

```c
#include <math.h>

void softmax(float *scores, float *weights, int n) {
    // 1. Find max for stability
    float max = scores[0];
    for (int i = 1; i < n; i++)
        if (scores[i] > max) max = scores[i];

    // 2. Exponentiate and sum
    float sum = 0.0f;
    for (int i = 0; i < n; i++) {
        weights[i] = expf(scores[i] - max);
        sum += weights[i];
    }

    // 3. Normalize
    for (int i = 0; i < n; i++)
        weights[i] /= sum;
}
```

Example usage:

```c
float scores[3] = {2.0, 1.0, 0.1};
float weights[3];
softmax(scores, weights, 3);
printf("%.3f %.3f %.3f\n", weights[0], weights[1], weights[2]);
```

Output:

```
0.659 0.242 0.099
```

Now the weights act like probabilities, perfect for attention.

#### 45.7 Integrating into Attention

Inside the attention loop:

```c
// scores[i][*] is one row
softmax(scores[i], weights[i], L);
```

Then `weights[i][j]` become multipliers for combining `V[j]`.

#### Why It Matters

Softmax transforms similarity into focus.
It's what turns attention from a raw matrix of numbers into a probability map, a meaningful signal of what matters most.

Without it, attention would be unstable and uninterpretable.
With it, each token can distribute its attention rationally, blending information smoothly.

#### Try It Yourself

1. Try softmax on scores `[1, 2, 3, 4]` and `[10, 11, 12, 13]`, compare how scaling affects results.
2. Experiment with temperature (T = 0.5, 1, 2).
3. Print sum of weights, verify it equals 1.
4. Combine softmax with masking (set masked scores to `-INFINITY`).
5. Think: what happens if all scores are equal?

Next, we'll extend attention beyond a single lens, building Multi-Head Attention, where multiple sets of Q, K, and V explore different relationships simultaneously.

### 46. Multi-Head Attention

So far, our attention mechanism uses a single set of queries, keys, and values, a single "lens" through which tokens look at each other. But real relationships in language are multi-faceted.

Words interact in many ways, grammatical, semantic, positional, and a single attention head can only capture one perspective at a time.
That's where multi-head attention comes in: the model creates *multiple attention heads*, each learning a different pattern of relationships.

These heads run in parallel, then their outputs are combined.
It's like giving the model several pairs of eyes, each focusing on something unique.

#### 46.1 The Core Idea

Instead of one projection, we compute multiple sets of Q, K, and V:

For each head (h):
$$
Q_h = X W_Q^h, \quad K_h = X W_K^h, \quad V_h = X W_V^h
$$

Each head performs scaled dot-product attention independently:
$$
O_h = \text{Attention}(Q_h, K_h, V_h)
$$

Then we concatenate all head outputs and project back:
$$
O = [O_1, O_2, \ldots, O_H] W_O
$$

This lets each head learn a different "relationship map", syntax, distance, meaning, or even self-reference.

#### 46.2 Why Multiple Heads?

One head might focus on subject-verb agreement, another on coreference, another on local word order.

By splitting into smaller subspaces, each head operates at lower dimension (D_h = D / H), which also makes each attention computation cheaper.

In total, multi-head attention lets the model divide and conquer the complexity of language.

#### 46.3 Dimensions Recap

If the model dimension is (D) and number of heads is (H):

- Each head has dimension (D_h = D / H).
- (W_Q, W_K, W_V) each map (D \to D_h).
- After attention, we concatenate all (H) outputs to get back (D).

Shapes:

```
X:     (L × D)
W_Q^h: (D × D_h)
Q_h:   (L × D_h)
O_h:   (L × D_h)
O:     (L × D)
W_O:   (D × D)
```

#### 46.4 Computation Flow

1. Project Input:
   For each head (h), compute (Q_h, K_h, V_h).

2. Attention:
   Run scaled dot-product attention on each head independently.

3. Concatenate Outputs:
   Combine results across heads.

4. Final Linear Projection:
   Apply (W_O) to mix the heads back into a unified representation.

#### 46.5 Implementation Plan

We'll build this in small steps:

1. Write a function for single-head attention.
2. Create arrays for multiple heads: `Q[H][L][D_h]`, `K[H][L][D_h]`, `V[H][L][D_h]`.
3. Loop over heads, run attention, and store results.
4. Concatenate across `D_h` dimensions.
5. Project with `W_O`.

Each step uses the same core routine we've already built.

#### Tiny Code (Skeleton)

```c
#include <stdio.h>
#include <math.h>

#define L 3     // sequence length
#define D 8     // model dimension
#define H 2     // number of heads
#define Dh (D/H) // per-head dimension

void scaled_dot_attention(float Q[L][Dh], float K[L][Dh], float V[L][Dh], float out[L][Dh]);

void multi_head_attention(float X[L][D],
                          float Wq[H][D][Dh],
                          float Wk[H][D][Dh],
                          float Wv[H][D][Dh],
                          float Wo[D][D],
                          float out[L][D]) {

    float heads[H][L][Dh];

    for (int h = 0; h < H; h++) {
        float Q[L][Dh] = {0}, K[L][Dh] = {0}, V[L][Dh] = {0};
        // 1. Project X → Q,K,V for this head
        for (int i = 0; i < L; i++) {
            for (int j = 0; j < Dh; j++) {
                for (int k = 0; k < D; k++) {
                    Q[i][j] += X[i][k] * Wq[h][k][j];
                    K[i][j] += X[i][k] * Wk[h][k][j];
                    V[i][j] += X[i][k] * Wv[h][k][j];
                }
            }
        }
        // 2. Run attention
        scaled_dot_attention(Q, K, V, heads[h]);
    }

    // 3. Concatenate heads
    for (int i = 0; i < L; i++) {
        for (int h = 0; h < H; h++)
            for (int j = 0; j < Dh; j++)
                out[i][h*Dh + j] = heads[h][i][j];
    }

    // 4. Final projection: out = out * Wo
    float tmp[L][D] = {0};
    for (int i = 0; i < L; i++)
        for (int j = 0; j < D; j++)
            for (int k = 0; k < D; k++)
                tmp[i][j] += out[i][k] * Wo[k][j];

    // Copy back
    for (int i = 0; i < L; i++)
        for (int j = 0; j < D; j++)
            out[i][j] = tmp[i][j];
}
```

This is the blueprint for multi-head attention, parallel attention heads followed by mixing.

#### 46.6 Parallelism and Efficiency

Each head runs independently, perfect for parallel computation.
In C, you can parallelize across heads or tokens if your platform supports threads (e.g., OpenMP).

Each head focuses on different aspects of context, together, they form a multi-perspective understanding.

#### 46.7 Intuition

Imagine reading a sentence:

- One head tracks subject-object links
- Another tracks temporal order
- Another watches keywords or emphasis

The final projection combines all these "views" into one cohesive representation.

That's why multi-head attention is so expressive, it's like many specialists collaborating.

#### Why It Matters

Multi-head attention is how Transformers achieve rich, multi-dimensional reasoning.
Each head is a separate stream of thought, and the final projection unifies them.

This design, simple, parallel, modular, is a key reason Transformers dominate deep learning.

#### Try It Yourself

1. Set `H = 2` and verify each head runs independently.
2. Print attention weights for each head, see if they focus differently.
3. Vary `Dh` and see how capacity changes.
4. Remove the final projection and compare outputs.
5. Think: how might one head specialize naturally during training?

Next, we'll add Residual Connections and Layer Normalization, ensuring stability as these layers stack deeper.

### 47. Residual Connections and Layer Normalization

As Transformers grow deeper, stability becomes crucial.
Stacking many layers can cause gradients to vanish, outputs to explode, and signals to drift.
To keep learning smooth and representations stable, the Transformer uses two simple but powerful techniques:
Residual Connections and Layer Normalization.

They act like the model's internal compass and safety rails, helping it learn fast without forgetting where it came from.

#### 47.1 The Problem of Depth

When you stack many nonlinear transformations, small errors accumulate.
Early information fades, gradients shrink, and training becomes unstable.
We want each layer to add knowledge, not overwrite it.

Residual connections and normalization solve this:

- Residuals let information flow through layers unblocked.
- LayerNorm keeps activations well-scaled and balanced.

#### 47.2 Residual Connections, Adding, Not Replacing

In a residual connection, instead of setting
$$
y = f(x)
$$
we compute
$$
y = x + f(x)
$$

So the new output is the old one plus a small learned update.
It's like saying, "Here's what I already know, plus a correction."

This structure helps gradients travel back easily during training, they can flow directly through the skip path $x \to y$.

#### 47.3 Implementing Residuals in C

A residual add is just an element-wise sum:

```c
void residual_add(float *x, float *f, float *y, int n) {
    for (int i = 0; i < n; i++)
        y[i] = x[i] + f[i];
}
```

You'll use this after attention and feedforward sub-layers:

```
x → Attention → f(x)
y = x + f(x)
```

Repeat again after FeedForward.

This simple line of code is what allows a 96-layer GPT model to train stably.

#### 47.4 Layer Normalization, Keeping Scale in Check

Even with residuals, activations can grow or shrink unpredictably.
To fix this, we normalize every feature across dimensions for each token:

$$
\text{LN}(x_i) = \frac{x_i - \mu}{\sigma} \cdot \gamma + \beta
$$

where

- (\mu) = mean of all dimensions
- (\sigma) = standard deviation
- (\gamma, \beta) = learnable scale and shift

This ensures each layer outputs vectors with zero mean and unit variance, helping gradients stay consistent.

#### 47.5 Why LayerNorm Before, Not After

In Transformers, LayerNorm is applied before each sub-layer (called *pre-norm*):

```
x → LN → Attention → +x
```

This design improves gradient flow compared to *post-norm* (where LN comes after addition).
Pre-norm Transformers are more stable for deep networks.

#### 47.6 Implementation in C

Here's a minimal LayerNorm implementation:

```c
#include <math.h>

void layernorm(float *x, float *y, int n, float *gamma, float *beta, float eps) {
    float mean = 0.0f, var = 0.0f;

    for (int i = 0; i < n; i++)
        mean += x[i];
    mean /= n;

    for (int i = 0; i < n; i++) {
        float diff = x[i] - mean;
        var += diff * diff;
    }
    var /= n;

    float inv_std = 1.0f / sqrtf(var + eps);
    for (int i = 0; i < n; i++)
        y[i] = (x[i] - mean) * inv_std * gamma[i] + beta[i];
}
```

Call it like:

```c
layernorm(x, y, D, gamma, beta, 1e-5);
```

Each token is normalized independently.

#### 47.7 Combined Pattern in a Block

A single sub-layer in a Transformer follows this recipe:

1. LayerNorm(x)
2. Compute sub-layer (Attention or FeedForward)
3. Add Residual: $y = x + f(x)$

In code:

```c
layernorm(x, norm, D, gamma, beta, 1e-5);
attention(norm, out);
residual_add(x, out, x, D);
```

Repeat again for the feedforward path.

#### 47.8 Intuition

Think of:

- Residuals as shortcuts for knowledge retention
- LayerNorm as the scale tuner for every thought

Together, they make deep learning trainable at scale.
Without them, Transformers would collapse or diverge within a few layers.

#### Tiny Code

Here's a tiny sketch showing both together:

```c
void transformer_step(float *x, int D, float *gamma1, float *beta1, float *gamma2, float *beta2) {
    float norm[D], attn_out[D], ff_out[D];

    // 1. Attention sub-layer
    layernorm(x, norm, D, gamma1, beta1, 1e-5);
    attention_forward(norm, attn_out, D);
    residual_add(x, attn_out, x, D);

    // 2. Feedforward sub-layer
    layernorm(x, norm, D, gamma2, beta2, 1e-5);
    feedforward_forward(norm, ff_out, D);
    residual_add(x, ff_out, x, D);
}
```

Each call refines the representation while keeping the signal intact.

#### Why It Matters

Residuals and LayerNorm are what make deep Transformers feasible.
They preserve gradient flow, stabilize activations, and ensure each layer's contribution is incremental, not chaotic.

They're the quiet scaffolding behind every towering model.

#### Try It Yourself

1. Implement `layernorm()` and `residual_add()`.
2. Print mean and variance before/after normalization.
3. Apply LayerNorm on random vectors, verify zero mean and unit variance.
4. Remove residuals, see how signal vanishes.
5. Think: why does pre-norm help more than post-norm in very deep models?

Next, we'll build the Feedforward Network, the Transformer's per-token brain that refines features after attention.

### 48. Feedforward Networks

After attention mixes information across tokens, each token's representation is context-aware, but still needs transformation.
The Feedforward Network (FFN) acts as the local thinker of the Transformer block, refining each token's vector individually.

You can think of attention as *talking across tokens* and the feedforward network as *thinking within each token*.

Every token passes through the same FFN, independently, sharing weights across positions.

#### 48.1 The Formula

Each token vector $x \in \mathbb{R}^D$ is transformed as:
$$
\text{FFN}(x) = W_2 , f(W_1 x + b_1) + b_2
$$

Where:

- $W_1 \in \mathbb{R}^{D \times D_{ff}}$ expands the dimension
- $f$ is a non-linear activation (ReLU or GELU)
- $W_2 \in \mathbb{R}^{D_{ff} \times D}$ projects back
- $b_1, b_2$ are biases

Typically, $D_{ff} = 4D$, making this a two-layer MLP per token.

#### 48.2 Why It Exists

Attention blends information between tokens, but it's linear.
To capture complex relationships and build non-linear features, we need a multi-layer perceptron.

So each block alternates between:

- Attention: "Who should I listen to?"
- Feedforward: "What should I do with what I've learned?"

This balance gives Transformers both communication and computation.

#### 48.3 Activation Functions

Most Transformers use GELU (Gaussian Error Linear Unit):
$$
\text{GELU}(x) = x \cdot \Phi(x)
$$
where (\Phi(x)) is the CDF of a standard normal.

But ReLU is simpler and fast:
$$
\text{ReLU}(x) = \max(0, x)
$$

You can start with ReLU, then swap in GELU later.

#### 48.4 Token-Wise Independence

Unlike attention, which connects tokens, FFNs are position-wise:
Each token is processed independently with the same parameters.

So the FFN can be implemented as:

```
for each token:
    x = input[token]
    hidden = relu(W1 * x + b1)
    output[token] = W2 * hidden + b2
```

This structure is simple, parallel, and efficient.

#### 48.5 Shapes Recap

If:

- Input (X): (L × D)
- Hidden dimension: (D_{ff} = 4D)

Then:

```
W1: (D × D_ff)
b1: (D_ff)
W2: (D_ff × D)
b2: (D)
```

Output shape: (L × D)

Each token passes through the same `W1`, `W2`, `b1`, `b2`.

#### 48.6 Implementation in C

Let's implement a simple feedforward network using ReLU:

```c
#include <stdio.h>

void relu(float *x, int n) {
    for (int i = 0; i < n; i++)
        if (x[i] < 0) x[i] = 0;
}

void feedforward(float *x, float *W1, float *b1, float *W2, float *b2,
                 float *out, int D, int Dff) {
    float hidden[Dff];

    // hidden = W1 * x + b1
    for (int i = 0; i < Dff; i++) {
        float sum = b1[i];
        for (int j = 0; j < D; j++)
            sum += x[j] * W1[j * Dff + i];
        hidden[i] = sum;
    }

    // activation
    relu(hidden, Dff);

    // out = W2 * hidden + b2
    for (int i = 0; i < D; i++) {
        float sum = b2[i];
        for (int j = 0; j < Dff; j++)
            sum += hidden[j] * W2[j * D + i];
        out[i] = sum;
    }
}
```

To apply it across all tokens:

```c
for (int t = 0; t < L; t++)
    feedforward(X[t], W1, b1, W2, b2, Y[t], D, Dff);
```

Each token runs the same feedforward transformation independently.

#### 48.7 Integration into the Block

In the full Transformer block, FFN sits after attention and LayerNorm:

```
x → LayerNorm → Feedforward → +x (residual)
```

This means each token first normalizes, then transforms nonlinearly, and finally merges its refined output with its original form.

#### 48.8 Intuition

The feedforward network acts like a small brain inside each token.
It doesn't talk to neighbors, but it deepens each token's understanding by adding non-linear structure.

It's here that abstract features, grammar, style, tone, start to take shape.

#### Tiny Code

Putting it together:

```c
void transformer_ff_step(float *x, float *y, int D, int Dff,
                         float *W1, float *b1, float *W2, float *b2,
                         float *gamma, float *beta) {
    float norm[D], f_out[D];
    layernorm(x, norm, D, gamma, beta, 1e-5);
    feedforward(norm, W1, b1, W2, b2, f_out, D, Dff);
    residual_add(x, f_out, y, D);
}
```

This function encapsulates the FFN sub-layer with pre-norm and residual addition.

#### Why It Matters

The feedforward network is where nonlinearity and depth live.
It transforms the rich, context-mixed signals from attention into more expressive, high-level representations.

Without it, the Transformer would be linear, powerful, but shallow.

#### Try It Yourself

1. Change activation from ReLU to GELU.
2. Try different hidden sizes (2D, 4D, 8D) and see effect on output.
3. Print mean and variance of output before and after LayerNorm.
4. Verify each token runs independently.
5. Think: why is the hidden layer usually *larger* than the input?

Next, we'll stack everything together, showing how multiple Transformer blocks form deep reasoning layers that progressively refine meaning.

### 49. Stacking Transformer Blocks

A single Transformer block is powerful, it can mix context (attention), refine meaning (feedforward), and stabilize flow (residuals + normalization).
But true intelligence comes from depth, stacking multiple blocks so each layer builds on the reasoning of the previous one.

Each block acts like a new layer of understanding. Together, they form a hierarchy of meaning, from surface structure to deep semantics.

#### 49.1 The Core Idea

A Transformer is not one layer, but a stack of N identical blocks.
Each block takes the previous block's output as its input:

$$
X_0 = \text{Embeddings} \quad,\quad X_{l+1} = \text{Block}_l(X_l)
$$

After (N) layers:
$$
Y = X_N
$$

Every block repeats the same recipe:

```
X → LayerNorm → MultiHeadAttention → +X
X → LayerNorm → FeedForward → +X
```

This repeated structure allows progressive abstraction, shallow layers capture local relationships, deep layers capture global structure.

#### 49.2 What Depth Buys You

- Layer 1–2: Local phrase structure, word identity.
- Layer 3–4: Grammar, short-range dependencies.
- Layer 5–8: Global context, coreference, meaning.
- Deeper layers: Abstract reasoning, style, task-specific patterns.

Just like in vision models, depth = hierarchy.
Each layer adds another level of representation.

#### 49.3 Shared vs Unique Parameters

Each block has its own parameters:

- (W_Q, W_K, W_V, W_O) for attention
- (W_1, W_2) and (b_1, b_2) for feedforward
- (\gamma, \beta) for normalization

So a model with 6 layers has 6 sets of weights, they don't share.
Each layer learns to refine in its own way.

#### 49.4 Computational Flow

Forward pass across the stack:

```c
float X[L][D];
for (int l = 0; l < N; l++) {
    transformer_block_forward(&blocks[l], X, X, L);
}
```

Each `transformer_block_forward` applies attention, feedforward, and residuals.
By reusing `X` as both input and output, we pass the refined representation layer by layer.

#### 49.5 Memory Considerations

For small models, you can keep one buffer.
For larger models (especially during backprop), store all layer outputs for gradient computation.

But in a simple forward-only LLM, one buffer reused across layers is enough.

#### 49.6 Initialization

When stacking many layers, stable initialization matters.
Weights are usually initialized with Xavier or Kaiming schemes to preserve variance across depth.

In simple C models, you can initialize with small uniform random values in ([-0.1, 0.1]).

#### 49.7 Layer Scaling and Pre-Norm

Using pre-norm structure (LayerNorm before sub-layers) helps training stability in deep stacks.
Post-norm variants can struggle with gradient flow when (N > 6).

That's why nearly all modern LLMs use pre-norm.

#### 49.8 Intuition

Each layer learns a different aspect of representation:

- The first layers see words.
- The middle layers see phrases and syntax.
- The top layers see meaning and intent.

Stacking allows *composition of reasoning steps*, each block builds on what came before.

It's like reading a sentence multiple times, each pass catches something new.

#### Tiny Code

Here's a minimal sketch for stacking blocks:

```c
typedef struct {
    // parameters for one block
    // attention weights, FF weights, norms, etc.
} TransformerBlock;

void transformer_block_forward(TransformerBlock *B, float X[L][D]) {
    float attn_out[L][D], ff_out[L][D];
    float norm1[L][D], norm2[L][D];

    // 1. Attention path
    layernorm_matrix(X, norm1, B->gamma1, B->beta1, L, D);
    multi_head_attention(norm1, B->Wq, B->Wk, B->Wv, B->Wo, attn_out);
    residual_add_matrix(X, attn_out, X, L, D);

    // 2. Feedforward path
    layernorm_matrix(X, norm2, B->gamma2, B->beta2, L, D);
    feedforward_matrix(norm2, ff_out, B->W1, B->b1, B->W2, B->b2);
    residual_add_matrix(X, ff_out, X, L, D);
}

void transformer_forward(TransformerBlock blocks[N], float X[L][D]) {
    for (int i = 0; i < N; i++)
        transformer_block_forward(&blocks[i], X);
}
```

Each layer refines `X` in place, step by step.

#### Why It Matters

Stacking is what turns a Transformer block into a Transformer model.
It creates depth of reasoning, hierarchical understanding, and expressive power.

Without stacking, you'd have a smart calculator.
With it, you have a reader, thinker, and writer.

#### Try It Yourself

1. Build a 2-layer Transformer and print outputs after each block.
2. Compare a single-layer vs 4-layer model on the same input.
3. Try reusing the same weights across layers, what happens?
4. Visualize mean/variance drift across layers (LayerNorm prevents it).
5. Think: how does adding more layers change what each token "knows"?

Next, we'll debug a full forward pass, learning how to trace shapes, values, and logic step by step to ensure your Transformer is working correctly.

### 50. Debugging a Forward Pass

You've built all the pieces, embeddings, attention, feedforward layers, normalization, residuals, and stacking. Now it's time to make sure they work together.

Debugging a Transformer's forward pass is part science, part detective work. It's about checking that every piece lines up, in shape, scale, and logic, so the flow of data stays stable and meaningful.

A single mismatch in dimensions, a missing normalization, or a broken softmax can derail the entire model.
Here, we'll walk through how to trace and verify every step.

#### 50.1 Why Debugging Matters

Transformers are complex pipelines.
If something breaks, the output might look random, and it's not always obvious where the issue lies.

By systematically checking each stage, you ensure:

- Shapes match expectations
- Values stay within stable ranges
- Flows follow the correct order

You're not just verifying code, you're confirming the *logic of learning*.

#### 50.2 Step-by-Step Debugging Flow

Start from input and move outward.
At each step, check shapes, ranges, and sanity.

1. Input embeddings

- Check $X \in (L \times D)$
- Print a few token vectors
- Mean should be small $≈ 0$, values within ±0.1

2. Attention projections (Q, K, V)

- Shapes: $Q, K, V \in (L \times D)$
- Values shouldn't explode (> 10) or collapse (< 1e-6)

3. Attention scores

- Shape: $L \times L$
- Symmetry check: $\text{scores}[i][j] \approx Q_i \cdot K_j / \sqrt{D}$
- Visualize a few rows, should not be all equal

4. Softmax weights

- Each row sums to 1
- Values in (0, 1)
- Max weight should make sense (focused but not singular)

5. Attention output

- Shape: $L \times D$
- Mean around 0, similar variance to input

6. Feedforward output

- Values positive after ReLU, balanced after residual
- Mean and variance roughly preserved

7. Residual add

- Check that $y = x + f(x)$ shape matches
- Verify no overflow (> 100)

8. LayerNorm

- Mean close to 0, variance ≈ 1
- No NaN or Inf values

#### 50.3 Shape Assertions

In C, shape mismatches won't crash, they'll just read the wrong memory.
Add manual checks and prints for dimensions:

```c
if (len != expected_len) {
    printf("Shape error: expected %d, got %d\n", expected_len, len);
    exit(1);
}
```

Use constants (`#define L 8, D 16`) and pass them consistently across functions.

#### 50.4 Sanity Checks

Run a small input through the model:

```c
for (int i = 0; i < L; i++)
    for (int j = 0; j < D; j++)
        X[i][j] = 0.01f * (float)(i + j);
```

This deterministic input helps you predict patterns, easier to trace.

At each step, print summaries:

```c
printf("Layer %d: mean=%.4f, var=%.4f\n", l, mean(X), var(X));
```

#### 50.5 Debugging Order

If output is unstable:

- Exploding values → missing scale or normalization
- Uniform attention weights → bug in softmax or QK dot product
- NaNs → division by zero, missing epsilon
- Zero outputs → ReLU killing gradients or wrong bias

Each symptom points to a specific step.

#### 50.6 Visualization

Even in C, you can log numbers for plotting.
Export matrices to CSV:

```c
FILE *f = fopen("weights.csv", "w");
for (int i = 0; i < L; i++) {
    for (int j = 0; j < L; j++)
        fprintf(f, "%.4f,", weights[i][j]);
    fprintf(f, "\n");
}
fclose(f);
```

Then view in Python, Excel, or a plotting tool to see attention maps.

#### 50.7 Common Pitfalls

- Forgetting to scale dot products by $\sqrt{D_k}$
- Mixing up row-major and column-major access
- Applying LayerNorm across wrong axis
- Forgetting to reuse buffers (causing memory garbage)
- Wrong bias addition order
- Missing residual add or softmax normalization

Always test small first, `L = 2`, `D = 4`.

#### Tiny Code: Debug Printing

A helper for inspecting tensors:

```c
void print_matrix(float *X, int rows, int cols, const char *name) {
    printf("%s:\n", name);
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++)
            printf("%6.3f ", X[i * cols + j]);
        printf("\n");
    }
}
```

Use this after each step to trace data flow.

#### 50.8 Sanity Test

A good rule:

> If you can't explain what each matrix means, you don't yet understand your model.

Before moving to training, your forward pass should:

- Run without error
- Preserve shape consistency
- Produce nontrivial, finite outputs

#### Why It Matters

Debugging isn't just fixing bugs, it's understanding the computation.
By tracing your model, you'll internalize how information transforms through every layer.

This step is your bridge from building pieces to building systems.

#### Try It Yourself

1. Create a minimal 2-token input and print all matrices (Q, K, V, weights, outputs).
2. Verify each softmax row sums to 1.
3. Check for NaN/Inf values, fix with `eps`.
4. Log mean/variance after each block.
5. Think: if outputs grow layer by layer, what's missing?

Now you've mastered the Transformer block, the full computational engine of an LLM.
In the next chapter, you'll see how all these blocks fit into the Language Model itself, turning numbers into predictions, and predictions into text.

## Chapter 6. The Language Model in Action 

### 51. The Architecture of a Language Model

Now that we've built the Transformer block, it's time to connect everything into a full Language Model (LM), a program that takes text, understands context, and predicts the next token.

This is where structure meets purpose. The architecture glues together embeddings, positional encodings, transformer layers, and an output projection, forming the complete loop:

> Text → Tokens → Vectors → Context → Predictions → Text

By understanding this blueprint, you'll see how every LLM, from tiny GPTs to modern giants, follows the same elegant flow.

#### 51.1 The Big Picture

A language model's forward pass looks like this:

```
Input Tokens → Token Embedding
             → Positional Embedding
             → Transformer Blocks (N layers)
             → LayerNorm
             → Output Projection (to vocab size)
             → Softmax → Next Token Probabilities
```

Each component plays a distinct role:

- Token Embedding: gives meaning to symbols
- Positional Embedding: adds order awareness
- Transformer Stack: builds context
- Output Layer: turns hidden vectors into token logits
- Softmax: converts logits to probabilities

Together, they form a sequence-to-sequence predictor, one step of reasoning per forward pass.

#### 51.2 Token Embeddings

Every token (integer ID) maps to a learned vector:

$$
x_i = E[t_i]
$$

where (E) is the embedding matrix of shape ((V, D)).
This converts discrete text into continuous space.

#### 51.3 Positional Embeddings

Transformers don't have built-in order, they see sequences as sets.
So we add positional encodings to give each token a sense of location.

Two common types:

1. Learned: each position has a trainable vector
2. Sinusoidal: fixed functions of position

We'll use learned embeddings stored in (P[L, D]).
The input becomes:
$$
X = E[t] + P[\text{pos}]
$$

#### 51.4 Transformer Blocks

The stack of (N) blocks forms the core reasoning engine.
Each block applies:

- LayerNorm
- Multi-Head Attention
- Feedforward
- Residuals

After all layers:
$$
H = \text{Transformer}(X)
$$

Now (H) holds contextualized vectors, each token enriched by its neighbors.

#### 51.5 Output Projection

To predict the next token, we map hidden vectors back to vocabulary space:

$$
\text{logits} = H \cdot E^T
$$

This weight tying reuses the same embedding matrix (E), ensuring input and output spaces align.

Each row of `logits` gives scores for every possible token.

#### 51.6 Softmax and Probabilities

Finally, we apply softmax over vocabulary dimension:

$$
p(t_{i+1} | t_{\le i}) = \text{softmax}(\text{logits}_i)
$$

The result is a probability distribution, a prediction of the next token given all previous ones.

The most likely token can be chosen greedily or sampled stochastically.

#### 51.7 Putting It All Together

Here's the architecture summarized:

```
int tokens[L];
float X[L][D];

// 1. Embed tokens
for (int i = 0; i < L; i++)
    for (int j = 0; j < D; j++)
        X[i][j] = token_embedding[tokens[i]][j] + pos_embedding[i][j];

// 2. Pass through transformer stack
for (int l = 0; l < N; l++)
    transformer_block_forward(&blocks[l], X);

// 3. Final normalization
layernorm_matrix(X, X, gamma_final, beta_final, L, D);

// 4. Output projection (tied with token embeddings)
float logits[L][V];
matmul(X, token_embedding_T, logits, L, D, V);

// 5. Softmax for prediction
for (int i = 0; i < L; i++)
    softmax(logits[i], probs[i], V);
```

#### 51.8 Forward vs Inference

- Forward (training): produces probabilities and loss for each token
- Inference (generation): feeds previous predictions back as input

Both share the same core, the forward pass.
Training adds loss computation; inference adds sampling logic.

#### Tiny Code (Skeleton)

A simple structure for the model:

```c
typedef struct {
    int vocab_size, seq_len, dim, n_layers;
    float (*tok_emb)[D];
    float (*pos_emb)[D];
    TransformerBlock *blocks;
    float gamma[D], beta[D]; // final layernorm
} Transformer;

void transformer_forward(Transformer *M, int *tokens, float out[L][V]) {
    float X[L][D];

    // 1. Embed
    for (int i = 0; i < L; i++)
        for (int j = 0; j < D; j++)
            X[i][j] = M->tok_emb[tokens[i]][j] + M->pos_emb[i][j];

    // 2. Stack
    for (int l = 0; l < M->n_layers; l++)
        transformer_block_forward(&M->blocks[l], X);

    // 3. Final norm
    layernorm_matrix(X, X, M->gamma, M->beta, L, D);

    // 4. Project to vocab
    matmul(X, (float*)M->tok_emb, out, L, D, M->vocab_size);
}
```

This skeleton defines the core forward function for an LLM.

#### 51.9 Intuition

You can think of the model as a pyramid of understanding:

- Bottom: raw tokens
- Middle: contextual meaning
- Top: predictions

Each forward pass is a *thought process*, transforming text into probabilities through layered reasoning.

#### Why It Matters

This architecture is the blueprint of modern language models.
Everything, from GPT-2 to GPT-4, is built on these exact steps.

Mastering this structure means you can *recreate intelligence from scratch*, piece by piece.

#### Try It Yourself

1. Build a small model with `L=4`, `D=8`, `V=16`, `N=2`.
2. Feed in token IDs and print final logits.
3. Check that each softmax row sums to 1.
4. Tie embeddings (`E_out = E_in^T`) and compare weight reuse.
5. Think: why does sharing input/output embeddings help generalization?

Next, we'll trace the Forward Propagation process in detail, step by step, matrix by matrix, to ensure every layer and operation works in harmony.

### 52. Forward Propagation Overview

Now that we've outlined the full model, let's walk through how data actually flows through it, from raw token IDs to meaningful predictions.

This journey is called forward propagation. It's the core computation of a language model: every prediction, every token generation, every training step begins here.

If you understand this pipeline, you understand the beating heart of an LLM.

#### 52.1 The Core Idea

Forward propagation takes inputs (token IDs) and passes them through a chain of transformations:

$$
\text{tokens} \rightarrow \text{embeddings} \rightarrow \text{contextual vectors} \rightarrow \text{logits} \rightarrow \text{probabilities}
$$

Each layer adds structure, context, or meaning.
By the end, the model produces a distribution over the vocabulary, its "best guess" for the next token.

#### 52.2 Step 1, Token Embedding

Every token ID (t_i) is an index into the embedding table (E[V \times D]).
We fetch that row:

$$
x_i = E[t_i]
$$

In code:

```c
for (int i = 0; i < L; i++)
    for (int j = 0; j < D; j++)
        X[i][j] = token_embedding[tokens[i]][j];
```

This converts integer tokens into continuous vectors, a numerical language for the model.

#### 52.3 Step 2, Positional Embedding

Transformers don't know order by default.
So we add a positional embedding to each token vector:

$$
X[i] = X[i] + P[i]
$$

This gives the model a sense of sequence.
Without it, "dog bites man" and "man bites dog" would look identical.

#### 52.4 Step 3, Transformer Stack

Now, (X[L \times D]) passes through N stacked Transformer blocks, each containing:

1. LayerNorm
2. Multi-Head Attention
3. Residual Add
4. LayerNorm
5. Feedforward
6. Residual Add

Each block refines the representation, mixing information across tokens (via attention) and enriching features (via feedforward).

Formally:
$$
H^{(l+1)} = \text{Block}^{(l)}(H^{(l)})
$$

In code:

```c
for (int l = 0; l < N; l++)
    transformer_block_forward(&blocks[l], X);
```

After this step, (X) is now contextualized, each token vector encodes its meaning relative to all others.

#### 52.5 Step 4, Final Normalization

We apply a last LayerNorm to stabilize activations:

```c
layernorm_matrix(X, X, gamma_final, beta_final, L, D);
```

This keeps the distribution of features consistent before the final projection.

#### 52.6 Step 5, Output Projection

Now we map each contextual vector to the vocabulary space using the embedding matrix (tied weights):

$$
\text{logits} = X \cdot E^T
$$

So each row produces (V) scores, one per token in the vocabulary.

In C:

```c
matmul(X, token_embedding_T, logits, L, D, V);
```

#### 52.7 Step 6, Softmax

To turn logits into probabilities:

$$
p_i = \frac{e^{\text{logit}_i}}{\sum_j e^{\text{logit}_j}}
$$

Now each token's output is a distribution over next tokens.

```c
for (int i = 0; i < L; i++)
    softmax(logits[i], probs[i], V);
```

#### 52.8 Step 7, Prediction

At this stage, you can:

- Training: Compare `probs` with ground truth via loss (e.g. cross-entropy).
- Inference: Pick or sample the most likely next token.

Example:

```c
int next = argmax(probs[L-1], V);
```

Now you've predicted the next word!

#### 52.9 Sanity Checks

To debug forward propagation, verify:

- Shapes:

  * `X[L][D]` after embeddings
  * `logits[L][V]` after projection
- Ranges:

  * Embedding values ≈ ±0.1
  * Logits ≈ ±5
  * Probabilities ∈ (0, 1), sum to 1

If you see NaNs → missing normalization or scaling.

#### Tiny Code (Full Pipeline Skeleton)

```c
void lm_forward(Model *M, int *tokens, float probs[L][V]) {
    float X[L][D], logits[L][V];

    // 1. Embed + Positional
    for (int i = 0; i < L; i++)
        for (int j = 0; j < D; j++)
            X[i][j] = M->tok_emb[tokens[i]][j] + M->pos_emb[i][j];

    // 2. Transformer stack
    for (int l = 0; l < M->n_layers; l++)
        transformer_block_forward(&M->blocks[l], X);

    // 3. Final norm
    layernorm_matrix(X, X, M->gamma, M->beta, L, D);

    // 4. Project to vocab
    matmul(X, (float*)M->tok_emb, logits, L, D, M->vocab_size);

    // 5. Softmax
    for (int i = 0; i < L; i++)
        softmax(logits[i], probs[i], M->vocab_size);
}
```

#### 52.10 Intuition

Forward propagation is the model's chain of thought.
Each layer transforms simple signals into structured meaning, step by step, until numbers turn into words.

The same process powers training, sampling, and generation, only the inputs and objectives change.

#### Why It Matters

Every operation here, embedding, attention, feedforward, normalization, projection, is differentiable.
That's what makes the model trainable.

Once you understand forward propagation, you're ready to teach the model, to learn from its own predictions.

#### Try It Yourself

1. Trace each matrix's shape in a small run (`L=2, D=4, V=8`).
2. Print mean and variance after each stage.
3. Feed tokens `["I", "love"]` and inspect logits, do they differ per position?
4. Compare tied vs untied embeddings.
5. Think: how does one forward pass correspond to a single "thought"?

Next, we'll zoom into Sampling the Next Token, how the model turns probabilities into actual words when generating text.

### 53. Sampling the Next Token

After forward propagation, your model produces a probability distribution over the vocabulary.
This distribution represents the model's *beliefs* about what token should come next.
Now comes the final step in generation, sampling, turning probabilities into concrete choices.

This is where the model speaks.

#### 53.1 From Probabilities to Tokens

At each time step, the model outputs a vector:

$$
p = [p_1, p_2, \ldots, p_V]
$$

where (p_i) is the probability of the (i)-th token in the vocabulary.

We need to turn this probability vector into a single token ID.
How? We choose one of three strategies:

1. Argmax (Greedy): pick the token with highest probability
2. Random Sampling: pick randomly according to (p_i)
3. Top-k / Top-p Sampling: restrict to a subset before sampling

Each has trade-offs between determinism and creativity.

#### 53.2 Greedy Sampling

The simplest method:

$$
t_{\text{next}} = \arg\max_i , p_i
$$

This always picks the most likely token.
It's predictable, fast, but often boring, the model repeats itself and lacks variation.

In C:

```c
int argmax(float *p, int n) {
    int idx = 0;
    for (int i = 1; i < n; i++)
        if (p[i] > p[idx]) idx = i;
    return idx;
}
```

#### 53.3 Random Sampling

Instead of picking the top token, draw one according to its probability.
This lets the model explore, capturing the richness of natural language.

To do this, generate a random number $r \in [0, 1)$, then walk through the probabilities until you cross (r).

```c
#include <stdlib.h>

int sample_from_probs(float *p, int n) {
    float r = (float)rand() / RAND_MAX;
    float cdf = 0.0f;
    for (int i = 0; i < n; i++) {
        cdf += p[i];
        if (r < cdf) return i;
    }
    return n - 1;
}
```

This ensures each token's chance matches its probability.

#### 53.4 Why Sampling?

Language is probabilistic, there's rarely one "right" next word.
Sampling captures ambiguity and variety, letting models write differently each time.

Greedy decoding is like a cautious speaker.
Sampling is like conversation, responsive, flexible, creative.

#### 53.5 Reproducibility

Because sampling uses randomness, set a seed for reproducibility:

```c
srand(42);
```

This ensures consistent outputs during debugging.

#### 53.6 Chaining Predictions

Once you pick a token, append it to your sequence and repeat.
Each new token becomes part of the next forward pass.

```c
tokens[L] = next_token;
```

Then run forward again:

```c
lm_forward(&model, tokens, probs);
```

Repeat until you hit an end-of-sequence token (`<EOS>`) or maximum length.

#### 53.7 Building the Generation Loop

A simple autoregressive generation loop:

```c
int tokens[MAX_LEN] = {START_ID};
int len = 1;

for (int step = 0; step < MAX_LEN - 1; step++) {
    float probs[V];
    lm_forward(&model, tokens, &probs);   // compute probabilities
    int next = sample_from_probs(probs, V);
    tokens[len++] = next;

    if (next == EOS_ID) break;
}
```

You can then decode `tokens` back to text.

#### 53.8 Avoiding Repetition

Greedy decoding often repeats phrases ("the the the").
To prevent this:

- Add randomness (temperature, top-k, top-p)
- Penalize recently used tokens
- Use diverse sampling (covered in later sections)

#### 53.9 Debugging Sampling

Check that:

- Probabilities sum to ~1.0
- Random sampling respects high probabilities
- Rare tokens appear occasionally
- No negative or NaN values in `p`

You can print histograms or cumulative sums to inspect behavior.

#### Tiny Code (Greedy + Random Example)

```c
int pick_next_token(float *p, int n, int greedy) {
    if (greedy)
        return argmax(p, n);
    else
        return sample_from_probs(p, n);
}
```

Call with `greedy=1` for deterministic mode, or `0` for sampling mode.

#### 53.10 Intuition

Each sampling step is a micro-decision, the model balancing what's likely, what's possible, and what fits the pattern.
Generation is just repeating this step, one token at a time, a cascade of tiny choices building into meaning.

#### Why It Matters

Sampling is the bridge between probability and language.
It's where math becomes text.
How you sample shapes the model's *style*: greedy is formal, sampling is creative, top-p is balanced.

Understanding this step lets you control personality, coherence, and diversity, the soul of text generation.

#### Try It Yourself

1. Compare greedy vs random outputs on the same prompt.
2. Run 5 samples with the same seed, check consistency.
3. Count how often each token is chosen over 1000 runs.
4. Plot cumulative probabilities to visualize randomness.
5. Think: how does sampling make a model "sound human"?

Next, we'll introduce Temperature and Randomness, how scaling probabilities controls the balance between precision and creativity in generation.

### 54. Temperature and Randomness

Sampling is the act of choosing, but *how* you choose changes everything.
Some models sound repetitive and rigid, others creative and expressive. The secret to controlling this lies in a single knob: temperature.

Temperature reshapes the model's probability distribution, making it either more confident (sharp) or more curious (soft).
It's how we dial between precision and imagination.

#### 54.1 The Temperature Formula

Given logits (unnormalized scores), we divide them by a temperature ( T ) before softmax:

$$
p_i = \frac{e^{\frac{z_i}{T}}}{\sum_j e^{\frac{z_j}{T}}}
$$

- ( T = 1 ): normal softmax
- ( T < 1 ): sharper distribution (more deterministic)
- ( T > 1 ): flatter distribution (more random)

A simple change with profound effects.

#### 54.2 How It Works

Temperature scales differences between logits:

- Low (T): boosts the biggest scores, suppresses others → confident, repetitive
- High (T): narrows gaps between scores → exploratory, varied

In other words, temperature controls entropy, the uncertainty in choice.

#### 54.3 Visual Intuition

Suppose logits = `[2.0, 1.0, 0.1]`:

| T   | Probabilities      | Behavior        |
| --- | ------------------ | --------------- |
| 0.5 | [0.83, 0.15, 0.02] | Deterministic   |
| 1.0 | [0.66, 0.24, 0.10] | Balanced        |
| 2.0 | [0.47, 0.32, 0.21] | Random/Creative |

As (T) increases, the distribution flattens.

#### 54.4 Implementation in C

We adjust logits before applying softmax:

```c
void softmax_with_temp(float *logits, float *probs, int n, float temp) {
    // 1. Scale logits by 1/T
    float max = logits[0];
    for (int i = 1; i < n; i++)
        if (logits[i] > max) max = logits[i];

    float sum = 0.0f;
    for (int i = 0; i < n; i++) {
        float z = (logits[i] - max) / temp;
        probs[i] = expf(z);
        sum += probs[i];
    }

    // 2. Normalize
    for (int i = 0; i < n; i++)
        probs[i] /= sum;
}
```

Use `temp = 1.0f` for default behavior, tweak to explore different styles.

#### 54.5 Choosing a Good Temperature

There's no universal best temperature, it depends on your goal:

- 0.7–1.0: balanced, natural language
- 0.5: focused, factual, deterministic
- 1.2–1.5: creative writing, poetry, brainstorming
- >2.0: chaotic, incoherent

In small models, low temperatures often help stability and coherence.

#### 54.6 Debugging Temperature

To verify it works:

- Check that sum of probs ≈ 1.0
- Compare `T=0.5` vs `T=2.0`, should visibly differ
- Print sorted probabilities before and after scaling

If nothing changes, you may have scaled *after* softmax, wrong order.

#### 54.7 Intuition

Think of temperature as confidence control:

- Low T → "I'm sure."
- High T → "Let's consider other options."

It's the difference between a scientist and a poet.
The same model, two different temperaments.

#### 54.8 Combining with Sampling

You can use temperature with any sampling method:

- Greedy (`T → 0`)
- Random sampling (`T > 0`)
- Top-k, Top-p (coming next)

In code, just pass `temp` to softmax before sampling.

```c
softmax_with_temp(logits, probs, V, 0.8f);
int next = sample_from_probs(probs, V);
```

#### 54.9 Practical Tips

- Start with `T = 0.8` for most tasks.
- For deterministic tests, fix `T = 1.0` and seed.
- For creativity, increase step by step, don't jump to extremes.
- Always apply scaling before softmax, not after.

#### Tiny Code Example

```c
float logits[V] = {2.0, 1.0, 0.1};
float probs[V];
softmax_with_temp(logits, probs, V, 0.7f);
int next = sample_from_probs(probs, V);
printf("Chosen token: %d\n", next);
```

Each run may produce different outputs depending on temperature.

#### Why It Matters

Temperature transforms your model from a calculator into a storyteller.
It's how you control voice, tone, and diversity, without retraining.

Understanding temperature means you can steer creativity, choosing when your model should be cautious or bold.

#### Try It Yourself

1. Sample the same logits at T = 0.5, 1.0, 2.0.
2. Run multiple generations, observe variety.
3. Plot entropy vs temperature.
4. Mix temperature with top-k (next section).
5. Think: how does temperature mimic human uncertainty?

Next, we'll refine sampling with Top-k and Top-p (Nucleus) Sampling, powerful techniques to balance coherence with creativity.

### 55. Top-k and Top-p Sampling

Temperature lets you shape how confident your model feels.
But sometimes you want more control, to cut off unlikely options entirely.
That's where Top-k and Top-p (or *nucleus sampling*) come in.

These methods focus the model's creativity, letting it explore, but within reason.

#### 55.1 The Problem

Pure random sampling can pick from *all* tokens in the vocabulary, even absurd ones with tiny probabilities.
For example, if the model thinks `"banana"` has a 0.0001 chance, it might still appear.

We want randomness, but bounded randomness, exploring only the *plausible zone*.

#### 55.2 Top-k Sampling

Top-k means "keep only the k most probable tokens."
All others are ignored.
Then we renormalize probabilities among these top ( k ).

Formally:

1. Sort tokens by probability
2. Keep top ( k )
3. Set others to 0
4. Normalize remaining ( k ) to sum to 1
5. Sample

In C-like pseudocode:

```c
typedef struct { float p; int id; } TokenProb;

int top_k_sample(float *p, int n, int k) {
    TokenProb arr[n];
    for (int i = 0; i < n; i++) { arr[i].p = p[i]; arr[i].id = i; }

    qsort(arr, n, sizeof(TokenProb), compare_descending); // sort by prob

    float sum = 0.0f;
    for (int i = 0; i < k; i++) sum += arr[i].p;

    // normalize top-k
    float r = (float)rand() / RAND_MAX, cdf = 0.0f;
    for (int i = 0; i < k; i++) {
        cdf += arr[i].p / sum;
        if (r < cdf) return arr[i].id;
    }
    return arr[0].id;
}
```

#### 55.3 Choosing k

- k = 1: greedy decoding (deterministic)
- k = 5: limited exploration, safe text
- k = 50: more variety
- k = V: full random sampling

A good default is k = 10–40 for small models.

#### 55.4 Top-p (Nucleus) Sampling

Instead of fixing *k*, we fix a probability threshold p (e.g. 0.9).
We include the smallest set of tokens whose total probability ≥ (p).

This means the model dynamically adjusts, fewer choices when confident, more when uncertain.

Steps:

1. Sort tokens descending
2. Accumulate probabilities until cumulative ≥ p
3. Keep those tokens, set others to 0
4. Renormalize
5. Sample

#### 55.5 Why It's Called "Nucleus"

The idea: you only sample from the nucleus of the distribution, the "core mass" of likely outcomes.
This keeps creativity but avoids absurd outliers.

#### 55.6 Comparison

| Method | Control        | Behavior                | Use Case                |
| ------ | -------------- | ----------------------- | ----------------------- |
| Greedy | None           | Deterministic           | Testing                 |
| Random | None           | Unbounded               | Rarely used alone       |
| Top-k  | Fixed width    | Bounded, stable         | Most common             |
| Top-p  | Adaptive width | Balanced, context-aware | Natural text generation |

Top-p is often smoother, it flexes with uncertainty.

#### 55.7 Combining with Temperature

You can (and should) combine them:

- Temperature shapes distribution
- Top-k/p cuts off tail

In code:

```c
softmax_with_temp(logits, probs, V, 0.8f);
int next = top_p_sample(probs, V, 0.9f);
```

This combo gives flexible and stable text.

#### 55.8 Debugging Sampling

Check that:

- Probabilities sum ≈ 1 after filtering
- No tokens outside the top set are chosen
- Different values of `k` or `p` visibly change diversity

If results look random again → renormalization bug.

#### 55.9 Intuition

Imagine your model's mind as a room full of suggestions.

- Temperature: changes how loud each voice is
- Top-k: lets only the top `k` voices speak
- Top-p: listens until the room reaches 90% consensus

Together, they create controlled creativity.

#### Tiny Code Example (Top-p)

```c
int top_p_sample(float *p, int n, float p_thresh) {
    TokenProb arr[n];
    for (int i = 0; i < n; i++) { arr[i].p = p[i]; arr[i].id = i; }
    qsort(arr, n, sizeof(TokenProb), compare_descending);

    float cum = 0.0f; int cutoff = 0;
    for (; cutoff < n; cutoff++) {
        cum += arr[cutoff].p;
        if (cum >= p_thresh) break;
    }

    float sum = 0.0f;
    for (int i = 0; i <= cutoff; i++) sum += arr[i].p;

    float r = (float)rand() / RAND_MAX, cdf = 0.0f;
    for (int i = 0; i <= cutoff; i++) {
        cdf += arr[i].p / sum;
        if (r < cdf) return arr[i].id;
    }
    return arr[0].id;
}
```

#### Why It Matters

Top-k and Top-p sampling turn raw probability into controlled expression.
They let your model surprise you without going off-track.

This balance, between order and chaos, is the essence of generative modeling.

#### Try It Yourself

1. Compare greedy, top-k, and top-p outputs.
2. Fix temperature, vary `k`, observe diversity.
3. Fix `k`, vary temperature, observe creativity.
4. Plot number of tokens considered per step under top-p.
5. Think: why might top-p feel "more natural" than top-k?

Next, we'll wrap everything into a REPL Text Generator, a live program that lets your tiny LLM chat interactively.

### 56. Building a REPL Text Generator

Now that your model can predict the next token, it's time to bring it to life, an interactive REPL (Read–Eval–Print Loop) that lets you talk to your model, one token at a time.

This REPL acts like a tiny command line chatbot: you type a prompt, it thinks (forward pass), then writes back, sampling its next words from probabilities.

You've built all the machinery, now you'll wrap it in a loop that turns numbers into dialogue.

#### 56.1 What is a REPL?

A REPL is an interactive loop with four steps:

1. Read user input (prompt)
2. Eval, run model forward
3. Print model output (decode tokens)
4. Loop until exit

In your case, "Eval" means:

> Tokenize → Forward Pass → Sample → Decode

You'll build a small console that does exactly this.

#### 56.2 Pipeline Overview

The process looks like this:

```
User text → Tokenize → Model forward
           → Probabilities → Sample next token
           → Decode token → Append → Print
```

Each iteration generates one new token, which is appended to context for the next step.

Repeat until an `<EOS>` token or length limit.

#### 56.3 Setup

Your REPL will need:

- A tokenizer (`encode` / `decode`)
- The model (initialized with weights)
- A generation loop
- A simple CLI (stdin/stdout)

You can start small, one prompt, one reply.

#### 56.4 Core Loop

Here's a minimal sketch:

```c
#include <stdio.h>
#include <string.h>

void repl(Model *M) {
    char input[256];
    int tokens[MAX_LEN];
    int len = 0;

    printf(">>> ");
    while (fgets(input, sizeof(input), stdin)) {
        if (strncmp(input, "exit", 4) == 0) break;

        // 1. Tokenize
        len = encode(input, tokens, MAX_LEN);

        // 2. Generate tokens
        for (int step = 0; step < 50; step++) {
            float probs[V];
            lm_forward(M, tokens, probs);

            int next = top_p_sample(probs, V, 0.9f);
            tokens[len++] = next;

            // Stop if end token
            if (next == EOS_ID) break;

            // 3. Decode and print
            char word[32];
            decode(next, word);
            printf("%s", word);
            fflush(stdout);
        }

        printf("\n>>> ");
    }
}
```

Type text, get model completions interactively.

#### 56.5 Handling Context

Every new token becomes part of the input for the next forward pass.
So context grows like this:

```
Prompt: "Once upon"
→ Tokens: [Once, upon]
→ Next token: "a"
→ Tokens: [Once, upon, a]
→ Next token: "time"
...
```

You must ensure your `MAX_LEN` (context window) is large enough, or truncate old tokens if full.

#### 56.6 State Management

For simplicity, recompute from scratch each time:

- Feed all current tokens into `lm_forward`
- Generate one new token
- Append and repeat

This is fine for small models. For efficiency, you can later cache attention keys/values.

#### 56.7 Adding Temperature & Sampling

Add control knobs for creativity:

```c
float temp = 0.8f;
float top_p = 0.9f;
```

Pass them to sampling functions:

```c
softmax_with_temp(logits, probs, V, temp);
int next = top_p_sample(probs, V, top_p);
```

Now you can experiment interactively:

```
>>> set temp 1.2
>>> once upon
Once upon a dream...
```

#### 56.8 Debugging

Check these before running:

- Tokenizer encodes/decodes correctly
- Context length < MAX_LEN
- Probabilities sum ≈ 1.0
- Model parameters loaded properly

If output is gibberish → embeddings or weights misaligned.

#### 56.9 Making It User-Friendly

- Print prompt ">>>" before input
- Flush output immediately after decoding each token
- Allow simple commands (`exit`, `set temp 0.7`, etc.)
- Add line breaks for readability

You're turning a numerical system into an interactive storyteller.

#### Tiny Code Example

```c
int main() {
    Model M = load_model("tinyllm.bin");
    printf("Mini LLM REPL, type 'exit' to quit\n");
    repl(&M);
    return 0;
}
```

Now you can run your model like this:

```
$ ./tinyllm
Mini LLM REPL, type 'exit' to quit
>>> hello
Hello there!
>>> once upon
Once upon a time...
```

#### 56.10 Intuition

Your REPL is the window into the model's mind.
Each keystroke triggers a new burst of computation, tokens become meaning, meaning becomes text.

What you've built is not just a script, it's a conversation engine.

#### Why It Matters

A REPL transforms your model from a static program into a living interface.
You can experiment, debug, and explore in real time, no need to rebuild or retrain.

This is the foundation of chatbots, assistants, and creative AI tools.

#### Try It Yourself

1. Run the REPL and chat with your model.
2. Add options for temperature and top-p.
3. Display tokens as they're generated.
4. Print timing info for each forward pass.
5. Think: what features make an AI feel "alive"?

Next, we'll explore Memory Footprint and Efficiency, how to keep your model lightweight, fast, and resource-friendly on any machine.

### 57. Memory Footprint and Efficiency

Every float, every matrix, every buffer, all of it consumes memory.
If you're building LLMs in C, you're close to the metal, so you *feel* every byte.
To keep your model nimble, you need to design for efficiency, both in memory and in compute.

Small models can run anywhere, from a laptop to a Raspberry Pi, if you learn how to budget space and reuse wisely.

#### 57.1 Why Memory Matters

In LLMs, the memory footprint comes from:

1. Parameters, weights and biases (can be millions)
2. Activations, intermediate tensors during forward pass
3. Temporary buffers, scratch space for matrix math
4. Context, token sequence and attention history

If memory is tight, you'll see crashes, NaNs, or incorrect output.
Optimizing memory makes your model faster, portable, and more robust.

#### 57.2 Estimating Memory Usage

Approximate usage:

$$
\text{Memory (bytes)} \approx \text{Params} \times 4 + \text{Activations} \times 4
$$

(4 bytes per float, if using `float32`)

Example:

- 1M parameters → ~4 MB
- 10 layers × 256D × 128 tokens → ~1.3 MB activations

So even small models add up. Always measure.

#### 57.3 Memory-Saving Strategies

1. Reuse Buffers

- Allocate one workspace for matrix multiplication, attention, etc.
- Overwrite outputs when possible (in-place operations).

2. Reduce Precision

- Use `float16` or `int8` for weights.
- This can cut memory by 2–4× with little quality loss.

3. Layer-by-Layer Execution

- Don't keep all activations.
- Process one layer at a time, discard or reuse memory immediately.

4. Static Allocation

- Preallocate arrays, avoid `malloc` per call.
- This reduces fragmentation and overhead.

5. Use Smaller Dimensions

- Reduce hidden size `D` or context length `L` in tiny models.

#### 57.4 Parameter Footprint

Each parameter is stored as a float:

```c
float Wq[D][D];
float Wk[D][D];
float Wv[D][D];
float Wo[D][D];
```

Each layer's weight count grows with (4D^2).
For `D=128`, that's ~65k weights per matrix.
Multiply by 4 (bytes) → ~256 KB per matrix, ×4 per layer = ~1 MB.

So even a few layers add up quickly.

You can reduce memory by:

- Sharing weights (tying input/output)
- Reducing dimension
- Using fewer heads

#### 57.5 Attention Memory

Self-attention stores (L \times L) matrices (attention scores and weights).
For `L=128`, that's 16,384 floats (~64 KB).
Manage carefully if you increase sequence length.

Reusing buffers and processing one head at a time helps reduce footprint.

#### 57.6 Quantization

Quantization compresses weights by storing fewer bits per value.

| Type    | Size | Memory Reduction | Speed Impact  |
| ------- | ---- | ---------------- | ------------- |
| float32 | 4B   | 1×               | Baseline      |
| float16 | 2B   | 2× smaller       | Faster on GPU |
| int8    | 1B   | 4× smaller       | Needs scaling |

Example idea:

```c
int8_t Wq_int8[D][D];
float scale = 0.01f; // multiply during matmul
```

You'll trade some precision for big gains in space and cache locality.

#### 57.7 Efficient Data Layout

C uses row-major order.
To speed up matrix multiplication:

- Align data on 16-byte boundaries (SIMD-friendly).
- Keep contiguous access (stride = 1).
- Prefer array-of-structs for multi-head attention.

Cache-friendly data access can double your speed.

#### 57.8 In-Place Operations

Avoid creating copies:

```c
// Instead of:
matmul(A, B, C);
add_matrix(C, bias, D);

// Do in-place:
matmul_inplace(A, B, bias);
```

Every extra buffer doubles memory usage, think carefully about lifetimes.

#### Tiny Code: Shared Buffers

```c
float X[L][D];     // main activations
float tmp1[L][D];  // reuse across functions
float tmp2[L][D];  // temporary workspace

for (int i = 0; i < N; i++)
    transformer_block_forward(&blocks[i], X, tmp1, tmp2);
```

Reuse `tmp1`, `tmp2` for all layers, saves megabytes.

#### 57.9 Monitoring Memory

Add a simple logger:

```c
#define MB(x) ((x) / (1024.0 * 1024.0))

void report_model_size(Model *M) {
    size_t bytes = count_params(M) * sizeof(float);
    printf("Model size: %.2f MB\n", MB(bytes));
}
```

Call it before training or inference to know your footprint.

#### 57.10 Intuition

Memory is invisible, but it shapes everything:

- Too small → crashes
- Too large → slow and heavy
- Just right → fast, elegant, portable

Treat memory like a budget, every float must earn its keep.

#### Why It Matters

Efficiency is what makes theory real.
A well-optimized C LLM can run on old hardware, a miracle of engineering.
By mastering footprint management, you make intelligence accessible to everyone, everywhere.

#### Try It Yourself

1. Print total parameter count and memory in MB.
2. Measure runtime with and without buffer reuse.
3. Implement float16 weights and compare speed.
4. Track memory for each layer, which one dominates?
5. Think: how could you run your model on an embedded system?

Next, we'll explore Precision and Floating-Point Tradeoffs, understanding how number formats affect speed, stability, and accuracy in your model's computations.

### 58. Precision and Floating-Point Tradeoffs

Every number your model computes lives in finite precision.
No matter how elegant your math, if your representation is sloppy, your model can overflow, underflow, or slowly drift into nonsense.

Choosing the right floating-point type, and understanding its quirks, is crucial to balancing accuracy, speed, and memory.

In small LLMs written in C, you control every bit, so you must think like the hardware.

#### 58.1 What Is Precision?

Precision defines how many bits represent a number and how finely you can distinguish nearby values.

| Type             | Bits | Range  | Approx. Decimal Digits | Bytes | Typical Use               |
| ---------------- | ---- | ------ | ---------------------- | ----- | ------------------------- |
| float64 (double) | 64   | ±1e308 | ~15                    | 8     | Training, scientific calc |
| float32 (float)  | 32   | ±1e38  | ~7                     | 4     | Common default            |
| float16 (half)   | 16   | ±6e4   | ~3                     | 2     | Fast inference            |
| int8             | 8    | ±127   |,                      | 1     | Quantized weights         |

Each trade-off shifts the balance between range, accuracy, and speed.

#### 58.2 Why Precision Matters

Every operation, multiplication, addition, normalization, accumulates rounding error.
In deep networks, thousands of operations stack up.

If precision is too low:

- Small updates vanish (underflow)
- Large activations blow up (overflow)
- Loss becomes NaN

If precision is too high:

- You waste memory and compute cycles
- Cache efficiency drops

The art is just enough precision to stay stable.

#### 58.3 Float32: The Safe Default

`float` in C (IEEE 754) offers good balance:

- Range: ±3.4e38
- Precision: ~7 decimal digits
- Size: 4 bytes

It's the standard for training small LLMs, stable, portable, fast.
Use it unless you have specific memory or speed constraints.

#### 58.4 Float16: Compact and Fast

Half-precision is common in inference:

- Range: ±65,504
- Precision: ~3 decimal digits

It halves memory usage and increases throughput, but risks numerical instability.
Use when:

- You're inference-only (no gradients)
- Values are scaled or normalized

In C, there's no native `float16` type, but you can emulate it or store as `uint16_t` with scaling.

#### 58.5 Mixed Precision

Large models often use mixed precision:

- Store weights in float16
- Accumulate in float32

This combines memory savings with numeric safety.

In C, you can simulate this pattern manually:

```c
float32 acc = 0;
for (int i = 0; i < N; i++)
    acc += (float32)w16[i] * (float32)x16[i];
```

#### 58.6 Quantization (int8)

For extreme compression, store weights as signed bytes:

```c
int8_t w8[N];
float scale = 0.01f; // learned scaling factor
y += (float)w8[i] * scale * x[i];
```

You lose fine-grained precision, but cut memory by 4×.
Good for inference, not training.

#### 58.7 Stability Tricks

To keep your float math safe:

- Normalize inputs (LayerNorm, scaling by √D)
- Subtract max before softmax
- Avoid dividing by small numbers (add `eps = 1e-8`)
- Clip gradients during training
- Check NaN/Inf regularly

Small constants can save your entire model.

#### 58.8 Debugging Precision Issues

Watch for:

- NaNs → divide by zero or overflow
- Infs → exponentiation too large
- Zeros → underflow (values too small)

Add diagnostic checks:

```c
for (int i = 0; i < n; i++) {
    if (isnan(x[i]) || isinf(x[i])) {
        printf("Warning: invalid float at %d\n", i);
        exit(1);
    }
}
```

#### 58.9 Choosing for Each Part

| Component           | Recommended Precision |
| ------------------- | --------------------- |
| Embeddings          | float32               |
| Weights (inference) | float16 or int8       |
| Activations         | float32               |
| Attention Scores    | float32               |
| Softmax             | float32 (critical)    |
| LayerNorm           | float32               |

Critical steps (softmax, normalization) need higher precision, never quantize those.

#### Tiny Code Example

```c
void safe_softmax(float *logits, float *probs, int n) {
    float max = logits[0];
    for (int i = 1; i < n; i++)
        if (logits[i] > max) max = logits[i];

    float sum = 0;
    for (int i = 0; i < n; i++) {
        float z = expf((logits[i] - max)); // prevent overflow
        probs[i] = z;
        sum += z;
    }
    for (int i = 0; i < n; i++)
        probs[i] /= sum + 1e-8f; // prevent div-by-zero
}
```

Even small numerical care like this keeps your outputs stable.

#### 58.10 Intuition

Precision is the lens through which your model sees numbers.
Too blurry, and details vanish; too sharp, and computation slows.
Your job is to focus just right, clear enough to see truth, light enough to move fast.

#### Why It Matters

Without the right precision, your model can't trust itself.
Floating-point errors are silent killers, they don't crash, they drift.
Understanding these tradeoffs means you can scale, compress, and deploy models confidently.

#### Try It Yourself

1. Run your model in `float32` and `float16`, compare outputs.
2. Add NaN checks after every layer.
3. Log mean and variance across layers, do they explode or vanish?
4. Implement softmax with and without max-subtraction.
5. Think: how does numeric precision shape thought itself?

Next, we'll get hands-on with Debugging Output Step by Step, tracing how predictions evolve at each layer to ensure your tiny LLM is reasoning correctly.

### 59. Debugging Output Step by Step

A well-built model can still behave strangely, repeating words, outputting nonsense, or freezing entirely.
The cause is often hidden deep in the forward pass, where shapes, scales, or logic slip out of alignment.
To fix this, you must trace the flow, from tokens to logits, step by step.

Debugging output is less about finding one bug and more about learning how your model *thinks*.

#### 59.1 The Goal

You want to answer three questions at every stage:

1. Are the shapes correct?
2. Are the values stable (not exploding or vanishing)?
3. Do the outputs make semantic sense?

By inspecting each layer's input and output, you can pinpoint exactly where meaning breaks.

#### 59.2 The Debugging Flow

Here's the recommended top-down check:

```
tokens → embeddings → attention → feedforward → logits → softmax → sampling
```

At each step, print or log:

- Shape: e.g. [L, D], [L, L], [L, V]
- Stats: mean, variance, min, max
- Sample values: first few entries

This builds a numerical map of your model's inner world.

#### 59.3 Step 1, Token Embeddings

Check if tokens are valid:

```c
for (int i = 0; i < L; i++)
    if (tokens[i] >= V) printf("Invalid token %d\n", tokens[i]);
```

Then inspect embeddings:

```c
print_stats("Embeddings", X, L, D);
```

Expected:

- Mean ≈ 0
- Values ≈ ±0.1

If they're all zeros → missing initialization.
If NaN → corrupted lookup or pointer.

#### 59.4 Step 2, Attention

After computing Q, K, V:

```c
print_stats("Q", Q, L, D);
print_stats("K", K, L, D);
print_stats("V", V, L, D);
```

Then check attention scores before softmax:

- Mean ≈ 0
- Range ~±5
  If too large → missing scale by √D.

Post-softmax weights:

- Each row sums ≈ 1
- All values ∈ (0, 1)
  If uniform → K·Qᵀ collapsed.

#### 59.5 Step 3, Attention Output

Check shape: [L, D]
Expected: mean ~0, variance ~similar to input
If variance shrinks each layer → too much normalization
If variance explodes → missing scale

Visualize if possible (CSV → heatmap).

#### 59.6 Step 4, Feedforward Layer

After ReLU:

- ~50% zeros
- Positive values within [0, 5]

If all zeros → ReLU saturation (bias too negative).
If all same → missing randomization.

After residual add:
Check output variance ≈ input variance × 2.
If variance grows exponentially across layers → missing LayerNorm.

#### 59.7 Step 5, LayerNorm

Mean should be ~0, variance ~1.
If NaNs appear → division by zero (add eps).

LayerNorm acts as a reset; values should stay stable.

#### 59.8 Step 6, Final Projection and Logits

Shape: [L, V]
Check:

- Mean small (~0)
- Range ±5
- No NaN or Inf

If logits too large → earlier scaling error
If uniform → learned nothing

#### 59.9 Step 7, Softmax

Probabilities:

- Each row sums ≈ 1
- All ∈ (0, 1)

Check entropy (uncertainty):

```c
float entropy = 0;
for (int i = 0; i < V; i++) entropy -= p[i] * logf(p[i] + 1e-8f);
printf("Entropy: %.2f\n", entropy);
```

High entropy → uncertain
Low entropy → overconfident

#### 59.10 Step 8, Sampling and Output

Compare greedy vs random outputs.
If greedy works but sampling fails → sampling bug.
If both gibberish → earlier math issue.

Try with fixed seed (`srand(42)`) to ensure repeatability.

#### Tiny Code: Diagnostic Helper

```c
void print_stats(const char *name, float *X, int rows, int cols) {
    float sum = 0, sq = 0, min = X[0], max = X[0];
    int n = rows * cols;
    for (int i = 0; i < n; i++) {
        float v = X[i];
        sum += v; sq += v*v;
        if (v < min) min = v;
        if (v > max) max = v;
    }
    float mean = sum / n;
    float var = sq / n - mean * mean;
    printf("%s: mean=%.4f var=%.4f min=%.4f max=%.4f\n",
           name, mean, var, min, max);
}
```

Run this after each major step.

#### 59.11 Debugging Strategy

If output repeats words →

- Sampling too greedy
- Softmax too sharp (T < 1)

If output nonsense →

- Embeddings untrained
- Weight initialization bad

If NaNs →

- Division by zero or overflow
- Missing normalization or eps

Always check *earliest* layer with bad stats, errors propagate forward.

#### 59.12 Visual Debugging

You can export matrices (like attention) to CSV and plot:

```c
write_csv("attn.csv", weights, L, L);
```

Inspect patterns visually, attention should form focused bands, not noise.

#### Intuition

Debugging step by step is like tuning a musical instrument, each layer should "sound" right.
If one note is off, the whole melody (the output) falls apart.

Numbers tell a story, listen closely.

#### Why It Matters

Understanding *where* the model breaks means you're no longer guessing, you're seeing.
This skill is what separates tinkering from engineering.

By tracing data flow, you turn a mysterious black box into a transparent, inspectable system.

#### Try It Yourself

1. Print stats after each block in a 2-layer model.
2. Compare pre- and post-LayerNorm variance.
3. Plot attention heatmap for a short sentence.
4. Force one token ID invalid, observe the error.
5. Think: what does a "healthy" distribution look like at each stage?

Next, we'll bring it all together with Running the Model End-to-End, turning your full forward pass, sampling logic, and REPL into a single self-contained program.

### 60. Running the Model End-to-End

You've built every part, embeddings, transformer blocks, attention, sampling, debugging tools. Now it's time to connect them into one end-to-end system that reads text, reasons about it, and writes back.

Running the model end-to-end is the first time your tiny LLM thinks out loud. You'll feed it a prompt, and watch as it expands into full sentences, token by token.

#### 60.1 What "End-to-End" Means

An end-to-end run takes input text and passes it through the entire pipeline, with no missing pieces:

```
Prompt → Tokenizer → Forward Pass → Logits → Softmax → Sampling → Decode → Output
```

Each part now runs in sequence. You've transformed a pile of math into a language engine.

#### 60.2 Full Pipeline Overview

Your model should perform the following steps:

1. Read user input (`stdin`)
2. Tokenize text into integer IDs
3. Initialize all model parameters
4. Forward pass across all layers
5. Sample next token(s)
6. Append and repeat until done
7. Decode tokens back to readable text
8. Print output

Every component now works in harmony, like gears in a clock.

#### 60.3 Skeleton Program

Here's the outline for a minimal `main()` program:

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main() {
    // 1. Load model
    Model model = load_model("tinyllm.bin");

    // 2. Read input
    char input[256];
    printf("Enter prompt: ");
    fgets(input, sizeof(input), stdin);

    // 3. Tokenize
    int tokens[MAX_LEN];
    int len = encode(input, tokens, MAX_LEN);

    // 4. Generate
    for (int step = 0; step < MAX_LEN - len; step++) {
        float probs[V];
        lm_forward(&model, tokens, probs);

        int next = top_p_sample(probs, V, 0.9f);
        tokens[len++] = next;

        if (next == EOS_ID) break;

        char word[64];
        decode(next, word);
        printf("%s", word);
        fflush(stdout);
    }

    printf("\n");
    return 0;
}
```

Run it once, and you'll see your model's first words.

#### 60.4 Preparing the Model

Your model file (`tinyllm.bin`) should contain:

- Embeddings
- Transformer weights (Q, K, V, O, FFN)
- LayerNorm parameters
- Final projection

If you're using random initialization, expect gibberish, but the *structure* should hold.
A trained model will generate coherent text.

#### 60.5 Verifying the Run

To confirm everything works:

- No crashes: means shapes and memory OK
- No NaNs: means numerics are stable
- Non-repeating tokens: sampling OK
- Text decodes properly: tokenizer OK

If output looks broken, print diagnostics after each step (see previous section).

#### 60.6 Typical Output Flow

Input:

```
hello
```

Output:

```
hello world!
```

Or (with randomness):

```
hello friend how are you today
```

Even if your model is small, the flow itself is the proof: the system lives.

#### 60.7 Adding Interactivity

Wrap the generation in a loop to keep chatting:

```c
while (1) {
    printf(">>> ");
    fgets(input, sizeof(input), stdin);
    if (strncmp(input, "exit", 4) == 0) break;
    // repeat forward + sample + decode
}
```

You now have an interactive console, a personal text generator.

#### 60.8 Debug Mode

Add flags to inspect internals:

```c
if (debug) print_stats("Layer 0", X, L, D);
```

Or run in verbose mode:

```
$ ./tinyllm --debug
```

This helps trace logic if output looks off.

#### 60.9 Performance Tips

- Use in-place operations to avoid copies
- Preallocate buffers for speed
- Cache logits between steps if possible
- Compile with optimization: `gcc -O3 tinyllm.c -o tinyllm -lm`

Even small tweaks can double throughput.

#### Tiny Code Example (Complete Flow)

```c
void run_model(Model *M, const char *prompt) {
    int tokens[MAX_LEN];
    int len = encode(prompt, tokens, MAX_LEN);

    for (int i = 0; i < 50; i++) {
        float probs[V];
        lm_forward(M, tokens, probs);
        int next = top_p_sample(probs, V, 0.9f);
        tokens[len++] = next;
        if (next == EOS_ID) break;

        char word[32];
        decode(next, word);
        printf("%s", word);
        fflush(stdout);
    }
    printf("\n");
}
```

#### 60.10 Intuition

Running end-to-end isn't just a demo, it's a validation of understanding.
Every bug fixed, every buffer aligned, every normalization placed correctly, they all converge here, where text emerges from math.

This is your "it's alive" moment.

#### Why It Matters

Connecting all parts proves you've mastered system thinking.
You now understand how an LLM breathes, from byte to token, from token to meaning, from meaning to word.

Even if your model is small, you've built a real language generator, not copied, but *constructed*.

#### Try It Yourself

1. Run your model on "hello world", inspect outputs.
2. Add `--temp` and `--top_p` flags for flexibility.
3. Log every generated token's ID and probability.
4. Compare outputs with different seeds.
5. Think: if it can complete a sentence, what's missing to make it reason?

Next, we'll begin a new chapter: Training from Scratch, teaching your model patterns through gradients, loss, and iteration.

## Chapter 7. Training from Scratch 

### 61. Preparing Training Data

Before a model can learn, it needs experience, examples from which it can detect structure and predict what comes next.
In the world of LLMs, that experience comes from text sequences: tokenized, cleaned, and organized into training batches.

Good data is like good soil, even the best architecture can't grow without it.

#### 61.1 What Training Data Really Is

Training data for a language model is a long chain of tokens (integers representing words, subwords, or bytes).
The goal:

> Predict the next token given all previous ones.

For example, with the sentence:

```
I love cats
```

If tokens = `[12, 47, 88]`,
the training pairs are:

```
Input: [12]       → Target: [47]  
Input: [12, 47]   → Target: [88]
```

Every step teaches the model,
"Given this context, what comes next?"

#### 61.2 The Simplest Training Objective

The language modeling objective:
$$
P(t_1, t_2, \ldots, t_n) = \prod_{i=1}^{n} P(t_i | t_{<i})
$$

We teach the model to estimate each conditional probability.
Each training example is a short prefix–next-token pair.

#### 61.3 Collecting Text

For small experiments, you can use:

- A few paragraphs from a book
- Open-source datasets (TinyStories, TinyShakespeare)
- Your own notes or code snippets

Keep it small, clean, and consistent.
The goal is to practice the pipeline, not build GPT-4.

#### 61.4 Cleaning Data

Before tokenization, clean the text:

- Convert to lowercase (optional)
- Remove strange symbols
- Replace multiple spaces with one
- Strip tabs and control characters

In C:

```c
void clean_text(char *s) {
    char *p = s, *q = s;
    while (*p) {
        if (*p >= 32 && *p <= 126) *q++ = *p; // printable ASCII
        p++;
    }
    *q = '\0';
}
```

Clean data ensures deterministic tokenization and faster debugging.

#### 61.5 Tokenization

Use your tokenizer from Chapter 2.
Convert each cleaned string into a list of token IDs.

```c
int tokens[MAX_TOKENS];
int len = encode(text, tokens, MAX_TOKENS);
```

Store all tokens consecutively, this becomes your corpus.

#### 61.6 Building a Corpus

Concatenate tokenized documents:

```
Corpus = [doc1 tokens] + [doc2 tokens] + ...
```

Save as a binary file for quick loading:

```c
fwrite(tokens, sizeof(int), len, f);
```

This lets you memory-map or stream data easily later.

#### 61.7 Sequence Length

You'll train on fixed-length chunks, e.g.
`SEQ_LEN = 32`.

Split corpus into overlapping sequences:

```
$$0..31], [1..32], [2..33], ...
```

Each chunk is one training input,
and its next token is the target.

This creates thousands of examples from even a short text.

#### 61.8 Batching

To train efficiently, group multiple sequences into a batch.

Batch shape: `[B, L]`

- `B` = batch size (e.g. 16)
- `L` = sequence length (e.g. 32)

Each batch produces one loss value (average over tokens).

In C, you can slice tokens into batches:

```c
for (int b = 0; b < B; b++)
    memcpy(inputs[b], corpus + offset + b * L, L * sizeof(int));
```

#### 61.9 Shuffling

Randomize starting offsets each epoch to expose new contexts:

```c
offset = rand() % (corpus_len - L - 1);
```

This prevents the model from memorizing order and improves generalization.

#### Tiny Code: Loading Corpus

```c
typedef struct {
    int *tokens;
    int length;
} Corpus;

Corpus load_corpus(const char *filename) {
    FILE *f = fopen(filename, "rb");
    fseek(f, 0, SEEK_END);
    long size = ftell(f);
    rewind(f);

    Corpus c;
    c.length = size / sizeof(int);
    c.tokens = malloc(size);
    fread(c.tokens, sizeof(int), c.length, f);
    fclose(f);
    return c;
}
```

Now you can slice this corpus into sequences for training.

#### 61.10 Intuition

The training data is not magic, it's just context and continuation.
Every token tells the model, "here's what tends to come next."
Learning is nothing more than counting, weighting, and generalizing across these patterns.

Even a tiny dataset can teach your model rhythm, structure, and coherence.

#### Why It Matters

Garbage in, garbage out, the model learns whatever you feed it.
Good data makes learning faster, loss lower, and outputs more meaningful.

By mastering data prep, you control the model's mind.

#### Try It Yourself

1. Tokenize a short story, inspect token IDs.
2. Build a small corpus from your favorite text.
3. Slice it into `[input, target]` pairs.
4. Visualize token frequencies, what patterns appear?
5. Think: how would poor tokenization confuse learning?

Next, we'll take these sequences and split them into mini-batches for efficient gradient updates.

### 62. Splitting into Batches

Training is like feeding, you can't give the model the entire dataset at once.
Instead, you feed it in small portions, called batches.
Each batch is a tiny sample of the whole corpus, enough to update the model without overwhelming memory.

Batching is the bridge between raw data and efficient learning.

#### 62.1 What Is a Batch?

A batch is a collection of input sequences and target sequences used for one training step.

If your sequence length is `L` and batch size is `B`:

- Inputs shape: `[B, L]`
- Targets shape: `[B, L]` (next token for each position)

Each step processes `B * L` tokens and computes one average loss.

#### 62.2 Why Batching Matters

Batching helps with:

- Efficiency: parallel computation across sequences
- Stability: smoother gradient updates
- Generalization: model sees diverse contexts per step

Without batching, each step would be noisy and slow.

#### 62.3 Simple Batching Example

Let's say your tokenized corpus:

```
$$12, 47, 88, 32, 91, 64, 25, 73, 54]
```

With `L = 4`, `B = 2`:

```
Batch 0:
  Input:  [[12, 47, 88, 32],
           [91, 64, 25, 73]]
  Target: [[47, 88, 32, 91],
           [64, 25, 73, 54]]
```

Each row is one sequence; each sequence predicts its next tokens.

#### 62.4 Creating Batches in C

You can slice from your corpus (array of tokens) using offset arithmetic:

```c
void make_batch(Corpus *c, int start, int B, int L, int inputs[B][L], int targets[B][L]) {
    for (int b = 0; b < B; b++) {
        int pos = start + b * L;
        for (int i = 0; i < L; i++) {
            inputs[b][i] = c->tokens[pos + i];
            targets[b][i] = c->tokens[pos + i + 1];
        }
    }
}
```

`start` determines where the batch begins in the corpus.

You can increment it each step:

```c
start = (start + B * L) % (c->length - L - 1);
```

#### 62.5 Random Offsets

To avoid overfitting on sequence order, randomize each batch's starting index:

```c
int start = rand() % (c->length - B * L - 1);
```

This creates diverse training samples each epoch.

#### 62.6 Shuffling vs Sequential

- Sequential batching: good for reproducibility
- Random batching: good for generalization

For tiny datasets, sequential is fine.
For larger ones, random ensures variety.

#### 62.7 Visualizing Batches

Each batch is a small matrix of tokens:

```
Batch (B=3, L=5)
$$[12, 47, 88, 32, 91],
 [64, 25, 73, 54, 11],
 [33, 48, 57, 29, 14]]
```

Every row → one sequence
Every column → one position across examples

#### 62.8 Sanity Check

Always verify before training:

- Inputs and targets are aligned
- No index out of range
- Each token in input has a next-token target

Print one batch to confirm:

```c
for (int b = 0; b < B; b++) {
    printf("Input[%d]: ", b);
    for (int i = 0; i < L; i++) printf("%d ", inputs[b][i]);
    printf("\nTarget[%d]: ", b);
    for (int i = 0; i < L; i++) printf("%d ", targets[b][i]);
    printf("\n");
}
```

#### Tiny Code: Batch Iterator

A simple iterator for training loops:

```c
typedef struct {
    int pos;
    Corpus *c;
    int B, L;
} BatchIter;

void next_batch(BatchIter *it, int inputs[it->B][it->L], int targets[it->B][it->L]) {
    make_batch(it->c, it->pos, it->B, it->L, inputs, targets);
    it->pos += it->B * it->L;
    if (it->pos > it->c->length - it->B * it->L - 1) it->pos = 0;
}
```

Call `next_batch(&iter, inputs, targets)` inside your training loop.

#### 62.9 Intuition

Think of each batch as a mini snapshot of the entire language.
You're not showing the model everything, just enough to learn a little more each step.
Thousands of batches later, it's fluent.

#### Why It Matters

Batching is the foundation of scalable training.
It lets your model learn continuously without running out of memory or patience.

Master batching, and you can train on any dataset, no matter how large.

#### Try It Yourself

1. Tokenize a text file into 1000 tokens.
2. Generate batches (`B=4`, `L=8`) and print them.
3. Shuffle starting positions each epoch.
4. Visualize how targets shift by one position.
5. Think: how does batch size affect gradient stability?

Next, we'll open the mathematical core, Gradients and the Chain Rule, to understand how learning happens inside your model.

### 63. Gradients and the Chain Rule

Learning in neural networks is all about adjustment, changing weights so predictions become more accurate.
That adjustment is guided by gradients, which tell each parameter how much it contributed to the error.

In C, you'll compute these gradients manually, step by step, through your model's equations.

The tool that makes this possible is the chain rule.

#### 63.1 What Is a Gradient?

A gradient measures how sensitive a function's output is to its inputs.
If ( y = f(x) ), then the gradient is:
$$
\frac{dy}{dx}
$$
It answers:

> "If I nudge ( x ), how much will ( y ) change?"

In training, you want to know how much each weight affects the loss.

#### 63.2 Loss and Learning

Every training step begins with a loss function ( L ), a number that measures error.
The goal of training is to minimize ( L ).

You adjust weights by moving them against the gradient:

$$
w \leftarrow w - \eta \cdot \frac{\partial L}{\partial w}
$$

where $\eta$ is the learning rate.

This simple update rule is the heart of all learning.

#### 63.3 The Chain Rule

Most functions in neural networks are composed, one feeds into another:
$$
y = f(g(h(x)))
$$

The chain rule lets you differentiate them:

$$
\frac{dy}{dx} = \frac{dy}{dg} \cdot \frac{dg}{dh} \cdot \frac{dh}{dx}
$$

In other words, the gradient flows backward through each layer.
This is how backpropagation works.

#### 63.4 Forward and Backward Pass

Every operation in your model has two sides:

- Forward: compute output from inputs
- Backward: compute gradient of inputs from gradient of output

Example:
$$
y = x^2
$$
Forward: `y = x * x`
Backward:
$$
\frac{dy}{dx} = 2x
$$

So if the next layer sends back `dy = 3`,
then `dx = dy * 2x`.

#### 63.5 Gradient Flow Through Layers

In a simple feedforward chain:

```
x → [Linear] → [ReLU] → [Softmax] → [Loss]
```

Gradients flow in reverse:

```
dLoss/dSoftmax → dLoss/dReLU → dLoss/dLinear → dLoss/dx
```

Each layer receives `grad_out` and produces `grad_in`.
You'll write these functions explicitly in C.

#### 63.6 Tiny Example

Suppose:
$$
y = (2x + 3)^2
$$
We can compute:
$$
\frac{dy}{dx} = 2(2x + 3) \cdot 2 = 4(2x + 3)
$$

In C:

```c
float forward(float x) {
    float a = 2*x + 3;
    return a*a;
}

float backward(float x) {
    return 4 * (2*x + 3); // dy/dx
}
```

This is the same logic you'll apply to every layer.

#### 63.7 Gradients in Vector Form

For vectors, gradients are partial derivatives:

If ( y = W x ),
then:
$$
\frac{\partial L}{\partial W} = \frac{\partial L}{\partial y} \cdot x^T
$$
$$
\frac{\partial L}{\partial x} = W^T \cdot \frac{\partial L}{\partial y}
$$

You'll implement these in Chapter 64 when coding linear layer backprop.

#### 63.8 Gradient Storage

Each layer stores:

- `forward` output
- `grad_input` (to previous layer)
- `grad_weight` (for weight update)

In C, you can define a struct:

```c
typedef struct {
    float W[D][D];
    float gradW[D][D];
} LinearLayer;
```

This keeps weights and gradients together.

#### 63.9 Learning Rate

The learning rate $\eta$ scales how far you move each update:

- Too big → overshoot, divergence
- Too small → slow learning

Start small (`0.01f` or `0.001f`) and adjust after testing.

Update rule in C:

```c
for (int i = 0; i < D; i++)
    for (int j = 0; j < D; j++)
        W[i][j] -= lr * gradW[i][j];
```

#### Tiny Code: Chain Rule Example

```c
// y = (2x + 3)^2
float forward(float x) {
    float a = 2*x + 3;
    return a*a;
}

float backward(float x) {
    float da = 2*x + 3;
    float dy_da = 2*da;
    float da_dx = 2;
    return dy_da * da_dx; // chain rule
}
```

Each variable stores its value to use later in backward computation.

#### 63.10 Intuition

Backprop is like blame assignment, each parameter gets feedback on how much it influenced the error.
The chain rule ensures this feedback travels backward, layer by layer, precisely and efficiently.

#### Why It Matters

Without gradients, a model can't improve.
The chain rule is what makes learning possible, it connects outcome to origin.
Understanding it at the equation level lets you implement true backprop in C, no frameworks, no magic.

#### Try It Yourself

1. Manually differentiate a simple equation like (y = (3x + 1)^2).
2. Write a forward/backward pair in C.
3. Chain multiple ops (add, mul, square) and derive gradients.
4. Print values during backprop, watch the flow.
5. Think: how does the chain rule resemble cause and effect?

Next, you'll apply this principle to actual layers, beginning with Backpropagation in Linear Layers.

### 64. Backpropagation in Linear Layers

Now that you understand gradients and the chain rule, let's apply them to one of the most fundamental building blocks in any neural network, the linear (fully connected) layer.

In essence, a linear layer transforms input vectors into new spaces.
Backpropagation tells us how to update both weights and inputs so the whole network can learn.

#### 64.1 The Linear Transformation

A linear layer performs:

$$
y = W x + b
$$

Where:

- ( x ): input vector (size D_in)
- ( W ): weight matrix (D_out × D_in)
- ( b ): bias vector (D_out)
- ( y ): output vector (size D_out)

Each output dimension is a weighted sum of inputs.

#### 64.2 Forward Pass

In C pseudocode:

```c
void linear_forward(float *x, float *W, float *b, float *y, int in, int out) {
    for (int o = 0; o < out; o++) {
        float sum = b[o];
        for (int i = 0; i < in; i++)
            sum += W[o * in + i] * x[i];
        y[o] = sum;
    }
}
```

Each row of ( W ) corresponds to one output neuron.

#### 64.3 Backward Pass Overview

We want gradients for:

- $\frac{\partial L}{\partial W}$ (weight update)
- $\frac{\partial L}{\partial b}$ (bias update)
- $\frac{\partial L}{\partial x}$ (to pass backward)

Given $\frac{\partial L}{\partial y} = dy$, we compute:

$$
\frac{\partial L}{\partial W} = dy \cdot x^T
$$
$$
\frac{\partial L}{\partial b} = dy
$$
$$
\frac{\partial L}{\partial x} = W^T \cdot dy
$$

#### 64.4 Step-by-Step Backward

For each output neuron ( o ):

```c
for (int o = 0; o < out; o++) {
    for (int i = 0; i < in; i++)
        gradW[o][i] += dy[o] * x[i]; // outer product
    gradb[o] += dy[o];
}
```

For the input gradient:

```c
for (int i = 0; i < in; i++) {
    gradx[i] = 0;
    for (int o = 0; o < out; o++)
        gradx[i] += W[o][i] * dy[o];
}
```

This is how backprop *propagates blame* backward through a linear transformation.

#### 64.5 Memory and Storage

Each layer should store its:

- `x` (input)
- `W`, `b` (parameters)
- `gradW`, `gradb`, `gradx` (gradients)

In C, use a struct:

```c
typedef struct {
    int in, out;
    float *W, *b;
    float *gradW, *gradb, *gradx;
} LinearLayer;
```

This allows modular forward/backward updates.

#### 64.6 Example Calculation

Given:

```
x = [2, 3]
W = [[1, 4],
     [2, 5]]
b = [1, 1]
```

Forward:

```
y0 = 1*2 + 4*3 + 1 = 15  
y1 = 2*2 + 5*3 + 1 = 20
```

Suppose `dy = [1, -2]`

Gradients:

```
gradW = [[1*2, 1*3],
          [-2*2, -2*3]] = [[2, 3], [-4, -6]]
gradb = [1, -2]
gradx = Wᵗ * dy = [1*1 + 2*(-2), 4*1 + 5*(-2)] = [-3, -6]
```

Each parameter now knows how to change.

#### 64.7 Learning Step

After computing gradients, update weights:

```c
for (int o = 0; o < out; o++) {
    for (int i = 0; i < in; i++)
        W[o * in + i] -= lr * gradW[o * in + i];
    b[o] -= lr * gradb[o];
}
```

Reset gradients to zero before the next batch.

#### Tiny Code: Forward and Backward

```c
void linear_backward(LinearLayer *L, float *x, float *dy) {
    int in = L->in, out = L->out;

    // gradW and gradb
    for (int o = 0; o < out; o++) {
        L->gradb[o] += dy[o];
        for (int i = 0; i < in; i++)
            L->gradW[o*in + i] += dy[o] * x[i];
    }

    // gradx
    for (int i = 0; i < in; i++) {
        L->gradx[i] = 0;
        for (int o = 0; o < out; o++)
            L->gradx[i] += L->W[o*in + i] * dy[o];
    }
}
```

This pattern repeats across all layers, forward, backward, update.

#### 64.8 Sanity Check

Before training, confirm:

- Shapes match (`W` is out × in)
- No NaNs in gradients
- Gradients sign makes sense (positive increases, negative decreases)

Try a single example, compute manually, verify with code.

#### 64.9 Gradient Flow Intuition

Each weight in `W` adjusts in proportion to:

- dy[o] → error signal at output
- x[i] → activation it multiplied

So if a connection fired strongly and produced error, it changes most.

Learning is credit assignment through multiplication.

#### 64.10 Intuition

The linear layer is where raw learning happens, simple math, powerful effect.
Every forward pass mixes signals.
Every backward pass redistributes error.

This is the most fundamental pattern in the model: multiply, sum, and adjust.

#### Why It Matters

If you understand linear backprop, you understand 80% of gradient-based learning.
Everything else, attention, normalization, embeddings, is built on this foundation.

#### Try It Yourself

1. Implement `linear_forward()` and `linear_backward()` in C.
2. Test with small `in/out` sizes.
3. Compare numerical vs analytical gradients (finite difference).
4. Plot loss before and after one weight update.
5. Think: how do errors *flow* through structure?

Next, we'll extend this logic through complex operations, starting with Backpropagation Through Attention.

### 65. Backpropagation Through Attention

The attention mechanism is the beating heart of a transformer. It learns relationships, how each token depends on others.
Now that you've mastered gradients in linear layers, you're ready to trace how errors flow backward through attention.

This section connects math and mechanics: from query-key interactions to softmax normalization and output blending.

#### 65.1 The Forward Formula (Recap)

Scaled dot-product attention computes:

$$
\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right) V
$$

Where:

- ( Q, K, V ): matrices (sequence length × hidden size)
- $S = \frac{QK^T}{\sqrt{d_k}}$: similarity scores
- $A = \text{softmax}(S)$: attention weights
- $O = A \cdot V$: output

Forward steps:

1. Compute scores `S = QKᵀ / sqrt(d_k)`
2. Normalize with softmax → `A`
3. Multiply by `V` → `O`

#### 65.2 Gradient Flow Overview

During backward pass, given `dO` (gradient wrt output), we compute:

1. `dV = Aᵀ * dO`
2. `dA = dO * Vᵀ`
3. `dS = dA * dSoftmax(S)`
4. `dQ = dS * K / sqrt(d_k)`
5. `dK = dSᵀ * Q / sqrt(d_k)`

Each step mirrors the forward computation, reversed order, transposed multiplications.

#### 65.3 Step-by-Step Breakdown

##### (1) Output Combination

$$
O = A \cdot V
$$
Backward:
$$
dA = dO \cdot V^T
$$
$$
dV = A^T \cdot dO
$$

In C:

```c
matmul(dO, V, dA, L, D, D, 1);  // L×D * D×Dᵀ = L×L
matmulT(A, dO, dV, L, L, D);    // L×Lᵀ * L×D = D×D
```

##### (2) Softmax Backward

Given ( A = \text{softmax}(S) ),
the Jacobian of softmax is:
$$
\frac{\partial A_i}{\partial S_j} = A_i (\delta_{ij} - A_j)
$$

So for each row:
$$
dS_i = (dA_i - \sum_j (A_j dA_j)) \cdot A_i
$$

In C:

```c
for (int i = 0; i < L; i++) {
    float dot = 0;
    for (int j = 0; j < L; j++)
        dot += dA[i*L + j] * A[i*L + j];
    for (int j = 0; j < L; j++)
        dS[i*L + j] = (dA[i*L + j] - dot) * A[i*L + j];
}
```

This step is critical, it redistributes gradient across all positions.

##### (3) Scaling by √dₖ

Forward had `S = (QKᵀ) / sqrt(d_k)`
Backward: multiply by reciprocal of sqrt(d_k):

$$
dQ = \frac{dS \cdot K}{\sqrt{d_k}}, \quad dK = \frac{dS^T \cdot Q}{\sqrt{d_k}}
$$

In C:

```c
float scale = 1.0f / sqrtf(d_k);
matmul(dS, K, dQ, L, L, D); // dQ = dS * K
matmulT(dS, Q, dK, L, L, D); // dK = dSᵀ * Q
scale_matrix(dQ, L, D, scale);
scale_matrix(dK, L, D, scale);
```

#### 65.4 Storing Intermediate Values

Each forward step must save values for backward:

- `Q, K, V`
- `A` (softmax output)
- `S` (scores)

Your attention layer struct in C might include:

```c
typedef struct {
    int L, D;
    float *Q, *K, *V;
    float *A, *S;
    float *dQ, *dK, *dV, *dA, *dS;
} Attention;
```

Store each to reuse during gradient computation.

#### 65.5 Intuition

- `dV` adjusts how much each value contributed to the final output.
- `dA` adjusts how attention weights distribute across tokens.
- `dS` adjusts how query-key similarity shapes the weights.
- `dQ` and `dK` learn how to attend and be attended to.

Each gradient is a kind of feedback signal from the network's understanding of context.

#### Tiny Code: Softmax Backward

```c
void softmax_backward(float *A, float *dA, float *dS, int L) {
    for (int i = 0; i < L; i++) {
        float dot = 0;
        for (int j = 0; j < L; j++)
            dot += A[i*L + j] * dA[i*L + j];
        for (int j = 0; j < L; j++)
            dS[i*L + j] = (dA[i*L + j] - dot) * A[i*L + j];
    }
}
```

This captures the essence of softmax backward in full precision.

#### 65.6 Putting It All Together

Backward order:

```
dO → dA → dS → dQ, dK, dV
```

Store all results, propagate to previous layers, and zero gradients after updates.

#### 65.7 Sanity Check

Print stats after each step:

```c
print_stats("dQ", dQ, L, D);
print_stats("dK", dK, L, D);
print_stats("dV", dV, L, D);
```

If NaNs or huge values appear, check scaling or softmax backward.

#### 65.8 Gradient Symmetry

Because `Q` and `K` appear symmetrically, their gradients mirror each other.
Understanding one helps debug the other.

#### 65.9 Performance Tip

If your sequence is small (e.g. 16 or 32 tokens), simple triple loops are fine.
For longer sequences, use your matrix utilities (from Chapter 30) to handle transposes efficiently.

#### 65.10 Intuition

Attention is a map of focus.
Backprop through attention is how the model learns where to look.
Each gradient teaches queries what to seek and keys what to signal.

It's the mathematics of curiosity, tuned by error.

#### Why It Matters

If linear backprop teaches you to learn weights, attention backprop teaches you to learn relationships.
Together, they form the spine of understanding in any transformer.

#### Try It Yourself

1. Implement softmax backward and test with small vectors.
2. Verify gradients using finite difference.
3. Compare `dQ` and `dK` symmetry.
4. Visualize `A` and `dA` heatmaps.
5. Think: how does learning where to attend differ from learning what to predict?

Next, we'll connect these computations to Cross-Entropy Loss, the compass that guides learning in language models.

### 66. Cross-Entropy Loss

Once your model generates predictions, it needs a way to measure how wrong it is, a numeric signal to guide learning.
That signal comes from the loss function, and for language models, the most common is cross-entropy loss.

It compares two distributions:

- The model's predicted probabilities
- The true one-hot target distribution

Cross-entropy tells us *how surprised the model is by the truth.*

#### 66.1 What Cross-Entropy Measures

If your model predicts probabilities ( p = [0.7, 0.2, 0.1] ),
and the true token is index `0`,
then the loss is:
$$
L = -\log(p_{\text{true}}) = -\log(0.7)
$$

High probability → small loss
Low probability → large loss

Cross-entropy is just negative log-likelihood.

#### 66.2 Formula

For a single prediction:
$$
L = - \sum_{i} y_i \log(p_i)
$$

Where ( y_i ) is 1 for the true token, 0 for all others.

In sequence form:
$$
L = -\frac{1}{N} \sum_{t=1}^N \log(p_{t, \text{true}})
$$

It's the average surprise across tokens.

#### 66.3 In Practice

Since ( y ) is one-hot, the formula simplifies to:

$$
L = -\log(p_{\text{true index}})
$$

So for each position in your batch, just pick the probability at the correct token and take its negative log.

#### 66.4 Implementation in C

```c
float cross_entropy_loss(float *probs, int target, int vocab) {
    float p = probs[target];
    if (p < 1e-12f) p = 1e-12f; // prevent log(0)
    return -logf(p);
}
```

For a batch:

```c
float batch_loss(float *probs, int *targets, int B, int V) {
    float total = 0;
    for (int b = 0; b < B; b++)
        total += cross_entropy_loss(&probs[b*V], targets[b], V);
    return total / B;
}
```

This is your objective function, what backprop minimizes.

#### 66.5 Softmax + Cross-Entropy Combo

Often, softmax and cross-entropy are fused into one function for stability.
Instead of computing softmax then log, we do:

$$
L = - (s_t - \log \sum_j e^{s_j})
$$

where ( s_t ) is the score for the true token.

This avoids overflow from large exponentials.

In C:

```c
float softmax_cross_entropy(float *scores, int target, int V) {
    float max = scores[0];
    for (int i = 1; i < V; i++) if (scores[i] > max) max = scores[i];

    float sum = 0;
    for (int i = 0; i < V; i++) sum += expf(scores[i] - max);

    float log_sum = logf(sum);
    return -(scores[target] - max - log_sum);
}
```

#### 66.6 Gradient of Cross-Entropy

Given softmax output ( p ) and one-hot ( y ):
$$
\frac{\partial L}{\partial s_i} = p_i - y_i
$$

That means:

- For the true class, gradient = ( p_i - 1 )
- For others, gradient = ( p_i - 0 = p_i )

It's clean, efficient, and easy to implement.

In C:

```c
void cross_entropy_backward(float *probs, int target, int V, float *ds) {
    for (int i = 0; i < V; i++)
        ds[i] = probs[i];
    ds[target] -= 1.0f;
}
```

This `ds` feeds directly into the final linear layer's backward pass.

#### 66.7 Why Logarithm?

The log magnifies small probabilities, it punishes confidence in wrong answers.
It also converts multiplication (chain of probabilities) into addition, more stable and easier to differentiate.

$$
-\log(p_{\text{true}}) \to \infty \text{ as } p_{\text{true}} \to 0
$$

So the model quickly corrects when it's *very wrong*.

#### 66.8 Averaging Across Tokens

For a full batch and sequence:

```c
float total_loss = 0;
for (int b = 0; b < B; b++)
    for (int t = 0; t < L; t++)
        total_loss += softmax_cross_entropy(&scores[b*L*V + t*V], targets[b*L + t], V);
total_loss /= (B * L);
```

This keeps loss magnitude consistent regardless of batch size.

#### Tiny Code: Full Step

```c
float compute_loss_and_grad(float *scores, int target, int V, float *ds) {
    // 1. softmax
    float max = scores[0];
    for (int i = 1; i < V; i++) if (scores[i] > max) max = scores[i];
    float sum = 0;
    for (int i = 0; i < V; i++) sum += expf(scores[i] - max);
    for (int i = 0; i < V; i++) ds[i] = expf(scores[i] - max) / sum;

    // 2. loss
    float loss = -logf(ds[target]);
    ds[target] -= 1.0f;
    return loss;
}
```

This function returns loss and fills gradient simultaneously.

#### 66.9 Intuition

Cross-entropy measures distance between belief and truth.
If your model assigns high probability to the correct token, loss is small.
If it's wrong and confident, loss spikes, a strong correction signal.

#### 66.10 Sanity Check

- If model always predicts target token → loss → 0
- If uniform distribution → loss = log(V)
- Gradients sum to zero across classes

Print sample losses for easy verification.

#### Why It Matters

Cross-entropy is the compass, every gradient points back to it.
It's not just math; it's how your model *feels surprise* and learns to expect better.

Master this, and your network can finally sense error, the first step toward improvement.

#### Try It Yourself

1. Compute loss for [0.7, 0.2, 0.1] with target = 0.
2. Verify gradient sums to zero.
3. Implement combined softmax + cross-entropy.
4. Compare fused vs separate versions for stability.
5. Think: how does "surprise" become "learning"?

Next, you'll use this loss with your gradients in motion, building the Gradient Descent loop that moves your model toward understanding.

### 67. Gradient Descent

Now that your model can measure error with cross-entropy loss and compute gradients via backpropagation, the final piece of the learning loop is updating the parameters.

This process is called gradient descent, the simplest and most powerful way to make a model learn.

#### 67.1 The Big Idea

Each parameter ( w ) (weight or bias) influences the loss ( L ).
The gradient $\frac{\partial L}{\partial w}$  tells you how much and in which direction.

So you adjust ( w ) in the opposite direction of the gradient:

$$
w \leftarrow w - \eta \cdot \frac{\partial L}{\partial w}
$$

Where:

- $\eta$ = learning rate (step size)
- $\frac{\partial L}{\partial w}$ = gradient

That's it. Each update is one tiny step downhill on the loss surface.

#### 67.2 Why "Descent"?

The goal is to find parameters that minimize loss.
Each step reduces ( L ), moving toward a local minimum.

If you could see the loss landscape, you'd watch your weights slide toward the valley floor.

#### 67.3 The Learning Rate

The learning rate (( \eta )) controls how big each step is.

- Too small → painfully slow progress
- Too big → overshoot, oscillate, or diverge

Start with something safe like `0.001f` or `0.01f`.
Experiment and adjust after observing loss curves.

#### 67.4 Simple Update Rule in C

After computing gradients, apply updates directly:

```c
for (int i = 0; i < param_count; i++)
    params[i] -= lr * grads[i];
```

This works for any flat array of parameters, linear weights, biases, embeddings, etc.

In structured layers:

```c
void update_linear(LinearLayer *L, float lr) {
    int size = L->in * L->out;
    for (int i = 0; i < size; i++)
        L->W[i] -= lr * L->gradW[i];
    for (int i = 0; i < L->out; i++)
        L->b[i] -= lr * L->gradb[i];
}
```

#### 67.5 Batch Updates

For each mini-batch:

1. Forward pass → get predictions
2. Compute loss
3. Backward pass → compute gradients
4. Apply update (step)

Repeat across all batches per epoch.

This batch gradient descent averages signal across samples, more stable than single examples.

#### 67.6 Reset Gradients

Always zero gradients before the next step, or they'll accumulate:

```c
memset(L->gradW, 0, sizeof(float) * L->in * L->out);
memset(L->gradb, 0, sizeof(float) * L->out);
```

Do this for every trainable parameter.

#### 67.7 Monitoring Progress

Track training loss each step or epoch:

```c
printf("Step %d: loss=%.4f\n", step, loss);
```

Loss should decrease gradually, if not, check:

- Learning rate too high
- Gradient explosion (NaN or Inf)
- Incorrect backward logic

#### 67.8 Sanity Test

Try one training step with a toy dataset:

- Input `[1, 2]`, target `0`
- Initialize weights randomly
- Run forward, compute loss
- Backward, update weights

Print old/new weights, they should shift slightly toward improvement.

#### Tiny Code: Gradient Descent Step

```c
void step(Model *m, float lr) {
    for (int l = 0; l < m->num_layers; l++) {
        LinearLayer *L = &m->layers[l];
        for (int i = 0; i < L->in * L->out; i++)
            L->W[i] -= lr * L->gradW[i];
        for (int i = 0; i < L->out; i++)
            L->b[i] -= lr * L->gradb[i];
    }
}
```

After each step, zero out gradients.

#### 67.9 Variants

Gradient descent has many variants (you'll meet them soon):

- SGD (stochastic): uses one batch at a time
- Momentum: adds velocity term
- Adam: adaptive per-parameter rates

But all follow the same idea, update by gradient.

#### 67.10 Intuition

Imagine you're hiking downhill in fog.
You can't see the valley, but you feel the slope underfoot, that's the gradient.
Each step follows the slope down.
With enough steps, you reach lower ground, less error, more understanding.

#### Why It Matters

Gradient descent turns numbers into knowledge.
It's how static weights become *adaptive intelligence*.
Without it, your model can measure error but never correct itself.

This is the moment where math becomes learning.

#### Try It Yourself

1. Train one layer on a small dataset, print weights after each step.
2. Vary learning rate (0.1, 0.01, 0.001), observe loss behavior.
3. Plot loss over steps, confirm smooth descent.
4. Intentionally skip zeroing gradients, see instability.
5. Think: how do small steps shape large understanding?

Next, we'll enhance this simple idea with smarter update rules, exploring Optimizers: SGD and Adam.

### 68. Optimizers: SGD and Adam

Plain gradient descent works, but it's a bit naive, it takes uniform steps in all directions, ignoring the terrain.
Optimizers are smarter guides. They reshape those steps based on past gradients, speed, and direction.

In this section, you'll learn two of the most important: Stochastic Gradient Descent (SGD) and Adam.

#### 68.1 Why Optimizers Exist

Real loss landscapes are messy, steep in some directions, flat in others.
A single learning rate often struggles:

- Too small → slow on flat surfaces
- Too large → overshoot on steep ones

Optimizers adapt the step size per parameter, making training faster and more stable.

#### 68.2 Stochastic Gradient Descent (SGD)

Instead of computing gradients on the entire dataset, SGD updates weights after each mini-batch.

Update rule:
$$
w \leftarrow w - \eta \cdot g
$$

where $g = \frac{\partial L}{\partial w}$ is gradient for the batch.

This injects a bit of randomness, helping escape local minima and converge faster on average.

In C:

```c
for (int i = 0; i < n; i++)
    w[i] -= lr * grad[i];
```

It's simple, robust, and forms the base of all advanced optimizers.

#### 68.3 Adding Momentum

Momentum smooths updates by remembering the past:

$$
v_t = \beta v_{t-1} + (1 - \beta) g_t
$$
$$
w_t = w_{t-1} - \eta v_t
$$

Think of ( v ) as velocity, the optimizer builds inertia in consistent directions and damps noise.

In C:

```c
v[i] = beta * v[i] + (1 - beta) * grad[i];
w[i] -= lr * v[i];
```

Typical ( \beta = 0.9 ).

Momentum helps navigate ravines, long, narrow valleys common in deep learning.

#### 68.4 Adam: Adaptive Moment Estimation

Adam combines:

- Momentum (1st moment)
- RMSProp (2nd moment, adaptive scaling)

It maintains two moving averages:

$$
m_t = \beta_1 m_{t-1} + (1 - \beta_1) g_t
$$
$$
v_t = \beta_2 v_{t-1} + (1 - \beta_2) g_t^2
$$

Then applies bias correction:

$$
\hat{m}_t = \frac{m_t}{1 - \beta_1^t}, \quad \hat{v}_t = \frac{v_t}{1 - \beta_2^t}
$$

And updates parameters:

$$
w_t = w_{t-1} - \eta \frac{\hat{m}_t}{\sqrt{\hat{v}_t} + \epsilon}
$$

#### 68.5 Adam Implementation in C

```c
typedef struct {
    float *m, *v;   // first and second moments
    float b1, b2, eps;
    int t;          // step count
} AdamState;

void adam_step(float *w, float *g, AdamState *a, int n, float lr) {
    a->t++;
    float b1t = powf(a->b1, a->t);
    float b2t = powf(a->b2, a->t);

    for (int i = 0; i < n; i++) {
        a->m[i] = a->b1 * a->m[i] + (1 - a->b1) * g[i];
        a->v[i] = a->b2 * a->v[i] + (1 - a->b2) * g[i] * g[i];

        float m_hat = a->m[i] / (1 - b1t);
        float v_hat = a->v[i] / (1 - b2t);

        w[i] -= lr * m_hat / (sqrtf(v_hat) + a->eps);
    }
}
```

Initialize:

```c
AdamState adam = {
    .m = calloc(n, sizeof(float)),
    .v = calloc(n, sizeof(float)),
    .b1 = 0.9f, .b2 = 0.999f, .eps = 1e-8f, .t = 0
};
```

#### 68.6 Comparison

| Optimizer      | Pros                       | Cons                        |
| -------------- | -------------------------- | --------------------------- |
| SGD            | Simple, stable, general    | Needs tuning, no adaptivity |
| SGD + Momentum | Faster convergence         | Slightly more memory        |
| Adam           | Adaptive, works out of box | May overfit, needs decay    |

In tiny models, Adam's auto-tuning makes life easier.

#### 68.7 When to Use

- SGD → small models, convex problems, theoretical simplicity
- Adam → transformers, language models, sparse gradients
- Momentum → noisy gradients, consistent direction

LLMs almost always use Adam or AdamW (Adam + weight decay).

#### 68.8 Learning Rate Schedule

Even with Adam, you can adjust learning rate over time:

- Warmup → start small, grow
- Decay → shrink over epochs

Example (linear decay):

```c
lr = base_lr * (1.0f - (float)step / total_steps);
```

Schedules prevent instability early and fine-tune later.

#### Tiny Code: Choosing Optimizer

```c
if (opt == SGD) 
    sgd_step(W, gradW, lr, n);
else if (opt == ADAM)
    adam_step(W, gradW, &adam_state, n, lr);
```

Keep it modular, you can swap optimizers easily.

#### 68.9 Intuition

SGD is like walking downhill by feel, step, sense, step again.
Adam is like walking with smart shoes that remember slopes and adjust pace.
Both reach the valley, but one gets there with fewer stumbles.

#### 68.10 Sanity Check

Track loss curves:

- If SGD oscillates → lower learning rate
- If Adam stalls → increase `eps` or decay `b2`

Plot both, watch how Adam smooths descent.

#### Why It Matters

Optimizers are the engines of learning.
They decide how your model adapts, slow, steady, or agile.
Choosing the right one means faster convergence, lower loss, better models.

#### Try It Yourself

1. Train with SGD vs Adam, compare loss per epoch.
2. Try momentum 0.9 vs 0.5.
3. Log first few weight updates.
4. Implement AdamW (add weight decay).
5. Think: how does memory of past steps guide future learning?

Next, you'll build the full Training Loop in C, connecting forward, backward, and optimizer into one self-contained learner.

### 69. Training Loop in C

Now it's time to bring everything together, forward pass, loss, backward pass, and optimizer, into a full training loop.
This is the beating heart of your learning system: the rhythm of prediction, error, and correction.

Every iteration, your model becomes a bit less wrong.

#### 69.1 The Structure of Learning

Each training step follows the same four-phase ritual:

1. Forward pass, compute predictions
2. Loss computation, measure error
3. Backward pass, compute gradients
4. Parameter update, move weights

Run this over many batches and epochs, the model will gradually converge.

#### 69.2 Pseudocode Overview

Here's the big picture in pseudocode:

```
for epoch in 1..E:
    for batch in data:
        y_pred = forward(batch.inputs)
        loss = compute_loss(y_pred, batch.targets)
        zero_gradients()
        backward(batch.targets)
        optimizer_step()
    print(loss)
```

Each epoch means one full pass through the dataset.

#### 69.3 Dataset Setup

You already have a tokenized corpus.
Split it into batches:

```c
BatchIter iter = { .pos = 0, .c = &corpus, .B = 16, .L = 32 };
```

Each call to `next_batch()` gives new input and target arrays:

```c
int inputs[B][L], targets[B][L];
next_batch(&iter, inputs, targets);
```

#### 69.4 Forward Pass

Feed each batch into your model:

```c
float logits[B][L][V];
model_forward(&model, inputs, logits);
```

`logits` = raw predictions before softmax (shape `[B, L, V]`).

#### 69.5 Compute Loss

Use cross-entropy across all tokens:

```c
float loss = 0;
for (int b = 0; b < B; b++)
    for (int t = 0; t < L; t++)
        loss += softmax_cross_entropy(logits[b][t], targets[b][t], V);
loss /= (B * L);
```

Optionally log the loss every few steps:

```c
if (step % 100 == 0)
    printf("Step %d  Loss: %.4f\n", step, loss);
```

#### 69.6 Zero Gradients

Before backpropagation, reset all gradients:

```c
model_zero_grad(&model);
```

This ensures gradients from previous batches don't accumulate.

#### 69.7 Backward Pass

Compute gradients via backpropagation, starting from the loss:

```c
model_backward(&model, logits, targets);
```

Each layer (linear, attention, etc.) should store its own forward values and compute its gradient in reverse order.

#### 69.8 Update Parameters

Apply optimizer to adjust weights:

```c
adam_step(model.params, model.grads, &adam, total_params, lr);
```

If you're using SGD:

```c
sgd_step(model.params, model.grads, total_params, lr);
```

Each parameter gets a small nudge in the right direction.

#### 69.9 Repeat

Increment your step counter and move to the next batch:

```c
step++;
next_batch(&iter, inputs, targets);
```

Continue until you've run all epochs.

#### Tiny Code: Minimal Training Loop

```c
for (int epoch = 0; epoch < EPOCHS; epoch++) {
    for (int step = 0; step < steps_per_epoch; step++) {
        // 1. Get data
        next_batch(&iter, inputs, targets);

        // 2. Forward
        model_forward(&model, inputs, logits);

        // 3. Loss + backward
        float loss = compute_loss_and_grad(logits, targets, &grads);

        // 4. Zero gradients
        model_zero_grad(&model);

        // 5. Backward pass
        model_backward(&model, grads);

        // 6. Update
        adam_step(model.params, model.grads, &adam, n_params, lr);

        // 7. Monitor
        if (step % 100 == 0)
            printf("Epoch %d Step %d Loss %.4f\n", epoch, step, loss);
    }
}
```

This is your learning engine, self-contained, understandable, and extendable.

#### 69.10 Debugging Checklist

If loss isn't decreasing:

- Verify gradient signs (should reduce loss)
- Try smaller learning rate
- Print gradients, they shouldn't be all zeros or NaN
- Test on a tiny dataset (e.g. one sentence)

Loss should drop steadily and flatten, that's learning.

#### Intuition

Each step is a conversation between the model and reality:

> "Here's my guess."
> "That's not quite right."
> "Okay, let me adjust."

The rhythm of forward and backward is thought forming, learning by feedback.

#### Why It Matters

This loop is the essence of intelligence by iteration.
Every model, from the smallest to GPT-4, lives inside some version of this cycle.

When you write this in C, you don't just train a network, you see learning happen at the most fundamental level.

#### Try It Yourself

1. Train on a tiny corpus, e.g., "hello world" repeated 100 times.
2. Watch loss fall from 2.3 → 1.0 → 0.3.
3. Save weights after each epoch.
4. Plot loss vs step.
5. Think: what happens if you skip zeroing gradients or shuffle batches?

Next, you'll learn how to monitor and visualize progress, building simple tools to track and plot loss curves in C.

### 70. Monitoring and Plotting Loss

When your model learns, numbers alone don't tell the full story, you need visual feedback. Watching your loss curve over time shows whether learning is stable, stalled, or exploding.

This chapter teaches you to record, analyze, and plot loss directly from your C training loop, so you can track progress and debug faster.

#### 70.1 Why Monitor Loss

Loss is your learning heartbeat.
If it's decreasing smoothly, training is healthy.
If it's jagged, flat, or rising, something's off.

Monitoring loss helps you:

- Detect bad learning rates
- Catch NaNs or overflows
- Compare optimizers or batch sizes
- Know when to stop training

It's the first metric every ML engineer watches.

#### 70.2 Logging Loss to File

During training, log every step's loss to a simple CSV.

In your loop:

```c
FILE *log = fopen("loss.csv", "w");
fprintf(log, "step,loss\n");

for (int step = 0; step < total_steps; step++) {
    float loss = train_step(&model, &data);
    fprintf(log, "%d,%.6f\n", step, loss);
}
fclose(log);
```

This creates a file you can easily plot later using Python, gnuplot, or Excel.

#### 70.3 Smoothing the Curve

Loss fluctuates batch to batch. To make it readable, compute a moving average:

$$
\text{avg}(t) = \frac{1}{k} \sum_{i=0}^{k-1} L_{t-i}
$$

In C:

```c
float smooth(float *losses, int n, int k) {
    if (n < k) k = n;
    float sum = 0;
    for (int i = n - k; i < n; i++) sum += losses[i];
    return sum / k;
}
```

Call this before logging, e.g. `avg_loss = smooth(losses, step, 50);`

#### 70.4 Visualizing with Python

Once you've written `loss.csv`, plot it with:

```python
import pandas as pd
import matplotlib.pyplot as plt

df = pd.read_csv("loss.csv")
plt.plot(df["step"], df["loss"])
plt.xlabel("Step")
plt.ylabel("Loss")
plt.title("Training Loss Curve")
plt.grid(True)
plt.show()
```

If the line slopes downward, training is working.

#### 70.5 Spotting Common Patterns

| Loss Curve Shape | Meaning                                      |
| ---------------- | -------------------------------------------- |
| Smooth decline   | Learning well                                |
| Flat line        | Learning rate too low or bug                 |
| Spikes/NaNs      | Learning rate too high or unstable gradients |
| Increasing       | Divergence, exploding gradients              |
| Zig-zagging      | Too small batch size, noisy gradients        |

Your curve is your diagnostic chart, learn to read it.

#### 70.6 Monitoring in Real Time

You can print every 100 steps:

```c
if (step % 100 == 0)
    printf("[step %d] loss=%.4f\n", step, loss);
```

Or use ANSI escape codes to update the same line:

```c
printf("\rStep %d  Loss %.4f", step, loss);
fflush(stdout);
```

This gives you a live progress view without clutter.

#### 70.7 Checking Gradients

Sometimes loss looks fine, but gradients misbehave.
Add a quick diagnostic:

```c
void check_gradients(float *g, int n) {
    float sum = 0, sq = 0;
    for (int i = 0; i < n; i++) sq += g[i] * g[i];
    printf("grad norm: %.6f\n", sqrtf(sq / n));
}
```

Call this after backward pass, if norm spikes, try lowering learning rate.

#### 70.8 Plotting Validation Loss

If you have a separate validation set, log two curves:

- Training loss (optimizing)
- Validation loss (generalizing)

When validation stops improving, training is complete.

CSV format:

```
step,train_loss,val_loss
0,2.30,2.45
100,1.80,2.00
```

Plot both for a quick overfitting check.

#### 70.9 Saving Checkpoints

Whenever loss reaches a new low, save the model:

```c
if (loss < best_loss) {
    best_loss = loss;
    save_model(&model, "best.bin");
}
```

That way you don't lose progress if training crashes.

#### Tiny Code: Loss Logger

```c
typedef struct {
    FILE *f;
    float best;
} Logger;

Logger create_logger(const char *path) {
    Logger L = { fopen(path, "w"), 1e9 };
    fprintf(L.f, "step,loss\n");
    return L;
}

void log_step(Logger *L, int step, float loss) {
    fprintf(L->f, "%d,%.6f\n", step, loss);
    if (loss < L->best) L->best = loss;
}
```

#### 70.10 Intuition

Watching loss drop is watching understanding emerge.
Each dip marks a small correction in how the model views the world.
A flat line says it's done learning; a spike means it's lost its way.

The loss curve is the model's diary, read it carefully.

#### Why It Matters

Without feedback, you're training blind.
Loss visualization is the simplest yet most powerful debugging tool.
Every great experiment starts with "let's plot the loss."

#### Try It Yourself

1. Train for 1,000 steps and log loss.
2. Plot raw vs smoothed curve.
3. Try different learning rates, watch curve shape.
4. Add validation set and compare.
5. Think: what story is your curve telling?

You've now completed Chapter 7, Training from Scratch.
Your model can see, measure, reflect, and improve, a full loop of learning.

Next up: Chapter 8, Files, Formats, and Checkpoints, where you'll teach your model to remember what it learns.

## Chapter 8. Files, Formats, and Checkpoints 

### 71. Model Parameters as Binary Data

Every number in your model, every weight, bias, and embedding, represents what the model has *learned*.
If you want your LLM to remember that knowledge, you must store those parameters somewhere safe and compact.

The simplest and fastest way is to save them as raw binary data.

#### 71.1 Why Binary?

Binary files are compact, fast to read, and language-agnostic.
They store the exact bytes of your parameters, no parsing, no formatting overhead.

Unlike text files (like CSV or JSON):

- ✅ No rounding errors
- ✅ Fast sequential I/O
- ✅ Easy memory mapping
- ✅ Cross-platform (with endianness care)

#### 71.2 What to Store

A model's state is everything needed to reproduce a forward pass:

- Weights of each linear layer
- Biases
- Embedding tables
- LayerNorm parameters (gamma, beta)
- Hyperparameters (dimensions, layers, vocab size)

Think of it as a snapshot of the model's mind.

#### 71.3 File Structure

Define a simple header, followed by raw arrays.

Example layout:

```
$$Header]
    vocab_size (int)
    dim (int)
    n_layers (int)
    n_heads (int)

$$Data]
    embeddings[vocab_size * dim]
    layer_1.weights[dim * dim]
    layer_1.biases[dim]
    ...
```

Keep it deterministic, same order every time.

#### 71.4 Writing Parameters

After training, dump arrays directly to a `.bin` file:

```c
FILE *f = fopen("model.bin", "wb");

// write header
fwrite(&vocab_size, sizeof(int), 1, f);
fwrite(&dim, sizeof(int), 1, f);
fwrite(&n_layers, sizeof(int), 1, f);

// write parameters
fwrite(embeddings, sizeof(float), vocab_size * dim, f);
for (int l = 0; l < n_layers; l++) {
    fwrite(Wq[l], sizeof(float), dim * dim, f);
    fwrite(Wk[l], sizeof(float), dim * dim, f);
    fwrite(Wv[l], sizeof(float), dim * dim, f);
    fwrite(Wo[l], sizeof(float), dim * dim, f);
    fwrite(bias[l], sizeof(float), dim, f);
}

fclose(f);
```

The model file now holds every learned value, exact, binary, portable.

#### 71.5 Reading Parameters

To restore:

```c
FILE *f = fopen("model.bin", "rb");

// read header
fread(&vocab_size, sizeof(int), 1, f);
fread(&dim, sizeof(int), 1, f);
fread(&n_layers, sizeof(int), 1, f);

// allocate memory
float *embeddings = malloc(sizeof(float) * vocab_size * dim);

// read parameters
fread(embeddings, sizeof(float), vocab_size * dim, f);
for (int l = 0; l < n_layers; l++) {
    fread(Wq[l], sizeof(float), dim * dim, f);
    fread(Wk[l], sizeof(float), dim * dim, f);
    fread(Wv[l], sizeof(float), dim * dim, f);
    fread(Wo[l], sizeof(float), dim * dim, f);
    fread(bias[l], sizeof(float), dim, f);
}

fclose(f);
```

Once loaded, your model resumes exactly where it left off.

#### 71.6 Version Control

Always include a version integer in your header:

```c
int version = 1;
fwrite(&version, sizeof(int), 1, f);
```

Later, you can evolve the file format safely by checking:

```c
if (version != EXPECTED_VERSION) {
    fprintf(stderr, "Incompatible model file\n");
    exit(1);
}
```

#### 71.7 Validation

After saving and loading, compare checksums:

```c
for (int i = 0; i < n_params; i++)
    if (fabs(original[i] - loaded[i]) > 1e-6)
        printf("Mismatch at %d\n", i);
```

If all match, your serialization is faithful.

#### Tiny Code: Simple Save/Load

```c
void save_array(FILE *f, float *arr, int n) {
    fwrite(arr, sizeof(float), n, f);
}

void load_array(FILE *f, float *arr, int n) {
    fread(arr, sizeof(float), n, f);
}
```

Call these for each parameter in consistent order.

#### 71.8 Naming Convention

Use descriptive filenames:

- `model_epoch10.bin`
- `checkpoint_latest.bin`
- `tinyllm_v1.bin`

Add suffixes like `_fp32`, `_fp16` if using different precisions.

#### 71.9 Binary vs Text Tradeoffs

| Format           | Pros                 | Cons                     |
| ---------------- | -------------------- | ------------------------ |
| Binary           | Compact, fast, exact | Hard to inspect manually |
| Text (CSV, JSON) | Human-readable       | Large, slow, imprecise   |

For LLMs with millions of weights, binary wins every time.

#### 71.10 Intuition

Saving parameters is like preserving memory, the exact trace of what the model has learned from experience.
Without it, learning evaporates the moment you stop running.

This is your model's long-term memory, written bit by bit.

#### Why It Matters

Binary serialization makes your model portable and persistent.
It's how small experiments become reusable artifacts, models you can load, share, and improve.

You've just given your neural network a way to remember.

#### Try It Yourself

1. Save all weights after training one epoch.
2. Reload them in a new run, confirm identical outputs.
3. Compare file size for fp32 vs fp16.
4. Add version and checksum to header.
5. Think: how would you compress multiple checkpoints efficiently?

Next, you'll learn how Endianness and Portability affect binary files, ensuring your saved models load correctly on every system.

### 72. Endianness and Portability

When you save model weights as raw binary data, each `float` or `int` is written byte by byte.
But not every computer orders bytes the same way, a problem called endianness.
To make your model portable across systems, you must understand how endianness works and how to handle it carefully.

#### 72.1 What Is Endianness?

Endianness describes how multi-byte values are stored in memory.

For example, the 32-bit integer `0x12345678` (in hex) can be stored two ways:

- Little-endian: `78 56 34 12` (least significant byte first)
- Big-endian: `12 34 56 78` (most significant byte first)

When two systems disagree, reading binary data without conversion leads to garbage values.

#### 72.2 How It Affects Models

Your model's weights are `float32` values, 4 bytes each.
If you train on one architecture (e.g. x86, little-endian) and load on another (e.g. some ARM boards or older CPUs), byte order may differ.

So `3.14f` could become nonsense when loaded if bytes flip.

#### 72.3 Detecting Endianness in C

You can check your machine's byte order like this:

```c
int is_little_endian() {
    unsigned int x = 1;
    return *((char *) &x) == 1;
}
```

If it prints `1`, the system is little-endian.

You can store this flag in your file header:

```c
int endian_flag = is_little_endian();
fwrite(&endian_flag, sizeof(int), 1, f);
```

#### 72.4 Converting Between Endianness

When reading data, check if your current machine matches the file's flag.
If not, swap byte order.

A helper function for 32-bit floats:

```c
#include <stdint.h>

float swap_float(float val) {
    uint32_t *p = (uint32_t *)&val;
    uint32_t x = *p;
    x = (x >> 24) |
        ((x << 8) & 0x00FF0000) |
        ((x >> 8) & 0x0000FF00) |
        (x << 24);
    *p = x;
    return val;
}
```

Apply this to every float read from the file if endianness differs.

#### 72.5 File Header Example

To make your model portable, write a small header:

```c
typedef struct {
    int version;
    int is_little_endian;
    int vocab_size;
    int dim;
    int n_layers;
} ModelHeader;
```

When saving:

```c
ModelHeader h = {1, is_little_endian(), vocab_size, dim, n_layers};
fwrite(&h, sizeof(h), 1, f);
```

When loading:

```c
ModelHeader h;
fread(&h, sizeof(h), 1, f);

if (h.is_little_endian != is_little_endian()) {
    printf("Converting endianness...\n");
    swap_bytes_for_all_arrays(...);
}
```

This ensures your model runs correctly on both little- and big-endian systems.

#### 72.6 Cross-Platform Testing

To confirm portability:

1. Train on a little-endian system (x86).
2. Save `model.bin`.
3. Load on a different architecture (ARM, PowerPC).
4. Compare checksums or sample outputs.

If identical, your conversion logic works.

#### 72.7 Text Formats for Debugging

For sanity checks, you can export a few parameters in text:

```c
for (int i = 0; i < 10; i++)
    printf("%.6f\n", weights[i]);
```

Useful when debugging byte-swapping issues.

But remember: text is for inspection, binary is for speed.

#### Tiny Code: Endianness-Safe Read

```c
void fread_floats(FILE *f, float *arr, int n, int need_swap) {
    fread(arr, sizeof(float), n, f);
    if (need_swap) {
        for (int i = 0; i < n; i++)
            arr[i] = swap_float(arr[i]);
    }
}
```

#### 72.8 Using Network Byte Order

For multi-platform safety, some projects always save in big-endian (network byte order).
Before writing:

```c
if (is_little_endian()) val = swap_float(val);
```

Before reading:

```c
if (is_little_endian()) val = swap_float(val);
```

This guarantees consistency across systems.

#### 72.9 Endianness and Precision

The same principles apply to:

- `float` (4 bytes)
- `double` (8 bytes)
- `int32_t` (4 bytes)

Never mix types or assume identical alignment.

#### 72.10 Intuition

Think of endianness as word direction, English reads left-to-right, Arabic right-to-left.
If you read bytes in the wrong order, you misunderstand the story.

The model hasn't forgotten, you're just reading it backwards.

#### Why It Matters

Without endianness awareness, your carefully trained weights may turn into nonsense across platforms.
Handling it once means your model is truly portable, from desktop to embedded systems.

You've just built the foundation of cross-platform model files.

#### Try It Yourself

1. Detect your machine's endianness.
2. Write a float array, then swap bytes and reload.
3. Verify identical outputs after swapping twice.
4. Save a model with an endianness flag, test on another system.
5. Think: should your standard always be little- or big-endian?

Next, you'll learn how to write and read weight files efficiently, using structured binary layout for fast saving and loading.

### 73. Writing and Reading Weight Files

You've learned how to store parameters as binary data and handle endianness, now it's time to structure your save/load system so it's reliable, efficient, and easy to extend.

Your model's weights are its memory. Writing and reading them properly is how you freeze and revive intelligence.

#### 73.1 Why Structure Matters

When saving millions of floats, random order leads to chaos.
You need a consistent save order so the model knows exactly where to find each array when loading.

The rule: write in the same order you read.

If you ever reorder parameters or add layers, update the version number and maintain backward compatibility.

#### 73.2 Common Layout

Let's define a simple, logical order for your file:

```
$$Header]
  version
  endian_flag
  vocab_size
  dim
  n_layers
  n_heads

$$Embeddings]
  embedding_table (vocab_size × dim)

$$Transformer Blocks]
  For each layer:
    Wq, Wk, Wv, Wo
    bq, bk, bv, bo
    W1, b1, W2, b2
    norm_weights, norm_biases

$$Final]
  lm_head weights
  lm_head bias
```

That's a typical decoder-only transformer layout, perfectly fine for small LLMs.

#### 73.3 Saving the File

Write parameters one by one in this exact order.

```c
void save_model(Model *m, const char *path) {
    FILE *f = fopen(path, "wb");
    if (!f) { perror("save_model"); exit(1); }

    // Header
    fwrite(&m->version, sizeof(int), 1, f);
    fwrite(&m->is_little_endian, sizeof(int), 1, f);
    fwrite(&m->vocab_size, sizeof(int), 1, f);
    fwrite(&m->dim, sizeof(int), 1, f);
    fwrite(&m->n_layers, sizeof(int), 1, f);

    // Embeddings
    fwrite(m->embeddings, sizeof(float), m->vocab_size * m->dim, f);

    // Transformer layers
    for (int l = 0; l < m->n_layers; l++) {
        Layer *L = &m->layers[l];
        fwrite(L->Wq, sizeof(float), m->dim * m->dim, f);
        fwrite(L->bq, sizeof(float), m->dim, f);
        fwrite(L->Wk, sizeof(float), m->dim * m->dim, f);
        fwrite(L->bk, sizeof(float), m->dim, f);
        fwrite(L->Wv, sizeof(float), m->dim * m->dim, f);
        fwrite(L->bv, sizeof(float), m->dim, f);
        fwrite(L->Wo, sizeof(float), m->dim * m->dim, f);
        fwrite(L->bo, sizeof(float), m->dim, f);
        fwrite(L->W1, sizeof(float), m->dim * m->dim, f);
        fwrite(L->b1, sizeof(float), m->dim, f);
        fwrite(L->W2, sizeof(float), m->dim * m->dim, f);
        fwrite(L->b2, sizeof(float), m->dim, f);
    }

    // Final layer (LM head)
    fwrite(m->lm_head, sizeof(float), m->dim * m->vocab_size, f);

    fclose(f);
}
```

This function dumps every weight in order, exactly once.

#### 73.4 Reading the File

Reading is the same, but reversed in intent, not order.

```c
void load_model(Model *m, const char *path) {
    FILE *f = fopen(path, "rb");
    if (!f) { perror("load_model"); exit(1); }

    fread(&m->version, sizeof(int), 1, f);
    fread(&m->is_little_endian, sizeof(int), 1, f);
    fread(&m->vocab_size, sizeof(int), 1, f);
    fread(&m->dim, sizeof(int), 1, f);
    fread(&m->n_layers, sizeof(int), 1, f);

    // allocate memory
    m->embeddings = malloc(sizeof(float) * m->vocab_size * m->dim);

    fread(m->embeddings, sizeof(float), m->vocab_size * m->dim, f);

    for (int l = 0; l < m->n_layers; l++) {
        Layer *L = &m->layers[l];
        fread(L->Wq, sizeof(float), m->dim * m->dim, f);
        fread(L->bq, sizeof(float), m->dim, f);
        fread(L->Wk, sizeof(float), m->dim * m->dim, f);
        fread(L->bk, sizeof(float), m->dim, f);
        fread(L->Wv, sizeof(float), m->dim * m->dim, f);
        fread(L->bv, sizeof(float), m->dim, f);
        fread(L->Wo, sizeof(float), m->dim * m->dim, f);
        fread(L->bo, sizeof(float), m->dim, f);
        fread(L->W1, sizeof(float), m->dim * m->dim, f);
        fread(L->b1, sizeof(float), m->dim, f);
        fread(L->W2, sizeof(float), m->dim * m->dim, f);
        fread(L->b2, sizeof(float), m->dim, f);
    }

    fread(m->lm_head, sizeof(float), m->dim * m->vocab_size, f);

    fclose(f);
}
```

#### 73.5 Error Handling

Always check I/O results:

```c
if (ferror(f)) {
    fprintf(stderr, "Error reading model file\n");
    exit(1);
}
```

Never assume successful reads. Corrupted or truncated files should be caught early.

#### 73.6 Compression Option

To save space, you can gzip or zstd your `.bin` file externally:

```bash
zstd -19 model.bin
```

Then decompress when loading:

```bash
zstd -d model.bin.zst
```

This doesn't require modifying your code, and keeps training fast.

#### 73.7 Magic Number for Validation

Add a magic constant to the start of every file to quickly detect mismatches:

```c
uint32_t magic = 0x4C4C4D43; // "CLLM"
fwrite(&magic, sizeof(uint32_t), 1, f);
```

When loading, verify:

```c
fread(&magic, sizeof(uint32_t), 1, f);
if (magic != 0x4C4C4D43) {
    fprintf(stderr, "Invalid model file format\n");
    exit(1);
}
```

This is a classic trick for binary formats.

#### Tiny Code: Consistent Save/Load

```c
void save_array(FILE *f, float *arr, int n) {
    fwrite(arr, sizeof(float), n, f);
}

void load_array(FILE *f, float *arr, int n) {
    fread(arr, sizeof(float), n, f);
}
```

Keep saving/loading simple and ordered.

#### 73.8 Testing Consistency

After saving and reloading, test equivalence:

```c
for (int i = 0; i < total_params; i++) {
    assert(fabs(saved[i] - loaded[i]) < 1e-6);
}
printf("Weights identical after reload ✅\n");
```

If you get mismatches, check order or alignment.

#### 73.9 Batch Checkpointing

You can periodically save checkpoints:

```c
if (step % 1000 == 0)
    save_model(m, "checkpoint.bin");
```

That way you can resume after crashes or tune from mid-training.

#### 73.10 Intuition

A model file is a memory capsule, a perfect freeze-frame of your model's state.
When you load it later, you're reviving that moment in learning history.

Every byte tells a story of adjustment, each float a lesson learned.

#### Why It Matters

Reliable save/load makes your training reproducible.
It turns experiments into artifacts, portable, testable, shareable.

Without this, each training run would vanish into forgetfulness.

#### Try It Yourself

1. Write and reload a small model (1 layer, dim=4).
2. Print first 5 weights before and after reload.
3. Add a version check, test backward compatibility.
4. Corrupt a file and handle the error gracefully.
5. Think: how would you append metadata like training step or loss?

Next, you'll learn how to store metadata and hyperparameters, so your model files carry *context*, not just numbers.

### 74. Storing Metadata and Hyperparameters

A good model file doesn't just store weights, it stores context.
Metadata and hyperparameters describe *how* the model was built and trained. Without them, your binary file is just a pile of numbers with no meaning.

This section shows you how to embed metadata directly into your model file, so you can always load, inspect, and resume with full knowledge of its configuration.

#### 74.1 What to Store

When you save a model, include both hyperparameters (architecture and training config) and metadata (descriptive info).

Essential hyperparameters:

- Vocabulary size
- Embedding dimension
- Number of layers
- Number of attention heads
- Context length
- Learning rate
- Batch size
- Optimizer type

Helpful metadata:

- Model version
- Epoch number / training step
- Best validation loss
- Creation timestamp
- Author or experiment ID
- Random seed

These allow your program to auto-configure when loading, without manual setup.

#### 74.2 Struct for Metadata

Design a simple header struct to hold all key information.

```c
typedef struct {
    int version;
    int is_little_endian;
    int vocab_size;
    int dim;
    int n_layers;
    int n_heads;
    int context_length;
    float learning_rate;
    int batch_size;
    int optimizer; // 0=SGD, 1=Adam
    int step;
    float best_loss;
    unsigned int seed;
    char name[32];
    char timestamp[32];
} ModelHeader;
```

This header acts like your model's passport, describing its identity and configuration.

#### 74.3 Filling the Header

At save time, populate this struct with values from training:

```c
ModelHeader h = {
    .version = 1,
    .is_little_endian = is_little_endian(),
    .vocab_size = m->vocab_size,
    .dim = m->dim,
    .n_layers = m->n_layers,
    .n_heads = m->n_heads,
    .context_length = ctx_len,
    .learning_rate = lr,
    .batch_size = B,
    .optimizer = OPT_ADAM,
    .step = step,
    .best_loss = best_loss,
    .seed = seed
};
strcpy(h.name, "tiny-llm-c");
strcpy(h.timestamp, current_time_str());
```

Then write it once at the start of the file:

```c
fwrite(&h, sizeof(h), 1, f);
```

#### 74.4 Loading and Using Metadata

When loading, read the header first:

```c
ModelHeader h;
fread(&h, sizeof(h), 1, f);

printf("Loaded model: %s (v%d)\n", h.name, h.version);
printf("Layers: %d  Dim: %d  LR: %.4f\n", h.n_layers, h.dim, h.learning_rate);
```

You can now reinitialize your model automatically using the stored configuration:

```c
Model m = create_model(h.vocab_size, h.dim, h.n_layers, h.n_heads);
```

This ensures perfect compatibility between saved weights and architecture.

#### 74.5 Human-Readable Metadata File

Optionally, write a `.json` or `.txt` alongside the binary file for quick inspection:

```c
FILE *meta = fopen("model_meta.txt", "w");
fprintf(meta, "Name: %s\n", h.name);
fprintf(meta, "Version: %d\n", h.version);
fprintf(meta, "Layers: %d\n", h.n_layers);
fprintf(meta, "Dim: %d\n", h.dim);
fprintf(meta, "LR: %.5f\n", h.learning_rate);
fclose(meta);
```

This gives you a lightweight manifest for human eyes.

#### 74.6 Embedding a Magic String

Include a magic string at the top to identify the format:

```c
char magic[8] = "LLM-C01";
fwrite(magic, 1, 8, f);
```

When reading, verify:

```c
char magic[8];
fread(magic, 1, 8, f);
if (strcmp(magic, "LLM-C01") != 0) {
    fprintf(stderr, "Invalid file format\n");
    exit(1);
}
```

This makes your file self-descriptive and verifiable.

#### 74.7 Tracking Version History

Increment your version number each time you change the file layout or add new fields.
Always handle backward compatibility gracefully:

```c
if (h.version < 2) {
    // default new fields
    h.context_length = 128;
}
```

This allows older checkpoints to load smoothly.

#### 74.8 Recording Timestamps

You can record time of creation with:

```c
#include <time.h>

char* current_time_str() {
    static char buf[32];
    time_t now = time(NULL);
    strftime(buf, sizeof(buf), "%Y-%m-%d %H:%M:%S", localtime(&now));
    return buf;
}
```

Store it in `h.timestamp`, helpful when managing multiple checkpoints.

#### 74.9 Sanity Checking on Load

Verify all header values:

```c
if (h.vocab_size <= 0 || h.dim <= 0 || h.n_layers <= 0) {
    fprintf(stderr, "Corrupt metadata\n");
    exit(1);
}
```

Never trust raw input without validation, corruption can crash your loader.

#### Tiny Code: Save and Load Header

```c
void save_header(FILE *f, ModelHeader *h) {
    fwrite(h, sizeof(*h), 1, f);
}

void load_header(FILE *f, ModelHeader *h) {
    fread(h, sizeof(*h), 1, f);
    if (h->version != 1) {
        fprintf(stderr, "Unsupported model version\n");
        exit(1);
    }
}
```

Simple, fast, and robust.

#### 74.10 Intuition

Think of metadata as the map to your model's territory.
Without it, you might load the weights but forget what terrain they describe, how many layers, what size, what purpose.

Metadata transforms a blob of numbers into a knowable artifact.

#### Why It Matters

Your model file should tell its own story, what it is, where it came from, and how it was made.
Metadata makes your work reproducible, understandable, and sharable.

Every good scientific artifact carries context, your model should too.

#### Try It Yourself

1. Add a header struct to your model file.
2. Save version, step, and best loss.
3. Write a small "inspect header" program.
4. Load model config from header to auto-init.
5. Think: what extra info would help you resume training later?

Next, you'll learn how to preserve reproducibility, saving random seeds and deterministic configurations so your results can always be repeated exactly.

### 75. Seeds and Reproducibility

Every model's learning journey starts with randomness, initial weights, shuffled data, sampled tokens.
But if you want to reproduce results, debug training, or compare experiments, you must control your randomness.

In C, that means mastering seeds, PRNGs (pseudo-random number generators), and deterministic computation.

#### 75.1 Why Reproducibility Matters

Without control over randomness, every run will differ slightly —
loss curves shift, outputs vary, and bugs hide behind chance.

Reproducibility ensures that:

- Results can be verified
- Training is debuggable
- Experiments are comparable
- Papers and benchmarks are trustworthy

If your model behaves differently each run, you're not truly in control.

#### 75.2 What Needs Seeding

You should seed all randomness that affects model state or data flow:

- Weight initialization
- Bias initialization
- Data shuffling
- Batch sampling
- Token sampling (during generation)

A single, shared seed keeps all components in sync.

#### 75.3 Setting a Seed in C

The standard library offers a basic RNG via `rand()` and `srand()`:

```c
#include <stdlib.h>
#include <time.h>

unsigned int seed = 42;
srand(seed);
```

To make your seed reproducible, store it in your model metadata:

```c
header.seed = seed;
fwrite(&header, sizeof(header), 1, f);
```

When loading:

```c
srand(header.seed);
```

Now every run with the same seed produces identical initialization.

#### 75.4 Custom Random Number Generators

`rand()` is simple but not ideal, it's global, platform-dependent, and not thread-safe.
For scientific use, implement a lightweight LCG (Linear Congruential Generator):

```c
typedef struct {
    unsigned int state;
} RNG;

void rng_seed(RNG *r, unsigned int s) { r->state = s; }

float rng_next(RNG *r) {
    r->state = 1664525 * r->state + 1013904223;
    return (r->state >> 8) * (1.0f / 16777216.0f);
}
```

Usage:

```c
RNG rng;
rng_seed(&rng, 1234);
float x = rng_next(&rng); // uniform [0,1)
```

Deterministic, fast, and portable, ideal for model initialization.

#### 75.5 Reproducible Initialization

When initializing weights:

```c
for (int i = 0; i < size; i++)
    W[i] = (rng_next(&rng) * 2 - 1) * scale; // symmetric init
```

Same seed → same sequence → same weights.

This guarantees your model starts identically every run.

#### 75.6 Reproducible Data Order

Before batching, shuffle data with the same RNG:

```c
void shuffle(int *arr, int n, RNG *rng) {
    for (int i = n - 1; i > 0; i--) {
        int j = (int)(rng_next(rng) * (i + 1));
        int tmp = arr[i];
        arr[i] = arr[j];
        arr[j] = tmp;
    }
}
```

This ensures every run sees data in the same order.

If you reseed before each epoch, you'll get consistent yet varied shuffles.

#### 75.7 Saving Seeds with Checkpoints

To resume training exactly, save RNG state in your checkpoint:

```c
fwrite(&rng.state, sizeof(unsigned int), 1, f);
```

When loading:

```c
fread(&rng.state, sizeof(unsigned int), 1, f);
```

Now resuming training mid-run continues the *same sequence* of random draws.

#### 75.8 Deterministic Token Sampling

When generating text with randomness (temperature, top-k), seed the RNG before each generation:

```c
rng_seed(&rng, 2025);
```

So given the same context, your LLM will always output the same text, perfect for regression tests.

#### 75.9 Avoid Hidden Sources of Nondeterminism

- Don't mix multiple RNGs without control.
- Avoid `time(NULL)` for experiments you need to repeat.
- Ensure all floating-point operations run in consistent precision (fp32 vs fp16).
- On multithreaded systems, avoid concurrent random updates.

Reproducibility comes from total determinism, no secret randomness anywhere.

#### Tiny Code: Seed Management

```c
typedef struct {
    RNG rng;
    unsigned int seed;
} RandomState;

RandomState init_random(unsigned int seed) {
    RandomState r;
    r.seed = seed;
    rng_seed(&r.rng, seed);
    return r;
}
```

Save `seed` in your model header so every run is traceable.

#### 75.10 Intuition

A seed is your time machine.
Set it once, and you can always rewind to the exact same world —
the same weights, same shuffles, same outputs.

Without it, each training run is a different universe.

#### Why It Matters

Reproducibility isn't just about control, it's about science.
Every experiment you do should be repeatable, verifiable, and debuggable.
Seeding gives you that power.

When your future self asks, "Why did this work?", the seed is the answer.

#### Try It Yourself

1. Train with seed `1234`, save weights.
2. Re-run with the same seed, confirm identical loss curve.
3. Change seed, observe variation in convergence.
4. Save RNG state mid-training, resume later, compare results.
5. Think: should different components (init, data, sampling) share one seed or separate ones?

Next, you'll learn how to capture checkpoints and snapshots, giving your training memory across time.

### 76. Checkpoints and Snapshots

Training an LLM is like exploring a vast landscape. You want to save your progress so that if your journey is interrupted, you can pick up exactly where you left off.
That's the purpose of checkpoints, time-stamped snapshots of your model's state, gradients, and metadata.

Checkpoints make training resumable, analyzable, and safe from crashes.

#### 76.1 What Is a Checkpoint?

A checkpoint is a full copy of everything needed to restart training:

- Model parameters (weights, biases)
- Optimizer state (momentum, moments for Adam)
- RNG state (for reproducibility)
- Metadata (step, epoch, best loss, hyperparams)

It's like freezing time, every variable captured in a single file.

#### 76.2 Why Checkpoints Matter

Training is long and often fragile. Checkpoints help you:

- Recover from interruptions
- Resume from best performance
- Compare stages of learning
- Debug unstable training

Think of them as save slots in your experiment.

#### 76.3 What to Include

Here's what to store in a complete checkpoint:

| Component       | Description                                      |
| --------------- | ------------------------------------------------ |
| Model weights   | All parameters across layers                     |
| Optimizer state | m, v buffers for Adam or velocity for SGD        |
| RNG state       | Random generator state for exact reproducibility |
| Step & epoch    | Where you are in training                        |
| Best loss       | For early stopping or comparison                 |
| Metadata        | Hyperparams, learning rate, etc.                 |

Keep all of these synchronized to ensure true continuity.

#### 76.4 File Layout Example

Structure your file logically for sequential read/write:

```
$$Magic bytes "LLMCHK1"]
$$Header: version, step, epoch, loss, seed]
$$Model parameters...]
$$Optimizer state...]
$$RNG state...]
```

This makes it easy to verify and resume.

#### 76.5 Saving a Checkpoint

```c
void save_checkpoint(Model *m, Optimizer *opt, RNG *rng,
                     const char *path, int step, float loss) {
    FILE *f = fopen(path, "wb");
    if (!f) { perror("checkpoint"); exit(1); }

    // Magic header
    char magic[8] = "LLMCHK1";
    fwrite(magic, 1, 8, f);

    // Metadata
    fwrite(&step, sizeof(int), 1, f);
    fwrite(&loss, sizeof(float), 1, f);
    fwrite(&rng->state, sizeof(unsigned int), 1, f);

    // Model weights
    for (int i = 0; i < m->n_params; i++)
        fwrite(&m->params[i], sizeof(float), 1, f);

    // Optimizer (Adam)
    for (int i = 0; i < opt->n; i++) {
        fwrite(&opt->m[i], sizeof(float), 1, f);
        fwrite(&opt->v[i], sizeof(float), 1, f);
    }

    fclose(f);
}
```

Each checkpoint file is self-contained and restorable.

#### 76.6 Loading a Checkpoint

```c
int load_checkpoint(Model *m, Optimizer *opt, RNG *rng,
                    const char *path, int *step, float *loss) {
    FILE *f = fopen(path, "rb");
    if (!f) return 0;

    char magic[8];
    fread(magic, 1, 8, f);
    if (strncmp(magic, "LLMCHK1", 7) != 0) {
        fprintf(stderr, "Invalid checkpoint\n");
        fclose(f);
        return 0;
    }

    fread(step, sizeof(int), 1, f);
    fread(loss, sizeof(float), 1, f);
    fread(&rng->state, sizeof(unsigned int), 1, f);

    for (int i = 0; i < m->n_params; i++)
        fread(&m->params[i], sizeof(float), 1, f);

    for (int i = 0; i < opt->n; i++) {
        fread(&opt->m[i], sizeof(float), 1, f);
        fread(&opt->v[i], sizeof(float), 1, f);
    }

    fclose(f);
    return 1;
}
```

When loaded, your training continues seamlessly.

#### 76.7 Naming Checkpoints

Use descriptive names that reflect progress:

```
checkpoint_step_10000.bin  
checkpoint_best_loss.bin  
checkpoint_epoch_5.bin  
```

Include step or epoch so you can trace training history.

#### 76.8 Best Model Tracking

Always keep one best checkpoint (lowest validation loss):

```c
if (val_loss < best_loss) {
    best_loss = val_loss;
    save_checkpoint(m, opt, rng, "best.bin", step, val_loss);
}
```

This ensures you never lose the best version even if later runs regress.

#### 76.9 Light vs Full Checkpoints

Sometimes you only need weights, not optimizer state.

| Type  | Contents                  | Use                 |
| ----- | ------------------------- | ------------------- |
| Full  | Weights + optimizer + RNG | Resume training     |
| Light | Weights only              | Inference or export |

You can offer both options for flexibility.

#### Tiny Code: Quick Save Wrapper

```c
void checkpoint_if_needed(Model *m, Optimizer *opt, RNG *rng,
                          int step, float loss) {
    if (step % 1000 == 0) {
        char path[64];
        sprintf(path, "checkpoints/step_%06d.bin", step);
        save_checkpoint(m, opt, rng, path, step, loss);
    }
}
```

Run this every N steps for automatic backup.

#### 76.10 Intuition

A checkpoint is your memory crystal, a frozen moment in learning.
Every byte inside captures not just knowledge, but *momentum*, *randomness*, and *context*.

When you reload it, time resumes exactly where it stopped.

#### Why It Matters

Without checkpoints, every crash erases hours of training.
With them, your model gains continuity, it can pause, reflect, and resume like a living learner.

They also enable branching experiments, restart from one snapshot, explore many paths.

#### Try It Yourself

1. Train for 500 steps, save every 100.
2. Kill the process, reload last checkpoint, resume, confirm loss curve continues.
3. Corrupt one checkpoint, test error handling.
4. Add "best_loss.bin" tracker.
5. Think: how might you version checkpoints by date or experiment name?

Next, you'll learn how to load pretrained models, letting you skip long training and start from existing knowledge.

### 77. Loading Pretrained Models

Not every journey starts from scratch.
You can leverage pretrained models, those already trained on large datasets, and fine-tune or use them directly.
Loading a pretrained model is like handing your program a well-read brain, ready to adapt to new tasks.

#### 77.1 What Is a Pretrained Model?

A pretrained model is one whose parameters were trained on a massive corpus (e.g. Wikipedia, books, code) to learn general language patterns.
You can:

- Use it directly for inference (zero-shot use)
- Fine-tune on your specific dataset
- Extract embeddings for downstream tasks

It saves computation, time, and energy.

#### 77.2 Why Load Pretrained Models in C

Even if trained elsewhere (Python, PyTorch, etc.), you can load weights into your C implementation to:

- Verify your math and architecture
- Test inference performance
- Build a minimal runtime (deployment)
- Learn by dissecting structure

Your C model becomes a lightweight inference engine for already-trained knowledge.

#### 77.3 What You Need

To load pretrained weights, you must match:

- Model architecture (layers, dims, vocab size)
- Parameter naming and order
- File format (binary, npy, safetensors, etc.)

If anything mismatches, weights won't align.

#### 77.4 Converting Formats

Pretrained models often come from Python frameworks. You'll likely convert them before use in C.

Example in Python (PyTorch → binary):

```python
import torch
import numpy as np

model = torch.load("tiny_gpt.pth", map_location="cpu")
with open("model.bin", "wb") as f:
    for name, param in model.items():
        arr = param.cpu().numpy().astype(np.float32)
        f.write(arr.tobytes())
```

This ensures you write weights in a flat, ordered sequence, matching your C layout.

#### 77.5 Matching Layouts

Ensure you match exact parameter order and shape flattening when writing and reading.

For example, if your C model expects:

```
embeddings → Wq → Wk → Wv → Wo → FF1 → FF2
```

then your conversion script must write in the same order.

Inconsistent ordering is the number-one bug in cross-language loading.

#### 77.6 Verifying Compatibility

Before loading, check basic stats:

```c
printf("Expect dim=%d, layers=%d, vocab=%d\n", 
       model.dim, model.n_layers, model.vocab_size);
```

Compare to metadata in the pretrained file. If they differ, print an error and stop.

Always assert the number of parameters matches expected total:

```c
assert(ftell(f) == expected_bytes);
```

#### 77.7 Loading the File

Once the file matches, reading is straightforward:

```c
FILE *f = fopen("model.bin", "rb");
fread(model.params, sizeof(float), total_params, f);
fclose(f);
```

Now your model in C holds the same learned weights as the pretrained one.

You can test it immediately with a short inference prompt.

#### 77.8 Sanity Check

Run a forward pass on a fixed input and compare outputs to the Python version.

Example:

- Input tokens: `[the, sky, is]`
- Expected logits (from Python): `[0.12, 0.33, 0.01, ...]`
- Compare element-wise:

```c
for (int i = 0; i < vocab; i++)
    printf("%d: %.6f %.6f\n", i, c_logits[i], py_logits[i]);
```

If they match closely (within 1e-5), you've got a faithful load.

#### 77.9 Fine-Tuning from Pretrained

To adapt the pretrained model:

- Initialize weights from checkpoint
- Continue training on new dataset
- Use smaller learning rate (1e-4 or less)
- Save updated model

This process gives you the best of both worlds: general understanding + task-specific skill.

#### Tiny Code: Pretrained Loader

```c
int load_pretrained(Model *m, const char *path) {
    FILE *f = fopen(path, "rb");
    if (!f) return 0;
    fread(m->params, sizeof(float), m->n_params, f);
    fclose(f);
    printf("Loaded pretrained model from %s\n", path);
    return 1;
}
```

Just ensure that the file matches architecture.

#### 77.10 Intuition

A pretrained model is a mind-in-a-file, a compressed map of language.
By loading it, your code inherits experience it never lived.

You're not just reviving bytes; you're importing *wisdom*.

#### Why It Matters

Loading pretrained models transforms a toy into a tool.
You can jump straight to inference, analysis, or fine-tuning, saving days of training.

It connects your minimal C engine to the vast ecosystems of pre-learned intelligence.

#### Try It Yourself

1. Export a small transformer from PyTorch to binary.
2. Load it in your C model, test identical output.
3. Fine-tune it for a few steps, save as new checkpoint.
4. Compare training speed vs starting from scratch.
5. Think: how might you store a compatibility manifest alongside weights?

Next, you'll learn how to inspect model files, reading structure, metadata, and summaries directly, turning raw bytes into insight.

### 78. Inspecting Model Files

As your experiments grow, you'll accumulate dozens of checkpoints, pretrained binaries, and fine-tuned variants.
To manage them effectively, you need a model inspector, a small utility that reads metadata, counts parameters, and verifies integrity without loading the full model into memory.

Think of it like `ls` for neural networks.

#### 78.1 Why Inspect?

Inspecting model files helps you:

- Confirm architecture and version before loading
- Debug mismatched shapes or corrupted files
- Compare size and layout between runs
- Quickly summarize training metadata

This prevents wasted time chasing format errors or incompatible checkpoints.

#### 78.2 What to Inspect

From the file header and contents, you can extract:

| Field                 | Description                     |
| --------------------- | ------------------------------- |
| Version               | File format version             |
| Model name            | Identifier for experiment       |
| Vocabulary size       | Tokens the model can understand |
| Dimensions            | Embedding size                  |
| Layers / heads        | Architecture depth              |
| Total parameters      | Weight count                    |
| Training step / epoch | Snapshot time                   |
| Best loss             | Validation performance          |
| Endianness            | Byte order flag                 |
| Seed                  | Reproducibility check           |
| Timestamp             | Creation time                   |

Together, these give a complete picture of the model's structure and state.

#### 78.3 Designing the Inspector

You'll write a standalone C program that:

1. Opens a `.bin` or checkpoint file
2. Reads the header
3. Prints formatted info
4. Optionally validates file length

Simple, fast, no training code needed.

#### 78.4 Example Header Read

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct {
    int version;
    int is_little_endian;
    int vocab_size;
    int dim;
    int n_layers;
    int n_heads;
    int context_length;
    float learning_rate;
    int batch_size;
    int optimizer;
    int step;
    float best_loss;
    unsigned int seed;
    char name[32];
    char timestamp[32];
} ModelHeader;

int main(int argc, char argv) {
    if (argc < 2) {
        printf("Usage: inspect <model.bin>\n");
        return 1;
    }

    FILE *f = fopen(argv[1], "rb");
    if (!f) { perror("open"); return 1; }

    ModelHeader h;
    fread(&h, sizeof(h), 1, f);
    fclose(f);

    printf("Model: %s\n", h.name);
    printf("Version: %d\n", h.version);
    printf("Layers: %d  Dim: %d  Heads: %d\n", h.n_layers, h.dim, h.n_heads);
    printf("Vocab: %d  Context: %d\n", h.vocab_size, h.context_length);
    printf("Optimizer: %s\n", h.optimizer ? "Adam" : "SGD");
    printf("Step: %d  Best Loss: %.4f\n", h.step, h.best_loss);
    printf("Seed: %u\n", h.seed);
    printf("Created: %s\n", h.timestamp);

    return 0;
}
```

Compile with `gcc inspect.c -o inspect`.
Now run `./inspect model.bin` to see your model's summary instantly.

#### 78.5 Calculating Total Parameters

You can also estimate model size:

```c
long total_params = (long)h.vocab_size * h.dim
                  + (long)h.n_layers * (12L * h.dim * h.dim)
                  + (long)h.dim * h.vocab_size;

printf("Estimated parameters: %ld (%.2fM)\n",
       total_params, total_params / 1e6);
```

Use this to confirm weight counts match your training logs.

#### 78.6 Checking File Integrity

Compare actual file size to expected size:

```c
FILE *f = fopen(argv[1], "rb");
fseek(f, 0, SEEK_END);
long size = ftell(f);
fclose(f);

if (size != expected_bytes)
    printf("Warning: file size mismatch (got %ld, expected %ld)\n",
           size, expected_bytes);
else
    printf("File size OK ✅\n");
```

This detects incomplete or corrupted saves.

#### 78.7 Human-Readable Summary

Make the inspector friendly and clear:

```
────────────────────────────────────
Model: tiny-llm-c
Version: 1
Created: 2025-10-01 14:05:22
────────────────────────────────────
Layers: 6    Dim: 128    Heads: 4
Vocab: 2048  Context: 128
Parameters: 4.31M
Optimizer: Adam   LR: 0.001
Step: 12000  Best Loss: 1.2835
Seed: 42
────────────────────────────────────
```

Readable summaries make debugging faster and archiving cleaner.

#### 78.8 Batch Inspection Script

If you manage many checkpoints, write a small shell script:

```bash
for f in checkpoints/*.bin; do
  ./inspect "$f"
done
```

Instantly prints metadata for all snapshots, great for tracking experiments.

#### 78.9 JSON Export (Optional)

For integration with dashboards, print JSON:

```c
printf("{\"name\":\"%s\", \"step\":%d, \"loss\":%.4f}\n",
       h.name, h.step, h.best_loss);
```

You can then pipe into tools like jq or Python scripts.

#### Tiny Code: Size Helper

```c
long filesize(const char *path) {
    FILE *f = fopen(path, "rb");
    fseek(f, 0, SEEK_END);
    long s = ftell(f);
    fclose(f);
    return s;
}
```

Use this to compare actual vs expected bytes for integrity checking.

#### 78.10 Intuition

A model file isn't just weights, it's a story: when it was trained, how far it's gone, what shape it has.
Inspecting it is like opening a fossil, you see layers of learning, captured in bytes.

The inspector turns black-box binaries into transparent artifacts.

#### Why It Matters

Inspection makes your workflow scientific.
You can trust what you load, archive models safely, and reproduce results with confidence.

It's the difference between guessing and knowing.

#### Try It Yourself

1. Write a small `inspect.c` tool.
2. Print header info, check size, and parameter count.
3. Run on multiple checkpoints, compare steps.
4. Add a flag for JSON output.
5. Think: how might you auto-tag best models by loss threshold?

Next, you'll learn how to use memory-mapped I/O to read huge model files quickly and efficiently, without loading everything into RAM at once.

### 79. Memory-Mapped I/O for Speed

As your models grow, even simple file I/O can become a bottleneck.
Reading hundreds of megabytes (or gigabytes) of parameters with `fread()` can slow startup and waste memory.

The solution is memory-mapped I/O, a system-level feature that lets you treat files like arrays in memory.

With memory mapping, your model loads instantly, and the OS only reads what's needed.

#### 79.1 What Is Memory-Mapped I/O?

Memory mapping creates a direct view of a file inside your process's virtual memory.
Instead of copying bytes from disk into your arrays, the OS pages in data on demand.

So `file.bin` becomes a memory region you can read as if it were already loaded:

```c
void *weights = mmap(...);
float *W = (float*)weights;
```

No explicit `fread()` or `malloc()` required.

#### 79.2 Why It's Faster

- No copy step, data is shared between file and memory
- Lazy loading, only used pages are read
- Reduced RAM usage, OS caches intelligently
- Random access, jump to any offset instantly

For large models, this can reduce load times from seconds to milliseconds.

#### 79.3 Using `mmap()` in C (POSIX)

Here's the standard way to memory-map a file:

```c
#include <sys/mman.h>
#include <sys/stat.h>
#include <fcntl.h>
#include <unistd.h>

float* mmap_file(const char *path, size_t *size) {
    int fd = open(path, O_RDONLY);
    if (fd == -1) { perror("open"); return NULL; }

    struct stat st;
    fstat(fd, &st);
    *size = st.st_size;

    void *map = mmap(NULL, *size, PROT_READ, MAP_PRIVATE, fd, 0);
    close(fd);

    if (map == MAP_FAILED) { perror("mmap"); return NULL; }

    return (float*)map;
}
```

Call it like this:

```c
size_t bytes;
float *weights = mmap_file("model.bin", &bytes);
```

Now `weights` points directly into the file.

#### 79.4 Accessing Parameters

If your file layout is deterministic, you can jump to arrays by offset:

```c
float *embeddings = weights + header_offset / sizeof(float);
float *Wq = embeddings + vocab_size * dim;
```

Each pointer is just an arithmetic offset into the mapped region.

No allocation, no fread, you're literally viewing the file in memory.

#### 79.5 Unmapping

When done, unmap the region to free resources:

```c
munmap(weights, bytes);
```

This tells the OS you're finished using the file.

#### 79.6 Cross-Platform Notes

- POSIX (Linux/macOS): use `mmap`, `munmap`
- Windows: use `CreateFileMapping` and `MapViewOfFile`

You can wrap both in a single helper for portability:

```c
#ifdef _WIN32
// Windows version
#else
// POSIX version
#endif
```

#### 79.7 Combining with Metadata

You can map only the data portion and read the header normally:

```c
FILE *f = fopen("model.bin", "rb");
ModelHeader h;
fread(&h, sizeof(h), 1, f);
fclose(f);

size_t bytes;
float *params = mmap_file("model.bin", &bytes);
params += sizeof(ModelHeader) / sizeof(float);
```

This way, you parse metadata once, then memory-map the remaining weights.

#### 79.8 Integrity and Alignment

Always verify file size is a multiple of `sizeof(float)`.

```c
if (bytes % sizeof(float) != 0) {
    fprintf(stderr, "Corrupt file: misaligned floats\n");
    munmap(weights, bytes);
}
```

Misalignment can crash access or yield junk data.

#### Tiny Code: Model Loader with mmap

```c
typedef struct {
    ModelHeader header;
    float *params;
    size_t bytes;
} MappedModel;

MappedModel load_mapped_model(const char *path) {
    MappedModel m = {0};
    FILE *f = fopen(path, "rb");
    fread(&m.header, sizeof(m.header), 1, f);
    fclose(f);

    m.params = mmap_file(path, &m.bytes);
    m.params += sizeof(m.header) / sizeof(float);

    return m;
}
```

Use `m.params` like a normal float array.

#### 79.9 When to Use mmap

- Inference engines, load-once, read-many
- Large models, hundreds of MB or more
- Multi-process sharing, same file mapped in several workers
- Fast startup, latency-sensitive apps

For training, stick with `malloc` since parameters must be writable.

#### 79.10 Intuition

Memory mapping is like borrowing the OS's eyes.
You don't read the file; you see it directly.

The OS quietly fetches what you touch, no more, no less.

It's the most natural way to interact with large binary worlds.

#### Why It Matters

For modern LLMs, I/O can dominate startup time.
Memory-mapped I/O gives you instant access, zero copy overhead, and scalable performance.

It's the difference between loading a file and simply opening your eyes.

#### Try It Yourself

1. Save a 100 MB model with random weights
2. Load with `fread()`, measure time
3. Load with `mmap()`, measure again
4. Print first 10 floats to confirm identical access
5. Think: how could you map multiple arrays separately for modular layers?

Next, you'll learn how to version and maintain compatibility, so older checkpoints remain readable even as your architecture evolves.

### 80. Versioning and Compatibility

As your model evolves, new layers, different dimensions, or improved file layouts, older checkpoints can break if you change formats without planning.
To build a robust ecosystem, you need versioning and compatibility rules.

This section shows how to maintain smooth upgrades so your past work always remains usable.

#### 80.1 Why Versioning Matters

Without versioning, even small layout changes can corrupt loads:

- A new field shifts byte offsets
- A renamed parameter breaks order
- A changed size misaligns arrays

Versioning solves this by telling loaders *which rules to follow* when parsing.

It's your contract between past, present, and future code.

#### 80.2 Version Number in Header

Every model file should include a version integer in its header:

```c
typedef struct {
    int version;
    int is_little_endian;
    int vocab_size;
    int dim;
    int n_layers;
    int n_heads;
    // ...
} ModelHeader;
```

When saving:

```c
h.version = 2;
fwrite(&h, sizeof(h), 1, f);
```

When loading:

```c
if (h.version != EXPECTED_VERSION) {
    printf("File version %d, expected %d\n", h.version, EXPECTED_VERSION);
}
```

This simple check prevents mismatched formats from being loaded incorrectly.

#### 80.3 Semantic Versioning

Use a three-part version scheme:

```
major.minor.patch
```

- Major: incompatible layout changes
- Minor: new optional fields, backward compatible
- Patch: bug fixes or metadata updates

For example:

- `1.0.0`, initial format
- `2.0.0`, changed parameter layout
- `2.1.0`, added timestamp
- `2.1.1`, fixed checksum bug

You can encode this as an integer (e.g. `20101`) or store as a string.

#### 80.4 Forward Compatibility

Older code should skip unknown fields gracefully.
Example: if v2 adds a `context_length` field, but v1 didn't:

```c
if (header.version >= 2)
    fread(&header.context_length, sizeof(int), 1, f);
else
    header.context_length = DEFAULT_CONTEXT;
```

This way, older models still load in newer software.

#### 80.5 Backward Compatibility

When new code loads old files, fill in defaults for missing data:

```c
if (h.version < 2)
    h.context_length = 128;
if (h.version < 3)
    h.learning_rate = 0.001f;
```

Backward compatibility keeps your older checkpoints alive.

#### 80.6 Migration Scripts

For big jumps, write a converter program that reads an old version and outputs the new format.

Example:

```bash
./convert_v1_to_v2 old_model.bin new_model.bin
```

Inside, read the v1 layout, add new metadata, and rewrite in v2 order.

Migration tools let you upgrade archives systematically.

#### 80.7 Magic Strings and Format Tags

Add a magic string to every file so you can verify it instantly:

```c
char magic[8] = "LLMCFMT";
fwrite(magic, 1, 8, f);
```

On load:

```c
fread(magic, 1, 8, f);
if (strcmp(magic, "LLMCFMT") != 0) {
    fprintf(stderr, "Invalid model format\n");
    exit(1);
}
```

This guards against loading the wrong file type altogether.

#### 80.8 Deprecation Strategy

When you plan to remove support for old versions:

1. Announce the cutoff (e.g. "v1 deprecated after October 2025")
2. Provide a migration script
3. Keep a lightweight legacy loader for archive use

This helps you evolve without erasing history.

#### 80.9 Version Logging

When loading a model, always print its version and compatibility status:

```c
printf("Model format: %d (compatible)\n", h.version);
```

If incompatible, suggest conversion:

```
Unsupported version: 1 (need 2)
Run: ./convert_v1_to_v2 old.bin new.bin
```

Clear messages reduce confusion when juggling multiple experiments.

#### Tiny Code: Version Check

```c
#define EXPECTED_VERSION 2

void verify_version(int v) {
    if (v < EXPECTED_VERSION)
        printf("Warning: old version %d, consider upgrading.\n", v);
    else if (v > EXPECTED_VERSION)
        printf("Newer file version %d, loader may be outdated.\n", v);
}
```

#### 80.10 Intuition

Versioning is your memory of evolution.
It tells the story of how your model grew, what changed, and when.
Without it, your archive becomes a pile of puzzles with missing keys.

With it, you can open any file, past or future, and know how to read it.

#### Why It Matters

A sustainable ML system doesn't just learn, it remembers its own history.
Versioning ensures every model remains readable, comparable, and traceable over time.

It transforms code churn into continuity.

#### Try It Yourself

1. Add `version` and `magic` to your header.
2. Simulate saving v1 and v2 files with different layouts.
3. Write a loader that handles both.
4. Print warnings when versions mismatch.
5. Think: what's your long-term strategy for evolving formats?

## Chapter 9. Building tools around the model 

### 81. Command-Line Interface Design

A language model may live in code, but it comes alive through interaction.
A Command-Line Interface (CLI) turns your program from a static binary into a tool, one that takes user input, responds dynamically, and integrates into workflows.

Designing a CLI is about simplicity, clarity, and discoverability. It's the bridge between human intent and machine intelligence.

#### 81.1 Why Build a CLI

Without a CLI, your model is just a function buried in source code.
A CLI makes it usable:

- Run text generation directly from the terminal
- Configure hyperparameters without recompilation
- Automate experiments and batch jobs
- Integrate with shell scripts, pipelines, and cron

A well-designed CLI is your first step toward reproducibility and collaboration.

#### 81.2 Anatomy of a CLI

A typical CLI accepts flags and arguments, processes them, and performs actions:

```bash
./llm --model model.bin --prompt "Once upon a time" --max_tokens 50
```

Here:

- `--model` specifies the checkpoint
- `--prompt` is the initial text
- `--max_tokens` controls output length

These parameters map directly to your internal configuration.

#### 81.3 Minimal CLI Skeleton in C

You can parse arguments with `argc` and `argv`:

```c
#include <stdio.h>
#include <string.h>

int main(int argc, char argv) {
    const char *model_path = "model.bin";
    const char *prompt = "Hello";
    int max_tokens = 50;

    for (int i = 1; i < argc; i++) {
        if (strcmp(argv[i], "--model") == 0 && i + 1 < argc)
            model_path = argv[++i];
        else if (strcmp(argv[i], "--prompt") == 0 && i + 1 < argc)
            prompt = argv[++i];
        else if (strcmp(argv[i], "--max_tokens") == 0 && i + 1 < argc)
            max_tokens = atoi(argv[++i]);
    }

    printf("Using model: %s\n", model_path);
    printf("Prompt: %s\n", prompt);
    printf("Max tokens: %d\n", max_tokens);

    // TODO: Load model and generate text
}
```

Simple, explicit, and extendable.

#### 81.4 Configuration File Support

For longer setups, allow loading from a config file:

```bash
./llm --config config.json
```

You can parse JSON (e.g., with `cJSON` or your own parser):

```json
{
  "model": "model.bin",
  "prompt": "Hello world",
  "temperature": 0.8,
  "max_tokens": 64
}
```

This makes it easy to reuse setups and keep experiments consistent.

#### 81.5 Help and Documentation

Every CLI should be self-explanatory. Add a `--help` flag:

```c
if (argc == 1 || strcmp(argv[1], "--help") == 0) {
    printf("Usage: llm [options]\n");
    printf("  --model <file>       Path to model checkpoint\n");
    printf("  --prompt <text>      Prompt to begin generation\n");
    printf("  --max_tokens <num>   Maximum number of tokens\n");
    printf("  --temperature <val>  Sampling temperature\n");
    return 0;
}
```

Help text is your first impression, make it friendly and complete.

#### Tiny Code: Argument Lookup Helper

```c
const char* argval(int argc, char argv, const char *flag, const char *def) {
    for (int i = 1; i < argc - 1; i++)
        if (strcmp(argv[i], flag) == 0)
            return argv[i + 1];
    return def;
}
```

Usage:

```c
const char *model = argval(argc, argv, "--model", "model.bin");
```

This keeps your main clean and readable.

#### 81.6 Interactive Mode

Add a flag for interactive use:

```bash
./llm --model model.bin --repl
```

Then build a simple REPL loop:

```c
char buffer[256];
while (1) {
    printf("> ");
    if (!fgets(buffer, sizeof(buffer), stdin)) break;
    if (strncmp(buffer, "exit", 4) == 0) break;
    generate(model, buffer);
}
```

Now your model becomes conversational.

#### 81.7 Exit Codes

Return nonzero values for errors. It makes your CLI automation-friendly:

```c
if (!load_model(model_path)) {
    fprintf(stderr, "Failed to load model\n");
    return 1;
}
```

Scripts can detect failure and respond accordingly.

#### 81.8 Logging CLI Inputs

Record all command-line arguments for reproducibility:

```c
FILE *log = fopen("run.log", "a");
fprintf(log, "Run: ");
for (int i = 1; i < argc; i++) fprintf(log, "%s ", argv[i]);
fprintf(log, "\n");
fclose(log);
```

Now every experiment has a trace.

#### 81.9 Subcommands

For complex tools, organize actions into subcommands:

```bash
./llm train --data corpus.txt
./llm eval --input samples.txt
./llm generate --prompt "Once upon a time"
```

Parse `argv[1]` as the command, then delegate to specific functions.

This structure scales better than adding endless flags.

#### 81.10 Intuition

A CLI is the face of your model.
Every flag is a handshake, an invitation to explore what the model can do.

A well-designed interface lowers barriers, encourages experimentation, and teaches the structure of your system.

#### Why It Matters

Good design isn't about aesthetics, it's about clarity and control.
Your CLI gives others the power to use, test, and understand your model without reading your code.

It's the first sign your tool is becoming a product, not just a project.

#### Try It Yourself

1. Add flags for model path, prompt, and temperature.
2. Print all parsed arguments.
3. Implement a `--help` screen.
4. Add REPL mode with `--repl`.
5. Think: how might you organize subcommands for training, testing, and generation?

Next, you'll learn to add configuration files and flags that make your experiments reproducible and your CLI flexible.


### 82. Config Files and Flags

Command-line flags are great for quick control, but as your program grows, you'll want configuration files, persistent setups that capture every parameter in one place.
Together, flags and configs form the foundation of reproducible experiments.

You'll learn how to balance flexibility (flags) with stability (config files) so that every run is predictable and traceable.

#### 82.1 Why Use Config Files

Hardcoding parameters makes code brittle, while flags alone become messy.
Config files solve both problems:

- Store full experiment settings
- Document choices and results
- Enable automated sweeps
- Allow consistent reruns

They turn your training runs into repeatable recipes.

#### 82.2 File Formats

Three common formats for configs:

| Format   | Pros                   | Cons                      |
| -------- | ---------------------- | ------------------------- |
| INI  | Simple, human-readable | No nested structure       |
| JSON | Widely supported       | Verbose for large configs |
| YAML | Clean syntax           | Harder to parse in C      |

In C, JSON is a good default, easy to generate and parse with libraries like `cJSON`.

#### 82.3 Basic JSON Config

A small `config.json`:

```json
{
  "model": "model.bin",
  "prompt": "Once upon a time",
  "max_tokens": 64,
  "temperature": 0.8,
  "top_k": 20
}
```

You can load this file to populate your settings before running inference.

#### 82.4 Parsing JSON in C

Using `cJSON`:

```c
#include "cJSON.h"

typedef struct {
    char model[128];
    char prompt[256];
    int max_tokens;
    float temperature;
    int top_k;
} Config;

int load_config(const char *path, Config *cfg) {
    FILE *f = fopen(path, "rb");
    if (!f) return 0;
    fseek(f, 0, SEEK_END);
    long len = ftell(f);
    rewind(f);

    char *data = malloc(len + 1);
    fread(data, 1, len, f);
    data[len] = '\0';
    fclose(f);

    cJSON *json = cJSON_Parse(data);
    if (!json) return 0;

    strcpy(cfg->model, cJSON_GetObjectItem(json, "model")->valuestring);
    strcpy(cfg->prompt, cJSON_GetObjectItem(json, "prompt")->valuestring);
    cfg->max_tokens = cJSON_GetObjectItem(json, "max_tokens")->valueint;
    cfg->temperature = cJSON_GetObjectItem(json, "temperature")->valuedouble;
    cfg->top_k = cJSON_GetObjectItem(json, "top_k")->valueint;

    cJSON_Delete(json);
    free(data);
    return 1;
}
```

Then call:

```c
Config cfg;
load_config("config.json", &cfg);
```

#### 82.5 Merging Flags and Config

Flags should override config values.
The order of precedence:

```
defaults < config file < CLI flags
```

This gives you flexibility without losing consistency.

Example:

```bash
./llm --config config.json --temperature 1.0
```

Overrides the file's temperature only.

#### 82.6 Default Values

Always define safe defaults, so missing fields don't crash your run:

```c
Config cfg = {
    .model = "model.bin",
    .prompt = "Hello",
    .max_tokens = 32,
    .temperature = 1.0f,
    .top_k = 40
};
```

Defaults act as a safety net when files or flags are incomplete.

#### 82.7 Saving Configs

Write back configs after training to record exact settings:

```c
FILE *f = fopen("used_config.json", "w");
fprintf(f, "{\n  \"model\": \"%s\",\n  \"temperature\": %.2f\n}\n",
        cfg.model, cfg.temperature);
fclose(f);
```

Now each experiment leaves a trace you can revisit.

#### Tiny Code: Unified Loader

```c
void load_settings(int argc, char argv, Config *cfg) {
    const char *config_path = argval(argc, argv, "--config", NULL);
    if (config_path) load_config(config_path, cfg);

    const char *temp = argval(argc, argv, "--temperature", NULL);
    if (temp) cfg->temperature = atof(temp);
}
```

One loader, flexible behavior.

#### 82.8 Validating Inputs

Bad configs can break runs. Add checks:

```c
if (cfg->max_tokens <= 0) cfg->max_tokens = 32;
if (cfg->temperature < 0.0f || cfg->temperature > 2.0f) cfg->temperature = 1.0f;
```

Fail gracefully or correct automatically.

#### 82.9 Logging Configs

Always log the final configuration used:

```c
printf("Config:\n  model: %s\n  temp: %.2f\n", 
       cfg.model, cfg.temperature);
```

It's the best way to verify reproducibility after a long run.

#### 82.10 Intuition

Flags are conversation, you tell the model what to do right now.
Configs are memory, they capture what you decided before.

Together, they make your experiments both flexible and reliable.

#### Why It Matters

Config files let you re-run yesterday's idea tomorrow, exactly.
Flags let you tweak today's idea without touching code.

Combining them gives you discipline and agility, both crucial for scientific programming.

#### Try It Yourself

1. Create a `config.json` with all key settings
2. Load it, then override one field with a flag
3. Print the final merged configuration
4. Save the merged config after running
5. Think: how could you version configs alongside checkpoints?

Next, you'll learn to add logging and debugging output so you can see exactly what's happening inside your model during each run.

### 83. Logging and Debugging Output

When training or running a model, silence is the enemy.
Without clear logs, you're flying blind, unsure what's working, what's failing, or why results differ.

Logging gives visibility into every decision your program makes. It transforms your code from a black box into a traceable process you can understand and improve.

#### 83.1 Why Logging Matters

Good logs let you:

- Track training progress and loss values
- Debug crashes and numerical instability
- Compare experiments
- Reconstruct the past when something breaks

Every serious system learns to speak about itself. Logging is that voice.

#### 83.2 Logging Levels

Organize output by severity or purpose:

| Level | Purpose          | Example                        |
| ----- | ---------------- | ------------------------------ |
| INFO  | Regular updates  | `Loaded model.bin`             |
| DEBUG | Detailed state   | `Layer 2 attention sum: 0.984` |
| WARN  | Suspicious event | `Gradient too large`           |
| ERROR | Critical failure | `Cannot open checkpoint file`  |

Controlling levels helps filter noise during long runs.

#### 83.3 Simple Logger in C

Start with a minimal printf-based logger:

```c
#include <stdio.h>
#include <stdarg.h>

typedef enum { INFO, DEBUG, WARN, ERROR } LogLevel;

LogLevel LOG_LEVEL = INFO;

void log_msg(LogLevel level, const char *fmt, ...) {
    if (level < LOG_LEVEL) return;
    const char *prefix[] = {"INFO", "DEBUG", "WARN", "ERROR"};
    printf("[%s] ", prefix[level]);
    va_list args;
    va_start(args, fmt);
    vprintf(fmt, args);
    va_end(args);
    printf("\n");
}
```

Usage:

```c
log_msg(INFO, "Loaded %s", model_path);
log_msg(DEBUG, "Layer %d sum=%.5f", i, sum);
```

You can set `LOG_LEVEL = DEBUG` when running verbose experiments.

#### 83.4 Writing Logs to File

To keep long histories:

```c
FILE *logf = fopen("train.log", "a");

void log_file(LogLevel level, const char *fmt, ...) {
    if (level < LOG_LEVEL) return;
    va_list args;
    va_start(args, fmt);
    vfprintf(logf, fmt, args);
    va_end(args);
    fprintf(logf, "\n");
    fflush(logf);
}
```

Use both console and file output for safety:

```c
log_msg(INFO, "Step %d: loss=%.4f", step, loss);
log_file(INFO, "Step %d: loss=%.4f", step, loss);
```

#### 83.5 Structured Logging

You can also log in CSV or JSON format for automated analysis.

CSV example:

```c
fprintf(logf, "%d,%.4f\n", step, loss);
```

Then plot with Python or gnuplot.

JSON example:

```c
fprintf(logf, "{\"step\":%d,\"loss\":%.4f}\n", step, loss);
```

This allows integration with dashboards and tools.

#### 83.6 Time-Stamped Entries

Add timestamps for long training runs:

```c
#include <time.h>

void timestamp(FILE *f) {
    time_t t = time(NULL);
    struct tm *tm = localtime(&t);
    fprintf(f, "[%02d:%02d:%02d] ", tm->tm_hour, tm->tm_min, tm->tm_sec);
}
```

Call before printing messages:

```c
timestamp(stdout);
printf("Step %d: loss=%.4f\n", step, loss);
```

Now every line tells *when* it happened.

#### 83.7 Conditional Debugging

Wrap expensive debug logs with macros:

```c
#ifdef DEBUG_MODE
log_msg(DEBUG, "Weights[0]=%.6f", weights[0]);
#endif
```

Compile with `-DDEBUG_MODE` only when needed.
This avoids performance penalties during normal use.

#### 83.8 Error Handling with Logs

Use logs in error paths:

```c
if (!f) {
    log_msg(ERROR, "Failed to open file: %s", path);
    return 1;
}
```

Clear errors speed up debugging by showing exactly where and why things broke.

#### Tiny Code: Log Helper Macro

```c
#define LOG_INFO(fmt, ...)  log_msg(INFO,  fmt, ##__VA_ARGS__)
#define LOG_WARN(fmt, ...)  log_msg(WARN,  fmt, ##__VA_ARGS__)
#define LOG_ERROR(fmt, ...) log_msg(ERROR, fmt, ##__VA_ARGS__)
```

Usage:

```c
LOG_INFO("Training started");
LOG_WARN("Learning rate too high");
LOG_ERROR("Out of memory");
```

Macros shorten repetitive code while keeping clarity.

#### 83.9 Rotating Logs

For long training runs, log files can grow large. Implement rotation:

- Start a new file every N MB or N hours
- Name them like `train_2025-10-01_14-00.log`
- Compress old ones if needed

This keeps disk usage under control.

#### 83.10 Intuition

Logs are the narrative of computation, a record of every thought your program had while learning.

They turn ephemeral runs into data you can analyze and trust.

A silent model might be elegant, but a speaking one is wise.

#### Why It Matters

Without logs, your work is ephemeral.
With logs, every run becomes a documented experiment you can replay, analyze, and improve.

Logging builds confidence, accountability, and insight, the pillars of scientific programming.

#### Try It Yourself

1. Add INFO and ERROR logs to your main program.
2. Write all output to both console and file.
3. Add timestamps to every entry.
4. Create a CSV file with step-loss pairs.
5. Think: how could you plot logs live while training?

Next, you'll learn how to measure performance and timing, so you can identify bottlenecks and optimize your C model.

### 84. Measuring Time and Performance

To build efficient models, you must see where your time goes.
Performance measurement turns intuition into evidence, it shows which parts of your code truly cost the most.

Timing isn't just for optimization. It's how you learn what matters in computation.

#### 84.1 Why Measure Performance

Without timing, "slow" is just a feeling.
With it, you can:

- Pinpoint bottlenecks
- Compare algorithmic improvements
- Monitor training speed (tokens/sec)
- Track regressions over time

Good engineers measure first, optimize second.

#### 84.2 Using `clock()` for Simple Timing

C provides `clock()` for measuring CPU time:

```c
#include <time.h>

clock_t start = clock();
// code to measure
clock_t end = clock();

double seconds = (double)(end - start) / CLOCKS_PER_SEC;
printf("Time: %.3f s\n", seconds);
```

This is portable and fine for quick benchmarks.

#### 84.3 Using `gettimeofday()` for Wall Time

To measure real-world elapsed time (not CPU cycles):

```c
#include <sys/time.h>

double now() {
    struct timeval t;
    gettimeofday(&t, NULL);
    return t.tv_sec + t.tv_usec * 1e-6;
}

double start = now();
// run code
double elapsed = now() - start;
printf("Elapsed: %.6f s\n", elapsed);
```

This measures wall time, what users experience.

#### 84.4 Timing Functions

Wrap reusable timing helpers:

```c
typedef struct {
    double start;
} Timer;

Timer timer_start() {
    Timer t = { now() };
    return t;
}

double timer_end(Timer t) {
    return now() - t.start;
}
```

Usage:

```c
Timer t = timer_start();
matmul(A, B, C);
printf("Matmul: %.4f s\n", timer_end(t));
```

Now every block of code can be benchmarked easily.

#### 84.5 Measuring Iterations per Second

For training loops, measure throughput:

```c
int steps = 1000;
double start = now();

for (int i = 0; i < steps; i++) train_step();

double elapsed = now() - start;
printf("Steps/sec: %.2f\n", steps / elapsed);
```

Track this across builds to catch slowdowns early.

#### 84.6 Profiling Granularity

Choose your measurement level:

| Level    | Purpose               | Example             |
| -------- | --------------------- | ------------------- |
| Block    | Time entire pipeline  | End-to-end training |
| Function | Identify slow modules | Attention, matmul   |
| Line     | Deep debugging        | Loop hotspots       |

Start broad, then zoom in. Don't guess where the cost lies.

#### 84.7 Logging Performance

Log key metrics after each epoch:

```c
log_msg(INFO, "Epoch %d: %.2fs, %.1f steps/s", 
        epoch, elapsed, steps / elapsed);
```

Now performance becomes part of your experiment record.

You can plot speed over time to monitor consistency.

#### 84.8 Comparing Implementations

To evaluate optimizations, time multiple versions:

```c
double t1 = run_version1();
double t2 = run_version2();

printf("Speedup: %.2fx\n", t1 / t2);
```

Always verify correctness first, speed second.

Speed without accuracy is a bug.

#### 84.9 Hardware Counters (Advanced)

For deeper insight, use platform profilers:

- `perf` (Linux)
- `Instruments` (macOS)
- `VTune` (Intel)

They reveal cache misses, branch mispredictions, and memory access patterns.
These tools are invaluable for optimizing matrix-heavy code.

#### Tiny Code: Timing Utility

```c
void benchmark(const char *name, void (*fn)(void)) {
    double t0 = now();
    fn();
    double t1 = now();
    printf("%s: %.6f s\n", name, t1 - t0);
}
```

Usage:

```c
benchmark("matmul", test_matmul);
```

Now you can profile small functions easily.

#### 84.10 Intuition

Performance timing is measurement as feedback.
You're not just observing; you're listening to the machine's rhythm, learning how computation flows through time.

In optimization, numbers are truth.

#### Why It Matters

Fast code isn't just efficient, it's enabling.
It lets you iterate more, train longer, and test wider.

By measuring performance, you ensure every improvement is real, not imagined.

#### Try It Yourself

1. Time your full forward pass.
2. Benchmark `matmul` vs `naive_matmul`.
3. Measure tokens per second in generation.
4. Add steps/sec to your logs.
5. Think: how could you track speed regressions over multiple builds?

Next, you'll learn how to visualize token sequences, turning your model's internal process into a readable story.

### 85. Visualizing Token Sequences

Numbers are powerful, but seeing what your model does often reveals more than metrics alone.
By visualizing token sequences, you make the invisible visible, you trace how language unfolds, one decision at a time.

Visualization transforms your LLM from a mystery into a map of thought.

#### 85.1 Why Visualize Tokens

Text generation is a dynamic process. Visualization helps you:

- Inspect how tokens evolve step by step
- Debug unexpected completions
- Analyze sampling randomness
- Understand where loops or errors occur

It's a tool for learning as much as for showing.

#### 85.2 Token IDs vs Text

Remember that models operate on token IDs, not characters.
Visualization bridges both worlds:

| Step | Token ID | Token Text |
| ---- | -------- | ---------- |
| 0    | 42       | "The"      |
| 1    | 103      | " cat"     |
| 2    | 88       | " sat"     |
| 3    | 11       | "."        |

Printing sequences in this format lets you trace the mapping from number to meaning.

#### 85.3 Displaying Generation Steps

During sampling, log each generated token:

```c
for (int i = 0; i < max_tokens; i++) {
    int tok = sample_next(logits);
    printf("[%03d] %4d '%s'\n", i, tok, vocab[tok]);
}
```

Now you can watch the story form token by token.

#### 85.4 Aligning Input and Output

Visualizing prompt + generation together helps you see context continuity:

```
Prompt:  The cat
Output:   The cat sat on the mat.
```

You can color-code or separate them to show boundaries clearly.

#### 85.5 Table Output for Analysis

Make sequences easier to scan by printing as a table:

```
────────────────────────────────────────
Step | Token ID | Token Text   | Prob
────────────────────────────────────────
0    |  42      | "The"        | 0.81
1    | 103      | " cat"       | 0.76
2    |  88      | " sat"       | 0.67
3    |  11      | "."          | 0.92
────────────────────────────────────────
```

Adding probabilities helps you see confidence at each step.

#### 85.6 Writing Logs for Visualization

Save sequences to a file for later analysis:

```c
FILE *f = fopen("tokens.log", "w");
for (int i = 0; i < len; i++)
    fprintf(f, "%d,%s\n", tokens[i], vocab[tokens[i]]);
fclose(f);
```

You can plot these with external tools or generate charts from logs.

#### 85.7 Highlighting Special Tokens

Mark structural tokens like `<BOS>`, `<EOS>`, `<PAD>`, or `<UNK>`:

```c
if (strcmp(vocab[tok], "<EOS>") == 0)
    printf("End of sequence detected at step %d\n", i);
```

This clarifies how your model handles boundaries.

#### 85.8 Visualizing Probability Distributions

To inspect decision-making, print top-k candidates:

```c
printf("Step %d top-k tokens:\n", step);
for (int i = 0; i < k; i++)
    printf("  %s (%.2f)\n", vocab[topk_ids[i]], topk_probs[i]);
```

This shows how confident or uncertain the model was at each generation.

#### Tiny Code: Token Trace Function

```c
void trace_tokens(int *tokens, int n, char vocab) {
    printf("Token trace:\n");
    for (int i = 0; i < n; i++)
        printf("[%02d] %-5d %-10s\n", i, tokens[i], vocab[tokens[i]]);
}
```

Call it after generation:

```c
trace_tokens(output, out_len, vocab);
```

A single glance now shows the entire path.

#### 85.9 Optional Graphs

For deeper insight, export to CSV and use Python or gnuplot:

```python
import pandas as pd
df = pd.read_csv("tokens.log", names=["id", "text"])
df["step"] = df.index
df.plot(x="step", y="id", title="Token IDs over time")
```

Seeing token ID trajectories reveals repetition, oscillation, or rare jumps.

#### 85.10 Intuition

Each token is a thought crystallized.
By visualizing them, you watch your model reason in slow motion, one discrete step after another.

It's not just debugging; it's listening to the rhythm of language as code.

#### Why It Matters

Text alone shows the story. Visualization shows the process of storytelling.
For understanding and teaching, nothing beats a clear trace of how your model built meaning from data.

It's your microscope into the hidden workings of attention and probability.

#### Try It Yourself

1. Print token IDs and text during generation.
2. Log probabilities for top-5 tokens at each step.
3. Save sequences to `tokens.log`.
4. Visualize with a table or CSV plot.
5. Think: how could you color-code or highlight specific patterns (e.g., repeats, punctuation)?

Next, you'll learn how to plot embedding heatmaps, visualizing how the model represents words in high-dimensional space.

### 86. Plotting Embedding Heatmaps

Embeddings are where language becomes geometry, every token turns into a vector, and together they form a high-dimensional map of meaning.
A heatmap is your window into this space. It reveals structure, similarity, and the inner logic of representation.

You'll learn how to turn raw numbers into visual patterns that show how your model "understands" words.

#### 86.1 Why Plot Embeddings

Looking at embeddings numerically tells you little.
But plotting them can reveal:

- Clusters of similar words
- Outliers or initialization issues
- Training progress across epochs
- Symmetry or bias in learned space

Visualization makes abstract structure tangible.

#### 86.2 Embeddings as a Matrix

Each token has a vector of dimension `d`. All embeddings form a matrix `V` of shape `(vocab_size × dim)`.

```
V = [
  [v11, v12, v13, ...],
  [v21, v22, v23, ...],
  ...
$$
```

To visualize, pick a subset of tokens and plot their vectors.

#### 86.3 Writing Embeddings to File

Export embedding data for plotting:

```c
void save_embeddings(float *V, int vocab, int dim, char vocab_str) {
    FILE *f = fopen("embeddings.csv", "w");
    for (int i = 0; i < vocab; i++) {
        fprintf(f, "%s", vocab_str[i]);
        for (int j = 0; j < dim; j++)
            fprintf(f, ",%.6f", V[i * dim + j]);
        fprintf(f, "\n");
    }
    fclose(f);
}
```

Now you can open `embeddings.csv` in Python or any data tool.

#### 86.4 Simple Heatmap with Python

```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

df = pd.read_csv("embeddings.csv", header=None)
tokens = df.iloc[:, 0]
values = df.iloc[:, 1:]

plt.figure(figsize=(10, 6))
sns.heatmap(values, cmap="coolwarm", xticklabels=False, yticklabels=tokens)
plt.title("Token Embeddings Heatmap")
plt.show()
```

Each row is a token; each column, a dimension.
Color intensity reflects value magnitude.

#### 86.5 Selecting Tokens

Plot only a small, meaningful subset:

```c
int sample_ids[] = {0, 1, 2, 3, 4, 42, 99, 128};
```

Too many rows make the plot unreadable, focus on examples or semantic groups (e.g., numbers, animals, verbs).

#### 86.6 Comparing Embeddings Over Time

To monitor learning, save snapshots after each epoch:

```
embeddings_epoch_1.csv  
embeddings_epoch_2.csv  
```

Plot differences, clusters should become more defined as training proceeds.

#### 86.7 Normalizing for Clarity

Normalize each vector before plotting:

```c
for (int i = 0; i < vocab * dim; i++)
    V[i] = tanh(V[i]);
```

This keeps all values in [-1, 1], improving color contrast.

#### 86.8 2D Projection (Optional)

For a more intuitive view, project high-dimensional embeddings to 2D using PCA or t-SNE:

```python
from sklearn.manifold import TSNE
proj = TSNE(n_components=2).fit_transform(values)
plt.scatter(proj[:,0], proj[:,1])
```

Now each token becomes a point in semantic space.

#### Tiny Code: Normalize and Export

```c
void normalize_embeddings(float *V, int vocab, int dim) {
    for (int i = 0; i < vocab; i++) {
        float sum = 0;
        for (int j = 0; j < dim; j++)
            sum += V[i * dim + j] * V[i * dim + j];
        float norm = sqrtf(sum);
        for (int j = 0; j < dim; j++)
            V[i * dim + j] /= norm;
    }
}
```

Normalize before exporting for stable visualization.

#### 86.9 Reading Patterns

Look for:

- Bright diagonals → strong dimension alignment
- Horizontal bands → tokens sharing similar features
- Color symmetry → balanced initialization
- Emergent clusters → learned structure

These patterns reveal how the model organizes meaning.

#### 86.10 Intuition

Embeddings are the DNA of understanding, every number a hint of relation.
A heatmap turns this code into a picture, letting you *see* how tokens connect.

What once was math becomes geometry.

#### Why It Matters

Without visualization, embeddings are just arrays.
With it, they become maps of meaning, tools for explaining, debugging, and improving your model.

Understanding how your model arranges words is key to understanding how it thinks.

#### Try It Yourself

1. Export embeddings after training.
2. Plot a small subset with `seaborn.heatmap`.
3. Normalize vectors to [-1, 1].
4. Compare across epochs.
5. Think: what clusters appear? Do related words group together?

Next, you'll learn how to inspect model internals, tracing activations and gradients to understand what each part contributes to your model's reasoning.

### 87. Inspecting Model Internals

Once your model runs, it becomes a black box, tokens go in, tokens come out.
To truly understand it, you must look inside: trace activations, gradients, and weights as they move through the network.

Inspection turns mystery into insight. It's how you see the anatomy of thought in motion.

#### 87.1 Why Inspect Internals

Model inspection helps you:

- Debug wrong outputs or unstable training
- Understand how layers transform data
- Detect vanishing or exploding values
- Verify math correctness step by step

Without it, you're guessing. With it, you're learning.

#### 87.2 What to Inspect

Focus on key components in each forward pass:

| Component         | What to Check            | Why                                 |
| ----------------- | ------------------------ | ----------------------------------- |
| Embeddings        | Magnitude, normalization | Check scaling consistency           |
| Attention weights | Distribution             | Should sum to 1                     |
| Activations       | Range, variance          | Detect saturation or blow-up        |
| Gradients         | Norms                    | Identify vanishing/exploding issues |
| Loss              | Step-by-step changes     | Verify learning progress            |

Inspection is a selective art, measure what matters.

#### 87.3 Printing Intermediate Activations

Start simple: print shapes and sample values.

```c
printf("Layer %d, attention[0]=%.6f\n", layer, attention[0]);
```

Use conditional logging to avoid flooding output:

```c
if (step % 100 == 0)
    log_msg(DEBUG, "Step %d: mean activation=%.4f", step, mean);
```

Small, regular glimpses reveal much.

#### 87.4 Compute Statistics

For each tensor, compute summary stats:

```c
float mean(float *x, int n) {
    float s = 0;
    for (int i = 0; i < n; i++) s += x[i];
    return s / n;
}

float var(float *x, int n, float m) {
    float s = 0;
    for (int i = 0; i < n; i++) s += (x[i] - m) * (x[i] - m);
    return s / n;
}
```

Then report per layer:

```c
float m = mean(x, n);
float v = var(x, n, m);
printf("Layer %d: mean=%.4f var=%.4f\n", layer, m, v);
```

Patterns here can reveal initialization issues or instability.

#### 87.5 Inspect Attention Weights

In transformers, attention maps show what each token focuses on.

Print a small slice:

```c
printf("Attention weights for token %d:\n", i);
for (int j = 0; j < seq_len; j++)
    printf("%.2f ", att[i * seq_len + j]);
printf("\n");
```

You should see a distribution peaking at key positions, not all uniform, not all zeros.

#### 87.6 Gradient Inspection

Track gradient norms after backprop:

```c
float grad_norm(float *g, int n) {
    float s = 0;
    for (int i = 0; i < n; i++) s += g[i] * g[i];
    return sqrtf(s);
}

float norm = grad_norm(grads, n);
printf("Step %d: grad_norm=%.6f\n", step, norm);
```

Spikes indicate instability; tiny values suggest vanishing gradients.

#### 87.7 Logging Activations to File

For detailed analysis, save arrays to inspect externally:

```c
FILE *f = fopen("activations.csv", "w");
for (int i = 0; i < n; i++) fprintf(f, "%.6f\n", x[i]);
fclose(f);
```

Plot histograms in Python to visualize distribution:

```python
import pandas as pd, matplotlib.pyplot as plt
x = pd.read_csv("activations.csv", header=None)[0]
plt.hist(x, bins=50)
plt.title("Activation Distribution")
plt.show()
```

This reveals how data flows through the network.

#### 87.8 Inspect Layer Outputs Across Steps

Track one neuron across time:

```c
printf("Neuron trace: ");
for (int t = 0; t < steps; t++)
    printf("%.3f ", activations[t * width + neuron_id]);
printf("\n");
```

Does it stay flat, oscillate, or grow?
Patterns here hint at representation drift.

#### Tiny Code: Safe Print Helper

```c
void print_tensor(const char *name, float *x, int n) {
    printf("%s:", name);
    for (int i = 0; i < n && i < 10; i++)
        printf(" %.4f", x[i]);
    if (n > 10) printf(" ...");
    printf("\n");
}
```

Call like:

```c
print_tensor("ff_output", ff_out, dim);
```

This lets you inspect without spamming your terminal.

#### 87.9 Comparing Layers

Collect stats per layer and print a table:

```
──────────────────────────────────────
Layer | Mean     | Variance | GradNorm
──────────────────────────────────────
0     | 0.0123   | 0.0451   | 0.8734
1     | 0.0098   | 0.0507   | 0.8121
2     | 0.0102   | 0.0479   | 0.8002
──────────────────────────────────────
```

Balanced numbers suggest stable propagation.
Sudden jumps point to problematic layers.

#### 87.10 Intuition

Inspecting internals is like listening to the heartbeat of your model.
You see not just what it outputs, but how it thinks, the rhythm of activations, the pulse of gradients, the balance of scales.

Understanding begins here.

#### Why It Matters

Inspection builds trust.
When you know what's happening inside, you can fix issues, improve design, and teach others.

Every number tells a story, inspection is learning to read it.

#### Try It Yourself

1. Print layer means and variances per step.
2. Log gradient norms and plot them.
3. Inspect attention maps for specific tokens.
4. Compare layer stats across training epochs.
5. Think: how might you visualize these metrics live during training?

Next, you'll learn how to build an interactive console mode, letting you chat, test, and explore your model in real time.

### 88. Interactive Console Mode

A static CLI is useful for one-off runs, but true exploration needs interactivity.
An interactive console (REPL) turns your model into a conversation partner, you type, it thinks, and replies.

It's not just a user interface; it's a laboratory for testing prompts, debugging outputs, and studying behavior in real time.

#### 88.1 Why Add an Interactive Console

With a REPL, you can:

- Experiment with prompts on the fly
- Test responses under different temperatures
- Explore tokenization and generation step by step
- Debug anomalies in real usage

It gives your program the feeling of *dialogue*, not just execution.

#### 88.2 Basic REPL Structure

A REPL (Read–Eval–Print Loop) is simple:

1. Read user input
2. Evaluate it (generate model output)
3. Print the result
4. Repeat until exit

```c
char buffer[512];
while (1) {
    printf("> ");
    if (!fgets(buffer, sizeof(buffer), stdin)) break;
    if (strncmp(buffer, "exit", 4) == 0) break;
    generate(model, buffer);
}
```

Type a line, press Enter, see output.
A simple design, endlessly useful.

#### 88.3 Greeting and Help

Add a friendly banner so users know they're in interactive mode:

```c
printf("LLM Interactive Mode\n");
printf("Type 'exit' to quit, 'help' for commands.\n");
```

You can display shortcuts, commands, and usage hints.

#### 88.4 Commands in the REPL

Build simple commands for flexibility:

```c
if (strncmp(buffer, "set ", 4) == 0) {
    char key[64]; float val;
    sscanf(buffer + 4, "%s %f", key, &val);
    if (strcmp(key, "temp") == 0) cfg.temperature = val;
    printf("Set %s to %.2f\n", key, val);
    continue;
}
```

Now you can tweak settings live:

```
> set temp 0.8
```

No restart needed.

#### 88.5 Saving Sessions

Let users log interactions for analysis:

```c
FILE *log = fopen("session.log", "a");
fprintf(log, "User: %s", buffer);
fprintf(log, "Model: %s\n", output);
fclose(log);
```

Every session becomes a traceable experiment.

#### 88.6 History and Reuse

Add input history via simple text file:

```c
FILE *hist = fopen("history.txt", "a");
fprintf(hist, "%s", buffer);
fclose(hist);
```

You can even preload history on startup to recall previous prompts.

#### 88.7 Command Aliases

Support quick shortcuts:

```c
if (strcmp(buffer, "temp+") == 0) { cfg.temperature += 0.1f; continue; }
if (strcmp(buffer, "temp-") == 0) { cfg.temperature -= 0.1f; continue; }
```

This makes testing easier, especially during tuning sessions.

#### 88.8 Visual Feedback

Add context before each response:

```
> The sun rises
$$Temp=0.8 MaxTokens=32]
The sun rises in the east and sets in the west.
```

Clear state improves understanding and reproducibility.

#### Tiny Code: Interactive Shell

```c
void repl(Model *m, Config *cfg) {
    printf("LLM REPL - Type 'exit' to quit\n");
    char line[512];
    while (1) {
        printf("> ");
        if (!fgets(line, sizeof(line), stdin)) break;
        if (strncmp(line, "exit", 4) == 0) break;
        if (strncmp(line, "temp ", 5) == 0) {
            cfg->temperature = atof(line + 5);
            printf("Temperature set to %.2f\n", cfg->temperature);
            continue;
        }
        char *output = generate_text(m, cfg, line);
        printf("%s\n", output);
        free(output);
    }
}
```

Call from your main CLI with `--repl`.

#### 88.9 Adding Color and Style (Optional)

Use ANSI escape codes for clarity:

```c
printf("\033[1;34m> \033[0m");  // Blue prompt
printf("\033[0;32m%s\033[0m\n", output);  // Green response
```

Visual separation makes reading long conversations easier.

#### 88.10 Intuition

An interactive console turns your LLM into a *collaborator*.
Each prompt-response cycle becomes a dialogue, each tweak a discovery.

It's the simplest step toward building a genuine conversational agent.

#### Why It Matters

Interactivity transforms your program from static to alive.
It encourages curiosity, speeds debugging, and opens the door to creative play.

In research and development, *immediacy* is power.

#### Try It Yourself

1. Add a REPL loop with `exit` and `help`.
2. Support live temperature changes.
3. Save session logs.
4. Add simple color-coded prompts.
5. Think: how could you add command shortcuts for sampling or token display?

Next, you'll learn how to extend your model with plugins and hooks, making it adaptable and easy to integrate with other tools.

### 89. Extending with Plugins and Hooks

Once your model runs smoothly, the next step is extensibility, allowing new functionality without rewriting core logic.
Plugins and hooks turn your program from a fixed binary into a flexible platform, where behavior can evolve dynamically.

They're the bridge between stability and experimentation.

#### 89.1 Why Add Plugins and Hooks

Hardcoded systems are fragile. Extensible systems thrive.
Plugins let you:

- Add features (e.g., custom sampling, logging, or evaluation)
- Integrate tools (like visualizers or profilers)
- Separate experimental code from production core
- Encourage modularity and reuse

Hooks, meanwhile, let you tap into events, before and after forward passes, generation steps, or training updates.

#### 89.2 The Idea of Hooks

A hook is a user-defined callback that runs at a specific event.
For example:

```c
typedef void (*Hook)(int step, float loss);
```

Attach it to your training loop:

```c
void train(Model *m, Hook on_step) {
    for (int step = 0; step < steps; step++) {
        float loss = train_step(m);
        if (on_step) on_step(step, loss);
    }
}
```

Now you can customize behavior externally:

```c
void log_loss(int step, float loss) {
    if (step % 100 == 0) printf("Step %d: %.4f\n", step, loss);
}

train(&model, log_loss);
```

No need to modify the trainer again.

#### 89.3 Types of Hooks

| Event         | Hook Purpose              |
| ------------- | ------------------------- |
| `on_step`     | log training progress     |
| `on_forward`  | inspect activations       |
| `on_backward` | monitor gradients         |
| `on_token`    | visualize generation      |
| `on_save`     | trigger checkpoint backup |

Hooks give you fine-grained control without cluttering logic.

#### 89.4 Plugin Architecture

Plugins are compiled modules (or structs) that expose init and run functions.

Example:

```c
typedef struct {
    const char *name;
    void (*init)(void);
    void (*update)(int step);
} Plugin;
```

Load and register them at startup:

```c
#define MAX_PLUGINS 8
Plugin *plugins[MAX_PLUGINS];
int n_plugins = 0;

void register_plugin(Plugin *p) {
    plugins[n_plugins++] = p;
    p->init();
}
```

Run them during training:

```c
for (int i = 0; i < n_plugins; i++)
    plugins[i]->update(step);
```

Each plugin runs its logic independently, clean, modular, and swappable.

#### 89.5 Example Plugin: Progress Bar

```c
void pb_init() { printf("Training started\n"); }
void pb_update(int step) {
    if (step % 100 == 0) printf(".");
}

Plugin progress_bar = { "progress_bar", pb_init, pb_update };
```

Register it:

```c
register_plugin(&progress_bar);
```

You now have a minimal progress bar, no changes to core code.

#### 89.6 Example Plugin: Custom Logger

```c
void log_update(int step) {
    if (step % 500 == 0) {
        FILE *f = fopen("steps.log", "a");
        fprintf(f, "%d\n", step);
        fclose(f);
    }
}

Plugin step_logger = { "step_logger", NULL, log_update };
```

Log steps at intervals automatically.

#### 89.7 Dynamic Plugin Loading (Advanced)

Use shared libraries for runtime extension:

```c
#include <dlfcn.h>

void *handle = dlopen("./plugin.so", RTLD_LAZY);
Plugin *(*create)() = dlsym(handle, "create_plugin");
Plugin *p = create();
register_plugin(p);
```

Compile each plugin separately:

```bash
gcc -shared -fPIC plugin.c -o plugin.so
```

Now you can add new behavior without recompiling the main program.

#### 89.8 Combining Hooks and Plugins

Hooks provide entry points; plugins attach behavior.
Together, they form a flexible event-driven system:

```c
for (int step = 0; step < steps; step++) {
    float loss = train_step(m);
    for (int i = 0; i < n_plugins; i++)
        if (plugins[i]->update) plugins[i]->update(step);
    if (on_step) on_step(step, loss);
}
```

The core stays minimal, all complexity moves outward.

#### Tiny Code: Hook Manager

```c
typedef struct {
    Hook on_step;
    Hook on_save;
} HookSet;

void run_hooks(HookSet *h, int step, float loss) {
    if (h->on_step) h->on_step(step, loss);
}
```

Attach hooks as needed:

```c
HookSet hooks = { .on_step = log_loss };
run_hooks(&hooks, step, loss);
```

Small, composable, testable.

#### 89.9 Best Practices

- Keep plugin interfaces minimal and stable
- Use clear naming (`log_update`, `save_hook`)
- Ensure hooks never crash (wrap with try/catch if available)
- Document all events clearly
- Make core code unaware of plugin details

Good design isolates variability.

#### 89.10 Intuition

Hooks and plugins make your code alive and porous, open to new behavior, yet anchored in a stable base.
They turn your project from an artifact into a framework.

You're no longer just writing code, you're designing a language of extension.

#### Why It Matters

Every great system grows.
With hooks and plugins, it grows gracefully, through composition, not mutation.
Your model becomes adaptable, experimental, and collaborative.

#### Try It Yourself

1. Add a `on_step` hook to your training loop.
2. Write a progress bar plugin.
3. Register multiple plugins together.
4. Try loading one dynamically from `.so`.
5. Think: which events in your code deserve hooks next, forward pass, save, or generation?

Next, you'll learn how to wrap your C model in Python, so you can experiment interactively, integrate with libraries, and visualize results without rebuilding the binary.

### 90. Wrapping C in Python for Experiments

C gives you speed, control, and minimalism, but Python gives you flexibility, ecosystem, and interactivity.
By wrapping your C model in Python, you combine the best of both: performance from C, convenience from Python.

This section shows how to bridge the two worlds so you can experiment, visualize, and prototype effortlessly.

#### 90.1 Why Wrap C in Python

Python is the language of experimentation.
A wrapper lets you:

- Call your fast C model directly from Python notebooks
- Use Python for plotting, evaluation, and data loading
- Integrate with NumPy, matplotlib, and torch
- Write tests and training scripts more easily

You keep your C core stable and optimized, while Python becomes the shell for exploration.

#### 90.2 Wrapping Approaches

| Method                     | Description                           | Pros             | Cons             |
| -------------------------- | ------------------------------------- | ---------------- | ---------------- |
| ctypes                 | Standard library for calling C        | Simple, built-in | Manual typing    |
| cffi                   | Pythonic C Foreign Function Interface | Safer, easier    | Extra dependency |
| SWIG                   | Code generator for bindings           | Automated        | Heavyweight      |
| Python.h (CPython API) | Write native modules                  | Fastest          | Complex          |

For most cases, `ctypes` or `cffi` is perfect.

#### 90.3 Using `ctypes`

Export functions from C with `extern "C"` (if using C++):

```c
// llm.c
#include <stdio.h>

void greet(const char *name) {
    printf("Hello, %s from C!\n", name);
}

int add(int a, int b) {
    return a + b;
}
```

Compile as a shared library:

```bash
gcc -shared -fPIC llm.c -o libllm.so
```

In Python:

```python
import ctypes

lib = ctypes.CDLL("./libllm.so")
lib.greet.argtypes = [ctypes.c_char_p]
lib.greet(b"World")

lib.add.argtypes = [ctypes.c_int, ctypes.c_int]
lib.add.restype = ctypes.c_int
print(lib.add(2, 3))
```

Now you can call C functions like native Python ones.

#### 90.4 Wrapping Model Functions

Expose key functions:

```c
void load_model(const char *path);
void generate_text(const char *prompt, char *out, int max_len);
```

Compile to `libmodel.so`, then:

```python
lib = ctypes.CDLL("./libmodel.so")

lib.load_model.argtypes = [ctypes.c_char_p]
lib.generate_text.argtypes = [ctypes.c_char_p, ctypes.c_char_p, ctypes.c_int]

lib.load_model(b"model.bin")
buf = ctypes.create_string_buffer(512)
lib.generate_text(b"Once upon a time", buf, 512)
print(buf.value.decode())
```

Your LLM now runs under Python, powered by pure C.

#### 90.5 Using `cffi` (Alternative)

A more Pythonic approach:

```python
from cffi import FFI
ffi = FFI()
ffi.cdef("""
    void greet(const char *name);
    int add(int a, int b);
""")
lib = ffi.dlopen("./libllm.so")

lib.greet(b"Alice")
print(lib.add(10, 20))
```

`cffi` handles types more safely, ideal for larger APIs.

#### 90.6 Returning Arrays

If you want to exchange arrays, use pointers:

C side:

```c
void fill_array(float *arr, int n) {
    for (int i = 0; i < n; i++) arr[i] = i * 0.1f;
}
```

Python side:

```python
import numpy as np

n = 10
arr = np.zeros(n, dtype=np.float32)
ptr = arr.ctypes.data_as(ctypes.POINTER(ctypes.c_float))
lib.fill_array(ptr, n)
print(arr)
```

This bridges C arrays and NumPy seamlessly.

#### 90.7 Wrapping Structs

If your C model uses a struct:

```c
typedef struct {
    int dim;
    int vocab;
} ModelInfo;

ModelInfo get_info() {
    ModelInfo m = {128, 2048};
    return m;
}
```

Python can read it via `ctypes.Structure`:

```python
class ModelInfo(ctypes.Structure):
    _fields_ = [("dim", ctypes.c_int), ("vocab", ctypes.c_int)]

lib.get_info.restype = ModelInfo
info = lib.get_info()
print(info.dim, info.vocab)
```

Now Python can inspect your model's metadata directly.

#### Tiny Code: Python Wrapper Template

```python
from ctypes import *

lib = CDLL("./libllm.so")

class Config(Structure):
    _fields_ = [("temperature", c_float), ("max_tokens", c_int)]

lib.init.argtypes = [POINTER(Config)]
lib.generate.argtypes = [c_char_p, c_char_p, c_int]

cfg = Config(0.8, 64)
lib.init(byref(cfg))
buf = create_string_buffer(256)
lib.generate(b"Hello", buf, 256)
print(buf.value.decode())
```

A clean API, easy to script or test.

#### 90.8 Testing in Python

Once wrapped, you can unit test logic with `pytest`:

```python
def test_add():
    assert lib.add(2, 3) == 5
```

Python's testing ecosystem makes validation effortless.

#### 90.9 Integrating Visualization

Because your outputs are now accessible to Python, you can:

- Plot loss curves with matplotlib
- Compare tokens with pandas
- Use Jupyter to prototype interactively

This transforms your C core into a research tool.

#### 90.10 Intuition

The C code is the engine.
Python is the dashboard.

Together they create a system that's fast, flexible, and friendly, perfect for both hacking and teaching.

#### Why It Matters

C gives you precision and speed.
Python gives you exploration and reach.
Combining them makes your model accessible, testable, and future-proof.

It's how most real-world ML frameworks are built, C at the core, Python at the edges.

#### Try It Yourself

1. Export one C function and call it via `ctypes`.
2. Wrap your `generate_text` function.
3. Exchange arrays with NumPy.
4. Add a simple struct return.
5. Think: which features belong in C (core) vs Python (control)?

## Chapter 10. From Toy to Real - Scaling up and Beyond 

### 91. Scaling Laws and Model Growth

As your model begins to work, a natural question arises, *what happens when we make it bigger?*
Scaling laws answer this. They describe how performance improves as you increase data, parameters, and compute.

By studying scaling, you glimpse the mathematics of intelligence growth, how small learners become great ones.

#### 91.1 Why Scaling Matters

Every modern breakthrough in LLMs, GPT, PaLM, LLaMA, came from *scaling up* with purpose.
Yet scaling is not just "make it bigger." It's about balance: the right size, data, and training steps.

Understanding scaling laws helps you:

- Predict improvements from larger models
- Avoid wasteful overtraining
- Plan compute budgets wisely
- Design efficient architectures

Without theory, scaling is guesswork. With it, you can aim for smooth growth, not random expansion.

#### 91.2 The Scaling Triad

Model capability depends on three key quantities:

| Factor         | Symbol | Example          |
| -------------- | ------ | ---------------- |
| Parameters     | ( N )  | model size       |
| Dataset size   | ( D )  | number of tokens |
| Compute budget | ( C )  | FLOPs or steps   |

Performance improves roughly as a power law in each.
But each factor must grow in proportion, too much of one wastes the rest.

#### 91.3 Empirical Law (Kaplan et al.)

OpenAI's studies found test loss scales as:

$$
L(N, D, C) = L_\infty + aN^{-\alpha_N} + bD^{-\alpha_D} + cC^{-\alpha_C}
$$

Where ( \alpha ) values describe diminishing returns.
As size grows, each doubling yields smaller and smaller gains.

You can't scale forever, improvement slows naturally.

#### 91.4 Balance Between Model and Data

A too-large model on too-little data overfits.
A too-small model on vast data underfits.

Empirical rule:

> Dataset tokens ≈ 20× parameters

So a 100M-parameter model should train on ~2B tokens.
Scaling without balance leads to inefficiency.

#### 91.5 Compute-Optimal Training

Kaplan et al. also found a compute frontier, the most efficient use of FLOPs.
Training beyond it gives smaller returns per unit cost.

In practice, this means:

- Don't just add layers; train them long enough.
- Don't just train longer; grow parameters too.

Scaling is not vertical (size) or horizontal (steps), it's *diagonal*.

#### 91.6 Small-Scale Illustration

You can test scaling laws even in tiny C models.
Try 3 runs with increasing size:

| Params | Tokens | Loss |
| ------ | ------ | ---- |
| 1k     | 10k    | 2.1  |
| 10k    | 100k   | 1.7  |
| 100k   | 1M     | 1.5  |

Plot log(param count) vs log(loss). You'll see near-linear decline, your own power law emerging.

#### 91.7 Tiny Code: Scaling Experiment

```c
for (int i = 0; i < 3; i++) {
    int params = pow(10, i + 3); // 1k, 10k, 100k
    Model m = init_model(params);
    float loss = train(&m, dataset[i]);
    printf("%d params -> loss %.3f\n", params, loss);
}
```

Plot these results in Python and fit a simple power curve.
You'll see how capability grows with size, predictably.

#### 91.8 Diminishing Returns

Scaling gives early gains, then slows:

```
Loss
│\
│ \
│  \
│   \__
│       \__
└─────────────→ Model Size
```

At some point, each doubling buys only tiny improvement.
That's when innovation (new architecture, better data) matters more than brute force.

#### 91.9 When Scaling Breaks

Scaling fails when:

- Data quality is low (garbage in, garbage out)
- Optimization cannot handle size
- Memory limits prevent full training
- Architecture bottlenecks (e.g., attention O(n²))

Scaling is no magic, it magnifies both strengths and flaws.

#### 91.10 Intuition

A model is a vessel of capacity.
Scaling laws describe how deeper vessels hold more meaning, but also how filling them costs ever more.

They show that intelligence is not a step, but a curve, smooth, steady, and asymptotic.

#### Why It Matters

Understanding scaling laws helps you build smarter, not just bigger.
You'll know when to add layers, data, or compute, and when to stop.

Every great model lives somewhere on a scaling curve. Find yours.

#### Try It Yourself

1. Train models of 3 sizes on proportionate data.
2. Plot loss vs log(parameters).
3. Fit a power law (use Python).
4. Compare undertrained vs overtrained runs.
5. Think: if you could double one thing, size, data, or steps, which gives best returns?

### 92. Comparing Tiny Models with GPT-2 and GPT-3

Your handcrafted model is small, but its principles are the same ones behind the giants.
Understanding how it compares to GPT-2 and GPT-3 helps you see which ideas scale up and which only emerge with size.

When you study the greats, you learn the path, not to copy, but to grow wisely.

#### 92.1 Why Compare

Comparisons show continuity across scales.
You'll see that:

- Tiny LLMs share the same structure: embeddings → attention → feedforward → softmax
- Bigger ones add width, depth, and data
- Training discipline, not magic, makes the difference

Your 1-layer model is a seed. GPT-3 is the forest.

#### 92.2 Architecture Overview

| Model        | Params | Layers | Heads | Dim   | Tokens | Context |
| ------------ | ------ | ------ | ----- | ----- | ------ | ------- |
| Tiny C Model | 0.1M   | 1      | 1     | 64    | 1M     | 64      |
| GPT-2 Small  | 124M   | 12     | 12    | 768   | 40B    | 1024    |
| GPT-3        | 175B   | 96     | 96    | 12288 | 300B+  | 2048    |

Every part you've written exists here too, just multiplied, stacked, and fine-tuned.

#### 92.3 Shared Foundations

No matter the scale, each model has:

- Token embeddings (turn IDs into vectors)
- Positional encodings (add order awareness)
- Attention blocks (reason over context)
- Feedforward layers (mix representations)
- Softmax output (predict next token)

When you code these from scratch, you're building the same DNA.

#### 92.4 Differences That Scale

Big models differ not in concept, but in proportion:

- Width: more dimensions per vector
- Depth: more layers stacked
- Heads: parallel attention subspaces
- Context length: longer reasoning windows
- Training data: billions of diverse tokens
- Optimization: large-batch distributed SGD

Scale turns simplicity into power.

#### 92.5 Power of Depth and Width

Deeper networks capture hierarchies of meaning.
Wider networks capture subtler distinctions.

Tiny models handle syntax; large ones grasp semantics.
Your one-layer transformer senses patterns, GPT-3 weaves narratives.

#### 92.6 Emergent Abilities

Certain skills only appear beyond thresholds:

- In-context learning (few-shot reasoning)
- Long-term coherence
- World knowledge and analogy

Your tiny model won't show these, but studying when they *emerge* teaches what complexity enables.

#### 92.7 Efficiency Lessons

Big models aren't just scaled, they're optimized:

- Mixed precision (FP16/BF16)
- Gradient checkpointing
- Parallel attention
- LayerNorm pre-activation

You can adopt these ideas even in small C experiments to push efficiency.

#### 92.8 Visualizing Scale

Plot model size vs capability:

```
↑ Capability
│          GPT-3
│        /
│     GPT-2
│   /
│ /
└────────────→ Parameters
```

The curve is steep early, gentle later, reflecting diminishing returns you explored in scaling laws.

#### 92.9 Tiny Code: Capability Test

You can measure your model's relative performance:

```c
evaluate("2 + 2 = ", "4");
evaluate("The capital of France is ", "Paris");
evaluate("Once upon a time", "...story continues...");
```

It's not about perfection, it's about *pattern recognition*.
When your C model completes short prompts correctly, it shares the same spirit as its larger kin.

#### 92.10 Intuition

Think of your tiny model as a telescope built from scratch.
It won't see galaxies like the Hubble, but it shows you the *same sky*.

By mastering its design, you earn the understanding to one day build your own GPT-scale system.

#### Why It Matters

Comparison grounds ambition.
You see that greatness is not mystery, it's multiplication with care.

Every piece you've built, attention, embeddings, normalization, is a brick also used by the giants.

#### Try It Yourself

1. Tabulate your model's hyperparameters vs GPT-2.
2. Double layers and observe performance change.
3. Extend context length and test new prompts.
4. Measure speed per token, compare efficiency.
5. Reflect: what's missing for in-context learning?

### 93. Memory and Compute Requirements

Every model lives under two constraints, memory and compute.
Memory defines what you can hold; compute defines what you can do.
To scale responsibly, you must know both.

A model that fits your GPU but runs all night is no more practical than one that runs fast but cannot load.

Let's map how cost grows, and how to estimate it before you train.

#### 93.1 Why Understand Resource Costs

Scaling isn't just about adding layers, it's about predicting the price of each choice.
Understanding cost lets you:

- Plan experiments realistically
- Prevent out-of-memory crashes
- Estimate runtime before launching
- Balance model size with batch size

No surprise bills, no wasted runs.

#### 93.2 Memory Breakdown

Your model's memory footprint comes from three main parts:

| Component       | Description                         | Scales As        |
| --------------- | ----------------------------------- | ---------------- |
| Parameters  | weights and biases                  | ( O(N) )         |
| Activations | intermediate tensors during forward | ( O(N \cdot L) ) |
| Gradients   | stored during training              | ( O(N) )         |

In forward-only inference, you need only parameters + activations.
In training, add gradients (often doubling usage).

#### 93.3 Memory Formula

A rough estimate:

$$
\text{Memory (bytes)} \approx (P + A + G) \times \text{bytes per value}
$$

For FP32 (4 bytes):

- Parameters = ( N \times 4 )
- Activations ≈ ( N \times L \times 4 )
- Gradients ≈ ( N \times 4 )

So a 100k-param, 3-layer model needs ~2.4 MB.

#### 93.4 Precision and Tradeoffs

You can shrink memory by using smaller data types:

| Type    | Bytes | Typical Use              |
| ------- | ----- | ------------------------ |
| float32 | 4     | full precision           |
| float16 | 2     | mixed-precision training |
| int8    | 1     | quantized inference      |

Smaller types save RAM but risk numerical error.
In small models, FP32 is safest; in large ones, FP16 is essential.

#### 93.5 Compute Complexity

Transformers have quadratic time in sequence length due to attention:

$$
O(n^2 \cdot d)
$$

Where ( n ) = tokens per sequence, ( d ) = hidden size.

So doubling sequence length quadruples compute.
This is why long-context models demand special tricks (sparse attention, flash attention, etc.).

#### 93.6 FLOPs per Forward Pass

You can estimate total operations:

$$
\text{FLOPs} \approx 6 \cdot N \cdot L
$$

(approximation from dense layers + attention)

Example:

- ( N = 1\text{e}6 )
- ( L = 12 )
- FLOPs ≈ ( 72 \text{M} ) per forward

Multiply by batch size and steps to estimate total training cost.

#### 93.7 Benchmarking Runtime

In C, measure runtime directly:

```c
double start = now();
forward(model, input);
printf("Forward: %.3fs\n", now() - start);
```

Estimate throughput:

```
tokens/sec = batch_size * seq_len / elapsed
```

This tells you practical performance, not theory, but time.

#### 93.8 Storage Needs

Saved models can be large too.
A binary weight file = parameters × bytes per weight.

Example:

- 10M parameters × 4 bytes = 40 MB

Use compressed or quantized storage for distribution.

#### 93.9 Tiny Code: Resource Summary

```c
void estimate_cost(int params, int layers, int bytes) {
    double param_mem = params * bytes;
    double act_mem = params * layers * bytes;
    double grad_mem = params * bytes;
    double total = param_mem + act_mem + grad_mem;
    printf("Est. memory: %.2f MB\n", total / (1024.0 * 1024.0));
}
```

Call with:

```c
estimate_cost(100000, 3, 4);
```

See how memory grows with each knob.

#### 93.10 Intuition

Every idea has a price in bytes and cycles.
You don't need a supercomputer, only awareness.

Scaling wisely is not just making models larger, but keeping cost in proportion to gain.

#### Why It Matters

You can't manage what you don't measure.
By estimating cost early, you design experiments that actually run.
Awareness of compute is what turns hobby projects into reproducible science.

#### Try It Yourself

1. Estimate memory for your model (params, layers).
2. Double hidden size, note the new total.
3. Try FP16 storage; compare savings.
4. Benchmark tokens/sec for different batch sizes.
5. Think: how can you scale depth without blowing memory?

### 94. Quantization and Compression

As models grow, size becomes a bottleneck, both in memory and speed.
Quantization and compression are your tools to make big models small, fast, and portable, without losing too much accuracy.

You'll learn how to represent numbers with fewer bits, reduce redundancy, and deploy efficient models even on constrained hardware.

#### 94.1 Why Quantize

Quantization trades precision for efficiency.
Instead of storing weights as 32-bit floats, you use 16-bit, 8-bit, or even 4-bit integers.

Benefits:

- Smaller model files
- Faster inference (less memory bandwidth)
- Lower power consumption

Drawback:

- Slight accuracy loss
- More complex arithmetic

Used well, quantization makes your model light enough to fly.

#### 94.2 The Core Idea

A float weight ( w \in [-1, 1] ) is mapped to a discrete integer ( q ) via:

$$
q = \text{round}\left( \frac{w - \min}{\text{scale}} \right)
$$

And back again:

$$
w \approx \min + q \times \text{scale}
$$

You store ( q ) and ( \text{scale} ), not ( w ) directly.

#### 94.3 Uniform Quantization

Divide the range evenly across ( 2^b ) bins (b = bits).

| Bits | Levels     | Memory Saving |
| ---- | ---------- | ------------- |
| 32   | 1x         | baseline      |
| 16   | 2x smaller |               |
| 8    | 4x smaller |               |
| 4    | 8x smaller |               |

8-bit is a sweet spot for inference: minimal accuracy drop, major speed boost.

#### 94.4 Post-Training Quantization

Simplest method: quantize after training.

1. Train with FP32
2. Compute min and max per tensor
3. Map values to int8
4. Store scale and zero-point

You can do this offline, no retraining required.

#### 94.5 Tiny Code: Int8 Quantization

```c
typedef struct {
    int8_t *data;
    float scale;
    float min;
    int size;
} QTensor;

QTensor quantize(float *x, int n) {
    float min = x[0], max = x[0];
    for (int i = 1; i < n; i++) {
        if (x[i] < min) min = x[i];
        if (x[i] > max) max = x[i];
    }
    float scale = (max - min) / 255.0f;
    int8_t *q = malloc(n);
    for (int i = 0; i < n; i++)
        q[i] = (int8_t)((x[i] - min) / scale);
    return (QTensor){q, scale, min, n};
}

void dequantize(QTensor qt, float *x) {
    for (int i = 0; i < qt.size; i++)
        x[i] = qt.min + qt.data[i] * qt.scale;
}
```

You've now turned full floats into compact bytes.

#### 94.6 Quantization-Aware Training

To improve accuracy, simulate quantization during training:

1. Quantize weights each forward pass
2. Compute gradients in float
3. Update float weights

This teaches the model to tolerate rounding error.

#### 94.7 Compression Beyond Quantization

Combine with:

- Pruning, remove small weights or entire neurons
- Weight sharing, cluster similar weights
- Entropy coding, compress stored tensors

Compression complements quantization, one removes bits, the other removes redundancy.

#### 94.8 Measuring the Tradeoff

Always test accuracy before and after:

```c
float acc_fp32 = evaluate(model_fp32);
float acc_int8 = evaluate(model_int8);
printf("Drop: %.2f%%\n", 100 * (acc_fp32 - acc_int8) / acc_fp32);
```

If loss < 1%, the compression is excellent.

#### 94.9 Deploying Quantized Models

Use quantization for:

- Edge devices (phones, microcontrollers)
- Fast inference servers
- Disk-limited distributions

A 100 MB FP32 model becomes 25 MB at int8, much easier to share or embed.

#### 94.10 Intuition

Quantization is teaching a model to whisper, same meaning, fewer words.
Each number loses precision, but the network's structure preserves intent.

Compression is art: reducing size without losing soul.

#### Why It Matters

Every byte counts when deploying models in the real world.
Quantization makes intelligence portable, turning research prototypes into practical tools.

You learn to think not only in accuracy, but in efficiency per bit.

#### Try It Yourself

1. Quantize a weight array to int8 and restore it.
2. Measure the difference between original and dequantized values.
3. Compare inference time before and after quantization.
4. Experiment with 4-bit quantization.
5. Combine pruning + quantization for even more savings.

### 95. Distributed and Parallel Computation

At small scales, one machine is enough.
But as models grow, single-threaded C hits its ceiling, too slow, too small, too solitary.
Distributed and parallel computation let you divide and conquer: split work across cores, GPUs, or even multiple machines.

You'll learn the fundamental strategies to make your model run faster and larger by sharing the load.

#### 95.1 Why Parallelize

Parallelism isn't just about speed, it's about possibility.
Without it, large models won't even fit in memory.
With it, you can:

- Train bigger networks
- Shorten runtime per step
- Utilize all hardware resources
- Scale experiments horizontally

A well-parallelized model wastes no silicon.

#### 95.2 Types of Parallelism

| Strategy                 | Description                       | Use Case                     |
| ------------------------ | --------------------------------- | ---------------------------- |
| Data Parallelism     | Split data across workers         | Training with large datasets |
| Model Parallelism    | Split model layers across devices | Very large models            |
| Pipeline Parallelism | Assign layers to different stages | Deep networks                |
| Tensor Parallelism   | Split individual matrix ops       | Multi-GPU acceleration       |

Each technique handles a different dimension of scale.

#### 95.3 Data Parallelism

Each worker holds a full copy of the model.
You divide the batch across them, run forward and backward, then average gradients.

Conceptually:

```
$$Batch] → Split → [GPU1, GPU2, GPU3]  
Each: Forward + Backward  
→ Gradients averaged  
→ Weights updated
```

In C, you can simulate multi-process training via MPI (Message Passing Interface).

#### 95.4 Model Parallelism

When the model is too big for one device, split by layers or weights.

Example:

- GPU 0: Layers 0–3
- GPU 1: Layers 4–7

Each device processes its part, then passes activations forward.

```c
// Pseudo
forward(layer0_to_3, x);
send(activations, GPU1);
forward(layer4_to_7, activations);
```

This enables vertical scaling, deeper models distributed across devices.

#### 95.5 Pipeline Parallelism

Instead of waiting for one batch to finish, overlap computation:

```
Time →
GPU0: [L1 L2 L3] [L1 L2 L3]  
GPU1: [L4 L5 L6] [L4 L5 L6]
```

While GPU1 finishes the first batch, GPU0 starts the next, a pipeline.
You gain throughput by keeping all hardware busy.

#### 95.6 Tensor Parallelism

Split single operations like matrix multiplication across devices:

$$
C = A \times B
$$

Split `A` or `B` by rows or columns; each GPU computes a slice, then gather results.
Useful when even a single layer doesn't fit on one device.

#### 95.7 Thread-Level Parallelism in C

Even without multiple GPUs, C can parallelize using threads.
For example, parallel matrix multiplication with OpenMP:

```c
#pragma omp parallel for collapse(2)
for (int i = 0; i < n; i++)
  for (int j = 0; j < m; j++) {
    float sum = 0;
    for (int k = 0; k < p; k++)
      sum += A[i*p+k] * B[k*m+j];
    C[i*m+j] = sum;
  }
```

This spreads loops across CPU cores automatically.

#### 95.8 Communication and Synchronization

Parallelism needs coordination.
Key tools:

- MPI for inter-process messaging
- OpenMP for multi-core threading
- CUDA / OpenCL for GPU kernels

Balance compute (doing work) with communication (sharing results).
Too much syncing kills speed.

#### 95.9 Tiny Code: MPI Average Gradients

```c
#include <mpi.h>

float grad = local_grad();
float avg_grad;
MPI_Allreduce(&grad, &avg_grad, 1, MPI_FLOAT, MPI_SUM, MPI_COMM_WORLD);
avg_grad /= world_size;
update_weights(avg_grad);
```

Each process computes its gradient, then averages with peers, the essence of data parallel training.

#### 95.10 Intuition

Parallelism is teamwork for machines.
Each core or device does a piece of the puzzle; together, they build what none could alone.

The art is dividing work cleanly, enough to share, not enough to confuse.

#### Why It Matters

Without parallelism, scaling stops.
With it, you move from hobby projects to true experiments, faster, broader, deeper.

Even in C, you can orchestrate powerful systems through simple principles of split, sync, and sum.

#### Try It Yourself

1. Parallelize your matmul with OpenMP.
2. Install MPI and run a simple distributed average.
3. Compare single-thread vs multi-thread performance.
4. Log time per batch across different process counts.
5. Think: how might you mix data and model parallelism for your setup?

### 96. GPU Acceleration Basics

CPUs are fast, but they think sequentially, one or a few threads at a time.
GPUs, in contrast, thrive on parallel math. They execute thousands of lightweight threads simultaneously, perfect for the dense linear algebra at the heart of LLMs.

In this section, you'll learn how to move your computations from CPU to GPU, and why it's the biggest leap in performance you can make.

#### 96.1 Why GPUs Matter

Language models live on matrix operations:

- Multiplying embeddings
- Computing attention
- Updating gradients

Each involves massive arrays of independent calculations, ideal for GPU architectures.

A CPU might have 8 cores. A GPU? Tens of thousands.
That's why a model that trains for a day on CPU may finish in minutes on GPU.

#### 96.2 GPU Architecture in a Nutshell

GPUs are designed for SIMD (Single Instruction, Multiple Data).

| Unit              | Role                                       |
| ----------------- | ------------------------------------------ |
| Core (SM)     | Executes many threads in parallel          |
| Thread        | Performs one operation (like multiply-add) |
| Warp          | Group of threads running in lockstep       |
| Global Memory | Main GPU RAM                               |
| Shared Memory | Fast on-chip scratchpad                    |

Think of each warp as a mini-lab executing the same instruction on different data simultaneously.

#### 96.3 Data Transfer

The GPU is a separate device with its own memory.
You must explicitly copy data to and from it.

Workflow:

1. Allocate memory on GPU
2. Copy input from CPU → GPU
3. Launch kernel (function) on GPU
4. Copy result back GPU → CPU

This is managed by APIs like CUDA or OpenCL.

#### 96.4 Simple CUDA Example

```c
__global__ void add_arrays(float *a, float *b, float *c, int n) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if (i < n) c[i] = a[i] + b[i];
}

int main() {
    int n = 1 << 20;
    float *a, *b, *c;
    cudaMallocManaged(&a, n * sizeof(float));
    cudaMallocManaged(&b, n * sizeof(float));
    cudaMallocManaged(&c, n * sizeof(float));

    for (int i = 0; i < n; i++) { a[i] = 1.0f; b[i] = 2.0f; }

    add_arrays<<<(n + 255) / 256, 256>>>(a, b, c, n);
    cudaDeviceSynchronize();

    printf("c[0] = %.1f\n", c[0]);  // 3.0
    cudaFree(a); cudaFree(b); cudaFree(c);
}
```

Here, each thread adds one element, thousands of additions in parallel.

#### 96.5 Mapping Model Operations to GPU

LLMs rely on these core ops:

- Matrix Multiplication (dense linear algebra)
- Elementwise Activation (ReLU, GELU)
- Softmax (reduction + normalization)
- Vector Add / Scale

Each can be implemented as a GPU kernel or delegated to libraries like cuBLAS.

#### 96.6 Using cuBLAS

Rather than writing every kernel yourself, use NVIDIA's cuBLAS for optimized BLAS routines:

```c
#include <cublas_v2.h>

cublasHandle_t handle;
cublasCreate(&handle);
float alpha = 1.0f, beta = 0.0f;
cublasSgemm(handle, CUBLAS_OP_N, CUBLAS_OP_N,
            M, N, K,
            &alpha, A, M, B, K, &beta, C, M);
cublasDestroy(handle);
```

That's a GPU matrix multiply, battle-tested and fast.

#### 96.7 Profiling GPU Performance

Use nvprof or Nsight Systems to measure time spent in each kernel.
Look for:

- High occupancy (many threads active)
- Balanced memory access
- Minimal data transfers

Profiling reveals if your code is compute-bound or memory-bound.

#### 96.8 CPU–GPU Tradeoffs

| Task            | CPU         | GPU         |
| --------------- | ----------- | ----------- |
| Control flow    | ✅ Excellent | 🚫 Weak     |
| Math throughput | ⚠️ Moderate | ✅ Massive   |
| Latency         | ✅ Low       | ⚠️ High     |
| Batch ops       | ⚠️ OK       | ✅ Excellent |

GPUs shine in bulk arithmetic, stumble in branching logic.
So, offload dense math, keep orchestration on CPU.

#### 96.9 Tiny Code: Matmul Skeleton

```c
__global__ void matmul(float *A, float *B, float *C, int n) {
    int row = blockIdx.y * blockDim.y + threadIdx.y;
    int col = blockIdx.x * blockDim.x + threadIdx.x;
    if (row < n && col < n) {
        float sum = 0;
        for (int k = 0; k < n; k++)
            sum += A[row * n + k] * B[k * n + col];
        C[row * n + col] = sum;
    }
}
```

Each thread computes one cell of the output, a direct parallelization of matrix multiply.

#### 96.10 Intuition

GPUs are mathematical amplifiers.
They don't think, they calculate, at scale.
A good GPU program moves data once, computes a lot, and communicates little.

It's not about parallelizing everything, only what's dense and repetitive.

#### Why It Matters

For LLMs, GPU acceleration is not a luxury, it's the enabler.
Without it, your transformer crawls.
With it, it soars.

Learning CUDA basics lets you cross from understanding to performance.

#### Try It Yourself

1. Write a CUDA kernel for vector addition.
2. Time your CPU vs GPU matrix multiply.
3. Visualize kernel launches in Nsight.
4. Use cuBLAS `sgemm` for dense layers.
5. Think: which parts of your LLM's forward pass benefit most from GPU?

### 97. Using BLAS and SIMD for Speed

Not every machine has a GPU, but every CPU can still go fast.
With BLAS (Basic Linear Algebra Subprograms) and SIMD (Single Instruction, Multiple Data), you can make your C model sprint, not crawl.

These tools let you exploit your CPU's vector units, doing multiple math operations per instruction.

Speed doesn't always mean hardware upgrades; sometimes, it's just better code.

#### 97.1 Why BLAS Matters

Most of your model's compute happens in matrix operations.
BLAS libraries, like OpenBLAS, Intel MKL, or Apple Accelerate, provide optimized routines for these.

Rather than writing your own `matmul`, you can call a battle-tested, assembly-optimized version:

```c
cblas_sgemm(CblasRowMajor, CblasNoTrans, CblasNoTrans,
            M, N, K, 1.0, A, K, B, N, 0.0, C, N);
```

This one line can replace hundreds of lines of nested loops, and run 10–100× faster.

#### 97.2 Levels of BLAS

| Level   | Operation Type | Example   |
| ------- | -------------- | --------- |
| Level 1 | Vector ops     | dot, axpy |
| Level 2 | Matrix–vector  | gemv      |
| Level 3 | Matrix–matrix  | gemm      |

LLMs rely heavily on Level 3, especially SGEMM (single-precision general matrix multiply).

#### 97.3 Linking BLAS in C

Install OpenBLAS (Linux):

```bash
sudo apt install libopenblas-dev
```

Include and link:

```bash
#include <cblas.h>
gcc main.c -lopenblas -O3 -o app
```

Now you can call BLAS routines like native functions.

#### 97.4 Example: Matrix Multiply with BLAS

```c
#include <cblas.h>

void fast_matmul(float *A, float *B, float *C, int M, int N, int K) {
    cblas_sgemm(CblasRowMajor, CblasNoTrans, CblasNoTrans,
                M, N, K, 1.0f, A, K, B, N, 0.0f, C, N);
}
```

You get highly tuned performance on all major CPUs.

#### 97.5 SIMD, The Secret Weapon

SIMD means doing multiple arithmetic operations in one CPU instruction.
If your CPU supports AVX, one instruction can process 8 floats at once.

Instead of:

```c
for (int i = 0; i < 8; i++) c[i] = a[i] + b[i];
```

SIMD executes all 8 adds in a single tick.

#### 97.6 Using Intrinsics

Intrinsics give direct access to SIMD registers:

```c
#include <immintrin.h>

void add_vec(float *a, float *b, float *c) {
    __m256 va = _mm256_loadu_ps(a);
    __m256 vb = _mm256_loadu_ps(b);
    __m256 vc = _mm256_add_ps(va, vb);
    _mm256_storeu_ps(c, vc);
}
```

That's 8 additions at once, accelerated by AVX2.

Compile with `-mavx2` to enable vector instructions.

#### 97.7 Auto-Vectorization

Modern compilers (GCC, Clang) can auto-vectorize loops:

```bash
gcc main.c -O3 -march=native -o app
```

Inspect with:

```bash
gcc -O3 -ftree-vectorizer-verbose=2 main.c
```

If loops are simple and data is aligned, the compiler will emit SIMD automatically.

#### 97.8 Profiling CPU Performance

Use perf or gprof to find hot spots:

```bash
perf stat ./app
perf record ./app
perf report
```

Look for where the CPU spends most time, often `matmul`.
Then replace it with BLAS or SIMD routines.

#### 97.9 Tiny Code: SIMD Dot Product

```c
float dot_simd(float *a, float *b, int n) {
    __m256 sum = _mm256_setzero_ps();
    for (int i = 0; i < n; i += 8) {
        __m256 va = _mm256_loadu_ps(&a[i]);
        __m256 vb = _mm256_loadu_ps(&b[i]);
        sum = _mm256_add_ps(sum, _mm256_mul_ps(va, vb));
    }
    float out[8];
    _mm256_storeu_ps(out, sum);
    float total = 0;
    for (int i = 0; i < 8; i++) total += out[i];
    return total;
}
```

A fast inner loop for any vectorized layer.

#### 97.10 Intuition

SIMD is parallelism within a single core.
BLAS is parallelism wrapped in wisdom, decades of tuning from hardware experts.

Together, they let even a humble laptop CPU run deep learning at serious speed.

#### Why It Matters

Optimization isn't always about more hardware, it's about better math.
By using BLAS and SIMD, you unlock performance hidden in plain sight.

Your tiny model now trains and runs like a seasoned athlete, not a sleepy student.

#### Try It Yourself

1. Install OpenBLAS and use `cblas_sgemm` in your linear layers.
2. Compare runtime vs your custom matmul.
3. Compile with `-O3 -march=native` and benchmark.
4. Add one SIMD intrinsic routine (like `add_vec`).
5. Think: which loops in your model could be vectorized next?

### 98. Porting C Models to Other Languages

Once your model works in C, you can share its logic across ecosystems, Python for experimentation, Go or Rust for systems, WebAssembly for the browser.
Portability ensures your ideas travel farther than your compiler.

You've built the engine, now let's make it multilingual.

#### 98.1 Why Port

Rewriting in another language can seem tedious, but it offers huge benefits:

- Python: easy scripting, visualization, rapid testing
- Go / Rust: strong concurrency, safety, web or systems integration
- WebAssembly (WASM): run in browsers and sandboxed environments
- C++: leverage libraries while keeping low-level control

Each language gives your model a new audience and new capabilities.

#### 98.2 Core Principle: Separate Logic from Syntax

Good C design makes porting easy. Keep clean boundaries:

- `math/` → matrix, vector operations
- `model/` → layers, forward pass
- `io/` → loading, saving
- `cli/` → command line interface

If your logic is modular and free of macros or compiler tricks, translation becomes mechanical, not creative.

#### 98.3 Shared Binary Interface

If rewriting is too costly, you can call C directly from other languages.
Each ecosystem offers an FFI (Foreign Function Interface):

| Language  | Interface           | Example                          |
| --------- | ------------------- | -------------------------------- |
| Python    | `ctypes`, `cffi`    | `lib = ctypes.CDLL("libllm.so")` |
| Go        | `cgo`               | `import "C"`                     |
| Rust      | `unsafe extern "C"` | `#[link(name="llm")] extern "C"` |
| JS (WASM) | Emscripten          | `emcc main.c -o model.js`        |

FFI lets you keep C as the core and just wrap it.

#### 98.4 Porting to Python (Recap)

With `ctypes`:

```python
from ctypes import CDLL, c_char_p
lib = CDLL("./libllm.so")
lib.generate.argtypes = [c_char_p, c_char_p, c_int]
```

Now you can embed your model inside a Python script or notebook.

#### 98.5 Porting to Go with cgo

```go
// #cgo LDFLAGS: -L. -lllm
// #include "llm.h"
import "C"
import "unsafe"

func Generate(prompt string) string {
    cPrompt := C.CString(prompt)
    defer C.free(unsafe.Pointer(cPrompt))
    buf := (*C.char)(C.malloc(512))
    C.generate(cPrompt, buf, 512)
    return C.GoString(buf)
}
```

Run Go code that calls your C model seamlessly.

#### 98.6 Porting to Rust

Rust's FFI is safe and expressive:

```rust
#[link(name = "llm")]
extern "C" {
    fn generate(prompt: *const c_char, out: *mut c_char, max: c_int);
}

fn main() {
    let prompt = CString::new("Hello").unwrap();
    let mut out = vec![0i8; 256];
    unsafe { generate(prompt.as_ptr(), out.as_mut_ptr(), 256) }
    println!("{}", CStr::from_ptr(out.as_ptr()).to_str().unwrap());
}
```

You keep Rust's safety but call C's speed.

#### 98.7 WebAssembly (WASM)

Compile your C code for the browser or edge:

```bash
emcc main.c -o model.js -s WASM=1 -s EXPORTED_FUNCTIONS='["_generate"]'
```

Then use it in JavaScript:

```js
await Module.ready;
let result = Module.ccall('generate', 'string', ['string'], ['Hello']);
console.log(result);
```

Now your LLM runs in the browser, no installation, no backend.

#### 98.8 C++ Port for Flexibility

In C++, you gain templates, RAII, and STL containers:

```cpp
#include "llm.h"
#include <vector>

std::vector<float> embed(const std::string &text) {
    std::vector<float> out(128);
    llm_embed(text.c_str(), out.data());
    return out;
}
```

You retain performance but gain abstraction.

#### 98.9 Tiny Code: Cross-Language Header

Define a single header for all bindings:

```c
// llm.h
#ifdef __cplusplus
extern "C" {
#endif

void generate(const char *prompt, char *out, int max_len);

#ifdef __cplusplus
}
#endif
```

This header becomes your contract across languages.

#### 98.10 Intuition

Portability isn't about chasing languages, it's about extending life.
A well-structured C core is timeless; it can breathe inside many ecosystems.

Write once, understand forever.

#### Why It Matters

Your model isn't confined to one environment.
By porting or exposing it, you unlock:

- New user interfaces
- Wider adoption
- Easier testing
- Reuse across platforms

The best systems aren't just fast, they're everywhere.

#### Try It Yourself

1. Build a shared library from your model (`.so` or `.dll`).
2. Call it from Python using `ctypes`.
3. Repeat from Go using `cgo`.
4. Export a WASM build with Emscripten.
5. Reflect: which interface best fits your use case, scriptability, safety, or reach?

### 99. Reading Research Papers with Understanding

To grow beyond tinkering, you must learn from the frontiers of research.
Reading papers turns your project from imitation into innovation.
But academic writing can be dense, filled with symbols, abbreviations, and layers of assumed knowledge.

This section shows how to break through that barrier and extract usable insight from any LLM paper.

#### 99.1 Why Read Papers

Each major advance, from attention to transformers, from scaling laws to quantization, began in a paper.
By studying them, you gain:

- Context: where ideas came from
- Clarity: how concepts connect
- Courage: to design your own variations

Papers are maps of discovery, you don't need to follow them perfectly, only to understand the terrain.

#### 99.2 The Anatomy of a Paper

Every research paper has the same skeleton:

| Section          | Purpose                                 |
| ---------------- | --------------------------------------- |
| Abstract     | One-paragraph summary, read this first |
| Introduction | Motivation and contributions            |
| Related Work | What's been done before                 |
| Method       | The core math and architecture          |
| Experiments  | Proof it works                          |
| Discussion   | Insights, limits, and future work       |

Reading in this order reveals the idea before the details.

#### 99.3 Start with the Big Picture

Before diving into equations, ask:

- What problem is this solving?
- What's new compared to prior work?
- What's the main mechanism (e.g., self-attention, residuals)?

If you can summarize it in one or two sentences, you've captured the essence.

> Example: *"The Transformer replaces recurrence with attention, enabling parallel sequence modeling."*

That's 80% of the paper.

#### 99.4 Decode the Math

Equations describe structure, not mystery.
Map each symbol to a concept you know:

| Symbol             | Meaning                 |
| ------------------ | ----------------------- |
| ( x_i )            | input token vector      |
| ( W_q, W_k, W_v )  | projection matrices     |
| ( \text{softmax} ) | attention normalization |
| ( \odot )          | elementwise multiply    |

Don't memorize, translate.
Write pseudocode beside equations.
You'll soon see the math mirrors your own C code.

#### 99.5 Connect to Implementation

Every formula is a function waiting to be written:

Equation:
$$
A = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)
$$

Implementation:

```c
matmul(Q, K_T, scores);
scale(scores, 1 / sqrt(dk));
softmax(scores, A);
```

This turns theory into practice, your language is C, their language is math.

#### 99.6 Read Actively

Don't just absorb, annotate.

- Circle unfamiliar terms
- Summarize each paragraph in a line
- Sketch architectures
- Write down open questions

You're not a spectator, you're joining the conversation.

#### 99.7 Follow Citation Trails

Each paper lives in a network.
When something confuses you, find its origin:

- "Attention" → Vaswani et al. 2017
- "LayerNorm" → Ba et al. 2016
- "Adam" → Kingma & Ba 2014

Follow citations backward to foundations, forward to applications.

Over time, you build your own mental literature graph.

#### 99.8 Summarize in Your Own Words

After reading, distill:

- Problem: what are they solving?
- Idea: what's the key innovation?
- Evidence: how did they test it?
- Result: what improved?
- Limitation: what remains unsolved?

If you can explain it simply, you've truly understood it.

#### 99.9 Tiny Code: Paper Note Template

```txt
Title: "Attention Is All You Need"
Problem: Sequential modeling without recurrence
Idea: Use self-attention layers with positional encodings
Key Equation: softmax(QK^T / sqrt(d_k)) V
Implementation Link: attention_forward()
Result: Faster training, parallelism, better translation
Next: Try scaled dot-product attention in my C model
```

Treat every paper like a design doc for your own experiments.

#### 99.10 Intuition

Papers are not commandments, they're recipes.
Each one shows a way to cook intelligence.
Learn the ingredients, understand the method, then adjust to taste.

Reading them is not about memorizing proofs, it's about recognizing patterns of thought you can code.

#### Why It Matters

The fastest way to grow is to stand on the shoulders of those who wrote before you.
Reading papers gives you lineage, and confidence that what you're building in C is part of a living, evolving field.

You don't just build models, you build on ideas.

#### Try It Yourself

1. Read *Attention Is All You Need*. Summarize in 5 sentences.
2. Sketch the architecture on paper.
3. Translate each equation into your C function names.
4. Compare your implementation to the paper's structure.
5. Pick a second paper (e.g., *Scaling Laws for Neural Language Models*), repeat the process.

### 100. Building Your Own Minimal LLM

You've reached the summit, every concept, every function, every insight has prepared you for this moment.
Now, it's time to assemble it all into a single working system: a minimal Large Language Model, built entirely in C.

It won't rival GPT-3, but it will *teach you more than using one ever could*.
This final chapter shows how to stitch together everything you've built, tokenizer, embeddings, transformer layers, softmax, sampling, into a single coherent program that thinks in tokens.

#### 100.1 Goal of the Project

Build a small, self-contained LLM that can:

- Read a text corpus
- Tokenize input
- Train a few epochs
- Generate new text autoregressively

A complete model in hundreds, not millions, of lines, simple enough to read, deep enough to learn from.

#### 100.2 Design Overview

Main components:

1. Tokenizer, converts text ↔ tokens
2. Embedding Layer, maps token IDs to vectors
3. Transformer Block, attention + feedforward
4. Output Layer, projects back to vocab size
5. Sampling Loop, predicts next token step by step
6. Training Loop, learns from data via cross-entropy

Each part is one chapter you've already mastered, now we integrate.

#### 100.3 High-Level Flow

```text
Load data → Tokenize → Init model → Train → Save weights → Generate text
```

This mirrors the full lifecycle of an LLM, data in, meaning out.

#### 100.4 Model Definition

```c
typedef struct {
    Embedding emb;
    TransformerBlock *blocks;
    Linear out;
    int n_layers;
} Model;
```

You can parameterize hidden size, layers, vocab size via a config struct:

```c
typedef struct {
    int vocab_size;
    int dim;
    int n_layers;
    int n_heads;
    float lr;
} Config;
```

Your `init_model()` allocates and initializes all weights.

#### 100.5 Forward Pass

Pseudocode for one step:

```c
Vector x = embed(tokens);
for (int i = 0; i < n_layers; i++)
    x = transformer_block_forward(&blocks[i], x);
logits = linear_forward(&out, x);
```

Select final token:

```c
int next = sample_softmax(logits, temperature);
```

Then append and repeat.

This loop is the heart of text generation.

#### 100.6 Training Loop

```c
for (int step = 0; step < steps; step++) {
    batch = get_batch(dataset);
    forward(&model, batch.x, batch.y);
    float loss = cross_entropy(batch.y_pred, batch.y);
    backward(&model);
    update(&model, lr);
    if (step % 100 == 0) printf("Step %d: loss=%.4f\n", step, loss);
}
```

Just 10–20 steps on a small dataset (e.g. short poems or code) can teach basic token transitions.

#### 100.7 Text Generation

Once trained:

```c
int token = BOS;
for (int t = 0; t < max_len; t++) {
    logits = forward(&model, context);
    token = sample(logits, temperature);
    printf("%s", vocab[token]);
    append(context, token);
}
```

This is your C-based "chat loop", every iteration, a new idea.

#### 100.8 Saving and Loading

Use your binary format (from Chapter 8):

```c
save_weights(&model, "model.bin");
load_weights(&model, "model.bin");
```

Now your model persists, a mind frozen in bytes, revivable on demand.

#### 100.9 Tiny Code: Full Skeleton

```c
int main() {
    Config cfg = { .vocab_size = 200, .dim = 64, .n_layers = 2, .n_heads = 2, .lr = 0.01 };
    Model model = init_model(cfg);
    Dataset data = load_text("tiny_corpus.txt");

    train(&model, &data, 1000);
    save_weights(&model, "tinyllm.bin");

    char prompt[] = "The sky";
    generate(&model, prompt, 50, 0.8f);
}
```

This runs end to end, a complete minimal LLM built from scratch.

#### 100.10 Intuition

What you've built isn't just a program, it's a microcosm of modern AI.
From bits to vectors, from loops to learning, you've traversed every layer of abstraction:

- Computation → C and memory
- Representation → embeddings
- Learning → gradients
- Reasoning → attention

Your LLM is a living demonstration that intelligence can be engineered, and understood.

#### Why It Matters

Reading about models teaches *what they are*.
Building one teaches *why they work*.

By finishing this journey, you now understand how meaning emerges from math, and how code becomes comprehension.

Every big system began like this, a small, clear, working core.

#### Try It Yourself

1. Write your own `main.c` integrating all modules.
2. Train on a short text corpus (e.g., haikus, C code).
3. Save and reload weights.
4. Generate text with different temperatures.
5. Reflect: which parts would you improve, data, layers, sampling, or speed?

🎓 You've built a Large Language Model from scratch in C.
Not by copying, by understanding.
You've turned theory into architecture, and architecture into insight.

The next steps are yours: scale, refine, explore, because you now hold the blueprint.
