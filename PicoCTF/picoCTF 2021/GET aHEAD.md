# 'GET aHEAD'

![Easy](https://img.shields.io/badge/Difficulty-Easy-limegreen?style=for-the-badge)

![Kind](https://img.shields.io/badge/Category-Web_Exploitation-lightblue?style=for-the-badge)

![Rating](https://img.shields.io/badge/My_Rating-3.5/5-aqua?style=for-the-badge)

## Description

Find the flag being held on this server to get ahead of the competition

## Files/ Setup

Launch instance

## Analysis

My first try was to look at the HTML. This didn't lead anywhere.

Next, I looked at the title. `GET` and `HEAD` both refer to HTTP request modes. Therefore, I thought about changing the mode.

I looked it up an found out that BurpSuite is a tool of choice. I started it and made a new proxy. Then, I tried to load the website. Every request made with BurpSuite as MitM needs to be forwarded. So I did, but nothing...

Then, I tried replacing the mode `GET` with `HEAD` and voila, in the response, there was the flag.

## Solution Steps

1. Open BurpSuite
2. Make a Proxy Server and Start listening
3. Open the website in the BurpSuite- listening browser
4. Before Forwarding the Request, change GET to HEAD
5. Read the response

## Flag

`picoCTF{r3j3ct_th3_du4l1ty_8b13f07}`

## Key Insights

An interesting challenge for getting into tools like BurpSuite. If you've never worked with it, this is a good way to get the first insights.

## Tools Used

- BurpSuite

