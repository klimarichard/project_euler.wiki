In Problems 64 and 66 it is very useful to be able to compute a continuous fraction of a square root. For any integer <img src="img/continuous_fraction_N.png" alt="N" title="N LaTeX PNG" height="13" /> that is not a perfect square, the continuous fraction is in form:
<p align="center">
<img src="img/continuous_fraction_sqrtN.png" alt="Square root of N" height="50"/>
</p>

It can be shown, that after some time, <img src="img/continuous_fraction_sequence.png" alt="sequence" title="sequence LaTeX PNG" height="20" /> becomes periodic. The continuous fraction can therefore be written as <img src="img/continuous_fraction_sqrtN_list.png" alt="list for sqrtN" title="list for sqrtN LaTeX PNG" height="20" />.

### Algorithm

In this form, <img src="img/continuous_fraction_a0.png" alt="a0" title="a0 LaTeX PNG" height="12" /> is the integer part of the square root. Now we compute the reciprocal of the first remainder: <img src="img/continuous_fraction_first_remainder.png" alt="first remainder" title="first remainder LaTeX PNG" height="42" />.

The integer part of this first remainder is then <img src="img/continuous_fraction_a1.png" alt="a1" title="a1 LaTeX PNG" height="12" />. We then continue by computing the next remainder: <img src="img/continuous_fraction_second_remainder.png" alt="second remainder" title="second remainder LaTeX PNG" height="40" />. The integer part of <img src="img/continuous_fraction_r2.png" alt="r2" title="r2 LaTeX PNG" height="12" /> is then <img src="img/continuous_fraction_a2.png" alt="a2" title="a2 LaTeX PNG" height="12" /> and the next remainder is <img src="img/continuous_fraction_third_remainder.png" alt="third remainder" title="third remainder LaTeX PNG" height="40" />.

We continue this process, until we find <img src="img/continuous_fraction_rk.png" alt="already seen remainder" title="rk LaTeX PNG" height="18" />, in other words if we see a remainder we have already seen before (in case of a square root, it will always be the first one we will find again). To understand the algorithm better, let me show you an example for <img src="img/continuous_fraction_sqrt11.png" alt="square root of 11" title="sqrt11 LaTeX PNG" height="18" />.

### Example

When starting with <img src="img/continuous_fraction_sqrt11.png" alt="square root of 11" title="sqrt11 LaTeX PNG" height="18" />, we have:

<img src="img/continuous_fraction_sqrt11_a0.png" alt="square root of 11 a0" title="sqrt11 a0 LaTeX PNG" height="42" />

<img src="img/continuous_fraction_sqrt11_a1.png" alt="square root of 11 a1" title="sqrt11 a1 LaTeX PNG" height="50" />

<img src="img/continuous_fraction_sqrt11_a2.png" alt="square root of 11 a2" title="sqrt11 a2 LaTeX PNG" height="42" />

We found a remainder, which we have already found before, so we end our process and we can write <img src="img/continuous_fraction_sqrt11_list.png" alt="list for square root of 11" title="list for sqrt11 LaTeX PNG" height="20" />.