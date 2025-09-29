# 'C3'

![Med](https://img.shields.io/badge/Difficulty-Medium-yellow?style=for-the-badge)

![Kind](https://img.shields.io/badge/Category-Cryptography-crimson?style=for-the-badge)

![Rating](https://img.shields.io/badge/My_Rating-4/5-aqua?style=for-the-badge)

## Description

This is the Custom Cyclical Cipher! 

Download the ciphertext [here](https://artifacts.picoctf.net/c_titan/47/ciphertext). 

Download the encoder [here](https://artifacts.picoctf.net/c_titan/47/convert.py). 

Enclose the flag in our wrapper for submission. If the flag was "example" you would submit "picoCTF{example}". 

## Files/ Setup

I started by downloading the files onto my system. 

## Analysis

We got two files, one encoder and the ciphertext. Pretty sure already that we needed to decrpyt it. 

Looking at the encoder, we can see a program that encrypts a given input:

```python
import sys
chars = ""
from fileinput import input
for line in input():
  chars += line

lookup1 = "\n \"#()*+/1:=[]abcdefghijklmnopqrstuvwxyz"
lookup2 = "ABCDEFGHIJKLMNOPQRSTabcdefghijklmnopqrst"

out = ""

prev = 0
for char in chars:
  cur = lookup1.index(char)
  out += lookup2[(cur - prev) % 40]
  prev = cur

sys.stdout.write(out)
```

I noticed that the beginning is just reading in and only the loop is really important. I tried to visualize the encryption and it reminded me a bit of Block Ciphers, where the current encryption depends on the previous encryption.

![img](Assets/drawing_C3.png)

Therefore, we need to write a program that can reverse this process. 
This can be done via reversing the lookups.

I choose to start from the beginning, not the end. This is because looking at the lookup formula $\text{res} = \text{cur} - \text{prev} ~\% ~40$, we can see that we don't know $\text{prev}$ and $\text{cur}$ when starting from the back. However, we need to find cur to reverse the lookup. Therefore, starting from the beginning will give us $\text{prev} =0$ and for every further character, we will know $\text{prev}$ from the previous decryption step. 

Knowing $\text{prev}$ and $\text{res} = \text{lookup2.index(char)}$, we can do $\text{cur} = \text{lookup2.index(char)} + \text{prev} ~\% ~40$.

So I implemented this (you can find the file [here](Assets/reconvert.py)):

```python
cipher = "..."

lookup1 = "\n \"#()*+/1:=[]abcdefghijklmnopqrstuvwxyz"
lookup2 = "ABCDEFGHIJKLMNOPQRSTabcdefghijklmnopqrst"

res = ""

prev = 0
for char in cipher:
    c_res = lookup2.index(char)
    cur = ( c_res + prev ) % 40
    res += lookup1[cur]
    prev = cur

print(res)

```

This got us:

```bash
#asciiorder
#fortychars
#selfinput
#pythontwo

chars = ""
from fileinput import input
for line in input():
    chars += line
b = 1 / 1

for i in range(len(chars)):
    if i == b * b * b:
        print chars[i] #prints
        b += 1 / 1

```

Interestingly, another python program.
In the beginning, I tried to use the ciphertext again in the program. However, this was wrong. Instead, I tried to use to program as an argument for the program.

I did this by making a new python file `decoder.py` with the output adjusted to python3 and used the result from the reconverter as the input.

```bash
python3 reconvert.py ciphertext > new_c.txt
python3 decoder.py new_c.txt
```

This got me the correct flag!

## Solution Steps

1. Decode using [reconvert.py](Assets/reconvert.py)
2. Make a new file `decoder.py` with the result from reconvert.py
3. Run `python3 decoder.py <output>`

## Flag

`picoCTF{adlibs}`

## Key Insights

Reconstricting converters is interesting. Once you understand the formula, it seems easy. But understanding the program can really be hard. I like it.

## Tools Used

- python3
