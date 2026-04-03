# 'The Numbers'

![Easy](https://img.shields.io/badge/Difficulty-Easy-limegreen?style=for-the-badge)

![Kind](https://img.shields.io/badge/Category-Cryptography-crimson?style=for-the-badge)

![Rating](https://img.shields.io/badge/My_Rating-4/5-aqua?style=for-the-badge)

## Description

The [numbers](https://jupiter.challenges.picoctf.org/static/f209a32253affb6f547a585649ba4fda/the_numbers.png)... what do they mean?

## Files/ Setup

I downloaded the corresponding png file from the source.

## Analysis

As I opened the image, i saw a string consisting of numbers and "{}". Since we know that a flag has the form "picoCTF{...}", I already assumed this was the flag, but encoded.

Very quickly, I discovered that the numbers are representations of the letters themselves, where "A=1", "B=2", ...
After that, I just decoded it by hand.

## Solution Steps

1. Download the image
2. Decode the numbers by hand

## Flag

`picoCTF{THENUMBERSMASON}`

## Key Insights

Sometimes, it is easier than you expect.

## Tools Used

\-
