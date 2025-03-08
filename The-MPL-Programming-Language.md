# The MPL Programming Language

Welcome to this brief introduction to the MPL programming language! MPL is a language made for learning purposes, but can be used to write small and easily portable programs thanks to the Mint virtual machine. To get started, you'll need a copy of the virtual machine itself as well as the **mintc** compiler.

## Getting started

Let's begin with a classic Hello World program which we'll subsequently dissect.

```sh
#import io.mo

main:
    "Hello, world!\n" print
end
```

The code is fairly simple, but might require some explanation as common paradigms in other languages don't directly translate to MPL code.

An MPL program consists of a series of *arrays*. An array can contain executable code or literal values, but usually not a combination of the two. An executable array is known as a *word*, and can be called from other words simply by using its name. This can be seen in the above program: `print` is a word that displays a string of characters.

`main:` and `end` denote the beginning and end of a word named `main`, where the execution of an MPL program begins.

`"Hello, world!\n"` pushes the string `Hello, world!\n` on top of the *stack*. The exact mechanics of this will be explained in detail later, but the stack can be imagined as a literal stack of values. *Pushing* an item places it on top of the stack, while *popping* an item removes it from the top. The stack is shared between all words in a program.

Note that `"Hello, world!\n"` is *not* a string literal, but in fact shorthand for a series of words that push individual characters onto the stack. Literals will be covered later in a later section.

Words often manipulate multiple stack items. The snippet `2 2 +` pushes the number 2 on top of the stack, pushes another 2, and uses the `+` word to add them together. The two topmost stack items (in this case, 2 and 2) are popped and their sum is pushed to the stack, resulting in 4. The arithmetic notation used by MPL is known as *postfix notation*: the operator follows its operands. It may seem counterintuitive at first, but one major benefit is removing the need for parentheses: `2 4 + 3 5 + *` is equivalent to `(2 + 4) * (3 + 5)`.

Once the Hello World string is pushed to the stack, we can use `print` to display it. `print` is implemented in the standard library's `io` module which we import using the line `#import io.mo`. When a word is called, the machine executes it before jumping back to where it left off; in this case, all that's left is `end`. Since this is the main word, the program halts.

## The preprocessor

MPL comes with a bare-bones preprocessor with two directives: `include` and `import`. Directives are called using the `#` symbol, as we saw in the Hello World example.

`import` is used to import a precompiled module (usually denoted by the .mo extension), such as a standard library module. This allows you to use words from the module in your program. `include` simply appends the specified file into your code, allowing you to break up large projects into several files.

Any other lines beginning with `#` are ignored by the compiler and can therefore be used as comments.

## Managing the stack

Before we talk more about arrays, let's go over how exactly the stack works. The stack is a construct built into the Mint virtual machine that consists of 64 cells, each able to hold a signed 32-bit integer (ranging from -2,147,483,648 to 2,147,483,647). Integers are therefore the only available data type in MPL.

As mentioned before, you can push an integer to the stack by using its value in the code in decimal, binary, or hexadecimal format, surrounded by spaces. `10`, `0b1010`, and `0xA` are therefore equivalent. Characters can also be pushed to the stack by enclosing them in single quotes. They are converted to their ASCII values, so `'H'` will result in 72 being pushed.

Values can be manually popped from the stack using `pop`.

Managing the stack using exclusively push and pop commands sounds pretty tough, which is why MPL includes several words for manipulating and shifting around the topmost stack items. These are used extensively in MPL, especially in libraries, so it's worth familiarizing yourself with them. In the following examples, the stack item on the *right* is the topmost item.

### Stack manipulation words

- `swap`: Swaps the two top stack items. `b a -> a b`
- `dup`: Duplicates the top item. `a -> a a`
- `rot`: Rotates the three top items. `c b a -> b a c`
- `over`: Duplicates the 2nd stack item. `b a -> b a b`

You can do a lot with just the four words above. The following two words are more situational:

- `third`: Duplicates the 3rd stack item. `c b a -> c b a c`
- `fourth`: Duplicates the 4th stack item. `d c b a -> d c b a d`

Strings, as seen in the Hello World program, are a special case. Each cell in the stack can only contain one value, so each character in the string is pushed individually, *in reverse order*, followed by a value denoting the number of characters in the string. Pushing the string `"Hello"` results in the following stack, with the top item shown by the array:

```
o l l e H 5
          ^
```

This greatly simplifies displaying and otherwise manipulating strings. The `print` word consumes the first item on the stack, the string length, which it uses to determine how many characters to pop and display.

The length of strings is obviously constrained by the stack size. It might seem that you can only display strings of 62 characters (2 less than 64 because we need room for the length as well as a pointer to the `print` word), but we'll soon see that arrays can be used to store longer sequences of data.

## Arrays and words

An array in MPL is essentially a region of data in the virtual machine's heap memory. The size of the heap memory is implementation-specific. In the original reference implementation it is 1 megabyte in size.

Let's use another sample program as an example. This one sums up a list of numbers contained within the array `my_numbers`:

```sh
#import array.mo
#import io.mo
#import string.mo

my_numbers: [5 23 101 52 7]; # Semicolon: end array without adding the "end" word

main:
    @my_numbers # Push a reference to my_numbers
    sum int>str # Sum array values and convert the result to a string
    print
end

```

Values contained within square brackets are known as *literals* and are inserted directly into the array without push instructions. In addition to integers, literals can contain strings and characters, which allows us to print text that's longer than 60-something characters.

```sh
#import io.mo

long_string: ["Here's a really long string that's longer than sixty characters. We're still able to display it thanks to arrays.\n"];

main:
    @long_string printstr
end
```

As you can see from the examples, many words use *references* to arrays to perform some action. A reference can be pushed by prefixing the array name with the `@` character. The `sum` word pops a reference, sums the values in the given array, and pushes the result.

By default, arrays contain only 8-bit values and their length is limited to the number of initialized literals. The integer type and array length can be manually designated using an array signature given in parentheses. `my_numbers: (i32 100) [1234 56789 100 90000];` creates an array with 100 32-bit cells, but only four initialized values.

Uninitialized cells are set to 0, so empty fixed-size arrays are useful for creating input buffers: `input: (1000);`. We'll talk more about input later.

### Array types
- `i8`: 8-bit integers (generally redundant, as arrays are 8-bit by default)
- `i16`: 16-bit integers
- `i32`: 32-bit integers
- `*`: pointers

Different sizes of integers can be mixed as long as the array type is large enough to hold the largest integer. For example, an array of type `i32` can contain both the integers `5` and `500000`. An exception is a pointer array. Although references are 16-bit integers behind the scenes, pointer arrays can *only* contain references. `my_arrays: (*) [@array1 @array2 @array3]` is an example of a valid pointer array.

### Indexing

Array indexing is used to retrieve or store data in arrays programmatically. The syntax `@array[n]` pushes the *n*th array item to the stack. A value can be stored in the *n*th array location using `@array[n => val]`. Numbers can be used in place of `n` and `val`, but they can also be replaced with *any* combination of words as long as they each result in one single value.

As a side note, array indexing is in fact syntactic sugar for the `load` and `store` words. `@array[n]` is equivalent to `@array n load` and similarly `@array[n => val]` is the same as `@array n val store`. Manually using the load and store words is particularly useful when writing libraries, as they might have to manipulate arbitrary references given by the end user.

Custom words are called by simply using their name, or providing a reference and then using the `call` word: `@word call`. As a rule of thumb, words should be short and provide one clearly-defined function.

## Control flow

MPL comes with several words used for comparing the two topmost items on the stack. Each of them push 1 if the condition is true or 0 if the condition is false, and can be used in combination with the NOT operator, `~`, which inverts a value.

- `=`: Equal `b == a`
- `>`: Greater than `b > a`
- `<`: Less than `b < a`
- `>=` Greater than or equal `b >= a`
- `<=` Less than or equal `b <= a`

Comparison operators can be used in conditional statements with the following syntax:

```
(comparison operator)
if
    ...
else
    ...
endif
```

Either the `if` or `else` block is executed depending on whether the top stack item is 1 or 0. Let's demonstrate this with a program that requires the user to input a password and then displays a "correct" or "incorrect" message.

```sh
#import io.mo
#import string.mo

secret: ["my_password_123"];
input: (50);

main:
    @input getline
    @input @secret compstr
    if
        "Correct password!\n" print
    else
        "Wrong, try again.\n" print
    endif
end
```

`compstr` is a word in the `string` module that consumes two references and, like comparison operators, pushes a 1 or 0 depending on whether the strings contained in the given arrays are equal or not.

## Loops

MPL has two different kinds of loops. The first and simpler kind is `loop-repeat`, which simply repeats all code between the two words indefinitely until it reaches the `break` word. The second kind is `for-next`, which differs somewhat from for loops found in other languages.

MPL's for loop requires two values: an initial iterator value and an end value. `for` consumes these values and begins the loop. `next` pops the top stack item, adds it to the iterator, and checks if the iterator is equal to the given end value. If it is, the loop ends. `for-next` loops can be therefore thought of as C-like loops defined as follows: `for (int i = start; i < end; i += increment)`. The `break` word can also be used in for loops.

Here's a program that display the numbers from 0 to 100:

```sh
#import io.mo
#import string.mo

main:
    for(0, 101)         # Equivalent to "0 101 for"
        i int>str
        print
        '\n' emit       # emit displays a single character, in this case a newline
    1 next
end
```

The `i` word pushes the loop iterator for the current loop. Similarly, `j` and `k` push the iterators for the 2nd and 3rd loops nested above the current one.

Before we move onto a project, let's apply what we've learned about loops and indexing to write a program that prints every integer stored in an array.

```sh
#import io.mo
#import string.mo

numbers: (i32) [1234 56789 100 90000];

main:
    for(0, @numbers len)
        @numbers[i]
        int>str print
        '\n' emit
    1 next
end
```

## Character counter program

Let's write something that's actually useful: a program that counts the occurrences of alphabetic letters in some text, and displays a simple graph showing the results.

We'll start with our main function. It doesn't do much apart from calling other words, but it functions as a prototype that shows us how the program will work on a high level:

```sh
#import array.mo
#import char.mo
#import io.mo
#import string.mo

input_str: (2000);

main:
    @input_str getline
    get_letter_count
    display_result
end
```

We need a way to count how many times each letter occurs in the text. Since there are 26 letters in the English alphabet, let's use an empty array with 26 cells:

```sh
letter_count: (i16 26);
```

Next, let's implement `get_letter_count`. We want to:

1. Iterate through the user input, checking each character.
2. If the character is alphabetic, convert it to upper case and get its array index.
3. Increment the corresponding value in `letter_count` by 1.

We can do this with a for loop, array indexing, and a handful of useful words from the `array` and `char` modules.

```sh
get_letter_count:
    for(0, @input_str strlen)
        @input_str[i] dup               # The character retrieved from input_str is consumed by is_alphabetic, so duplicate it
        is_alphabetic if
            to_upper                    # Convert the duplicated character to upper case
            'A' -                       # Get its index by subtracting 'A', the first letter. 'E'-'A'=4
            @letter_count swap 1 inc    # inc increments the value in an array cell. Format: (@ref i val)
        endif
    1 next                              # Move to next character by incrementing iterator by 1
end
```

Now let's create the `display_result` word. To create a bar graph we'll need two nested for loops.

```sh
display_result:
    for(0, @letter_count len)
        i 'A' + emit                    # Print each letter
        ' ' emit
        for(0, @letter_count[i])
            '#' emit                    # Display the corresponding number of '#' characters
        1 next
        '\n' emit
    1 next
    '\n' emit
end
```

That's it for the program. Let's try it out on some sample text. The Mint virtual machine reads from standard input, so on Unix-like systems we can pipe text from a file into our program as such:

`cat test.txt | ./mint lettercount.mx`

```
A ############################
B #####
C #######
D ##############
E #####################################################################
F ###################
G #############
H ############################
I #############################################
J 
K ##
L ############
M #####
N ######################
O ############################################
P ##########
Q 
R ###########################
S ##########################################
T ################################################
U #####
V #####
W #####################
X 
Y ####
Z 
```