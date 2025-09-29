# 'Insp3ct0r'

![Easy](https://img.shields.io/badge/Difficulty-Easy-limegreen?style=for-the-badge)

![Kind](https://img.shields.io/badge/Category-Web_Exploitation-lightblue?style=for-the-badge)

![Rating](https://img.shields.io/badge/My_Rating-3/5-aqua?style=for-the-badge)

## Description

Kishor Balan tipped us off that the following code may need inspection: [link](https://jupiter.challenges.picoctf.org/problem/44924/)

## Files/ Setup

I opened the browser link as a setup

## Analysis

Right from the start, I knew that the flag had to be hidden in the code, as it was stated in the description.

Therefore, I started of by inspecting the HTML code. Very quickly, I discovered something in the "How" section. It was the first third of the flag.

Because it stated explicitely three parts, I was very confident that the other two parts would be in CSS and JS, as those with HTML are the basic building blocks of the internet.

In the header, I discovered that two files named `mycss.css` and `myjs.js` were used.
Because of that, I switched to the Network tab and inspected both of those files, where I quickly found the two missing pieces.

After that, I just concatenated them.

## Solution Steps

1. Open the link
2. Go to inspector
3. Retrieve the HTML Part (e.g. search for "picoCTF")
4. Fo to the Network tab
5. Open `myjs.js` and `mycss.css` and retrieve the 2 other parts
6. Concat them together in the correct order

## Flag

`picoCTF{tru3_d3t3ct1ve_0r_ju5t_lucky?f10be399}`

## Key Insights

This was a neat little challange. Not really hard, but you need to know where you can find the CSS and JS files and how to inspect them. 

But for beginners, totally recommendable.

## Tools Used

- Browser DevTools (Inspector, Network)
