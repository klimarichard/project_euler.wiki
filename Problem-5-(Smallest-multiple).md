## Description
`2520` is the smallest number that can be divided by each of the numbers from
`1` to `10` without any remainder.\
\
What is the smallest positive number that is *evenly divisible* by all of
the numbers from `1` to `20`?

## Analysis
I actually had quite a hard time solving this task at first, as the first solution that came to my mind was a brute force solution trying every number from `1` up. This did not lead to success, since it ran forever. Only after this failure I thought of the task as the lowest common multiplier problem. I wrote an algorithm that finds that for any number of integers and found the solution very quickly.

## Solution
[05_smallest_multiple.py][1]

**Runtime:** `0.02 ms`

[1]: https://github.com/klimarichard/project_euler/blob/master/src/problems_1-25/05_smallest_multiple.py "Solution to Problem 5"