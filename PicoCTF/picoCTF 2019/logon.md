# 'logon'

![Easy](https://img.shields.io/badge/Difficulty-Easy-limegreen?style=for-the-badge)

![Kind](https://img.shields.io/badge/Category-Web_Exploitation-lightblue?style=for-the-badge)

![Rating](https://img.shields.io/badge/My_Rating-3/5-aqua?style=for-the-badge)

## Description

The factory is hiding things from all of its users. Can you login as Joe and find what they've been looking at? ([Link to the page](https://jupiter.challenges.picoctf.org/problem/44573/))

## Files/ Setup

No files or initial setup needed

## Analysis

We got a very simple website with just a login. Therefore, either the fields (login) itself has a vulnerability, or there is one hidden in the file.

I started off with some SQL- Injection, but quickly noticed this wasn't the goal here.
Doing this, I also noticed that you could login without typing anything the boxes, which strengthened this point.

So I looked at the cookies and saw an "admin" cookie. From the description, we can assume that the admin is Joe, so I modified the cookie in the console and set it to true:

``` js
document.cookie = "admin=True; path=/";
```

After setting this and reloading the page, it showd me the flag.

## Solution Steps

1. Click `Sign In`
2. Open the Browser DevTools (F12)
3. Update the cookie in the console
4. Reload

## Flag

`picoCTF{th3_c0nsp1r4cy_l1v3s_0c98aacc}`

## Key Insights

*Always look at the cookies first*

## Tools Used

- Browser DevTools (Console, Application tab)

