# Basic Maths for Programming Beginners

## Introduction

Basic maths in programming begins with two results from division:

- The quotient is the whole-number result.
- The remainder is what is left after division.

For example, `47` divided by `10` gives a quotient of `4` and a remainder of `7`. The quotient represents the tens, and the remainder represents the ones. This same process can be repeated to examine each digit of a number.

## Why Basic Maths Is Important

Basic maths gives programs precise rules for making decisions:

- `%` finds a remainder.
- `14 % 2 == 0` identifies an even number.
- `15 % 2 == 1` identifies an odd number.
- A remainder of `0` indicates exact divisibility.

It also helps simplify calculations. The sum of the whole numbers from `1` through `N` can be found using `N * (N + 1) / 2`. These observations reduce repeated work and help identify the correct algorithm.

## Counting, Comparing, and Reversing Digits

The last digit of a number can be obtained with division by `10`, and the remaining part is found by removing that digit.

For `507`:

- The digit count is `3`.
- The odd-digit count is `2`.
- The largest digit is `7`.
- The middle `0` is still counted as a digit.
- `0` on its own has one digit.

Extracting digits from right to left also makes it possible to reverse a number. Reading `507` from right to left builds `705`. Reversing a number and comparing it with the original can determine whether it is a palindrome. `505` is a palindrome because it remains `505` after reversal.

## Powers, Perfect Squares, and Factorials

A power represents repeated multiplication:

- `3²` means `3 * 3`, which equals `9`.
- `9` is a perfect square because it is a whole number multiplied by itself.
- The square root of `9` is `3`.

An Armstrong number equals the sum of its digits raised to the number of digits:

- `153` has three digits.
- `1³ + 5³ + 3³ = 1 + 125 + 27 = 153`.
- Therefore, `153` is an Armstrong number.
- A four-digit Armstrong number would use fourth powers.

A factorial is a product of consecutive positive integers:

- `4! = 1 * 2 * 3 * 4 = 24`.
- Factorials can be built step by step by repeatedly multiplying with the next whole number.
- `0!` is defined as `1`.

## Divisors and Factor Pairs

A divisor, or factor, divides a number exactly.

The divisors of `36` appear in multiplication pairs:

- `1 * 36`
- `2 * 18`
- `3 * 12`
- `4 * 9`
- `6 * 6`

Each pair reveals one or two factors. In `6 * 6`, the same value appears twice, so it represents one distinct divisor. Because factors repeat in reverse after the square root, checking only up to `sqrt(N)` is enough to find all factor pairs.

## Perfect Numbers

A perfect number equals the sum of its positive divisors that are smaller than the number itself.

The smaller positive divisors of `6` are `1`, `2`, and `3`:

`1 + 2 + 3 = 6`

Therefore, `6` is a perfect number.

## Primes and Prime Factorisation

A prime number is greater than `1` and has exactly two positive divisors: `1` and itself.

- `7` is prime.
- The primes up to `10` are `2`, `3`, `5`, and `7`.

Prime factorisation breaks a number into prime factors. For `12`:

- `12 / 2 = 6`
- `6 / 2 = 3`
- `3` is already prime

Therefore, `12 = 2 * 2 * 3`.

## Greatest Common Divisor

The greatest common divisor (GCD) is the largest number that divides two numbers exactly.

For `12` and `18`, `6` is the greatest common divisor. It can divide both quantities into identical packs:

- `12` pencils divided into `6` packs gives `2` per pack.
- `18` pencils divided into `6` packs gives `3` per pack.

## Least Common Multiple

The least common multiple (LCM) is the smallest positive number that is divisible by two numbers.

If one light flashes every `12` seconds and another every `18` seconds:

- The first flashes at `12`, `24`, and `36` seconds.
- The second flashes at `18` and `36` seconds.
- The first shared flash is at `36` seconds.

Therefore, the LCM of `12` and `18` is `36`.

## Final Takeaway

Many basic maths problems can be solved by identifying a small repeated calculation:

- Remainders help test divisibility and extract digits.
- Multiplication pairs reveal factors and perfect squares.
- Prime factors show how a number is constructed.
- The GCD compares the largest shared factor.
- The LCM compares the smallest shared multiple.

Before implementing a solution, it helps to work through one example by hand and determine what changes at each step, what information must be retained, and when the calculation is complete.
