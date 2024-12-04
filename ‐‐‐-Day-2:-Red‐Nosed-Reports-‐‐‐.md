> [Day 2 Challenge](https://adventofcode.com/2024/day/2)
# Task 1
## Understanding the Puzzle
The puzzle reads every line of the input, regardless of the length. Then it will check two adjacent elements whether they're increasing or decreasing and the distance between each other. Since all of the elements should either always increasing or always decreasing, checking the first two element should be more than enough to find and detect whether it is increasing or decreasing forever. If the two adjacent elements have a distance of more than 3 or they are not increasing or decreasing as initially, then it is not safe. Else, it is safe. If it is safe, add the total by one.
## Visualization from Example
The provided example is as such below.
```
7 6 4 2 1
1 2 7 8 9
9 7 6 2 1
1 3 2 4 5
8 6 4 4 1
1 3 6 7 9
```
Checking each two adjacent elements, the first row is already safe since they're all decreasing and none of them have a distance of more than 3. The second row is already an error after checking `2 7` as they have a distance of larger than 3. The third row is also not safe since `6 2` have a distance larger than 3. The fourth row is not safe since `1 3` defines the row to go increasing but `3 2` is decreasing. The fifth row is not safe since `4 4` is not increasing or decreasing, but the same value. The sixth row is already safe since they're all increasing and none of them have a distance of more than 3.
## My Python Program
```python
def check_safe_or_not(row):
    i = 1
    n = len(row)
    up = False
    if row[i] < row[i-1]:
        up = False
    elif row[i] > row[i-1]:
        up = True
    else:
        return False
    while i < n:
        if up == True and (row[i] <= row[i-1] or row[i] - row[i-1] > 3):
            return False
        elif up == False and (row[i] >= row[i-1] or row[i-1] - row[i] > 3):
            return False
        i += 1
    return True

for row in input:
    still_safe = check_safe_or_not(row)
    if still_safe == True:
        safe += 1
print(safe)
```

# Task 2
## Understanding the Puzzle
From the previous code, take all of the rows that aren't safe and remove one of the element to see if the row becomes safe. If the row can becomes safe, add the total by one. If the row can't be safe, then don't add the total by one.
## Visualization from Example
The provided example is as such below.
```
7 6 4 2 1
1 2 7 8 9
9 7 6 2 1
1 3 2 4 5
8 6 4 4 1
1 3 6 7 9
```
From the row above, it is checked that row 2, 3, 4, and 5 are not safe. In row 2, regardless if the row becomes `2 7 8 9`, `1 7 8 9`, `1 2 8 9`, `1 2 7 9`, or `1 2 7 8`, the row still remains unsafe. Same goes for row 3 as removing an element can't turn the row safe. But row 4 can as `1 2 4 5` is considered as safe and row 5 as well with `8 6 4 1`. Therefore, the total amount of safe turns from 2 to 4.
## My Python Program
```python
for row in unsafes:
    n = len(row)
    i = 0
    can_be_safe = False
    while i < n and can_be_safe == False:
        can_be_safe = check_safe_or_not(row[0:i] + row[i+1:n])
        i += 1
    if can_be_safe:
        safe += 1
print(safe)
```

Thus this represents as how I solve the Day 2 Challenge!