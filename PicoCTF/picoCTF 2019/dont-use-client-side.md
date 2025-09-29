# 'dont-use-client-side'

![Easy](https://img.shields.io/badge/Difficulty-Easy-limegreen?style=for-the-badge)

![Kind](https://img.shields.io/badge/Category-Web_Exploitation-lightblue?style=for-the-badge)

![Rating](https://img.shields.io/badge/My_Rating-3/5-aqua?style=for-the-badge)

## Description

Can you break into this super secure portal? [link](https://jupiter.challenges.picoctf.org/problem/17682/)

## Files/ Setup

I opened the linked webside.

## Analysis

At first, I looked at the HTML code as always. I saw a function `verify()` getting called. It was clear that I needed to get this functions code.

So I went into the Debugger tab to look at the files.
I saw a file called "(index)", which I knew was the HTML file currently rendered and looked into it.
Right in the beginning, there is an inserted script with the function `verify()`. The flag is split, but I noticed that every substring had a multiple of a variable "split" in it.
With this, I could just recreate the flag by going throught the substrings on the split numbers.

## Solution Steps

1. Load the webside
2. Go to Debugger and then Main Thread/ problem/.../(index)
3. Build the flag out of the verify if checks

## Flag

`picoCTF{no_clients_plz_b706c5}`

## Key Insights

An interesting challange. Because it is called "dont use client side", you could expect that you need to do server side checks.

However, by just looking at the HTML file, you already get the solution, Acutally kind of easy, but also a bit funny.

## Tools Used

- Browser DevTools (Inspector, Debugger)
