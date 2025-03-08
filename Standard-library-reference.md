# array.mo

Words for manipulating arrays.

## inc

Increments an array item at a specified index by a given value.

`[@arr n val] -> []`

## len

Pushes the total length of an array, including uninitialized values.

`[@arr] -> [i]`

## map

Applies a word to every item in an array given a reference to the word. As `map` iterates over the array, it pushes the item to the stack, calls the given word, and replaces the array item with the result of the word, which should be one single value.

`[@arr @word] -> []`

## sum

Pushes the sum of all items in an array.

`[@arr] -> [i]`

# char.mo

Checking the type of characters and converting them between upper and lowercase.

## is_alphabetic

Determines whether an ASCII character is alphabetic.

`[char] -> [b]`

## is_upper

Determines whether an ASCII character is an uppercase letter.

`[char] -> [b]`

## is_lower

Determines whether an ASCII character is a lowercase letter.

`[char] -> [b]`

## is_numeric

Determines whether an ASCII character is numeric.

`[char] -> [b]`

## to_upper

Converts an ASCII letter to uppercase.

`[char] -> [c]`

## to_lower

Converts an ASCII letter to lowercase.

`[char] -> [c]`

# file.mo

Reading and writing data to/from files.

## readfile

Reads text from a file into an array.

`[@path @dest] -> []`

## writefile

Writes text from an array into a file, overwriting any existing data.

`[@path @src] -> []`

## appendfile

Appends text from an array into a file.

`[@path @src] -> []`

## getfilelen

Gets the length of a file.

`[@path] -> [i]`

# io.mo

Words for reading from standard input and writing to standard output, as well as retrieving command line arguments.

## emit

Displays a single character.

`[char] -> []`

## print

Displays a string stored on the stack given the length of the string.

`[chars ... len] -> []`

## printstr

Displays a string stored in an array.

`[@str] -> []`

## getchar

Gets a character from standard input and pushes it to the stack.

`[] -> [c]`

## getline

Gets a line from standard input and stores it in an array, halting after reading a newline or EOL character.

`[@dest] -> []`

## getarg

Gets then *n*th command line argument and stores it in an array.

`[@dest n] -> []`

# string.mo

Manipulating strings and integers.

## loadstr

Moves a string from an array onto the stack and pushes its length.

`[@str] -> [chars ... len]`

## storestr

Moves a string from the stack to an array given its length.

`[chars ... len @dest] -> []`

## compstr

Checks if two string arrays are equals.

`[@str1 @str2] -> [b]`

## strlen

Pushes the length of a string array. `strlen` stops counting either at the end of the array or upon reaching a null value (0).

`[@str] -> [i]`

## int>str

Converts an integer to a string and pushes its length.

`[val] -> [chars ... len]`

## str>int

Converts a string to an integer.

`[chars ... len] -> [i]`