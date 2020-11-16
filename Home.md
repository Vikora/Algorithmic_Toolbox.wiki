## Greatest Common Divisor
* gcd.cpp

### Euclid's algorithm
    gcd(a, b) = gcd (b, a mod b)

where

    a mod b = a − b ⌊ a b ⌋

If the arguments are both greater than zero, then the algorithm can be written in more elementary terms as follows:

    gcd(a, b) = gcd(a − b, b), if a >= b
    gcd(a, b) = gcd(a, b − a), else

## Least Common Multiple
* lcm.cpp

## Largest number
Example of lexicographic sorting of integers in C++


    lcm(a, b) = |a*b| / gcd(a,b)

