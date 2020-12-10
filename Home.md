# Greedy Algorithms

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

    lcm(a, b) = |a*b| / gcd(a,b)


## Largest number
* largest_number.cpp

Example of lexicographic sorting of integers in C++

# Divide-and-Conquer

## Quick sort
* quicksort3.cpp

## Polynomial Multiplication
* not yet

### Karatsuba approach

A(x) = a_1 x + a_0

B(x) = b_1 x + b_0

A(x)B(x) = a1b1*x2 + ((a1+a0)(b1+b0) − a1b1 − a0b0)x + a0b0

# Dynamic Programming

## Edit distance

## Knapsack 