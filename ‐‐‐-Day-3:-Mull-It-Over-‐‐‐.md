> [Day 3 Challenge](https://adventofcode.com/2024/day/3)
# Task 1
## Understanding the Puzzle
The puzzle wants the program to perform a multiplication in a function called `mul(X,Y)` where X and Y are integers up to 999. The puzzle reads an entire string and finds the index with the substring `mul(`. This can ease in searching the instruction and doesn't have to search for `(` as well. In other words, the program just needs to search for the latter half. To search for them, the program can search where the `)` is. Since the maximum amount of digits in X and Y are 3, there can only be 7 characters between `mul(` and `)`. A brute force method is to check the index of `mul(` and `)` to be less than 12 (calculated since the word `mul(` takes 4 characters). Finally is to check whether the values in between are valid or not. If there is no comma (,) or more than one, this cause the `split()` function to generate either one or more than two elements in an array, causing the function to be invalid. Otherwise, the program just needs to check if the number in between are valid numbers through `.isdigit()` function. If both elements return True, then perform a multiplication and add the result into the total.
## Visualization from Example
The provided example is as such below.
```
xmul(2,4)&mul[3,7]!^don't()_mul(5,5)+mul(32,64](mul(11,8)undo()?mul(8,5))
```
The program checks where does `mul(` starts, which is at `mul(2,4)`, `mul(5,5)`, `mul(32,64]`, `mul(11,8)`, and `mul(8,5)`. From here, the program checks the `)`, and it sums up to only `mul(2,4)`, `mul(5,5)`, `mul(11,8)`, and `mul(8,5)`. After checking the digits between to see if they're valid, the multiplication is then performed.
## My Python Program
```python
i = 0
index_with_muls = []
while True:
    i = whole_string.find('mul(',i)
    if i == -1:
        break
    index_with_muls.append(i)
    i += 1

for i in index_with_muls:
    j = whole_string.find(')',i)
    if j - i <= 11:
        get_value_in_between = whole_string[i+4:j]
        number_arr = get_value_in_between.split(',')
        if len(number_arr) == 2 and number_arr[0].isdigit() and number_arr[1].isdigit():
            total += int(number_arr[0]) * int(number_arr[1])

print(total)
```

# Task 2
## Understanding the Puzzle
Using the same input, the difference is that there is two additional functions: do() and don't(). If it is `do()`, read the multiplication and add into the total value. If `don't()`, stop the reading and keep going. There is a simple way to do this, which is by comparing the index of `mul(` with the `do()` and `don't()`. All the program needs to do is to get all the index where `do()` and `don't()` is and store in a list while treating it like a stack. If the index of the `mul(` is larger than the `don't()` while the program tells to read the function, then it should tell the program to stop reading. Then, the index from the `don't()` will be popped out and if the array is empty, turn it off, else get the next one. If the index of the `mul(` is larger than the `do()` while the program tells to not read the function, then it should tell the program to get back to reading. Then, the index from the `do()` will be popped out and if the array is empty, turn it off, else get the next one. After all of the `mul(` has been read, the program can begin checking them all.
## Visualization from Example
The provided example is as such below.
```
xmul(2,4)&mul[3,7]!^don't()_mul(5,5)+mul(32,64](mul(11,8)undo()?mul(8,5))
```
From the string above, the program finds where `mul(` is located. Then, the program also finds the index of where `do()` and `don't()`. Since the `mul(5,5)`, `mul(32,64]`, and `mul(11,8)` has an index of greater than `don't()` and no `do()` exists within them, the program doesn't read them. But because `do()` exists before `mul(8,5)`, then the program reads that function. Hence, the program only reads `mul(2,4)` and `mul(8,5)`, resulting in a total value of 48.
## My Python Program
```python
total = 0

do_index = []
dont_index = []
i = 0
while True:
    i = whole_string.find('do()',i)
    if i == -1:
        break
    do_index.append(i)
    i += 1

i = 0
while True:
    i = whole_string.find("don't()",i)
    if i == -1:
        break
    dont_index.append(i)
    i += 1

do = True
index_dont = -1
if len(dont_index) != 0:
    index_dont = dont_index[0]

index_do = -1
if len(do_index) != 0:
    index_do = do_index[0]

new_index_with_muls = []

for index in index_with_muls:
    if index > index_dont and index_dont != -1:
        if do == True:
            do = False
        dont_index.pop(0)
        if len(dont_index) != 0:
            index_dont = dont_index[0]
        else:
            index_dont = -1
    if index > index_do and index_do != -1:
        if do == False:
            do = True
        do_index.pop(0)
        if len(do_index) != 0:
            index_do = do_index[0]
        else:
            index_do = -1
    if do == True:
        new_index_with_muls.append(index)

for i in new_index_with_muls:
    j = whole_string.find(')',i)
    if j - i <= 11:
        get_value_in_between = whole_string[i+4:j]
        number_arr = get_value_in_between.split(',')
        if len(number_arr) == 2 and number_arr[0].isdigit() and number_arr[1].isdigit():
            total += int(number_arr[0]) * int(number_arr[1])

print(total)
```

Thus this represents as how I solve the Day 3 Challenge!