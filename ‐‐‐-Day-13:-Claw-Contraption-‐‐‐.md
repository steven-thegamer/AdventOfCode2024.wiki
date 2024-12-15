> [Day 13 Challenge](https://adventofcode.com/2024/day/13)
# Task 1 and 2
## Understanding the Puzzle
This isn't even a puzzle. It's just basic algebraic equation. Collect the numbers in every line through the program and perform an algebraic equation. While any number is possible, make sure that the solution is an integer. To solve it, it's actually simple and it doesn't require too much difficulties (unless the language couldn't handle the number).

Thanks to my Computer Science degree (finally worth something), we can perform an algebraic equation through matrix form.

$$Ax = B$$

Assuming A, B, and x are matrices where x represents as the solution to the algebraic equation. A represents as the coefficients from the algebraic equation and B represents as the constant results from the equations. Therefore, the solution of x is as such below.

$$x = A^{-1} B$$

This implies the solution of the algebraic equation is the product of the inverse of matrix A and matrix B. And to derive even further, a matrix can only be inversed or is invertible if its determinant does not equivalent to 0.

$$ det(A) \neq 0 $$

And to perform the product of the algebraic equation, one could simply search through the Internet regarding this information.

## Visualization from Example
The provided example is as such below.
```
Button A: X+94, Y+34
Button B: X+22, Y+67
Prize: X=8400, Y=5400
```
So from the example here, we understand that $`94a + 22b = 8400`$ and $`34a + 67b = 5400`$. Therefore, the program can simply create a matrix as such below.

$$ x = \[
\begin {matrix} 94 & 22 \\
34 & 67 \end {matrix} \]^{-1} \times \[
\begin {matrix} 8400 \\
5400 \end {matrix} \]  $$

Finding out that the determinant is 5500, there is a solution to this equation. Then, from here, the program found that x is as such below.

$$ x = \[
\begin {matrix} 80 \\
40 \end {matrix} \] $$

From there, the total value is 280 ($`80 \times 3+40`$).

## My Python Program
```python
    for line in lines:
        if line == '\n':
            # Reset for a new machine
            counter = -1
            a = [[0,0],
                 [0,0]]
            b = []
        elif counter == 2:
            b = line[7:].split(', ')
            # The addition of 10000000000000 is due to task 2
            m = int(b[0][2:]) + 10000000000000
            n = int(b[-1][2:-1]) + 10000000000000
            # Find the deterimnant value
            det = a[0][0] * a[1][1] - a[0][1] * a[1][0]
            # This means there is a solution
            if det != 0:
                x = (a[1][1] * m - a[0][1] * n) / det
                y = (a[0][0] * n - a[1][0] * m) / det
                # This means the solution must be integer. Decimal aren't allowed!
                if x.is_integer() and y.is_integer():
                    total += int(x) * 3 + int(y)
        else:
            # This is needed to get the values into the matrix
            results = line[10:].split(', ')
            results[-1] = results[-1][:-1]
            a[0][counter] = int(results[0][2:])
            a[1][counter] = int(results[1][2:])
        counter += 1
```

Thus this represents as how I solve the Day 13 Challenge!