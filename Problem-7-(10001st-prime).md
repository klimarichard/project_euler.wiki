## Description
By listing the first six prime numbers: `2`, `3`, `5`, `7`, `11`, and `13`,
we can see that the 6th prime is `13`.\
\
What is the 10 001st prime number?

## Analysis
Solving the problems, by this time I had already written a function implementing the sieve of Eratosthenes, but to find the 10001st element of the list of primes, it would have been necessary to guess the upper limit for the sieve. So I didn't like this approach. So I wrote a function for finding primes one after another. This way the solution is slower, but it doesn't include any guessing work.

## Solution
[07_10001st_prime.py][1]

**Runtime:** `2.94 s`

[1]: https://github.com/klimarichard/project_euler/blob/master/src/problems_1-25/07_10001st_prime.py "Solution to Problem 7"