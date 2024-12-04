> [Day 1 Challenge](https://adventofcode.com/2024/day/1)
# Task 1
## Understanding the Puzzle
The puzzle implies that there are two columns filled with a limited amount of rows. These columns represent as a array. Sort the two arrays in an ascending order and find the distance between the two. Then, sum the distance altogether.
## Visualization from Example
The provided example is as such below.
```
3   4
4   3
2   5
1   3
3   9
3   3
```
After sorted, the left array is `[1,2,3,3,3,4]` and the right array is `[3,3,3,4,5,9]`. Perform a loop on one of the array since they both have the same length and calculate the distance, and sum them together.
## My Python Program
```python
distance = 0
for j in range(len(left)):
    distance += abs(sorted_left[j] - sorted_right[j])
print(distance)
```

# Task 2
## Understanding the Puzzle
The puzzle now implies to calculate the amount of occurrences of the elements on the left array with the right array. This can easily be resolved using a hashed map or dictionary to store these information. If the element on the right is already stored as a key in the hash map, add the value by one. If not, then add that element as a key with a value of one. Then, go through the elements from the left array and calculate the score.
## Visualization from Example
The provided example is as such below.
```
3   4
4   3
2   5
1   3
3   9
3   3
```
After sorted, the hashed map is written as such below `{3: 3; 4: 1; 5: 1; 9: 1}`. From the left array, we can see that the element 1 and 2 values 0, so those are skipped. The element 3 exists in the hashed map, which causes the similarity score to add by 9 (since 3 * 3 = 9). And this applies to the other elements value 3. And lastly, the element value 4 increments the similarity score by 4 (since 4 * 1 = 4), which makes the total value of similarity score by 31.
## My Python Program
```python
similarity_score = 0
dict_value = {}
for j in range(len(right)):
    value = sorted_right[j]
    if value in dict_value:
        dict_value[value] += 1
    else:
        dict_value[value] = 1
for j in range(len(left)):
    value = sorted_left[j]
    if value in dict_value:
        similarity_score += value * dict_value[value]
print(similarity_score)
```

Thus this represents as how I solve the Day 1 Challenge!