# 'interencdec'

![Easy](https://img.shields.io/badge/Difficulty-Easy-limegreen?style=for-the-badge)

![Kind](https://img.shields.io/badge/Category-Cryptography-crimson?style=for-the-badge)

![Rating](https://img.shields.io/badge/My_Rating-4/5-aqua?style=for-the-badge)

## Description

Can you get the real meaning from this file. Download the [file](https://artifacts.picoctf.net/c_titan/3/enc_flag) here.

## Files/ Setup

I downloaded the file.

## Analysis

It looked at the file. It was pretty clear right away that we have a base64- decoding, since it ended with "==". 
So i decoded it with: 

```bash
base64 -d enc_flag
```

Using this, I got another base64- String with "b'...==' ". Well that is just another base64 String. So decode again, leaving the prefixed "b" out. 

After that I got a string with "...{...}". That looked like a caesar cipher. So I used [dcode](https://www.dcode.fr/caesar-cipher) to Brute- Force the Cipher, which got me the final result with shift 7.

## Solution Steps

1. ```bash
    base64 -d enc_flag
    cat '...' | base64 -d
    ```
2. Reverse the caesar cipher

## Flag

`picoCTF{caesar_d3cr9pt3d_b204adc6}`

## Key Insights

Interesting but easy.

## Tools Used

- base64
- cat
- [dcode.fr caesar decoder](https://www.dcode.fr/caesar-cipher)
