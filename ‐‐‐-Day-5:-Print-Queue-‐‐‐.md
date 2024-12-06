> [Day 5 Challenge](https://adventofcode.com/2024/day/5)
# Task 1
## Understanding the Puzzle
The puzzle implies there are rules on what value must be in front and what value must be in back. To check them, the program should check both rules if the row is following the rule or not. If one of them breaks the rules, then the row is considered as not safe. Else, it is safe. The rules can be stored in a hashmap for easy reading and searching for data. If it is safe, then add the middle value from the row into the total.
## Visualization from Example
Due to the sheer amount of rules, it is impossible to visualize from the example. ~THIS IS JUST DAY 5 AND IT'S ALREADY THIS DIFFICULT?!~ However, checking the whole row can be done through a time complexity of O(n**2) where n is the length of the row. The first value can be considered as the key and the second will check if the value is following the rule. If the first value is in front of the second value, then it checks the rules of the back. If the first value is behind the second value, then it checks the rules of the front.
## My Python Program
```python
rules_front = {}
rules_back = {}
with open('Untitled2.txt') as f:
    lines = f.readlines()
    for line in lines:
        key_value = line.split('|')
        front_value = key_value[0]
        back_value = key_value[1][0:-1]
        if front_value in rules_front:
            rules_front[front_value].append(back_value)
        else:
            rules_front[front_value] = [back_value]
        if back_value in rules_back:
            rules_back[back_value].append(front_value)
        else:
            rules_back[back_value] = [front_value]
total = 0
with open('Untitled3.txt') as g:
    lines = g.readlines()
    for line in lines:
        whole_line = line[0:-1]
        arr_line = whole_line.split(',')
        n = len(arr_line)
        good_row = True
        for i in range(n):
            for j in range(n):
                if i < j:
                    if arr_line[i] in rules_front and arr_line[j] not in rules_front[arr_line[i]]:
                        good_row = False
                        break
                elif i > j:
                    if arr_line[i] in rules_back and arr_line[j] not in rules_back[arr_line[i]]:
                        good_row = False
                        break
            if good_row == False:
                break
        if good_row:
            total += int(arr_line[n//2])
print(total)
```

# Task 2
## Understanding the Puzzle
The puzzle now implies to fix the incorrect rows and getting the middle value into the total. The program checks if the incorrect row if there is a rule, whether it is the front rule or back rule, broken. If it is, then swap the values. This continues on until all of the rows are entirely fixed, which then proceeds to get the middle value. While this is a brute force technique, as long as it gets the job done, the program is fine.
> If it works, it works!
## My Python Program
```python
for line in all_incorrect_rows:
    n = len(line)
    i = 0
    checker = True
    while checker:
        checker = False
        for i in range(n):
            for j in range(n):
                if i < j:
                    if line[j] in rules_front and line[i] in rules_front[line[j]]:
                        line[i],line[j] = line[j],line[i]
                        checker = True
                elif j < i:
                    if line[j] in rules_back and line[i] in rules_back[line[j]]:
                        line[i],line[j] = line[j],line[i]
                        checker = True
    total += int(line[n//2])

print(total)
```

Thus this represents as how I solve the Day 5 Challenge!