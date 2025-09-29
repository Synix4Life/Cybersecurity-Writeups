# 'Disko 1'

![Easy](https://img.shields.io/badge/Difficulty-Easy-limegreen?style=for-the-badge)

![Kind](https://img.shields.io/badge/Category-Forensics-lightgreen?style=for-the-badge)

![Rating](https://img.shields.io/badge/My_Rating-4/5-aqua?style=for-the-badge)

## Description

Can you find the flag in this disk image? 

Download the disk image [here](https://artifacts.picoctf.net/c/538/disko-1.dd.gz).

## Files/ Setup

I downloaded the file from the link and unpacked the .gz- file.

## Analysis

From the description, it was already clear that the flag is hidden somewhere in the file.

So my first idea was to read out the file using "strings", in order to check if the flag can be obtained this way, or if I have to dig deeper.
Furthermore, we know that a flag usually starts with "picoCTF", so i used grep to filter the strings output to only show flags:

``` bash
strings disko-1.gg | grep picoCTF
```

The searched flag was given out after running this command.

## Solution Steps

1. Download and unpack the file
2. Run `strings disko-1.gg | grep picoCTF`

## Flag

`picoCTF{1t5_ju5t_4_5tr1n9_e3408eef}`

## Key Insights

Strings is a powerfull tool, that offers a great start into forensical analysis.

## Tools Used

- strings
- grep