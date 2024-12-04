> [Day 4 Challenge](https://adventofcode.com/2024/day/4)
# Task 1
## Understanding the Puzzle
The puzzle finds the word `XMAS` regardless of direction as long as it is in a straight line. This is similar to how word search works. The goal here is to find where X is and then just continue checking if MAS if in the same direction... this is just a straightforward code. Not the most optimal or the best, but it gets the job done. 
## Visualization from Example
The provided example is as such below.
```
MMMSXXMASM
MSAMXMSMSA
AMXSXMAAMM
MSAMASMSMX
XMASAMXAMM
XXAMMXXAMA
SMSMSASXSS
SAXAMASAAA
MAMMMXMMMM
MXMXAXMASX
```
Turn the whole input into a 2D array and check every element. Find the one that has X on it. If there is... brute force to find if MAS is in one direction and next to the letter X. 
## My Python Program
```python
max_x = len(arr[0])
max_y = len(arr)

# Task 1
xmas = 0
for y in range(max_y):
    for x in range(max_x):
        if arr[y][x] == 'X':
            if y < max_y - 3 and arr[y+1][x] == 'M' and arr[y+2][x] == 'A' and arr[y+3][x] == 'S':
                xmas += 1
            if y >= 3 and arr[y-1][x] == 'M' and arr[y-2][x] == 'A' and arr[y-3][x] == 'S':
                xmas += 1
            if x < max_x - 3 and arr[y][x+1] == 'M' and arr[y][x+2] == 'A' and arr[y][x+3] == 'S':
                xmas += 1
            if x >= 3 and arr[y][x-1] == 'M' and arr[y][x-2] == 'A' and arr[y][x-3] == 'S':
                xmas += 1
            if y < max_y - 3 and x >= 3 and arr[y+1][x-1] == 'M' and arr[y+2][x-2] == 'A' and arr[y+3][x-3] == 'S':
                xmas += 1
            if y < max_y - 3 and x < max_x - 3 and arr[y+1][x+1] == 'M' and arr[y+2][x+2] == 'A' and arr[y+3][x+3] == 'S':
                xmas += 1
            if y >= 3 and x >= 3 and arr[y-1][x-1] == 'M' and arr[y-2][x-2] == 'A' and arr[y-3][x-3] == 'S':
                xmas += 1
            if y >= 3 and x < max_x - 3 and arr[y-1][x+1] == 'M' and arr[y-2][x+2] == 'A' and arr[y-3][x+3] == 'S':
                xmas += 1
print(xmas)

```

# Task 2
## Understanding the Puzzle
The puzzle now implies to find the word `MAS` in the shape of an X, regardless of forward of backward. The solution is simple: remove the program of checking the left, right, up, and down of a 2D array and switch to find `A` instead of `X`. If found, check if M and S are in one direction of 
## Visualization from Example
The provided example is as such below.
```
MMMSXXMASM
MSAMXMSMSA
AMXSXMAAMM
MSAMASMSMX
XMASAMXAMM
XXAMMXXAMA
SMSMSASXSS
SAXAMASAAA
MAMMMXMMMM
MXMXAXMASX
```
Just check if M is on the top left of A and S on the bottom right of A. Then switch the M and S just in case. However, that is just one diagonal. Also check if the M is on the top right of A and S on the bottom left of A. Then switch the M and S just in case as well. If both statements are true, then that is a valid X-MAS.
## My Python Program
```python
x_mas = 0
for y in range(max_y):
    for x in range(max_x):
        checker = 0
        if arr[y][x] == 'A' and x >= 1 and y >= 1 and x < max_x - 1 and y < max_y - 1:
            if (arr[y-1][x+1] == 'M' and arr[y+1][x-1] == 'S'):
                checker += 1
            if arr[y-1][x+1] == 'S' and arr[y+1][x-1] == 'M':
                checker += 1
            if (arr[y+1][x+1] == 'S' and arr[y-1][x-1] == 'M'):
                checker += 1
            if arr[y+1][x+1] == 'M' and arr[y-1][x-1] == 'S':
                checker += 1
        if checker == 2:
            x_mas += 1

print(x_mas)
```

Thus this represents as how I solve the Day 4 Challenge!

~By far, this is my worst solution to solve this problem...~