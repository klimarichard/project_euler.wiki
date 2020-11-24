## Description
A Pythagorean triplet is a set of three natural numbers, `a < b < c`, for which,

<p align="center">
<code>a<sup>2</sup> + b<sup>2</sup> = c<sup>2</sup></code>.
</p>

<p>
For example,
<code>3<sup>2</sup> + 4<sup>2</sup> = 9 + 16 = 25 = 5<sup>2</sup></code>.
</p>

There exists exactly one Pythagorean triplet for which `a + b + c = 1000`.\
Find the product `abc`.

## Analysis
When first attempting to solve this problem with brute force solution, I had to restart my Ubuntu with the Linux magic *SysRq key* and *REISUB*. So I was looking for a way to make the search space smaller.

Firstly, it is sufficient to search only for a tuple of `a` and `b` since `c` has to be `n - (a + b)`, where `n` is the desired sum of the triplet. Secondly, from triangle inequality and properties of Pythagorean triangles, we know that `a < b < c` and therefore `a < n/3` and `a < b < n/2`.

These restrictions on the search space make the solution run in reasonable (but still not optimal) time. Even after several hours thinking about more restrictions, I didn't find any, that would make the solution faster.

## Solution
[09_special_pythagorean_triplet.py](https://github.com/klimarichard/project_euler/blob/master/src/problems_1-25/09_special_pythagorean_triplet.py "Solution to Problem 9")

**Runtime:** `15.7 ms`